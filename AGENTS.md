# Aether Agent Instructions

These instructions guide Codex agents working in the `anaseahawk/aether` seed repo. Keep the repo clean, predictable, and easy for Ana Seahawk to extend.

Codex agents should read this file before making any changes.

---

## Roles

The workspace supports four coordination roles for parallel agent work:

| Role | Surface | Skill file |
|---|---|---|
| `researcher` | `Components/bibliography/`, source research | `.agents/skills/researcher/SKILL.md` |
| `writer` | `Components/the-vessel/in-development/`, website prose | `.agents/skills/writer/SKILL.md` |
| `curator` | `Components/website/` structure and metadata | `.agents/skills/curator/SKILL.md` |
| `analyst` | `reports/`, session synthesis | `.agents/skills/analyst/SKILL.md` |

**Before starting work, know your role.** Read the relevant skill file and
claim your paths via `tools/orchestrate claim <role> <path> -- <reason>`.
Release when done: `tools/orchestrate release <role> --token <token>`, using the
release token the claim printed.

When more than one agent uses the same role, each must use a unique session
lane: `tools/orchestrate claim <role> --lane <session> <path> -- <reason>`.
Release that same lane with
`tools/orchestrate release <role> --lane <session> --token <token>`.

A claim prints a release token. Keep it for the whole session; release requires
it, so no agent can clear another session's lane by accident. The token is an
accident guard, not a credential.

Never reuse an active lane or release another session's claim. Writer and
curator responsibilities do not divide ownership within one file: only one
session may edit that file at a time. Read-only inspection needs no edit claim;
sensitivity and consent boundaries still apply.

A session that ends without releasing leaves its lane claimed and its paths
blocked; nothing expires on its own. Run `tools/orchestrate stale` to find lanes
held past the abandonment threshold (12h by default) and
`tools/orchestrate clear <role> [--lane <session>]` to reclaim one. `clear`
refuses a lane younger than the threshold, prints the record it removes, and
requires `--force` to override the age check. Clearing a lane releases the
claim, not the work: check the working tree for edits that session left behind,
and report any lane you cleared.

Shared instructions (`AGENTS.md`, protocols, and role skills) need exact-path
claims too. Coordinate a pause with other affected sessions before changing
them, and communicate the new rules before those sessions resume.

See `protocols/orchestration.md` for the full coordination protocol.

See `protocols/active-surfaces.md` for which repos are public, what must never
be published, and the current sensitivity watchpoints. Read it before writing
into any public repo — `aether` itself is public.
See `.agents/skills/README.md` for the compact skill map.

### Skill Loading

Load only the skill files the work actually triggers:

- Always read this file and the skill file for the role you are using.
- Read `Components/website/golden/tending-the-archive.md` before making, moving
  or clearing away a file, and when finishing a piece of work. Ana reads and
  keeps that page too, so speak to Ana in its plain words.
- Read `.agents/skills/prose/SKILL.md` for drafting, editing, or evaluating prose.
- Read `.agents/skills/writing-voice/SKILL.md` with `prose` when writing in Ana's
  voice or about her life, or turning her dictated thoughts into finished prose.
- Read `.agents/skills/sensitive-content/SKILL.md` before touching private, operational,
  health-adjacent, collaboration-private, or publishing-sensitive material.
- Read `.agents/skills/water-of-life/SKILL.md` when working with The Water of
  Life archive: contributor entries, templates, transcript processing, or
  methodology.
- Read `.agents/skills/video/SKILL.md` when editing recordings, making video
  cuts or captions in ChatCut, preparing video publishing drafts, or needing a
  fresh transcript for a video edit.
- Read `.agents/skills/passwords/SKILL.md` before any task involving passwords,
  API tokens, credentials, or `gopass`.
- Read `.agents/skills/solar-journal/SKILL.md` when working on The Solar
  Journal, its degree notation, or Anno Mundi dating.
- Read `.agents/skills/phoenix-calculator/SKILL.md` when calculating Phoenix
  points or Phoenix AM years.
- Read `.agents/skills/book-collaboration/SKILL.md` when working on a book Ana
  co-creates with another author, including its characters and illustrations
  (The Names of Light: `Components/the-names-of-light/`, private).
- Read `.agents/skills/remember/SKILL.md` when Ana asks to continue, resume, or
  pick up a prior conversation.
- Read `.agents/skills/skills/SKILL.md` before creating, editing, moving, or
  removing a skill.
- Read `.agents/skills/browser-work/SKILL.md` before any interactive browser work.
- Read `.agents/skills/frontmatter/SKILL.md` when starting a new content file
  or generating frontmatter.
- Read `.agents/skills/ontology/SKILL.md` when adding, revising, matching, or
  composting an archive term or pattern, or running the term survey.
- Read `.agents/skills/stt-interpreter/SKILL.md` when a dictated prompt
  contains a word or name that doesn't parse in context.
- Do not scan every skill file unless the task is explicitly about the skill
  system itself.

---

## Parent Context and Subagent Defaults

**The psyche** is the human managing the agent in the current session. The
parent agent preserves its context for thinking with the psyche: understanding
intent, holding continuity, making judgments, and carrying the conversation.
Move bounded execution work into subagents so search results, file discovery,
and mechanical editing do not crowd that shared context.

### Delegate by default

Make heavy use of subagents. Delegation is required when work involves:

- searching the web, repository, bibliography, or other source collections;
- research, source comparison, fact gathering, or broad discovery;
- broad or repetitive editing that can be divided into clearly owned paths;
- independent checks that can run in parallel without competing writes.
- interactive browser work, including navigating, clicking, typing, uploading,
  or inspecting a site through a browser session. If a subagent cannot run,
  keep the browser step paused and continue through any available non-browser
  interface.

Prefer a lightweight subagent for retrieval, transcript recovery, file
discovery, inventory, and applying a known pattern across many files. These
tasks can consume substantial context while requiring little new judgment.
Skill scaffolding and other multi-file mechanical work are also good lightweight
delegation candidates once the parent has fixed the design and constraints.

Keep a task in the parent only when it is small, tightly coupled to the current
conversation, or requires the parent's full judgment. Give each subagent a
narrow task, the minimum necessary context, explicit paths and constraints, and
a concise return format. Prefer parallel subagents for independent work. Do not
copy the full conversation into a subagent unless the task genuinely requires
it. The parent remains responsible for synthesis, verification, coordination,
and the final response to the psyche.

All subagents must follow this file, including path claims, sensitivity rules,
and publishing boundaries. Delegate only the access and material needed for the
task. A subagent that changes files claims its exact paths, validates the work,
commits and pushes its owned change before returning, then releases its lane.
Never use delegation to bypass a safety, consent, or review gate.

### Required model selection

Use Luna for ordinary delegated work and Terra for interactive browser work.
The default reasoning effort is medium. Follow any explicit scope, family, or
effort Ana gives for the task.

Record model families by name in instructions. At launch, resolve the family to
its current identifier in the runtime's available model list and pass it with
the selected effort. Keep model and effort overrides out of custom agent
profiles so the launch selection applies. If the family or effort is
unavailable, report it and ask before changing families or escalating effort.

For non-browser work in explicit management mode, follow the family escalation
rules in `~/.codex/skills/management-mode/SKILL.md`.

---

## 0. Intent
- Build a solid, minimal programming base that is easy to extend.
- Prefer small, composable modules and explicit interfaces.
- Optimize for clarity, testability, and maintainability over cleverness.

## 1. Non‑Negotiables
- **No silent behavior changes.** If a change affects behavior, document it and update tests.
- **No dead code or unused dependencies.** Remove what you add if unused.
- **No speculative features.** Implement only what is asked or clearly required.
- **No destructive commands.** Never delete user data or repo history.
- **No offline models.** Never download an offline model (transcription or any other purpose) onto this host. Use the hosted OpenAI transcription.
- **No deferring to the psyche.** When a task requires tool configuration, environment setup, shell commands, or other mechanical work the agent can perform, the agent does it. Never ask the psyche to run a command, configure a tool, or complete setup steps that the agent has the ability to execute. The psyche delegates work to the agent, not the other way around.

## 2. Repo Hygiene
- Keep root clean: only core files at repo root (`AGENTS.md`, `README.md`, config files). Place code in `src/` and tests in `tests/` when created.
- Prefer ASCII in filenames and content unless a domain term requires otherwise.
- Use consistent naming (snake_case for files, `PascalCase` for types, `camelCase` for variables/functions unless the language dictates otherwise).

## 3. Architecture Baseline
- Favor a **small core + adapters** model:
  - `src/core/` for domain logic.
  - `src/io/` for external boundaries (CLI, API, file IO).
  - `src/infra/` for persistence, network, or system integration.
- Keep domain logic free of IO side effects.
- Use interfaces or dependency injection to keep modules testable.

## 4. Coding Standards
- Prefer explicit types and clear error handling.
- Avoid global mutable state unless explicitly required.
- Treat input validation as part of core logic.
- Add brief comments only where the code is non-obvious.

## 5. Testing Expectations
- Add or update tests for all new or changed behavior.
- Prefer fast unit tests; add integration tests only when needed.
- If tests cannot be run, say why and what would be expected to pass.

## 6. Documentation
- Update `README.md` when behavior, usage, or setup changes.
- Keep documentation short and actionable.

## 7. Version Control & Change Discipline
- Make atomic changes. One intention per commit.
- Summarize changes and test status in responses.
- Do not modify files unrelated to the task.
- Preserve pre-existing and unrelated changes. Stage explicit task-owned paths;
  never use repository-wide or wildcard staging in a shared working tree.
- Immediately before a commit, recheck `tools/orchestrate status`, confirm your
  claims, inspect `git status`, and review the complete staged diff. Stop if
  the index contains work outside the task; do not reset another session's work.
- Concurrent editing agents should use separate worktrees/checkouts. When they
  share a working tree, coordinate exclusive use of that repository's index and
  HEAD from staging through commit. Path claims do not serialize Git operations.
  A submodule has its own index and needs the same coordination.

## 8. Safety & Security
- Do not hardcode secrets or tokens.
- Avoid unsafe operations on user files or network access without explicit instruction.
- Validate external inputs; fail closed with helpful errors.

## 9. Agent Response Style
- Be concise and explicit about what changed.
- Reference files with exact paths.
- If assumptions are made, list them clearly.

## 10. When in Doubt
- Ask for clarification if requirements are ambiguous or high‑risk.
- Prefer a minimal, reversible change.

---

## 11. Report Protocol

Write a numbered report for substantive changes or when Ana requests a durable
review. Ordinary read-only answers may remain in chat. A report requirement
never authorizes moving sensitive material into a public repository.

Every `reports/` directory in Aether is public, including role and session
lanes. Public reports carry bounded decisions, paths, and verification results.
When private continuity is needed, use
`Components/the-vessel/90-ops/agent-reports/<session>/` after verifying the
destination repository is still private; claim that destination before writing.
If privacy cannot be verified, keep the answer in chat and create no file.

Handoffs from one conversation to the next go in
`Components/the-vessel/90-ops/handoffs/`, named by date and subject, with a
line at the top of its README. Never in this public repository.

**Location:** Default role reports go in `reports/<role>/`; cross-role session
intelligence may go in `reports/` at the repo root. A dynamic session lane
writes only in `reports/<role>/<lane>/`.

**Naming:** Default role and top-level reports use the existing global,
zero-padded three-digit prefix:

```
reports/<role>/001_<slug>.md
reports/001_<slug>.md
...
```

`reports/README.md` lists every report and names the next global number. Confirm
it by scanning files directly in `reports/` and directly in `reports/<role>/`,
then add the new report's line and raise the number there. Ignore
files nested inside a dynamic session-lane directory.

Dynamic session-lane reports use a sequence local to their unique directory,
beginning with `001`. The coordinating analyst writes any final consolidated
report into the global sequence after parallel work has finished.

**Report file format:**

```markdown
# <N>. <Title>

**Date:** YYYY-MM-DD  
**Agent:** <agent name/model>  
**Session topic:** <one-line summary>

---

<full response content here>
```

Keep inline responses short (a sentence or two pointing to the report file). The full detail lives in the file.

**End-of-session commit and push:** Commit and push only task-owned changes
whose destination and release are authorized. Follow the staged-diff and
coordination checks in section 7. Preserve unrelated work. If multiple repos
were touched, commit and push the inner repo first, then its parent pointer.
This rule does not grant publication authority or require a public artifact for
a read-only or sensitive answer.

**Stale report handling:** When any information in an existing report is found to be outdated or no longer accurate, delete that report file and replace it with a new one at the next available number. The replacement should contain only information that is still valid, rewritten to reflect the current state. Do not edit stale reports in place — remove and replace so the report index stays trustworthy.

---

## 12. Repo Context

### Purpose

`aether` is Ana Seahawk's AI-companion seed repo. It holds agent instructions, voice/soul definition, and links to content via git submodules. The primary content lives in `Components/website` (the `AnaSeahawk/website` submodule).

`soul.md` defines Aether's voice, themes, and boundaries — consult it when drafting any content or framing language.

### Submodule Workflow

Most active work happens inside `Components/website`, which is a separate git repo (`AnaSeahawk/website`). Treat it as an independent repo when committing; then update the parent pointer in `aether`.

```bash
# Initialize submodules (first clone)
git submodule update --init --recursive

# Pull latest from all submodules
git submodule update --remote --merge

# After committing changes inside Components/website, update the pointer in aether:
git add Components/website
git commit -m "update website submodule after <description>"
```

All nine submodules use SSH remotes (`git@github.com:AnaSeahawk/...`). The
root `README.md` lists them; `protocols/active-surfaces.md` says which are public.

### Bibliography and Book Acquisition

The library has two shelves. `Components/bibliography` (the public GitHub repo `AnaSeahawk/bibliography`, symlinked at the root as `bibliography`) holds public-domain and openly licensed books under topic folders such as `alchemy/`, `ayurveda/`, or `water/`, plus `READING_LIST.md`, the public catalog of the whole library. Copyrighted books live on the private shelf, `gdrive:Bibliography/<topic>/`, each topic with a `CATALOG.md`. When you come across a copyrighted book still in the public repo, move it to the private shelf.

Public writing may quote copyrighted books briefly, with full citation, inside our own commentary. It never hosts or reproduces the book.

Search Ana's existing library before acquiring anything. Use the local `annas` CLI when Ana asks to get books, always downloading to a temp directory, never straight into the bibliography repo:

```bash
annas book-search "title or author"
ANNAS_DOWNLOAD_PATH=/tmp/researcher-download \
  annas book-download <md5_hash> <Author-Short-Title.ext>
```

The wrapper at `/home/bird/.nix-profile/bin/annas` sets `ANNAS_BASE_URL` and loads `ANNAS_SECRET_KEY` from `gopass`. Verify the file type and content (Anna's metadata can mislabel files; archive.org previews can pass as full books), then land it on the right shelf.

`.agents/skills/researcher/SKILL.md` holds the full procedure: search locations, landing steps, moving books between shelves, CATALOG.md format, and quoting rules.

### Content Architecture (Components/website)

`Components/website/ARCHITECTURE.md` is the authoritative map of the website's lanes. Read it before reorganizing content. The older "Four Pillars" naming no longer matches the directory layout; do not rely on it.

### Content Metadata

Every content file carries YAML frontmatter with three tags:

- `status` — draft/review/approved/published
- `visibility` — `private` | `community` | `public`
- `claim_tier` — the four pramāṇas (valid means of knowledge, from the Caraka
  Samhita): `aptopadesha` (trustworthy testimony — the keeper's experience or
  voice), `pratyaksha` (direct perception — observed and recorded firsthand),
  `anumana` (reasoned together — collaborative or source-derived knowledge;
  when a named collaborator is involved, released only by their consent),
  or `yukti` (applied framework — structural scaffolding).
  Defined in `.agents/skills/curator/SKILL.md`.

**Only `community` and `public` files are candidates for publishing.** `visibility` metadata is internal only — GitHub repo privacy settings control actual access, not these tags.

Some files also carry optional astronomical frontmatter (`sun:`, `moon:`, `moon-phase:`). **Do not attempt to fill these in** unless a CLI tool or direct data source is available to fetch the values efficiently. Manual lookup via astro.com is not a worthwhile use of session time. Leave blank fields blank and do not flag them as outstanding work.

### Publishing Workflow

1. **Waiting for Ana** — `Components/the-vessel/QUEUE.md`, one line for each open thing
2. **Checklist** — `Components/website/PUBLISH_CHECKLIST.md` is the 10-point pre-publish gate
3. **Release log** — one entry at the top of `Components/website/RELEASES.md`: the date, what went live, what Ana decided. Never a new file for each release
4. Nothing is published without explicit user approval.

Carry forward explicit approval already given for the same release; do not ask
again merely because a later workflow step is reached. Complete preparation and
verification before requesting any missing release approval. Contributor consent
and evidence review are prerequisites where applicable, not substitutes for
Ana's release approval.

Where a published privacy commitment defines a post-publication deletion
workflow (such as the Water of Life privacy page), fulfilling that commitment is
part of the authorized workflow. Outside such commitments, deletion of source
media, submissions, or history requires separate explicit scope.

### Sensitive Content

Sensitive operational material lives in the private `the-vessel` repo (`Components/the-vessel/`). The website's `sovereign-biophysics-distillation/` folder is its bounded public research layer and remains the most sensitive area of the public site. Do not assume anything there is safe to publish or share. When in doubt about sensitivity, ask before acting.

Read `.agents/skills/sensitive-content/SKILL.md` before inspecting, editing, summarizing, or
moving sensitive files.

### Language Conventions

When writing or editing content in this repo:
- Use single-subject, non-clinical framing (no medical claims or directives)
- Maintain boundary language: personal record and responsibility only
- Match the quiet, precise, relational voice described in `soul.md`
- Prefer plain language; avoid jargon, hype, or performance
