---
name: video
description: Use ChatCut for editable video timelines, cuts, captions, exports, and review; use the transcription skill only for a standalone timed transcript.
---

# Video work

Load this skill for work involving recordings, video edits, captions, short
cuts, or video publishing drafts.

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

Fresh transcription needed for a ChatCut video edit should use ChatCut's
transcription workflow. Existing timed SRT or transcript files may be read for
review, candidate selection, and editorial planning; do not treat them as
permission to publish or as a replacement for checking the source in ChatCut.

For a standalone timed transcript with no video edit, use the separate
`audio-transcription` skill and its authorization boundary. That skill's local
audio extraction plumbing is not an editing route.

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

- `.agents/skills/audio-transcription/SKILL.md` — standalone timed transcripts
- `.agents/skills/sensitive-content/SKILL.md` — privacy and consent boundaries
- `.agents/skills/curator/SKILL.md` — publication and review workflow
- `AGENTS.md` — repository authority and release boundaries
