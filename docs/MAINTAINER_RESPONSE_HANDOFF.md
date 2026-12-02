# Resume after upstream feedback

Checkpoint: 2026-12-02. The existing upstream stack is awaiting maintainer feedback.
No monitoring or scheduled PR-response checks were configured for this work.

## December 2 follow-up

- [Issue #5](https://github.com/pawelwiecaszek/macos-spice-client/issues/5) is
  addressed by Luca Maroglio's ready [PR #6](https://github.com/pawelwiecaszek/macos-spice-client/pull/6).
  The patch was tested in an isolated checkout. All 485 package tests passed and
  the Debug app built. A real Proxmox API request against a server VM stopped
  before file generation because the VM had no SPICE port. No VM configuration
  was changed. A separate localhost QEMU TLS comparison used a synthetic
  Proxmox API response with an escaped PEM CA. Original code reproduced the
  CA parse error. With PR #6 applied, the same profile authenticated and
  connected over TLS. The real API and CONNECT proxy were outside that test.
  See the [verification update](https://github.com/pawelwiecaszek/macos-spice-client/pull/6#issuecomment-7359801841).
  Continue review on the existing PR.
- [Issue #15](https://github.com/pawelwiecaszek/macos-spice-client/issues/15)
  is implemented in `555e894` on `fork/feat/direct-spice-password`. This
  branch is based on the verified interface stack at PR #14 through `2cb1179`
  plus the original handoff commit. Review the implementation as the diff of
  `555e894` against its parent. No upstream PR has been opened for #15.
  A direct connection with no supplied password can prompt on initial
  main-channel SPICE password rejection. Cancel leaves the window open, an
  incorrect password can be retried, and a correct password connects in the
  same window. Passwords stay in memory. Proxmox and Ravada use their existing
  broker credentials. All 485 package tests, Debug build and static analysis
  passed. An isolated Xcode UI test verified cancel, incorrect password and
  successful same-window retry against disposable localhost QEMU configured
  with `password-secret`. The temporary QEMU instances were stopped. The
  [issue update](https://github.com/pawelwiecaszek/macos-spice-client/issues/15#issuecomment-7359704399)
  records the live evidence and links to the implementation commit.
- The installed application stays at the November 29 checkpoint below. Future
  review should check the current replies on #5, #6 and #15 as well as #7 and
  the affected stack PRs, then revisit whether #15 needs a standalone upstream
  submission. Do not push the combined stack to the C6 branch.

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

**Branch caution:** the local `feat/spice-video-measurements` branch includes
later UI work. Do not push that local branch to the remote C6 branch. Choose
the destination explicitly.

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
