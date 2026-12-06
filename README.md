# myHouse

myHouse is a plugin for the [IngeTrazo](https://github.com/ingelibre/ingetrazo)
CAD application that adds architectural modelling tools. You draw walls,
place doors and windows in them, and add roofs, floors, stairs and
foundations; the plugin builds the 3D elements and keeps them editable. Each
element remembers its settings, so you can select it later and change its
size, type, material or position.

This is version 1.6 (`myHouse 1.6` in the application).

## What it can build

| Area | Tools | Guide |
|---|---|---|
| Walls | Walls drawn along an axis (straight or polygonal, any thickness and height), adopting existing boxes as walls, stretching, splitting, corner joints, joining gaps, shaping the top of a wall, temporary dimensions | [Walls](docs/walls.md) |
| | Blind niches in a wall | [Niches](docs/niches.md) |
| | Layer build-ups of walls and slabs, and their section hatches | [Layers](docs/layers.md) |
| Doors and windows | Doors (one or two leaves; swing, sliding, bi-fold and other models) | [Doors](docs/doors.md) |
| | Windows (1 to 8 sashes; casement, sliding, hung, awning, fixed) | [Windows](docs/windows.md) |
| | Two windows meeting at a wall corner | [Corner windows](docs/corner-windows.md) |
| | Windows of any outline, drawn on the wall | [Profile windows](docs/profile-windows.md) |
| | Brise-soleil with vertical or horizontal slats | [Brise-soleil](docs/brise-soleil.md) |
| Roofs | Pitched roofs from an outline, with an automatic solver for ridges, hips and valleys; rafters and ridge lines | [Roofs](docs/roofs.md) |
| | Roofs from a profile drawn in elevation | [Profile roofs](docs/profile-roofs.md) |
| | Holes cut in a roof | [Roof holes](docs/roof-holes.md) |
| | Skylights, dormers, chimney caps, gutters | [Skylights](docs/skylights.md), [Dormers](docs/dormers.md), [Chimney caps](docs/chimney-caps.md), [Gutters](docs/gutters.md) |
| Floors and structure | Floor slabs (found automatically inside a room), with excavations | [Slabs](docs/slabs.md) |
| | Columns, beams, structural grids | [Columns](docs/columns.md), [Beams](docs/beams.md), [Grids](docs/grids.md) |
| | Arches and vaults | [Arches](docs/arches.md), [Vaults](docs/vaults.md) |
| Foundations | Pad footings, inverted beams under walls, raft slabs | [Pad footings](docs/pad-footings.md), [Inverted beams](docs/inverted-beams.md), [Raft slabs](docs/raft-slabs.md) |
| Stairs and ramps | Stairs with flights and landings, spiral stairs, ramps | [Stairs](docs/stairs.md), [Spiral stairs](docs/spiral-stairs.md), [Ramps](docs/ramps.md) |
| Railings and site | Railings (also sloped along stairs), fences, gates, parking spaces | [Railings](docs/railings.md), [Fences](docs/fences.md), [Gates](docs/gates.md), [Parking spaces](docs/parking-spaces.md) |
| Levels and rooms | Building levels and their elevations; rooms with name, area and perimeter; a room legend | [Levels](docs/levels.md), [Rooms](docs/rooms.md) |
| Data and drawings | Schedules (tables of elements), element ID codes and labels, IFC data, reusable types | [Schedules](docs/schedules.md), [ID codes](docs/id-codes.md), [IFC data](docs/ifc-data.md), [Types](docs/types.md) |
| Other tools | Painting faces of elements, scaling a selection to a known measurement | [Brush](docs/brush.md), [Scale by 2 points](docs/scale-by-two-points.md) |

## Requirements

- IngeTrazo, which provides Python and PySide6. The plugin uses IngeTrazo's
  plugin API, which is not stable yet, so a newer IngeTrazo may need a newer
  myHouse.
- [Shapely](https://shapely.readthedocs.io/), for polygon work such as
  polygonal walls, slab and roof outlines, and finding rooms. A few tools
  check for it and do less without it.
- NumPy, used in a few places.

## Installing

1. Copy the whole `myhouse` folder, with all its subfolders (the one containing
   `__init__.py`), into your
   IngeTrazo plugins folder: `~/.local/share/ingetrazo/plugins/` on Linux,
   `%APPDATA%\ingetrazo\plugins\` on Windows. **Extensions ▸ Open plugins
   folder** in IngeTrazo creates and opens it.
2. Restart IngeTrazo.

You should see a **myHouse 1.6** toolbar and a **myHouse 1.6** submenu in the
**Extensions** menu. If one part of the plugin fails to load, the rest still
loads, and the submenu shows an entry marked ⚠ for the part that failed;
click it to see the error. The errors are also written to
`myhouse_errori.log` in the plugin folder.

## Working with the tools

**Toolbar and menu.** Every tool has a button on the myHouse toolbar. Related
tools share a flyout button: Walls, Doors, Windows, Roof, Slab, Stairs,
Railings, Foundations, Levels and Brush, and two whose names are not
translated yet, **Pilastri** (columns and grids) and **Archi e volte**
(arches and vaults). Click the arrow of a flyout to see all its tools. The
**Extensions ▸ myHouse 1.6** menu groups the tools into nine submenus:
**Walls**, **Doors and windows**, **Roof**, **Structure**, **Stairs**, **Exterior**,
**Levels and data**, **Terrain** and **Tools**. **Distance** is under **Tools**. **Units…**,
**Lingua / Language** and **Settings in the sidebar (test)** are at the top level.

**Right-click menu.** The commands that work on existing elements (**Edit
wall…**, **Edit door…**, **Roof settings…**, **Assign to level…** and so on)
are in the drawing's right-click menu. They appear only when an element of
the matching kind is selected.

**Settings panel.** When you start most tools, its settings open in IngeTrazo's
sidebar, in a panel titled **myHouse settings**, with the hint "Set up here,
then click in the drawing to start." Set the values, then click in the
drawing. **Door**, **Window**, **Corner window**, **Skylight**, **Chimney cap**, **Niche**, **Pad footing**, **Dormer**, **Inverted beam**, **Parking space**, **Brise-soleil**, **Gate**, **Beam**, **Profile roof**, **Arch**, **Vault**, **Grid**, **Spiral staircase**, **Railing**, **Fence**, **Ramp**, **Stairs**, **Raft slab**, **Column**, **Floor slab**, **Gutter**, **Window from profile**, **Excavation**, **Roof** and **Walls** are live: with the settings in the sidebar,
the tool is active as soon as you click it, the outline follows the cursor,
each change in the panel updates it at once, and a click places an
element while the tool stays active (for the tools that take two or more clicks, the element is placed by the last click; the railing and the fence are placed by Enter or C, the raft slab and the floor slab by C, Enter, a double click or a right-click; the excavation by C, Enter or a double click; the roof by C or Enter in its last step; the walls by Enter, C, a double click, a right-click or the click that closes an outline (automatic walls by the click inside the area); the gutter by its first click, or by its second click when it has a downpipe; the window from profile by closing its outline) (see [Doors](docs/doors.md) and
[Windows](docs/windows.md)). In any settings form docked in the sidebar, the
mouse wheel changes a number box, list or slider only when it has the
keyboard; otherwise it scrolls the panel. To have settings open as separate
windows instead, clear
**Extensions ▸ myHouse 1.6 ▸ Settings in the sidebar (test)**.

**Editing an element.** With IngeTrazo's **Select** tool, click a myHouse
element once, or select it and press Enter: its settings open in the panel,
and your changes apply to that element. Double-clicking an element, or the
**Edit …** commands in the right-click menu, do the same.

**Repeating a command.** With the **Select** tool and nothing selected,
right-click in empty space to start the last myHouse command again. The
right-click menu also offers **Repeat: <command>**.

**Snapping.** Walls, doors, windows and gates snap to the corners, midpoints
and sides of existing walls as soon as the tool starts, before the first
click. **Distance** (Shift+D) snaps at a distance you type from a wall
corner. See [Walls](docs/walls.md).

**Undo.** Each creation or edit is one step in IngeTrazo's undo history.

**Units.** The model is always in metres. **Extensions ▸ myHouse 1.6 ▸
Units…** chooses how lengths are shown and typed in the myHouse dialogs:
**Follow the document's units**, **Feet and inches** or **Metric**. In feet
and inches, the fields marked "(m)" take a plain number as inches (`96` is
8 feet), two numbers as feet and inches (`7 2` is 7'2"), or a value with its
units (`8'6 1/2"`). The sizes proposed for new elements change to US ones at
the next start of IngeTrazo.

**Language.** **Extensions ▸ myHouse 1.6 ▸ Lingua / Language** sets the
language of the plugin: automatic (the same as IngeTrazo or the system),
Italian, English, German, Spanish, French or Portuguese. Restart IngeTrazo to
apply it. The plugin is written in Italian, and the other languages come
from its translation tables; a few labels are not translated yet.

**HDRI sky for renders.** The plugin hooks into IngeTrazo's Blender render so
that an HDRI image can replace the sky. In this version no command opens its
settings, so it stays off.

## What's new in 1.6

- **Settings stay in the sidebar while you place.** Walls, doors, windows,
  corner windows, profile windows, brise-soleil, niches, roofs, profile roofs,
  dormers, skylights, chimney caps, gutters, floor slabs, columns, beams,
  inverted beams, pad footings, raft slabs, grids, arches, vaults, stairs,
  spiral stairs, ramps, railings, fences, gates, parking spaces and
  excavations no longer open a dialog before each placement. Their settings
  stay in the sidebar, and a change applies to the next element you place.
  Doors and windows show their preview as soon as the tool starts.
- **Menu grouped by function.** The myHouse menu is split into submenus, with
  a new **Terrain** submenu.
- **Snap to the model axes.** Drawing tools snap to the model's axis lines
  even where there is no geometry.
- **Doors with a transom window** above them.
- **Import DXF/DWG**, with a choice of the layers and groups to bring in. A
  failed import is reported.
- **Terrain tools updated:** terrain, excavation, terrace, road and terrain
  from DXF.
- The window, door and corner-window tools show their help box in the 2D view.
- The mouse wheel changes a field in the docked panel only when that field
  has the keyboard, so scrolling the panel no longer changes values.
- Fixed: the visibility toggle (eye icon) in the levels panel.
- Errors the plugin used to hide are now written to the log.
- A user guide for each feature, in `docs/`.
- **Removed:** the Blender (.blend) and FBX importers. They are moving to a
  separate extension.

## What's new in 1.5

- Improved schedules, with new fields computed from mathematical operations.
- Walls can be shaped at different heights along their top.
- Windows with a profile of any shape.
- Automatic beam system.
- Improvements to doors and windows.
- Dormer windows.

## For developers

- The code is one Python package, `myhouse/`, in 14 subfolders:

  | Folder | Holds |
  |---|---|
  | `traduzioni/` | translation lookup (`_lingua`) and the translation tables |
  | `interfaccia/` | docked panel, scrollable forms, shared widgets, 2D overlay drawing, live settings panel |
  | `condivisi/` | shared code: geometry (`_geom`), error log, editor registry, units, model template, wall types and layers, codes, IFC data, 3D snap |
  | `murature/` | walls and the tools that edit them |
  | `aperture/` | doors, windows, corner and profile windows, sunshades |
  | `coperture/` | roofs, roof holes, dormers, skylights, chimney caps, gutters |
  | `strutture/` | floor slabs, columns, grids, beams, footings, arches, vaults |
  | `collegamenti/` | stairs, ramps, spiral stairs |
  | `esterni/` | railings, fences, gates, parking spaces |
  | `suolo/` | terrain, terrain from DXF, excavations, terraces, roads |
  | `livelli/` | levels, rooms, room legend |
  | `documentazione/` | schedules, ID labels, codes, IFC data, types |
  | `importazione/` | DXF import |
  | `strumenti/` | paint brush, two-point scaling, snaps, HDRI, units and language, tool panel |

- A module whose name does not start with `_`, at the top of `myhouse/` or in
  any subfolder, is a feature: the loader in `myhouse/__init__.py` imports it
  and calls its `register(api)`. Modules starting with `_` are shared code.
  Leaf module names must be unique across the folders; a duplicate is reported
  as an error and only the first one loads.
- Shared code goes in the folder it serves: `condivisi/` for geometry and model
  helpers, `interfaccia/` for dialogs and widgets, `traduzioni/` for
  translation. A new feature goes in the subfolder that matches what it builds,
  as a module whose name does not start with `_`.
- Translation tables: `myhouse/traduzioni/_traduzioni_*.py`. Identifiers and
  source strings are Italian.
- Tests run headless against the IngeTrazo source tree, which they look for
  at `../../ingetrazo` or at `INGETRAZO_SRC`:
  ```
  QT_QPA_PLATFORM=offscreen <ingetrazo venv>/bin/pytest tests
  ```
- Lint with `ruff check`; the configuration is in `ruff.toml`.
- Known problems and deferred work are listed in [ISSUES.md](ISSUES.md).

## License

GPL-3.0-or-later, as stated in the header of each source file.
