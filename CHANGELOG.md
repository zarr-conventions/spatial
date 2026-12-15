# Changelog

All notable changes to the `spatial` convention are recorded here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versions are the tags used in `schema_url` and `spec_url`.

Categories: **Added**, **Changed**, **Deprecated**, **Removed**, **Fixed**.
A change marked **Breaking** means data valid under the previous version
is invalid, or has a different meaning, under this one.

## [Unreleased]

## [v1.0] - YYYY-MM-DD

### Removed

#### `spatial:registration` (Breaking)

- **Change**: The `spatial:registration` field was removed, with no current replacement.
- **Motivation**: `spatial:registration` combined two separate questions:
  1. whether an array element holds a point sample or a value for an area;
  2. whether the origin of `spatial:transform` is the outer corner of the
     first element or its center.

  The first question is relevant to data described by the `spatial` convention
  and is expected to be resolved by a later version or another convention
  (see [#19](https://github.com/zarr-conventions/spatial/issues/19)).

  The second question is irrelevant to `spatial` v0.1 and v1.0, which only
  includes an affine transform. An affine transform  states
  its origin in `c` and `f`. `spatial:registration` problematically gave
  every grid two valid encodings. A reader that did not check the property
  placed `"node"` data half an element off, without an error, and v0.1
  implementations differed on whether they checked it. Registration is
  meaningful where an extent and an element count are derived from
  coordinate ranges, which `spatial` does not do.

- **Recommendation for implementers**:
  - **Writers**: Do not write `spatial:registration`. Write
    `spatial:transform` so that index `(0, 0)` maps to the outer corner of
    the first array element.
    - From a GDAL geotransform or a rasterio `Affine`: these are already
      corner-anchored, including for a GeoTIFF with PixelIsPoint. Write the
      coefficients unchanged.
    - From a v0.1 store with `"node"`, or any source whose origin is the
      location of the first element: keep `a`, `b`, `d`, `e` and set
      `c' = c - a/2 - b/2` and `f' = f - d/2 - e/2`.
    - Recompute `spatial:bbox` from the new transform over index `(0, 0)` to
      `(width, height)`. For an unrotated grid this moves each side outward
      by half an element.
    - This convention no longer records whether a value is a point sample or
      an area value. Writers that hold this information (for example GDAL's
      `AREA_OR_POINT`) can keep it in their own metadata until a relevant convention
      is developed.
  - **Readers of v1.0 data**: There is no property to check.
    `spatial:transform` maps index-space corners; the center of the element
    at column `i`, row `j` is the transform applied to `(i + 0.5, j + 0.5)`.
    `spatial:bbox` is the outer edge of the array elements. A store that
    declares v1.0 and carries `spatial:registration` is invalid. Report it
    and do not guess which anchor its transform uses.
  - **Readers of v0.1 data**: A store is v0.1 when the `schema_url` of its
    `spatial` declaration contains `refs/tags/v0.1`, or when the declaration
    has no `schema_url` (v1.0 requires one).
    - `spatial:registration` absent or `"pixel"`: read as v1.0.
    - `"node"`: apply the origin shift given under Writers to
      `spatial:transform`, including the transform on each `multiscales`
      layout item, then read as v1.0. Treat `spatial:bbox` as the extent of
      the element locations, half an element inside the outer edge.
    - The v0.1 text was inconsistent for `"node"`: its transform section
      placed `(0, 0)` at a corner, and its registration section placed the
      origin on the first element. The shift above assumes the second
      reading, which is what known writers and readers implemented.
  - **Validators**: The v1.0 schema rejects `spatial:registration`. Validate
    each store against the schema it declares, so that v0.1 stores with the
    property stay valid as v0.1.

### Changed

### Added

### Fixed

## [v0.1] - 2026-06-12

Initial tagged release.

[Unreleased]: https://github.com/zarr-conventions/spatial/compare/v1.0...HEAD
[v1.0]: https://github.com/zarr-conventions/spatial/compare/v0.1...v1.0
[v0.1]: https://github.com/zarr-conventions/spatial/releases/tag/v0.1