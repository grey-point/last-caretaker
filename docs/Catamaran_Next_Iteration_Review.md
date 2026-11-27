# Catamaran: research assessment and next iteration

25 October 2026.  Planning and inspection only.  The user is exploring the current designer and asked that feedback be incorporated into the next iteration.

The next revision must deliver a substantially more convincing upgrade over the stock ship, built around native game fittings and materials.  The current presentation is not an acceptable final art standard.  Its reversed presentation, incomplete stock reference and detached-looking stern platforms require correction.

**Latest user direction takes precedence over earlier notes.**

| Item | Required next-iteration work | Current state |
| --- | --- | --- |
| Size and capacity | Reopen the 54 m by 22.6 m envelope for assessment.  Compare clear buildable deck area, usable room widths, machinery footprint and overall silhouette against the complete stock vessel.  Consider a material increase in length and beam if needed.  Retain native dimensions for doors, rails, controls and other human-scale fittings. | Review reopened; no replacement dimensions selected or implemented. |
| Bridge and gyro orientation | Restore the approved starboard bridge and port gyro presentation through a consistent design-to-viewer coordinate convention.  Verify stock reference, cameras, labels, geometry, triangle winding and port locations together. | Root cause identified; correction queued. |
| Complete stock reference | Add the missing native outer hull and glazing, assemble their true transforms, and provide a comparison with consistent scale and framing. | Missing exports identified; current 46.63 m by 14.75 m bounds cover only the supplied structural subset.  They are not verified complete-vessel exterior dimensions. |
| Stern dock | Join both side platforms cleanly into the hulls, with continuous walking routes, properly terminated edges and visible structural support.  Preserve the liked lower-deck stair pair, perpendicular crosspiece, centered mooring and open central water berth. | User screenshot confirms unacceptable gaps; correction queued. |
| Native outfitting | Use stock doors, stairs, ladders, railings, radar, lighting, panels, switches, pipework, electrical boxes, service connectors and equipment wherever applicable.  Trace mesh, materials, animation and interaction dependencies for functional equipment. | Asset audit prepared; most individual device meshes are missing. |
| Overall finish | Review every deck, hull, stair, landing and railing junction; consistent thicknesses, panel joints, trim, seals, material scale and weathering.  Concentrate mechanical detail where machinery or services justify it. | Full art review required.  Existing numerical geometry checks do not certify this. |
| Player freedom | Keep hull rooms and primary building areas open and unassigned.  Put necessary fixed native services in shared accessible zones, with repair, cable and upgrade access. | Preserved requirement. |

Native outfitting includes the stern water-processing equipment.  The inspected map identifies `BP_Module_WaterExtractionPump`, including water detection, moving parts, switch and resource interfaces.  Its behavior and mesh assembly must be retained as a connected system.  Include the native fishing net and its mechanism, catch container, engine exhaust pipe and CO2 output module, with clear deployment, collection and exhaust paths.  The same treatment applies to PECO, healing, backup/checkpoint, charging, helm, radar, anchors, engines, horn, fabrication, recycling and customization.  Quest-linked functions need explicit ownership checks when two ships coexist.

For scale assessment, add native equipment and reliable dimension cues to the comparison before choosing the next envelope.  Evaluate uninterrupted working areas and accessible storage/building space after circulation and fixed equipment are deducted.  The target is a clearly substantial upgrade.  A larger outer bounding box alone will not establish useful capacity or resolve narrow rooms.  Dock approach, side access and navigation clearance must be reconsidered with any enlargement.

**What the asset audit actually establishes**

The supplied `TestBoat.json` contains 1,058 serialized objects and 136 non-null level actors.  It explicitly references 37 distinct StaticMesh packages; six of these have geometry-bearing GLB exports in the supplied files.  It also identifies 45 distinct Blueprint template packages.  The attached CSV records exact observed paths and missing exports.  This is a starting inventory, not a complete recursive dependency graph: inherited defaults, construction scripts and runtime children can add further assets or behavior.

The actor records include 14 electric external ports, six fuel-port actors configured as diesel, four male and two female mooring actors, two anchors, one diesel engine and one electric engine.  Five lighting actor records can contain many light components; fifteen switch actor records include child/internal switches.  These counts must not be mistaken for a fixture schedule.

Individual stairs, railings and panel modules may be part of merged meshes.  Inspect sections and topology before deciding what can be reused independently.  Keep original UVs, material assignments and native proportions.  Custom connecting pieces should follow the stock construction language and use verified stock material references.  No additional gameplay mod is accepted as a dependency by this brief.

The highest-priority missing comparison asset is:

```text
Voyage/Content/AssetSets/Channel37/Large_Boat_Carpe/Large_Boat/Boat_Textures/Hull_Hull_Geo
```

Its native package is `/Game/AssetSets/Channel37/Large_Boat_Carpe/Large_Boat/Boat_Textures/Hull_Hull_Geo`, referenced by actor 518 and mesh component 709.  Request geometry and its material dependencies, not JSON alone.  The nearby `Tower_Glass_Roof_Tower_Geo` is also missing.  `SM_LargeBoat_Collider` is a hidden physics asset and does not replace the visual hull.

**Assessment of the other Catamaran conversation**

Reviewed the saved integration dossier, engine memo, 70-case integration test matrix, work-priority notes, expanded research brief and available recent chat context.  A complete verbatim transcript was not available.  Primary author documentation was independently retrieved for the most consequential findings below.

| Finding | Assessment and consequence |
| --- | --- |
| Relocating native equipment is feasible in existing mods. | The Boat Redesigned author documents moved machinery and recovery stations, plus a gyro-pad mounting failure caused by engine relocation and a later fix.  Preserve and inspect the mounting relationships before moving machinery. [1] |
| Ports have real module ownership. | Author research identifies battery-owned electric ports and diesel-container-owned fuel ports, with native external-socket registration.  This agrees with the supplied actor configuration.  A mesh or locator is not a working port; retain owners, configuration and unique identity. [2] |
| Cable endpoint identity matters to saves. | StableGyro research reports load problems after saved endpoints were omitted.  Its mitigation is specific to that implementation.  Test boat mooring consumers and restoration independently before adding or removing endpoints. [3] |
| There is a documented custom mesh pipeline. | The published tool prepares cooked StaticMesh assets and can bind existing stock materials.  It does not automatically cook GLB materials or prove runtime behavior.  Model export can provide default Blueprint mesh assemblies, with explicit omissions.  Confirm the installed build and local toolchain before prescribing software installation. [4][5] |
| Additive content has public precedent. | Hydrofoils adds components and plugin content, and its author reports a wind-turbine dependency.  Hybrid Engines changes cylinder/thrust logic.  Neither author description proves a complete independent catamaran or justifies making those mods dependencies. [6][7] |
| Two boats may be possible. | Official patch notes mention a bug involving cheats affecting multiple boats.  That supports investigation, but does not establish independent save ownership, story systems, maps or a dependency-free acquisition path. [8] |

Keep one native diesel and one native electric engine as the initial technical baseline.  A second pair remains an unapproved possibility, not a requirement inferred from two hulls.  Reserve access for native upgrades, repair and connections; verify the actual cylinder/booster slot geometry before using the research memo's claimed five positions per engine as a design constraint.  Inspect the stock rotor/rudder and their force application against the centered stern berth.  A spatial conflict is a concern to measure, not an established collision in the current preview.

The newer second-vessel dossier is more consistent with the user's preference than the earlier replacement-first recommendation.  The proposed first integration experiment is two unmodified native boats, each with independent modules, control, resource state, construction ownership and persistence.  Then test a small custom moving/buildable surface and simple twin-hull physics.  Acquisition, replacement and installation choices still require the planned discussion before implementation.

The dossier's 70 game-integration scenarios are all marked UNVERIFIED.  They are useful acceptance criteria, not evidence of 70 working features.  No game runtime was available in this review.  Accordingly, second-boat spawning, independent saves, map markers, progression ownership, native dry-room volumes, custom collision/buoyancy, loader-free acquisition and uninstall behavior remain unproven.  Underwater rooms must remain dry while the open stern berth stays wet, and player-built objects must follow the boat through movement and reloads.

**Engineering notes for the next implementation session**

The old inspector contains `proj[0] *= -1` to preserve its nautical presentation.  V5 exports design coordinates as `(X, Z, -Y)` and omitted that presentation adjustment.  Bridge and gyro logical placement is still consistent with the prior layout, but the new display is mirrored relative to the approved view.  Resolve the coordinate convention once across the model, reference and viewer, with an explicit stern-to-bow orientation check.  Preserve the approved component arrangement.

A local startup draft was prepared before the user confirmed the designer opened.  It loads the catamaran before the stock reference, loads comparison on demand, handles reference failures without blocking the catamaran, and reduces embedded reference texture resolution without changing its geometry or scale.  Five startup checks passed.  The draft is included in the handoff as pending source; the published designer has not been replaced during this review.  It does not fix the mirrored presentation, missing outer hull or stern joins.

Existing V5 geometry and browser checks covered numerical and software behavior.  They missed defects the user found during visual inspection.  The next acceptance pass must include close views of every structural junction, native-sized fitting comparisons, completed stock exterior comparison, traversal routes, consistent port/starboard presentation and material fidelity.  Game integration checks remain separate from browser and geometry checks.

**Sources**

1. [Boat Redesigned, author description and change history](https://www.nexusmods.com/thelastcaretaker/mods/144?tab=description)
2. [ihsoft: boat resource socket architecture](https://github.com/ihsoft/TheLastCaretakerMods/blob/master/docs/boat-resource-socket-architecture-knowledge.md)
3. [ihsoft: mooring cable and socket lifecycle](https://github.com/ihsoft/TheLastCaretakerMods/blob/master/docs/mooring-cable-and-socket-knowledge.md)
4. [ihsoft: StaticMesh preparation and inspection](https://github.com/ihsoft/TheLastCaretakerMods/blob/master/tools/static-mesh-assets.md)
5. [ihsoft: model export and representation boundaries](https://github.com/ihsoft/TheLastCaretakerMods/blob/master/tools/model-export.md)
6. [Hydrofoils, author description](https://www.nexusmods.com/thelastcaretaker/mods/232)
7. [Hybrid Engines, author description](https://www.nexusmods.com/thelastcaretaker/mods/233)
8. [Channel37: Update 3.5 public beta patch notes](https://steamcommunity.com/app/1783560/discussions/0/802344445710292221/)

Project evidence: supplied `TestBoat.json`; V5 model source, stock-reference manifest and QA reports; user screenshots `image(20261025-181929).png` and `image(20261025-182637).png`; the saved research documents listed above.  Asset and behavior claims are bounded by their inspected snapshots and require verification against the installed game build.
