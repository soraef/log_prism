# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview
LogPrism is a Flutter debug logging library designed to provide non-blocking, lightweight logging with file persistence. The library uses Dart Isolates to ensure all logging operations happen without affecting the main thread.

## Core Architecture
The library implements a multi-threaded architecture where:
- Main thread handles API calls through the LogPrism singleton
- Dedicated Isolate processes all log operations asynchronously
- File operations are completely non-blocking
- Widget components read log files independently

## Key Components
1. **LogPrism**: Main singleton class providing logging API
2. **LogIsolate**: Handles all background processing
3. **LogFileManager**: Manages file I/O, rotation, and capacity limits
4. **LogViewerWidget**: Debug UI for viewing logs with multiple display modes
5. **LogSummaryWidget**: Compact status bar widget for error monitoring

## Development Commands

### Testing
```bash
flutter test
```

### Running a Single Test
```bash
flutter test test/log_prism_test.dart
```

### Linting
```bash
flutter analyze
```

### Format Code
```bash
dart format .
```

## Implementation Requirements
According to TODO.md, the library must:
- Process all logging in a separate Isolate
- Maintain total storage under configurable limit (default 50MB)
- Auto-delete oldest files when capacity exceeded
- Support 4 display modes: standard, compact, minimal, oneline
- Provide both full viewer and summary widgets
- Never block the main thread

## File Structure
Logs are stored in:
```
documents/logprism/
├── logs/
│   └── app_log_YYYY_MM_DD.txt
└── config/
    └── settings.json
```

## Current Status
The project is in initial setup phase with only a placeholder Calculator class. Implementation should follow the detailed specifications in TODO.md.