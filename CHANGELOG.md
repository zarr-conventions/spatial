# Changelog

Categories: **Added**, **Changed**, **Deprecated**, **Removed**, **Fixed**.
A change marked **Breaking** means data valid under the previous version
is invalid, or has a different meaning, under this one. Versions are the tags
used in `schema_url` and `spec_url`.


## [Unreleased]

## [v1.0] - YYYY-MM-DD

### Removed

### Changed

#### `spatial:registration`

- **Change**: `spatial:registration` now states only whether the origin of `spatial:transform` is the outer corner (`"pixel"`) or the center (`"node"`) of the first array element.  `spatial:registration` no longer
references GeoTIFF PixelIsArea/PixelIsPoint or whether an element holds
a point sample or an area value.

- **Motivation**: In v0.1, `spatial:registration` combined two separate questions:
  1. whether an array element holds a point sample or a value for an area;
  2. whether the origin of `spatial:transform` is the outer corner of the first element or its center.

  The first question is expected to be resolved by a later version or another convention . The v0.1 text was also inconsistent for `"node"`. The transform section placed `(0, 0)` at a corner, and its registration section placed the origin on the first element. v1.0 keeps the second reading, which is what known writers and readers implemented, so that every v0.1 store stays valid under v1.0 apart from its `zarr_conventions` entry. This change serves to prevent readers from
  silently places the data a half element off.
- **Recommendation for implementers**:
  - **Writers**: Omit `spatial:registration` or write `"pixel"`.
    - From a GDAL geotransform or a rasterio `Affine`: these are already corner-anchored. Write the coefficients unchanged, with `"pixel"` registration.
    - From a source whose origin is the center of the first element: keep `a`, `b`, `d`, `e` and set `c' = c - a/2 - b/2` and `f' = f - d/2 - e/2`, then recompute `spatial:bbox` from the new transform over index `(0, 0)` to `(width, height)`.
    - Writers that know whether a value is a point sample or an area value (for example GDAL's `AREA_OR_POINT`) can keep it in their own metadata until a relevant convention is developed.
  - **Readers**: For `"node"`, shift the origin of `spatial:transform` from the center to the outer corner of the first array element by keeping `a`, `b`, `d`, `e` and setting `c' = c - a/2 - b/2` and `f' = f - d/2 - e/2`. Apply this to every transform, including the transform on each `multiscales` layout item, or report `"node"` as not supported. Do not read a `"node"` transform as `"pixel"`.
  - **Validators**: No change. The schema accepts `"pixel"` and `"node"`, as in v0.1.

### Added

### Fixed

## [v0.1] - 2026-06-12

Initial tagged release.

[Unreleased]: https://github.com/zarr-conventions/spatial/compare/v1.0...HEAD
[v1.0]: https://github.com/zarr-conventions/spatial/compare/v0.1...v1.0
[v0.1]: https://github.com/zarr-conventions/spatial/releases/tag/v0.1