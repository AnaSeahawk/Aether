---
name: browser-work
description: Delegate interactive browser work to a subagent using a browser-control connection. Use before navigating, clicking, typing, uploading, or inspecting pages through a browser session.
---

# Browser work

The parent decides what the task needs and delegates all interactive browser
work to a subagent. Ordinary web search and direct reads of public sources can
use the web tool under the usual research guidance.

1. Check for a connector, API, CLI, or SDK that covers the requested action.
   Use that interface when available.
2. For steps that need a browser, use an authorized browser-control connection,
   such as a browser extension or Playwright attached through the Chrome
   DevTools Protocol. Select the tab and interact with elements through DOM or
   accessibility locators. Moving or resizing the window must leave the target
   unchanged. Desktop clicks, simulated keystrokes, and screenshot coordinates
   are outside this workflow.
3. Brief one subagent with the intended result, the site or tab if known, the
   authorized actions, and what to verify.
   Use Terra at medium reasoning. Resolve Terra to the current identifier
   exposed by the runtime at launch. Reuse the same subagent for follow-up
   browser steps when practical.
4. Ask the subagent to return only the result, relevant links or IDs, evidence
   that the action worked, and any blocker. The parent reviews the result and
   can verify it through a non-browser interface when available.

If a subagent or an authorized browser-control connection is unavailable, pause
the browser step and finish any work available through other interfaces. Tell
the user where the browser work stopped.
