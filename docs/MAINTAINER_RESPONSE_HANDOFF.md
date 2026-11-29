# Resume after upstream feedback

Checkpoint: 2026-11-29. Work is intentionally stopped pending maintainer feedback.
No monitoring or scheduled PR-response checks were configured for this work.

## Resume request

Read this handoff, DEVELOPMENT_ROADMAP.md and RELEASE_VALIDATION.md. Retrieve the
current comments/reviews on issue #7 and the linked PRs before changing anything.
Treat new maintainer feedback as the current source of truth. Summarize requested
changes, identify affected dependencies, then implement and verify only that scope.
Do not merge PRs, transfer ownership or start another feature phase by inference.

## Public state

Upstream: https://github.com/pawelwiecaszek/macos-spice-client
Fork: https://github.com/rrosson/macos-spice-client
Tracking issue: https://github.com/pawelwiecaszek/macos-spice-client/issues/7

PR dependencies: #1 → #2 → #3 → #4 → #8 → #9 → #10 → #11 → #12 → #13 → #14.
PR #6 is a separate Proxmox CA correction. #1/#6 are open ready PRs; the follow-ups
are drafts. All currently target upstream main and include unmerged prerequisites;
use the incremental comparisons in each description, not the cumulative diff.
Read current remote state again rather than assuming this snapshot is still true.

- #13 C6 graphics: fork `feat/spice-video-measurements`, head `4160bb0`.
- #14 native macOS UI/Help: fork `feat/macos-native-interface`, head `2cb1179`.
- Issue #7 was updated in place, preserving historical milestones. It notes work
  since November 9 without review feedback and politely offers ongoing testing,
  triage/reviews/maintenance or a suitable collaborator role. No ownership transfer,
  review deadline, cumulative merge or issue closure was requested.

**Branch caution:** the local branch is still named `feat/spice-video-measurements`
but includes the later UI work. Do not push local HEAD to the remote C6 branch.
Choose the destination explicitly. This handoff commit is local documentation only.

## Accepted installed application

`/Applications/MacOS Spice Client.app` contains the accepted combined C6/interface
Release bundle. Application source `40fd202`; later commits are tests/docs. Live
acceptance `e853927`. Version 0.1/build 1 remain unchanged by user preference.
Executable SHA-256:
`55fe6eb875cacd2f7a2ae1b3f458bfd6f164aa92bb9d9cab46eefbe68aef814f`.
Previous bundle backup:
`~/Library/Application Support/MacOS Spice Client/Backups/Installed-app-before-interface-20261129-101855.zip`.
Do not assume temporary build/log/receipt files will still exist when resuming.
The separate test candidate was left running; never terminate an active session
or power off a guest merely to resume development.

## Evidence and limits

484 core tests, 226 hosted tests, focused UI checks, Release build with Swift
warnings as errors, static analysis and strict signature verification passed.
Eight developer process-sampler tests pass. Independent slice reviews approved
the delivered changes. User accepted Settings/portal readability and scrolling,
Help menu/search, normal Ravada connection/resize/navigation and normal-audio
playback. Help shortcut is Command+Shift+/; the reported failure was omission of
Shift, not an application defect. The physical slash-key regression passes.

C6 timing is explicitly focused wider-release validation, not an additional local
capture gate. Earlier displaced video strips occurred; their cause is unknown,
and later successful playback does not prove them fixed. No zero-copy, universal
speedup, full SPICE parity or complete Apple HIG/accessibility compliance claim.
Settings/Help audit findings and VoiceOver/Full Keyboard Access/enlarged-text
coverage remain documented. One LG ultrawide, no physical smartcard, no network
interruption testing; broader servers/guests/hardware remain unverified.

Keep Ravada, Proxmox and manual .vv paths, sandbox/TLS/privacy limits and unchanged
version/build numbers. Add no dependency/entitlement without authorization.
`.omx/` is local untracked runtime data and must not be committed or cleaned broadly.

## First retrieval on return

```sh
git status --short
gh issue view 7 --repo pawelwiecaszek/macos-spice-client --comments
gh pr view 13 --repo pawelwiecaszek/macos-spice-client --comments
gh pr view 14 --repo pawelwiecaszek/macos-spice-client --comments
```

Also retrieve reviews and any earlier PR specifically mentioned by the maintainer.
Fetch remote refs and inspect divergence before rebasing or updating a branch.
