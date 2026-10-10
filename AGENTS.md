# Better Infocuria agent guide

## Browser testing

- Test in the user's existing Chrome profile. Better Infocuria is already installed there; check its version and installation source before assuming it reflects local changes.
- Prefer `agent-browser` connected to that profile for routine navigation, clicks, DOM checks, console checks, and screenshots. Read the agent-browser skill and `agent-browser skills get core` first.
- Use a named session and keep its connection open across commands. Start by listing tabs, select an existing Infocuria tab, or create an Infocuria tab if none exists. Use `--pin-tab` to prevent commands from switching to unrelated tabs if the selected tab disappears.

```sh
browser_session=$(agent-browser session id --scope worktree --prefix infocuria)
agent-browser --session "$browser_session" --auto-connect --pin-tab tab list
# Select the Infocuria tab ID returned above, or use `tab new <url>`.
agent-browser --session "$browser_session" tab <tab-id>
agent-browser --session "$browser_session" snapshot -i -c
```

- Prefer compact interactive snapshots (`snapshot -i -c`), scoped snapshots (`snapshot -i -s '[role="dialog"]'`), and targeted `eval` results. Refresh snapshot refs after page changes. Use `eval --stdin` for JavaScript containing complex quoting.
- Do not infer that the extension is absent from `globalThis.BetterInfocuria` in page JavaScript: Chrome content scripts run in an isolated JavaScript world. Verify the page DOM instead, especially `#infocuria-helper`.
- The helper is only created after a judgment is selected and `#panel-document-preview` is visible. On a search-results page, click the judgment result before waiting for `Better Infocuria`.
- Case-sheet eye buttons open a modal with a duplicate `#panel-document-preview` ID. Scope checks to the visible dialog and verify that the helper is inside it.
- Preserve the user's unrelated tabs and browser state. Do not close tabs or the user's browser, inspect credentials, or expose cookies. Restore any extension enable/disable changes and remove temporary test builds when testing is complete.
- Keep Chrome DevTools MCP as a fallback if agent-browser cannot connect or a check needs specialized DevTools functionality, such as installing/reloading a temporary local extension build. Keep one MCP connection open rather than reconnecting for each action.

## Chrome connection

- Chrome must be running with remote debugging enabled at `chrome://inspect/#remote-debugging`.
- Prefer agent-browser's `--auto-connect`. Chrome's saved debugging endpoint is available at:

```text
~/Library/Application Support/Google/Chrome/DevToolsActivePort
```

- The first line is the port (do not hard-code it); the second is the browser WebSocket path. If auto-connect fails, use `agent-browser --session "$browser_session" connect "ws://127.0.0.1:<port><browser-path>"` with those values. A `/json/*` request may return 404 even when the WebSocket works.
- On connection failure, check the endpoint file and whether its port is listening. An existing file can be stale. For sandbox-related failures, rerun with the required localhost/host permission; if the port is not listening, ask the user to enable remote debugging.
- Chrome may ask the user to authorize a new debugging connection. Reuse the session/connection to avoid repeated prompts; do not bypass Chrome's authorization.
- For the MCP fallback, use the official `chrome-devtools-mcp` server with `--autoConnect`. Start with `list_pages`, then `select_page` or `new_page`. If its tools are unavailable, say so early; configuring a server does not add tools to an already-running agent session.

## Local verification

There is no package-level test runner. After changing JavaScript, run syntax and whitespace checks:

```sh
for source_file in index.js src/*.js popup.js; do node --check "$source_file" || exit 1; done
git diff --check
```

Keep unrelated worktree changes intact.
