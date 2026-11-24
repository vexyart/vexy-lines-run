---
this_file: PLAN.md
---

# Remaining work

- **Preserve every path in mixed multi-file drops.** In Images, drop `a.png {file with spaces.jpg}`. The parser currently keeps only the second path. Check both paths and their order in Images and Lines, then export the two images with one style and check both outputs.

- **Verify tooltip coverage on interactive controls.** Use `vexy-lines-utils/_private/gui/ctkdemo.py` as the reference and check the installed app, including the frame entries, range slider and style controls. Existing tests check tooltip strings on selected buttons.

- **Verify preview fitting on selection and window resize.** Load portrait and landscape examples in Lines, Images, Video, Style and End Style. Shrink and enlarge the window. Each preview should preserve its aspect ratio and fill the available box without overflow.

- **Remember the export location across restarts.** Export to a folder other than the input folder, restart and reopen the export dialog. It should offer the last export directory.

- **Add recent files to the File menu.** Open a file from the recent list and check that it loads in the appropriate tab.

- **Add a light/dark appearance toggle.** Switch the running GUI between light and dark and check the input and export controls in both modes.

- **Add an “Open in Vexy Lines” button on macOS.** Select a `.lines` file and check that the button opens it in the desktop app.

- **Add undo and redo for parameter changes.** Change a parameter, undo it and redo it. Check the value after each step.

- **Save and reload favorite style presets.** Save a style configuration, change it and reload the preset. Check that the saved settings return.
