# Mogledge 0.10.4

This patch updates Vite+ to 1.12.0 for [GHSA-wjh6-3hx9-jchm](https://github.com/voidzero-dev/vite-plus/security/advisories/GHSA-wjh6-3hx9-jchm), updates affected Rust and npm dependencies, preserves unknown storage identity settings and checks export permissions before staging plaintext. The product identifier remains unchanged.

## Verification and limits

[Full macOS validation](https://github.com/shimi-lynx/mogledge/actions/runs/52909261847) passed on the tree merged in [#102](https://github.com/shimi-lynx/mogledge/pull/102). The run passed 590 unit tests, 45 storage tests, 545 Rust library tests with 12 ignored, Clippy, WKWebView build and 10 native viewer and search tests. The embedded driver needs a synthetic context menu event after secondary mouse input. Physical input and existing-device update and restart remain unverified.

The December 31 production npm audit reported zero findings. Development tooling retained 29 affected entries. The application and backend lockfiles retain [RUSTSEC-2026-0459](https://rustsec.org/advisories/RUSTSEC-2026-0459.html) for a crafted local SQLite database and WAL pair. Migrating the database hooks requires separate cancellation and rollback verification.

## Candidate signing activation

[Candidate run 52910429985](https://github.com/shimi-lynx/mogledge/actions/runs/52910429985) built all three targets from merged main `de097378f679d190380098d150b3d58d0398c876`. All three hosted update probes passed with disposable profiles. The downloaded artifacts matched GitHub metadata, manifests and both archive checksums. All three manifests recorded source ZIP SHA-256 `f094da0223f681c96f1e48e6ef44a44a5b4a3af6cf7769fa5a98adbdd948068f`.

| Platform    | Artifact ID   | Artifact SHA-256                                                   | Expiry UTC           |
| ----------- | ------------- | ------------------------------------------------------------------ | -------------------- |
| windows-x64 | `18308415915` | `b15a61c5e5cb722e963d13266815977b6fdb8d26d7a410321c1a4fb03b37bdc3` | 2027-01-03T05:51:45Z |
| macos-x64   | `18307159443` | `9546bfc33169fd20a2d67e62e0f90e200d6870b38f39db34f4469a8c5e9313fe` | 2027-01-03T06:03:28Z |
| macos-arm64 | `18307616782` | `b4a82842ada723674fbe88914935b0697e06380b006a9b0684c451efedf108b2` | 2027-01-03T05:48:56Z |

## Verified signing and publication activation

[Signing run 52913252834](https://github.com/shimi-lynx/mogledge/actions/runs/52913252834) passed at tooling commit `73f551ef279db5a107b9a3e5955ab7c03c1aa160`. The separate verifier checked all three updater signatures and versions. The downloaded 12-file publication archive also passed local receipt, checksum, feed and signature validation.

Only artifact `18309170661` is eligible for publication. It contains 149418599 bytes with SHA-256 `9722ec32cf0558360bc3b6deb4036657d8d9b44451d7ff75f3a67aaa97e8d0db` and expires at 2027-01-03 06:07:29 UTC. Public readback is a separate check.
