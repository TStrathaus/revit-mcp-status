# Features and effort

State 13.12.2026 17:56. Written by `tools/effort.py` from `documentation/open-tasks.md`, `documentation/scoring.md` and the Claude Code session records; do not edit by hand.

Measured 17.10.2026 to 13.12.2026: 270 requests, the lead 63.3 h active, agents 16.5 h, 49.2 M new tokens (input, cache writes, output) and 2410.0 M tokens read from the cache; the tables show new tokens. Active time counts every pause as at most 5 minutes. Built features from before 17.10.2026 have no figures. Agents started by hand, outside a workflow, count under the lead; an agent that worked on several features counts in each of their rows, the bold totals count it once. Loops: a checking agent (reviewer, checker) after a building one (developer, builders). Estimates: S about 1 h and 0.5 M tokens, M about 2.5 h and 1.5 M, L about 6 h and 4 M (`open-tasks.md`).

| Overall | Features | Estimate | Measured time | Agents | Loops | Tokens |
|---|---|---|---|---|---|---|
| Built | 79 | 59.0 h, 34.0 M | 18.9 h | – | – | 13.2 M |
| In progress and planned | 105 | 284.5 h, 175.8 M | 17.3 h | – | – | 9.9 M |
| **All requests measured** | **184** | **343.5 h, 209.8 M** | **79.8 h** (lead 63.3 h, agents 16.5 h) | **213** | **16** | **49.2 M** |

## Pointcloud2Revit

### Built (29)

| Feature | Kind | Value | Estimate | Time | Agents (building / checking / other) | Loops | Tokens |
|---|---|---|---|---|---|---|---|
| Closed zones and doors (02.12.2026, scan2revit 0.10.0): a row of cells the scan did not enter (shafts, cupboards) between two rooms gets thin walls on its faces and cross walls per cell, not two 0.3 m walls beside the faces (G-5.10); posts under a head rail are a glass partition, a curtain wall (G-5.11); an empty stretch under a lintel is a door up to 1.8 m wide, a door where both faces of the wall show right through goes, an opening set on the analysis page (kind, span, glass) replaces the scan's (G-7.6) | Function | 5 | M (~2.5 h, ~1.5 M tokens) | 3.5 h | – / – / – | – | 3.3 M |
| Doors in unseen walls (04.12.2026, scan2revit 0.10.3): a cross wall that only closes a room was never seen and stood solid in a doorway; where the slices show nothing along it from wall to wall it is a passage, closed by a room separation line, not a wall (G-7.8); the plan lists these passages and every wall the slices do not show (`qa.walls_not_seen`), to be looked at before the build | Function | 4 | S (~1 h, ~0.5 M tokens) | 1.6 h | – | – | 857 k |
| Shafts only where the building has them (05.12.2026, scan2revit 0.10.5, user: slab openings in the middle of rooms are wrong): a hole on two floors at the same place is cut only when not more than half of it lies in the rooms the scan saw (beds hide the floor on every storey at the same place), at least 40 % of its sides lie on walls and no wall runs through it (G-6.2); the slab above is judged by the storey's walls; the holes left out are in `qa.shafts_not_cut`; the check fails on such a shaft; large real storey: 7 shafts -> 2 per floor | Function | 5 | S (~1 h, ~0.5 M tokens) | 58 min | – | – | 568 k |
| F16 External parts of the point cloud (`pointcloud/facade.py`): exterior walls measured, slab outline from the facade ring (closed stepwise), edge on the walls' outer face, courtyards as voids | Function | 5 | M (~2.5 h, ~1.5 M tokens) | 49 min | – | – | 859 k |
| F3 Room separation lines where the slice route's rooms have no wall | Function | 4 | M (~2.5 h, ~1.5 M tokens) | 49 min | – | – | 973 k |
| Rooms after the review: the slice route finds rooms and separation lines before the analysis page's decisions change the walls (walls rejected, lines drawn), and never again; the plan then names rooms its walls do not close (its own check `closed_rooms` says 1 of 7, Revit bounds 3 of 7): a facade gap without exterior scan left open, a cross wall ending 0.5 m before the wall it meets, passages between two rooms without a separation line, a room point outside its cell | Function | 5 | M (~2.5 h, ~1.5 M tokens) | 28 min | – | – | 517 k |
| Columns outside the facade from the exterior scan (user 06.12.2026: columns outside, some on balconies) | Function | 4 | M (~2 h) | 28 min | – | – | 150 k |
| Findings in the built sample storey (04.12.2026, scan2revit 0.10.1): a shaft standing free, seen on four sides, is closed on four sides on its own faces, not two parallel walls with open ends (G-5.10); a wall closing an unseen facade corner runs along the building axis in line with the facade wall, never slanted (G-5.12); a line drawn by hand along a scan wall confirms the measured wall and adds no double (G-5.13); a small hole with its head under 1.0 m (a gap in shelves) is no window (G-7.7) | Function | 5 | M (~2.5 h, ~1.5 M tokens) | 26 min | – | – | 362 k |
| Skewed straight walls (office scan, 06.12.2026): a facade 1.9 degrees off the axes came out as 9 axis-parallel pieces with steps of 2 to 18 cm | Function | 4 | S (~1 h) | 22 min | – | – | 167 k |
| F14 Slab outlines with straight, square edges instead of the 10 cm raster (fewer Revit warnings) | Function | 3 | S (~1 h, ~0.5 M tokens) | 16 min | – | – | 84 k |
| A4 Scan coverage per storey: share of every wall and of the outline seen, coverage image | Function | 4 | M (~2.5 h, ~1.5 M tokens) | 12 min | 5 (9 min) / 5 (2 min) / – | 5 | 210 k |
| Slice-weighted storeys (walls 0.3-0.7 m, windows 1.1-1.3 m) | Function | 4 | – | 10 min | – | – | 32 k |
| Cloud searches into the list (`cloudsearch.py`): the scan seen through a wall (window, or door to the floor), steps without a stair (laid out by the stair detector) | Function | 2 | – | – | – | – | – |
| Columns from scans (`columns.py`), rectangular and round | Function | 3 | – | – | – | – | – |
| Curved walls | Function | 4 | – | – | – | – | – |
| Door swing and hinge side | Function | 4 | – | – | – | – | – |
| Doors and windows from holes in the faces | Function | 4 | – | – | – | – | – |
| E57 reader (real scans, in blocks) | Function | 4 | – | – | – | – | – |
| External scans (drone, facade) in the survey frame (`facade`): exterior walls seen from inside get their measured thickness, slab outlines from the facade ring, courtyards as voids | Function | 4 | – | – | – | – | – |
| Ghost points (glass, mirrors) | Function | 3 | – | – | – | – | – |
| Large scans: thinning to 2 cm | Function | 4 | – | – | – | – | – |
| Levels and storeys from the scan | Function | 5 | – | – | – | – | – |
| Recognition list per class before modelling (`features.py`): doors, windows, glazing, stairs with evidence, how sure, plan and front images; the user decides, the build plan takes the list | Function | 3 | – | – | – | – | – |
| Rooms, floor outline | Function | 4 | – | – | – | – | – |
| Slab regions per floor from horizontal slices: outlines, voids (shafts, stairwells, courtyards), galleries | Function | 4 | – | – | – | – | – |
| Slabs and levels from vertical sections (`sections`), refined where neighbours differ | Function | 3 | – | – | – | – | – |
| Slice route: walls, doors, windows, rooms, floor from two 20 cm slices (`slice2d`) | Function | 4 | – | – | – | – | – |
| Stairs, slab openings | Function | 4 | – | – | – | – | – |
| Straight walls (faces, thickness, squaring, joins) | Function | 4 | – | – | – | – | – |
| **Total built (29)** | | | **21.5 h, 12.5 M** | **10.1 h** | **24** | **5** | **8.0 M** |

### In progress (4)

| Feature | Kind | Value | Estimate | Time | Agents (building / checking / other) | Loops | Tokens |
|---|---|---|---|---|---|---|---|
| F13 Stairs and ramps in the voids of the slab regions (steps in thin horizontal slices) (in progress) | Function | 4 | M (~2.5 h, ~1.5 M tokens) | 40 min | 5 (24 min) / 4 (2 min) / – | 4 | 414 k |
| As measured in plan and build (`pointcloud/as_measured.py`, 0.10.23): stairs with runs and landings, raised floor areas, ramps as sloped floors (the API creates no ramps), handrails on ramps | Function | 5 | M (~2.5 h) | – | – | – | – |
| Numbers after each step and an analysis list for approval before modelling (user 12.12.2026): floor areas, steps, ramps, wall candidates with evidence at three heights above the local floor, doors (`pointcloud/steps.py`, `floors.py`) | Function | 5 | M (~2.5 h) | – | – | – | – |
| Walls that are not parallel to the main axes (user 13.12.2026): long faces in any direction are found now and a long one without a second face is a curtain wall (`pointcloud/slanted.py`, 0.10.24): on the academic building the 13 m glazed facade turned 7 degrees is one wall in the plan; matched slanted reference length 27 to 52 % (curtain walls) and 49 to 66 % (solid). Ends cleaned (no closing wall beside it, both end at the crossing with the axis wall); built in Revit 2027: 51 of 62 checks, 4 of 7 rooms bounded (3 before). Left: the glazing has no mullions and no glass doors, so it hardly shows in 3D; 2.5 m at one end go past the scanned face to the corner; the second slanted facade is hardly in the scan | Gap | 4 | M (~2.5 h) | – | – | – | – |
| **Total in progress (4)** | | | **10.0 h, 6.0 M** | **40 min** | **9** | **4** | **414 k** |

### Planned (47)

| Feature | Kind | Value | Estimate | Time | Agents (building / checking / other) | Loops | Tokens |
|---|---|---|---|---|---|---|---|
| Academic building test (07.12.2026, public dataset, one storey, text cloud, suspended ceilings): input stage now runs without manual steps: text clouds (PTS, XYZ) are thinned directly; a suspended ceiling seen from below is no longer a floor; the storey height is the slab soffit seen above part of the floor (4.91 m), not the strongest suspended ceiling (3.05 m); `--layers` on a band cloud is left out with a note instead of crashing; the analysis page refuses a band cloud; the suspended ceilings are reported (`qa.local_ceilings`). With `--layers 8` on the full storey cloud the double-height wing is in the outline (391 m2 against 301 m2 without layers) and 9 columns are found, fewer doors than without layers, but those were mostly false: against the 27 labelled doors 1 was found before; closed leaves standing 5 to 30 cm behind the wall's face are now doors, as a wall piece (`qa.closed_doors`) or in a wall that runs through (`qa.recessed_doors`), and a wall closing a corridor's end with nothing scanned behind it is an assumed double door (`qa.corridor_end_doors`, rule G-7.9 set by the user): 8 of 27 found, 6 of 9 doors in the plan right | Gap | 4 | M (~2.5 h, ~1.5 M tokens) | 3.8 h | – | – | 1.3 M |
| Registration of single levelled scans (06.12.2026, Rohbau3D school site, 56 scans, each in its own frame, no poses published) | Function | 4 | L (~4 h, ~6 M tokens) | 2.2 h | – | – | 730 k |
| Rooms on the large real storey (04.12.2026, scan2revit 0.10.3, with the exterior scan): 49 of 92 rooms closed by walls and separation lines; 36 rooms share one region with others (corridors split into several rooms, wall gaps between rooms with neither door nor separation line), 7 leak outside; 0.10.4: lines across open doorways and slits between wall ends (user's decision on G-9.2), 73 of 92 closed; open: 19 rooms, mostly around the corridor ring and where walls miss each other by more than 0.2 m (lines along the outline reached 87 of 92, not wanted); built in Revit 2027 with 0.10.4 and 0.10.5 (05.12.2026): every stage ran, Revit bounds 79 of 92 rooms, check 37 of 46 (open: the floor of the storey refused by Revit, wall overlaps along straight runs, 2 doors without host) | Gap | 4 | M (~2.5 h, ~1.5 M tokens) | 57 min | – | – | 568 k |
| Apartment scan with floor plan (test 25.10.2026, public sample of a scanner vendor, one storey, 8.9 M points): the outline and the large room fit (58.75 m2 against 60.5 m2 of the vendor's floor plan), but most interior walls are missed although the scan shows them: 2814 wall-face pairs rejected for floor or ceiling points between the faces; the floor spreads 7.8 cm (tilt or scans not aligned), the floor and ceiling bands reach into the walls. In Revit 22 of 25 checks: the rooms are placed but not enclosed | Gap | 5 | M (~2.5 h, ~1.5 M tokens) | 26 min | – | – | 877 k |
| Car parks and halls (test 25.10.2026 on a public car park scan, one scan position, 28 M points, 125 x 130 m): the slice route finds wall fragments only (46 pieces, 39 under 1 m), no columns, the room follows the scanner's line of sight; the floor falls 35 cm and comes out as five levels; outer walls 30-40 m from the scanner are thin in points | Gap | 4 | L (~6 h, ~4 M tokens) | 5 min | – | – | 24 k |
| A thick wall split in two (office scan, 06.12.2026): a 0.45 m wall with three door reveals came out as an assumed 0.15 m wall plus a closing facade wall 0.38 m beside it (the unscanned rooms behind the doors taken as outside); cross walls in the gap made a 1.4 m2 room | Gap | 4 | S (~1 h) | 4 min | – | – | 163 k |
| Facade windows far too small (large real storey, 06.12.2026): 28 of 29 windows 0.30 to 0.90 m wide, because curtains, radiators and furniture hide most of the opening from the inside scan, so only small gaps are read (one window niche measures 1.45 m from outside, built 0.40 m); many facade walls of rooms have no window at all | Gap | 5 | L (~4 h) | 4 min | – | – | 163 k |
| F12 Sloped elements: sloped roofs and ceilings, knee walls from the scan; slice route: measured opening heights, one wall from its upper and lower face | Function | 4 | M (~2.5 h, ~1.5 M tokens) | 1 min | – | – | 6 k |
| LAS / LAZ scans: `laspy[lazrs]` installed, a chunked reader with the 2 cm voxel thinning (as for E57), input report and slice route on LAS; first test file the Kladno station (6.5 GB, CC BY, `test-data-sources.md`) | Function | 3 | S (~1 h, ~0.5 M tokens) | 1 min | – | – | 3 k |
| A door leaf standing open parallel behind its door became a thin wall that blocks the room's entrance; one door came out 1.35 m wide in a 2 m niche | Gap | 4 | S (~1 h) | – | – | – | – |
| Academic building, verdict after the 0.10.24 build (user 13.12.2026): not a good result. Before further single rules: compare per class where walls and doors are lost (against the reference 45 % of the straight wall length, 5 of 22 doors) | Gap | 5 | M (~2.5 h) | – | – | – | – |
| Balcony bays: of three semicircular bays on one facade only two were found as balconies (the strip detection splits at the planters between them); their curved parapets are fitted from sparse cells (radius off by up to 0.7 m) | Gap | 3 | M (~2 h) | – | – | – | – |
| Basic furniture (table, chair, bed, shelf; user 12.12.2026), in the second pass: the room's points without floor, ceiling and walls, split into objects, rules per class, list to approve, placeholder family | Function | 3 | L (~6 h) | – | – | – | – |
| Beds: placed by the block at mattress height, turned 90 degrees by default; the head should stand against the nearest wall, and a bed must not stand in a door's swing | Gap | 2 | S (~1 h) | – | – | – | – |
| Classify the points (wall, floor, ceiling, beam, column, door, window, furniture) with a trained model, so the rules can drop furniture and see beams (checked 25.11.2026): Open3D-ML (RandLA-Net, KPConv; S3DIS weights) has no PyTorch ops on Windows (WSL needed); PyTorch ports of RandLA-Net need compiled helpers, the original is CC BY-NC-SA; Sonata / PTv3 may run on Windows (spconv wheels exist, pointops needs MSVC), PTv3 weights are marked invalid for now, Sonata's licence is unclear; weights trained on ScanNet are for non-commercial research only. Clean for a product: own training on Rohbau3D (CC BY 4.0). Step 2 of the point cloud route (analyse, understand, model; user 25.11.2026) | Function | 4 | L (~6 h, ~4 M tokens) | – | – | – | – |
| Columns in a house (same build): 7 columns found, at least one of them a real column (garage), the others not checked (chimney, shafts, furniture to the ceiling?) | Questionable | 3 | S (~1 h, ~0.5 M tokens) | – | – | – | – |
| Door swings: the swing comes from the leaf seen in the scan (`openings` swing: hinge, direction, leaf points) and is applied in Revit by facing and hand (G-7.3); 44 of 106 doors had a leaf in the scan, the other 62 keep the family's default | Gap | 3 | M (~2 h) | – | – | – | – |
| Doors (user 12.12.2026): needed are hinge side, the room it opens into and DIN left or right; today only an open leaf is measured, closed doors stay unknown (handle, frame and hinges not read) | Gap | 4 | M (~2.5 h) | – | – | – | – |
| Doors and windows: few found on real floors | Gap | 3 | M (~2.5 h, ~1.5 M tokens) | – | – | – | – |
| F1 Wall detection on densely partitioned real floors: real project data (details private) | Function | 5 | L (~6 h, ~4 M tokens) | – | – | – | – |
| Facade of the large real storey (05.12.2026, scan2revit 0.10.8): facade walls now where the inside scan saw none (0.10.6), the slab edge without small steps, the ring folds no wall; built in Revit 2027: 717 of 718 walls, 104 of 106 doors, Revit bounds 80 of 93 rooms, check 37 of 46; open: the facade has almost no windows (29 windows on the storey, 15 more dropped as inside): windows of the facade walls are to come from the exterior scan (holes in the facade points); the facade is several wall pieces at different depths; stair landings overlap the floor | Gap | 5 | M (~2.5 h, ~1.5 M tokens) | – | – | – | – |
| Floor steps and ramps are found by the analysis but not built: one floor at one height, no podium, no ramp (user 12.12.2026: a step edge became a jagged wall) | Gap | 5 | M (~2.5 h) | – | – | – | – |
| Galleries: missed at 3 m section spacing, not built as their own Revit level yet | Gap | 3 | M (~2.5 h, ~1.5 M tokens) | – | – | – | – |
| Glass facades and glass doors (user 13.12.2026): the glazing is judged only along facade walls marked as not seen; needed: curtain walls from posts, transoms and floor profiles on any line, glass doors from their frames and hardware; of the reference doors in that storey 5 of 22 are matched | Gap | 5 | L (~5 h) | – | – | – | – |
| Memory: large real storeys still take much memory on the full route real project data (details private) | Gap | 2 | M (~2.5 h, ~1.5 M tokens) | – | – | – | – |
| Not yet measured: a second, partly hidden ramp; a second flight going on from a landing when only part of its underside is scanned (5 of about 10 steps); railings of galleries and podiums; flights going down | Gap | 4 | M (~2.5 h) | – | – | – | – |
| Numbers that do not add up are not analysed by the pipeline (user 13.12.2026): the component counts of step 1 are partly taken from the plan, so they are no independent count; needed: an independent count per class from the cloud, then cloud, plan, model and reference side by side with a reason for every difference | Gap | 5 | M (~2.5 h) | – | – | – | – |
| Office scan set aside by the user (06.12.2026) after build 0.10.12: the fix round's storey plan never reached Revit (plan and inventory not refreshed before the reruns); tool defects open: merge of turned plans, Revit's own stair railings, door type matching, wall tops not tied to the level above | Task | 3 | M (~3 h) | – | – | – | – |
| Openings in a scan-only build (same build): 11 doors and windows on four storeys of a house; outer walls break at the windows instead of carrying them | Questionable | 4 | M (~2.5 h, ~1.5 M tokens) | – | – | – | – |
| Parallel walls under 60 cm: check twice (user 12.12.2026); an assumed one-sided wall can cut a measured one | Gap | 4 | S (~1 h) | – | – | – | – |
| Plan images of a build: the house sits small in a corner; the template's elevation markers widen the view | Questionable | 2 | S (~1 h, ~0.5 M tokens) | – | – | – | – |
| Plane capture (user, 12.12.2026): every large flat face as an outline with its openings (a wall from its corners), each point marked as on a plane or not; storeys from the horizontal planes; the cloud itself stays evenly thinned | Function | 4 | M (~3 h) | – | – | – | – |
| Railings without stairs (galleries, podiums, edges of floor offsets; user 13.12.2026): candidates are found, not yet compared one by one with the reference | Gap | 4 | M (~2.5 h) | – | – | – | – |
| Ramps better (user 13.12.2026): straight edges, slope direction on the measured line, no turn into walls; the reference has one ramp more than the two built | Gap | 4 | M (~2.5 h) | – | – | – | – |
| Recognition order in two passes (user, 12.12.2026). Pass 1, the building: storeys and planes, walls, split into facade and interior walls, then stairs, windows, doors, columns, beams, railings, balconies; the list is approved, then modelling. Pass 2, building services (HLKSE), runs beside the modelling | Function | 5 | M (~3 h) | – | – | – | – |
| Room separation lines (same build): 1240 lines on four storeys, along every room edge outside a wall body (rule of 25.10.2026), most of them useless; still only 4 of 15 rooms bounded on one storey, 3 of 9 on another | Questionable | 5 | M (~2.5 h, ~1.5 M tokens) | – | – | – | – |
| Single steps and short flights of a few steps, and the floor slab offsets where they are (user 13.12.2026): needs vertical sections across each floor level change (riser and tread profile), with the offset outline drawn on straight edges instead of the raster | Gap | 5 | M (~2.5 h) | – | – | – | – |
| Slab outlines (house scan with garden, 26.10.2026, four storeys, scan only): the floor outline follows every floor-high point, so the slabs run out over terrace, steps and garden in ragged shapes; the outside points were in the same cloud but not used | Questionable | 5 | M (~2.5 h, ~1.5 M tokens) | – | – | – | – |
| Slab voids under 5 m2 are not cut | Gap | 2 | S (~1 h, ~0.5 M tokens) | – | – | – | – |
| Small fittings (switches, sockets, room sensors, controls; user 12.12.2026): found in pictures, not points: a straightened image per wall face from the dense cloud, coloured from panoramas where there are any; trial on one wall first | Function | 3 | M (~3 h) | – | – | – | – |
| Stair flights by their risers, landings, return flights from their underside, handrails along flights and ramps (`pointcloud/circulation.py`, 13.12.2026), on the academic building against the reference: 19, 15 and 15 risers as modelled there, heights within 7 cm | Function | 5 | S (~1 h) | – | – | – | – |
| Stairs: straight runs only; curved walls: circular arcs only | Gap | 2 | L (~6 h, ~4 M tokens) | – | – | – | – |
| Storey heights, scan against the sections (same house): clear heights measured 2.57 / 2.40 / 2.45 / 2.20 m, drawn 2.4 / 2.5 / 2.4 / 2.2 m; the cellar and ground floor differ by 10-17 cm | Questionable | 3 | S (~1 h, ~0.5 M tokens) | – | – | – | – |
| That build: outlines of raised floor and hole are stepped like the raster; one ramp floor stands turned into walls; one return flight gets a riser too many in Revit (16 for 15); 3 of 7 rooms bounded; the check counts no railings hosted on floors | Gap | 5 | M (~2.5 h) | – | – | – | – |
| Two more test scans (a house, one scan station; an office floor, two stations) are Trimble RealWorks projects (`.rwp`, scans `.rwcx`, a closed format): no reader here; needs an E57 export from Trimble RealWorks (Create tzf Scan, then Export E57 structured) | Task | 3 | S (~1 h, ~0.5 M tokens) | – | – | – | – |
| Verified sample storey (public example page "Beispiel Scan zu Modell", state 29.11.2026): rework it; the user found several large errors in the model (30.11.2026) | Task | 5 | M (~2.5 h, ~1.5 M tokens) | – | – | – | – |
| Walls from an arcade: a column standing in the facade's corner at a balcony's end leaves skewed short walls beside it, which Revit joins into odd shapes | Gap | 3 | S (~1 h) | – | – | – | – |
| **Total planned (47)** | | | **127.5 h, 78.5 M** | **7.7 h** | **0** | **–** | **3.8 M** |

**Pointcloud2Revit: still to do estimated 137.5 h, 84.5 M; measured so far 33.9 h and 21.4 M tokens (features and other requests).**

Other requests on Pointcloud2Revit (status, documentation, runs, fixes not tied to one feature): 23, 15.4 h, 9.1 M tokens.

## IFC2Revit

### Built (10)

| Feature | Kind | Value | Estimate | Time | Agents (building / checking / other) | Loops | Tokens |
|---|---|---|---|---|---|---|---|
| A3 IFC pre-check: what Revit will refuse (degenerate arcs, short pieces, duplicates), fixed where safe, reported | Function | 4 | S (~1 h, ~0.5 M tokens) | 27 min | 13 (13 min) / 7 (2 min) / 5 (1 min) | 7 | 409 k |
| F7 Slab holes and openings from the IFC | Function | 3 | M (~2.5 h, ~1.5 M tokens) | 27 min | 13 (13 min) / 7 (2 min) / 5 (1 min) | 7 | 409 k |
| F10 Door swing from the IFC: single-swing doors from the placement (opens towards local +Y) and the operation type (hinge side) | Function | 2 | S (~1 h, ~0.5 M tokens) | 11 min | – | – | 66 k |
| Revit test of the whole real IFC building through pyRevit (0.7) | Task | 5 | S (~1 h, ~0.5 M tokens) | 11 min | – | – | 66 k |
| All storeys in one model (`merge.py`) | Function | 4 | – | – | – | – | – |
| One storey to native Revit (`ifc.py`) | Function | 5 | – | – | – | – | – |
| Openings on the right wall piece, panes left out | Function | 4 | – | – | – | – | – |
| Pre-check of what Revit refuses (`ifc/precheck.py`), wall pieces at their base offset, slab holes | Function | 4 | – | – | – | – | – |
| Rooms without `IfcSpace` (cells between the walls) | Function | 4 | – | – | – | – | – |
| Synthetic IFC example and tests | Function | 4 | – | – | – | – | – |
| **Total built (10)** | | | **5.5 h, 3.0 M** | **1.3 h** | **50** | **14** | **948 k** |

### Planned (9)

| Feature | Kind | Value | Estimate | Time | Agents (building / checking / other) | Loops | Tokens |
|---|---|---|---|---|---|---|---|
| F8 Columns and beams (in progress) | Function | 3 | M (~2.5 h, ~1.5 M tokens) | 40 min | 5 (24 min) / 4 (2 min) / – | 4 | 414 k |
| Doors on locked (fire-rated) families keep their size real project data (details private) | Gap | 4 | S (~1 h, ~0.5 M tokens) | – | – | – | – |
| F5 Stairs with landings (IFC flights; also for scans) | Function | 3 | L (~6 h, ~4 M tokens) | – | – | – | – |
| F6 Wall types by the IFC type name | Function | 3 | M (~2.5 h, ~1.5 M tokens) | – | – | – | – |
| F9 Curtain walls with their doors and windows | Function | 3 | L (~6 h, ~4 M tokens) | – | – | – | – |
| IFC wall pieces assigned to a storey they do not stand in (base offsets of a whole storey up or down): built at their true height they no longer bound that level's rooms | Gap | 4 | S (~1 h, ~0.5 M tokens) | – | – | – | – |
| IFC: a few walls and their openings Revit refuses ("Wand kann nicht erstellt werden"), doors in curved walls | Gap | 3 | M (~2.5 h, ~1.5 M tokens) | – | – | – | – |
| Linings and finishes the IFC carries as walls (<= 60 mm, user 25.11.2026: in the wall behind, G-0.2): `ifc/linings.py` in the storey route; a lining parallel to a wall within 0.5 m becomes part of it (the wall cut at the lining's ends where it covers only part), closing pieces up to 0.6 m left out (a real building: 507 merged, 249 left out, 312 free-standing kept; walls under 0.5 m 512 -> 287). Pre-check: short pieces inside a wall and overlapping it in height, remnants under 10 cm, and openings as high as their wall (head 2 cm under the top) fixed: Revit refused all of these | Function | 4 | S (~1 h, ~0.5 M tokens) | – | – | – | – |
| Rooms without `IfcSpace`: areas off where walls overlap | Gap | 2 | M (~2.5 h, ~1.5 M tokens) | – | – | – | – |
| **Total planned (9)** | | | **25.0 h, 15.5 M** | **40 min** | **9** | **4** | **414 k** |

**IFC2Revit: still to do estimated 25.0 h, 15.5 M; measured so far 2.0 h and 1.4 M tokens (features and other requests).**

Other requests on IFC2Revit (status, documentation, runs, fixes not tied to one feature): 1, 4 min, 11 k tokens.

## Plans2Revit

### Built (15)

| Feature | Kind | Value | Estimate | Time | Agents (building / checking / other) | Loops | Tokens |
|---|---|---|---|---|---|---|---|
| Plan sheets with several storeys (`plans/sheet.py`): drawings split, storey labels, ordered bottom first, aligned | Function | 5 | M (~2.5 h, ~1.5 M tokens) | 28 min | – | – | 127 k |
| Room stamps: name, unit as Revit department, number storey.unit.nn, a room at every stamp | Function | 4 | – | 28 min | – | – | 127 k |
| Plan sheets: small symbols drawn in wall colour outside the building became wall stubs; a door beside a window in one gap got only the window | Gap | 3 | S (~1 h, ~0.5 M tokens) | 15 min | – | – | 229 k |
| Walls drawn as filled areas, openings where the wall colour is absent, swings from chains of short lines | Function | 4 | – | 9 min | – | – | 92 k |
| Clutter filter (built-in units, sanitary, text masks, annotation), list in the guideline and `plans/filters.json` | Function | 4 | – | 6 min | – | – | 73 k |
| CAD sheet with several storeys (`sheet.py`): drawings split, storey labels, scale from the title block | Function | 4 | – | – | – | – | – |
| Clutter filter: built-in units, sanitary, text masks, annotation; list in the modelling guideline, machine list `plans/filters.json` | Function | 4 | M (~2.5 h, ~1.5 M tokens) | – | – | – | – |
| DXF and vector PDF | Function | 4 | – | – | – | – | – |
| Facts from drawings (`facts.py`) and the review page at gate 1 (`facts_review.py`) | Function | 3 | – | – | – | – | – |
| Own raster reader | Function | 0 | – | – | – | – | – |
| Raster plans through plan-extract (`fpx.py`) | Function | 4 | – | – | – | – | – |
| Rooms with the data of their stamps: name, unit (Revit "Abteilung"), number storey.unit.nn; a room at every stamp | Function | 5 | M (~2.5 h, ~1.5 M tokens) | – | – | – | – |
| Several storeys, aligned | Function | 4 | – | – | – | – | – |
| Walls drawn as filled areas in vector PDFs: wall rectangles, openings where the rendered wall colour is absent, swings from chains of short lines | Function | 4 | S (~1 h, ~0.5 M tokens) | – | – | – | – |
| plan-extract run locally | Function | 1 | – | – | – | – | – |
| **Total built (15)** | | | **9.5 h, 5.5 M** | **1.4 h** | **0** | **–** | **649 k** |

### In progress (1)

| Feature | Kind | Value | Estimate | Time | Agents (building / checking / other) | Loops | Tokens |
|---|---|---|---|---|---|---|---|
| Storey heights from the elevations sheet (levels and heights instead of the assumed storey height) | Function | 4 | M (~2.5 h, ~1.5 M tokens) | 12 min | 5 (9 min) / 5 (2 min) / – | 5 | 210 k |
| **Total in progress (1)** | | | **2.5 h, 1.5 M** | **12 min** | **10** | **5** | **210 k** |

### Planned (9)

| Feature | Kind | Value | Estimate | Time | Agents (building / checking / other) | Loops | Tokens |
|---|---|---|---|---|---|---|---|
| Rooms on a real sheet not all closed by walls: real project data (details private) after the corner joins, stub and jog fixes and knee walls (24.10.2026) | Gap | 3 | S (~1 h, ~0.5 M tokens) | 12 min | 5 (9 min) / 5 (2 min) / – | 5 | 210 k |
| DXF plans: a drawing exported as one block is now read (26.10.2026), dimension and annotation layers left out, every passage gets a room separation line (G-9.2), corners closed and facing ends bridged on every plan; a vendor's construction DXF still gives no rooms (walls drawn as many short parallel pieces) | Gap | 3 | M (~2.5 h, ~1.5 M tokens) | – | – | – | – |
| F11 Own raster reader instead of plan-extract | Function | 3 | L (~6 h, ~4 M tokens) | – | – | – | – |
| F4 Raster PDF (scanned plan) into Revit: **postponed** (22.10.2026) | Function | 4 | S to L (1-6 h, 0.5-4 M tokens) | – | – | – | – |
| Handwritten measurements on a scanned plan (other ink) as checks, kept out of the geometry | Function | 3 | M (~2.5 h, ~1.5 M tokens) | – | – | – | – |
| Knee walls under a sloping roof built as wide as the drawn band (thickness and height flagged assumed) | Gap | 3 | S (~1 h, ~0.5 M tokens) | – | – | – | – |
| Orientation and scale from the sheet: scale from the title block ("1 : 100") done; turning a sheet whose text is not upright not built yet | Function | 5 | S (~1 h, ~0.5 M tokens) | – | – | – | – |
| plan-extract results: one room the walls do not close; never run on a real result | Gap | 2 | S (~1 h, ~0.5 M tokens) | – | – | – | – |
| plan-extract run locally: blocked, the segmenter model is not public | Gap | 2 | – | – | – | – | – |
| **Total planned (9)** | | | **18.5 h, 11.2 M** | **12 min** | **10** | **5** | **210 k** |

**Plans2Revit: still to do estimated 21.0 h, 12.8 M; measured so far 1.9 h and 1.5 M tokens (features and other requests).**

Other requests on Plans2Revit (status, documentation, runs, fixes not tied to one feature): 1, 6 min, 419 k tokens.

## Shared: core, Revit side, agent team

### Built (25)

| Feature | Kind | Value | Estimate | Time | Agents (building / checking / other) | Loops | Tokens |
|---|---|---|---|---|---|---|---|
| Revit through the pyRevit agent runtime (stages, read back, checks) | Function | 4 | – | 55 min | – | – | 177 k |
| Rules from the research of open guidelines (28.11.2026): G-0.4 scan quality, G-0.5 tolerance class, G-1.5, G-4.5, G-7.5, G-13.7 to G-13.10 | Function | 4 | M (~2.5 h, ~1.5 M tokens) | 52 min | – | – | 672 k |
| Unattended runs: failure dialogs answered and logged | Function | 5 | – | 34 min | – | – | 127 k |
| Element inventory (G-13.12, user 06.12.2026): count and place per class into the project folder, built by the builders, every item checked in the model | Function | 4 | M (~1.5 h) | 28 min | – | – | 150 k |
| A1 Machine-readable input reports for every route (verdict per item) | Function | 4 | M (~2.5 h, ~1.5 M tokens) | 27 min | 13 (13 min) / 7 (2 min) / 5 (1 min) | 7 | 409 k |
| S1 Agent scoreboard: actions, findings, defects found and fixed, gate verdicts and check scores per agent and project, summed up over projects | Function | 5 | M (~2.5 h, ~1.5 M tokens) | 27 min | 13 (13 min) / 7 (2 min) / 5 (1 min) | 7 | 409 k |
| V1 Rule ids in the modelling guideline, each rule with its Revit check; R2 table rule -> check | Function | 4 | M (~2.5 h, ~1.5 M tokens) | 27 min | 13 (13 min) / 7 (2 min) / 5 (1 min) | 7 | 409 k |
| V2 Comparison with a reference (an IFC of the same building) as a standard checker step, LOA tolerances | Function | 4 | M (~2.5 h, ~1.5 M tokens) | 27 min | 13 (13 min) / 7 (2 min) / 5 (1 min) | 7 | 409 k |
| Images: a plan per level and a 3D view, JPEG | Function | 4 | – | 25 min | – | – | 144 k |
| Room tags (Raumstempel) with the area in every floor plan of a room's level, room data of the input (name, number, unit, use, finishes), the rooms' interior fill shown in the floor plans (rule G-9.6) | Function | 4 | S (~1 h, ~0.5 M tokens) | 14 min | – | – | 68 k |
| R1 Rule proposals: agents propose guideline changes in their handover, the project manager collects them, the user approves | Function | 4 | S (~1 h, ~0.5 M tokens) | 12 min | 5 (9 min) / 5 (2 min) / – | 5 | 210 k |
| V3 Each Revit run compared with the previous one: checks gained, lost, still failing | Function | 3 | S (~1 h, ~0.5 M tokens) | 12 min | 5 (9 min) / 5 (2 min) / – | 5 | 210 k |
| F15 Modelling guideline: phase "Existing" for every element, a parameter measured / assumed on walls, floors, doors and windows | Function | 3 | S (~1 h, ~0.5 M tokens) | 11 min | – | – | 66 k |
| F27 Browser viewer with That Open Company libraries (ifc.js: `@thatopen/components`, `web-ifc`): model, scan slices and deviation colours on localhost, for the review loop and the fact review | Function | 4 | M (~2.5 h, ~1.5 M tokens) | 8 min | – | – | 72 k |
| Agent team bookkeeping: scoreboard, rule ids with checks, rule proposals, run comparison | Function | 3 | – | 7 min | – | – | 66 k |
| Agent team: 9 agents, workflow with gates, phase tool for one model | Function | 4 | – | – | – | – | – |
| Comparison with a reference plan per LOA class (`core/compare.py`) | Function | 3 | – | – | – | – | – |
| Deviation of the model from the scan per element (`core/deviation.py`, F25): Revit faces against the points held out of the fitting slices, LOA20 | Function | 3 | – | – | – | – | – |
| Door and window types for every size | Function | 4 | – | – | – | – | – |
| End-to-end runner (start, calls, checks, report) | Function | 4 | – | – | – | – | – |
| Input reports with verdicts (`core/inputs.py`), scan coverage | Function | 3 | – | – | – | – | – |
| Modelling loop (G-13.14, G-13.15): model against list after every build, fixes in a fixed order, never the same build twice, the user asked after three runs (`core/listcheck.py`) | Function | 3 | – | – | – | – | – |
| Revit API check (`tools/api_check.py`) | Function | 4 | – | – | – | – | – |
| Unattended runs: check that the pyRevit agent host answers Revit's failure dialogs like the old add-in | Task | 4 | S (~1 h, ~0.5 M tokens) | – | – | – | – |
| Wall types for every thickness | Function | 4 | – | – | – | – | – |
| **Total built (25)** | | | **22.5 h, 13.0 M** | **6.1 h** | **120** | **38** | **3.6 M** |

### In progress (5)

| Feature | Kind | Value | Estimate | Time | Agents (building / checking / other) | Loops | Tokens |
|---|---|---|---|---|---|---|---|
| F17 Facts from drawings: catalogue of 29 information types from plans, sections, elevations, build-up legends, schedules, site plans into `facts.json` per project (`drawings-and-scans.md`) (in progress) | Function | 5 | L (~6 h, ~4 M tokens) | 1.1 h | 13 (28 min) / 6 (3 min) / 5 (1 min) | 6 | 638 k |
| F18 Review page: a person accepts, corrects or rejects every fact at gate 1, crops of the drawing beside each value | Function | 5 | M (~2.5 h, ~1.5 M tokens) | 1.0 h | 5 (24 min) / 4 (2 min) / – | 4 | 647 k |
| F22 Local LLM helper (`local-llm.md`): text classification, build-up parsing, raster reading; always proposed facts, checked by code (in progress) | Function | 3 | M (~2.5 h, ~1.5 M tokens) | 60 min | 13 (28 min) / 6 (3 min) / 5 (1 min) | 6 | 625 k |
| F24 Agent team phases updated for drawings first (phase 2a, alignment 2c, review at gate 1, drawn vs measured in the check) | Task | 4 | S (~1 h, ~0.5 M tokens) | – | – | – | – |
| Storey 1 model of the public academic building (12.12.2026): 51 of 57 checks; three rooms not enclosed, overlapping walls, zigzag walls probably from furniture, a double-height hall | Gap | 3 | M (~3 h) | – | – | – | – |
| **Total in progress (5)** | | | **14.5 h, 9.0 M** | **3.1 h** | **57** | **16** | **1.9 M** |

### Planned (30)

| Feature | Kind | Value | Estimate | Time | Agents (building / checking / other) | Loops | Tokens |
|---|---|---|---|---|---|---|---|
| Recognition list before modelling (user 25.11., 06.12. and 07.12.2026): what the scan shows by class (`pointcloud/features.py`: `features.json`, plan and front views per class), its score against labelled objects (`pointcloud/labels.py`, `features score`), the user's decisions (`features set`) and the handover (`features apply`: the plan holds what the list holds) | Function | 5 | M (~3 h) | 1.9 h | – | – | 1.4 M |
| The modelling loop (G-13.14, G-13.15; user 07.12.2026): after every build the model against the list (`core/listcheck.py`: every listed element built, of its class and kind; place and size off the list are notes, no distance target), the cause and owner per miss, the runs counted per miss, the user asked after three; the fixes in order (levels and heights, wall place, floors, stairs, openings, rooms; the deviation analysis's failed elements included); never the same build twice (a fingerprint of code, build plan and list, checked by `revit_project.py open`) | Function | 5 | M (~3 h) | 1.3 h | – | – | 411 k |
| Point clouds from Autodesk ReCap (RCP / RCS) (in progress): link into the Revit copy, read the slices with point cloud filters through pyRevit, on into the slice route | Function | 3 | M (~2.5 h, ~1.5 M tokens) | 40 min | 5 (24 min) / 4 (2 min) / – | 4 | 414 k |
| Agent team: first model built in Revit, phase by phase with its gates | Task | 4 | M (~2.5 h, ~1.5 M tokens) | 15 min | 8 (4 min) / 2 (1 min) / 5 (1 min) | 2 | 199 k |
| GitHub sources: licence and security check before any skill or code is taken; pinned and listed (`github-sources.md`) | Task | 3 | S (~1 h, ~0.5 M tokens) | 15 min | 8 (4 min) / 2 (1 min) / 5 (1 min) | 2 | 199 k |
| F25 Deviation analysis: the built model against the scan, per element (signed median, 95 %, LOA share, coverage, verdict pass / fail / not verifiable), missed-element candidates, bias per class, coloured images per storey (`deviation-and-review.md` 1) | Function | 5 | L (~6 h, ~4 M tokens) | 12 min | – | – | 60 k |
| F23 Build-ups (floor, wall, roof) parsed into layers and thicknesses; slab thickness from them; materials and structure (the analysis looks for construction first, user 26.10.2026) | Function | 5 | M (~2.5 h, ~1.5 M tokens) | 10 min | – | – | 208 k |
| Clean-up for showing the project to experts (user 09.12.2026): internal pages (for approval, agent scoreboard, builds, versions) out of the public navigation of the status site; the old copy of the shared draw.io skill next to this repository (moved into a plugin); trial folders of the academic building test; check what still depends on the raster plan route through plan-extract | Task | 3 | S (~1 h) | 3 min | – | – | 15 k |
| F26 Review and correction as one loop: flagged items shown with scan and deviation, a person accepts, moves, changes, deletes or adds, the plan is edited, the stages and checks run again, every decision on the scoreboard (`deviation-and-review.md` 2); planned agent: review man | Function | 5 | L (~6 h, ~4 M tokens) | 1 min | – | – | 6 k |
| F28 Meshing: not in the modelling routes (research 25.10.2026, `deviation-and-review.md` 3); possibly for the viewer and as reference surface of non-planar elements | Task | 2 | S (~1 h, ~0.5 M tokens) | 1 min | – | – | 6 k |
| **PoC, priority 1** (12.12.2026), from the scan to the plant documentation; concept `documentation/PoC Anlagenerkennung und Bauwerksdokumentation.md`. Step 1, test data: one storey of the public academic building (LivingBIM, CC BY 4.0: scan, panoramas with their positions, IFC); classes for the first run: light fitting, air outlet, distribution board, fire hose cabinet (control class); radiators dropped (none seen) | Task | 5 | S (~1 h) | – | – | – | – |
| Analysis page before Revit (part of F26): three cuts of the storey's point cloud (through the slab, wall and door height 0.95-1.15 m, window height 1.45-1.65 m) with tiles to click and the proposed walls as lines only, green / orange / red by where the low cuts show them; per line 'stimmt' or 'keine Wand', missing walls drawn as lines, a comment per tile; the slice route takes the decisions (`--review`) | Function | 5 | M (~2.5 h, ~1.5 M tokens) | – | – | – | – |
| Building services, plant and building parts (HVAC, plumbing, electrical: HLKSE) recognised in the point cloud (user, 12.12.2026): runs after the analysis of the cloud for the modelling, while the modelling runs; says which elements are where and what each probably is (is there a ventilation system, a heating plant), each with its confidence | Function | 5 | L (~6 h, ~4 M tokens) | – | – | – | – |
| Cut into files (user, 12.12.2026): no horizontal cut of the building (balconies, railings and terrain stay, rather too big than too small), 1.5 m above and below each storey; only mirror points seen through glass are removed | Function | 4 | M (~3 h) | – | – | – | – |
| Effort records: Claude Code deletes session records after 30 days, so `tools/effort.py` lost the requests before 25.11.2026 (the page kept its state of 26.10.2026); the tool now keeps a ledger and never writes a page with fewer requests | Task | 3 | S (~1 h, ~0.5 M tokens) | – | – | – | – |
| F19 Drawings aligned to the scan frame per storey (2D fit of wall axes, person confirms) | Function | 5 | M (~2.5 h, ~1.5 M tokens) | – | – | – | – |
| F2 A door and a window family with free size in the blank project (the template) | Function | 4 | S (~1 h, ~0.5 M tokens) | – | – | – | – |
| F20 Drawn facts as priors in modelling: levels, thickness of one-sided walls, slab thickness, opening heights, room names on scan rooms, drawn walls as hypotheses for the slice route | Function | 5 | L (~6 h, ~4 M tokens) | – | – | – | – |
| F21 Checker: drawn vs measured for every accepted fact, unused facts listed | Function | 4 | M (~2.5 h, ~1.5 M tokens) | – | – | – | – |
| Naming of detector finds with a local vision model and keeping furniture only when seen in two panoramas (12.12.2026) | Function | 4 | S (~1 h) | – | – | – | – |
| Plant register: schema `bauwerk.register/1`, checker, first room recorded by hand (12.12.2026) | Function | 5 | M (~3 h) | – | – | – | – |
| PoC step 2, reference: the plant of that storey recorded by hand (the IFC holds almost no building services) | Task | 5 | M (~3 h, mostly the user) | – | – | – | – |
| PoC step 3, recognition, way A: check the licences of the tools, then render views of the coloured cloud (and compare with the real panoramas), find the plant in them (open-vocabulary detector with segmentation) and carry it back into the cloud; trial on 20 views. Way B as fallback: a class per point (3D network) | Function | 5 | L (~10 h) | – | – | – | – |
| PoC step 4, into cloud and model: room per item, placeholder in the model, list (id, class, position, room, confidence, image crop), score against the reference | Function | 5 | L (~8 h) | – | – | – | – |
| PoC step 5, documents: about 40 invented documents (data sheets, service records, warranties, invoices, bad scans, duplicates), import of rooms and plant into the existing document pipeline, assignment with a review list | Function | 5 | L (~20 h) | – | – | – | – |
| PoC step 6: the run, the measurement, images of the result | Task | 4 | S (~2 h) | – | – | – | – |
| Structured building documentation beside the model (user, 12.12.2026): a data structure in text form of systems and plant (example: heating plant in the basement, its room, exactly one), each a container that documents can be attached to; IFC as the possible schema | Function | 5 | L (~6 h, ~4 M tokens) | – | – | – | – |
| Test building with construction drawings that do not come from its scan (design or execution drawings: sections, build-ups, wall types, materials) and a point cloud inside and outside: the plan sets used so far were drawn from the scan's model and cannot verify it (user, 26.10.2026) | Task | 5 | S (~1 h, ~0.5 M tokens) | – | – | – | – |
| Viewing the cloud beside the model without ReCap (not available, user 12.12.2026): to-scale pictures from the cloud (plan cut, wall views) placed in the Revit views, the cloud itself in CloudCompare | Task | 3 | S (~1 h) | – | – | – | – |
| Walls end under the slab above (G-5.2) for every route (`core/merge.cap_walls`, in `combine`): a wall reaching the slab gets the top constraint "up to level" (the level above) with minus the slab as top offset, not a fixed height (user); a wall running into the floor of the next level is cut at its underside and the part above becomes a wall of the next storey unless one stands there; no cut where no floor lies above (double-height rooms) or below an opening's head (25.11.2026: a real IFC building, 2743 walls tied to the level above, 896 capped, 41 split) | Function | 4 | S (~1 h, ~0.5 M tokens) | – | – | – | – |
| **Total planned (30)** | | | **86.5 h, 54.0 M** | **4.8 h** | **39** | **8** | **2.9 M** |

**Shared: still to do estimated 101.0 h, 63.0 M; measured so far 42.0 h and 24.9 M tokens (features and other requests).**

Other requests on Shared (status, documentation, runs, fixes not tied to one feature): 178, 28.0 h, 16.5 M tokens.

## Tasks with agents

| Date | Task | Sub-project | Lead | Agent | Role | Time | Tokens | Cache reads |
|---|---|---|---|---|---|---|---|---|
| 24.10.2026 | Feature round: developers and reviewers | shared | 6 min, 232 k | dev:agents | building | 19 min | 310 k | 10.1 M |
|  |  |  |  | dev:inputs | building | 17 min | 271 k | 9.8 M |
|  |  |  |  | dev:ifc | building | 24 min | 389 k | 21.1 M |
|  |  |  |  | dev:plans | building | 32 min | 481 k | 26.5 M |
|  |  |  |  | dev:checker | building | 11 min | 167 k | 3.9 M |
|  |  |  |  | review:checker | checking | 4 min | 96 k | 1.3 M |
|  |  |  |  | review:inputs | checking | 4 min | 77 k | 1.2 M |
|  |  |  |  | review:agents | checking | 4 min | 108 k | 2.0 M |
|  |  |  |  | review:ifc | checking | 3 min | 80 k | 1.0 M |
|  |  |  |  | review:plans | checking | 4 min | 98 k | 1.0 M |
| | | | | **10 agents, 5 loops** | | **2.0 h** | **2.1 M** | **78.0 M** |
| 24.10.2026 | Plans (drawings first, local LLM, GitHub); merge of the feature round; team test | shared | 1.5 h, 584 k | project-manager | input / lead | 1 min | 39 k | 185 k |
|  |  |  |  | point-cloud-man | input / lead | 6 min | 141 k | 2.9 M |
|  |  |  |  | project-manager | input / lead | 1 min | 48 k | 147 k |
|  |  |  |  | structure-man | building | 5 min | 99 k | 1.6 M |
|  |  |  |  | family-man | building | 2 min | 61 k | 1.1 M |
|  |  |  |  | loadbearing-man | building | 4 min | 93 k | 1.7 M |
|  |  |  |  | project-manager | input / lead | 3 min | 80 k | 447 k |
|  |  |  |  | fit-man | building | 2 min | 75 k | 1.2 M |
|  |  |  |  | checker | checking | 3 min | 114 k | 1.4 M |
|  |  |  |  | loadbearing-man | building | 5 min | 85 k | 1.8 M |
|  |  |  |  | structure-man | building | 8 min | 108 k | 2.6 M |
|  |  |  |  | family-man | building | 8 min | 137 k | 3.6 M |
|  |  |  |  | fit-man | building | 6 min | 86 k | 1.8 M |
|  |  |  |  | checker | checking | 3 min | 110 k | 1.3 M |
|  |  |  |  | project-manager | input / lead | 4 min | 126 k | 1.7 M |
| | | | | **15 agents, 2 loops** | | **1.0 h** | **1.4 M** | **23.4 M** |
| 26.10.2026 | Parallel developments: columns, stairs, facts from drawings, review page, local LLM; point cloud of a house through Revit | shared | 1.3 h, 272 k | dev:columns | building | 41 min | 600 k | 31.5 M |
|  |  |  |  | dev:stairs | building | 55 min | 516 k | 30.4 M |
|  |  |  |  | dev:facts | building | 25 min | 408 k | 18.4 M |
|  |  |  |  | dev:review | building | 13 min | 149 k | 3.5 M |
|  |  |  |  | dev:llm | building | 8 min | 139 k | 2.1 M |
|  |  |  |  | review:llm | checking | 4 min | 85 k | 519 k |
|  |  |  |  | review:review | checking | 4 min | 62 k | 790 k |
|  |  |  |  | review:facts | checking | 4 min | 139 k | 1.8 M |
|  |  |  |  | review:columns | checking | 3 min | 118 k | 1.3 M |
| | | | | **9 agents, 4 loops** | | **2.6 h** | **2.2 M** | **90.4 M** |
| 28.11.2026 | Build of a sample storey with the agent team, fix round and closing | pointcloud | 1.3 h, 483 k | point-cloud-man | input / lead | 14 min | 198 k | 4.4 M |
|  |  |  |  | structure-man | building | 1 min | 39 k | 277 k |
|  |  |  |  | loadbearing-man | building | 4 min | 58 k | 681 k |
|  |  |  |  | fit-man | building | 6 min | 79 k | 1.5 M |
|  |  |  |  | checker | checking | 5 min | 113 k | 1.3 M |
|  |  |  |  | project-manager | input / lead | 4 min | 109 k | 1.5 M |
|  |  |  |  | point-cloud-man | input / lead | 7 min | 94 k | 972 k |
|  |  |  |  | structure-man | building | 12 min | 93 k | 2.0 M |
|  |  |  |  | family-man | building | 22 min | 139 k | 1.8 M |
|  |  |  |  | loadbearing-man | building | 5 min | 90 k | 1.2 M |
|  |  |  |  | project-manager | input / lead | 3 min | 95 k | 912 k |
|  |  |  |  | fit-man | building | 7 min | 85 k | 1.3 M |
|  |  |  |  | checker | checking | 5 min | 111 k | 1.7 M |
|  |  |  |  | project-manager | input / lead | 2 min | 68 k | 439 k |
|  |  |  |  | fit-man | building | 2 min | 57 k | 362 k |
|  |  |  |  | point-cloud-man | input / lead | 9 min | 161 k | 2.2 M |
|  |  |  |  | family-man | building | 5 min | 57 k | 644 k |
|  |  |  |  | loadbearing-man | building | 6 min | 76 k | 1.1 M |
|  |  |  |  | checker | checking | 4 min | 98 k | 1.1 M |
|  |  |  |  | project-manager | input / lead | 4 min | 133 k | 1.9 M |
|  |  |  |  | point-cloud-man | input / lead | 4 min | 84 k | 995 k |
|  |  |  |  | structure-man | building | 6 min | 64 k | 700 k |
|  |  |  |  | family-man | building | 4 min | 65 k | 966 k |
|  |  |  |  | loadbearing-man | building | 7 min | 101 k | 1.7 M |
|  |  |  |  | project-manager | input / lead | 2 min | 76 k | 657 k |
| | | | | **25 agents, 3 loops** | | **2.5 h** | **2.3 M** | **32.2 M** |
| 04.12.2026 | Sample storey built in Revit with 0.10.0 and checked; research on 360 degree photos started | pointcloud | 22 min, 241 k | Research 360 photo registration | other | 4 min | 122 k | 430 k |
|  |  |  |  | Research materials colours to BIM | other | 4 min | 136 k | 474 k |
|  |  |  |  | Research geometry semantics from panoramas | other | 6 min | 147 k | 461 k |
|  |  |  |  | Research 360 documentation viewers | other | 5 min | 124 k | 424 k |
|  |  |  |  | Write final report | other | 3 min | 141 k | 359 k |
|  |  |  |  | NavVis sample data access | other | 0 min | 11 k | 4 k |
|  |  |  |  | Read Rohbau3D-Semantics paper | other | 0 min | 28 k | 28 k |
|  |  |  |  | Find indoor scan datasets with BIM | other | 2 min | 74 k | 551 k |
|  |  |  |  | Read auxalia projectbox MCP page | other | 0 min | 30 k | 18 k |
|  |  |  |  | Build modelling loop listcheck | other | 16 min | 187 k | 4.0 M |
|  |  |  |  | Build deviation analysis F25 | other | 15 min | 205 k | 4.1 M |
|  |  |  |  | Scan drawio skill and draw flow | other | 7 min | 144 k | 2.6 M |
|  |  |  |  | Slanted walls, default thickness, closed rooms | other | 1.1 h | 1.1 M | 29.3 M |
|  |  |  |  | Map point cloud recognition chain | other | 2 min | 100 k | 1.1 M |
| | | | | **14 agents, 0 loops** | | **2.2 h** | **2.6 M** | **43.9 M** |
| 05.12.2026 | Marked rooms of the large real storey fixed | pointcloud | 2.0 h, 953 k | point-cloud-man | input / lead | 6 min | 125 k | 1.6 M |
|  |  |  |  | structure-man | building | 9 min | 82 k | 1.3 M |
|  |  |  |  | family-man | building | 6 min | 92 k | 1.4 M |
|  |  |  |  | loadbearing-man | building | 7 min | 109 k | 1.3 M |
|  |  |  |  | project-manager | input / lead | 2 min | 103 k | 669 k |
|  |  |  |  | fit-man | building | 5 min | 82 k | 1.1 M |
|  |  |  |  | checker | checking | 6 min | 136 k | 2.2 M |
|  |  |  |  | point-cloud-man | input / lead | 9 min | 214 k | 4.2 M |
|  |  |  |  | project-manager | input / lead | 2 min | 69 k | 437 k |
|  |  |  |  | point-cloud-man | input / lead | 17 min | 268 k | 5.5 M |
|  |  |  |  | loadbearing-man | building | 3 min | 33 k | 215 k |
|  |  |  |  | fit-man | building | 3 min | 41 k | 246 k |
|  |  |  |  | checker | checking | 3 min | 110 k | 1.5 M |
|  |  |  |  | project-manager | input / lead | 3 min | 151 k | 1.6 M |
|  |  |  |  | project-manager | input / lead | 2 min | 96 k | 697 k |
|  |  |  |  | point-cloud-man | input / lead | 19 min | 303 k | 8.2 M |
|  |  |  |  | project-manager | input / lead | 2 min | 100 k | 526 k |
| | | | | **17 agents, 2 loops** | | **1.7 h** | **2.1 M** | **32.8 M** |
| 12.12.2026 | Research: structured building documentation | shared | 4 min, 41 k | Research IFC for asset documentation | other | 4 min | 203 k | 1.2 M |
|  |  |  |  | Research FM handover standards | other | 3 min | 159 k | 1.7 M |
|  |  |  |  | Research ontologies and data models | other | 2 min | 77 k | 374 k |
|  |  |  |  | Research open source FM tools | other | 2 min | 76 k | 479 k |
|  |  |  |  | Write final report | other | 2 min | 104 k | 461 k |
| | | | | **5 agents, 0 loops** | | **13 min** | **618 k** | **4.3 M** |
