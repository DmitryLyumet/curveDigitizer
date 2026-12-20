# Changelog

All notable changes to Curve Digitizer are documented in this file.

## [Unreleased]

### Application

### Documentation

### Requirements

## [Application 1.6.0] - 2026-12-20

### Added

- **Custom Colors for Calculated Curves:** Added independent color pickers (palette + HEX) and a **Same color** toggle (enabled by default, tracking the series line color) for both the renormalized curve and the fitted model curve.
- **Image Panning / Positioning:** Added image translation in `Image` mode relative to the fixed grid via mouse drag, arrow keys (`1 px` step, `10 px` with `Shift`), and numeric inputs (`Format → Image → Position` with a **Reset position** button). The working canvas automatically expands with a white background when the image moves out of bounds without shifting the grid on screen.
- **Alignment Visibility Toggles:** Added `Hide grid in Image mode` and `Hide image in Grid mode` checkboxes (in the `View` menu, `Format` pane, and a contextual toolbar toggle) to temporarily hide obstructing layers during alignment without affecting `Undo` history.

### Changed

- **Automatic Point Selection:** Newly created, clicked, or dragged points are now automatically selected (highlighted with an orange ring on the plot, with the corresponding table row selected and scrolled into view).
- **Persistent Point-Bound Selection:** Selection is now bound to the point object rather than the table row index, preserving selection across table sorting, row insertions, coordinate edits, and `Undo`/`Redo` operations.
- **Clear Selection on Fit:** Executing the `Fit` command (toolbar button, `F` key, or `View → Fit`) clears the active point selection in both the table and the plot without recording an `Undo` step.
- **Renamed Image Load Command:** Renamed `Replace Image…` to `Load Image…` in the `File` menu and `Format → Image` pane (existing behavior preserved).
- **Project JSON Schema:** Updated project serialization to store the `Same color` flags and custom colors for renormalized and fitted model curves.
- **Working Area Resizing:** Restricted canvas resizing to numeric inputs only (`Format → Image`) and prevented shrinking below the bounding box of the transformed image (adds/removes white margin only; added a **Fit to image** button).
- **Image Transform Pipeline & JSON/Undo:** Updated transformation order to `rotate → scale → translate → resize working area`, updated the project JSON schema, and added image translation and arrow-key nudges to `Undo`/`Redo` history.

### Removed

- **Image Cropping:** Completely removed interactive mouse cropping and numeric image cropping; source images are always displayed in full.

## [Application Initial] - 2026-12-19

### Added

- Added the first implementation of **CurveDigitizer.html**, based on **Requirements 1.3.0**.


## [Requirements 1.6.0] - 2026-12-20

### Changed
- Automatic Point Selection: Newly created, clicked, or dragged points are now automatically selected (highlighted with an orange ring on the plot, with the corresponding table row selected and scrolled into view).
- Persistent Point-Bound Selection: Selection is now bound to the point object rather than the table row index, preserving selection across table sorting, row insertions, coordinate edits, and `Undo`/`Redo` operations.
- Clear Selection on Fit: Executing the `Fit` command (toolbar button, `F` key, or `View → Fit`) clears the active point selection in both the table and the plot without recording an `Undo` step.

## [Requirements 1.5.0] - 2026-12-19

### Added

- Added independent color selection for normalized curves and fitted model curves, including the **Same color** option to inherit the source series color.

### Changed

- Renamed `Replace Image…` to `Load Image…` in the File menu and Image format panel without changing its functionality.
- Updated the project JSON structure and default settings summary.

## [Requirements 1.4.0] - 2026-12-19

### Added

- Added image positioning relative to the fixed grid, including mouse dragging, keyboard controls, and numeric position settings.
- Added options to temporarily hide the grid in Image mode and the image in Grid mode.

### Changed

- Removed image cropping functionality. The workspace can no longer be reduced below the image dimensions; its size controls only the white background surrounding the image.
- Updated keyboard shortcuts, project JSON structure, Undo history behavior, and default settings.

## [Requirements 1.3.0] - 2026-12-19

### Added

- Added Curve Fitting requirements, including analytical expressions, weighted component composition, library and custom formulas, and automatic fitting using the Levenberg–Marquardt algorithm.
- Added curve fitting controls, project JSON model storage, Undo/Redo behavior, and formula export requirements.

### Changed

- Clarified parser and optimizer implementation requirements and documented their limitations.
- Added new terminology and updated the default settings summary.
- Renumbered the default settings summary section from 16 to 17.

## [Requirements 1.2.0] - 2026-12-19

### Changed

- Finalized the export behavior: hidden series are not exported.
- Removed the open-issue marker from the default settings summary.
- Confirmed that all requirements are agreed upon and no open questions remain.

## [Requirements 1.1.0] - 2026-12-18

### Added

- Added initial requirements and specifications document `CurveDigitizer_Requirements.md`.

