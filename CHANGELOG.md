# Changelog

## 0.1.4 · 2026-12-21

- Replace the legacy IMAP dependency with the pinned 3.0.0-alpha.15 client.
- Require implicit TLS for generic IMAP and prevent plaintext fallback.
- Correct header-only FETCH parsing and add a loopback regression test.
- Verify locked dependencies and release builds in CI.
