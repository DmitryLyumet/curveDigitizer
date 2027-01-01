# Changelog

All notable changes to Curve Digitizer are documented in this file.

## [Unreleased]

### Application

### Documentation

### Requirements

## Application [2.4.2] - 2027-01-01

### Fixed
- **Quick-fill `License` field in Metadata:** Focusing an empty **License** field in **Tools → Metadata…** automatically populates and selects the default license string (`Creative Commons Attribution 4.0 International (CC BY 4.0)`) so it can be accepted with a single click or replaced immediately.

## Application [2.4.1] - 2026-12-29

### Added
- **Interactive image stretching in Image mode:** Added square side handles (`8 × 8 px`) at the midpoints of all four edges of the image (`imgSideHandles`, `hitSideHandle`, `istretch`) to stretch or compress it independently along X (left/right handles, `ew-resize`) or Y (top/bottom handles, `ns-resize`). Dragging a handle moves only that edge while keeping the opposite edge anchored in place, automatically enabling **Separate X/Y** (`imgT.separate`, `imgT.sx`, `imgT.sy`), auto-expanding the working area if needed (`ensureCanvasFits`), displaying a live scale readout near the cursor, and resampling from the original via bicubic interpolation on release (single Undo step). Hit priority: corner (rotate) → side handle (stretch) → interior (move).
- **Version indicator in the status bar:** Added a right-aligned, non-shrinking version cell (`#stVer`, displaying `v2.4.1` from `APP_VERSION`) to the status bar so the active version remains visible regardless of status message length.

### Fixed
- **`Separate X/Y` scale jump:** Enabling **Separate X/Y** in **Format → Image** now initializes `imgT.sy` directly to the current `imgT.sx` instead of reverting to a stale Y scale value.

## Requirements [2.4.1] - 2026-12-29

### Added
- **Interactive image stretching in Image mode:** Added square side handles (`8 × 8 px`) at the midpoints of all four edges of the image to stretch or compress it independently along X (left/right handles) or Y (top/bottom handles). Dragging a handle moves only that edge while keeping the opposite edge anchored in place, automatically enabling **Separate X/Y** (`imgT.separate`, `imgT.sx`, `imgT.sy`), auto-expanding the working area if needed, displaying a live scale readout near the cursor, and resampling from the original via bicubic interpolation on release (single Undo step). Hit priority: corner (rotate) → side handle (stretch) → interior (move).
- **Version indicator in the status bar:** Added a right-aligned version cell (`v2.4.1`, read from `APP_VERSION`) to the status bar that remains visible regardless of status message length.

### Changed
- **Curve name visibility decoupled from `Source line → Show`:** Hiding a series' source line (`Format → Series → Source line → Show`) now hides only the connecting polyline while keeping its on-chart curve name visible (as long as the series itself is visible).
- **Removed duplicate line-type warning:** Removed the warning shown in **Format → Series** when source, normalized, and model curves share the same line type.

### Fixed
- **`Separate X/Y` scale jump:** Enabling **Separate X/Y** in **Format → Image** now initializes the Y scale directly to the current X scale instead of reverting to a stale Y value.

## Application [2.4.0] - 2026-12-29

### Changed
- **Curve name visibility decoupled from `Source line → Show`:** Hiding a series' source line (`Format → Series → Source line → Show`) now hides only the connecting polyline while keeping the series' on-chart curve name visible (as long as the series itself is visible).
- **Removed duplicate line-type warning:** Removed the warning in **Format → Series** when source, normalized, and model curves share the same line type.

## Requirements [2.4.0] - 2026-12-29

### Added
- **Arbitrary rotation angle for curve names (`Angle (°)`):** On-chart curve names (`series[].lbl.rot`) can now be rotated to any integer angle (`0…359°` clockwise; input accepted in `-360…360°`). Added an **Angle (°)** field under **Format → Series → Curve name** and updated the **Rotate** button step from `90°` to `45°`. Background fill, mouse hit-testing (drag, double-click, right-click), and the Grid-mode dashed selection box rotate cleanly with the label at any angle. Axis titles and the plot name remain restricted to `90°` increments.
- **Context menu for on-chart labels:** Right-clicking a visible curve name, axis title, or plot name in **any mode** (`Image`, `Grid`, `Digitize`, `Process`) now opens a context menu with **Rotate (+45° / +90°)**, **Reset position**, **Hide / Hide axis titles** (with a status bar hint on how to re-enable), and **Edit in Format…** (activating the series and scrolling to **Curve name**, or opening the corresponding Axis / Plot Area pane). All modifying actions record a single Undo step.

### Changed
- **Unrestricted placement for dragged axis titles:** User-positioned X and Y axis titles can now be dragged freely anywhere on the canvas—including directly over axis tick numbers (rendered above tick labels with the title's background fill)—without hitting the 4 px tick-label clearance barrier or jumping across tick labels during dragging. Axis titles left in their default position (`u = 0.5`, `dy = 62` for X / `dx = -78` for Y, or restored via **Reset position**) continue to automatically clear large tick labels by 4 px.

## Application [2.3.9] - 2026-12-28

### Changed
- **Unrestricted placement for dragged axis titles:** User-positioned X and Y axis titles (`axisTitlePos`, `setAxisTitleCenter`) can now be dragged freely anywhere on the canvas—including directly over axis tick numbers (rendered above tick labels with the title's background fill)—without hitting the 4 px tick-label clearance barrier or jumping across tick labels during dragging. Axis titles left in their default position (`u = 0.5`, `dy = 62` for X / `dx = -78` for Y, or restored via **Reset position**) continue to automatically clear large tick labels by 4 px.

## Requirements [2.3.9] - 2026-12-28

### Changed
- **Unrestricted placement for dragged axis titles:** User-positioned X and Y axis titles can now be dragged freely anywhere on the canvas—including directly over axis tick numbers (rendered above tick labels with the title's background fill)—without hitting the 4 px tick-label clearance barrier or jumping across tick labels during dragging. Axis titles left in their default position (`u = 0.5`, `dy = 62` for X / `dx = -78` for Y, or restored via **Reset position**) continue to automatically clear large tick labels by 4 px.

## Application [2.3.8] - 2026-12-28

### Added
- **Arbitrary rotation angle for curve names (`Angle (°)`):** On-chart curve names (`series[].lbl.rot`) can now be rotated to any integer angle (`0…359°` clockwise; input accepted in `-360…360°` via `normAngle`). Added an **Angle (°)** field under **Format → Series → Curve name** and updated the **Rotate** button step from `90°` to `45°`. Background fill, mouse hit-testing (`inTurnedBox` for drag, double-click, and right-click), and the Grid-mode dashed selection box rotate cleanly with the label at any angle, while axis-aligned bounding boxes (`serLabelMetrics`) are used only for automatic placement at the curve endpoint. Axis titles and the plot name remain restricted to `90°` increments.
- **Context menu for on-chart labels:** Right-clicking a visible curve name, axis title, or plot name in **any mode** (`Image`, `Grid`, `Digitize`, `Process`) now opens a context menu (`hitNameAt` / `nameMenuItems`, taking priority over Digitize point/line menus) with **Rotate (+45° / +90°)**, **Reset position**, **Hide / Hide axis titles** (showing a status bar hint on where to re-enable), and **Edit in Format…** (activating the series and scrolling to **Curve name**, or opening the corresponding Axis / Plot Area pane). All modifying actions record a single Undo step.

## Requirements [2.3.8] - 2026-12-28

### Added
- **Arbitrary rotation angle for curve names (`Angle (°)`):** On-chart curve names (`series[].lbl.rot`) can now be rotated to any integer angle (`0…359°` clockwise; input accepted in `-360…360°`). Added an **Angle (°)** field under **Format → Series → Curve name** and updated the **Rotate** button step from `90°` to `45°`. Background fill, mouse hit-testing (drag, double-click, right-click), and the Grid-mode dashed selection box rotate cleanly with the label at any angle. Axis titles and the plot name remain restricted to `90°` increments.
- **Context menu for on-chart labels:** Right-clicking a visible curve name, axis title, or plot name in **any mode** (`Image`, `Grid`, `Digitize`, `Process`) now opens a context menu with **Rotate (+45° / +90°)**, **Reset position**, **Hide / Hide axis titles** (with a status bar hint on how to re-enable), and **Edit in Format…** (which activates the series and scrolls to **Curve name**, or opens the corresponding Axis / Plot Area pane). All modifying actions record a single Undo step.

## Application [2.3.7] - 2026-12-27

### Fixed
- **Automatic nearest-point re-anchoring for legacy curve names:** When opening a project saved prior to v2.3.6 (`Open Project`, `Open Recent`, or drag-and-drop), any manually positioned on-chart curve name that has `(dx, dy)` offsets but lacks a curve anchor (`t: null`) is now automatically attached to the nearest point on its curve (`migrateLegacyCurveNames`, `nearestOnPoly`), evaluating the curve at 100% zoom relative to its endpoint so placement at 100% zoom remains identical while preventing drift during zooming. The migration runs without marking the project dirty or adding an Undo step, and reports the count of converted labels in the status bar.

## Requirements [2.3.7] - 2026-12-27

### Fixed
- **Automatic nearest-point re-anchoring for legacy curve names:** When opening a project saved prior to v2.3.6 (`Open Project`, `Open Recent`, or drag-and-drop), any manually positioned on-chart curve name that has `(dx, dy)` offsets but lacks a curve anchor (`t: null`) is now automatically attached to the nearest point on its curve (evaluating the curve at 100% zoom relative to its endpoint so placement at 100% zoom remains identical while preventing drift during zooming). The migration runs without marking the project dirty or adding an Undo step, and reports the count of converted labels in the status bar.

## Application [2.3.6] - 2026-12-27

### Fixed
- **Nearest-point anchoring for axis, plot, and curve titles:** All chart labels now anchor to the nearest point on their parent object with screen-pixel perpendicular offsets (`axisTitlePos`, `plotTitlePos`, `serPoly` / `reanchorSeriesLabel`) so they never drift away when zooming, panning, or changing axis ranges [0.1.17, 0.1.19]:
  - **Axis titles (`titles.x`, `titles.y`):** Store along-axis position as a normalized fraction `u` of the frame side length (`0.5` = midpoint, values outside `0…1` allowed) and perpendicular distance (`dy` / `dx`) in screen pixels [0.1.17, 0.1.19].
  - **Plot name (`titles.plot`):** Switched from working-area pixel offsets to frame-relative fraction `u` and screen-pixel distance `dy` [0.1.17, 0.1.19]. Replaced *Horizontal offset (px)* and *Vertical offset (px)* in **Format → Plot Area → Plot name** with **Position along the frame (%)** and **Distance from the frame (px)** [0.1.17, 0.1.19].
  - **On-chart curve names (`series[].lbl`):** Dropping a dragged label in **Grid** mode anchors it to the nearest point along the curve's polyline (`t` along the connection axis) plus screen-pixel `(dx, dy)` [0.1.17, 0.1.19]. Moving or pasting a series shifts `t` with the curve, and changing **Connect points by** recalculates `t` [0.1.17, 0.1.19]. Unmoved labels remain anchored to the curve endpoint (`t: null`) [0.1.17, 0.1.19].
- **Legacy project migration (`migrateTitleAnchors`):** Automatically converts frame-center `(dx, dy)` offsets from v2.3.5 and older projects into normalized `u` fractions (and initializes `t: null` for curve labels), preserving exact visual placement at 100% zoom [0.1.17, 0.1.19].

## Requirements [2.3.6] - 2026-12-27

### Fixed
- **Nearest-point anchoring for axis, plot, and curve titles:** All chart labels now anchor to the nearest point on their parent object with screen-pixel perpendicular offsets so they never drift away when zooming, panning, or changing axis ranges [0.1.19]:
  - **Axis titles (`titles.x`, `titles.y`):** Store along-axis position as a fraction `u` of the frame side length (`0.5` = midpoint, values outside `0…1` allowed) and perpendicular distance (`dy` / `dx`) in screen pixels [0.1.19].
  - **Plot name (`titles.plot`):** Switched from working-area pixel offsets to frame-relative fraction `u` and screen-pixel distance `dy` [0.1.19]. Replaced *Horizontal offset (px)* and *Vertical offset (px)* in **Format → Plot Area → Plot name** with **Position along the frame (%)** and **Distance from the frame (px)** [0.1.19].
  - **On-chart curve names (`series[].lbl`):** Dropping a dragged label in **Grid** mode anchors it to the nearest point along the curve's polyline (`t` along the connection axis) plus screen-pixel `(dx, dy)` [0.1.19]. Moving or pasting a series shifts `t` with the curve, and changing **Connect points by** recalculates `t` [0.1.19]. Unmoved labels remain anchored to the curve endpoint (`t: null`) [0.1.19].
- **Legacy project migration:** Older project files automatically convert frame-center `(dx, dy)` offsets into normalized `u` fractions (and initialize `t: null` for curve labels), preserving exact visual placement at 100% zoom [0.1.19].

## Application [2.3.5] - 2026-12-27

### Added
- **Multi-line `Notes` metadata field:** Added an eighth optional field (`metadata.notes`, up to 20,000 characters) to **Tools → Metadata…** with a vertically resizable multi-line textarea (`Enter` inserts a newline instead of submitting the dialog) [0.1.17, 0.1.19]. Preserves internal line breaks in project JSON (including copies saved via **Save Project Without Image…**), trims leading/trailing whitespace, and is excluded from TXT/CSV exports [0.1.17, 0.1.19].

### Fixed
- **Zoom-invariant axis title offsets:** Axis title `(dx, dy)` offsets from the midpoint of the grid frame edges (`axisTitlePos`, `setAxisTitleOffset`, Grid mode label dragging) are now stored and applied in screen pixels rather than scaling by `view.zoom`, matching on-chart curve name behavior [0.1.17, 0.1.19]. Axis titles maintain a constant screen distance from the frame and tick labels across zoom levels (preserving the 4 px minimum tick-label clearance) and track the pointer 1:1 during dragging [0.1.17, 0.1.19]. The plot title (`Plot name`) continues to scale in working-area pixels [0.1.17, 0.1.19]. Legacy `titles.x` and `titles.y` offsets from v2.2.2–v2.3.4 are read directly as screen pixels without rescaling [0.1.17, 0.1.19].

## Requirements [2.3.5] - 2026-12-27

### Added
- **Multi-line `Notes` metadata field:** Added an eighth optional field (`metadata.notes`, up to 20,000 characters) to **Tools → Metadata…** with a vertically resizable multi-line textarea (`Enter` inserts a newline instead of submitting the dialog). Preserves internal line breaks in project JSON (including copies saved via **Save Project Without Image…**), trims leading/trailing whitespace, and is excluded from TXT/CSV exports.

### Fixed
- **Zoom-invariant axis title offsets:** Axis title `(dx, dy)` offsets from the midpoint of the grid frame edges (bottom for X, left for Y) are now stored and applied in screen pixels rather than scaling by `view.zoom`, matching on-chart curve name behavior. Axis titles maintain a constant screen distance from the frame and tick labels across zoom levels (preserving the 4 px minimum tick-label clearance) and track the pointer 1:1 during dragging in **Grid** mode. The plot title (`Plot name`) continues to scale in working-area pixels. Legacy `titles.x` and `titles.y` offsets from v2.2.2–v2.3.4 are read directly as screen pixels without rescaling.

## Application [2.3.4] - 2026-12-27

### Fixed
- **Zoom-invariant curve name offsets:** Manually dragged on-chart curve names (`serLabelBox`, Grid mode label dragging) now store and apply their `(dx, dy)` offset from the curve endpoint in screen pixels rather than scaling by `view.zoom`, matching automatic label placement. Curve names no longer drift away from their curve when zooming in or overlap it when zooming out, and track the cursor 1:1 during dragging at any zoom level. Axis titles and the plot title remain anchored in working-area pixels. Legacy offsets from versions 2.2.2–2.3.3 are read directly as screen pixels without rescaling.

## Requirements [2.3.4] - 2026-12-27

### Fixed
- **Zoom-invariant curve name offsets:** Manually dragged on-chart curve names now store their `(dx, dy)` offset from the curve endpoint in screen pixels rather than working-area pixels, matching the behavior of automatic label placement. Curve names no longer drift away from their curve when zooming in or overlap it when zooming out, while axis titles and the plot title remain anchored in working-area pixels. Legacy offsets from versions 2.2.2–2.3.3 are read directly as screen pixels without rescaling.

## Application [2.3.3] - 2026-12-27

### Added
- **`File → Save Project Without Image…`:** Added a menu command (`saveWithoutImage`, `projectToJSON(true)`) to export an image-free copy of the current project (`<name>_no_image.json` by default) for safe sharing or publication without modifying the open project—leaving the embedded image, file handle, dirty state, Undo history, and recent files list untouched. The saved copy matches the state produced by **Remove Image** (`image: null`, `imageId: null`, reset image transforms, while keeping the working area, grid, axes, series, and metadata). Disabled when no image is loaded.
- **Project `License` metadata field:** Added a seventh optional field (`metadata.license`, placeholder `Creative Commons Attribution 4.0 International (CC BY 4.0)`) to **Tools → Metadata…** and widened the dialog (`820 px`) to accommodate license strings. Legacy projects open with an empty `license` field.
- **Source image copyright notice & underline formatting in `About`:** Added a *Project files and source pictures* section to the **About** disclaimer clarifying that project licenses (such as CC BY 4.0) cover the digitized project data and not embedded third-party source images, and recommending **Save Project Without Image…** or **Remove Image** alongside source attribution in **Tools → Metadata…**. Enabled `<u>` tag rendering in the **About** rich-text sanitizer (`RICH_TAGS`).

## Requirements [2.3.3] - 2026-12-27

### Added
- **`File → Save Project Without Image…`:** Added a command to export an image-free copy of the current project (`<name>_no_image.json` by default) for sharing or publishing without altering the open project—keeping the image, file handle, dirty state, Undo history, and recent files list intact. The exported copy matches the output of **Remove Image** (`image: null`, `imageId: null`, reset image transforms, while preserving the working area, grid, axes, series, and metadata). Disabled when no image is loaded.
- **Project license metadata field (`License`):** Added a seventh optional field (`metadata.license`, placeholder `CC BY 4.0`) to **Tools → Metadata…** so authors can specify the distribution license for their digitized project data. Legacy projects open with an empty `license` field.
- **Image copyright notice in `About`:** Added a *Project files and source pictures* section to the **About** disclaimer clarifying that project licenses (such as CC BY 4.0) cover the digitized project data and not the embedded source image, and recommending **Save Project Without Image…** or **Remove Image** alongside source attribution in **Tools → Metadata…**.

## Application [2.3.2] - 2026-12-27

### Performance
- **Layered rendering during label dragging:** Dragging an axis title, plot title, or on-chart curve name in **Grid** mode (`renderDrag`, `buildDragLayer`, `drawDragFrame`) now caches the static scene below (`A`) and above (`B`) the active label into two offscreen canvases on the first pointer move, compositing only the cached layers, the dragged label, and mode overlays on subsequent frames. Frame time no longer scales with the number of curves, points, or image resolution, while preserving exact Z-order, offsets, and Undo history.

## Requirements [2.3.2] - 2026-12-27

### Performance
- **Layered rendering during label dragging:** Dragging an axis title, plot title, or on-chart curve name in **Grid** mode now caches the static scene below and above the active label into two offscreen layers on the first pointer move, compositing only the cached layers, the dragged label, and selection overlays on subsequent frames. Frame time no longer depends on the number of curves, data points, or image resolution, while preserving identical geometry, offsets, and Undo history.

## Application [2.3.1] - 2026-12-27

### Added
- **Global curve names toggle (`Show curve names`):** Added **Show curve names** (`titles.curves = {on, all}`) and **Show axis titles** (synced with *Show titles (both axes)*) under **Format → Plot Area → Display** [0.1.11]. Enabled in "show all" mode (`{on: true, all: true}`) by default in new projects; toggles all labels when no per-series selection exists, preserves per-series selections when present, and converts "show all" into explicit per-series flags if an individual label is unchecked [0.1.11]. Added a status hint in **Format → Series → Curve name** when curve names are globally disabled, and migrated legacy projects without altering their visual appearance [0.1.11].

### Fixed
- **Rotated background boxes for plot and curve names:** Fixed background rectangle dimensions when plot names or on-chart curve names are rotated by `90°` or `270°` (`drawPlotTitle`, `drawSeriesLabels`) so the background rotates together with the text and matches the mouse hit-test area [0.1.11].
- **Label geometry & text width caching:** Added epoch-based caching (`geomEpoch`) for axis tick label rectangles (`tickLabelRects`), curve endpoint coordinates (`serEndScreen`), and font+text width measurements (`textW`) so mouse hover and label dragging do not recalculate layout geometry on every pointer move [0.1.11].

## Requirements [2.3.1] - 2026-12-27

### Added
- **Global curve names toggle (`Show curve names`):** Added **Show curve names** (`titles.curves = {on, all}`) and **Show axis titles** (synced with *Show titles (both axes)*) to **Format → Plot Area → Display**. Enabled in "show all" mode (`{on: true, all: true}`) by default in new projects; toggles all labels when no per-series selection exists, preserves per-series choices when present, and materializes per-series flags if an individual label is unchecked while in "all" mode. Legacy projects migrate with their existing visual state preserved.

### Fixed
- **Rotated background boxes for plot and curve names:** Fixed background rectangle rendering for rotated (`90°` / `270°`) plot names and on-chart curve names so the background rotates with the text and matches the mouse hit-test area.
- **Label geometry & text width caching:** Cached axis tick label rectangles, curve endpoint positions, and font+text width measurements per scene change rather than recalculating on every pointer move or redraw, eliminating lag when dragging labels with many curves and minor tick labels.

## Application [2.3.0] - 2026-12-27

### Added
- **Image-free projects (`Remove Image` / `Save Image…`):** Added **Remove Image** and **Save Image…** commands to the **File** menu and **Format → Image → Image file**. **Remove Image** deletes all image data and transformation state (`angle`, `sx`, `sy`, `left`, `top`, `transp`) from the project while preserving the working area size, grid frame, axes, series, and styling (undoable via `Ctrl+Z` until the project is closed). **Save Image…** exports the full fitted working area (`W × H` on an opaque white background, without overlays) as lossless PNG—or writes the original bytes in the source format if unmodified—allowing exact pixel-for-pixel restoration via **Open Image…**.
- **Source metadata (`Tools → Metadata…`):** Added a modal dialog under **Tools → Metadata…** to edit six optional source fields (`sourcePublisher`, `sourceDocument`, `sourceUrl`, `sourcePage`, `sourceFigure`, `digitizedBy`, up to 2000 characters each). Stored in a top-level `metadata` section serialized immediately after `version` in the project JSON; excluded from TXT/CSV exports and never cached outside the project file.

### Changed
- **Empty project creation (`New Project`):** `File → New Project` now creates an empty `1000 × 700 px` image-free project in **Image** mode directly without prompting for an image file.
- **Grid preservation on `Open Image…`:** Loading an image into a project that already has a modified grid frame/axis bounds or existing series now preserves the grid, axes, and series instead of resetting the frame to default percentages.
- **Image-free UI & JSON layout:** When no image is loaded, **Format → Image** hides transformation and transparency controls, allows resizing the working area down to `1 × 1 px`, and disables **Fit to image**, **Hide Image**, **Save Image…**, and **Remove Image** (as well as **View → Show/Hide Image** and **Hide Image in Grid Mode**). In project JSON files, the `image` section is now serialized last (`null` when absent).

## Requirements [2.3.0] - 2026-12-27

### Added
- **Image-free projects & image management (`Remove Image` / `Save Image…`):** Added **Remove Image** and **Save Image…** commands to the **File** menu and **Format → Image → Image file**. **Remove Image** strips all image data and transformation state from the project while preserving the working area size, grid, axes, series, and styling (undoable within the session). **Save Image…** exports the full fitted working area (`W × H` on an opaque white background, without overlays) as lossless PNG—or writes the original bytes in the source format if unmodified—allowing exact pixel-for-pixel restoration via **Open Image…**.
- **Source metadata (`Tools → Metadata…`):** Added a modal dialog under **Tools → Metadata…** to store six optional source fields (`sourcePublisher`, `sourceDocument`, `sourceUrl`, `sourcePage`, `sourceFigure`, `digitizedBy`) in a top-level `metadata` object placed immediately after `version` in the project JSON. Metadata is excluded from TXT/CSV exports and never cached outside the project file.

### Changed
- **Empty project creation (`New Project`):** `File → New Project` now creates an empty `1000 × 700 px` image-free project in **Image** mode directly without prompting for an image file.
- **Grid preservation on `Open Image…`:** Loading an image into a project that already has a configured grid or series now preserves the existing grid frame, axes, and series instead of resetting the frame to default percentages.
- **Image-free UI state:** When no image is loaded, **Format → Image** hides transformation and transparency controls, allows shrinking the working area down to `1 × 1 px`, and disables **Fit to image**, **Hide Image**, **Save Image…**, and **Remove Image**. In project JSON files, the `image` section is now serialized last.

## Application [2.2.2] - 2026-12-27

### Added
- **On-chart curve names:** Added support for displaying series titles directly on the chart (`series[].lbl`), anchored to the last in-range point along the connection axis. Labels can be dragged in **Grid** mode (with top hit-test priority), copied/pasted along with the series, and configured under **Format → Series → Curve name** (`Show`, `Font size`, `Background color`, `None`, `Rotate`, `Reset position`). Enabled by default for new series; disabled by default when opening legacy project files.
- **Grid mode double-click navigation:** Double-clicking X or Y axis tick labels (major or minor) now opens **Horizontal Axis** or **Vertical Axis** in the Format pane. Double-clicking an on-chart curve name activates that series and opens **Series**.
- **Embedded application icon:** Added an inline 64×64 SVG favicon (`<link rel="icon">`) to the single-file HTML application, also rendered in the **Version** section of the **About** dialog.

### Fixed
- **Zoom-anchored axis and plot titles:** Axis titles and the plot name are now anchored to the midpoints of the grid frame edges with offsets stored in working-area pixels (`dx`, `dy` multiplied by zoom on render), keeping labels aligned with the drawing during zooming and panning while preserving a constant font size. Added minimum screen clearances (4 px outside the outer edge of visible axis tick labels, 2 px above the top plot frame) to prevent overlap at low zoom levels.

## Requirements [2.2.2] - 2026-12-27

### Added
- **On-chart curve names:** Each series can now display its title as a label directly on the chart, anchored to the end of the curve. Labels can be dragged in **Grid** mode and configured under **Format → Series → Curve name** (`Show`, `Font size`, `Background color`, `None`, `Rotate`, `Reset position`). Enabled by default for new series; disabled when migrating legacy projects (`series[].lbl`).
- **Grid mode double-click navigation:** Double-clicking X or Y axis tick numbers (major or minor) now opens **Horizontal Axis** or **Vertical Axis** in the Format pane. Double-clicking a curve name activates the corresponding series and opens **Series**.
- **Embedded application icon:** Added an inline 64×64 SVG favicon to the single-file application, also displayed in the **Version** section of the **About** dialog.

### Fixed
- **Zoom-anchored axis and plot titles:** Axis titles and the plot title are now anchored to the grid frame with offsets stored in working-area pixels rather than screen pixels, ensuring they move properly with the chart when zooming and panning while keeping a constant font size. Added minimum screen clearances (4 px from outer axis tick labels, 2 px from the top plot frame) to prevent overlap at low zoom levels.

## Application [2.2.1] - 2026-12-26

### Added
- **Live Number Format Pattern in `Format → Table → Precision, digits` (`11.10`):**
  - Added a monospace format preview (`x.xx`, `y.yyyy`, `x'.xx`, `y'.yyyy`, or `x` with no decimal point when set to `0`) next to each of the four precision fields (`X`, `Y`, `X'`, `Y'`) [0.1.19].
  - Updates immediately as valid decimal counts (`0…15`) are typed or restored via Undo/Redo, matches the field label color, and truncates cleanly with ellipsis on narrow panels without introducing horizontal scrolling [0.1.19].

### Changed
- **Version Metadata (`12.1`):** Updated `APP_VERSION` to **`2.2.1`** (project JSON schema unchanged) [0.1.19, 0.1.20].

## Requirements [2.2.1] - 2026-12-26

### Added
- **Live Number Format Preview in `Format → Table → Precision, digits` (`11.10`):**
  - Added a monospace pattern indicator (`x.xx`, `y.yyyy`, `x'.xx`, `y'.yyyy`, or `x` with no decimal point when set to `0`) next to each of the four precision fields (`X`, `Y`, `X'`, `Y'`) [0.1.19].
  - Updates live as valid decimal counts (`0…15`) are typed or changed via Undo/Redo, matches the field label color, and truncates cleanly with ellipsis on narrow panels without introducing horizontal scrolling [0.1.19].

### Changed
- **Version Metadata (`12.1`):** Updated application and project version string to **`2.2.1`** (project file schema unchanged) [0.1.19].

## Application [2.2.0] - 2026-12-26

### Added
- **New `Format → Table` Element (`tablePane`, `#tblLink`):**
  - Added **Table** to the Format Pane (also opened by single- or double-clicking the **Table** link above the data table) [0.1.19].
  - Added project-wide default **Column names** (`X`, `Y`, `X'`, `Y'`) with an **Apply to all series** button (with confirmation unless *"Don't ask for confirmation"* is enabled) [0.1.19].
  - Added **Precision, digits** (`0…15`) with four independent decimal-place settings for `X`, `Y`, `X'`, and `Y'` (default: `2, 4, 2, 4`) applied across the table, `Ctrl+C` copy, and `TXT`/`CSV` export [0.1.19].
- **Per-Series Column Names (`sNames`, `Format → Series`):**
  - Added a **Column names** group (`X`, `Y`, `X'`, `Y'` + **Defaults** button) in `Format → Series` so each series stores its own column headers [0.1.19].
  - New series inherit column names from the active series (or `Table` defaults when none is active), and `Copy / Paste / Duplicate` preserves them; editing remains allowed even on locked series [0.1.19].
- **Independent Axis Titles (`axes.x.title`, `axes.y.title`):**
  - Decoupled plot axis titles from series column names: `Horizontal Axis` and `Vertical Axis` now have their own **Title** fields (defaulting to `X` and `Y`) used on the chart and in the status bar [0.1.19].

### Changed
- **Simplified Left Panel Header (`#tblHead`):**
  - Removed the editable 4-column name row above the table and replaced the `Title` input with a clickable **Table** link (opening `Format → Table`) and a read-only active series title label [0.1.19, 0.1.20].
- **Active-Series Labels in Formulas & Export (`exportText`, `argFnNames`):**
  - Table column headers, per-series export headers, and `Formulize` variables/messages now use the active series' column names [0.1.19].
- **Project Schema `v2.2.0` & Migration (`projectFromText`):**
  - Bumped `APP_VERSION` to **`2.2.0`** and added automatic migration for older projects (populating axis titles, default `Table` column names, per-series column names, and `X'`/`Y'` precisions without altering existing layouts) [0.1.19, 0.1.20].

### Removed
- **Series Precision Group:** Removed the redundant `Table / export precision` group from `Format → Series` (moved to `Format → Table`) [0.1.19, 0.1.20].

## Requirements [2.2.0] - 2026-12-26

### Added
- **New `Format → Table` Element (`2.3`, `11.10`):**
  - Added **Table** to the Format Pane (also opened by single- or double-clicking the **Table** label above the data table) [0.1.19].
  - Added project-wide default **Column names** (`X`, `Y`, `X'`, `Y'`) with an **Apply to all series** button (with confirmation unless *"Don't ask for confirmation"* is enabled) [0.1.19].
  - Added **Precision, digits** (`0…15`) with four independent decimal-place settings for `X`, `Y`, `X'`, and `Y'` (default: `2, 4, 2, 4`) applied across the table, `Ctrl+C` clipboard copy, and `TXT`/`CSV` export [0.1.19].
- **Per-Series Column Names (`8.1`, `8.2`, `8.3`):**
  - Added a **Column names** group (`X`, `Y`, `X'`, `Y'` + **Defaults** button) in `Format → Series` so each series stores its own column headers [0.1.19].
  - New series inherit column names from the active series (or from `Table` defaults when none is active), and `Copy / Paste / Duplicate` preserves them [0.1.19]. Editing column names remains allowed even on locked series [0.1.19].
- **Independent Axis Titles (`7.9`, `2.2`):**
  - Decoupled plot axis titles from series column names: `Horizontal Axis` and `Vertical Axis` now have their own **Title** fields (`axes.x.title`, `axes.y.title`, defaulting to `X` and `Y`) used on the chart and in the status bar [0.1.19].

### Changed
- **Simplified Left Panel Header (`2`, `11.1`):**
  - Removed the editable 4-column name row above the table [0.1.19].
  - Replaced the `Title` input with a clickable **Table** link (opening `Format → Table`) and a read-only active series title label [0.1.19].
- **Active-Series Labels in Formulas & Export (`14.2`, `16.14`):**
  - Table column headers, per-series export headers, and `Formulize` variables/messages now use the active series' column names [0.1.19].
- **Project Schema `v2.2.0` & Migration (`12.2`):**
  - Bumped project version to **`2.2.0`** and added automatic migration for older projects (populating axis titles, default `Table` column names, per-series column names, and `X'`/`Y'` precisions without altering existing layouts) [0.1.19].

### Removed
- **Series Precision Group (`8.3`):** Removed the redundant `Table / export precision` group from `Format → Series` (moved to `Format → Table`) [0.1.19].

## Application [2.1.2] - 2026-12-26

### Changed
- **Dynamic Browser Tab Title from `APP_NAME` (`2.8`):** Updated `setDirty()` and `clearDirty()` to format the browser tab title using `APP_NAME` (`"[* ]<APP_NAME> — <filename>"`) instead of a hardcoded string, keeping `About` and the tab title synchronized [0.1.19].
- **Version Metadata:** Bumped `APP_VERSION` and project schema version to **`2.1.2`** [0.1.19].

### Fixed
- **Unified Modal Shortcut Lock (`2.9`):** Added centralized modal handling (`topModal`, `modalKey`, `modalWire`) across **all** modal dialogs (`Project Settings`, `Normalize`, `Interpolation Methods`, `About`, `Close Project`, and nested modals) so shortcuts like `Ctrl+N`, `Ctrl+Z`, `Ctrl+S`, `Ctrl+O`, and table keys cannot trigger behind an open modal [0.1.19]. Only dialog controls (`Tab`, `Enter`, `Space`, text inputs/scrolling, and `Esc` where cancelable) remain active, while the non-modal **Formulize** window preserves application shortcuts [0.1.19].

## Requirements [2.1.2] - 2026-12-26

### Changed
- **Dynamic Browser Tab Title from `APP_NAME` (`2.8`):** Browser tab titles now use the `APP_NAME` constant (`"[* ]<APP_NAME> — <filename>"`) instead of a hardcoded string, updating automatically alongside `About` when `APP_NAME` is customized [0.1.19].

### Fixed
- **Unified Modal Shortcut Lock (`2.9`):** Extended global keyboard shortcut blocking to **all** modal dialogs (`Project Settings`, `Normalize`, `Interpolation Methods`, `About`, `Close Project`, and nested modals) so shortcuts like `Ctrl+N`, `Ctrl+Z`, `Ctrl+S`, and `Ctrl+O` cannot trigger behind an open dialog [0.1.19]. Only dialog-specific controls (`Tab`, `Enter`, `Space`, text inputs/scrolling, and `Esc` where cancelable) remain active, while the non-modal **Formulize** window keeps application shortcuts enabled [0.1.19].

## Application [2.1.1] - 2026-12-26

### Changed
- **Default `Plot name` Title (`7.12`):** Changed the default `Plot name` text from `Plot` to **`Chart`** [0.1.19, 0.1.20].
- **Release Header & Help Filenames (`2.8`):** Updated `APP_VERSION` to `2.1.1`, set default help file markers to `CurveDigitizer_Help_RU.html` and `CurveDigitizer_Help_EN.html`, and expanded top-of-file marker/constant documentation [0.1.19, 0.1.20].

### Fixed
- **Table Row-Number Double-Click (`10.1`):** Double-clicking the row-number column (`#`) no longer toggles plot point highlights (avoiding ambiguity when source and normalized rows refer to different points), while single-clicking continues to select the entire row [0.1.19, 0.1.20].
- **Hotkeys Behind `Close Project` Dialog (`12.2`):** Blocked all background application keyboard shortcuts while the **Close Project** modal is open so only dialog navigation keys (`Tab`, `Enter`, `Space`, `Esc`) are active [0.1.19, 0.1.20].

## Requirements [2.1.1] - 2026-12-26

### Changed
- **Default `Plot name` Title (`7.12`):** Changed the default `Plot name` text from `Plot` to **`Chart`** [0.1.19].

### Fixed
- **Table Row-Number Double-Click (`10.1`):** Double-clicking the row-number column (`#`) no longer toggles plot point highlights (avoiding ambiguity when source and normalized rows refer to different points), while single-clicking continues to select the entire row [0.1.19].
- **Hotkeys Behind `Close Project` Dialog (`12.2`):** Blocked all background application shortcuts while the **Close Project** confirmation modal is open so only dialog navigation keys (`Tab`, `Enter`, `Space`, `Esc`) are active [0.1.19].
- **Release Header Comments (`2.8`):** Aligned comments at the top of the standalone HTML file with current marker and constant behavior [0.1.19].

## Application [2.1.0] - 2026-12-26

### Added
- **`Plot name` Title & Background Styling (`Plot Area`, `Horizontal Axis`, `Vertical Axis`):**
  - Added a configurable **Plot name** title above the plot area (`drawPlotTitle`, default: `Plot`, `14 px` font, white background, `0°` rotation) with controls for text, visibility, font size, background color/transparency, a `None` transparent toggle, X/Y offset, 90° clockwise rotation, and position reset [0.1.19].
  - Added background color, transparency, and `None` toggle controls for X and Y axis titles (`titleBg`, `titleBgNone`) [0.1.19].
- **Double-Click Format Navigation in `Grid` Mode:**
  - Double-clicking **Plot name**, the **X-axis title**, or the **Y-axis title** in `Grid` mode opens **Plot Area**, **Horizontal Axis**, or **Vertical Axis** in the Format Pane without changing element position or settings [0.1.19].
- **Collapsible Sections in `Formulize` (`fitSection`):**
  - Made `Formulize` sections collapsible (expanded by default: **Fragments**, **Fitting**, **Output**; collapsed by default: **Boundaries**, **Parameters**, **Residuals**, **Formula**) and saved their state in project JSON (`fitUi.sections`) [0.1.19].
- **`File → Close Project` Command (`closeProject`):**
  - Added **Close Project** to close the active project without exiting the app—showing a **Save / Don't Save / Cancel** dialog when unsaved changes exist—and reset the workspace to its initial state (`Image` mode, empty project) [0.1.19].
- **`Edit → Clear Selection` & Below-Table Click Reset:**
  - Added **Edit → Clear Selection** (`Ctrl+Shift+A`) and single-click handling on the empty white area below the data table to clear both table cell selection and yellow plot point highlights [0.1.19].

### Changed
- **Startup & Project-Load Mode Transitions:**
  - Application now starts in **Image** mode by default [0.1.19].
  - Opening an existing `.json` project automatically switches to **Process** mode and opens **Series** in the Format Pane [0.1.19].
- **In-Bounds Point Creation in `Digitize` Mode:**
  - New points in `Digitize` mode can now only be created inside the **Plot Area** frame (`inFrame(s)`), while double-click deletion of existing points remains available anywhere on the canvas [0.1.19].
- **Auto-Switch to `Series` on Cell Click:**
  - Single- or double-clicking any populated cell in `X`, `Y`, `X'`, or `Y'` automatically opens **Series** in the Format Pane [0.1.19].
- **Canvas & Default Styling Refinements:**
  - Removed the gray dashed working-area border across all modes [0.1.19, 0.1.20].
  - Reduced the default point diameter for new series from `7 px` to `5 px` (`pd: 5`) and added backward-compatible project migration (`migrateTo206`) [0.1.19, 0.1.20].

## Requirements [2.1.0] - 2026-12-26

### Added
- **`Plot name` Title & Background Styling (`Plot Area`, `7.9`, `12.1`):**
  - Added a configurable **Plot name** title rendered above the plot area (default: `Plot`, `14 px` font, white background, `0°` rotation) with controls for text, font size, 90° clockwise rotation, X/Y offset, background color, transparency, and a `None` transparent-background toggle.
  - Added background color, transparency, and `None` toggle settings for **Horizontal Axis** and **Vertical Axis** titles.
- **Double-Click Format Navigation in `Grid` Mode (`2.3`, `4.1`, `7.9`):**
  - Double-clicking **Plot name**, the **X-axis title**, or the **Y-axis title** in `Grid` mode opens **Plot Area**, **Horizontal Axis**, or **Vertical Axis** in the right-hand Format Pane without altering element position or settings.
- **Collapsible Sections in `Formulize` (`12.1`, `16.7`):**
  - Made `Formulize` sections collapsible (expanded by default: **Fragments**, **Fitting**, **Output**; collapsed by default: **Boundaries**, **Parameters**, **Residuals**, **Formula**) and persisted their state in project JSON (`fitUi.sections`).
- **`File → Close Project` Command (`2.1`, `12.2`):**
  - Added **Close Project** to close the active project without exiting the app—prompting **Save / Don't Save / Cancel** when unsaved changes exist—and reset the workspace to its initial state (`Image` mode, empty project).
- **`Edit → Clear Selection` & Below-Table Click Reset (`2.1`, `2.4`, `10`, `10.1`, `13`):**
  - Added **Edit → Clear Selection** (`Ctrl+Shift+A`) and single-click handling on the empty white area below the data table to clear both table cell selection and yellow plot point highlights.

### Changed
- **Startup & Project-Load Mode Transitions (`4.1`, `4.2`, `17`):**
  - Application now starts in **Image** mode by default.
  - Opening an existing project automatically switches to **Process** mode and selects **Series** in the Format Pane.
- **In-Bounds Point Creation in `Digitize` Mode (`9.1`, `9.2`):**
  - New points in `Digitize` mode can now only be placed inside the **Plot Area** frame (clicks outside are ignored), while double-click deletion of existing points remains available anywhere on the canvas.
- **Auto-Switch to `Series` on Cell Click (`2.3`, `10`):**
  - Single- or double-clicking any populated cell in `X`, `Y`, `X'`, or `Y'` automatically switches the Format Pane to **Series**.
- **Canvas & Default Styling Refinements (`8.3`, `17`):**
  - Removed the gray dashed working-area border across all modes.
  - Reduced the default point diameter for new series from `7 px` to `5 px`.

## Application [2.0.5] - 2026-12-26

### Changed
- **Cleaner Series List Labels (`8.6`):** Removed the point-count suffix from series entries in `Format → Series` so only the series title is displayed [0.1.19].
- **Versioned Help File Targets & Release Metadata:** Updated `APP_VERSION` to `2.0.5`, pointed `HELP_FILE_NAME_RUSSIAN` and `HELP_FILE_NAME_ENGLISH` markers to `CurveDigitizer_Help_v2.0.5_RU.html` and `CurveDigitizer_Help_v2.0.5_EN.html`, and standardized the `"AS IS"` disclaimer wording [0.1.19].

## [Requirements [2.0.5] - 2026-12-26

### Changed
- **Cleaner Series List Labels (`8.6`):** Removed the point-count suffix from series names in the `Format → Series` list so only the series title is displayed [0.1.19].

### Added
- **Table-to-Plot Point Highlighting (`10.1`, `11.4`):** Double-clicking a completed cell in `X/Y` or `X'/Y'` toggles a transient highlight ring around the corresponding point on the plot (solid yellow ring for source points, dashed yellow ring for normalized points); single-clicking any empty cell clears all highlights [0.1.19].

### Changed
- **Full Model Reset on Component Type Change (`16.7`, `16.16`):** Switching a fragment's component type in `Formulize` now automatically re-initializes all model parameters, `ε` tolerances, boundaries (`c_i`, `d_i`), and `x0`, clears `Freeze` flags, and resets stale `Validate` results in a single Undo step [0.1.19].
- **Empty-Fragment Alert Suppression (`12.4`, `16.8`):** Running **Fit Fragment** or **Min ε** on a fragment with zero points now skips model modification and Undo recording without showing a warning popup when *"Don't ask for confirmation"* is enabled [0.1.19].

## [Application [2.0.4] - 2026-12-26

### Added
- **Table-to-Plot Point Highlighting (`plotHighlights`):**
  - Double-clicking a populated cell in the data table now toggles a transient highlight ring around the corresponding point on the plot (solid ring for source `X/Y` points, dashed ring for normalized `X'/Y'` points); single-clicking an empty cell clears all highlights [0.1.19].
- **Release Metadata & Legal Text:**
  - Populated the `DISCLAIMER_TEXT` and `LICENSE_TEXT` release markers with the full MIT License and software disclaimer [0.1.19].

### Changed
- **Full Model Re-Initialization on Component Change (`Formulize`):**
  - Changing a fragment's component type now re-initializes the model parameters (`reinitModel`) and clears stale recommendations and validation results [0.1.19].

### Fixed
- **Empty-Fragment Fit Guard (`runFit`):**
  - Checked fragment point availability before recording an Undo snapshot or modifying model bounds, and respected the *"Don't ask for confirmation"* setting when warning about empty fragments [0.1.19].

## [Application [2.0.3] - 2026-12-26

### Added
- **Formatted Disclaimer in `About` Dialog:** Added sanitized rich-text HTML rendering (`richText`) for the `DISCLAIMER_TEXT` block in `Help → About` (supporting bold, italics, paragraphs, lists, and safe external links) [0.1.19].

### Changed
- **Right-Opening `User Guide ▸` Submenu in Menu Bar:** Updated `Help → User Guide ▸` in the top menu bar to open its language list to the **right** (`buildHelpItem('right')`), while keeping the right-pinned toolbar `Help` button flyout opening to the **left** [0.1.19].
- **Centralized Release Metadata Block:** Moved `APP_VERSION` (`2.0.3`) and `APP_NAME` into the top release configuration block and moved placeholder hints outside the `DISCLAIMER_TEXT` and `LICENSE_TEXT` tags [0.1.19].

## [Application [2.0.2] - 2026-12-26

### Changed
- **`Help` Menu Bar Placement (`2.1`):**
  - Positioned the **Help** menu immediately after **Tools** on the left side of the menu bar instead of pinning it to the far-right edge (keeping the **Help** button on the toolbar pinned to the right) [0.1.19].

## [Application [2.0.1] - 2026-12-26

### Added
- **Right-Pinned Toolbar `Help` Button (`2.5`, `2.8`):**
  - Added a **Help** button (`#bHelp`, `26 px` height) pinned to the right edge of the toolbar (`#helpBtnWrap`, `fillHelpDropdown`, `buildHelpButton`) sharing the exact same dropdown items (**◂ User Guide** and **About**) and keyboard/outside-click behavior as the menu bar **Help** menu, plus a `HELP_TOPIC_BY_MODE` hook for future mode-specific context help [0.1.19].

### Changed
- **Responsive Toolbar Spacing & Page Width Containment (`2.5`):**
  - Updated toolbar inter-block gaps (`.tgap`) to compress dynamically from `32 px` down to `12 px` (`flex: 0 1 32px; min-width: 12px`) on narrow viewports so the right-pinned **Help** button stays visible [0.1.19].
  - Constrained `#app` (`grid-template-columns: minmax(0, 1fr)`) and `#toolbar` (`min-width: 0`) so long status bar messages no longer widen the page layout [0.1.19].

## [Application [2.0.0] - 2026-12-26

### Added
- **`Help` Menu (`2.1`, `2.8`):**
  - Added a right-aligned **Help** menu at the end of the menu bar (`buildHelpItem`) containing **User Guide** (with a left-opening hover flyout listing *Русский* and *English* help files opened in a new tab via `openHelp`) and **About** (`aboutDialog`) [0.1.15].
- **`About Curve Digitizer` Modal Dialog (`2.8`):**
  - Added a modal **About** dialog displaying the application version (`APP_VERSION = '2.0'`), disclaimer, and full license text in three visually distinct blocks (`.abBlock.ver`, `.disc`, `.lic`) with shared scrolling and a bottom **Close** button [0.1.15].
- **Embedded Plain-Text Release Markers (`0.2`, `2.8`):**
  - Added four `<script type="text/plain">` blocks at the top of the HTML file (`HELP_FILE_NAME_RUSSIAN`, `HELP_FILE_NAME_ENGLISH`, `DISCLAIMER_TEXT`, `LICENSE_TEXT`) read via `markerText()` so help filenames, disclaimer, and license text can be filled in directly without escaping [0.1.15].

### Changed
- **Application & Project Version `2.0` (`12.1`):**
  - Bumped `APP_VERSION` to `'2.0'` (written to `defaultProject()` and `projectToJSON()`) while preserving full backward compatibility with older project files [0.1.15].

## [Requirements 2.0.0] - 2026-12-26

### Added
- **`Help` Menu & Toolbar Button (`2.1`, `2.5`, `2.8`):**
  - Added a **Help** menu immediately after **Tools** in the menu bar (`User Guide ▸` opening right-aligned language choices: *Русский*, *English* in a new browser tab, plus **About**) [0.1.19].
  - Added a matching **Help** button (`26 px` height) pinned to the right edge of the toolbar with a left-opening `◂ User Guide` submenu, plus a `HELP_TOPIC_BY_MODE` hook for future mode-specific help [0.1.19].
- **`About Curve Digitizer` Dialog (`2.8`):**
  - Added a modal **About** dialog displaying the application version (`APP_VERSION`), disclaimer, and full license text in three distinct sections with shared scrolling and a bottom **Close** button [0.1.19].
- **Embedded Plain-Text Markers (`0.2`, `2.8`):**
  - Added four `<script type="text/plain">` markers at the top of the HTML file (`HELP_FILE_NAME_RUSSIAN`, `HELP_FILE_NAME_ENGLISH`, `DISCLAIMER_TEXT`, `LICENSE_TEXT`) so help filenames, disclaimer, and license text can be edited directly without escaping [0.1.19].
- **Bulk Series Visibility Toggle (`Select all` / `Deselect`, `8.6`):**
  - Added a **Select all** / **Deselect** button to the left of **Add** in `Format → Series` to show or hide all series in a single Undo step [0.1.19].

### Changed
- **Responsive Toolbar & Layout (`2.5`):**
  - Toolbar inter-block gaps now compress dynamically down to `12 px` on narrow viewports so the right-pinned **Help** button stays visible, and long status bar messages no longer widen the page layout [0.1.19].
- **Grid Mode Format Pane Default (`2.3`):**
  - Switching to `Grid` mode (`G`) now automatically selects **Grid** in the right-hand Format Pane instead of **Plot Area** [0.1.19].
- **Project Schema `v2.0` (`12.1`):**
  - Updated application and project JSON version to `2.0` while preserving seamless backward compatibility with older project files [0.1.19].

## [Application [1.9.9] - 2026-12-26

### Added
- **Bulk Series Visibility Toggle (`Select all` / `Deselect`, `8.6`):**
  - Added a **Select all** / **Deselect** button next to **Add** in `Format → Series` (`#bSelAll`) to show or hide all series in a single Undo step [0.1.19].

### Changed
- **Grid Mode Format Pane Focus (`2.3`, `4.1`):**
  - Switching to `Grid` mode (`G`) now automatically opens the **Grid** section in the right-hand Format Pane instead of **Plot Area** [0.1.19, 0.1.20].

### Fixed
- **Single-Step `Ctrl+Z` / `Ctrl+Y` in Data Table (`13`):**
  - Removed the duplicate `Ctrl+Z` / `Ctrl+Y` handler on `#tblWrap` so pressing Undo/Redo while focus is inside the table executes strictly one step via the global handler (while preserving native text undo during inline cell/input editing) [0.1.19, 0.1.20].
- **Color Picker `Transparency` Row Layout (`2.6`):**
  - Constrained `.cpop .row` (`min-width: 0`) and `.cpop input[type=range]` (`flex: 1 1 0; min-width: 0; width: 60px`) so the label, slider, numeric field, and `%` sign fit cleanly inside the color picker popup without overflowing [0.1.19, 0.1.20].
- **Formula Preview Spacing (`16.14`):**
  - Added a non-breaking space (`\u00a0`) after `"at"` in the `Formulize → Formula` explanation line (`F(x0) = the sum above evaluated at x0 = …`) [0.1.19, 0.1.20].

## [Requirements 1.9.9] - 2026-12-26

### Fixed
- **Single-Step `Ctrl+Z` / `Ctrl+Y` in Data Table (`13`):**
  - Fixed a double-trigger issue where pressing `Ctrl+Z` or `Ctrl+Y` while focus was inside the data table undid or redid two operations at once; each keypress now strictly performs a single Undo/Redo step regardless of focus (while preserving native text undo during inline cell/input editing).
- **Color Picker `Transparency` Row Layout (`2.6`):**
  - Fixed the `Transparency` row inside the color picker popup so the label, slider, numeric input, and `%` sign fit cleanly within the panel width without overflowing.
- **Formula Preview Spacing (`16.14`):**
  - Added the missing space between `"at"` and `x0` in the `Formulize → Formula` explanation line (`F(x0) = the sum above evaluated at x0 = …`).

## [Application [1.9.8] - 2026-12-26

### Fixed
- **Persistent Starting Folder in File Dialogs (`12.2.1`, `12.2.2`):**
  - Replaced hardcoded `startIn: 'documents'` / `'pictures'` strings with file-handle references (`startFor`, `callPicker`), preventing browsers (especially when running locally over `file://`) from ignoring the last used directory [0.1.19].
  - **Open Project**, **Save Project As…**, and **Export TXT/CSV** now open in the folder of the active project—or fall back to the most recent project in **Open Recent** [0.1.19].
  - **Open Image…** now remembers and reopens in the folder of the last selected image (`lastImgHandle`, stored locally in `IndexedDB` under reserved key `__img` and preserved across **Clear Recent**) [0.1.19].
  - Added automatic fallback retry without `startIn` if a referenced file or folder was moved or deleted [0.1.19].

## [Requirements 1.9.8] - 2026-12-26

### Fixed
- **Persistent Starting Folder in File Dialogs (`12.2.1`, `12.2.2`):**
  - Removed fixed `startIn: 'documents'` / `'pictures'` overrides that prevented browsers (especially on `file://`) from reopening the last used directory [0.1.19].
  - **Open Project**, **Save Project As…**, and **Export TXT/CSV** now start in the folder of the active project—or fall back to the most recent project in **Open Recent** [0.1.19].
  - **Open Image…** now remembers and reopens in the folder of the last selected image (stored locally in the browser and preserved across **Clear Recent**) [0.1.19].
  - Added automatic fallback retry without `startIn` if a previously referenced file or folder was moved or deleted [0.1.19].

## [Application [1.9.7] - 2026-12-26

### Added
- **Resizable & Persistent `Formulize` Window:**
  - Added 8-direction drag resize handles (`.rz`: 4 edges and 4 corners) to the `Formulize` window (default width `700 px` with auto-height; minimum `640 × 300 px`, clamped within browser viewport bounds) [0.1.19].
  - Double-clicking any window border or corner resets the window to its default size (`700 px` width, content-fitted height), while the **Residuals** canvas dynamically scales to the full window width (`drawResiduals`) [0.1.19].
  - Persists window position and size (`fitUi.win`) in the project JSON file as a view setting (excluded from Undo history) [0.1.19].

### Changed
- **Two-Row `Formulize → Output` Layout:**
  - Reorganized the `Output` section into a 3-column grid: row 1 places **Function** alongside all four action buttons (`Validate`, `Copy Formula (text)`, `Copy Excel block`, `Copy Excel formula`) on a single non-wrapping line, and row 2 aligns **Arguments** with the **Copy arguments** checkbox [0.1.19].

## [Requirements 1.9.7] - 2026-12-26

### Added
- **Resizable & Persistent `Formulize` Window:**
  - Added edge and corner drag resizing to the `Formulize` window (default width `700 px` with auto-height; minimum `640 × 300 px`, constrained within viewport bounds) [0.1.15].
  - Double-clicking any window border or corner resets the window to its default size (`700 px` width, content-fitted height), while the **Residuals** plot dynamically adapts to the window width [0.1.15].
  - Persists window position and size (`fitUi.win`) in the project JSON file as a view preference (excluded from Undo history) [0.1.15].

### Changed
- **Refined `Formulize → Output` Row Layout:**
  - Arranged the `Output` block into two aligned rows: row 1 places **Function** alongside all four action buttons (`Validate`, `Copy Formula (text)`, `Copy Excel block`, `Copy Excel formula`) on a single line, and row 2 aligns **Arguments** with the **Copy arguments** checkbox [0.1.15].

## [Application [1.9.5] - 2026-12-26

### Changed
- **Hover-Activated `File → Open Recent ▸` Flyout Submenu:**
  - Updated the `Open Recent ▸` flyout submenu to open and close automatically on **mouse hover** (`RECENT_OPEN_DELAY = 120 ms` to prevent flicker when passing over the item, and `RECENT_CLOSE_DELAY = 250 ms` to keep the submenu open during diagonal cursor movement) [0.1.19].
  - Clicking **Open Recent ▸** now opens the flyout immediately without toggling it closed on a second click, ensuring reliable operation on touch screens [0.1.19].

## [Requirements 1.9.5] - 2026-12-26

### Changed
- **Hover-Activated `File → Open Recent ▸` Flyout Submenu:**
  - Updated the `Open Recent ▸` flyout submenu to open and close automatically on **mouse hover** (~0.1 s open delay to prevent flicker, ~0.25 s close delay to allow diagonal cursor movement) [0.1.19].
  - Clicking **Open Recent ▸** now opens the flyout immediately without toggling it closed on a second click, ensuring reliable operation on touch screens [0.1.19].

## [Application [1.9.4] - 2026-12-26

### Changed
- **Compact `File → Open Recent ▸` Flyout Submenu:**
  - Replaced the inline recent-files list in the `File` menu with a single fixed-size **Open Recent ▸** item (`buildRecentItem`, `.fly`) so the `File` menu dimensions remain constant regardless of how many recent projects are stored [0.1.18].
  - Added toggle-on-click behavior (`collapseRecent`), automatic collapsing when clicking elsewhere in the menu, and viewport-aware positioning that flips left or constrains width near window borders [0.1.18].

## [Requirements 1.9.4] - 2026-12-26

### Changed
- **Compact `File → Open Recent ▸` Flyout Submenu:**
  - Replaced the inline recent-files list in the `File` menu with a single fixed-size **Open Recent ▸** item that opens a right-aligned flyout submenu containing up to 10 recent projects and the **Clear Recent** action [0.1.15].
  - Keeps the `File` menu dimensions constant regardless of how many recent projects are stored, with toggle-on-click behavior and automatic viewport edge placement (flipping left when near the right window border) [0.1.15].

## [Application [1.9.3] - 2026-12-26

### Added
- **Recent Projects Menu (`File → Open Recent`):**
  - Added an **Open Recent** section in the `File` menu displaying up to **10** recently opened or saved projects (`filename — date & time`, deduplicated) with one-click opening and a **Clear Recent** action [0.1.13].
  - Persists `FileSystemFileHandle` entries locally in browser `IndexedDB` (`CurveDigitizer_recent_v1`), handling browser session permission prompts and automatically removing moved or deleted files [0.1.13].
- **Persistent Dialog Directories:**
  - Configured File System Access API pickers (`DLG_ID`) to remember the last used folder independently for **projects** (`Open Project`, `Save Project As`), **images** (`Open Image`), and **exports** (`TXT`/`CSV`) [0.1.13].

## [Requirements 1.9.3] - 2026-12-26

### Added
- **Axis Title Rotation (`Format → Horizontal Axis / Vertical Axis`):**
  - Added a **Rotate** button (`Rotation: N°`) under `Axis title` to cycle each axis title clockwise by 90° (`0° → 90° → 180° → 270° → 0°`) around its text center [0.1.15].
  - Updated Grid-mode selection and hitboxes to adapt dynamically to rotated text dimensions, preserved the rotation angle when clicking **Reset position**, and saved `rot` in the project JSON [0.1.15].
- **Recent Projects Menu (`File → Open Recent`):**
  - Added an **Open Recent** section in the `File` menu listing up to **10** recently opened or saved projects (`filename — date & time`, deduplicated) with one-click opening and a **Clear Recent** action [0.1.15].
  - Persists `FileSystemFileHandle` references locally in browser `IndexedDB`, with permission prompts on browser restart and automatic cleanup for moved or deleted files [0.1.15].
- **Persistent Dialog Directories:**
  - Configured file pickers to remember the last used folder independently for **projects** (`Open Project`, `Save Project As`), **images** (`Open Image`), and **exports** (`TXT`/`CSV`) [0.1.15].

### Changed
- **Default Axis Title Orientation:** Both X and Y axis titles now default to horizontal (`0°`) instead of rotating the vertical axis title by default [0.1.15].

## [Application [1.9.2] - 2026-12-26

### Added
- **Axis Title Rotation:** Added a **Rotate** button in `Format → Horizontal Axis / Vertical Axis → Axis title` that cycles the title orientation by 90° clockwise (`0° → 90° → 180° → 270° → 0°`) around its center [0.1.13].
- **Persistent Title Orientation:** Title rotation angles (`rot`) are stored per axis in the project JSON file and preserved when clicking **Reset position** [0.1.13].
- **Dynamic Hitbox & Selection Frame:** Updated the Grid-mode bounding box and mouse hit-testing for axis titles (`titleRect`) to dynamically adapt to actual text width and current rotation [0.1.13].

## [Application [1.9.0] - 2026-12-26

### Added
- **Non-Negative Function Constraint (`Non-negative (function ≥ 0)`):**
  - Added a per-model checkbox (enabled by default) in `Formulize → Model` that enforces `y ≥ 0` over the series data range (~1,000-point check grid; restricted to `x ≥ x0` when *Force zero* is active) [0.1.11].
  - Implemented penalty-based optimization (`negGrid`, `negScan`, `negScore`) inside `runFit` (`Fit Fragment`, `Fit All`, `Min ε`) so the analytical formula remains smooth and free of `MAX`/`IF` wrappers [0.1.11].
  - Added live red diagnostics (`▼ negative at …`) during manual tuning when the curve dips below zero, dedicated recommendations in `recommend()`, and a separate status row in `Validate` [0.1.11].
- **Multi-Series Excel Export Layout (`Function`, `Arguments`, `Copy arguments`):**
  - Replaced static cell inputs (`E1` / `A17`) with smart dynamic addressing (`xlEff`, `xlFnColOf`) and a per-series **Copy arguments** checkbox [0.1.11, 0.1.12].
  - When **Copy arguments** is enabled, copies two adjacent columns (`Arguments` + `Function`) with `Function` locked to `Arguments + 1`; when disabled, copies only the `Function` column so multiple series can be stacked side-by-side on a single Excel sheet [0.1.11].
  - Added cell address validation preventing column collisions or overwriting constant rows [0.1.11].

### Changed
- **Smart Excel Defaults & Inline `x0`:**
  - Set default `Arguments` to `A31` (row auto-calculated as `max(31, constants + 2)` to align all series regardless of fragment count `N`), `Function` to `B1` for the first series and `C1`, `D1`, … for subsequent series, with `Copy arguments` enabled only for the first series [0.1.11].
  - Removed `x0` from the exported constants column; `x0` is now substituted directly as a numeric literal (with parentheses for negative values) in the Excel formula [0.1.11].
- **Project Version & Migration (`v1.7` → `v1.9`):**
  - Bumped project schema version to `1.9` and added `migrateTo18()` (resets legacy `start`/`argStart` cells and initializes per-series `copyArg`) and `migrateTo19()` (enables `nonNeg: true` on existing models without altering saved parameters) [0.1.11].

## [Requirements 1.9.0] - 2026-12-26

### Added
- **Non-Negative Function Constraint (`Non-negative (function ≥ 0)`):** Added a per-model toggle (enabled by default) in the `Formulize` window that enforces `y ≥ 0` across the series data range (~1,000-point grid; or `x ≥ x0` when *Force zero* is active) during optimization without altering or clipping the smooth analytical expression (no `MAX`/`IF` wrappers) [0.1.5].
- **Strict Optimization Priority & Diagnostics:** `Fit Fragment`, `Fit All`, and `Min ε` strictly enforce non-negativity over point weights [0.1.5]. Manual tuning remains unrestricted and displays a live red indicator (`▼ negative at …`) when the curve dips below zero, along with dedicated recommendations [0.1.5].
- **Validate Non-Negativity Check:** `Validate` now reports non-negativity compliance on a separate status line [0.1.5].

### Changed
- **Project Compatibility:** Projects saved in `v1.8` load with `Non-negative` enabled by default without recalculating existing parameters [0.1.5].

## [Requirements 1.8.0] - 2026-12-26

### Added
- **Multi-Series Excel Sheet Layout (`Function` & `Arguments`):** Replaced the single `Start cell` input in `Formulize → Output` with separate **Function** (first constant cell) and **Arguments** (first argument cell) fields, plus a **Copy arguments** checkbox [0.1.5].
- **Selective Argument Copying:** Users can copy both columns (`Arguments` + `Function`) for the first series and only the `Function` column for subsequent series to plot multiple curves on a single Excel worksheet without duplicating argument columns [0.1.5].
- **Address Validation Rules:** Enforced non-overlapping columns and automatic minimum row checks so formulas never overwrite constants [0.1.5].

### Changed
- **Smart Excel Defaults:** Set default `Arguments` to `A31` (fixed row accommodating up to `N = 5` polynomial fragments + boundaries + `F0`), `Function` to `B1` for the first series and `C1`, `D1`, … for subsequent series, with `Copy arguments` enabled only for the first series [0.1.5].
- **Inline `x0` Substitution:** `x0` is no longer exported as a separate constant cell; it is substituted directly as a numeric literal into the Excel formula [0.1.5].
- **Project Compatibility:** Projects saved in `v1.7` automatically reset legacy Excel addresses to the new smart defaults upon loading [0.1.5].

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

