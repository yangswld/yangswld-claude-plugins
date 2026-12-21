# Claude Code Plugins

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

A collection of plugins for [Claude Code](https://code.claude.com/) by yang.jianrong.

## Installation

Add this marketplace to Claude Code:

```
/plugin marketplace add yangswld/yangswld-claude-plugins
```

## Available Plugins

### win-toast-notification

Windows Toast notification when Claude Code needs your attention. Click the notification to jump back to your terminal/IDE window.

**Features:**
- Native Windows Toast notification via BurntToast
- Click-to-focus: clicking a notification activates the terminal/IDE window
- Auto-detects host window (Windows Terminal, IntelliJ IDEA, VS Code, etc.)
- Custom AUMID registration: attribution area displays "Claude Code" name and icon

**Installation:**
```
/plugin install win-toast-notification@yangswld-claude-plugins
```

**Setup (one-time):**
```
/win-toast-notification:setup
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE) — MIT-style permissive terms for everyone except Anthropic, PBC and its affiliates as defined in the license.
