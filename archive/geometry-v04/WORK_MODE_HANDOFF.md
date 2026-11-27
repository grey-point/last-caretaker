# The Last Caretaker | Modular Catamaran | Work-mode Handoff (v0.4)

## Objective
Convert a visually approved reference concept into a credible, accurately dimensioned, eventually moddable twin-hulled vessel. Keep **large, empty, player-customizable interior rooms and buildable decks**. Do not assign room functions (no built-in bedroom, kitchen, laboratory, workshop, etc.). Preserve the aesthetic of an aged industrial expedition vessel with layered grated catwalks and a compact single-operator cockpit.

## Master visual references
- `references/approved_catamaran.png`: primary approved image. The **ship bows point toward the camera**. Note the dramatically chamfered forward noses, stepped deck level beside the cockpit, substantial hull volume, and integrated pad rather than a bolted-on floating slab.
- `references/bow_detail.png`: detailed sculpt reference for forward bow panels, sloping face, diagonal chines, and tucked-under waterline.
- These reference images take precedence over the rough v0.4 3D mesh when judging final shape language.

## Current v0.4 3D deliverable
- `last_caretaker_catamaran_v04.glb`: 54 x 19.6 m concept model in meters (32 separately named geometry layers, ~23,780 triangles). Import in Blender for inspection.
- `build_v04.py`: **editable procedural source** in Python using trimesh; execute to regenerate GLB and metadata.
- `design_parameters_v04.json`: editable station-by-station **bow nose profile and stern hull drop-off**. These are real geometry inputs, not annotations; rerun generator after editing.
- `render_v04.py`: VTK camera renders; needs VTK and offscreen rendering.
- `viewer_v04.py`: generates self-contained Plotly HTML viewer; the HTML may not render inline in ChatGPT's file preview. Download and open locally, or inspect GLB directly in Blender.
- `catamaran_v04_dimensions.json`: generated metadata, nominal dimensions and geometry layers.
- `renders/`: visual renders showing revised stern, bow, plan, underdeck study.

## Hard geometry conventions
- Global **X**: x=0 stern, x=54 m bow.
- Global **Y**: negative = **PORT** (left looking forward), positive = **STARBOARD** (right looking forward).
- Global **Z**: up (m). Nominal waterline z~=2.4 m (visual approximation, not hydrostatics).
- Overall target length **54.0 m** and overall beam **19.6 m**. Width relative to game's stock boat remains unverified: it was calculated from a provisional stock-beam assumption.
- Each hull has nominal ~5.12 m maximum beam and center y=+-7.15 m.

## PRESERVE the currently approved v0.3 configuration
- Compact bridge as it **currently appears on the generated model**, near y~+6.75 (starboard in these model axes), x~28-38 m. The user's aesthetic approval of the arrangement takes precedence over contradictory historical descriptions. **Do not swap it merely to correct an earlier prose discussion.**
- Gyro pad toward PORT y=-2.65, at x=32.7-47.9 m, ~13.1 m wide. It is on the **forward half** of vessel (x+ bow).
- Skimmer watercraft berth centrally at the STERN, open aft to sea, nominal x=0-11.8 m. The skimmer is towed astern in actual game; avoid blocking that path.
- Empty, flexible interiors, no fixed-purpose room assignments.

## Changes implemented in v0.4
1. **Two-direction bow face (both demi-hulls):** Starting at uppermost nose z=6.48/x=52.03, outer plating slopes *forward* as it descends to a pronounced nose break z=4.65/x=53.92, then slopes *back toward stern* down to near waterline z=2.75/x=52.16, finally retreating to a lower keel segment at z=0.95/x=50.45. The visual result remains approximate and needs surfacing/edge cleanup.
2. **Sloped stern shoulders:** after hull x~11 m, top of each demi-hull falls from z~7.45 toward z~4.45 at aft x=0, while beam narrows near the transom. Controlled by stern station arrays in `design_parameters_v04.json`.
3. **Partial overhang roof:** central upper construction deck extended aft from x=10 to x=5 m, partially covering the water-level berth without completely enclosing it.
4. **Blank underdeck dock landing:** ~7.6 x 8.55 m clear platform at x12.0-19.6, z=3.74; side boarding walks lead aft to watercraft bay; no central floor across the watercraft's water space.
5. **Hull-room access apertures:** inner faces of both hulls have real shell openings at x17-20 m, z3.84-6.55 m, connected via short landing with frames. The whole hull interior is unassigned, with blank 34.6 x 4.26 m nominal floorplate in each hull (subject to 3D verification).
6. **Stairs:** underdeck landing to main deck near x20-25 on port side; geometry is initial blockout, not validated for walkability.
7. **Unchanged:** bridge, forward gyro pad, aft skimmer arrangement, catwalk styling, principal length and beam.

## Remaining priority tasks for Work mode
1. **Silhouette fidelity:** match reference by overlaying top/bow/oblique renders with the approved concept; refine true faceted bow break, shoulders, and transition to keel. Current geometry uses overlapping armor panel surfaces and may self-intersect.
2. **Massing and vertical architecture:** properly model stepped decks, bridge-adjacent stairs, and integrated elevated gyro platform. The existing platform still reads as a slab; support structure does not yet reproduce the approved reference.
3. **Hull topology:** produce closed, non-intersecting, manifold wall meshes suitable for collision and future export; current layered concept trimesh is not watertight or manufacturing/game ready.
4. **Interior usability:** verify full headroom, door openings, collider-safe walkways and turning clearances. Keep blank rooms and flexible construction sockets.
5. **Dock:** physically test approach path of actual game CS-17 Skimmer. Future submersible is speculative; dimensions/clearances are intentionally not treated as verified compatibility.
6. **Scale:** measure stock boat beam and actual boat berth/garage restrictions. Investigate game mods / blueprints / boat actor, buoyancy, and save compatibility before claiming game installation is feasible.
7. **Dimensioner:** build a robust native interactive browser viewer with orbit and explicit variable controls that actually regenerate a canonical underlying geometry; avoid HTML source-code previews in ChatGPT. Prefer a proper Work-hosted editor or Blender source workflow rather than claiming an attachment will render inline.
8. **Exterior character:** muted industrial coating, modular panels, subtle repairs, corrosion, grating, workable railings. Add detail only after geometry approved.

## Known blockers / caveats
- This is **not a game mod**. There are no UE assets, Blueprint changes, scripted boat systems, navmesh, collision assets or buoyancy integration.
- Reverse-slope bow geometry is an initial visual approximation; prominent panels still conflict and appear folded at some angles.
- Aft roof, stairs, and inner-room openings may intersect other mesh layers. Requires CAD-style cleanup, dimension audits and player navigation checks.
- Some visible static skimmer and gyro proxies are not accurate game assets.
- HTML viewer is an export for local Chrome; ChatGPT preview may display its code. **Never claim chat-native rendering without a verified interactive embed.**

## Suggested acceptance tests for next milestone
- Render port/starboard, bow, stern, top, and cross-section orthographic views with fixed axes and annotations.
- Verify the bow's **forward-then-reverse profile** is obvious in side elevation and both hulls mirror consistently.
- Verify stern drops from x11 to x0 on each hull, deck extension only roofs x5..10, and direct open-water entry remains.
- Walkthrough test: unassigned port-room -> framed opening -> common underdeck landing -> port/starboard boarding gallery -> skimmer, and alternate route to main deck.
- Verify bridge and gyro pad keep their user-approved positions and do not intersect.
- Quantify genuinely buildable floor area (not just empty polygon bounds).

## Build instructions
From the folder containing `build_v04.py` and `design_parameters_v04.json`:

```bash
python -m pip install trimesh numpy
python build_v04.py
# Optional:
python -m pip install vtk plotly
python render_v04.py
python viewer_v04.py
```

Do not overwrite earlier versions until the user approves the new silhouette. Keep the original concept image available alongside every design iteration.
