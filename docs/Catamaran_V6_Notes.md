# Catamaran V6

Download **Catamaran_Designer_V6.html**, then open it in desktop Chrome or Edge.  It contains the model, viewer, reference geometry and controls in one file and works offline.  If a chat preview will not open it, save the HTML locally and open that downloaded file.

This is a design iteration for The Last Caretaker, not an installable game mod.  The V5 files are preserved.

## Changes in this iteration

- **Approved orientation restored and verified.**  Bridge to starboard, gyro platform to port.  The export and camera conventions now agree.  Stern-on, bow-on and plan views have explicit orientation checks.
- **Attached stern platforms.**  Both side platforms follow the actual hull taper and overlap its shell by 60 mm.  Supporting beams, knees and attachment plates join the hulls.  The open center berth, perpendicular cross-dock and paired short access stairs remain.  The centered ski restraint sits on a supported aft projection so its plinth clears the cross-dock aisle.
- **More lower-deck space.**  The common lower deck extends forward by 8.8 m.  Its gross rectangular floor area is approximately 382 m², an increase of 100 m².  These are geometric floor areas before equipment and circulation deductions, not a capacity comparison with the stock ship.
- **Two broader windows per hull.**  Each 3.8 × 1.4 m opening is cut through the shell, with a lined reveal, metal frame, glazing and small fasteners.  This is the current window study, not a locked specification.
- **More native geometry.**  The model contains 121 reused component instances, including stock handrails, deck hatches, ventilation pieces, service pipes, console/monitor geometry and roof fittings.  They retain their source scale and UV coordinates.  Many are small connected pieces of larger merged assemblies, not 121 distinct devices.  The roof fittings preserve their original relative arrangement.
- **A clearer bridge entrance and interior.**  The starboard sliding-door representation parks against the blank wall.  Its opening, sill, landing, lighting, fore/aft steps and support knees align.  The bridge is widened locally to 5.4 m so the unscaled native console faces the bow.  Its supporting cabinets and counter wings are extracted from the merged cockpit; the wings and monitor mount are repositioned to fit inside the cabin.
- **Stair A retained and finished.**  One transverse flight connects the common decks, with 21 rises of 170 mm, 20 goings of 300 mm and 1.80 m between handrails.  Stairwell fascia, plate stringers, landings and rail connections give it a more complete construction.
- **Machinery reservations in the approved hulls.**  One diesel engine/tank zone is in the port upper hull interior.  One electric engine/battery zone is in the starboard upper hull interior.  Foundations and approximately 2.3 m inner bypass routes are modeled.  Exact native engine and upgrade envelopes are still needed.
- **A more consistent finish.**  Restrained hull panels, stock-derived paint and deck textures, interior ribs and skirting, guarded lights, platform fascia and structural joints replace several rough transitions.  Materials remain a preview approximation where native assets are absent.
- **Expanded inspection tools.**  Twenty-one camera presets cover the bridge interior, both hull rooms, machinery zones, lower deck, dock connection, underside and direct orientation views.  Native-part provenance and the missing-asset export list are available inside the designer.

## Dimensions and layout

| Item | Current design |
| --- | --- |
| Hull length / beam | 54.0 / 22.6 m |
| Beam including fenders | 22.8 m |
| Main hull-room usable floor width | 4.60 m |
| Main hull-room center headroom | 2.97 m |
| Lower hull-bay usable floor width | 3.20 m |
| Lower hull-bay center headroom | 2.21 m |
| Gyro platform | 15.2 × 12.5 m |
| Clear gap between bridge shell and gyro pad | 1.50 m |
| Lower common-deck gross floor area | 382.47 m² |

The main hull rooms remain mostly open and unassigned.  Their upper shoulders narrow toward the forward end to preserve the hull envelope.  The lower hull bays are retained, but water exclusion, loaded waterline and underwater rendering remain untested.  No underwater windows are fitted yet.

The overall hull envelope has not been enlarged in V6.  A complete stock exterior is still needed before making a reliable whole-vessel size comparison.

## Using the designer

Drag to orbit, right-drag to pan and scroll to zoom.  Camera buttons provide close inspection views.  **Cut at height** exposes the actual model interiors.  **Free look** uses drag-to-aim, WASD to move, Q/E vertically and Shift for speed.  Escape returns to orbit.  Free look has no player collision.

**Stock vessel reference** and **Compare plans** load the available stock geometry on demand at the same metric scale.  The catamaran opens independently; a reference-loading failure does not block it.  The 1.8 m figure is a scale proxy, not a game character.  The ground grid is a datum, not a verified waterline.

**Inspect reused stock parts** lists source geometry and material status.  **Missing asset list** downloads the export queue.  **Show equipment reservations** displays the proposed locations and explains what remains missing.

**Service locations** exposes 14 electrical locators, six diesel locators and a centered stern mooring locator.  Coordinate editing, import, export and undo are available.  Edits change preview locators and exported layout JSON, not the downloadable baseline GLB or the model's static fitting geometry.  All locators are planning aids, not connected game actors.  No petrol ports are included.

## Stock functionality and asset limits

Stock_Function_Parity.csv tracks all 136 serialized actors in the supplied stock level data.  Each appears once in the equipment reservations.  Required systems include bridge controls and phone, PECO/healing/checkpoint services, fabrication/recycling/customization, diesel and electric assemblies, water extraction, fishing net and catch, exhaust/CO2, mooring/anchors, rotor/rudder, doors/ladders/lights and hidden vessel systems.  This inventory does not prove that every inherited Blueprint default or runtime dependency has been discovered.

Only six valid structural GLBs were supplied.  **The actual stock outer hull and most complete equipment assemblies are still absent.**  The reference therefore cannot display a complete stock exterior.  Its 46.63 × 14.75 m structural bounds must not be presented as the full vessel dimensions.

The next priority exports are:

1. `Voyage/Content/AssetSets/Channel37/Large_Boat_Carpe/Large_Boat/Boat_Textures/Hull_Hull_Geo`, plus its materials and textures.  This is the missing visible hull; the hidden LargeBoat collider is not a substitute.
2. `Tower_Glass_Roof_Tower_Geo` and the missing cockpit/tower/console materials.
3. Complete native engine, resource, phone, terminal/healing, water-pump, fishing-net, exhaust and connection assemblies, including their meshes, materials and serialized references.  The supplied CSV export queue provides the known paths and priorities.

Native deck/stair materials are reused where available.  Other native pieces use clearly identified preview substitutes.  New catamaran surfaces use processed samples of supplied stock atlases with new UVs and simplified PBR shading.  Material_Provenance.json records these choices.  This is not native Unreal shader parity.

## Validation

Geometry_QA.json records **360 passing checks** covering construction solids, cavity containment, sampled entrance/stair headroom, real window apertures, hull-to-dock contact, continuous dock walking surfaces, native scale/UVs, supported gyro service positions, orientation, serialized actor coverage and preserved V4/V5 baselines.

Browser_QA.json records **21 rendered camera views**, three orientation projections and interaction checks for offline loading, reservation details, locator editing/undo, free look, concept reference and model download.  Startup_QA.json separately checks deferred reference loading and recovery from an intentionally invalid stock reference.

These checks concern model geometry, data and the browser designer.  They do not certify Unreal collision, full-body navigation, buoyancy, propulsion, aircraft clearance, cable forces, water exclusion or save/load behavior.

## Next implementation milestone

First prove a small custom mesh can load in the game, then build a stationary, visible, boardable and walkable prototype.  Native behavior, moving attachments, player construction, persistence and acquisition follow separate in-game validation.  The coexistence experiment remains useful without blocking the initial walkthrough.

A second persistent boat near the starting area, accessible from an existing save while retaining the stock ship, remains the preferred eventual approach.  It is not proven or implemented here.  Stock-ship replacement and new-game requirements need an explicit later discussion if they become necessary.

Exterior docking access still needs actual dock heights and native connection clearances.  Final gyro rotor clearance, jet-ski restraint physics and the future submersible's envelope also remain open.  No third-party gameplay mod is introduced by this design, and no dependency-based petrol support is planned.

## Rebuilding

The design package includes source scripts, the exact baseline meshes, native component index, six valid structural mesh exports, processed stock texture samples, reference model and concept image.  Large original atlases and installed runtimes are not needed to open the HTML and are not bundled.

With Python 3.12 and Node.js available:

```sh
python -m pip install -r requirements.txt
npm install --prefix runtime
python build_model.py
python build_reference.py
python build_designer.py
python verify_geometry.py
```

For browser checks, install Chromium with `npm exec --prefix runtime -- playwright install chromium`, then run `node check_browser.cjs` and `node check_startup.cjs`.  Alternatively set `CHROMIUM_EXECUTABLE` to an installed Chromium browser.  Linux hosts may also need Playwright's documented system dependencies.

`python package_release.py` creates the release ZIP after matching geometry/browser checks and startup validation pass.  The ZIP contains inputs, sources, data and validation reports.  Browser inspection screenshots are local QA intermediates and are not packaged.

Design coordinates use X from stern to bow, Y positive to starboard and Z up.  GLB uses metres and Y up, with the conversion `(X, Y, Z) → (X, Z, Y)` and reversed triangle winding to preserve visible surface orientation.  The inspector places bow up and starboard right in plan view.
