# Catamaran V5

Open **output/Catamaran_Designer_V5.html** in Chrome or Edge.  It is self-contained and works offline.  No installation is required to review the model.

This is the revised design model for The Last Caretaker.  It is not an installable game mod.  V4 remains unchanged.

## What changed

- Stair option A is built: one transverse flight, 21 rises of 170 mm, 20 goings of 300 mm, and 1.80 m between handrails.  The existing two lower-deck-to-dock stair positions are retained.
- Both hulls have open, unassigned main rooms with 4.60 m usable floor width and 2.97 m center headroom.  Upper shoulders narrow toward the forward end to remain inside the existing hull.  Entries are level with the lower common deck.
- Both hulls also have empty lower bays, 3.20 m usable floor width and 2.21 m center headroom, reached by internal stairs.  No underwater portholes are fitted yet.
- Three smaller, regularly spaced window openings replace the four large windows on each hull.  Frames, glazing and room openings are actual geometry.
- The hull crown no longer protrudes through the upper walking deck.  The common deck and hull-top walks meet without duplicate coplanar surfaces across their main spans.
- The stern has an open mouth, two side fingers and a perpendicular cross-dock.  A primary mooring location sits on the centerline.  The fittings are visual designs; their native mooring forces have not been tested.
- The bridge is hollow and has a starboard doorway, open sliding-door representation, landing and short fore/aft access flights.  The console, monitor and monitor arms reuse supplied native mesh sections at original scale, with a neutral material where their material exports are missing.
- The gyro platform has a thinner deck edge, supports, landing markings, four tie-down locations and two proposed electrical locations.  Its bridge-side route is 1.50 m wide before attached details.  Aircraft and rotor clearance still need the actual vehicle model and runtime checks.
- The finish uses stock texture samples, new UVs, light painted hulls, dark working surfaces, green common decks, yellow rails, inspection covers, panel joints, fenders and lighting details.  The precise texture sources and alterations are recorded in Material_Provenance.json.
- The designer contains the six supplied stock structural meshes at the same metric scale.  Their combined span is 46.63 × 14.75 m.  This partial reference does not establish the full ship's length or its waterline.

## Using the designer

Drag to orbit, right-drag to pan and scroll to zoom.  Use the camera presets for the stair, bridge, interiors and stern.  **Compare plans** fits both vessels at the same scale.  **Cut at height** exposes the rooms without substituting simplified geometry.

**Free look** uses drag-to-aim, WASD to move, Q/E for vertical movement and Shift for speed.  Escape returns to orbit.  This is a camera tool without player collision.

The 1.8 m figure is a scale proxy, not an extracted game character.  Neither vessel's waterline has been established.  The ground grid is a datum, not water.

**Stock functionality** opens the proposed shared equipment zones.  All 136 serialized stock level actors have a register entry in Stock_Function_Parity.csv.  The spaces reserved for devices are schematic because the full device meshes and their clearance envelopes are not available.  The register also tracks hidden behavior and dependencies, including room volumes, water exclusion, buoyancy-related requirements, audio, switches and displays.  Serialized level actors do not expose every inherited Blueprint default or runtime dependency.

**Service locations** shows 14 electrical and six diesel locators plus the centered stern mooring.  Select a locator, edit its coordinates, then export the layout JSON.  Import and undo are available.  These edits affect preview locators and layout JSON; the downloadable GLB remains the reviewed V5 baseline.  No petrol ports are included.

## Validation

Geometry_QA.json records 68 passing geometry/data checks: structural solids, cavity containment, entrance and stair headroom samples, valid vertices and UVs, index bounds, native port counts, actor inventory coverage and preservation of the previous V4 file.  These are checks against the construction solids, not a substitute for Unreal collision or full-body navigation tests.

Browser_QA.json records rendering and interaction checks in headless Chromium.  The nine camera views are saved in output/views.  The browser checks cover offline loading, reservation details, locator editing and undo, free-look movement, the concept dialog and GLB download.

## Remaining work before an in-game implementation

1. Obtain the missing native materials and complete device meshes.  Refine stock-style materials using their actual parent shaders, correct channels and native texture conventions.  The new hull paint is a value-adjusted stock atlas sample, not the original red stock-hull material.
2. Validate equipment footprints and native ownership/attachment contracts.  Electrical and diesel ports must belong to their native resource modules.  Mooring plates alone do not create working cable connections.
3. Build and test collision, buoyancy, propulsion, water exclusion, doors, ladders, room audio and saving/loading.  Confirm a loaded waterline and the usability of the lower bays before adding underwater windows.
4. Check gyro rotor/tie-down clearance, jet-ski restraint forces and the future submersible's actual envelope.
5. Resolve exterior side docking access against real dock heights.  The current upper side routes and bridge entrance are modeled; deployable shore access and lower side catwalks remain a docking design task.
6. Discuss acquisition and deployment in depth.  Coexistence with the stock ship remains preferred.  No stock-ship replacement, spawn mechanism or starting-facility alteration has been implemented.

No third-party gameplay mod is required by this design.  Native petrol support will only be reconsidered if it can be self-contained.  The development libraries below are modeling/viewer tools, not game mod dependencies.

## Rebuilding

The package contains the exact input hull, processed stock texture samples, the native cockpit mesh export and the measured stock reference.  The assembled stock reference is supplied as an input so the much larger original atlases are not required for a rebuild.  Its material gaps remain documented in Stock_Reference.json.

The build scripts were tested on Linux with Python 3.12 and Node.js.  The resulting HTML runs in desktop Chrome or Edge on Windows as well.

```sh
python -m pip install -r requirements.txt
npm install --prefix runtime
python build_model.py
python build_reference.py
python build_designer.py
python verify_geometry.py
```

To repeat the browser checks, install Playwright's Chromium using `npx --prefix runtime playwright install chromium`, then run `node check_browser.cjs`.  An existing Chromium executable can be selected with the `CHROMIUM_EXECUTABLE` environment variable.

GLB outputs use standard glTF Y-up coordinates and metres.  Design JSON and Python construction coordinates use X from stern to bow, Y positive to starboard, and Z up.  The conversion is `(X, Z, -Y)`.

The source exports and reference imagery are included as project inputs, with their provenance recorded alongside the model.
