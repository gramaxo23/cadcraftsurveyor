# CADCraft Survey

`cadcraft-survey` is the surveying and civil-site analysis library in the CADCraft workspace.
It is intentionally independent of egui and the drawing database so calculation logic can be
tested separately and reused by desktop, CLI, MCP and other future clients.

> **Release status:** engineering prototype / supervised evaluation. This crate is not certified
> for legal cadastral determinations, unsupervised construction set-out or contractual quantity
> measurement. See [the production-readiness gate](../../docs/surveying-production-readiness.md).

## Capability reference

| Module / area | API and functionality |
|---|---|
| Point data | `import_points_csv`, `PointFormat`, `SurveyPoint`, `export_pnezd_csv`, `group_points_by_code` |
| COGO | `cogo`: direct/inverse calculations, azimuths, infinite-line intersection and traverse closure diagnostics |
| Traverse adjustment | `cogo::adjustment`: Bowditch/compass-rule adjustment |
| Units and CRS metadata | `civil::LinearUnit`, `SurveyCrsMetadata`, axis order and coordinate-use metadata, explicit scale-factor helper; `CoordinateOperation2D` with source/target metadata, method, stated accuracy and reference |
| Control fit | Existing three-control affine fit plus redundant unweighted 2D similarity fit with residuals, RMS and maximum residual |
| Parcels | `ParcelBoundary`, stable area/perimeter/centroid metrics, point-in-polygon classification, edge bearings/distances, atomic vertex insert/move/remove, text edge schedule report; `parcel_area`, `parcel_perimeter` |
| Terrain | `Tin`: bounded triangulation, scale-independent elevation queries, deduplicated contour segments, branch-aware contour polylines and regular-grid cut/fill |
| Alignment | `HorizontalAlignment`: stationing, offsets and station equations |
| Profiles | `VerticalProfile`: linear elevation interpolation and segment grade |
| Cross sections | `CrossSection`: cut/fill area to a datum; average-end-area volume between sections |
| Setting-out | `stakeout_deltas`: horizontal distance, whole-circle azimuth and optional elevation difference |
| CAD-neutral output | `SurveyDrawing` and survey drawing entities for points, parcel geometry, per-level contour polylines and unique TIN edges |
| Georeferenced imagery | `WorldFile::parse`, `WorldFile::pixel_to_map`, `WorldFile::image_placement`: bounded six-line world-file parsing and native IMAGE pixel-basis placement, including rotation and shear |

## CSV parsing and validation

The single-line CSV reader accepts quoted fields (including commas and escaped double quotes), empty trailing fields, and whitespace following a closing quote. It rejects unterminated quoted fields, quote characters embedded in unquoted fields, and non-whitespace data after a closing quote instead of silently toggling quote state. Numeric coordinates are parsed separately and must be finite. Multiline quoted CSV fields are not supported; each physical input line is treated as one record.

## Coordinate and measurement conventions

- `SurveyPoint.x` is easting, `y` is northing, and `elevation` is Z.
- PNEZD input order is point number, northing, easting, elevation, description.
- PENZD input order is point number, easting, northing, elevation, description.
- XYZ input order is easting, northing, elevation, with generated point numbers.
- COGO azimuths are whole-circle bearings measured clockwise from grid north.
- Alignment positive offset is to the right of increasing station.
- Linear, area and volume conversions distinguish the international foot (0.3048 m) from the US
  survey foot (1200/3937 m).
- Coordinates are not automatically transformed. All operands in a calculation must already use
  compatible coordinate systems and units.

`SurveyCrsMetadata` stores authority/code, datum, projection, geoid model, coordinate epoch,
horizontal and vertical units, axis order, grid/ground/local use and an optional combined scale
factor. Validation checks metadata consistency; it does **not** resolve EPSG definitions or perform
datum, projection, geoid or epoch transformations. A scale-factor helper does not decide the
grid-to-ground convention for the operator.

`CoordinateOperation2D` applies an explicitly supplied planar affine XY matrix and records its
source and target metadata, method, optional operation identifier/reference and optional stated
accuracy (metres). The accuracy is provenance only; it is not calculated or independently
verified. The operation preserves elevation and therefore requires matching vertical units, EN
axis order, declared coordinate use and identical epoch metadata. It cannot change epochs, apply
geoid or vertical corrections, or replace an authoritative projection/datum transformation.

## Desktop point import

The desktop application exposes **Insert → Survey CSV...**. It supports PNEZD, PENZD and XYZ,
file selection or pasted data, an optional header, a parsed-point preview and validation feedback.
The dialog can optionally generate a TIN edge network, stitched contour polylines and a closed parcel boundary from the same validated point set. Parcel mode treats CSV row order as boundary order and previews area/perimeter before import. These are imported as native CAD lines and 3D polylines on dedicated survey
layers. The engine adapter `cadcraft_engine::survey::import_csv` remains available for point-only
imports; `import_drawing` converts a complete `SurveyDrawing` into native points, 3D polylines
and lines. Survey point numbers and descriptions are stored on point entities as
`CADCRAFT_SURVEY` XDATA.

Example engine integration:

```rust
use cadcraft_engine::{survey, Session};
use cadcraft_survey::PointFormat;

fn import_control_points() -> Result<usize, Box<dyn std::error::Error>> {
    let mut session = Session::new();
    let csv = "Point,Northing,Easting,Elevation,Description\n101,5000,2000,125.5,CONTROL\n";
    let count = survey::import_csv(&mut session, csv, PointFormat::Pnezd, true)?;
    Ok(count)
}
```

## Georeferenced raster overlays

The desktop menu **Insert → Georeferenced Raster...** selects a raster image and its world file, validates the six-line transform and creates a native CAD IMAGE entity. The same capability is available through the IMAGEATTACH command/API. Pass the standard six world-file values in this order: A, D, B, E, C, F. The image's pixel dimensions come from the decoded image, not from the world file.

```json
{
  "command": "imageattach",
  "params": {
    "path": "site-orthophoto.tif",
    "worldFile": "0.25\n0\n0\n-0.25\n500000.125\n4500000.125"
  }
}
```

WorldFile::image_placement(width, height) converts pixel-centre coordinates to CADCraft's IMAGE entity convention: lower-left outer insertion point, one-pixel right vector and one-pixel up vector. It applies the half-pixel offset, preserves rotated/sheared pixel axes, rejects near-singular transforms and bounds image dimensions. The image remains an external file reference and is rendered by the existing raster pipeline.

The world file does not identify a CRS. The image coordinates and units must already match the drawing. No .prj discovery, raster reprojection, datum/geoid transformation, resampling or warping is performed. Confirm alignment against independent control before using the overlay for measurement.

## Calculation examples

```rust
use cadcraft_survey::civil::LinearUnit;

fn convert_distance() -> Result<f64, cadcraft_survey::SurveyError> {
    LinearUnit::UsSurveyFoot.convert(100.0, LinearUnit::Metre)
}
```

### Parcel boundary example

```rust
use cadcraft_survey::{ParcelBoundary, Vec2};

fn parcel_edge_report() -> Result<String, cadcraft_survey::SurveyError> {
    let mut boundary = ParcelBoundary::new(vec![
        Vec2 { x: 100.0, y: 200.0 },
        Vec2 { x: 140.0, y: 200.0 },
        Vec2 { x: 140.0, y: 230.0 },
        Vec2 { x: 100.0, y: 230.0 },
    ])?;

    // Each edit is validated before it replaces the existing ring.
    boundary.insert_vertex(0, Vec2 { x: 120.0, y: 200.0 })?;
    let metrics = boundary.metrics();
    let edge_schedule = boundary.report();
    let _area = metrics.area;
    Ok(edge_schedule)
}
```

Boundary vertices must already be ordered around the parcel. ParcelBoundary rejects non-finite,
degenerate, self-intersecting or numerically unstable rings. report() labels measurements in
drawing units; supply and verify the project's CRS, units and legal area convention separately.

## Known limitations

- Parcel boundaries are limited to 4,096 vertices, use scale-normalized floating-point topology tests, and reject self-intersections and numerically unstable rings. Area is plan area in drawing units squared; no legal area convention is inferred.
- TIN construction is bounded to 5,000 points, uses floating-point predicates and rejects duplicate
  XY coordinates. Breakline constraints, surface boundaries and holes are not implemented.
- Contour generation caps total candidate triangle-levels at 1,000,000 and rejects intervals below
  the elevation data's floating-point resolution. Shared horizontal edges are emitted once.
- Contour stitching caps input at 1,000,000 segments and builds an endpoint graph with separate XY and
  elevation tolerances. It reverses segments, preserves closed loops and splits paths at branch nodes,
  but it is not a robust-predicate terrain topology solver.
- Grid cut/fill uses four-corner cell averaging, skips incomplete cells and does not clip to
  project boundaries. It is not a TIN-to-TIN quantity engine.
- Similarity fitting is unweighted and 2D; it does not provide covariance, a stochastic observation
  model, vertical adjustment or robust outlier detection.
- The affine transformation is a three-control exact fit, not a datum transformation.
- Raw field observations, field-book reduction, instrument-specific formats and full import
  provenance/audit reports are not implemented. Parcel reports are plain text and do not yet carry persisted CRS/unit provenance or statutory boundary metadata.
- CRS metadata is not yet persisted and enforced through every project, import, export and report.
- IMAGEATTACH can place an image from an explicit six-line world file, including rotation and shear, but it does not discover sidecar files or CRS metadata, reproject/warp pixels, or transform datums. The world-file coordinates and units must already match the drawing.
- No independent company control datasets or third-party reference calculations have been run.

## Tests and development

Run the focused crate tests:

```sh
cargo test -p cadcraft-survey
```

Run formatting and the wider relevant package tests:

```sh
cargo fmt --all -- --check
cargo test -p cadcraft-survey -p cadcraft-engine -p cadcraft-ui-egui
```

Before using results operationally, compare every relevant calculation against independent,
documented reference data and obtain sign-off from a qualified surveyor. See
[docs/surveying-production-readiness.md](../../docs/surveying-production-readiness.md) for the
release checklist.
