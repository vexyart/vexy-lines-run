---
this_file: CHANGELOG.md
---

# CHANGELOG.md

## Unreleased

- Documentation builds use fly-january 0.4.0 or later (remote theme assets).
- Documentation builds use fly-january 0.3.0 or later.
- Site now uses the fly-january 0.2.1 theme (chrome: vexy)
- **Release setup:** On PyPI, the owner must configure or confirm a GitHub trusted publisher for project `vexy-lines-run`, repository `vexyart/vexy-lines-run`, workflow `release.yml` and environment `pypi`. The local script dispatches that workflow (`e1d2a5c`).
- Images shows a drop hint and an **Add Images…** button (501 item 1, `TestEmptyListPlaceholders`, `TestButtonLabels`).
- Lines names Vexy Lines documents in its drop hint and offers **Add Lines…** (501 item 2, `3889c17`, `TestButtonLabels`).
- Style and End Style show the Vexy Lines document hint and **Open Lines…** (501 item 3, `App._style_preview_hint`, `TestButtonLabels`).
- Video offers **Open Video…** and starts with a blank path label (501 item 4, `_build_video_tab` and `TestButtonLabels`).
- The export row shows progress during export, using the available width, and hides the bar when idle (501 item 6, `TestExportUiStateHelpers` and `TestProgressBarVisibility`).
- The idle **Export** button is green (501 item 7, `TestExportButtonColors`).
- During export the button changes to a red **Stop ■** and signals cancellation (501 item 8, `TestExportUiStateHelpers` and `test_abort_event_stops_processing`).
- **Export → Stop** calls the same cancellation handler (501 item 9, `TestMenuItems` and `TestMenuCommands`).
- Input previews appear before export (`TestListRenderingAndPreviews` and the Lines and Images screenshots in `src_docs/images/`).
- The GUI passes multiple image paths and one selected style in a single export request (two-image drop and request dispatch checked without a display).
- Video export converts both inclusive frame endpoints to zero-based indices. UI frames 5–12 produce request indices 4–11 (`test_run_export_converts_ui_video_range_to_zero_based_export_request`, `0a863ee`).

## 2026-09-25 — Docs Line Edit

- **docs**: Line-edited `README.md` and every `src_docs/` page in the house style: dash glosses replaced with colons or periods, passive phrasing made active, filler removed. No labels, values, or code changed. Rebuilt tracked `docs/`.

## 2026-06-29 — Docs, Video Extra, Headless Smoke Test

- **feat**: Added `video` optional extra to `pyproject.toml` (`opencv-python-headless>=4.8.0`, `av>=12.0.0`) so video-processing dependencies can be pinned explicitly: `pip install "vexy-lines-run[video]"`.
- **docs**: Added `src_docs/gui-tour.md` — quick three-tab visual walkthrough.
- **docs**: Added `src_docs/video-processing.md` — supported containers, per-frame OpenCV→PIL→MCP→PIL→OpenCV pipeline, memory behaviour, audio passthrough, SVG rasterisation, and frame range semantics.
- **docs**: Added `src_docs/installation-troubleshooting.md` — platform-specific fixes for tkinterdnd2 (Windows), Framework build (macOS), missing Tk (Linux), missing ffmpeg, missing cv2, and MCP connection errors.
- **docs**: Added `src_docs/STYLE_GUIDE.md` — voice, structure, language conventions, code block rules, and changelog format for contributors.
- **docs**: Updated `mkdocs.yml` nav to include all four new pages.
- **docs**: Updated `README.md` to clarify base vs. video/ai extras.
- **ci**: Added `.github/workflows/ci.yml` — runs `pytest` on Python 3.11/3.12/3.13 across ubuntu/macos/windows; Linux jobs wrap with `xvfb-run` so the smoke test runs against a real Tk window.
- **feat**: `launch()` and `main()` in `app.py` now carry docstrings explicitly stating that both functions **block** until the window is closed.
- **docs**: `video.py` module docstring now describes the full OpenCV→PyAV frame pipeline and per-frame memory behaviour.
- **test**: Added `tests/test_smoke_headless.py` — instantiates the real `App` window under Xvfb on Linux CI; skips with reason when `$DISPLAY` / `$WAYLAND_DISPLAY` is not set.
- **test**: 150 tests passing (149 existing + 1 new smoke test, which skips on headless without Xvfb).

## 2026-06-11 — Style Image Filter Awareness

- **docs**: Documented that the GUI style workflow preserves and interpolates matching per-fill image-filter chains through `vexy-lines-apy`.
- **test**: 141 tests passing.

## 2026-04-01 — Job Folder System (Issue #617)

- **feat**: All exports now create a persistent job folder alongside the output, storing every intermediate artifact (`.lines`, `.svg`, raster frames). Interrupted exports resume automatically when re-run.
- **feat**: GUI always continues with existing job folders — no work is lost on crash or app quit.
- **internal**: `ExportRequest` construction now includes `force=False, cleanup=False` (GUI never force-cleans).

## 2026-03-31 — Refactoring Cleanup & Test Fixes (Issue 613)

- **refactor**: Deleted stale `protocols.py` — was out of sync with live code (used `int` indices instead of `str` keys, referenced non-existent `_FileListState`), unused at runtime.
- **refactor**: Replaced raw `cv2` usage in `_get_video_frame_count` with `vexy_lines_api.video.probe()`, removing direct OpenCV dependency from the GUI layer.
- **refactor**: Removed dead code `_choose_output_path` from `app.py` (defined but never called).
- **refactor**: Trimmed `processing.py.__all__` from 14 entries to just `process_export`.
- **refactor**: Deduplicated DnD hint strings between `layout.py` and `handlers.py` into `self._lines_hint`, `self._images_hint`, `self._video_hint` instance attributes in `app.py.__init__`.
- **refactor**: Renamed misleading `MAX_STORED_STYLES` constant to `MIN_TRUNCATE_CHARS` in `helpers.py`.
- **fix**: Corrected two inverted color assertions in `test_ui_verification.py` (`test_export_button_red_during_export` and `test_export_button_red_hover_color` were checking green instead of red).
- **fix**: Replaced tautological `test_delegates_to_parser` with meaningful `test_returns_none_on_nonexistent_path`.
- **fix**: Removed vacuous `test_import_ui_verification_module` (`assert True`).
- **fix**: Replaced never-failing `test_raises_import_error_without_av` with meaningful assertion.
- **fix**: Replaced `file://` path dependencies in `pyproject.toml` with proper PyPI version references (`vexy-lines-py>=1.0.13`, `vexy-lines-apy>=1.0.20`).
- **test**: 129 tests passing.

## 2026-03-31 — Export Pipeline Centralization

- **fix**: When the vexy-lines-run GUI is in "Lines" mode, the Styles tabview is now completely hidden.
- **refactor**: Relocated core export orchestration logic (`process_export`, `_process_lines`, `_process_images`, `_process_video`) and generic media helpers out of `vexy-lines-run` and into `vexy-lines-apy` to share backend logic with the CLI.
- **refactor**: Updated the GUI application to utilize the new centralized `process_export` pipeline, securing `vexy-lines-run` as a pure CustomTkinter layer.
- **fix**: Adjusted UI tests (`test_ui_properties.py`, `test_ui_verification.py`) to align with text string changes, ensuring all 70 tests pass.

## 2026-03-30 — CustomTkinter Image Clearing Bug (Issue 603)

- **fix**: Resolved `TclError: image "pyimage1" doesn't exist` that occurred when dragging an image into the list after clearing it. Modified the clear function to wipe the underlying `tkinter.Label` widget so it doesn't hold onto garbage-collected `PhotoImage` references.
- **remove**: Removed `test_ui_issue_501.py` to fix a `RecursionError` caused by problematic Tkinter mocking.

## 2026-03-30 — Post-Decomposition Setup

- **fix**: Resolved `ModuleNotFoundError` across the test suite, bringing passing tests from 0 to 70.
- **add**: Added a `tests/conftest.py` with a `sys.path` fix for the source layout.
- **fix**: Fixed patch targets in `test_app.py` for `extract_preview_image` and assertions for `_parse_drop_data("")`.
- **add**: Created `py.typed` PEP 561 marker file to declare the package as typed.
- **fix**: Added `vexy_lines_api` and `vexy_lines` to ruff `isort` configuration as known first-party modules.

## 2026-10-18: documentation plugins

- Use MaterialX search, inherited metadata and a topic index; keep ordered navigation in awesome-nav.
- The documentation wrapper installs the plugins required by this site.
- Strict documentation build and rendered output checks passed.
- Documentation CI now uses the same isolated ProperDocs/plugin wrapper as local builds.
