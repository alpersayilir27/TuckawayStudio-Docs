# Cozy Outpost Kit — Buyer & Integration Guide (UE 5.4 – 5.9)

Thank you for choosing **Cozy Outpost Kit**!  
Built as a single universal **UE 5.4+ package** supporting **Unreal Engine `5.4, 5.5, 5.6, 5.7, 5.8, and 5.9`** (`"EngineAssociation": "5.4"`, `"Plugins": []`), this modular stylized forest outpost kit is **100% original and non-AI** (procedural PBR textures + modular geometry), requires **zero third-party plugins**, and ships game-ready with **310 unique kit meshes** (+ `1` demo clearing terrain = `311` Nanite-enabled StaticMeshes), 4-stage build progressions, resource node states, crafting tiers, `20` multi-hull `UCX` collisions, `18` zero-collision clutter/crop meshes, `120` gameplay/snap sockets across `57` meshes, and 4-season material parameters.

---

## 1. Folder Structure (`/Game/CozyOutpostKit/`)

- `Meshes/Buildings/` — `86` modular log cabin, timber-plaster half-timbered, watchtower, palisade wall/gate, bridge & dock pieces, 4-stage construction/damage variants, scaffolding, porches, fences, doors & hinged shutters
- `Meshes/Interiors/` — `32` stylized cabin interior furniture & decor pieces (beds, tables, benches, cabinets, shelves, counters, chairs, rugs, wall accents & lighting props)
- `Meshes/Crafting/` — `18` tiered crafting & homestead station meshes (`T1`–`T3` workbenches, `T1` basket, `T3` grill & iron chest, smelters, alchemy & workshop stations)
- `Meshes/Props/` — `90` survival, camp, farm, water well & market props (tent + flap, cauldron + stew, barrels + lid, crates + fills, chests + hinged lids, campfire states, tools, lantern, oven, anvil, drying rack, firewood, well, market stall, carts, shrines & rowboat)
- `Meshes/Nature/` — `58` stylized trees (`Pine_S/M/Tall/Falling`, `Tree_Broad_S/M`, birch & oak variants), bushes, berry cluster, ore/stone nodes (full/cracked/rubble/depleted), flint, rocks, cliffs, 3D grass/flowers/ferns/reeds, stumps & dirt paths
- `Meshes/Pickups/` — `26` small resource, harvest & inventory items (`Log`, `Planks`, `Stone`, `Flint`, `Rope`, `Ore`, `Ingot`, `Nails`, `Berry`, `Mushroom`, `Apple`, `Fish_Dried`, plus additional homestead crops, rations & crafting drops)
- `Materials/Master/` — `6` plugin-free Master Materials (`M_Master_Stylized`, `M_Master_Foliage_Stylized`, `M_Master_Emissive`, `M_Master_Glass`, `M_Master_Ghost`, `M_Master_Liquid`) + `Demo/M_Master_Terrain` (`7` total)
- `Materials/Instances/` — `105` Material Instances including `_Winter` & `_Autumn` seasonal variants + `MI_Ghost_Valid` / `MI_Ghost_Invalid` (+ `3` terrain seasonal MIs in `Demo/` = `108` total)
- `Textures/` — `72` procedural tileable PBR maps (`24` sets: `_D` sRGB, `_N` DirectX `-Y`, `_ORM` packed linear AO/Roughness/Metallic)
- `Blueprints/` — `10` ready-to-use Actor Blueprints
- `Maps/` — `6` showcase levels (`L_Demo_Outpost_Day`, `L_Demo_Outpost_Night`, `L_Demo_Outpost_Autumn`, `L_Demo_Outpost_Winter`, `L_Overview`, `L_Showcase_Systems`)
- `Demo/` — Demo clearing terrain (`SM_Demo_Terrain_Clearing`, `M_Master_Terrain` + `3` seasonal MIs)

---

## 2. Modular Grid, Pivots & Collisions

- **Primary Grid:** `200 cm` (`2.0 m`) modular footprint; **100 cm** sub-snaps.
- **Wall Dimensions:** `200 × 26 × 240 cm` (log diameter `~25 cm`, notched corner post `SM_Bld_Corner_Post` conceals wall seams).
- **Floor / Foundation Height:** Stone foundation `42 cm` + plank floor `20 cm`.
- **Roof Pitch:** `39°` sloped cedar shingle modules (`S1_Rafters`, `S2_Half`, `S3_Full`, `S4_Damaged`, `Roof_Corner_In`, `Roof_Corner_Out`, `Roof_Ridge`).
- **Hinged Pivots:**
  - `SM_Bld_Door_Timber`: Pivot at left jamb hinge edge (`x = 0`), swings cleanly `0°–100°`.
  - `SM_Bld_Shutter_L` / `SM_Bld_Shutter_R`: Pivots at outer hinge edges.
  - `SM_Bld_Fence_Gate_Door`: Pivot at left post hinge edge.
  - `SM_Prop_Chest_Wood_Lid` / `SM_Prop_Chest_Iron_Lid`: Pivots at rear hinge edge (`y = 0`).
  - `SM_Prop_Tool_*`: Grip pivot (`Socket_Hand`) for first/third-person character attachment.
- **Multi-Hull UCX Collisions (`20` meshes):** Door walls, window walls, building frames, scaffolding, gate/palisade frames, watchtower frames, rafters, and the walk-in A-frame tent (`SM_Prop_Tent`) use multi-box convex UCX hulls so doorways, windows, watchtowers, and tent interiors remain open for player traversal and projectiles.
- **Zero-Collision Clutter (`18` meshes):** Ground foliage, flowers, ferns, crops, and dirt paths (`SM_Nat_Grass_*`, `SM_Nat_Flowers_*`, `SM_Nat_Fern_A`, `SM_Nat_Path_Dirt_*`, etc.) have collision disabled (`0` primitives) for smooth character movement.

---

## 3. Sockets Reference (`Socket_*` — `120` Sockets Across `57` Meshes)

| Mesh Group | Socket Name(s) | Purpose |
|---|---|---|
| `SM_Bld_Foundation_Stone`, `SM_Bld_Floor_*` | `Socket_Snap_N`, `Socket_Snap_S`, `Socket_Snap_E`, `Socket_Snap_W`, `Socket_Top` | Grid snapping |
| `SM_Bld_Wall_*`, `SM_Bld_Palisade_*` | `Socket_Snap_L`, `Socket_Snap_R`, `Socket_Snap_Top` | Adjacent wall, palisade & roof snapping |
| `SM_Bld_Watchtower_*` | `Socket_Snap_Top`, `Socket_Lantern` | Modular tower stacking & lighting |
| `SM_Bld_Wall_Door`, `SM_Bld_Fence_Gate_Frame`, `Palisade` gate | `Socket_Door` | Hinged door/gate attachment |
| `SM_Bld_Wall_Window` | `Socket_Window`, `Socket_Shutter_L`, `Socket_Shutter_R` | Glass pane & hinged shutters |
| `SM_Bld_Roof_*` | `Socket_Snap_L`, `Socket_Snap_R` | Adjacent roof module snapping |
| `SM_Bld_Chimney_Stone`, `Smelters` | `Socket_Smoke`, `Socket_Fire` | Chimney/smelter smoke & fire VFX anchor |
| `SM_Bld_Porch_Post`, `SM_Bld_Lantern_Post` | `Socket_Lantern` | Hanging lantern anchor |
| `SM_Prop_Campfire_Ring`, `SM_Craft_Grill_T3`, `Brazier` | `Socket_Fire`, `Socket_Pot`, `Socket_Grill` | Fire VFX & cooking pot snap |
| `SM_Craft_Bench_T1/T2/T3`, `SM_Prop_Anvil_Stump`, `AlchemyTable` | `Socket_Item` | Crafting preview / alchemy & tool placement |
| `MarketStall`, `Cabinet`, `SM_Prop_Crate`, `SM_Craft_Basket_T1` | `Socket_Fill`, `Socket_Item` | Drop-in resource & display fills (`SM_Prop_Crate_Fill_*`) |
| `SM_Prop_Chest_*_Base`, `Well` | `Socket_LidHinge`, `Socket_Fill`, `Socket_Bucket` | Hinged lid, loot/fill & well bucket attachment |
| `SM_Prop_Tool_*` | `Socket_Hand` | Character hand grip socket |

---

## 4. 4-Stage Building System & Easy Building System Integration

Main structural pieces (`Floor`, `Wall_Log`, `Roof`) share **identical pivot points and footprints** across all four stages:
1. `*_S1_Frame` / `*_S1_Rafters` (timber framing)
2. `*_S2_Half` (partially built)
3. `*_S3_Full` (completed structure)
4. `*_S4_Damaged` / `*_Damaged` (weathered/breached state for repair gameplay)

**Placement Preview (`M_Master_Ghost`):**  
Assign `MI_Ghost_Valid` (emerald-cyan Fresnel hologram) or `MI_Ghost_Invalid` (red) dynamically to any building mesh or use `BP_BuildPreview_Ghost`.  
In frameworks like **Easy Building System**, simply swap the StaticMesh asset on the building part component across stages (`S1 → S2 → S3 → S4`) without modifying the Actor Transform, and reference the `Socket_Snap_*` sockets for adjacency snapping.

---

## 5. Master Material Parameters (4 Seasons & Gameplay States)

- **`M_Master_Stylized`**
  - `Tint`, `UVTiling`, `NormalStrength`, `RoughnessScale`, `MetallicScale`
  - `MossAmount` (`0..1`) & `MossColor` — World-up (`+Z`) mossy patina
  - `SnowAmount` (`0..1`) — World-up (`+Z`) snow accumulation overlay
  - `CharAmount` (`0..1`) — Burnt/charred wood darkening & roughness boost
- **`M_Master_Foliage_Stylized`**
  - `AutumnAmount` (`0..1`) & `AutumnColor` — Smooth green-to-crimson/orange/gold transition
  - `SnowAmount` (`0..1`) — Bough & leaf snow cap
  - `WindStrength` & `WindSpeed` — Root-anchored WPO wind sway
- **`M_Master_Emissive`**
  - `OnOff` (`0..1`), `EmissiveColor`, `EmissiveStrength`, `FlickerSpeed`, `FlickerAmp`
- **`M_Master_Ghost`**
  - `GhostColor`, `GhostOpacity`, `ScanlineFreq`
- **`M_Master_Liquid`**
  - `LiquidColor`, `Roughness`, `NormalStrength` (animated scrolling surface ripples)

---

## 6. Blueprints Overview (`10` Actor Blueprints)

- **`BP_Campfire`** — Stone ring + normal logs + hidden `Logs_Charred` + embers + flame + tripod + cauldron + stew + warm `PointLight` + empty `FireAudioSlot` (`AudioComponent` ready for your sound cue).
- **`BP_Lantern`** — Hanging stylized iron lantern with warm `PointLight`.
- **`BP_Chest_Wood`** & **`BP_Chest_Iron`** — Base chest + `ChestLid` component pre-aligned to `Socket_LidHinge` for instant open/close animation.
- **`BP_Door_Cabin`** — Door wall + `DoorLeaf` component pre-aligned to `Socket_Door` for `0°–100°` hinge rotation.
- **`BP_BuildPreview_Ghost`** — Ready-made hologram preview actor using `MI_Ghost_Valid`.
- **`BP_Watchtower`** — Pre-assembled multi-level outpost watchtower with lantern anchor and open interior traversal.
- **`BP_WaterWell`** — Stone water well assembly with roof, crank winch, rope, and bucket attachment.
- **`BP_PalisadeGate`** — Fortified palisade gatehouse frame with hinged double gate leaves.
- **`BP_MarketStall`** — Homestead trading stall assembly with striped canopy and socketed merchandise placement.

---

## 7. Support & Links

- **YouTube Showcase:** `https://youtu.be/jC5rfJfDWO8`
- **Fab Listing:** `https://www.fab.com/listings/43c2ed51-2b3d-4618-b779-1b475bc44bb7`
- **Store Profile:** `https://www.fab.com/sellers/Tuckaway%20Studio`
- **Support Email:** `tuckawaystudio@gmail.com`
