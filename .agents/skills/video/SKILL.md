---
name: video
description: Use ChatCut for editable video timelines, fresh transcription, captions, exports, and review.
---

# Video work

Load this skill for work involving recordings, video edits, captions, short
cuts, or video publishing drafts.

Invoke the personal `management-mode` skill for every video task. Keep the
main thread's ideas, scope, priorities, quality decisions, approvals, and
coordination in the parent; delegate bounded execution to the least costly
capable worker and stop if the required ChatCut connection is unavailable. For
each new editing task type, the parent proposes the cheapest likely-capable
worker to Ana with a brief rationale, trials that assignment, and records it
in this skill only after the trial succeeds. Do not preassign unvalidated
workers or broaden a successful assignment beyond the task type it proved.

## Editing surface

ChatCut is the sole editing surface for this workflow. Use ChatCut for:

- importing footage into an editable project;
- timeline changes, cuts, trims, reframing, aspect-ratio versions, and short
  clips;
- transcript-aware speech edits and captions on video;
- timeline review, verification, and video, audio, or subtitle exports.

Keep the source media and the editable timeline in ChatCut. Do not use FFmpeg,
`tools/mother_spirit_video`, a local NLE, or a flattened local render as an
editing substitute. If ChatCut tools are unavailable, stop at the connection
blocker and report the exact missing connection or authentication step. Do not
install ChatCut, start authentication, or silently switch editors.

Fresh transcription needed for a ChatCut video edit must use ChatCut's
transcription workflow. Existing timed SRT or transcript files may be read for
review, candidate selection, and editorial planning; do not treat them as
permission to publish or as a replacement for checking the source in ChatCut.

Do not create a separate local transcription workflow for video work.

## Optional audio-first work

Ana may develop an audio-first short or dialogue draft before placing it in
ChatCut. Keep this as planning material until the final editable video exists
in ChatCut. Do not create a local flattened video as the primary deliverable.

## Review and consent

Before anything is posted, review the source against the transcript, the
selected clip window, captions, framing, and the visible ChatCut result.

Any recording with more than one person speaking needs an exact-clip consent
pass before sharing. Mark the work as review candidates only until every
visible or audible collaborator has approved the exact clip, caption, and
platform. First-pass selection avoids process or practice specifics, health or
diagnostic claims, private funding or project-architecture details, and
anything the group has not chosen as shared public language.

Recordings are operational and may be health-adjacent. Read
`.agents/skills/sensitive-content/SKILL.md` before handling them. Nothing is
published without Ana's explicit approval; collaborator consent is necessary
but does not replace that approval.

## Outputs

Keep review candidates private and bounded to the relevant project. A public
or community derivative requires the normal review queue, checklist, consent,
and release approval. Do not delete source media or transcripts outside an
explicit privacy commitment or separate authorization.

## Related skills

- `.agents/skills/sensitive-content/SKILL.md` — privacy and consent boundaries
- `.agents/skills/curator/SKILL.md` — publication and review workflow
- `AGENTS.md` — repository authority and release boundaries
