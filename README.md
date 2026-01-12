# kartel-tools-agent-browser

Comprehensive browser automation, debugging, and AI agent patterns using the `agent-browser` CLI from Vercel Labs.

## Overview

This plugin provides three specialized skills for working with headless browser automation:

| Skill | Description |
|-------|-------------|
| **automation** | Core browser automation commands, element selection, navigation, form filling, and screenshots |
| **debugging** | Console logging, error tracking, network inspection, trace recording, and troubleshooting |
| **ai-patterns** | Patterns for building AI agents that control browsers, including multi-agent workflows |

## Installation

### Prerequisites

Install the agent-browser CLI:

```bash
npm install -g agent-browser
agent-browser install  # Download Chromium
```

### Plugin Installation

Install this plugin using the `/plugin` command in Claude Code:

```
/plugin install kartel-tools-agent-browser
```

Or add to your project's `.claude/settings.json`:

```json
{
  "plugins": ["kartel-tools-agent-browser"]
}
```

## Skills

### 1. Browser Automation (`automation`)

Core browser automation capabilities:

- **Navigation**: `open`, `back`, `forward`, `reload`
- **Element Interaction**: `click`, `fill`, `type`, `hover`, `check`, `select`
- **Data Extraction**: `get text`, `get html`, `get value`, `get attr`
- **Screenshots**: `screenshot`, `pdf`
- **Waiting**: `wait` for elements, text, URLs, or conditions
- **Sessions**: Isolated browser instances for parallel automation

**Trigger terms**: browser automation, web scraping, UI testing, form filling, page navigation, click automation, screenshot capture

### 2. Browser Debugging (`debugging`)

Debugging and troubleshooting capabilities:

- **Console**: View and clear console messages
- **Errors**: Track JavaScript errors and exceptions
- **Traces**: Record and analyze browser traces
- **Network**: Inspect requests, filter by endpoint
- **Snapshots**: Accessibility tree inspection
- **Headed Mode**: Visual debugging with browser window

**Trigger terms**: browser debugging, console logs, network inspection, page errors, trace recording, element highlighting

### 3. AI Agent Patterns (`ai-patterns`)

Patterns for building AI agents:

- **Snapshot-based workflow**: Optimal LLM interaction pattern
- **Ref-based selection**: Deterministic element targeting
- **Multi-agent patterns**: Parallel browser sessions
- **State management**: Save/restore authentication
- **Error handling**: Retry strategies and recovery
- **Prompt engineering**: Templates for browser agents

**Trigger terms**: AI browser agent, autonomous web agent, LLM browser control, agentic browser patterns

## Quick Start

```bash
# Open a page
agent-browser open https://example.com

# Get accessibility snapshot with refs
agent-browser snapshot -i --json

# Interact using refs
agent-browser click @e2
agent-browser fill @e3 "text"

# Debug
agent-browser console
agent-browser errors
```

## Architecture

agent-browser uses a client-daemon architecture:
- **Rust CLI**: Fast native binary for command parsing
- **Node.js Daemon**: Manages Playwright browser instance
- Daemon persists between commands for fast operations

## Supported Platforms

| Platform | Binary | Fallback |
|----------|--------|----------|
| macOS ARM64 | Native Rust | Node.js |
| macOS x64 | Native Rust | Node.js |
| Linux ARM64 | Native Rust | Node.js |
| Linux x64 | Native Rust | Node.js |
| Windows | - | Node.js |

## License

MIT

## Links

- [agent-browser GitHub](https://github.com/vercel-labs/agent-browser)
- [Playwright Documentation](https://playwright.dev)
