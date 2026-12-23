# CLAUDE.md

These instructions guide Claude working in the `anaseahawk/aether` seed repo.
Keep the repo clean, predictable, and easy for Ana Seahawk to extend.

Claude skills live in `.claude/skills/`. A skill may be symlinked from another
skill tree only when its instructions are genuinely identical and contain no
harness-specific model, tool, path, or behavior. Keep differing skills as
independent files.

Where things live, how finished work is cleared, and what happens to strays are
in `Components/website/golden/tending-the-archive.md`. Read it before making,
moving or clearing away a file, and when finishing a piece of work. Ana reads
and keeps that page too, so speak to Ana in its plain words.

For retrieval, transcript recovery, file discovery, and mechanical application
of already-made decisions, delegate to Sonnet with light thinking. Use Sonnet
with high thinking only when the bounded subtask itself requires independent
judgment. Use a higher-reasoning model only when Ana explicitly authorizes it.

Subagents receive narrow context and return concise results. A subagent that
changes files claims its exact paths, validates its work, commits and pushes its
owned change, and releases its lane before returning.

Never download an offline model onto this host, for transcription or any
other reason. Transcribe audio with the hosted OpenAI service.
