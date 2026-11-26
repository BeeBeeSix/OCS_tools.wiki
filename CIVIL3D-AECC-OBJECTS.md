In Autodesk Civil 3D, custom database entities are identified internally by their DXF class names (prefixed with AECC_), which correspond to the design objects visible in the Toolspace Prospector and Properties palette.
Because Autodesk introduces minor additions across versions, the exact count depends on your release, but below is the comprehensive list of available AECC objects grouped by functional category.

## Points & Survey

• AECC_COGO_POINT: Coordinate Geometry (COGO) points containing northing, easting, elevation, and description data.

• AECC_POINT_GROUP: Collections of COGO points filtered by shared properties.

• AECC_SURVEY_FIGURE: Linework generated from survey field books or observations.

• AECC_SURVEY_NETWORK: Survey control networks, setups, and observations.

## Surfaces & Grading

• AECC_TIN_SURFACE: Triangulated Irregular Network surfaces built from points, breaklines, and contours.

• AECC_GRID_SURFACE: Digital Elevation Model (DEM) surfaces arranged on a uniform grid.

• AECC_TIN_VOLUME_SURFACE: Differential surfaces calculating cut/fill volumes between two TIN surfaces.

• AECC_GRID_VOLUME_SURFACE: Differential surfaces calculating cut/fill volumes between two grid surfaces.

• AECC_FEATURE_LINE: 3D breaklines used to control grading slopes and surface triangulation.

• AECC_GRADING: Projected slope and elevation targets attached to feature lines.

• AECC_GRADING_GROUP: Collections of grading objects that dynamically generate surfaces and volume calculations.

## Sites & Parcels

• AECC_SITE: Topology containers that manage geometric interactions between alignments, parcels, feature lines, and gradings.

• AECC_PARCEL: Closed polygonal land boundaries containing area and perimeter data.

• AECC_PARCEL_SEGMENT: Individual line or curve edges forming a parcel boundary.

Alignments, Profiles & Superelevation

• AECC_ALIGNMENT: Horizontal geometry representing road centerlines, curb returns, offsets, or rail tracks.

• AECC_PROFILE: Vertical geometry representing existing ground slices or proposed design tangents and vertical curves.

• AECC_PROFILE_VIEW: Grid graphs displaying one or more profiles along an alignment's stationing.

• AECC_CANT_VIEW: Specialized profile views displaying rail cant (superelevation) data.

• AECC_SUPERELEVATION_VIEW: Graphical views displaying roadway cross-slope transitions.

## Corridors & Cross Sections

• AECC_ASSEMBLY: Baseline cross-section templates composed of subassemblies.

• AECC_SUBASSEMBLY: Individual parametric components (lanes, curbs, sidewalks, daylight slopes) attached to assemblies.

• AECC_CORRIDOR: 3D roadway, rail, or channel models built by sweeping assemblies along alignments and profiles.

• AECC_SAMPLE_LINE_GROUP: Collections of cross-section sampling stations along an alignment.

• AECC_SAMPLE_LINE: Individual cross-section cut lines belonging to a sample line group.

• AECC_SECTION: Sliced geometry of surfaces, corridors, or pipe networks at a sample line.

• AECC_SECTION_VIEW: Grid graphs displaying sampled cross-sections.

• AECC_SECTION_VIEW_GROUP: Layout collections managing sheets and arrays of section views.

• AECC_MASS_HAUL_LINE: Cumulative earthwork volume curves along an alignment.

• AECC_MASS_HAUL_VIEW: Grid graphs displaying mass haul lines and balance points.

## Pipe & Pressure Networks

• AECC_PIPE: Gravity-flow conduits (stormwater, sanitary sewer) connecting structures.

• AECC_STRUCTURE: Manholes, catch basins, headwalls, and junctions in gravity pipe networks.

• AECC_PRESSURE_PIPE: Pressurized conduits (water mains, force mains).

• AECC_PRESSURE_FITTING: Bends, tees, crosses, and reducers in pressure networks.

• AECC_PRESSURE_APPURTENANCE: Valves, hydrants, and meters in pressure networks.

• AECC_INTERFERENCE_CHECK: 3D clash-detection objects identifying spatial conflicts between pipe networks.

## Plan Production & View Frames

• AECC_VIEW_FRAME_GROUP: Collections of layout view frames generated along an alignment for sheet creation.

• AECC_VIEW_FRAME: Individual viewport boundary frames defining plan/profile sheet extents.

• AECC_MATCH_LINE: Reference lines indicating where consecutive view frames overlap.

## Labels, Tables & Bridges

• AECC_GENERAL_SEGMENT_LABEL / AECC_NOTE_LABEL: Standalone annotations and line/curve labels.

• AECC_ALIGNMENT_LABEL_GROUP / AECC_PROFILE_LABEL_GROUP / AECC_SECTION_LABEL_GROUP: Dynamic station, geometry, and grade label sets attached to linear objects.

• AECC_SURFACE_CONTOUR_LABEL_GROUP / AECC_SURFACE_SLOPE_LABEL / AECC_SURFACE_SPOT_ELEVATION_LABEL: Dynamic elevation and slope annotations tied to surfaces.

• AECC_PARCEL_AREA_LABEL / AECC_PIPE_LABEL / AECC_STRUCTURE_LABEL: Object-specific dynamic tags.

• AECC_TABLE: Dynamic schedule tables (points, lines, curves, parcels, surfaces, pipes, structures).

• AECC_BRIDGE: Parametric bridge structures imported from InfraWorks or created via Civil 3D bridge tools.

# How to Inspect Active AECC Objects in Your Drawing

If you are writing AutoLISP, .NET, or Dynamo scripts and need the exact DXF entity names present in a specific DWG file:

• AutoLISP: Run (cdr (assoc 0 (entget (car (entsel))))) in the command line and click any object to print its exact AECC_* DXF name.

• Quick Select (QSELECT): Open the Object Type dropdown to view every Civil 3D entity type currently loaded in that drawing session.

## If you are working on a specific workflow, AI can also:

• Provide the corresponding .NET API class names (e.g., Autodesk.Civil.DatabaseServices.TinSurface)

• Show an AutoLISP or Dynamo snippet to filter and select specific AECC_* objects

• Explain how to explode or convert AECC objects cleanly to plain AutoCAD geometry
