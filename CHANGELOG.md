# Changelog

All notable changes to Curve Digitizer are documented in this file.

## [Unreleased]

### Application

### Documentation

### Requirements

## [Application 1.7.6] - 2026-12-25

### Fixed
- **Internal & Logic Fixes:** Stability improvements and under-the-hood fixes (canvas rendering, calculation logic, or modal dialogs) with no changes to the main toolbar layout.

## [Application 1.7.5] - 2026-12-25

### Fixed
- **Internal & Logic Fixes:** Stability improvements and under-the-hood fixes (canvas rendering, calculation logic, or modal dialogs) with no changes to the main toolbar layout.

## [Application 1.7.4] - 2026-12-25

### Fixed
- **Internal & Logic Fixes:** Stability improvements and under-the-hood fixes (canvas rendering, calculation logic, or modal dialogs) with no changes to the main toolbar layout.

## [Application 1.7.3] - 2026-12-25

### Changed
- **Refactoring**

## [Requirements 1.7.2] - 2026-12-25

### Added
- **Dedicated `Process` Mode (`P`):** Separated data digitization from mathematical processing. Activating `Process` unlocks **Normalize** and **Formulize** while locking point/curve editing and setting the data table to read-only [0.1.5].
- **MS Word-Style Color Picker & Transparency:** Replaced the basic color picker with a 9×6 **Standard Colors** matrix, an extended **More Colors** palette (~130–150 shades + HEX), a **Transparency** slider (`0%`–`100%`), and explicit **Apply / Cancel** buttons across all styling elements [0.1.5].
- **Formulize (Curve Fitting) Upgrades:**
  - **Math Formula Preview:** Added native mathematical rendering (fractions, superscripts, subscripts, brackets) with a **Symbols / Values** toggle [0.1.5].
  - **Excel Formula Validation (`Validate`):** Checks formulas across the entire `[min, max]` axis range for potential `#NUM!` or `#DIV/0!` errors (`EXP`, `LN`, `LOG10`, `SQRT`, `POWER`, division) with actionable recommendations [0.1.5].
  - **Auto-Find Minimum Tolerance (`Min ε`):** One-click solver to find the smallest valid tolerance `ε` for a fragment [0.1.5].
  - **Display Precision (`Display digits`):** Configurable display rounding (default: `3` significant/decimal digits) in the Formulize window while preserving full double precision in calculations and exports [0.1.5].
  - **Canvas Fragment Visuals:** Highlighted the selected fragment on the plot and clamped fragment boundary lines/transition zones to the actual data range [0.1.5].
- **Excel-Like Table Navigation & Row Insertion:**
  - Added full keyboard navigation (`Ctrl+Arrows`, `Ctrl+Shift+Arrows`, `Ctrl+Home/End`, `Shift/Ctrl+Space`) [0.1.5].
  - Split `Insert` into **Insert Before** and **Insert After**; using them in `X'/Y'` creates a new source row pre-filled with the midpoint `X` coordinate [0.1.5].
- **Plot Area Styling & Percentage Bounds:** Added background fill with transparency for the Plot Area and synchronized percentage positioning (`0.1%` precision) alongside integer pixels [0.1.5].
- **Zero-Series Project Support:** New projects start with zero series; clicking on the canvas in `Digitize` mode automatically creates `Series 1` [0.1.5].
- **Project Settings:** Added a *"Don't ask for confirmation"* option for routine operations (while always preserving unsaved-changes warnings) [0.1.5].

### Changed
- **Toolbar & Menu Overhaul:**
  - Grouped toolbar buttons into four logical sections separated by ≥32px spacing (*Modes/Actions*, *View/Zoom*, *Undo/Redo*, *Project*) [0.1.5].
  - Renamed **Renormalize** → **Normalize** and **Fit Curve** → **Formulize**; moved hotkey labels (`I`, `G`, `D`, `P`, `F`) into hover tooltips [0.1.5].
  - Replaced the zoom dropdown with a compact hybrid input supporting both manual typing and standard presets (`25%`–`900%`) [0.1.5].
  - Standardized `File` menu commands (`New Project`, `Open Project`, `Save Project`, `Save Project As`, `Open Image`) and moved processing tools under `Mode → Process` [0.1.5].
- **Series & Format Pane Reorganization:**
  - **Removed Series Tabs:** Replaced tabs above the table with a single **Title** field for the active series; moved the **Series** list (with color markers, `Show`, and `Lock` toggles, plus the **Add** button) into the right-hand Format Pane [0.1.5].
  - Unified `Major Grid` and `Minor Grid` into **Grid**, and moved `Axis Titles` inside **Horizontal Axis** and **Vertical Axis** [0.1.5].
  - Switched line thickness units to points (`0.25 pt` – `6 pt`) and added visual line-style previews (`solid`, `dash`, `dot`, `dash-dot`) [0.1.5].
  - Added a **Show** toggle for the series `Source line` [0.1.5].
- **Numerical & Excel Export Improvements:**
  - Replaced `EXP`-based partition-of-unity weights with overflow-safe **`TANH`** functions [0.1.5].
  - Updated Excel export layout: single-column constant values (without names) starting at `Start cell` (`A2`), followed by one blank row, the argument column, and the formula in the adjacent right column [0.1.5].
  - Set default fragment component type to **Linear** (`a + b·x`) [0.1.5].
- **Edge Extrapolation in Normalize:** Added single-node extrapolation at both ends of a curve when the nearest grid node is closer than half a grid step (`< step / 2`) [0.1.5].

### Removed
- **Point Selection Ring on Canvas:** Removed the orange selection circle on the plot; point selection is now indicated exclusively in the data table [0.1.5].
- **Formulize JSON Button:** Removed the standalone `Copy JSON` button from the Formulize Output block (models remain saved inside the project JSON) [0.1.5].

### Fixed
- **Active Series Isolation:** Restricted canvas hover, selection, and dragging strictly to the currently active series [0.1.5].
- **Integer Pixel Geometry:** Enforced integer pixel coordinates for `Plot Area` bounds and image position (`Left`, `Top`) to eliminate fractional pixel offsets [0.1.5].
- **Formulize Tolerance Visuals:** Restricted out-of-tolerance point highlights (magenta ring/bold text) to appear only while the `Formulize` window is open [0.1.5].


## [Application 1.7.0] - 2026-12-25

### Added
- **Multi-Series Support:** Added a `Series + New` control to create and manage multiple data series.
- **Keyboard Shortcuts:** Added hotkeys with visual indicators for core tools: `I` (Image), `G` (Grid), `D` (Digitize), and `F` (Fit).
- **Direct Actions:** Added quick-access **Renormalize** and **Fit Curve** buttons to the toolbar.

### Changed
- **Zoom Controls:** Replaced the zoom dropdown menu (`100% ▾`) with step-by-step `−` and `+` buttons.
- **Toolbar Clarity:** Added explicit text labels to the `↶ Undo` and `↷ Redo` buttons.

###  Removed
- **Simplified Workspace:** Removed the *Process*, *Normalize*, and *Formulize* workflow tabs in favor of direct action buttons.
- **Header Cleanup:** Removed *Save*, *Open*, and *Title* controls from the initial empty-state toolbar.

## [Requirements 1.7.0] - 2026-12-25

### Added

- Added requirements for improved Format Pane layout and configuration, including unified Grid settings, enhanced color selection, and line formatting.
- Introduced the Process mode with Normalize and Formulize operations, separating data processing from point digitization.
- Added requirements for reorganizing the Toolbar, menus, zoom control, and Series configuration.
- Extended Formulize requirements with fragment highlighting, automatic tolerance selection, parameter precision control, Excel formula validation, and mathematical formula presentation.
- Added requirements for improved Excel output layout and validation.
- Added requirements for Insert Before and Insert After operations in both source and normalized Series tables, including synchronization of inserted rows and data.
- Added Plot Area configuration options for percentage-based positioning, color, and color intensity.
- Added a Project Settings option to control operation confirmation prompts.

### Changed

- Renamed Renormalize to Normalize and Fit Curve to Formulize.
- Renamed and reorganized File and Mode menu commands.
- Restricted point and curve editing operations to Digitize mode.
- Updated Series selection and configuration behavior.
- Clarified point selection behavior for the active Series only.

### Fixed

- Corrected the Normalize requirement for selecting the nearest grid node.
- Clarified the display boundaries of Formulize fragments.
- Addressed incorrect fragment boundary visualization and Excel formula overflow issues.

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

