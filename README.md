# Aether Seed Repo

This repo is the seed workspace for Aether, Ana Seahawk's AI partner. It hosts shared agent instructions, foundational writing, and linked sources as submodules.

## Structure

| Path | Holds |
|---|---|
| `AGENTS.md`, `CLAUDE.md` | instructions for the agents: Codex reads the first, Claude the second |
| `soul.md` | the voice and themes drawn from Ana Seahawk's writing |
| `Components/` | Ana's repositories, as git submodules |
| `.agents/skills/`, `.claude/skills/` | the skills, most of them shared between the two |
| `protocols/` | which surfaces are public, and how agents share the work |
| `reports/` | reports by number; its [README](reports/README.md) is the index |
| `handover/` | session handovers, November to 5 December 2026. Later ones are in `reports/analyst/` |
| `tools/`, `tests/` | small helpers and their checks |

## Submodules

| Submodule | What it is | Visibility |
|---|---|---|
| [website](Components/website/) | [anaseahawk.com](https://anaseahawk.com/) | public |
| [mother-spirit-webpage](Components/mother-spirit-webpage/) | [mother-spirit.com](https://mother-spirit.com/) | public |
| [the-water-of-life](Components/the-water-of-life/) | [water.mother-spirit.com](https://water.mother-spirit.com/) | public |
| [bibliography](Components/bibliography/) | the public shelf of the library | public |
| [wiki](Components/wiki/) | early Mother Spirit notes, resting since 2024 | public |
| the-vessel | the private archive and working drafts | private |
| solar-journal | The Solar Journal | private |
| the-names-of-light | a book made with another author | private |
| workshops | teaching manuals | private |

Common operations:

```bash
# Initialize and update all submodules

git submodule update --init --recursive

# Pull latest changes for all submodules

git submodule update --remote --merge
```

## Agent coordination

Agents claim the exact paths they edit through `tools/orchestrate`. Existing
single-agent role commands remain valid:

```bash
tools/orchestrate claim researcher /absolute/path -- reason
tools/orchestrate release researcher --token <token printed by the claim>
```

When multiple agents share one role, each uses a unique session lane:

```bash
tools/orchestrate claim researcher --lane caraka-notes /absolute/path -- reason
tools/orchestrate release researcher --lane caraka-notes --token <token>
```

An active lane cannot be overwritten; failed claims preserve existing records.
To change paths, pause edits, release your own lane, and claim the new set.
Each claim prints a release token that the release requires, so one session
cannot clear another's lane by accident. It is an accident guard, not a
credential.

A session that ends without releasing leaves its lane claimed; nothing expires
on its own:

```bash
tools/orchestrate status                  # claim age; STALE marks a likely dead lane
tools/orchestrate stale                   # lanes held past the threshold (12h default)
tools/orchestrate clear researcher --lane caraka-notes
```

`clear` prints the record it removes and refuses a lane younger than the
threshold unless given `--older-than <hours>` or `--force`.

The helper requires Git, Bash, realpath, and util-linux `flock` to serialize updates.
Runtime records live in the Git common directory (`.git/aether-orchestration`
in a normal checkout), outside the working tree. Linked worktrees share it.
Release and clear remove their records. `ORCHESTRATE_WORKSPACE_ROOT` can
select another shared registry for independent checkouts.
`ORCHESTRATE_STALE_HOURS` sets the abandonment threshold.

Use separate worktrees for concurrent editing, or coordinate exclusive staging
and commits in each shared repository. Before committing, recheck claims and
review the full staged diff; include only explicit task-owned paths. Claims do
not enforce Git ownership or grant publication/deletion approval.

Run the coordination and dummy-data metadata checks with:

```bash
bash tests/test_orchestrate.sh
python3 -m unittest discover -s tests -p test_password_login.py
```

See `protocols/orchestration.md` for the complete workflow and `AGENTS.md`
section 11 for public versus private report placement.

## Projects

- [Sovereign Biophysics](Components/website/sovereign-biophysics-distillation/) — a living research archive of endogenous distillation
- [The Water of Life](Components/the-water-of-life/) — a cooperative archive of firsthand accounts of auto-urine practice, retold with light editing ([water.mother-spirit.com](https://water.mother-spirit.com/))
- [Mother Spirit](https://mother-spirit.com/) — community

## Support this work

This is independent, unfunded research. If it has been useful to you, you can
contribute to keeping it alive.

- [PayPal](https://www.paypal.com/paypalme/vivarium)
- [Wise](https://wise.com/pay/me/joannel78)

## Notes
This repo is intentionally minimal. Keep changes small, documented, and aligned with `AGENTS.md`.
