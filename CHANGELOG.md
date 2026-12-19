# Changelog

All notable changes to Curve Digitizer are documented in this file.

## [Unreleased]

### Application

### Documentation

### Requirements

## [Application Initial] - 2026-12-19

### Added

- Added the first implementation of **CurveDigitizer.html**, based on **Requirements 1.3.0**.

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

