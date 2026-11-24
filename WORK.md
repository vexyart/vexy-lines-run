---
this_file: WORK.md
---

# Current state

- The documentation site uses fly-january 0.2.1. Its last strict build passed with 14 pages at `be5f5f0`.
- The release workflow passed `actionlint`, and `publish.sh` passed `bash -n`. The PyPI owner setup is listed under Unreleased in CHANGELOG.md.
- Pytest collected 151 tests. The native Tk window test aborted in this headless macOS session. With that test deselected, all 150 others passed, including the frame-range, export-control and print-guide tests.
- The remaining GUI work and acceptance checks are in [PLAN.md](PLAN.md).
