# Changelog

Notable changes of dwv-react. The format is
based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the
project follows [Semantic Versioning](https://semver.org/).

## [v0.11.0](https://github.com/ivmartel/dwv-react/releases/tag/v0.11.0) - **/**/2026

The viewer is now published as an npm package, `@ivmartel/dwv-react`,
exporting the `DwvViewer` component. The repository also contains a demo
application that uses it.

### Added

- Library build (`yarn build-lib`) and npm package `@ivmartel/dwv-react`:
  the `DwvViewer` component, its stylesheet (`@ivmartel/dwv-react/style.css`)
  and a Vite plugin serving and copying the dwv web workers
  (`@ivmartel/dwv-react/vite-plugin`). See the README for the setup.
- Viewer inputs: `uri` and `urls` (watched: a new value is loaded on top of
  the existing data), `loadFromWindowLocation` and `showLegend`.
- Several viewers on the same page: each viewer has its own state and
  element ids, and its dialogs are attached to it.
- Right panel, foldable and resizable with the pointer or the keyboard
  (relates to [#527](https://github.com/ivmartel/dwv-react/issues/527)).
- Annotation list in the right panel
  (fixes [#527](https://github.com/ivmartel/dwv-react/issues/527)):
  annotation groups and their annotations, navigation to an annotation,
  quantification details, colour, visibility and delete, group lock and
  labels, and saving a group as DICOM SR.
- Annotation highlight when going to it from the list, and selection of an
  annotation by tapping it on the canvas.
- Window level presets and draw shape selection in the toolbar
  (fixes [#20](https://github.com/ivmartel/dwv-react/issues/20)).
- Info overlay on the image
  (fixes [#521](https://github.com/ivmartel/dwv-react/issues/521)).
- Load progress bar in the toolbar.
- Error messages shown in a snackbar.
- Design specs for the right panel and the annotation list
  (`doc/design/`).

### Changed

- Build tool is now Vite instead of Create React App
  (fixes [#434](https://github.com/ivmartel/dwv-react/issues/434)).
  The demo is built to `dist/dwv-react-app/`.
- Rewritten with function components and hooks; the dwv logic moved to
  services (`DwvAppService`, `AnnotationService`) shared through React
  contexts.
- Components renamed: `DwvComponent` is now `DwvViewer`.
- The dwv web workers are no longer stored in the repository: they come
  from the installed dwv package, so they always match its version.
- Dependencies: dwv 0.37.0 (from 0.35.1),
  React 19 (from 18,
  fixes [#408](https://github.com/ivmartel/dwv-react/issues/408)),
  MUI 9 (from 6),
  Yarn 4 (fixes [#488](https://github.com/ivmartel/dwv-react/issues/488)).
- Styles use MUI `styled` instead of `withStyles`
  (fixes [#435](https://github.com/ivmartel/dwv-react/issues/435)).

### Fixed

- Handling of several successive loads.
- Drop box display and events.
- Toolbar split button arrows.

---

## [v0.10.0](https://github.com/ivmartel/dwv-angular/releases/tag/v0.10.0) - 07/07/2025

### Changed

- Update dwv to v0.35.0
- Switch to module type [#433](https://github.com/ivmartel/dwv-react/issues/433)
