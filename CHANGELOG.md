# Changelog

Categories: **Added**, **Changed**, **Deprecated**, **Removed**, **Fixed**.
A change marked **Breaking** means data valid under the previous version
is invalid, or has a different meaning, under this one. Versions are the tags
used in `schema_url` and `spec_url`.

## [Unreleased]

## [v1.0] - 2027-01-08

### Changed

#### Convention declaration

- **Breaking**: The `spatial` entry in `zarr_conventions` must have both `uuid` and `schema_url`. In v0.1, any one of `uuid`, `schema_url` or `spec_url` was sufficient.

#### Composition with `multiscales`

- **Breaking**: When `spatial:transform_type` is `"affine"` or omitted, `spatial:transform` is required on every `layout` item.
- **Breaking**: `spatial:transform` and `spatial:shape` must not be at the root `attributes` level when a `layout` is present.
- **Breaking**: When the asset of a layout item is a group that also has `spatial:transform` or `spatial:shape`, the value on the group must be equal to the value on the layout item.

#### Reserved names

- **Breaking**: Attribute names that start with `spatial:` are reserved for this convention. The schema does not check this rule.

#### Inheritance

- **Breaking**: Each group-level property is inherited separately by the arrays that are direct children of the group. In v0.1, the text said both that group-level properties apply to arrays that do not define their own `spatial` properties, and that an array can supplement the group-level properties.

#### `spatial:registration`

- **Change**: `spatial:registration` now states only whether the origin of `spatial:transform` is the outer corner (`"pixel"`) or the center (`"node"`) of the first array element. `spatial:registration` no longer
  references GeoTIFF PixelIsArea/PixelIsPoint or whether an element holds a point sample or an area value.

- **Motivation**: In v0.1, `spatial:registration` combined two separate questions:
  1. whether an array element holds a point sample or a value for an area;
  2. whether the origin of `spatial:transform` is the outer corner of the first element or its center.

  The first question is expected to be resolved by a later version or another convention. The v0.1 text was also inconsistent for `"node"`. The transform section placed `(0, 0)` at a corner, and its registration section placed the origin on the first element. v1.0 keeps the second reading, which is what known writers and readers implemented. This change serves to prevent readers from silently placing the data half an element off.

- **Recommendation for implementers**:
  - **Writers**: Omit `spatial:registration` or write `"pixel"`.
    - From a GDAL geotransform or a rasterio `Affine`: these are already corner-anchored. Write the coefficients unchanged, with `"pixel"` registration.
    - From a source whose origin is the center of the first element: keep `a`, `b`, `d`, `e` and set `c' = c - a/2 - b/2` and `f' = f - d/2 - e/2`, then recompute `spatial:bbox` from the new transform over index `(0, 0)` to `(width, height)`.
    - Writers that know whether a value is a point sample or an area value (for example GDAL's `AREA_OR_POINT`) can keep it in their own metadata until a relevant convention is developed.
  - **Readers**: For `"node"`, shift the origin of `spatial:transform` from the center to the outer corner of the first array element by keeping `a`, `b`, `d`, `e` and setting `c' = c - a/2 - b/2` and `f' = f - d/2 - e/2`. Apply this to every transform, including the transform on each `multiscales` layout item, or report `"node"` as not supported. Do not read a `"node"` transform as `"pixel"`.
  - **Validators**: No change. The schema accepts `"pixel"` and `"node"`, as in v0.1.

#### Convention URLs

- The `schema_url` is now `https://zarr-conventions.github.io/spatial/v1.0/schema.json` and the `spec_url` is now `https://zarr-conventions.github.io/spatial/v1.0/`. In v0.1, they were `https://raw.githubusercontent.com/zarr-conventions/spatial/refs/tags/v0.1/schema.json` and `https://github.com/zarr-conventions/spatial/blob/v0.1/README.md`.

### Added

- The `"lookup"` value of `spatial:transform_type`, for data whose positions come from coordinate arrays. `spatial:transform` must not be present with this type.
- The reserved `spatial:transform_type` values `"rpc"` and `"polynomial"`.
- The rule for a `spatial:bbox` that crosses the antimeridian: `xmin` is greater than `xmax`. In all other cases, `xmin` must not be greater than `xmax`.
- The rule that the transformation is authoritative when `spatial:bbox` does not agree with it.
- The versioning policy for `v1.0` and later versions.

### Fixed

- The schema no longer has constraints next to a `$ref`, which draft-07 validators must ignore.

## [v0.1] - 2026-06-12

Initial tagged release.

[Unreleased]: https://github.com/zarr-conventions/spatial/compare/v1.0...HEAD
[v1.0]: https://github.com/zarr-conventions/spatial/compare/v0.1...v1.0
[v0.1]: https://github.com/zarr-conventions/spatial/releases/tag/v0.1
