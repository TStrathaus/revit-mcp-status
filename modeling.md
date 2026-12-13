---
name: modeling
description: Modelling guideline for as-built Revit models from scans, plans and IFC (scan2revit): what each element is in Revit, how it is typed, placed, named and checked, what is only reported. Use when building, checking or editing a model made with scan2revit, when choosing wall, floor, door or window types, or when a question is "how should this be modelled?".
---

# Modelling guideline: as-built Revit models (scan2revit)

These are the rules a model made with scan2revit follows, and the ones it should follow where the code does not
yet (marked **open**). The workflow (running the pipeline, mapping types, sending the calls) is in
`skills/scan-to-revit/SKILL.md`; this file says what the result must be. **G-0.1** When a project has its own BIM
execution plan (BAP, SIA 2051) or the client's modelling rules, those come first; this guideline fills what
they leave open.

**G-0.2** Data first, then the modelling decision. Before anything is modelled, the available data is analysed
(input reports of the scans, IFC and plans; drawings such as sections and build-up legends; documentation), and
the level of detail per element class is decided from it and recorded (the project manager at gate 1, in
status.md: "Modelling decisions"). The simple form is the default: a slab is **one element of its full
thickness** (finished floor to soffit), a wall one element face to face. A slab is split into the structural slab
and its floor build-up, or a wall into its layers, only where sections, build-up legends or documentation give
that build-up (accepted facts, `documentation/drawings-and-scans.md`), never because a template or a habit offers
it. (User, 25.10.2026.) The analysis looks first for the construction: materials, structure, thicknesses and
layers of slabs and walls (user, 26.10.2026).

**G-0.3** (proposed 26.10.2026, awaiting approval) Sources derived from each other are one source. Drawings or
models made from the scan carry the scan's values: they are used as information (names, units) but never to
verify the scan. Every source of a project says where it comes from (design, construction, as-built survey,
derived from the scan); the checker compares only independent sources.

**G-0.4** (user, 28.11.2026, from the research of open guidelines) The scan's quality is checked before anything is modelled (Valero et al. 2022, rules 3, 5, 9, 10):
(a) registration: where scans overlap, a wall seen as two parallel faces 1 to 3 cm apart is a registration error,
reported with its place, never modelled as two walls or a thick wall; (b) ghost points behind mirrors, glass and
polished surfaces and points of moving people are removed or reported before extraction; (c) coverage per room: the
share of its wall length and floor the scan sees; what is not seen is "not verifiable", not "wrong". The input
report and the analysis page show all three.

**G-0.5** (user, 28.11.2026, from the research of open guidelines) The tolerance is agreed at gate 1 and recorded in status.md: a USIBD LOA class (LOA20 15-50 mm, LOA30
5-15 mm, LOA40 1-5 mm, measured and represented apart) or a class of 60 / 30 / 15 mm (Bonduel et al. 2017). The
input report compares the scan with it (point spacing, 3D position; a typical specification for building scans is
point spacing up to 5 mm and 3D position up to 7 mm, Autodesk Tandem guidance v4.2). Without an agreement the
default is LOA20 for the model (represented), and the report says so.

Every rule has a stable id (G-1.1, G-2.1, ...: section and number, in bold before the rule). Checks, findings and rule proposals
name the rule by its id; which check tests which rule: section 14. A rule changes only when the user approved
the change (proposals: `documentation/agent-team.md`); a new rule takes the next free number of its section,
a removed rule's id is not used again.

Basis: the BIMForum Level of Development specification (LOD 200: generic elements at the right size and
place), the USIBD Level of Accuracy (LOA: measured and represented accuracy kept apart), SIA 2051 / KBOB (the
level of detail is set per project in the BAP), the SBB rules for building models (an as-built model holds
existing elements only), the Autodesk Revit documentation (constraints, room bounding, location line, shared
coordinates). No published Swiss modelling guideline for as-built models from scans was found; sources at the end.

## 1. Walls and slabs are generic, no construction information inside

- **G-1.1** Every wall and every floor (slab) has a generic type: **one layer, no material, no build-up**. The type
  carries the thickness and nothing else; its name says so: `scan2revit 300 mm`, `scan2revit floor 400 mm`.
- Why: a scanner sees surfaces, not what is behind them; a plan or a scan does not show the build-up. A
  layered type from a template (plaster, brick, insulation) states a construction nobody measured. BIMForum
  LOD 200 is exactly this: a generic assembly at the right size, shape and place. Single-layer components are
  also what modelling guides ask for when the build-up is not known (bimaterial, variant MGPa).
- **G-1.2** The build-up is added later, by the project, when it is known: by swapping the generic type for a project
  type of the same thickness, never by editing the generic one.
- **G-1.3** Doors and windows follow the same idea: generic families with free width and height; no fire rating, no
  hardware, no material.
- **G-1.4** Current: the Revit module (`revit_runtime.py`, run by pyRevit) uses only `scan2revit` wall and floor types
  (one layer, no material) and makes the missing ones (floor types are copied from a floor type, never from a
  foundation slab type, which Revit also files as a floor type); the check "walls and floors generic" fails on
  any wall or floor with a build-up or a material. All nine examples passed it in Revit 2025, through the old
  add-in (0.5) and through pyRevit (0.7, 20.10.2026). Door and window sizes are
  set where the family takes them: Swiss families ("TU ...") through "Angabe Maueröffnungsmaß Breite / Höhe"
  (the masonry opening, what a scan measures), read back from "Breite" / "Höhe ab FBOK"; every door and window
  of the examples gets its size. A door of the plan never gets a passage family (an opening without a leaf,
  e.g. "TU Durchgang": it draws no swing in plan), even where its stock size fits best; a passage of the plan
  gets no element but a room separation line (section 9). The template's door families still carry fire ratings
  in some types (**open**: generic door and window families without them in `blank.rvt`).
- **G-1.5** (user, 28.11.2026, from the research of open guidelines) Building elements are never Generic Models or DirectShapes: every wall, floor, column, stair, door
  and window is an element of its own Revit category and type (Autodesk Tandem guidance). DirectShapes only for
  what helps to look at the scan (the scan layers `Scan Lage n`), in Generic Models and named so.
- **G-1.6** (user, 28.11.2026, from the research of open guidelines) A door or a window is one element: frame, leaf and glass together (Autodesk Tandem guidance; with
  G-1.3).

## 2. Measured or assumed: say which

- **G-2.1** Every dimension is either measured or assumed, and the model says which. Assumed are today: the thickness
  of a wall seen from one side (`thickness_assumed`), door head, window sill and head in the slice route and
  in 2D plans (`heights_assumed`), slab thickness without a vertical section through it.
- **G-2.2** The accuracy is stated per element class as USIBD LOA: measured accuracy (of the scan) and represented
  accuracy (of the model) apart. Measured on real data so far: real project data (details private); synthetic faces within 1 mm.
- **G-2.3** In Revit: the shared instance parameter `scan2revit source` (group Data) on walls, floors, doors and windows
  says `measured` (taken from the scan, the drawing or the IFC) or `assumed: <what>` (`assumed: thickness`,
  `assumed: head`, `assumed: sill and head`). The last build stage (`existing`) adds it through a shared
  parameter file in the temp folder and restores the user's own shared parameter file setting. The flags stay
  in `plan.json` and `report.md` as well.

- **G-2.4** (user, 28.11.2026, from the research of open guidelines) Once the deviation analysis exists (F25): every wall, floor, column, door and window carries its
  deviation from the scan as an instance parameter `scan2revit deviation` (`within <class>`, `outside <class>: <mm>`,
  `not verifiable`), so the model shows where it may be trusted (Bonduel et al. 2017: non-compliant elements flagged
  in the model).

## 3. Existing elements only

- **G-3.1** An as-built model holds the building as it is: no demolition, no new construction, no design intent.
- **G-3.2** Every element in the phase "Existing" (Bestand): the stage `existing` sets "Phase Created" of every element
  the tool made to the template's existing phase (by name: Existing, Bestand, Bestehend; else the first phase).
  Rooms keep the phase of the view they were placed in; they are bounded by the existing walls all the same.
- **G-3.3** Not modelled, only reported in the QA: furniture, fittings, MEP, finishes, build-ups, anything the scan
  only shows in part (ghost points, mirrors).
  Beds found in the scan are listed (`qa.furniture_found`) and built only when the project asks for them (slice2d
  `--furniture`); a piece of furniture off the storey's floors is never placed (user, 06.12.2026: beds flew around an
  office model, turned with the scan instead of the plan).

## 4. Levels and storeys

- **G-4.1** One level per floor top (finished floor as scanned), named by its storey (EG, 1OG, ... or as the project
  names them). A gallery (a partial floor with less than 2.2 m headroom) gets a level of its own, `Gallery n`.
- **G-4.2** Every element sits on the level of its storey; nothing hangs on a level of another storey.
- **G-4.3** Elevations: Level 0 at elevation 0 in the local frame; the survey offset carries the height above sea
  (`plan.origin.offset_xyz`). Several storeys from one survey frame (`merge`) keep their measured heights.
- **G-4.4** Floor heights come from the vertical sections (`scan2revit.pointcloud.sections`); the scan's height histogram
  only where no section can be cut. A slab underside (a ceiling with a floor 0.12-0.9 m above it) is never a floor.
  Every check made at a floor height (density, registration) uses these floors. Storeys with steps are separate
  levels or reported (`steps_to` in slabs.json). (Approved by the user 25.10.2026, proposed by the point cloud man.)
- **G-4.5** (user, 28.11.2026, from the research of open guidelines) An element spanning levels (stair, shaft, a wall of a double-height room) has its base on the lower
  level and its top tied to the upper one; it is listed once, on its base level (Autodesk Tandem guidance).

## 5. Walls

- **G-5.1** Straight walls on their centreline (location line "Wall Centerline", the same as "Core Centerline" for a
  single-layer generic wall), from face to face as measured. Curved walls as arcs (circular only).
- **G-5.2** Base: the storey level. Top: the underside of the slab above, set as a constraint, not as a height
  (user, 25.11.2026): top constraint "up to level" = the level above, top offset = minus the slab's thickness, so the
  wall follows that level when it moves. Walls stop at the slabs; they never run through them. A wall the input carries
  over several storeys is split at each slab (the part above becomes a wall of that storey, unless one stands there);
  a wall with no floor above it (a double-height room, a gallery) stays whole; a wall is never cut below the head of
  an opening in it. Walls that do not reach the slab keep their unconnected height (`core.merge.cap_walls`).
  Construction (user, 25.11.2026): walls stand on the slab of their storey (a base offset up to 15 cm is set to 0)
  and reach the underside of the slab above (a top up to 30 cm below it is tied to it), so the walls of one area of a
  storey have one height, set only by the slab above; different heights only where the slabs above lie at different
  heights, or for walls that are really low (parapets, knee walls).
- **G-5.3** Corners and junctions: centrelines joined at their crossings; overlapping walls are an error to remove.
- **G-5.4** Room bounding: on (the default) for every wall.
- **G-5.5** A wall seen from one side keeps its seen face; the thickness is assumed (0.30 m unless `--exterior-thickness`)
  until an external scan (facade or drone, same survey frame: `scan2revit.pointcloud.facade`) shows its outer
  face, a door reveal measures it or `--thickness-overrides` sets it. The outer face is the dominant face 8 cm to
  1 m behind the inner one in the storey's height band (0.30-1.60 m); pilaster fronts and window frames are
  smaller peaks. Then the wall is "paired", thickness source "inner face + exterior scan". Not for a storey under a sloping roof or below
  ground (`--no-walls`): the band sees eaves and dormers, or terrain.
- **G-5.7** (user, 25.11.2026) Linings, finishes and objects are not walls: a thin piece (up to 60 mm) the input
  carries as a wall in front of a wall becomes part of that wall, face to face, its closing pieces are left out
  (`ifc.linings`); in a scan, a thin short "wall" just in front of a longer wall is an object on it (a picture, a TV,
  a cupboard) and is left out (`slice2d.objects_on_walls`).
- **G-5.6** Orientation: with `--align-north` the model is turned so the walls run along the project axes (project
  north); true north keeps the survey bearing (`plan.origin.rotation_deg`).
- **G-5.8** (user, 28.11.2026) Wall tops by area when no storey above is scanned: each wall reaches the ceiling
  measured beside it (0.15 to 1.2 m from its faces, the higher side), snapped to the storey's area ceilings (the peaks
  of the flat ceiling heights, within 8 cm); never above the storey's ceiling. A ceiling seen 0.25 m or more below the
  storey's ceiling is a suspended ceiling: reported, not built; a wall that sees only it takes the ceiling of the walls
  within 3 m (`slice2d.local_ceilings`, `qa.local_ceilings`).
- **G-5.9** (user, 28.11.2026) A wall measured from both faces keeps its measured thickness, even a thin one (a facade
  of 58 mm: lining or glazing); no assumed facade is added behind it, and the report names it. G-5.7 still applies
  where a thin piece stands in front of another wall.
- **G-5.10** (user, 02.12.2026) A closed zone is a row of cells the scan did not enter (shafts, cupboards) between two
  rooms: two parallel faces 0.4 to 1.2 m apart, both seen from the rooms, no floor seen between them. Each face gets a
  wall of 0.20 m (assumed, G-5.17; user 07.12.2026, was 0.10 m) with its body inside the zone and its seen face kept; each cell gets a cross wall where the
  floor starts between the faces; never two 0.30 m walls beside the faces. Between two cells each face gets what
  stands there: wall, doors under a lintel (G-7.6), a glass partition (G-5.11), or nothing (an empty stretch wider
  than a door, a beam over it: a passage). A door into a cell is an empty stretch of its face under a lintel
  (`slice2d.closed_zones`, `qa.closed_zones`).
  (user, 04.12.2026) A box is a cell seen on four sides (a shaft or built-in standing free between two rooms): both
  faces and both ends seen (an end across 70 % of the width; a face right along in one slice and by a quarter in
  every slice, low furniture may hide a part), no floor in it, floor seen beyond both faces (one against a wall is a
  cupboard: not built). It is closed on four sides: a wall on each face, measured on the box's own points (not on a
  face line chained over several boxes), and a head wall at each end; never two parallel walls with open ends. A
  closed stretch with a box over only a part of it is not one cell (`qa.storeys[].zone_boxes`, `zones_refused`).
- **G-5.11** (user, 02.12.2026) A glass partition: a stretch wider than a door under a head rail with two or more
  door-wide empty bays between posts (the glass is not seen) is a curtain wall (the template's curtain wall type, no
  doors in it), not a wall with doors and not a passage.
- **G-5.12** (user, 04.12.2026) A wall added where the facade was not seen runs at right angles to the building and
  in line with its edges: along the building axis, on the axis and with the thickness of the facade wall it
  continues (else through the outermost point of the outline there), never slanted across the unseen corner. An
  outline edge more than 20 degrees off the axes is taken as a real slanted facade (`slice2d.close_facade`).
  (User, 05.12.2026, gate 1 of the office scan, general rule:) such a wall takes the thickness of the facade walls
  measured on the same building (inner face plus outside points through the glazing; their median), never that of an
  interior wall or a blind nearby; with no facade measured, 0.30 m. Assumed and flagged (`slice2d.facade_thickness`).
  (User, 12.12.2026, review of a storey model, replaces the 20 degree rule above:) a closing wall is never slanted
  unless the scan shows it (wall points under the ceiling along 70 % of it, 2 m or more); a raster outline without
  such an edge is squared first (`slice2d.square_outline`). Closing pieces without wall points that follow each other
  and together run over 3 m are not built: room separation lines, listed in `qa.storeys[].facade_not_seen`.
- **G-5.19** (user, 12.12.2026) No steps under 0.20 m: of two parallel walls in a row the shorter moves onto the
  longer one's line, with its openings and the wall ends on it (`slice2d.align_jogs`, `qa.jogs_aligned`).
- **G-5.20** (user, 13.12.2026) Walls need not be parallel to the building axes. Lines of 3 m or more in any other
  direction that the slices and the slice under the ceiling see are faces too. Such a face of 5 m or more with no
  second face (glass: floor and ceiling are seen on both sides) is a glazed wall: a curtain wall on the face, in
  place of the pieces along it. No assumed closing wall runs beside it, and where it crosses a wall that runs on
  past its end, both end at the crossing. Its glass doors and mullions are not read yet.
- **G-5.13** (user, 04.12.2026) A line drawn on the analysis page along a wall the scan found (within 5 degrees, the
  axes 0.15 m apart at most, together over 80 % of the shorter) confirms that wall: the measured wall stays, also on
  a rejected line, and the hand-drawn line adds no second wall (`qa.review.walls_drawn_on_scan_walls`).
- **G-5.14** (user, 04.12.2026) The person's decisions from the analysis page (walls rejected, lines drawn, openings
  set) change the walls before the rooms are closed and found, never the finished plan: wall ends, closing walls,
  doors under lintels, separation lines and rooms then follow the decided walls (`slice2d.extract(review=...)`). The
  plan says how many of its rooms its walls and lines close, as Revit will bound them (`qa.rooms_closed`).
- **G-5.15** (user, 06.12.2026) A wall the scan shows as one straight face a few degrees off the building axes is
  one straight wall at its measured angle, never a row of axis-parallel pieces stepped by a few centimetres. Pieces
  that follow each other (ends within 0.10 m, steps up to 0.20 m, thickness within 0.05 m), together 4 m or more and
  three or more, whose middles lie on one line 0.3 to 4 degrees off the axis (measured pieces within 0.03 m, assumed or
  hand-drawn ones within 0.10 m) become one wall on that line with the median measured thickness; walls meeting it and
  openings in it move onto its axis (`slice2d.straight_runs`, `qa.straight_runs`). (User, 07.12.2026:) a slanted
  wall is never built stepped or staggered.
- **G-5.17** (user, 07.12.2026) A wall whose thickness the scan cannot measure is 0.30 m when exterior, 0.20 m when
  interior (assumed, flagged). A thickness once set is kept along the whole wall and through every later step, as
  long as no other information (measurement, drawing, IFC, the person's review) gives another. Also the walls of
  closed zones (G-5.10). (User, 09.12.2026:) a thicker assumed wall must not merge two rooms: a passage it narrows
  keeps its separation line.
- **G-5.18** (user, 09.12.2026) No facade wall, door or glazing is laid across a stretch where the scan sees
  continuously behind the line and measures a back wall: it is an open niche; the room reaches to the back wall and
  the niche's side walls stay.

## 6. Floors (slabs) and voids

- **G-6.1** One floor per slab region (from a horizontal slice at the level, `scan2revit.pointcloud.sections` / `slice2d --slabs`),
  top of the slab at the level, thickness downwards as measured in the vertical sections (else 0.25 m,
  assumed). Without slab regions the outline comes from the walls or the free space.
- **G-6.2** Voids are openings cut into the floor (`NewOpening`): shafts and stairwells (5 m2 or more with no ceiling of
  the storey below under them), courtyards and atria (over 60 m2). Holes the floor is only hidden in
  (furniture) are not voids. (User, 25.11.2026) Shafts (building services) and stairwells run vertically through the
  building: a hole is a shaft only where it lies at the same place on two floors or more, and it is then cut in
  every floor from the lowest one up; a hole on one floor only is a scan shadow. A courtyard or atrium is one
  rectangle through all floors, its sides on the walls around it; otherwise there is a floor.
  (User, 05.12.2026) No shaft in the middle of a room: a hole that lies more than half in the rooms the scan saw
  (furniture over the floor at the same place on every storey, such as beds), whose sides are less than 40 % on
  walls, or that a wall runs through is not cut; the plan lists it with the reason (`qa.shafts_not_cut`) and the
  check fails on a shaft that breaks this.
- **G-6.3** With an external scan the floor outline is the building's outline at the facade (`pointcloud.facade`): the
  vertical facade points around the storey form a ring (windows and doors closed, up to 1.6 m; 2.4 and 3.2 m only where the ring stays open); inside the outer ring is
  slab, also where the inside was not scanned; an enclosed space of 30 m2 or more with no scanned floor and its
  own ring of facade points is a courtyard (a void). Flat things in front of the facade (canopies, terrace
  roofs, sills) are not facade; protrusions under 0.8 m (pilasters) are ironed out; edges near the building
  axes are squared. The edge lies on the outer face of the load-bearing walls: the outline is pulled in by the
  cladding depth, measured as the median distance from the outer face of the walls measured from the external
  scan to the facade outline (cladding, cornices, sills are not slab). A ring that does not hold 90 % of the
  scanned floor is open (missing points, shop fronts, terrain): the scanned outline stays.
  (User, 05.12.2026) Where the outline from the exterior scan has no wall along it for 1 m or more (the inside scan
  did not see the facade there), a facade wall stands behind it, as thick as the measured facade walls; stair
  landings are not edged by the facade.
- **G-6.4** (user, 25.11.2026) Floors are straight and square: the outline follows the building axes, ends on the
  outer face of the exterior wall (user, 05.12.2026; before: its axis), steps and notches under 1 m are ironed out (user, 05.12.2026: also
  the small steps the snap onto the walls leaves, under 0.35 m; a staircase of raster cells along a chamfer is one edge); where the facade ring
  is open the storey's walls still give the floor's extent. Openings only where the building has them: shafts
  (building services), stairwells, the courtyard; a shaft is a rectangle on the faces of its walls, holes under
  1 m2 or outside the floor are scan shadows and not cut. The sections give the floor's height, thickness and
  openings, not its edge (`slice2d.square_floors`). Also the slab above the storey (its floor, from the sections).
  (**open**: curved facades as arcs; a storey edge the scan does not show stays recessed.)

  (User, 12.12.2026:) the slab's edge and the facade wall's outer face are one line (`slice2d.slab_on_faces`,
  `qa.slab_edge`: length without a wall or line, largest distance); without a measured slanted wall the slab has no
  slanted edge; a stretch left to a separation line keeps its floor.
- **G-6.5** (proposed 26.10.2026, awaiting approval) A slab never reaches beyond the building: one scan that holds
  inside and outside together (a registered cloud with the facade, terrace and garden) is split into inside and
  outside points by the exterior walls first, and the outside points are the external scan of G-6.3. Floor
  points outside the exterior walls (terrace, terrain, a neighbour's yard at the same height) are not slab; a
  balcony or terrace slab is its own element and is listed, not merged into the storey's floor. Slice route
  (`slice2d.building_outline`): the building outline is the wall bodies and the indoor floor (floor and ceiling
  seen; a terrace has no ceiling) closed over gaps up to 1.6 m, protrusions under 0.8 m ironed out, straightened
  and squared to the building axes; the slice points beyond it measure the walls seen from inside (G-6.3); rooms
  and voids mostly outside it are dropped.
- **G-6.6** (user, 05.12.2026) Balconies and loggias: where the exterior scan reaches in behind the outline (balustrade,
  furniture, people in the storey's band) and the first wall parallel to it at or behind its deepest points stands
  0.8 to 3 m inside, over 1.5 m or more, the strip in front of that facade wall is a balcony: a slab of its own (kind
  balcony), no walls in it (the balustrade's "skin", blocks; walls across it stay); a facade wall whose "outer face"
  was the balustrade keeps its inner face and the thickness of the facade walls behind the balcony; the storey's floor
  stops at the facade wall (`facade.balconies`). Not where the scan saw a room in the strip.
  Addition (user, 06.12.2026: "Analysiere die Balkonbrüstung und baue sie nach", railings must not hang in the air):
  the balcony's floor lies at its measured height (the densest height of the exterior scan on it, kept when 3 cm or
  more from the storey's floor; `facade.balcony_floors`) and columns on it start there; its balustrade is built as
  the scan shows it: plan cells seen upright 0.25 to 0.85 m above the balcony's floor along its open edge are a solid
  parapet, a wall from the balcony's floor to its measured top (assumed 1.0 m where no top is seen), straight along
  the edge or curved where the balcony is a bay (`facade.parapets`); a railing stays only on a balcony without a
  parapet. Every balcony is a room named "Balcony", closed by separation lines where its edge is open
  (`facade.balcony_rooms`).

## 7. Doors and windows

- **G-7.1** Hosted in their wall, one generic type per size, named `scan2revit <w> x <h>` (a copy of the nearest type
  with width and height set; existing sizes within 50 mm are reused). Sizes under 200 mm are not openings.
- **G-7.2** Width and position as measured; sill and head as measured in the full scan route, given (and flagged) in
  the slice route and in 2D plans.
- **G-7.3** Door swing and hinge side as scanned (the open leaf), drawn (the swing arc) or given in the IFC (single-swing
  doors: the leaf opens towards the door's local +Y axis, the hinge side from the operation type LEFT / RIGHT);
  a closed door in a scan and a double door in an IFC have none: the swing stays the family default and is
  reported.
  (User, 12.12.2026:) an open leaf counts only between 15 and 165 degrees; a door without a measured swing is marked
  «assumed: head, swing unknown» and listed in `qa.door_swing_unknown`.
- **G-7.5** (user, 28.11.2026, from the research of open guidelines) A curtain, blind or screen in front of a window is not a wall: a flat surface within 0.3 m inside a
  facade wall, parallel to it and no wider than the opening behind, is dropped; the window behind it is reported as
  doubtful (Valero et al. 2022, rule 4).
- **G-7.4** (user, 28.11.2026) Openings found in a wall's elevation with a measured sill and head (clerestories,
  narrow openings high in the wall from 0.40 m wide) are built as windows of their measured size, not left out as
  ribs or vents; inner ones take the fixed-glazing family where the template has it (`family_hint`).
- **G-7.6** (user, 02.12.2026) A door only where the wall's place is empty. An empty stretch under a lintel (points
  2.05 to 2.30 m above the floor over it) is a door up to 1.80 m wide; wider, with a beam over it, it is a passage.
  A door in a wall whose two faces the scan shows right through the door's place (0.3 to 1.9 m high, 60 % of it or
  more) is dropped: the gap was furniture before the wall (`slice2d.doors_in_walls`). A closed leaf, glass or a
  curtain shows one plane and keeps the door. An opening a person sets on the analysis page (kind, span, glass)
  replaces what the scan found there; a glass door is a door (`leaf: glass` in the plan; G-1.3: no material in Revit).
- **G-7.7** (user, 04.12.2026) A window's head is at least 1.00 m above the floor. An empty rectangle in a wall's
  elevation that ends below (a hatch, a niche, a gap in shelves) is no window (`slice2d.elevation_windows`).
- **G-7.8** (user, 04.12.2026) A cross wall that only closes a room (between a wall end and a parallel wall beside
  it) was never seen. Where the slices show nothing along it from wall to wall (0.60 m or more between the two
  walls' axes), a person walks through: no wall, a room separation line closes the room there (a solid wall must
  not stand in a doorway, and a wall this short cannot hold a door in Revit; `slice2d.close_rooms`, listed in the
  plan's `passages_at_unseen_walls`). Every wall the slices show over less than 30 % of its length is listed in
  `qa.walls_not_seen` and is looked at before the build (on the analysis page: reject the wall or set an opening).
- **G-7.9** (user, 07.12.2026) Closed doors. A closed leaf standing 5 to 30 cm behind the
  wall's face in its frame is a door, not a wall piece (`slice2d.closed_doors`, `slice2d.recessed_doors`). A wall of
  1.6 to 2.4 m closing a corridor's end, nothing scanned behind it and no furniture before it, is a double door,
  marked assumed (`slice2d.corridor_end_doors`); narrow windows in it are the leaves' vision panels.

## 8. Stairs, slab openings, ramps

- **G-8.1** (user, 25.11.2026) Stairs are not built: a stair found in the scan becomes its stairwell, a rectangle around
  its runs and landings cut from the floor above, and its landings, floors at their height (0.20 m, assumed). The
  runs, risers and tread are reported. (Before: one straight run per flight in a StairsEditScope; the runs came out
  through the slab above and without landings.)
- **G-8.2** Ramps and sloped roofs are reported, not built.
- **G-8.3** (user, 06.12.2026; proposed 26.10.2026) Columns: free-standing columns found in the scan become column
  instances (structural column families first, else architectural) of their shape, rectangular or round, at their
  place and rotation, from their level to the storey height; a column's faces are not also walls.
  Columns outside the facade (user, 06.12.2026: "es gibt Stützen aussen, teilweise auf Balkonen") come from the
  exterior scan: plan cells seen upright through the storey's band, clear of the walls and of the floor outline; the
  scan sees their outer half, so a round column is the circle fitting that arc; a row of equal round columns continues
  at its step where the facade hides a column in part (`facade.exterior_columns`). A column standing on a balcony is
  marked with it; one lying half or more inside a facade wall is held by that wall and not built again (listed).
- **G-8.4** (user, 25.11.2026) Railings (balconies, galleries) are built as Revit railings on their path, with the
  template's railing type and the input's base: straight ones on their axis, bent and curved ones on their centre
  line (`ifc.railings`); a railing whose path cannot be read is listed.

## 9. Rooms

- **G-9.1** One room per enclosed area, placed at a point inside it; name and number from the plan or the IFC, else
  `Room <storey>.<n>`; net area to the wall faces. Cells under 1 m2 are slivers, not rooms.
- **G-9.2** A room must be enclosed (Revit: "bounded"), and walls (with their doors and openings) bound it.
  Room separation lines are used only in two cases (decided by the user, 26.10.2026):
  1. **A room does not close otherwise**: a gap with no wall and no door (a passage, a wide opening, a wall piece
     the scan did not see) gets one short line across the gap, 5 cm into the wall ends (0.2 m where a scan's wall
     ends are uncertain); where no outer wall was found (glass fronts, balconies), the building outline closes it.
  2. **The input divides a space without a wall**: the floor plan, IFC or room list has two rooms where no wall
     stands (a large foyer drawn as "Entrance" and "Foyer"): one line where the input divides them.
  Never along whole room outlines, never where a wall stands, never more lines than it takes to close the room.
  Walls close first (user, 25.11.2026: "alle Räume sauber von Wänden umschlossen"): a gap under 0.6 m between two
  wall pieces on one axis is filled, a wall end up to 1.0 m short of a wall ahead (or of an open corner) is extended
  to its axis, a gap in the facade is outer wall. Only then a line, straight and on the wall's axis: across a
  passage between two pieces on one axis (up to 3 m), from a wall end to a wall up to 2.5 m ahead, never traced
  along a room's free-space boundary and never across a room. At most 20 lines per storey (user, 25.11.2026); a
  wider gap is a wall the scan did not find: listed, not lined.
  A room the walls and these lines still do not close is listed for the person (**open**: walls found there,
  F1). (26.10.2026: replaces the rule of 25.10.2026 that drew a line along every room edge outside a wall body:
  a real house got 1240 lines, most of them useless.) Slice route: the lines are drawn only where two free-space
  rooms, or a room and the outside of the building outline (G-6.5), meet with no wall within 0.2 m, one straightened
  run per gap, its ends moved 0.2 m into the walls; wall ends closer than 0.45 m get one short line across.
  (**open**: long boundaries between rooms where no wall was found still get a line; the house fell from 1240 to
  about 300 lines on four storeys.)
  Rooms left in one face (user, 04.12.2026): when the plan still has two rooms in one face of the walls and lines,
  or a room open to the outside, two neighbouring rooms get one straight line across their contact (an open
  doorway, on the building's axis), and a room still not closed gets one short line across each slit up to 0.2 m
  between two wall bodies beside it (`slice2d.separate_joined_rooms`). Each such line must part a room from another,
  else it is taken out again; these lines do not count against the 20 per storey (a large storey of 92 rooms
  needed 17 more). Still never along a room's outline.
  (User, 05.12.2026) No enclosed area without a room and no room without its own enclosed area: a room the walls leave
  open gets a line across the neck it leaks through; two rooms the lines cannot part become one; a face that parts at
  a doorway (a neck under 0.9 m) gets a line across it; every enclosed face of 1 m2 or more (at least 0.6 m wide, on
  the floor, not a slab opening) gets a room; a separation line never runs along a wall's face (Revit then cannot make
  the room's geometry). In Revit, every region Revit encloses with no room after the plan's rooms gets one, and the
  check fails on an enclosed region of 1 m2 or more without a room and on a room without geometry.
- **G-9.3** Room stamps of a plan sheet (plans.sheet): every stamp gives a room at its position, also where the walls do
  not close around it (then placed, not enclosed, listed in qa). Name = the stamp's name ("Küche"); the unit
  above it goes to Revit's room parameter "Abteilung" (Department): "Wohnung <n>", "G" = "Allgemein"; number =
  storey.unit.nn ("EG.1.03", counted per storey and unit). On sheets with filled walls every gap in a wall is
  an opening: a door (swing), a window (frame lines) or, without a symbol, a passage with a room separation line.
- **G-9.6** Rooms are shown in every floor plan of their level: a room tag (Raumstempel) at the room's point, of a
  type that shows at least the area (a template type whose name says area / Fläche, else the first loaded), and
  the rooms' interior fill ("Innenfüllung") visible, which Revit draws pale blue on screen (set on the plans' view
  template where they have one, so it holds for every plan of it; Revit leaves it out of prints and image exports,
  and its colour is Revit's own). Room data of the input go into the room: name, number, unit (department), use
  (occupancy) and finishes where the input carries them. (25.10.2026, asked by the user.)

## Not modelled: what a plan carries that is not building

**G-9.4** Left out of the model (machine list: `scan2revit/plans/filters.json`; keep both in step):

| Drawn | How it is recognised | Why left out |
|---|---|---|
| Built-in units, cupboards, kitchen units, shafts | a rectangle with both diagonals (crossed box), up to 3 m, not on a wall | furniture and fit-out, not structure; shafts: **open** (slab openings) |
| WC, washbasin, sink, hob, drain, washing machine | full circles and closed arcs up to 0.45 m radius | sanitary and kitchen equipment |
| Furniture (tables, chairs, beds, sofas) | line work inside a room that pairs into no wall and no opening | not building |
| Text masks behind stamps and labels | white filled rectangles not on a wall | drawing aid |
| Dimensions, levels (+3.40), areas (m2), symbol labels (EL, Dachfenster) | text patterns (`filters.json` "texts") | annotation, not a room name |
| Frame, title block, view numbers | long lines, the box with PLAN-NR / DATUM / scale | sheet, not drawing |
| Small symbols in wall colour outside the building (ticks, markers, a chimney ring) | touching wall pieces together under 1.5 m whose middle lies outside the building outline | not walls; listed in the QA |

**G-9.5** A crossed box on a wall is a window, never a cupboard. A white box on a wall is a window symbol.
A gap with window lines and a swing at one end is a door beside a window (a balcony door): both are placed.


## 10. Coordinates and georeferencing

- **G-10.1** The model stays near Revit's internal origin; the Survey Point carries the large coordinates (LV95 E, N and
  the height): `plan.origin.offset_xyz`. True north: the angle `-rotation_deg` when `--align-north` turned the
  model. Set them in Revit (or tell the user to); never move elements to "fix" coordinates.
- **G-10.2** One coordinate source for all storeys and disciplines (the survey); acquire or publish shared coordinates
  once, link by shared coordinates, check with a control point.
- **G-10.3** (user, 28.11.2026, from the research of open guidelines) Survey control points (three to seven, spread over the building; Autodesk Tandem guidance) and the
  national frame (LV95, LN02 or LHN95) are recorded in status.md when the survey gives them; the structure man sets the
  survey point from them and the report names the control point the check used.
- **G-10.4** (user, 07.12.2026) An IFC reference states its length unit and its frame at intake (status.md): the unit as
  the file declares it (a foot file is converted, not taken as metres), the site location and whether it shares the
  scan's frame. A site at the authoring tool's default location counts as not georeferenced; such a reference is
  compared only after it is registered to the scan by fit, flagged "aligned by fit, no control points".

## 11. Naming

| Rule | Element | Name |
|---|---|---|
| **G-11.1** | Level | storey name (EG, 1OG, UG2) or `Level n`; galleries `Gallery n` |
| **G-11.2** | Wall type | `scan2revit <t> mm` (generic, one layer) |
| **G-11.3** | Floor type | `scan2revit floor <t> mm` (generic, one layer) |
| **G-11.4** | Door / window type | `scan2revit <w> x <h>` (copy of the nearest family type, size set) |
| **G-11.5** | Room | name from the plan or IFC, else `Room <storey>.<n>`; number `<storey><nn>` |
| **G-11.6** | Element ids in plan.json | walls `W<storey>-<nn>`, curved walls `A..`, openings `O..`, stairs `S..`, slab openings `V..` |
| **G-11.7** (proposed 26.10.2026) | Column type | `scan2revit column <w> x <d> mm`, `scan2revit column round <d> mm` (to 10 mm) |

| **G-11.8** (proposed 26.10.2026) | Model file | `<project>_v<setup>_<info>.rvt`: project folder name, setup id (scan2revit version and git commit, `+dev` with uncommitted changes), a few words on the build (`scan-only`, `drawings-first`, `e2e`) |

## 12. Checks a model must pass (tools/revit_e2e.py)

**G-12.1** Levels at the planned elevations; walls (straight and curved) per level and their thicknesses; walls and floors
generic; doors and windows hosted and within 50 mm of their size; window sills; floors per level and their
thicknesses; slab openings cut; stairs (risers, tread, levels); rooms bounded and their areas within 3 %; door
swings to the scanned side; Revit warnings and the failures answered without a transaction rolled back.
Each check names the rule it tests by its id; the whole list, and the rules no check covers yet: section 14.

## 13. Working rules

- **G-13.1** Never move or edit elements that were not created in this run.
- **G-13.2** Revit errors during a stage: an error that offers a resolution is resolved with Revit's default (walls that
  cannot stay joined are unjoined) and listed in the stage notes, instead of rolling back the whole stage; a
  floor whose outline Revit refuses is tried once more with a coarser outline, then left out with a note.
- **G-13.3** Do not create types, levels or coordinates silently in a real project: ask; in test copies the runner does it.
- **G-13.4** Quote accuracy with its source: synthetic results (bench/results.md) are optimistic; real scans carry
  registration error, glass and clutter.

- **G-13.5** (proposed 26.10.2026, awaiting approval) Every build is recorded with its setup in the build register
  (`scan2revit.core.builds`, the site's Builds page): model file, project, inputs, setup id, Revit, pyRevit,
  template and its hash, the phases and the check result. A build is never overwritten by a later setup: a
  rebuild (`revit_project.py open --rebuild`) gets a new file next to the old one, the old one's log and check
  are kept in `builds/`. Test models (tools/revit_e2e.py) are kept the same way.
- **G-13.6** (user, 28.11.2026) Missing component families are flagged in the analysis before Revit (gate 1), not
  found in the build: the template's families (`tools/template_families.py`, `<template>.families.json`) against what
  the plan asks for (rectangular and round columns, doors, windows, the families named by `family_hint`); the
  analysis page and `quality.md` list what the template lacks, the family man loads it or the element is left out and
  reported, as the user decides at gate 1.
- **G-13.7** (user, 28.11.2026, from the research of open guidelines) Before every stage the tool checks that the same Revit session and the same document are open as
  at the start; otherwise the stage is not run and the run stops (rvt-mcp: target checked before every write).
- **G-13.8** (user, 28.11.2026, from the research of open guidelines) A check that could not run is "not verified", never a pass, and does not count as passed (rvt-mcp
  pre-issue check).
- **G-13.9** (user, 28.11.2026, from the research of open guidelines) Revit warnings are findings: a build passes only when every warning is explained (today: the rooms
  the plan knows to be open); the others go to the agent of the stage (rvt-mcp: warnings roll back by default).
- **G-13.10** (user, 28.11.2026, from the research of open guidelines) No two elements of one category overlap: walls along a straight run (G-5.3), floors over each
  other on one level, columns inside each other or inside a wall (rvt-mcp audit tools).
- **G-13.11** (user, 28.11.2026, from the research of open guidelines) A delivery holds: the raw scan (as received), the storey clouds used, the Revit model, the check
  report, the analysis page with the user's decisions (`review.json`), status.md with the gate decisions (Autodesk
  Tandem guidance, adapted).
- **G-13.12** (user, 06.12.2026) The element inventory: what the analysis found, by class with count and place
  (balconies, columns outside and inside, railings, stairs, slab openings, doors, windows, rooms), is written to the
  project folder (`inventory.md`, `inventory.json`; `scan2revit.core.inventory`) before the build, handed to the
  builders, and the check finds every item in the model; a missing one is named with its place and its builder.
- **G-13.15** (user, 07.12.2026) A run of the modelling loop fixes the lowest open stage first: (1) levels and
  heights, (2) wall place, (3) floors and slab openings, (4) stairs and landings, (5) listed openings and glazing,
  (6) rooms; within a stage the largest deviation first. A new build only when the code, the build plan or the list
  changed since the last one, never the same build twice; after three runs with a finding open, only after the person
  decided (`listcheck.fix_order`, `listcheck.may_rebuild`, `revit_project.py open`).

## 14. Rule -> check

The checks of `tools/revit_e2e.py` (also run by `tools/revit_project.py phase check`) by rule; each check's name
starts with the rule's id. "Not checked": no check on the model read back from Revit yet (some are tested
without Revit in `tests/`, or belong to the input side).

| Rule | Check |
|---|---|
| G-0.1 | not checked (the project's BAP) |
| G-0.2 | not checked (gate 1: the modelling decisions in status.md) |
| G-0.3 | not checked yet (**open**: the origin of each source in facts.json) |
| G-1.1 | walls and floors generic (one layer, no material) |
| G-1.2 | scan2revit wall and floor types not edited into a build-up (also the unused ones) |
| G-1.3 | not checked (door and window families with fire ratings in the template: open) |
| G-1.4 | not checked in Revit (no passage family for a door: unit test) |
| G-2.1 | not checked (the flags in plan.json; in Revit: G-2.3) |
| G-2.2 | not checked (accuracy in the report) |
| G-2.3 | measured / assumed on walls, floors, doors and windows |
| G-3.1 | not checked |
| G-3.2 | every element in one phase, the existing one |
| G-3.3 | not checked (QA of the input) |
| G-4.1 | not checked (level names) |
| G-4.2 | every element on a planned level (walls, floors, doors, windows, rooms) |
| G-4.3 | levels at the planned elevations |
| G-4.4 | not checked (input side: sections) |
| G-5.1 | per level: walls (straight, curved); wall thicknesses; curved wall radius |
| G-5.2 | not checked (wall base and top) |
| G-5.3 | not checked (overlaps show in the Revit warnings) |
| G-5.4 | not checked (room bounding) |
| G-5.5 | not checked (input side) |
| G-5.6 | not checked |
| G-5.7 | not checked (the input side merges and lists) |
| G-0.4 | not checked in Revit (input report items `registration.double faces`, `ghosts.outside`, `ghosts.mirrors`; analysis page: scan quality and coverage per room; unit tests) |
| G-0.5 | not checked in Revit (input report items `tolerance.*` against the class of `--tolerance`; the class in status.md at gate 1) |
| G-1.5 | no building element as Generic Model or DirectShape |
| G-1.6 | not checked |
| G-2.4 | not checked yet (after F25) |
| G-4.5 | elements across levels on the lower level, tied to the upper one |
| G-7.5 | not checked in Revit (slice route: `qa.curtains`, the window `doubtful`; unit test) |
| G-7.6 | not checked in Revit (`qa.storeys[].doors_in_walls`, `qa.review.openings_set`; unit tests) |
| G-10.3 | not checked |
| G-10.4 | not checked (intake: status.md names the reference's unit and frame) |
| G-5.8 | not checked in Revit (`qa.local_ceilings`; unit test) |
| G-5.9 | per level: wall thicknesses (the measured thickness is built) |
| G-5.10 | not checked in Revit (`qa.closed_zones`; unit test) |
| G-5.11 | not checked in Revit (curtain walls built; unit test) |
| G-5.12 | not checked in Revit (unit test) |
| G-5.13 | not checked in Revit (`qa.review.walls_drawn_on_scan_walls`; unit test) |
| G-5.14 | per level: rooms bounded (G-9.2); in the plan `qa.rooms_closed` |
| G-5.15 | not checked in Revit (`qa.straight_runs`; unit test) |
| G-5.18 | not checked in Revit (open niches in the plan's qa; unit test) |
| G-5.19 | not checked in Revit (`qa.jogs_aligned`; unit test) |
| G-5.20 | not checked in Revit (`qa.slanted_faces`, `qa.glazed_slanted`; unit test) |
| G-5.17 | per level: wall thicknesses (the assumed defaults 0.30 exterior, 0.20 interior in `thickness_source`; unit test) |
| G-7.7 | not checked in Revit (unit test) |
| G-7.8 | not checked in Revit (`passages_at_unseen_walls`, `qa.walls_not_seen` in the plan; unit test) |
| G-7.9 | not checked in Revit (`qa.closed_doors`, `qa.recessed_doors`, `qa.corridor_end_doors`; unit tests) |
| G-6.1 | per level: floors; floor thicknesses |
| G-6.2 | slab openings cut |
| G-6.3 | not checked (input side: facade) |
| G-6.4 | not checked |
| G-6.5 | not checked yet (**open**: no slab area outside the exterior walls) |
| G-6.6 | per level: railings (G-8.4 row: plan railings built); balcony floors among the floors (G-6.1); parapets among the walls (G-5.1); balconies and their columns in the inventory (G-13.12) |
| G-7.1 | per level: doors and windows hosted; in curved walls |
| G-7.2 | per level: doors and windows within 50 mm of their size; window sills |
| G-7.3 | door swings: facing points to the scanned swing side |
| G-7.4 | per level: windows hosted; window sills |
| G-8.1 | stair: risers, base and top level |
| G-8.2 | not checked |
| G-8.3 | columns per level by shape; place, size, rotation and height |
| G-8.4 | per level: railings built |
| G-9.1 | per level: room areas within 3 % |
| G-9.2 | per level: rooms bounded |
| G-9.3 | per level: room departments (units) |
| G-9.6 | per level: every room tagged in the floor plans |
| G-9.4 | not checked (input side: plans filters) |
| G-9.5 | not checked (input side: plans sheet) |
| G-10.1 | not checked (survey point and true north are set by hand) |
| G-10.2 | not checked |
| G-11.1 | not checked (level names) |
| G-11.2 | wall types named by their thickness |
| G-11.3 | floor types named by their thickness |
| G-11.4 | not checked (a loaded type within 50 mm keeps its own name) |
| G-11.5 | not checked (room names and numbers) |
| G-11.6 | not checked (plan.json) |
| G-11.7 | column types named by their size (proposed rule) |
| G-11.8 | not checked (the tools name the file) |
| G-12.1 | every check of this table |
| G-13.1 | not checked in Revit (every stage deletes only its own elements: unit test) |
| G-13.2 | every stage committed without error; Revit failures and dialogs handled (no error) |
| G-13.3 | not checked |
| G-13.4 | not checked |
| G-13.5 | not checked (the tools record every build) |
| G-13.6 | not checked in Revit (analysis page: `quality.md` families; unit test) |
| G-13.7 | not checked in Revit (the runner stops a stage; unit test) |
| G-13.8 | every check: 'not verified' is not a pass |
| G-13.9 | no Revit warnings beyond the known open rooms |
| G-13.10 | walls do not overlap along a straight run; no floors over each other on one level; no columns inside each other or inside a wall |
| G-13.11 | not checked (the project manager's report) |
| G-13.12 | per class of the inventory: every item in the model (columns, doors, windows at their place; balconies as floors at theirs; railings, stairs, slab openings, rooms by count) |
| G-13.15 | the modelling loop: every listed element built (`listcheck`), the fixes in order, no build twice (`may_rebuild`; unit test) |

Two checks name no rule: "every planned element was built" and "Revit warnings" (reported, never failed).

## Sources

- BIMForum, Level of Development Specification (2015 reprint): https://bimforum.org/wp-content/uploads/2022/06/BIMForum_LOD_2015_reprint.pdf
- LOD for scan-to-BIM (LOD 200 walls without layers or materials): https://www.designingbuildings.co.uk/wiki/A_Comprehensive_Guide_to_Choose_the_Right_LOD_for_Your_Scan_to_BIM_Projects
- Scanners see surfaces only, LOD 300+ needs other investigation: https://www.geoweeknews.com/articles/vol13no4-why-lod-300-isnt-so-easy/
- USIBD Level of Accuracy (LOA10-50; measured vs represented): https://techture.zohodesk.in/portal/en/kb/articles/loa-level-of-accuracy, https://bimforum.org/event/specifying-reality-capture-with-loa-level-of-accuracy-and-lod-level-of-development/, https://isprs-archives.copernicus.org/articles/XLII-2-W8/45/2017/isprs-archives-XLII-2-W8-45-2017.pdf
- SBB, Regelwerk Bauwerksmodelle (as-built model: existing elements only; SIA 2051 and the BAP set the detail): https://company.sbb.ch/content/dam/internet/corporate/downloads/de/sbb-als-geschaeftspartner/einkauf/bim/regelwerk-bauwerksmodelle.pdf.sbbdownload.pdf
- CHGEOL, Richtlinie Bauwerksmodelle (LOG/LOI per BAP, SIA 2051): https://chgeol.org/wp-content/uploads/2023/09/Richtlinie_Bauwerksmodelle-V3_0.pdf
- KBOB, Empfehlungen zum Umgang mit BIM: https://www.kbob.admin.ch/dam/de/sd-web/DehwSu7MxwmU/20180115_KBOB-Empfehlungen_Umgang_BIM_Publikation_DE.pdf; Anwendung der Methode BIM im Hochbau (Stadt Zürich edition): https://www.stadt-zuerich.ch/content/dam/web/de/planen-bauen/projekte-und-ausschreibungen/dokumente/hochbauvorhaben/vorgaben/bim-pilotprojekte/ahb-standard-bim-kbob.pdf
- bimaterial Modellierleitfaden (single-layer components where the build-up is not given): https://NachhaltigWirtschaften.at/resources/sdz_pdf/bimaterial_modellierleitfaden.pdf
- BLB NRW, Modellanforderungen (every element on its storey's level): https://www.blb.nrw.de/fileadmin/Home/Service/Service_fuer_Auftragnehmer/Standards_Erlasse_Regelungen/BIM/bim-modellanforderungen.pdf
- Autodesk Revit help: wall properties (constraints, room bounding): https://help.autodesk.com/cloudhelp/2023/ENU/Revit-ArchDesign/files/GUID-ED2045E5-90BF-418F-AAD6-3BB1544F34F5.htm; wall location line: https://help.autodesk.com/cloudhelp/2019/ENU/Revit-Model/files/GUID-F26DB6DA-A0EC-424D-B656-3BDF47607F4F.htm; coordinates: https://help.autodesk.com/cloudhelp/2023/ENU/Revit-Model/files/GUID-E67ED082-2556-475B-84A7-4605329F612F.htm
- Valero, Bosché, Bueno (2022), Laser scanning for BIM, ITcon 27, 486-495, CC BY 4.0 (ten rules for point clouds for
  BIM): https://itcon.org/paper/2022/23
- Bonduel et al. (2017), deviation analysis and tolerance classes 60 / 30 / 15 mm: https://isprs-archives.copernicus.org/articles/XLII-2-W8/45/2017/
- Agreed tolerance at the start of a project (heritage BIM, ISPRS 2019): https://isprs-archives.copernicus.org/articles/XLII-2-W9/455/2019/isprs-archives-XLII-2-W9-455-2019.pdf
- Autodesk Tandem, Essential Guidance for Scan to BIM v4.2 (guidance only, no licence stated; used as a reference): https://intandem.autodesk.com/app/uploads/2025/12/15680-Tandem-Scan-to-BIM-v4.2.pdf
- Autodesk Revit Public MCP Server (Technical Preview, Revit 2027): https://help.autodesk.com/cloudhelp/ENU/ADSKMCP-RevitMcp/files/revitmcp_tools.html
- bimwright/rvt-mcp (Apache-2.0; target checks, warning rollback, "not verified"): https://github.com/bimwright/rvt-mcp; mcp-server-for-revit-python (MIT): https://github.com/mcp-servers-for-revit/mcp-server-for-revit-python
- Project north and true north: https://novedge.com/blogs/design-news/revit-tip-revit-north-alignment-project-north-vs-true-north-best-practices; shared coordinates: https://resources.imaginit.com/building/shared-coordinate-best-practice-part-1; LV95: https://llv.li/en/national-administration/civil-engineering-and-geoinformation-office/official-survey-av-/change-of-reference-frame-to-lv95
