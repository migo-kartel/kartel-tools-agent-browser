---
name: agent-browser-debugging
description: "Comprehensive browser debugging and troubleshooting. Tools for console inspection, network monitoring, and trace recording."
agent_browser_version: "0.8.5"
---

# Browser Debugging

> [!IMPORTANT]
> **Prerequisite**: Before using any browser tools, you **MUST** verify your local installation matches the skill version:
> ```bash
> agent-browser --version
> ```
> If the version is below `0.8.5`, update using `bun install -g agent-browser@latest`.

This skill provides comprehensive guidance for debugging web applications and browser automation using the `agent-browser` CLI.

This skill provides comprehensive guidance for debugging web applications and browser automation using the `agent-browser` CLI from Vercel Labs.

## Debug Commands Overview

agent-browser provides several debugging tools:

```bash
agent-browser console              # View console messages
agent-browser errors               # View page errors
agent-browser trace start/stop     # Record browser traces
agent-browser highlight <sel>      # Highlight elements
agent-browser network requests     # View network activity
agent-browser --headed             # Visible browser for debugging
agent-browser --debug              # Enable debug output
```

## Console Debugging

### View Console Messages

```bash
# Get all console messages
agent-browser console

# Clear console messages
agent-browser console --clear
```

Console output includes:
- `console.log()` messages
- `console.warn()` warnings
- `console.error()` errors
- `console.info()` info messages

### Monitor Console in Real-Time

For ongoing debugging, use headed mode:

```bash
agent-browser open https://example.com --headed
# Browser window shows DevTools console
```

## Error Tracking

### View Page Errors

```bash
# Get all JavaScript errors
agent-browser errors

# Clear error log
agent-browser errors --clear
```

Captures:
- Uncaught exceptions
- Promise rejections
- JavaScript runtime errors
- Resource loading failures

### Error Debugging Workflow

```bash
# 1. Open page
agent-browser open https://example.com

# 2. Perform action that might error
agent-browser click @submit-btn

# 3. Check for errors
agent-browser errors

# 4. Get more context
agent-browser console
```

## Trace Recording

Traces capture detailed browser activity for debugging:

### Record a Trace

```bash
# Start recording
agent-browser trace start

# Perform actions
agent-browser open https://example.com
agent-browser click @button
agent-browser fill @input "test"

# Stop and save trace
agent-browser trace stop trace.zip
```

### Trace Contents

Traces include:
- DOM snapshots
- Network activity
- Console logs
- Screenshots at each step
- Timing information

### View Traces

Open trace files in Playwright Trace Viewer:

```bash
npx playwright show-trace trace.zip
```

Or use the online viewer: https://trace.playwright.dev

## Element Highlighting

Visually identify elements on the page:

```bash
# Highlight element (requires headed mode)
agent-browser open https://example.com --headed
agent-browser highlight "#submit-button"
agent-browser highlight @e2
```

Highlighting helps verify:
- Correct element selection
- Element visibility
- Element positioning

## Network Debugging

### View All Requests

```bash
# Get all network requests
agent-browser network requests

# Filter by keyword
agent-browser network requests --filter api
agent-browser network requests --filter graphql
```

### Request Information

Each request shows:
- URL
- Method (GET, POST, etc.)
- Status code
- Response time
- Request/response sizes

### Monitor Specific Endpoints

```bash
# Set up route to intercept
agent-browser network route "**/api/**"

# Perform actions
agent-browser click @load-data

# View intercepted requests
agent-browser network requests --filter api
```

### Debug Failed Requests

```bash
# Check for failed requests
agent-browser network requests --filter error
agent-browser network requests --filter 4   # 4xx errors
agent-browser network requests --filter 5   # 5xx errors
```

## Headed Mode Debugging

Run browser visually for debugging:

```bash
# Open with visible browser
agent-browser open https://example.com --headed
```

Benefits:
- See what the automation sees
- Access browser DevTools (F12)
- Visual confirmation of actions
- Debug complex interactions

### Slow Motion Debugging

Combine with manual observation:

```bash
agent-browser open https://example.com --headed
# Watch the browser, then run commands
agent-browser click @button
# Observe the result visually
```

## Snapshot Debugging

Use snapshots to understand page structure:

### Full Snapshot

```bash
# Complete accessibility tree
agent-browser snapshot
```

### Debug-Focused Options

```bash
# Interactive elements only - find what you can click
agent-browser snapshot -i

# Scoped to specific area
agent-browser snapshot -s "#main-content"

# Limited depth for overview
agent-browser snapshot -d 2

# JSON for programmatic analysis
agent-browser snapshot --json > debug.json
```

### Verify Element Existence

```bash
# Check if element is visible
agent-browser is visible "#submit-button"
agent-browser is visible @e2

# Check element state
agent-browser is enabled @submit
agent-browser is checked @checkbox
```

## Debug Output Mode

Enable verbose debugging:

```bash
# Run command with debug output
agent-browser --debug click @button
```

Debug output includes:
- Command parsing details
- Daemon communication
- Element resolution
- Action execution details

## Screenshot Debugging

Capture visual state for debugging:

```bash
# Current viewport
agent-browser screenshot debug.png

# Full page
agent-browser screenshot debug-full.png --full

# Specific element
agent-browser screenshot @e2 element.png
```

### Visual Regression Debugging

```bash
# Before action
agent-browser screenshot before.png

# Perform action
agent-browser click @submit

# After action
agent-browser screenshot after.png

# Compare images to see changes
```

## State Inspection

### Get Element Details

```bash
# Text content
agent-browser get text @element

# HTML structure
agent-browser get html @element

# Input value
agent-browser get value @input

# Specific attribute
agent-browser get attr @link href
agent-browser get attr @img src

# Bounding box (position and size)
agent-browser get box @element
```

### Page Information

```bash
# Current URL
agent-browser get url

# Page title
agent-browser get title

# Element count
agent-browser get count ".list-item"
```

## Storage Debugging

### Inspect Cookies

```bash
# View all cookies
agent-browser cookies

# Check specific cookie (via JavaScript)
agent-browser eval "document.cookie"
```

### Inspect Storage

```bash
# All localStorage
agent-browser storage local

# Specific key
agent-browser storage local "authToken"

# All sessionStorage
agent-browser storage session
```

## JavaScript Evaluation

Run custom debugging scripts:

```bash
# Check JavaScript state
agent-browser eval "window.location.href"
agent-browser eval "document.readyState"
agent-browser eval "window.myApp.state"

# Debug specific conditions
agent-browser eval "document.querySelectorAll('.error').length"
agent-browser eval "window.localStorage.getItem('debug')"
```

## Common Debugging Scenarios

### Element Not Found

```bash
# 1. Get snapshot to see what's there
agent-browser snapshot

# 2. Check if element is in iframe
agent-browser frame "#iframe-id"
agent-browser snapshot

# 3. Wait for element to appear
agent-browser wait "#dynamic-element"

# 4. Check visibility
agent-browser is visible "#element"
```

### Click Not Working

```bash
# 1. Verify element exists and is visible
agent-browser is visible @button
agent-browser is enabled @button

# 2. Scroll into view
agent-browser scrollintoview @button

# 3. Check for overlays
agent-browser snapshot -i
# Look for modal or overlay elements

# 4. Try with headed mode
agent-browser --headed click @button
```

### Form Submission Fails

```bash
# 1. Check all required fields
agent-browser snapshot -i -s "form"

# 2. Verify input values
agent-browser get value @email
agent-browser get value @password

# 3. Check for validation errors
agent-browser get text ".error-message"

# 4. Monitor network on submit
agent-browser network route "**/api/**"
agent-browser click @submit
agent-browser network requests --filter api
```

### Page Load Issues

```bash
# 1. Check for JavaScript errors
agent-browser errors

# 2. Check console for warnings
agent-browser console

# 3. Wait for specific state
agent-browser wait --load networkidle

# 4. Check network failures
agent-browser network requests --filter error
```

### Authentication Problems

```bash
# 1. Check cookies
agent-browser cookies

# 2. Check localStorage for tokens
agent-browser storage local "token"
agent-browser storage local "auth"

# 3. Verify session state
agent-browser eval "window.isAuthenticated"

# 4. Save/restore auth state
agent-browser state save auth-debug.json
```

## Session Debugging

Debug specific sessions:

```bash
# List all active sessions
agent-browser session list

# Check current session
agent-browser session

# Debug specific session
agent-browser --session agent1 console
agent-browser --session agent1 errors
```

## Performance Debugging

### Timing Analysis

```bash
# Record trace with timing
agent-browser trace start

# Perform actions
agent-browser click @button
agent-browser wait --load networkidle

# Stop and analyze
agent-browser trace stop perf.zip
# Open in trace viewer to see timing
```

### Network Performance

```bash
# View all requests with timing
agent-browser network requests

# Filter slow requests
agent-browser network requests --filter slow
```

## Debugging Best Practices

### 1. Start with Visibility Check

Before any action:
```bash
agent-browser is visible @target
agent-browser is enabled @target
```

### 2. Use Headed Mode for Complex Issues

```bash
agent-browser open https://... --headed
# Observe and interact manually
```

### 3. Record Traces for Flaky Tests

```bash
agent-browser trace start
# Run all actions
agent-browser trace stop flaky-test.zip
```

### 4. Check Console Before and After

```bash
agent-browser console --clear
agent-browser click @action
agent-browser console
```

### 5. Save State for Reproduction

```bash
agent-browser state save before-bug.json
# Can restore later to reproduce
```

### 6. Use JSON Output for Analysis

```bash
agent-browser snapshot --json > state.json
agent-browser network requests --json > network.json
```

## Error Recovery Patterns

### Retry with Wait

```bash
# If click fails, wait and retry
agent-browser wait @button
agent-browser click @button
```

### Scroll and Retry

```bash
agent-browser scrollintoview @element
agent-browser wait 500
agent-browser click @element
```

### Check and Handle Dialogs

```bash
# Dismiss any blocking dialogs
agent-browser dialog dismiss
agent-browser click @button
```

### Refresh and Retry

```bash
agent-browser reload
agent-browser wait --load networkidle
agent-browser snapshot
# Retry action
```
