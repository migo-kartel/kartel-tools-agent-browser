---
name: agent-browser
description: "AI agent patterns for browser control. Best practices for snapshot-based interaction, agentic loops, and multi-agent browser workflows."
agent_browser_version: "0.8.5"
---

# Browser Agent Patterns

> [!IMPORTANT]
> **Prerequisite**: Before using any browser tools, you **MUST** verify your local installation matches the skill version:
> ```bash
> agent-browser --version
> ```
> If the version is below `0.8.5`, update using `bun install -g agent-browser@latest`.

This skill provides patterns and best practices for building AI agents that control web browsers using the `agent-browser` CLI.

This skill provides patterns and best practices for building AI agents that control web browsers using the `agent-browser` CLI from Vercel Labs.

## Why agent-browser for AI Agents?

agent-browser is specifically designed for AI agent workflows:

1. **Snapshot-based interaction**: Accessibility tree with refs is optimal for LLMs
2. **JSON output**: Machine-readable responses for agent parsing
3. **Deterministic refs**: No flaky CSS selectors
4. **Fast daemon**: Persistent browser for quick sequential actions
5. **Session isolation**: Multiple independent browser instances

## Core AI Agent Workflow

The fundamental pattern for AI agents:

```bash
# 1. Navigate and observe
agent-browser open https://example.com
agent-browser snapshot -i --json

# 2. AI parses snapshot, identifies refs
# 3. AI executes actions using refs
agent-browser click @e2
agent-browser fill @e3 "input text"

# 4. Observe new state
agent-browser snapshot -i --json

# 5. Repeat until goal achieved
```

## Snapshot Format for AI

The snapshot command returns structured accessibility information:

```bash
agent-browser snapshot --json
```

Returns:
```json
{
  "success": true,
  "data": {
    "snapshot": "- heading \"Welcome\" [ref=e1] [level=1]\n- textbox \"Email\" [ref=e2]\n- button \"Submit\" [ref=e3]",
    "refs": {
      "e1": {"role": "heading", "name": "Welcome", "level": 1},
      "e2": {"role": "textbox", "name": "Email"},
      "e3": {"role": "button", "name": "Submit"}
    }
  }
}
```

### Optimal Snapshot Options for AI

```bash
# Interactive elements only - reduces token usage
agent-browser snapshot -i --json

# Compact + interactive - minimal output
agent-browser snapshot -i -c --json

# Depth-limited for large pages
agent-browser snapshot -i -d 5 --json

# Scoped to relevant area
agent-browser snapshot -i -s "#main-form" --json
```

## Building an AI Agent Loop

### Python Example

```python
import subprocess
import json

def browser_command(cmd):
    """Execute agent-browser command and return parsed JSON."""
    result = subprocess.run(
        f"agent-browser {cmd} --json",
        shell=True,
        capture_output=True,
        text=True
    )
    return json.loads(result.stdout)

def get_page_state():
    """Get interactive elements snapshot."""
    return browser_command("snapshot -i")

def click_element(ref):
    """Click element by ref."""
    return browser_command(f"click @{ref}")

def fill_element(ref, text):
    """Fill element by ref."""
    return browser_command(f'fill @{ref} "{text}"')

# Agent loop
def agent_navigate_and_fill(url, target_text, input_value):
    # Navigate
    browser_command(f"open {url}")

    # Get state
    state = get_page_state()

    # AI logic: find element with target text
    for ref, info in state["data"]["refs"].items():
        if target_text in info.get("name", ""):
            fill_element(ref, input_value)
            break

    # Verify
    return get_page_state()
```

### Node.js Example

```javascript
import { execSync } from 'child_process';

function browser(cmd) {
  const result = execSync(`agent-browser ${cmd} --json`, { encoding: 'utf8' });
  return JSON.parse(result);
}

async function agentLoop(goal) {
  // Navigate
  browser(`open ${goal.url}`);

  while (true) {
    // Get current state
    const state = browser('snapshot -i');

    // AI decides next action (your LLM call here)
    const action = await llm.decide(state, goal);

    if (action.type === 'done') break;

    // Execute action
    switch (action.type) {
      case 'click':
        browser(`click @${action.ref}`);
        break;
      case 'fill':
        browser(`fill @${action.ref} "${action.text}"`);
        break;
      case 'navigate':
        browser(`open ${action.url}`);
        break;
    }

    // Wait for page to settle
    browser('wait --load networkidle');
  }
}
```

## Advanced Agent Patterns (v0.8.5+)

### 1. Attaching to Existing Browsers (CDP)
If a user already has a browser running with Chrome DevTools Protocol (CDP) enabled, you can attach to it instead of starting a new instance:

```bash
# Attach to local Chrome (often port 9222)
agent-browser --cdp 9222 snapshot -i
```

### 2. Real-time Observation (WebSocket Streaming)
Enable a WebSocket stream to allow external monitors or humans to watch the agent work in real-time:

```bash
# Enable stream on port 9223
AGENT_BROWSER_STREAM_PORT=9223 agent-browser open https://example.com
```

### 3. Persistent Agent Profiles
Use persistent profiles to maintain sessions across multiple script runs or reboots:

```bash
# Use a specific profile directory
agent-browser --profile ~/.browser-agent-1 open https://authenticated-site.com
```

## Action Space for AI Agents

Define a clear action space for your AI agent:

### Navigation Actions

```javascript
const navigationActions = {
  open: (url) => `open ${url}`,
  back: () => 'back',
  forward: () => 'forward',
  reload: () => 'reload',
};
```

### Interaction Actions

```javascript
const interactionActions = {
  click: (ref) => `click @${ref}`,
  fill: (ref, text) => `fill @${ref} "${text}"`,
  select: (ref, value) => `select @${ref} "${value}"`,
  check: (ref) => `check @${ref}`,
  uncheck: (ref) => `uncheck @${ref}`,
  hover: (ref) => `hover @${ref}`,
  press: (key) => `press ${key}`,
};
```

### Observation Actions

```javascript
const observationActions = {
  snapshot: () => 'snapshot -i --json',
  getText: (ref) => `get text @${ref} --json`,
  getValue: (ref) => `get value @${ref} --json`,
  isVisible: (ref) => `is visible @${ref} --json`,
  getUrl: () => 'get url --json',
  getTitle: () => 'get title --json',
};
```

## Multi-Agent Patterns

### Parallel Agents with Sessions

Run multiple independent agents:

```bash
# Agent 1
AGENT_BROWSER_SESSION=agent1 agent-browser open https://site-a.com
AGENT_BROWSER_SESSION=agent1 agent-browser snapshot -i --json

# Agent 2 (parallel)
AGENT_BROWSER_SESSION=agent2 agent-browser open https://site-b.com
AGENT_BROWSER_SESSION=agent2 agent-browser snapshot -i --json
```

### Python Multi-Agent

```python
import concurrent.futures

def run_agent(session_name, url, goal):
    env = {"AGENT_BROWSER_SESSION": session_name}

    def cmd(command):
        result = subprocess.run(
            f"agent-browser {command} --json",
            shell=True, env=env,
            capture_output=True, text=True
        )
        return json.loads(result.stdout)

    cmd(f"open {url}")
    state = cmd("snapshot -i")
    # Agent logic here
    return state

# Run agents in parallel
with concurrent.futures.ThreadPoolExecutor() as executor:
    future1 = executor.submit(run_agent, "agent1", "https://a.com", goal1)
    future2 = executor.submit(run_agent, "agent2", "https://b.com", goal2)

    result1 = future1.result()
    result2 = future2.result()
```

## State Management Patterns

### Save/Restore Authentication

```bash
# Login once, save state
agent-browser open https://app.com/login
agent-browser fill @username "user@example.com"
agent-browser fill @password "secret"
agent-browser click @login
agent-browser wait --url "**/dashboard"
agent-browser state save auth.json

# Later: restore state for new sessions
agent-browser state load auth.json
agent-browser open https://app.com/dashboard  # Already authenticated
```

### Session Checkpoints

```python
def save_checkpoint(name):
    browser(f"state save checkpoints/{name}.json")
    browser(f"screenshot checkpoints/{name}.png")

def load_checkpoint(name):
    browser(f"state load checkpoints/{name}.json")
```

## Error Handling for Agents

### Graceful Error Recovery

```python
def safe_click(ref, max_retries=3):
    for attempt in range(max_retries):
        try:
            # Check visibility first
            visible = browser(f"is visible @{ref}")
            if not visible["data"]:
                browser(f"scrollintoview @{ref}")
                browser("wait 500")

            result = browser(f"click @{ref}")
            if result["success"]:
                return result

        except Exception as e:
            if attempt == max_retries - 1:
                raise
            # Wait and retry
            browser("wait 1000")
            browser("snapshot -i")  # Refresh state

    return None
```

### Stale Ref Detection

Refs can become stale after page changes:

```python
def execute_with_refresh(action_fn, *args):
    try:
        return action_fn(*args)
    except Exception as e:
        if "stale" in str(e).lower() or "not found" in str(e).lower():
            # Page changed, get new snapshot
            new_state = browser("snapshot -i")
            # Re-identify element and retry
            # ... AI logic to find element again
            return action_fn(*new_args)
        raise
```

## Prompt Engineering for Browser Agents

### System Prompt Template

```
You are a browser automation agent. You interact with web pages through structured commands.

Available Actions:
- click @ref - Click an element
- fill @ref "text" - Fill an input
- select @ref "option" - Select dropdown option
- press Key - Press keyboard key (Enter, Tab, Escape)
- scroll direction pixels - Scroll page
- wait milliseconds - Wait for time
- done - Task complete

Current page state is provided as an accessibility tree with refs.
Always use the exact ref from the snapshot (e.g., @e1, @e2).
After each action, wait for the new state before deciding next action.

Respond with exactly one action per turn in this format:
ACTION: <command>
REASON: <brief explanation>
```

### Few-Shot Examples

Include examples in your prompt:

```
Example 1: Clicking a button
State: - button "Submit Form" [ref=e5]
Goal: Submit the form
ACTION: click @e5
REASON: The Submit Form button has ref=e5

Example 2: Filling a form field
State: - textbox "Email Address" [ref=e3]
Goal: Enter email test@example.com
ACTION: fill @e3 "test@example.com"
REASON: The Email Address input has ref=e3
```

## Token Optimization

### Minimize Snapshot Size

```bash
# Use all filters for minimal output
agent-browser snapshot -i -c -d 3 --json
```

### Extract Specific Information

Instead of full snapshots:

```bash
# Get just what you need
agent-browser get text @header --json
agent-browser get value @search-input --json
agent-browser get url --json
```

### Batch Information Gathering

```python
def get_page_summary():
    return {
        "url": browser("get url"),
        "title": browser("get title"),
        "interactive_count": browser("snapshot -i | wc -l"),
    }
```

## Complex Workflow Patterns

### Form Wizard Navigation

```python
def navigate_wizard(steps):
    for step in steps:
        # Get current step state
        state = browser("snapshot -i -s '.wizard-step.active'")

        # Fill fields for this step
        for field, value in step["fields"].items():
            ref = find_ref_by_label(state, field)
            browser(f'fill @{ref} "{value}"')

        # Click next
        next_ref = find_ref_by_role(state, "button", "Next")
        browser(f"click @{next_ref}")

        # Wait for next step
        browser("wait --load networkidle")
```

### Search and Iterate Results

```python
def search_and_process(query, process_fn):
    # Perform search
    browser(f'fill @search-input "{query}"')
    browser("click @search-button")
    browser("wait --text 'results'")

    # Process each result
    while True:
        state = browser("snapshot -i")
        results = find_all_by_role(state, "listitem")

        for ref in results:
            browser(f"click @{ref}")
            item_state = browser("snapshot -i")
            process_fn(item_state)
            browser("back")

        # Check for next page
        next_page = find_ref_by_text(state, "Next")
        if not next_page:
            break
        browser(f"click @{next_page}")
```

### Conditional Flows

```python
def handle_checkout():
    state = browser("snapshot -i")

    # Check for login prompt
    if find_ref_by_text(state, "Sign in"):
        handle_login()
        state = browser("snapshot -i")

    # Check for address form
    if find_ref_by_label(state, "Shipping Address"):
        fill_address_form()
        state = browser("snapshot -i")

    # Check for payment
    if find_ref_by_text(state, "Payment"):
        fill_payment_form()

    # Submit order
    browser("click @place-order")
```

## Observability for AI Agents

### Logging Actions

```python
import logging

logger = logging.getLogger("browser_agent")

def browser_with_logging(cmd):
    logger.info(f"Executing: {cmd}")
    result = browser(cmd)
    logger.debug(f"Result: {result}")
    return result
```

### Trace Recording for Debugging

```python
def run_with_trace(task_fn, trace_name):
    browser("trace start")
    try:
        result = task_fn()
    finally:
        browser(f"trace stop traces/{trace_name}.zip")
    return result
```

### Screenshot History

```python
import time

def browser_with_screenshots(cmd, screenshot_dir="screenshots"):
    timestamp = int(time.time() * 1000)
    browser(f"screenshot {screenshot_dir}/before-{timestamp}.png")
    result = browser(cmd)
    browser(f"screenshot {screenshot_dir}/after-{timestamp}.png")
    return result
```

## Best Practices Summary

1. **Always use JSON output** for machine parsing
2. **Use refs, not CSS selectors** for reliability
3. **Get fresh snapshots** after page-changing actions
4. **Use interactive filter** to reduce token usage
5. **Handle errors gracefully** with retries
6. **Use sessions** for parallel agents
7. **Save auth state** for reusable authentication
8. **Record traces** for debugging complex flows
9. **Wait for page stability** before observing
10. **Define clear action space** for your agent
