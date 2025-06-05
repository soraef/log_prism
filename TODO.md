# LogPrism - Flutter Debug Log Library (シンプル仕様)

## 🎯 コアコンセプト
**メインスレッドに影響を与えない、軽量なログライブラリ**

## 📋 基本要件

### 機能要件
1. **基本ログ機能**: 各種レベルでのログ出力
2. **ファイル永続化**: ローカルファイルへの非同期書き込み
3. **デバッグWidget**: ファイル内容閲覧用UI

### 非機能要件
- **Isolate実装**: 全ログ処理をIsolateで実行
- **ノンブロッキング**: メインスレッドへの影響ゼロ
- **軽量**: 最小限の依存関係

## 🏗️ アーキテクチャ設計

### Core Components

#### 1. LogPrism (メインクラス)
```dart
class LogPrism {
  static LogPrism? _instance;
  late Isolate _logIsolate;
  late SendPort _sendPort;
  
  // シングルトン
  static LogPrism get instance => _instance ??= LogPrism._();
  
  // 基本ログメソッド
  void debug(String message, [String? tag]);
  void info(String message, [String? tag]);
  void warning(String message, [String? tag]);
  void error(String message, [String? tag, StackTrace? stackTrace]);
}
```

#### 2. LogEntry (データモデル)
```dart
class LogEntry {
  final DateTime timestamp;
  final LogLevel level;
  final String message;
  final String? tag;
  final String? stackTrace;
}

enum LogLevel { debug, info, warning, error }
```

#### 3. LogIsolate (Isolate処理)
```dart
// Isolateで実行される処理
void logIsolateEntryPoint(SendPort mainSendPort) {
  // ReceivePort作成
  // ファイル書き込み処理
  // メインスレッドとの通信
}
```

#### 4. LogFileManager (ファイル管理)
```dart
class LogFileManager {
  // ファイル書き込み
  // ログローテーション
  // ファイル読み込み（Widget用）
  // 容量監視・クリーンアップ
  // 古いファイル自動削除
  
  // 新規メソッド
  Future<void> checkAndCleanupFiles();
  Future<int> getTotalDirectorySize();
  Future<List<File>> getOldestFiles(int count);
  Future<void> deleteOldestFiles();
}
```

#### 5. LogViewerWidget (デバッグUI)
```dart
class LogViewerWidget extends StatefulWidget {
  // ファイルからログ読み込み
  // リスト表示
  // 基本的なフィルタリング
}
```

## 🔄 データフロー

### ログ出力フロー
1. **アプリ** → `LogPrism.debug()` 呼び出し
2. **LogPrism** → SendPortでIsolateにメッセージ送信
3. **LogIsolate** → LogEntryオブジェクト作成
4. **LogIsolate** → ファイルに非同期書き込み
5. **メインスレッド** → 即座に処理継続（ノンブロッキング）

### ログ閲覧フロー
1. **LogViewerWidget** → ファイルからログ読み込み
2. **ファイル読み込み** → バックグラウンドで実行
3. **UI更新** → 読み込み完了後にWidget更新

## 📁 ファイル構造・容量管理

### ログファイル仕様
```
ドキュメントディレクトリ/logprism/
├── logs/
│   ├── app_log_2024_01_01.txt    # 日別ログファイル
│   ├── app_log_2024_01_02.txt
│   └── ...
└── config/
    └── settings.json              # 設定ファイル
```

### 容量管理仕様
- **総容量上限**: デフォルト50MB（設定可能）
- **削除戦略**: 古いファイルから順次削除（FIFO）
- **チェックタイミング**: 新ファイル作成時 + 定期チェック
- **最小保持**: 直近1日分は必ず保持

### ログファイルフォーマット

#### 標準フォーマット
```
[2024-01-01 10:30:15.123] [DEBUG] [tag] message
[2024-01-01 10:30:16.456] [ERROR] [tag] error message
stack trace...
```

#### コンパクトフォーマット（短縮表示用）
```
10:30:15 D tag: message
10:30:16 E tag: error message
```

## ⚙️ 設定管理

### LogPrismConfig
```dart
class LogPrismConfig {
  final LogLevel minLevel;           // 最小ログレベル
  final int maxFileSizeMB;          // 単一ファイル最大サイズ
  final int maxTotalSizeMB;         // 総容量上限（デフォルト: 50MB）
  final int maxFileCount;           // 保持ファイル数上限
  final int minRetentionDays;       // 最小保持日数（デフォルト: 1日）
  final bool enableInRelease;       // リリースビルドでの有効化
  final bool autoCleanup;           // 自動クリーンアップ有効化
}
```

## 🧩 Widget仕様

### LogViewerWidget
```dart
LogViewerWidget({
  this.height = 300,
  this.displayMode = LogDisplayMode.standard,  // 表示モード選択
  this.showTimestamp = true,
  this.showLevel = true,
  this.showTag = true,
  this.maxLineLength = null,                   // 行文字数制限
  this.levelFilter = const [LogLevel.debug, LogLevel.info, LogLevel.warning, LogLevel.error],
})

enum LogDisplayMode {
  standard,    // 標準表示: [2024-01-01 10:30:15] [DEBUG] [tag] message
  compact,     // コンパクト: 10:30:15 D tag: message  
  minimal,     // 最小限: D: message
  oneline,     // 1行制限: 長いメッセージは省略表示
}
```

**表示機能**:
- ログエントリのリスト表示
- レベル別色分け
- **4つの表示モード切替**
- **文字数制限による省略表示**
- **タップで詳細表示（省略時）**
- 時刻・タグ・メッセージ表示切替
- 基本的なレベルフィルタリング
- 最新ログへのスクロール

### LogSummaryWidget（新規）
```dart
LogSummaryWidget({
  this.height = 60,
  this.showOnlyErrors = false,
  this.maxItems = 5,
  this.autoScroll = true,
})
```

**機能**:
- **超コンパクト表示** (例: "3 errors, 12 warnings")
- **最新の重要ログのみ表示**
- **横スクロール対応**
- **ステータスバー的な使用法**

## 🔧 技術仕様

### 依存関係
```yaml
dependencies:
  flutter: ^3.0.0
  path_provider: ^2.0.0    # ファイルパス取得用
```

### Isolate通信プロトコル
```dart
// メインからIsolateへ
class LogMessage {
  final LogLevel level;
  final String message;
  final String? tag;
  final DateTime timestamp;
  final String? stackTrace;
}

// Isolateからメインへ（必要に応じて）
class LogResponse {
  final bool success;
  final String? error;
}
```

### パフォーマンス考慮事項
- **バッファリング**: 複数ログをまとめて書き込み
- **ファイルローテーション**: 日別 + サイズ制限
- **容量監視**: 定期的な総容量チェック（非同期）
- **クリーンアップ**: バックグラウンドでの古いファイル削除
- **メモリ管理**: Isolate内でのメモリリーク防止
- **UI表示**: 大量ログ時の仮想スクロール
- **短縮表示**: 長いメッセージの効率的な省略処理

## 📝 簡素化された実装範囲

### Phase 1: 基盤実装
- [ ] LogPrism シングルトンクラス
- [ ] Isolate起動・通信機構
- [ ] 基本ログメソッド（debug, info, warning, error）
- [ ] ファイル書き込み処理
- [ ] **容量監視・クリーンアップ機能**

### Phase 2: Widget実装
- [ ] LogViewerWidget基本機能
- [ ] **4つの表示モード実装**（standard, compact, minimal, oneline）
- [ ] **LogSummaryWidget実装**
- [ ] ファイル読み込み・パース
- [ ] **省略表示・詳細表示切替**

### Phase 3: 仕上げ
- [ ] ログローテーション
- [ ] **自動クリーンアップのスケジューリング**
- [ ] 設定管理
- [ ] エラーハンドリング

## 🎯 成功基準
1. **ノンブロッキング**: ログ出力がUI描画に影響しない
2. **軽量**: メモリ使用量 < 5MB
3. **容量管理**: 設定容量を超えない自動管理
4. **可読性**: 長いログも読みやすい短縮表示
5. **シンプル**: 5分で導入・設定可能
6. **実用的**: 実際のデバッグで役立つ情報表示

---

**コア機能**: ログ出力 + ファイル保存 + 閲覧Widget