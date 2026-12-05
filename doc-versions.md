# Versions of the setup

A model is built with a **setup**: the scan2revit version (`scan2revit/pyproject.toml`), the git commit, the Revit
version, pyRevit, and the template project. The setup's id is `<version>-<commit>` (with `+dev` when changed
files were not committed), and it is part of every model's file name: `<project>_v<setup>_<info>.rvt`. When the
setup gets better, a project is built again and gets a new file next to the old one; the Builds page lists every
build with its setup.

Rules: the version goes up when what a build produces changes (a new element kind, a new route, a changed
modelling rule: minor, 0.x); fixes keep the version and are told apart by the commit. Every version gets a row
here when it is set, with what changed for the models.

| Version | Date | Commit | What changed for the models |
|---|---|---|---|
| 0.10.6 | 05.12.2026 | set with this commit | Facade step (user 05.12.2026: no facade, a bad slab): every stretch of the facade outline from the exterior scan of 1 m or more with no wall along it gets a facade wall behind it (thickness: median of the measured facade walls; `qa.facade.walls_added`), the ring is closed again; floor outlines lose their small steps (under 0.35 m: corners, jogs, raster staircases along a chamfer become one edge, G-6.4); stair landings are no longer edged by the facade. Large real storey: facade edge without wall 49 -> 4 m, slab outline 276 -> 26 vertices |
| 0.10.5 | 05.12.2026 | set with this commit | Slice route: a shaft hole is cut only where it is a shaft (G-6.2, user 05.12.2026: slab openings in the middle of rooms are wrong): not more than half of it in the rooms the scan saw (beds hide the floor on every storey of the large real building at the same place), at least 40 % of its sides on walls, no wall running through it; the slab above the storey is judged by the storey's walls and rooms; the holes left out are listed with the reason in `qa.shafts_not_cut`; the check has a row "G-6.2 no shaft in the middle of a room". Large real storey: 7 shafts -> 2 per floor |
| 0.10.4 | 04.12.2026 | set with this commit | Slice route and facade step: two rooms left in one face get a straight separation line across their open doorway, a room still open a short line across each slit between two wall bodies; only lines that part a room are kept (G-9.2, user's decision: not counted against the 20 lines per storey, never along an outline); the facade step closes the rooms again after it moves walls. Large real storey: rooms closed 49 -> 73 of 92 |
| 0.10.3 | 04.12.2026 | set with this commit | Slice route: an unseen closing cross wall with nothing in the slices along it is a passage: a room separation line, no wall (G-7.8; a first form with a door in it, commit bb03c17, failed in Revit: the wall is too short to hold a door); the plan lists these passages and every wall the slices do not show (`qa.walls_not_seen`) |
| 0.10.2 | 04.12.2026 | set with this commit | Slice route: the analysis page's decisions change the walls before the rooms are closed and found, so the plan's rooms are closed by its walls (G-5.14); the plan states how many rooms close (`qa.rooms_closed`), counted with wall ends joined at corners as Revit does |
| 0.10.1 | 04.12.2026 | 3a33ae2 | Slice route: a box seen on four sides (a shaft standing free) is closed on four sides, on its own faces (G-5.10); a wall closing an unseen facade runs along the building axis in line with the facade wall, never slanted (G-5.12); a line drawn on the analysis page along a scan wall confirms it (G-5.13); a hole with its head under 1.0 m is no window (G-7.7) |
| 0.10.0 | 02.12.2026 | set with this commit | Slice route: closed zones (shafts, cupboards between rooms) with thin walls on their faces and cross walls per cell (G-5.10), glass partitions as curtain walls (G-5.11), doors under a lintel up to 1.8 m wide, doors where the wall stands dropped, openings set on the analysis page (G-7.6) |
| 0.9.0 | 28.11.2026 | set with this commit | Slice route: the user's decisions from the analysis page (`--review`), wall tops by area ceiling (G-5.8), clerestories built (G-7.4), curtains and blinds in front of windows dropped and the window marked doubtful (G-7.5); input report with scan quality (double faces, points outside, mirrors, G-0.4) and the tolerance class (G-0.5); new checks: no generic building elements (G-1.5), elements across levels (G-4.5), the document before every stage (G-13.7), 'not verified' never a pass (G-13.8), warnings as findings (G-13.9), no overlapping floors and columns (G-13.10) |
| 0.8.0 | 26.10.2026 | set with this page | Columns from scans (Revit stage `columns`, rules G-8.3, G-11.7 proposed); stairs from scans with turns and landings (L, U, winders); facts from drawings (`facts.json`) and the review page at gate 1 (the build waits for checked facts); local LLM helper (off by default); RCS point clouds read through Revit; model files named by project, setup and info, the build register. Since 0.7 also: the facade step for external scans (F16), phase Existing and measured / assumed per element (F15), door swings from the IFC (F10), room tags with area and the room fill (G-9.6), rooms closed by separation lines (F3), thin walls in dense scans, Revit dialogs answered, the agent team's scoreboard, rule ids with checks, reference comparison |
| 0.7.0 | 17.10.2026 | a0a1ced | One subpackage per sub-project (pointcloud, ifc, plans, core); open tasks on the status site |
| 0.6.0 | 17.10.2026 | ce9960c | Revit through the pyRevit agent runtime (pyRevit 7); the own MCP fork retired; the agent team on phases as pyRevit stages |
| 0.5.0 | 15.10.2026 | 7cbe41b | plan-extract results to native Revit |
| 0.4.1 | 15.10.2026 | 682dc36 | Unattended Revit test |
| 0.4.0 | 15.10.2026 | 8cc8c01 | Stairs, slab openings, multi-storey plans |
| 0.3.0 | 15.10.2026 | b2a4f8f | Openings in curved walls, door swings, glass and mirror ghosts, 2D plans |
| 0.2.0 | 14.10.2026 | e4c12f7 | Doors, windows, reveals, overrides, align north, curved walls |
| 0.1.0 | 14.10.2026 | ce3e966 | Indoor point cloud to native Revit (walls, floors, levels, rooms) |
