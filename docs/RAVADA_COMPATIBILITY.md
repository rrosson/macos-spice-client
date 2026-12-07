# Ravada release and compatibility checklist

Ravada VDI maintains its [official homepage](https://ravada.upc.edu/), [administrator documentation](https://ravada.readthedocs.io/en/latest/), [GitHub source](https://github.com/UPC/ravada), and [release notes](https://github.com/UPC/ravada/releases). GitHub also exposes a [release feed](https://github.com/UPC/ravada/releases.atom) for subscriptions.

## Compatibility status

| Ravada release | Evidence | Status |
|---|---|---|
| [2.4.6](https://github.com/UPC/ravada/releases/tag/v2.4.6) | Tagged source and live acceptance with KVM and LDAP/FreeIPA | Current live-tested baseline. See [feature coverage and limits](CLIENT_CAPABILITIES.md#ravada-246-coverage). |
| [2.4.7](https://github.com/UPC/ravada/releases/tag/v2.4.7), November 13, 2026 | Release notes and [26-commit comparison](https://github.com/UPC/ravada/compare/v2.4.6...v2.4.7) reviewed December 7, 2026 | Latest release at review time. Live validation pending. The diff includes frontend shutdown handling, clone metadata and UI changes, and request handling. Autostart confirmation, node selection, and hostname support are candidates to review for relevance to ordinary desktop users. |

## Review each new stable release

1. Check the release feed when notified and review the release list before shipping a client build. Record the exact Ravada tag and commit, the comparison with the live-tested baseline, and any changes relevant to the app.
2. Inspect the tagged frontend routes, catalog, permission checks, request completion, and display metadata used by the native client. Include portal sign-in and downloads, reconnect, and desktop actions. Update sanitized fixtures and regression coverage where the contract changes.
3. Run SpiceKit and the hosted `SpiceClientTests` suite. In a test deployment, verify ordinary-user and denied access, portal and native launches, fresh-ticket reconnect, and authorized power actions using disposable guests. Keep the previous version in the test matrix and record what was actually exercised.
4. Review new features for their impact on the desktop user. Verify a feature’s route, permissions, and response semantics on the tagged release before exposing it in the native UI. Record portal-only features and update the README, Help, and capability audit when support changes.

Record source review, automated results, and live acceptance separately. Include the client revision, Ravada version, authentication method, hypervisor, and guest setup for live results. See [release validation](RELEASE_VALIDATION.md) for broader SPICE and hardware coverage.
