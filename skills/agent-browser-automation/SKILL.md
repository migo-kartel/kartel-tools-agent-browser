---
name: agent-browser-automation
description: "High-performance browser automation using the agent-browser CLI. Optimized for speed and minimal context usage."
agent_browser_version: "0.8.5"
---

# Browser Automation

> [!IMPORTANT]
> **Prerequisite**: Before using any browser tools, you **MUST** verify your local installation matches the skill version:
> ```bash
> agent-browser --version
> ```
> If the version is below `0.8.5`, update using `bun install -g agent-browser@latest`.

This skill provides comprehensive guidance for browser automation using the `agent-browser` CLI - a headless browser automation tool optimized for AI agents.

This skill provides comprehensive guidance for browser automation using the `agent-browser` CLI from Vercel Labs - a headless browser automation tool optimized for AI agents.

## Installation

```bash
# Install globally via npm
npm install -g agent-browser

# Download Chromium browser
agent-browser install

# Linux users: install system dependencies
agent-browser install --with-deps
```

## Core Workflow Pattern

The optimal workflow for AI-driven browser automation follows this pattern:

```bash
# 1. Open a page
agent-browser open https://example.com

# 2. Get accessibility snapshot with element refs
agent-browser snapshot

# 3. Use refs to interact with elements
agent-browser click @e2
agent-browser fill @e3 "text value"

# 4. Get new snapshot after page changes
agent-browser snapshot
```

## Element Selection (Refs vs Selectors)

### Refs (Recommended for AI Agents)

Refs provide deterministic element selection from snapshots:

```bash
# Get snapshot with refs
agent-browser snapshot
# Output shows: button "Submit" [ref=e2]

# Use ref to interact
agent-browser click @e2
agent-browser fill @e3 "test@example.com"
agent-browser get text @e1
```

**Why use refs:**
- Deterministic: Points to exact element from snapshot
- Fast: No DOM re-query needed
- AI-friendly: Snapshot + ref workflow is optimal for LLMs

### CSS Selectors (Traditional)

```bash
agent-browser click "#submit-button"
agent-browser click ".primary-btn"
agent-browser click "div > button.submit"
```

### Semantic Locators

```bash
agent-browser find role button click --name "Submit"
agent-browser find text "Sign In" click
agent-browser find label "Email" fill "test@example.com"
agent-browser find placeholder "Enter name" fill "John"
agent-browser find testid "submit-btn" click
```

## Core Commands Reference

### Navigation

```bash
agent-browser open <url>          # Navigate to URL
agent-browser back                # Go back
agent-browser forward             # Go forward
agent-browser reload              # Reload page
```

### Element Interactions

```bash
agent-browser click <sel>         # Click element
agent-browser dblclick <sel>      # Double-click
agent-browser fill <sel> <text>   # Clear and fill input
agent-browser type <sel> <text>   # Type into element (appends)
agent-browser hover <sel>         # Hover over element
agent-browser focus <sel>         # Focus element
agent-browser check <sel>         # Check checkbox
agent-browser uncheck <sel>       # Uncheck checkbox
agent-browser select <sel> <val>  # Select dropdown option
agent-browser upload <sel> <files># Upload files
agent-browser drag <src> <tgt>    # Drag and drop
```

### Keyboard Actions

```bash
agent-browser press Enter         # Press single key
agent-browser press Tab
agent-browser press Control+a     # Key combinations
agent-browser press Control+c
agent-browser keydown Shift       # Hold key down
agent-browser keyup Shift         # Release key
```

### Scrolling

```bash
agent-browser scroll down 500     # Scroll down 500px
agent-browser scroll up 300       # Scroll up 300px
agent-browser scroll left 200     # Scroll left
agent-browser scroll right 200    # Scroll right
agent-browser scrollintoview <sel># Scroll element into view
```

### Data Extraction

```bash
agent-browser get text <sel>      # Get text content
agent-browser get html <sel>      # Get innerHTML
agent-browser get value <sel>     # Get input value
agent-browser get attr <sel> href # Get attribute value
agent-browser get title           # Get page title
agent-browser get url             # Get current URL
agent-browser get count <sel>     # Count matching elements
agent-browser get box <sel>       # Get bounding box coordinates
```

### State Checks

```bash
agent-browser is visible <sel>    # Check if visible
agent-browser is enabled <sel>    # Check if enabled
agent-browser is checked <sel>    # Check if checked
```

### Screenshots & PDF

```bash
agent-browser screenshot          # Screenshot to default path
agent-browser screenshot page.png # Screenshot to specific path
agent-browser screenshot --full   # Full page screenshot
agent-browser pdf output.pdf      # Save page as PDF
```

### Waiting

```bash
agent-browser wait <selector>     # Wait for element
agent-browser wait 2000           # Wait 2 seconds
agent-browser wait --text "Welcome"       # Wait for text
agent-browser wait --url "**/dashboard"   # Wait for URL pattern
agent-browser wait --load networkidle     # Wait for network idle
agent-browser wait --fn "window.ready === true"  # Wait for JS condition
```

## Snapshot Options

The snapshot command is crucial for AI agents:

```bash
agent-browser snapshot            # Full accessibility tree
agent-browser snapshot -i         # Interactive elements only
agent-browser snapshot -c         # Compact (remove empty elements)
agent-browser snapshot -d 3       # Limit depth to 3 levels
agent-browser snapshot -s "#main" # Scope to CSS selector
agent-browser snapshot -i -c -d 5 # Combine options
agent-browser snapshot --json     # JSON output for parsing
```

| Option | Description |
|--------|-------------|
| `-i, --interactive` | Only show buttons, links, inputs |
| `-c, --compact` | Remove empty structural elements |
| `-d, --depth <n>` | Limit tree depth |
| `-s, --selector <sel>` | Scope to CSS selector |
| `--json` | Machine-readable JSON output |

## Tab & Window Management

```bash
agent-browser tab                 # List all tabs
agent-browser tab new             # Open new tab
agent-browser tab new https://... # Open URL in new tab
agent-browser tab 2               # Switch to tab 2
agent-browser tab close           # Close current tab
agent-browser tab close 3         # Close tab 3
agent-browser window new          # Open new window
```

## Frame Handling

```bash
agent-browser frame "#iframe-id"  # Switch to iframe
agent-browser frame main          # Return to main frame
```

## Dialog Handling

```bash
agent-browser dialog accept       # Accept alert/confirm
agent-browser dialog accept "text"# Accept prompt with text
agent-browser dialog dismiss      # Dismiss dialog
```

## Session Management

Sessions allow multiple isolated browser instances:

```bash
# Create different sessions
agent-browser --session agent1 open site-a.com
agent-browser --session agent2 open site-b.com

# Use environment variable
AGENT_BROWSER_SESSION=agent1 agent-browser click "#btn"

# List and show sessions
agent-browser session list        # List active sessions
agent-browser session             # Show current session
```

Each session has its own:
- Browser instance
- Cookies and storage
- Navigation history
- Authentication state

## Browser Configuration

```bash
agent-browser set viewport 1920 1080  # Set viewport size
agent-browser set device "iPhone 14"  # Emulate device
agent-browser set geo 40.7128 -74.0060# Set geolocation
agent-browser set offline on          # Enable offline mode
agent-browser set headers '{"X-Auth":"token"}'  # Extra headers
agent-browser set credentials user pass# HTTP basic auth
agent-browser set media dark          # Dark color scheme
```

## Cookies & Storage

```bash
# Cookies
agent-browser cookies             # Get all cookies
agent-browser cookies set name val# Set cookie
agent-browser cookies clear       # Clear all cookies

# Local Storage
agent-browser storage local       # Get all localStorage
agent-browser storage local key   # Get specific key
agent-browser storage local set k v  # Set value
agent-browser storage local clear # Clear localStorage

# Session Storage
agent-browser storage session     # Same commands for sessionStorage
```

## Network Control

```bash
agent-browser network route "**api**"  # Intercept requests
agent-browser network route "**ads**" --abort  # Block requests
agent-browser network route "**api/data" --body '{"mock":true}'  # Mock response
agent-browser network unroute     # Remove all routes
agent-browser network requests    # View tracked requests
agent-browser network requests --filter api  # Filter requests
```

## Best Practices

### 1. Use Snapshot-Based Workflow

Always get a snapshot before interacting:

```bash
agent-browser open https://example.com
agent-browser snapshot -i --json   # Get interactive elements
# Parse the JSON to find target refs
agent-browser click @e2            # Use ref from snapshot
```

### 2. Wait for Page State

After navigation or actions that trigger page changes:

```bash
agent-browser open https://example.com
agent-browser wait --load networkidle
agent-browser snapshot
```

### 3. Handle Dynamic Content

For SPAs or dynamic content:

```bash
agent-browser click @submit-btn
agent-browser wait --text "Success"  # Wait for confirmation
agent-browser snapshot               # Get updated state
```

### 4. Use Interactive Flag for AI

Reduce noise by filtering to interactive elements:

```bash
agent-browser snapshot -i -c  # Interactive + compact
```

### 5. Session Persistence for Auth

Save and restore authentication state:

```bash
# After logging in
agent-browser state save auth.json

# Later, restore auth
agent-browser state load auth.json
```

### 6. Error Handling Pattern

```bash
# Check element exists before action
agent-browser is visible @e2 --json
# Returns {"success":true,"data":true} or false

# Check enabled state
agent-browser is enabled @submit --json
```

## Common Automation Patterns

### Login Flow

```bash
agent-browser open https://app.example.com/login
agent-browser snapshot -i
agent-browser fill @username "user@example.com"
agent-browser fill @password "secret123"
agent-browser click @login-btn
agent-browser wait --url "**/dashboard"
agent-browser state save auth.json  # Save for later
```

### Form Submission

```bash
agent-browser open https://example.com/form
agent-browser snapshot -i
agent-browser fill @name "John Doe"
agent-browser fill @email "john@example.com"
agent-browser select @country "United States"
agent-browser check @terms
agent-browser click @submit
agent-browser wait --text "Thank you"
```

### Data Scraping

```bash
agent-browser open https://example.com/products
agent-browser snapshot --json > page1.json
agent-browser get text ".product-title" --json
agent-browser get count ".product-item"
```

### Multi-Page Navigation

```bash
agent-browser open https://example.com
agent-browser snapshot -i
agent-browser click @next-page
agent-browser wait --load networkidle
agent-browser snapshot -i  # Get new page state
```

## CLI Options Reference

| Option | Description |
|--------|-------------|
| `--session <name>` | Use isolated session |
| `--json` | JSON output for agents |
| `--full, -f` | Full page screenshot |
| `--name, -n` | Locator name filter |
| `--exact` | Exact text match |
| `--headed` | Show browser window |
| `--debug` | Debug output |

## Architecture Notes

agent-browser uses a client-daemon architecture:
1. **Rust CLI** - Fast native binary for command parsing
2. **Node.js Daemon** - Manages Playwright browser instance
3. **Fallback** - Node.js direct if native unavailable

The daemon persists between commands for fast subsequent operations.
