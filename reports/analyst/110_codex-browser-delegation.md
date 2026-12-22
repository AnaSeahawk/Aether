# 110. Codex browser delegation

**Date:** 2026-12-11  
**Agent:** Codex / GPT-6  
**Session topic:** Add the browser delegation rule to Codex.

---

The Codex `browser-work` skill assigns interactive browser actions to a
subagent. It requires browser-level control with tab and element targeting
independent of window position. Blocked browser steps pause while work through
other interfaces continues.
`AGENTS.md` requires the skill and delegation for interactive browser work.
The browser skill selects Terra at medium reasoning. The parent resolves the
current model identifier at launch. Custom profiles leave model selection to
the launch settings.

The skills and custom role files passed validation. The launcher failed while
loading a Home Manager symlink for the default role. A temporary CLI probe
isolated the failure to the symlink. After the local role files were replaced
with regular files, Terra launched in the active Codex chat at medium reasoning.
