# realtime-channels: lessons

- `listProposalFeedback` registered only `reviewAssignments`; a phase advance publishes `decisionInstance`, so the panel went stale (PR #1815)
- Over-registered mutation channels on a collection delete (PR #1229)
- A manual `invalidate` in `onSuccess` duplicated channel invalidation (PR #1848). `AssignReviewsDialog.tsx` still invalidates `listDecisionReviewAssignments` by hand because neither it nor `assignReviews` registers a channel; the fix is a channel
- Pins reuse the `decisionProposals` channel from `listProposals` (PR #1553)
- `transitionMonitor` relies on synchronous invalidation (PR #1392)
- A fast export broadcast `completed` before the client subscribed; going realtime-only removed polling's self-healing (PR #1750)
- A workflow wrote `processing` without broadcasting, so the client's silence bound became a duration bound (PR #1750)
- Unbounded mutation-id `Set` replaced by a 500-entry FIFO map; registry ref-counting added to avoid hitting the Supabase channel cap (PR #1336)
- A per-profile Liked channel named by the profile id let anyone infer who liked what; it is named by an HMAC instead (PR #2303)
- The job that adds and removes review assignments published nothing, so open review lists kept the old rows; it now publishes `reviewAssignments` after its writes (PR #2985). `listPhaseInvitees` read the phase rules but did not register `decisionInstance` (PR #2960)
- `deletePost` and `deleteProposal` returned other users' bell channels in `_meta.channels`, so a commenter could watch another person's bell; they now publish those bells on the server (PR #3280, #3283 → #3281). Bell read actions refreshed only over HMAC channels and left stale dots without `REALTIME_CHANNEL_SECRET` (PR #3269, #3280 → #3285)
