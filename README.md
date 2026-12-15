# Spatial Convention

- **UUID**: 689b58e2-cf7b-45e0-9fff-9cfc0883d6b4
- **Name**: "spatial"
- **Schema URL**: "<https://raw.githubusercontent.com/zarr-conventions/spatial/refs/tags/v0.1/schema.json>"
- **Spec URL**: "<https://github.com/zarr-conventions/spatial/blob/v0.1/README.md>"
- **Scope**: Array, Group
- **Extension Maturity Classification**: Pilot
- **Owner**: @maxrjones, @emmanuelmathot, @kylebarron

## Description

This Zarr Convention defines metadata for describing the relationship between array indices and spatial coordinates. All properties use the `spatial:` namespace prefix. Properties are placed at the root `attributes` level following the [Zarr Conventions Specification](https://github.com/zarr-conventions/zarr-conventions-spec) except as described below with `multiscales`.

### Scope

The `spatial` convention describes the **two horizontal (X/Y) spatial axes only**. Arrays may have additional dimensions (bands, time, depth/Z, etc.); the `spatial` properties simply identify and describe the two X/Y axes of such arrays. Any non-X/Y axis is out of scope for this convention and is expected to be described by another convention (e.g., CF coordinate variables for Z/time, or a future n-dimensional coordinate convention).

This convention is designed to be composable with other conventions:

- Combine with the [`proj`] convention to add coordinate reference system (CRS) information for geospatial data
- Combine with the [`multiscales`] convention to define spatial properties at different resolution levels
- Use standalone for non-geospatial data that has spatial relationships (e.g., microscopy, medical imaging)

[`proj`]: https://github.com/zarr-conventions/proj
[`multiscales`]: https://github.com/zarr-conventions/multiscales

Examples:

- [Composition with `proj`](examples/proj.json)
- [Composition with `multiscales`](examples/multiscales.json)
- [Composition with `multiscales`, without an affine transform](examples/multiscales-non-affine.json)

## Motivation

- **Modular design**: Separates spatial coordinate information from CRS definitions, allowing each to be used independently
- **Broad applicability**: Useful for both geospatial and non-geospatial data with spatial relationships
- **Simplicity**: No complex inheritance or override mechanisms needed
- **Interoperability**: Compatible with existing geospatial tools (GDAL, rasterio) when composed with CRS information
- **Composability**: Can extend other conventions like [`multiscales`] with spatial-specific properties

## Convention Registration

The convention must be registered in `zarr_conventions`:

```json
{
  "zarr_conventions": [
    {
      "schema_url": "https://raw.githubusercontent.com/zarr-conventions/spatial/refs/tags/v0.1/schema.json",
      "spec_url": "https://github.com/zarr-conventions/spatial/blob/v0.1/README.md",
      "uuid": "689b58e2-cf7b-45e0-9fff-9cfc0883d6b4",
      "name": "spatial",
      "description": "Spatial coordinate information"
    }
  ]
}
```

The [Zarr Conventions Specification](https://github.com/zarr-conventions/zarr-conventions-spec) defines the Convention Metadata Object and how a reader identifies the convention.

## Applicable To

This convention can be used with these parts of the Zarr hierarchy:

- [x] Group
- [x] Array

## Inheritance Model

The `spatial` convention uses the group-to-array inheritance of the [`proj`] convention: group-level properties apply to the arrays that are direct children of the group. There is one difference. In `spatial`, each property is inherited separately. In `proj`, the three CRS properties are one set.

1. **Group-level definition**: When `spatial` properties are defined at the group level, they apply to the arrays that are direct children of that group. Each group-level property applies to a child array only when the array does not define that property. Group-level properties do not apply to groups or arrays deeper in the hierarchy (e.g., grandchildren).
2. **Array-level override**: An array can define its own `spatial` properties. Each property that the array defines replaces the group-level property with the same name. The array inherits the other group-level properties.

## Properties

All properties use the `spatial:` namespace prefix and are placed at the root `attributes` level. When composed with [`multiscales`], `spatial:transform` MUST be placed inside each `layout` item (when `spatial:transform_type` is `"affine"` or omitted) and `spatial:shape` MAY be placed there, to specify values per resolution level. In that case, `spatial:transform` and `spatial:shape` MUST NOT be placed at the root `attributes` level (see [Usage with `multiscales` convention](#usage-with-multiscales-convention)).

| Property                   | Type        | Description                                                         | Required | Reference                                        |
| -------------------------- | ----------- | ------------------------------------------------------------------- | -------- | ------------------------------------------------ |
| **spatial:dimensions**     | `string[2]` | Names of the two X/Y spatial dimensions (e.g., ["y", "x"])          | On arrays | [spatial:dimensions](#spatialdimensions)         |
| **spatial:bbox**           | `number[4]` | 2D bounding box [xmin, ymin, xmax, ymax]                            | No       | [spatial:bbox](#spatialbbox)                     |
| **spatial:transform_type** | `string`    | Type of coordinate transformation (default: "affine")               | No       | [spatial:transform_type](#spatialtransform_type) |
| **spatial:transform**      | `number[6]` | 2D affine transformation coefficients                               | Conditional | [spatial:transform](#spatialtransform)           |
| **spatial:shape**          | `integer[2]`| Shape of the two spatial dimensions [height, width]                 | No       | [spatial:shape](#spatialshape)                   |
| **spatial:registration**   | `string`    | Grid cell registration (i.e., raster space) type (default: "pixel") | No       | [spatial:registration](#spatialregistration)     |

### Additional Properties

Additional properties are allowed. Names that start with `spatial:` are reserved (see [Versioning and Compatibility](#versioning-and-compatibility)).

### spatial:dimensions

Names of the array dimensions that have spatial coordinates.

- **Type**: `string[2]`
- **Required**: Yes on arrays; optional on groups (where it acts as a default for child arrays).

Identifies which of the array's dimensions correspond to spatial axes. This is particularly useful when arrays have non-spatial dimensions as well (e.g., time, bands).

Each entry in `spatial:dimensions` MUST match one of the names declared in the array's [`dimension_names`](https://github.com/zarr-developers/zarr-specs/blob/main/docs/v3/core/index.rst#dimension_names) metadata field (a top-level field of the Zarr V3 array metadata, not an attribute). Arrays using this convention MUST therefore declare `dimension_names`.

The list in `spatial:dimensions` itself is **ordered by axis role**: the first entry names the dimension carrying the logical Y axis; the second entry names the dimension carrying the logical X axis. This ordering is what allows `spatial:transform` (and other consumers using `(x, y)` semantics) to resolve which array dimension is X and which is Y automatically without fragile parsing of the strings.

For 2D spatial data, provide 2 entries, e.g. `["y", "x"]` or `["lat", "lon"]`. The corresponding array may store these dimensions in any order; for example, an array with `dimension_names = ["time", "lon", "lat"]` and `spatial:dimensions = ["lat", "lon"]` declares that `"lat"` is the Y axis (at array position 2) and `"lon"` is the X axis (at array position 1). The remaining `"time"` dimension (at array position 0) is a non-spatial axis and is not described by this convention.

The convention does not constrain the physical axis order of the array. A reader locates each spatial axis in the array by looking up its name in `dimension_names`.

### spatial:bbox

Bounding box in coordinate space

- **Type**: `number[4]`
- **Required**: No

Bounding box of the X/Y spatial extent in the coordinate space: `[xmin, ymin, xmax, ymax]` (exactly 4 elements).

The coordinates represent the minimum and maximum values along the X and Y axes. The interpretation of these coordinates depends on any associated coordinate reference system (e.g., from the [`proj`] convention) or can represent abstract spatial units. `x` and `y` have the same meaning as in [`spatial:transform`](#spatialtransform).

`spatial:bbox` is an approximate extent, for example for discovery or for a rough intersection test. A reader locates the data with the transformation that [`spatial:transform_type`](#spatialtransform_type) names. For the affine type, this is `spatial:transform`. When `spatial:bbox` does not agree with that transformation, the transformation is authoritative.

When the coordinate reference system is geographic (longitude and latitude) and the extent crosses the antimeridian, `xmin` is the western-most longitude and `xmax` is the eastern-most longitude, so `xmin` is greater than `xmax` (e.g., `[177.0, -20.0, -178.0, -16.0]`). This is the same rule as for a GeoJSON bounding box ([RFC 7946, section 5.2](https://datatracker.ietf.org/doc/html/rfc7946#section-5.2)) and a STAC `bbox`. In all other cases, `xmin` MUST NOT be greater than `xmax`.

### spatial:transform_type

Type of coordinate transformation

- **Type**: `string`
- **Required**: No
- **Default**: `"affine"`

Specifies the type of transformation used to map array indices to spatial coordinates. This property enables support for various transformation models.

**Currently defined types:**

- `"affine"`: Affine transformation using `spatial:transform` coefficients (default if omitted)
- `"lookup"`: The position of each element comes from coordinate arrays, not from a formula. `spatial:transform` MUST NOT be present, on the array or group and on the layout items of a `multiscales` layout. This version does not define how a reader finds the coordinate arrays; another convention, or a later `v1.x` version of this convention, can define it.

**Reserved names**: The values `"rpc"` (Rational Polynomial Coefficients) and `"polynomial"` are reserved for these two transformation models. They can be used with this version, but this version does not fully specify them: it does not define the properties that hold their parameters. A later version of this convention specifies them.

**Custom types**: Other values are permitted for domain-specific use cases. For a custom type, the definition of that type says how a reader locates the data.

For every type, including `"affine"`, `spatial:bbox` is an approximate extent and not the source of the position (see [`spatial:bbox`](#spatialbbox)).

When `spatial:transform_type` is omitted, implementations MUST assume `"affine"` for backwards compatibility. Implementations encountering unknown transform types SHOULD handle them gracefully (e.g., warn or skip processing rather than fail).

### spatial:transform

Affine transformation coefficients

- **Type**: `number[6]`
- **Required**: Conditional. Required when `spatial:transform_type` is `"affine"` or omitted.

Mapping from array index space to coordinate space that preserves points, straight lines, and ratios, including scaling, rotating, or translating. Used when `spatial:transform_type` is `"affine"` or omitted (default behavior).

Exactly 6 elements `[a, b, c, d, e, f]`; the implicit last row of the homogeneous matrix is `0, 0, 1` and is omitted.

The 2D transformation maps array indices (col_index, row_index) to spatial coordinates (x, y) according to:

```txt
  [x]   [a, b, c]   [col_index]
  [y] = [d, e, f] * [row_index]
  [1]   [0, 0, 1]   [    1    ]
```

Which expands to:

- `x = a*col_index + b*row_index + c`
- `y = d*col_index + e*row_index + f`

Here `col_index` is the integer array index along the X-axis dimension (named in `spatial:dimensions[1]`); `row_index` is the integer array index along the Y-axis dimension (named in `spatial:dimensions[0]`). The transform is therefore independent of the array's physical axis order: a reader locates the X and Y array positions via `dimension_names` and supplies the corresponding indices.

When a coordinate reference system is associated with the [`proj`] convention, that convention defines which axis of the CRS is `x` and which axis is `y` (see [Axis order](https://github.com/zarr-conventions/proj#axis-order)).

Where:

- `a`: Change in `x` between adjacent elements along the X dimension
- `b`: Change in `x` between adjacent elements along the Y dimension
- `c`: `x` at `(col_index, row_index) = (0, 0)`
- `d`: Change in `y` between adjacent elements along the X dimension
- `e`: Change in `y` between adjacent elements along the Y dimension
- `f`: `y` at `(col_index, row_index) = (0, 0)`

For a transform without rotation, `b` and `d` are 0, and `a` and `e` are the signed element spacings in `x` and `y`. `e` is negative when `y` decreases along the Y dimension, which is the usual case for images stored with the top of the image at index 0 (for example, a north-up geospatial raster).

#### Coordinate convention

The meaning of the index-space point `(col_index, row_index) = (0, 0)` depends on [`spatial:registration`](#spatialregistration):

- **`"pixel"` (default):** `(0, 0)` is the **top-left corner**, in index space, of the first array element, and `(width, height)` is the bottom-right corner of the last array element. The center of the first array element is at `(0.5, 0.5)`. Coefficients `c` and `f` give the coordinates of that corner. This follows the GDAL geotransform and Python's Affine library convention.
- **`"node"`:** `(0, 0)` is the **location (node)** of the first array element, and `(width - 1, height - 1)` is the location of the last array element. Coefficients `c` and `f` give the coordinates of that node.

This matches the [GeoTIFF raster space model](http://docs.opengeospatial.org/is/19-008r4/19-008r4.html#_raster_space), where the model tie point at `(0, 0)` gives a corner for PixelIsArea and a point location for PixelIsPoint.

Note: With `"pixel"` registration, Rasterio's `xy()` and `rowcol()` methods automatically add/subtract 0.5 to convert between pixel coordinates and corner coordinates. For example, `transformer.xy(0, 0)` is equivalent to applying this transform to `(0.5, 0.5)`, giving the coordinate at the center of the first pixel.

#### Coefficient ordering

This format uses the Rasterio/Affine coefficient ordering: `[a, b, c, d, e, f]`

This is the same ordering used by:

- [Rasterio's `Affine` transformation](https://rasterio.readthedocs.io/en/stable/topics/transforms.html) and `.transform` attribute
- Python's [`Affine`] library
- The matrix form commonly used in geospatial Python libraries

[`Affine`]: https://affine.readthedocs.io/en/latest/

**Converting to/from GDAL's coefficient ordering:**

GDAL's [`GetGeoTransform`] uses a different order: `[c, a, b, f, d, e]` or `[GT(0), GT(1), GT(2), GT(3), GT(4), GT(5)]`

[`GetGeoTransform`]: https://gdal.org/en/stable/tutorials/geotransforms_tut.html

```python
# From GDAL GetGeoTransform to spatial:transform
gdal_gt = src.GetGeoTransform()  # [GT(0), GT(1), GT(2), GT(3), GT(4), GT(5)]
spatial_transform = [gdal_gt[1], gdal_gt[2], gdal_gt[0],
                     gdal_gt[4], gdal_gt[5], gdal_gt[3]]

# From Rasterio Affine to spatial:transform
from affine import Affine
affine_transform = src.transform  # Affine object
spatial_transform = list(affine_transform)[:6]  # Direct conversion
```

These conversions apply to `"pixel"` registration. GDAL and Rasterio transforms refer to the corner of the first pixel. For `"node"` registration, shift the origin by half a pixel (`c + a/2 + b/2`, `f + d/2 + e/2`).

#### Usage with [`multiscales`] convention

The multiscales convention defines the relation between a resolution level and the level that it is derived from (`derived_from`) with a `scale` and a `translation`. The `scale` is the ratio of the cell size of the level to the cell size of the level that it is derived from.

This is a domain-agnostic affine transformation (scale followed by translation). When composing with the `spatial` convention, the interpretation depends on `spatial:registration`:

When `spatial:registration` is `"pixel"` (the default), the pixel origin is defined by the `spatial:transform` (coefficients `c` and `f`) at each layout level. For standard geospatial overviews where all resolution levels share the same coordinate origin, the multiscales `translation` should be `[0.0, 0.0]`—only the pixel resolution (scale) changes between levels.

The `spatial:transform` origin coordinates (`c`, `f`) remain constant across levels, while the pixel size (`a`, `e`) varies according to the resolution. Implementations must ensure consistency: if a level has `"scale": [2.0, 2.0]`, its `spatial:transform` pixel dimensions should be twice those of the level named in its `derived_from`.

Non-zero translation values are valid when there are actual spatial offsets between levels (e.g., cropped extents), but this is uncommon for georeferenced image pyramids.

**Requirement:** When the `multiscales` attribute with a `layout` is present and `spatial:transform_type` is `"affine"` or omitted, `spatial:transform` MUST be specified on every layout item. In all cases, `spatial:transform` and `spatial:shape` MUST NOT appear at the root `attributes` level when a `layout` is present, because a root-level value does not identify the resolution level that it describes. It is recommended to also specify `spatial:shape` on every layout item.

When the asset of a layout item is a group, and that group also has `spatial:transform` or `spatial:shape`, the value on the group MUST be equal to the value on the layout item.

`spatial:transform_type` is set at the root `attributes` level and applies to all the layout items. A pyramid on a grid that has no affine transform (for example swath data or a curvilinear grid) declares a non-affine `spatial:transform_type`, for example `"lookup"`. Its layout items then have no `spatial:transform`, and the coordinate arrays of each level give the geolocation.

See [examples/multiscales.json](examples/multiscales.json) for a complete example, and [examples/multiscales-non-affine.json](examples/multiscales-non-affine.json) for a pyramid with the `"lookup"` type.

### spatial:shape

Shape of spatial dimensions

- **Type**: `integer[2]`
- **Required**: No

Specifies the size of the two X/Y spatial axes in array index units: `[height, width]` corresponding to `[y, x]` (exactly 2 elements).

This property is particularly useful when:

- The spatial shape differs from the full array shape (e.g., when the array includes non-spatial dimensions such as time, bands, or Z)
- Used with multiscales convention to specify shape at different resolution levels
- Documenting the spatial extent explicitly

### spatial:registration

Grid cell registration type

- **Type**: `string`
- **Required**: No
- **Default**: `"pixel"`
- **Valid values**: `"node"` or `"pixel"`

Specifies whether the grid uses node registration (grid-registered) or pixel registration (cell-registered). This property is particularly important for grids where the interpretation of coordinate ranges differs between registration types.

#### Node Registration (grid/node)

Node-registered grids have cells centered on the grid-lines. The coordinate ranges (`spatial:bbox` and `spatial:transform`) refer to the centers of the cells on the outside border of the grid, and the footprints of the cells extend 1/2 cell width outside these ranges.

- Cells are centered on coordinate points
- Commonly used for discrete point data representation
- A global grid will have cells centered directly on the North and South Poles
- Has one more row and one more column than a pixel-registered grid with identical range

#### Pixel Registration (cell/pixel)

Pixel-registered grids have cells lying between the grid-lines. The coordinate ranges refer to the outside edges of the boundaries of the grid.

- Cell boundaries align with coordinate points
- Commonly used in images to prevent edge pixels from being cut in half
- A global grid will touch the edges of the poles without covering their centers
- Each cell in one registration overlaps quadrants of four cells in the corresponding node-registration

#### Important considerations

- Converting between registration types results in relief flattening, as each cell in one registration overlies corners of four cells in the other
- The conversion process averages values, reducing local highs and raising local deeps
- Most grid applications recognize both types, but misidentifying the registration can shift cell locations and data
- This property helps tools correctly interpret the relationship between array indices and spatial coordinates

When `spatial:registration` is omitted, implementations MUST assume `"pixel"` registration for backwards compatibility.

#### Relationship to other formats

This property corresponds to similar concepts in other geospatial formats:

- **GeoTIFF**: `"pixel"` = PixelIsArea (default), `"node"` = PixelIsPoint
- **GMT**: `"pixel"` = pixel registration, `"node"` = gridline registration
- **NetCDF-CF**: Related to the interpretation of coordinate bounds

#### References

For more detailed information on grid cell registration concepts:

- NOAA NCEI: [Grid Cell Registration](https://www.ncei.noaa.gov/products/grid-cell-registration)
- GMT Documentation: [Grid registration](https://docs.generic-mapping-tools.org/6.4/cookbook/options.html#option-nodereg)
- GeoTIFF Specification: [Section 2.5.2.2 Raster Space](http://docs.opengeospatial.org/is/19-008r4/19-008r4.html#_raster_space)

## Examples

### Basic Array Example with Spatial Convention Only

For non-geospatial data or when CRS is not needed:

```json
{
  "zarr_format": 3,
  "node_type": "array",
  "dimension_names": ["y", "x"],
  "attributes": {
    "zarr_conventions": [
      {
        "schema_url": "https://raw.githubusercontent.com/zarr-conventions/spatial/refs/tags/v0.1/schema.json",
        "spec_url": "https://github.com/zarr-conventions/spatial/blob/v0.1/README.md",
        "uuid": "689b58e2-cf7b-45e0-9fff-9cfc0883d6b4",
        "name": "spatial",
        "description": "Spatial coordinate information"
      }
    ],
    "spatial:dimensions": ["y", "x"],
    "spatial:shape": [1024, 1024],
    "spatial:transform": [1.0, 0.0, 0.0, 0.0, -1.0, 1024.0],
    "spatial:bbox": [0.0, 0.0, 1024.0, 1024.0],
    "spatial:registration": "pixel"
  }
}
```

### DEM with Node Registration

For a Digital Elevation Model using node registration (grid-registered):

```json
{
  "zarr_format": 3,
  "node_type": "array",
  "dimension_names": ["y", "x"],
  "attributes": {
    "zarr_conventions": [
      {
        "schema_url": "https://raw.githubusercontent.com/zarr-conventions/spatial/refs/tags/v0.1/schema.json",
        "spec_url": "https://github.com/zarr-conventions/spatial/blob/v0.1/README.md",
        "uuid": "689b58e2-cf7b-45e0-9fff-9cfc0883d6b4",
        "name": "spatial",
        "description": "Spatial coordinate information"
      }
    ],
    "spatial:dimensions": ["y", "x"],
    "spatial:shape": [3601, 3601],
    "spatial:transform": [
      0.000277777778, 0.0, -180.0, 0.0, -0.000277777778, 90.0
    ],
    "spatial:bbox": [-180.0, 89.0, -179.0, 90.0],
    "spatial:registration": "node"
  }
}
```

In this example, the grid has 3601 x 3601 cells at a spacing of 1 arc-second, covering -180° to -179° longitude and 89° to 90° latitude. With node registration, cells are centered on the coordinate points, including cells centered exactly on the North Pole (90°). The cell footprints extend 1/2 cell width (approximately 0.00013889°) beyond these ranges.

### Composition with the `proj` Convention

For geospatial data, combine `spatial` with `proj` for complete coordinate information:

```json
{
  "zarr_format": 3,
  "node_type": "array",
  "dimension_names": ["Y", "X"],
  "attributes": {
    "zarr_conventions": [
      {
        "schema_url": "https://raw.githubusercontent.com/zarr-conventions/proj/refs/tags/v0.1/schema.json",
        "spec_url": "https://github.com/zarr-conventions/proj/blob/v0.1/README.md",
        "uuid": "f17cb550-5864-4468-aeb7-f3180cfb622f",
        "name": "proj",
        "description": "Coordinate reference system information for geospatial data"
      },
      {
        "schema_url": "https://raw.githubusercontent.com/zarr-conventions/spatial/refs/tags/v0.1/schema.json",
        "spec_url": "https://github.com/zarr-conventions/spatial/blob/v0.1/README.md",
        "uuid": "689b58e2-cf7b-45e0-9fff-9cfc0883d6b4",
        "name": "spatial",
        "description": "Spatial coordinate information"
      }
    ],
    "proj:code": "EPSG:3857",
    "spatial:dimensions": ["Y", "X"],
    "spatial:bbox": [
      -20037508.342789244, -20037508.342789244, 20037508.342789244,
      20037508.342789244
    ],
    "spatial:transform": [
      156543.03392804097, 0.0, -20037508.342789244, 0.0, -156543.03392804097,
      20037508.342789244
    ]
  }
}
```

### Composability with Multiscales

The spatial: convention can extend multiscales layouts by adding spatial properties to individual resolution levels:

```json
{
  "zarr_conventions": [
    {
      "schema_url": "https://raw.githubusercontent.com/zarr-conventions/multiscales/refs/tags/v0.1/schema.json",
      "spec_url": "https://github.com/zarr-conventions/multiscales/blob/v0.1/README.md",
      "uuid": "d35379db-88df-4056-af3a-620245f8e347",
      "name": "multiscales",
      "description": "Multiscale layout of zarr datasets"
    },
    {
      "schema_url": "https://raw.githubusercontent.com/zarr-conventions/proj/refs/tags/v0.1/schema.json",
      "spec_url": "https://github.com/zarr-conventions/proj/blob/v0.1/README.md",
      "uuid": "f17cb550-5864-4468-aeb7-f3180cfb622f",
      "name": "proj",
      "description": "Coordinate reference system information for geospatial data"
    },
    {
      "schema_url": "https://raw.githubusercontent.com/zarr-conventions/spatial/refs/tags/v0.1/schema.json",
      "spec_url": "https://github.com/zarr-conventions/spatial/blob/v0.1/README.md",
      "uuid": "689b58e2-cf7b-45e0-9fff-9cfc0883d6b4",
      "name": "spatial",
      "description": "Spatial coordinate information"
    }
  ],
  "multiscales": {
    "layout": [
      {
        "asset": "r10m",
        "transform": {
          "scale": [1.0, 1.0],
          "translation": [0.0, 0.0]
        },
        "spatial:shape": [1200, 1200],
        "spatial:transform": [10.0, 0.0, 500000.0, 0.0, -10.0, 5000000.0]
      },
      {
        "asset": "r20m",
        "derived_from": "r10m",
        "transform": {
          "scale": [2.0, 2.0],
          "translation": [0.0, 0.0]
        },
        "spatial:shape": [600, 600],
        "spatial:transform": [20.0, 0.0, 500000.0, 0.0, -20.0, 5000000.0]
      }
    ]
  },
  "proj:code": "EPSG:32633",
  "spatial:dimensions": ["Y", "X"],
  "spatial:bbox": [500000.0, 4988000.0, 512000.0, 5000000.0]
}
```

In this example:

- The group-level `proj:code`, `spatial:dimensions` and `spatial:bbox` apply to the arrays that are direct children of this group (see [Inheritance Model](#inheritance-model)). When the layout assets are arrays, these are the resolution levels
- When the layout assets are groups, the arrays are not direct children of this group. Each of these groups then declares `proj` and `spatial` again for its own arrays
- Each layout item has its own `spatial:shape` and `spatial:transform` specific to that resolution
- The multiscales convention defines the relative transformations between levels via the `transform` object
- This enables efficient storage of multi-resolution geospatial data with proper georeferencing at each level
- Note how CRS information (`proj`) is separated from spatial coordinate information (`spatial`)

## FAQ

### Why are `spatial` and [`proj`] separate conventions?

As explained in the [rasterio documentation](https://rasterio.readthedocs.io/): "There are two parts to the georeferencing of raster datasets: the definition of the local, regional, or global system in which a raster's pixels are located; and the parameters by which pixel coordinates are transformed into coordinates in that system."

This fundamental distinction motivated the design decision ([zarr-conventions issue #9](https://github.com/zarr-conventions/zarr-conventions/issues/9)) to separate these concerns into two conventions:

1. **[`proj`]:** defines the coordinate reference system (CRS): the "local, regional, or global system" using EPSG codes, WKT2, or PROJJSON
2. **`spatial`:** Defines the coordinate transformation: the "parameters by which pixel coordinates are transformed" including transform matrices, bounding boxes, and dimension mappings

This separation provides several benefits:

- **Broader applicability**: Bounds and transforms are useful beyond geospatial data (microscopy, medical imaging)
- **Simpler model**: No need for complex inheritance or override mechanisms - CRS can be defined at group level, while spatial coordinates vary per array
- **Cleaner conceptual model**: Each convention has a single, well-defined purpose
- **Tool interoperability**: Non-geospatial tools can use spatial coordinates without understanding CRS specifications
- **Modular composition**: Each convention can evolve independently

### How does this compare to the STAC Projection Extension?

The STAC Projection Extension combines CRS and spatial coordinate information in a single extension. This spatial convention takes a different approach:

- **STAC approach**: Single `proj` extension with both CRS (`proj:epsg`, `proj:wkt2`) and coordinates (`proj:bbox`, `proj:transform`)
- **This approach**: Separate conventions - `proj` for CRS, `spatial` for coordinates

Both approaches are valid. The separated approach prioritizes modularity and broader applicability, while STAC prioritizes simplicity for the geospatial-only use case.

### Can I use `spatial` without [`proj`]?

Yes! The `spatial` convention is useful on its own for:

- Non-geospatial data with spatial relationships (microscopy, medical imaging)
- Data where coordinates are in abstract units
- Workflows that don't need formal CRS definitions
- Cases where CRS information is managed separately

### Does `spatial` replace explicit coordinate arrays?

**Yes, for affine cases.** The `spatial:transform` provides *implicit* coordinates: applying the affine matrix to an array index yields the coordinate of that cell, so explicit per-axis `x`/`y` coordinate arrays (as commonly stored alongside NetCDF/xarray data) are not required and would be redundant.

Storing explicit coordinate arrays is still allowed — for instance, when:

- Coordinates are non-affine (irregular spacing, curvilinear grids, swath data) and cannot be expressed by `spatial:transform_type: "affine"`. Such data declares `spatial:transform_type: "lookup"` (see [spatial:transform_type](#spatialtransform_type)).
- You want xarray/CF tooling to discover coordinates by name without computing them from the transform.

In those cases the explicit coordinate arrays carry the values; `spatial` still describes the spatial dimensions and any bounding box, and `proj` (if present) defines the CRS those values live in.

### Can I use spatial: at the group level?

Yes, `spatial` properties can be defined at both group and array levels. When defined at the group level:

- Each property applies to the direct child arrays that don't define that property
- This is useful when multiple arrays share the same spatial coordinate system
- Arrays can define their own `spatial` properties; each one replaces the group-level property with the same name

This is particularly useful with multiscales when the resolution levels are arrays: the CRS (`proj`) is shared but spatial properties (`spatial:shape`, `spatial:transform`) vary per resolution level. When the resolution levels are groups, each level group declares `proj` and `spatial` for its own arrays, because group-level properties do not apply to grandchildren.

### Which one should I use when `spatial:bbox` and `spatial:transform` do not agree?

The two properties have different purposes. `spatial:transform` gives the mapping from array indices to coordinates. `spatial:bbox` gives a quick extent of the data, for example for discovery or for a rough intersection test.

For an affine transform, the extent can be computed from `spatial:transform` and the size of the spatial dimensions, so the two values can differ slightly because of floating-point rounding. In that case, use `spatial:transform` for the position of the data and treat `spatial:bbox` as an approximate extent.

### What's required when using spatial: with proj?

When composing `spatial` with a `proj` convention:

- Both conventions must be listed in `zarr_conventions`
- `spatial:dimensions` must be provided on each array, or on its direct parent group (see [Inheritance Model](#inheritance-model)), to identify which of the array's `dimension_names` are spatial
- The coordinate values in `spatial:bbox` and `spatial:transform` should be in the coordinate system defined by `proj`

### How does the convention support different transformation types?

The `spatial:transform_type` property enables extensibility for different coordinate transformation models:

- **Current support**: Only `"affine"` transformations are currently defined
- **Default behavior**: When `spatial:transform_type` is omitted, affine transformation is assumed for backwards compatibility
- **Future extensions**: Additional transform types (e.g., RPC, polynomial, lookup tables) can be added in future versions without breaking existing implementations
- **Custom types**: Domain-specific transform types are allowed for specialized use cases
- **Forward compatibility**: The convention does not use a fixed enum, allowing new transform types to be added without invalidating old schemas

Implementations should handle unknown transform types gracefully (warn or skip) rather than failing, ensuring forward compatibility as new transform types are standardized.

### What about a Z (depth/altitude) dimension or 3D data?

In v0.1, `spatial` describes only the two horizontal X/Y axes. Arrays may still have additional dimensions (Z, time, bands, etc.); the `spatial` properties simply describe the X/Y axes of such arrays and say nothing about the other axes.

This is a deliberate choice for v0.1 (see [issue #10](https://github.com/zarr-conventions/spatial/issues/10)):

- No mainstream geospatial library supports 3D affine transforms — GDAL, rasterio, the Affine library, and GeoTIFF are all strictly 2D. CF/NetCDF treats vertical axes as independent 1D coordinate variables rather than as part of an affine transform.
- In practice the Z axis is almost always independent of X/Y (just a scale + offset, or irregular coordinate values), so a full 3D affine with XZ/YZ rotation would be overkill.
- Keeping v0.1 small and stable lets the convention be adopted broadly for the well-understood 2D case before adding spec surface area driven by less common use cases.

Non-X/Y axes (Z, time, bands, …) can be described by composing with another convention, e.g., a CF-style coordinate variable convention. A future revision of `spatial` (or a sibling convention) may add explicit ND coordinate semantics once the ecosystem need and design are clear.

### How does spatial:registration relate to GeoTIFF PixelIsArea/PixelIsPoint?

The `spatial:registration` property directly maps to GeoTIFF's raster space concepts:

- **`spatial:registration: "pixel"`** (default) = **GeoTIFF PixelIsArea**: Pixels represent areas/cells with boundaries at coordinate points. An N×M image covers bounds (0,0) to (N,M).

- **`spatial:registration: "node"`** = **GeoTIFF PixelIsPoint**: Pixel values are point measurements at coordinate locations. An N×M image covers bounds (0,0) to (N-1,M-1).

When converting GeoTIFF data to Zarr, use `spatial:registration: "node"` for PixelIsPoint GeoTIFFs and `spatial:registration: "pixel"` (or omit it) for PixelIsArea GeoTIFFs.

### When should I use node vs pixel registration?

The choice between node and pixel registration depends on your data type and how it should be interpreted:

**Use node registration when:**

- Representing discrete point measurements (e.g., weather station data interpolated to a grid)
- Working with Digital Elevation Models where elevation values represent specific coordinate points
- You need cells centered on specific coordinate values (e.g., cells at exactly 0°, 1°, 2° longitude)
- Converting from point data to a gridded format
- Converting GeoTIFF data with PixelIsPoint
- Working with data formats that traditionally use grid registration (e.g., some GMT gridline grids, NetCDF grids)

**Use pixel registration when:**

- Working with imagery or raster data where pixels represent areas
- Cell boundaries need to align with specific coordinate values
- Processing data where edge pixels should not be cut in half at boundaries
- Converting GeoTIFF data with PixelIsArea (the GeoTIFF default)
- Working with formats that traditionally use cell registration (e.g., most GeoTIFFs, COG)
- Composing with the multiscales convention for image pyramids

**Important notes:**

- A node-registered grid with shape [n, m] covering the same extent as a pixel-registered grid will have one more row and column
- For example, a 1° global grid: node registration would be 181 x 361 (cells at -90° to 90° and -180° to 180°), while pixel registration would be 180 x 360 (cells between these values)
- When in doubt, use pixel registration (the default) as it's more common for imagery and prevents edge artifacts

## Versioning and Compatibility

This convention is identified by its permanent UUID (`689b58e2-cf7b-45e0-9fff-9cfc0883d6b4`). The UUID MUST NOT change across versions.

From `v1.0`, the convention follows the compatibility rules of [Semantic Versioning](https://semver.org/), using only a major and a minor number. The `v0.x` versions were pre-stable. The version is the tag in the `schema_url` (for example, `v1.0`), which is required. The `spec_url` is optional; when it is present, its tag MUST agree with the tag in the `schema_url`. The convention does not define a separate `version` attribute. This means:

- A minor version (for example, `v1.0` to `v1.1`) only adds optional properties, or permitted values for existing properties. Data that is valid for `v1.0` stays valid, with the same meaning, for each later `v1.x` version.
- Attribute names that start with `spatial:` are reserved for this convention. Writers MUST NOT use a `spatial:` name that this convention does not define, so that a later minor version can define it.
- Forward compatibility is not guaranteed: data that declares `v1.1` does not validate against the `v1.0` schema, and a reader written for `v1.0` may not understand a property or value that `v1.1` adds.
- A change that makes valid data invalid, or that changes its meaning, needs a new major version.
- A tag is never moved. There is no patch number, so a correction to the text that changes no requirement is published as a new minor version.

The schema of each `v1.x` version accepts the `schema_url` and `spec_url` of that version and of each earlier `v1.x` version. It does not accept the URLs of a later version, of `v0.x`, or of another major version.

### Compatibility Guarantees

Per the Zarr Conventions Framework, this convention is safely ignorable: it changes only how data is *interpreted*, never how it is encoded or stored.

- An implementation that does not recognize this convention (by its UUID), or that encounters a newer version of it, MUST still be able to read the underlying Zarr arrays correctly.
- Implementations SHOULD gracefully handle unknown optional fields rather than failing, so that additive changes do not break existing readers.
- A reader that finds a value that it does not recognize for a `spatial:` property SHOULD treat that property as unreadable and report it, rather than guess its meaning.

## Acknowledgements

The template is based on the [STAC extensions template](https://github.com/stac-extensions/template/blob/main/README.md).

The convention was copied and modified from
<https://github.com/zarr-developers/zarr-extensions/pull/21> and [https://github.com/EOPF-Explorer/data-model/blob/main/attributes/geo/proj/](https://github.com/EOPF-Explorer/data-model/blob/main/attributes/geo/proj/).
