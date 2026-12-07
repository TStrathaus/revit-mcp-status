# Rules and setup for approval

State 26.10.2026. What changed in the modelling rules and in the setup, for the user to approve, change or
reject. Approved items lose their "proposed" mark in the guideline (`scan2revit/skills/modeling/SKILL.md`);
rejected ones are taken out, with the reason in `documentation/decisions.md`.

## 1. Modelling rules

| Rule | State | What it says | Why |
|---|---|---|---|
| G-0.2 addition | **set by the user** 26.10.2026 | The analysis of drawings and documents looks first for the construction: materials, structure, thicknesses and layers of slabs and walls. | Asked by the user. |
| G-0.3 Independent sources | proposed | Sources derived from each other are one source: drawings or models made from the scan are information (names, units), never a check of the scan. Every source says where it comes from (design, construction, survey, derived from the scan). | The test house's plan set was drawn from the model of its point cloud: it cannot verify the scan. |
| G-9.2 Room separation lines | **set by the user** 26.10.2026; wording to confirm | Walls with their doors and openings bound a room. A separation line only (1) where a room does not close otherwise: one short line across the gap (passage, wide opening, a wall piece the scan did not see); (2) where the input divides a space without a wall (a foyer drawn as "Entrance" and "Foyer"). Never along whole room outlines, never where a wall stands, never more lines than it takes. A room that still does not close is listed for the person. | The rule of 25.10.2026 drew a line along every room edge outside a wall: 1240 lines on a four-storey house, most of them useless. The code still follows the old rule: it is rebuilt to the new one once the rule is confirmed. |
| G-6.5 Slab inside the building | proposed | A slab never reaches beyond the building. A scan holding inside and outside together is split by the exterior walls; the outside points are used as the external scan (G-6.3: outline at the facade). Floor points outside the exterior walls (terrace, terrain) are not slab; a balcony or terrace slab is its own element and is listed. | The house build's slabs ran out over terrace and garden in ragged shapes. |
| G-8.3 Columns | **set by the user** 06.12.2026 | Free-standing columns found in the scan become column elements (structural families first, else architectural) of their shape, rectangular or round, at their place and rotation, from their level to the storey height; a column's faces are not also walls. | Columns from scans are built now (F8); the checks use this rule. |
| G-11.7 Column type names | proposed | `scan2revit column <w> x <d> mm`, `scan2revit column round <d> mm`, to 10 mm. | Same naming as walls and floors. |
| G-5.8 Wall tops by area | **set by the user** 28.11.2026 (gate 1, CRAS Labs) | With no storey above scanned, a wall reaches the ceiling measured beside it, snapped to the storey's area ceilings; ceilings 0.25 m or more below are suspended: reported, not built. | CRAS Labs has two ceilings, 2.69 m east and 2.83 m west, and a suspended one at 2.18 m. |
| G-5.9 Thin measured wall | **set by the user** 28.11.2026 (gate 1) | A wall measured from both faces keeps its thickness, even when thin; no assumed facade behind it. | The east facade of CRAS Labs measures 58 mm. |
| G-7.4 Clerestories | **set by the user** 28.11.2026 (gate 1) | Openings from the wall elevation with measured sill and head are built as windows of their size, narrow ones included. | 14 narrow openings high in two facade walls of CRAS Labs. |
| G-13.6 Families flagged at gate 1 | **set by the user** 28.11.2026 | The analysis before Revit lists the component families the template lacks; the user decides at gate 1. | The missing column family showed only in the build. |
| G-0.4 Scan quality first | **set by the user** 28.11.2026 (research) | Registration errors (double faces 1-3 cm), ghost points, coverage per room ("not verifiable") checked before modelling. | Valero et al. 2022 (CC BY 4.0), rules 3, 5, 9, 10. |
| G-0.5 Tolerance at gate 1 | **set by the user** 28.11.2026 (research) | LOA class or 60/30/15 mm agreed and recorded; the scan compared with it; default LOA20. | USIBD LOA, Bonduel 2017, ISPRS 2019, Tandem guidance. |
| G-1.5 / G-1.6 Categories, doors as one | **set by the user** 28.11.2026 (research) | No Generic Model or DirectShape for building elements; a door or window is one element. | Autodesk Tandem guidance. |
| G-2.4 Deviation per element | **set by the user** 28.11.2026 (research) | After F25: parameter `scan2revit deviation` per element. | Bonduel 2017. |
| G-4.5 Elements across levels | **set by the user** 28.11.2026 (research) | Base on the lower level, top tied to the upper one, listed once. | Autodesk Tandem guidance. |
| G-7.5 Curtains are not walls | **set by the user** 28.11.2026 (research) | A surface just inside a window is dropped; the window reported as doubtful. | Valero 2022, rule 4. |
| G-10.3 Control points | **set by the user** 28.11.2026 (research) | Control points and the national frame recorded; survey point set from them. | Autodesk Tandem guidance. |
| G-13.7 to G-13.11 Working in Revit | **set by the user** 28.11.2026 (research) | Document checked before every stage; "not verified" never a pass; warnings are findings; no overlaps of walls, floors, columns; the delivery list. | rvt-mcp (Apache-2.0), Autodesk Revit MCP docs, Tandem guidance. |
| G-11.8 Model file name | proposed | `<project>_v<setup>_<info>.rvt`, e.g. `house_v0.8.0-9459e42_scan-only.rvt`. | Asked by the user: project, version and short info in the file name. |
| G-13.5 Build register | proposed | Every build is recorded with its setup (Builds page). A later setup never overwrites a build: a rebuild gets a new file next to the old one; test models are kept the same way. | Asked by the user: builds listed with the setup version they were built with. |
| G-5.12 addition, measured facade thickness | **set by the user** 05.12.2026 (gate 1, office scan, general rule) | An unseen facade wall takes the median thickness of the facade walls measured on the same building, else 0.30 m, assumed. | West facade of the office scan was built from pieces 78-119 mm thick. |
| G-8.1 Stairs built (proposal 1 of the office scan) | proposed; **project only** set by the user 05.12.2026 | Stairs found in the scan are built as Revit stairs (`slice2d --build-stairs`): runs at their measured place, a stair going down from a level one storey below; the stairwell is the runs' footprint in the top level's floor; Revit stair railings on open sides. Where runs cannot be measured: stairwell and landings (G-8.1 today). | User rule "everything the point cloud shows is modelled"; G-8.1 says stairs are not built. |
| G-4.6 Cut clouds (proposals 4 and 5) | proposed; storey height 3.145 m set by the user for the office scan | A cloud with no ceiling layer (under 20 % of the open floor cells at its top) is cut: its top is no ceiling or level; the storey height is taken from a measured storey or asked, flagged assumed (`--storey-height`). | Office scan cut 2.54 m above the floor; the quick runs took the cut as the ceiling. |
| G-7.5 addition, blinds in bays (proposal 6) | proposed | A thin surface (under 0.16 m) with both faces seen, on the outline, in a facade bay is a blind or curtain: no wall; a window is set in the bay, sill and head assumed unless measured. | 20 facade bays with blinds gave 0 windows and five 'walls' of 50-155 mm. |
| G-8.1 / G-6.2 Stairwell of a stair down (proposal 9) | proposed | A stair going down cuts its stairwell, the footprint of its runs, into the storey's own floor; it ends at the first riser of a stair going up from that floor. | The stairwell was a 40 m2 box around the stair hall. |
| G-8.3 addition: columns outside the facade | **set by the user** 06.12.2026 | Columns outside the facade come from the exterior scan: plan cells (5 cm) seen in 80 % of the 0.20 m layers between 0.30 and 2.30 m above the floor and in the top one, clear of the walls (0.12 m) and of the floor outline (0.25 m), 0.15 to 1.2 m across. A circle fitting their outer half (rms 35 mm, 90 degrees of arc) makes a round column; else a rectangle whose faces fit (rms 30 mm). Three or more equal round columns in a line, evenly spaced, are a row: it continues at its step where 60 degrees of a ring are seen (the facade hides the rest). Base on the storey's level, top at the storey height. A column half or more inside a facade wall is the wall's (an engaged column), listed, not built again. | Large real storey: the 8 round columns (d 0.8 m) of the south balcony found, the two end ones by the row and held by the facade's corner walls; the facade's corners, steps and a pole on a balcony are not taken. The balcony floor lies 0.30 m below the storey floor: the columns start at the level (open). |
| G-13.12 Element inventory | **set by the user** 06.12.2026 | What the analysis found is written to the project folder by class with count and place (`inventory.md`, `inventory.json`) before the build; the builders build it, the check finds every item in the model (columns, doors, windows at their place; balconies as floors at theirs; railings, stairs, slab openings, rooms by count) and names a missing one with its place and builder. | So that elements found in the scan cannot get lost between the analysis and the model, and the completeness check has a list to work through. |
| G-6.6 addition: balcony floor height, parapets, balcony rooms | **set by the user** 06.12.2026 | The balcony's floor at its measured height, columns start on it; the balustrade analysed and built as a solid parapet (straight or curved, measured top); a railing only where no parapet is; every balcony a room. | User: the railings hung in the air, the balcony floor lies lower, columns must start on it. |
| G-5.15 Skewed straight walls | **set by the user** 06.12.2026 | A wall seen as one straight face a few degrees (0.3 to 4) off the building axes is one wall at its measured angle; the axis-parallel pieces the slices cut it into, each on its own offset, are joined on the fitted line with the median thickness. | Office scan, south facade: 9 pieces, 1.9 degrees off the axes, steps of 2 to 18 cm between them. |
| G-10.4 IFC reference: unit and frame at intake | **set by the user** 07.12.2026 | An IFC reference states its length unit and its frame at intake; a site at the authoring tool's default location counts as not georeferenced and is compared only after a fit to the scan, flagged "aligned by fit, no control points". | Academic building test (public dataset): the IFC is in feet and sits at Revit's default site, the scan in a local frame. |

## 2. Setup

| Item | State | What it is |
|---|---|---|
| Setup version | **0.8.0** set 26.10.2026 | scan2revit version (`pyproject.toml`) plus the git commit; `+dev` when tracked files were changed and not committed. Minor version up when what a build produces changes (new element kind, new route, changed rule); fixes keep the version and differ by the commit. History on the Versions page. |
| Model file names | built | `revit_project.py open --info "scan only" [--inputs ...] [--rebuild]` names the model by G-11.8; the e2e runner names its test models `<example>_v<setup>_e2e.rvt`. Projects from before keep `model.rvt`. |
| Build register | built | `scan2revit/data/builds.json` (on this machine, git-ignored: it names real projects); `py -m scan2revit.core.builds list`; the Builds page is rendered from it on every publish, real projects private. |
| Test models kept | built | The e2e runner saves every built model through Revit's Save button next to its report (`--no-keep-models` to skip). |
| Revit dialogs | built | Revit's Save is found on Revit's main window (not a hidden helper window) and pressed without the mouse; a minimized Revit is restored first. |
| pyRevit agent policy | **auto** (set 26.10.2026 at the user's request) | No "allow changes from pyRevit" prompt in Revit. Stages delete only their own elements (G-13.1). |
| Template | `revit_test/blank.rvt` | The blank project every build copies; its file hash is in each build's record. It has **no column family**: decision below. |
| Revit, pyRevit | Revit 2025, pyRevit 7 | Recorded per build. |

## 3. Open decisions

| Decision | Options | Proposal |
|---|---|---|
| Test building with independent construction drawings and a point cloud | (a) download Schependomlaan (about 3 GB: design model ArchiCAD / IFC, point clouds, drone); (b) a building of the user's with execution drawings and a scan; (c) both | (c): (a) now for development, (b) when available |
| Column family for the columns stage | (a) the user loads a rectangular and a round column family into `blank.rvt`; (b) the stage makes its own simple family from Revit's family template | (a) now, (b) later |
| Separation lines in the scan route | rebuild the slice route's room closing to G-9.2 (gap lines only) before the next build | after G-9.2 is confirmed |
| Slab outline from one combined cloud | build the inside / outside split (G-6.5) and run the facade step on it | after G-6.5 is approved |

## 4. Questionable results (open tasks, kind "Questionable")

Slab outlines over terrace and garden; 1240 separation lines; 11 openings on four storeys of a house; columns in a
house not verified; storey heights from scan and sections differ by 10-17 cm on two storeys; plan images not
cropped to the building. Details and next steps: Open items page.
