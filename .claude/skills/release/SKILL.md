---
name: release
description: How my-term is versioned, built in CI and released on three systems. Read before changing CI or preparing a release.
---

# CI and releases

- CI on every push: fmt, clippy, docs and tests on Linux, Windows and macOS; `cargo deny`; short fuzz runs;
  the hook tests. Window tests run with `MY_TERM_TEST_DISPLAY=hidden`, only there. `permissions: contents:
  read`; runners by number, never `-latest`; actions pinned to a commit; downloaded tools pinned by SHA-256.
- One release, when the product is complete, and only on the owner's word.
- Semantic Versioning; `CHANGELOG.md` in Keep a Changelog form, in words for users.
- Every binary ships `LICENSE` and the notices of what is built into it.
- Packages are an open decision (ROADMAP). Unsigned programs warn on Windows and macOS: the guide says so
  plainly, and signing is decided before the first release.
- An update never ends sessions (`session-host` skill): test the upgrade from the previous version.
