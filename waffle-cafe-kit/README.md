# Waffle Café Kit — Buyer & Integration Guide (v2.1 | UE 5.4 – 5.9)

Thank you for choosing **Stylized Coffee Shop, Bakery & Cafe Kit (Waffle Café Kit)** by **Tuckaway Studio**!  
Built as a single universal **UE 5.4+ package** supporting **Unreal Engine `5.4, 5.5, 5.6, 5.7, 5.8, and 5.9`** (`"EngineAssociation": "5.4"`, `"Plugins": []`, tested for `Windows / macOS / Linux`), this modular café and bakery simulator kit is **100% unbranded/generic**, requires **zero third-party plugins**, and ships game-ready with **155 unique Static Meshes**, **8 starter Blueprints**, **3 Lumen maps**, **5 Master Materials**, **89 Material Instances**, hinged/sliding gameplay pivots, and a **real-time spatial `Doneness` cooking shader** for waffles, cookies, brownies, and soufflés.

---

## 1. Quick Stats & Package Guarantee

- **Audited Package Count:** `318` packages (`0` redirectors, `0` external `/Game/` dependencies)
- **Root Folder:** `/Game/WaffleCafeKit/`
- **Unique Static Meshes:** `155` (`101` Props, `30` Food items, `20` Building shell/counter/awning/sidewalk modules, `4` Potted/hanging plants)
- **Nanite & LODs:** Nanite enabled on `133` Static Meshes; `22` non-Nanite transparent/glass/hinged meshes include `LOD1` reduction
- **Blueprints:** `8` starter socket-assembled Actor Blueprints
- **Maps:** `3` (`L_Overview`, `L_Demo_WaffleCafe_Day`, `L_Demo_WaffleCafe_Night`)
- **Master Materials / Instances:** `5` Master Materials + `89` kit Material Instances (+ isolated `/Demo/` helper materials)
- **Textures:** `30` kit PNG textures (`10` PBR sets × BaseColor `D`, DirectX Normal `N`, packed linear `ORM` at `1024×1024`–`2048×2048`; `2K` Fruit & Waffle atlases) + `3` optional wordless `/Demo/` chalk art PNGs
- **Plugins Required:** None (`"Plugins": []`)
- **100% Generic / Unbranded:** Zero baked text, logos, or trademarks on any kit mesh

---

## 2. Folder Structure (`/Game/WaffleCafeKit/`)

- `Meshes/` — Modular café walls, counters, awnings, curbs, sidewalk pavers, appliances, bakery oven, pastry display case, espresso bar, POS register, furniture, tableware, packaging, plants, and food items (`155` Static Meshes)
- `Materials/Master/` — `5` plugin-free Master Materials:
  - `M_Master_Stylized`
  - `M_Master_Food` (supports spatial `UseBakeMask` + `Doneness` cooking)
  - `M_Master_Food_Dusting` (powdered sugar / crumb layering)
  - `M_Master_Glass`
  - `M_Master_Emissive`
- `Materials/Instances/` — `89` Material Instances covering standard, worn budget corner shop, and luxury boutique presets, awning stripes, marble variants, gift boxes, and food states
- `Textures/` — `30` kit PBR PNG maps (`D`, `N`, `ORM`)
- `Blueprints/` — `8` ready-to-use Blueprints
- `Maps/` — `L_Overview`, `L_Demo_WaffleCafe_Day`, `L_Demo_WaffleCafe_Night`
- `Demo/` — Optional demo scene helper materials and `3` wordless iconic chalk/sign overlays (safe to swap or delete without breaking any kit asset)

---

## 3. Content Breakdown

1. **Waffle & Cooking Station (`A01`–`A42`):** Belgian & Bubble waffle irons (`_Lid` hinged), batter bowls & jugs (separate batter fills), whisk, ladle, spatula, tongs, measuring cup, 4-color squeeze bottles, gastronorms, fruit crates, waffle/topping meshes, and dine-in/takeaway cups & boxes.
2. **Convection Bakery Oven & Stateful Desserts (`C01`–`C08`):** Countertop Convection Bakery Oven (`SM_Prop_BakeryOven_A` + hinged glass `_Door` `0°..90°` + glowing coils & 2 rack sockets), Baking Tray + Parchment Paper (`2×3` bake sockets), Wire Cooling Rack (`2×3` sockets), Oven Mitt & Baking Spatula, Cookie Dough Ball, Choc-Chip & Double-Choc Cookies, Brownie Square & Whole 3×3 Pan, fluted Ramekin + **3-state Soufflé (`Raw`, `Risen`, `Deflated`)**, layered Magnolia Glass Cup, and Cheesecake Slice.
3. **Coffee & Beverage Bar (`B01`–`B06`):** Dual-group Espresso Machine (twin `Portafilter`, `SteamWand`), conical glass Coffee Grinder, Tamper, Milk Pitcher, Coffee Mug, Espresso Demitasse + Saucer, hot/iced takeaway cups with lids/liquid/straw, and Drink Dispenser (`_Lid`, `_Liquid_Full`, `_Liquid_Half`).
4. **POS, Display & Gift Packaging (`B07`–`B10`, `C09`–`C12`):** Touchscreen POS Register + sliding Cash Drawer, NFC Card Reader, Thermal Receipt Printer + Receipt, Waste Bin with swinging push-lid (`0°..70°`), Wringer Mop Bucket + Mop, Marble & Brass Cake Stand + removable Glass Dome (white/black marble presets), Sloped-Glass Pastry Display Case + hinged rear door (`0°..100°`) & 2 interior shelves, Ribboned Gift Box + bow lid (`Cream/Terracotta` & `Rose/Sage`), and Open/Folded/Flat Kraft Bakery Bags.
5. **Furniture, Exterior & Modular Shell (`E01`–`E05`):** 200 cm Café Awning (Sage, Terracotta, Burgundy stripe presets), double-sided blank A-Frame Chalkboard, Parisian Bistro Table & Chairs, Café Chairs/Stools/Tables, 200 cm Sidewalk Pavers + Granite Curbs + 90° Corner Curb, Exterior Wall Lanterns, Pendant/Wall Lamps, modular 200 cm walls/door/window/storefront/counters/sinks/fridges, and 4 potted/hanging plants.

---

## 4. Real-Time Spatial `Doneness` Cooking Shader

`M_Master_Food` includes a spatial bake-mask system (`UseBakeMask = 1.0`) designed for interactive café and bakery simulator cooking loops:

- **Supported Material Instances:** `MI_Food_Waffle`, `MI_Food_BubbleWaffle`, `MI_Food_Cookie`, `MI_Food_Cookie_Dark`, `MI_Food_Brownie`, and `MI_Food_Souffle`.
- **Scalar Parameter:** `Doneness` (`0.0` to `1.0`)
  - **`0.03`** — Pale, wet raw batter / dough
  - **`0.46`** — Golden caramelized pockets and edges
  - **`0.85+`** — Charred, overcooked / burnt crests
- **Usage in Blueprint / C++:**
  1. Call `CreateDynamicMaterialInstance` on the food mesh slot.
  2. Drive `SetScalarParameterValue("Doneness", Alpha)` from your cooking timer or oven heat curve.
  3. For soufflés, swap `SM_Food_Souffle_Raw` → `SM_Food_Souffle_Risen` → `SM_Food_Souffle_Deflated` on `SM_Prop_Ramekin_A` `Socket_Fill` for zero-drift silhouette transitions.

---

## 5. 3-Neighborhood Material Swap System

Instantly re-theme your café storefront and interior across three built-in visual tiers using the included Material Instances (walls, awnings, trim, floors, countertops, cake stands, gift boxes, seating, and lighting):

- **Standard Cozy Café:** Warm honey wood, cream plaster, terracotta/sage accents.
- **Worn Budget Corner Shop:** Aged surfaces and humble trim for early-game progression.
- **Dark Wood & Brass Luxury Boutique:** Deep walnut, black/white marble, and warm brass accents for high-tier shop upgrades.

---

## 6. Hinged Pivots, Collisions & Sockets

All interactive appliance parts are exported as separate meshes with clean hinge/slide pivots and multi-hull convex `UCX` collisions where players or items pass through:

- **Openable / Hinged / Sliding Parts:**
  - `SM_Prop_WaffleIron_A_Lid`, `SM_Prop_BubbleWaffleIron_A_Lid`
  - `SM_Prop_BakeryOven_A_Door` (`0°..90°`)
  - `SM_Prop_PastryCase_Door` (`0°..100°`)
  - `SM_Prop_POSRegister_A_Drawer` (sliding cash drawer)
  - `SM_Prop_TrashBin_A_Lid` (`0°..70°`)
  - `SM_Bld_Wall_Door_200_Door`, `SM_Bld_Counter_Cabinet_50_Door`, `SM_Prop_Fridge_Upright_Door`, `SM_Prop_DisplayFridge_120_Door_L/R`
  - `SM_Prop_TakeawayBox_A_Lid`, `SM_Prop_CakeStand_Dome`, `SM_Prop_GiftBox_A_Lid`, `SM_Prop_Portafilter_A`
- **Multi-Hull UCX Highlights:** 3-hull walkable doorway (`SM_Bld_Wall_Door_200`), 5-hull window (`SM_Bld_Wall_Window_200`), 3-hull storefront (`SM_Bld_Wall_Storefront_200`), 5-hull bakery oven (`SM_Prop_BakeryOven_A`), 5-hull pastry case (`SM_Prop_PastryCase_A`), plus counters, machines, awnings, and bistro furniture.
- **Key Sockets:** `Socket_DoorHinge`, `Socket_Shelf_01..06`, `Socket_Bake_01..06`, `Socket_Fill`, `Socket_Topping`, `Socket_Lid`, `Socket_Dome` (consistent across plating, racks, trays, cups, and gift packaging).

---

## 7. Starter Blueprints (`8`) & Maps (`3`)

- **Blueprints:** `BP_WaffleIron_Belgian`, `BP_WaffleIron_Bubble`, `BP_CafeDoor`, `BP_PendantLamp`, `BP_EspressoMachine`, `BP_POSRegister`, `BP_ExteriorLamp`, `BP_BakeryOven`.
- **Maps:**
  - `L_Overview` — All `155` Static Meshes + `Doneness` material samples arranged in a clean 12-row studio showcase.
  - `L_Demo_WaffleCafe_Day` — Furnished 8 m × 6 m enclosed café with waffle/espresso/POS line, bakery bar, sidewalk terrace, townhouses, and 3-neighborhood swap pavilion.
  - `L_Demo_WaffleCafe_Night` — Warm `2700K` evening café & streetfront lighting with glowing oven coils and exterior lanterns.

---

## 8. Support & Links

- **YouTube Showcase:** `https://youtu.be/J1XQlKaHi2Q`
- **Fab Listing:** `https://www.fab.com/listings/85227d42-aa99-414a-a5a1-66185f8f1049`
- **Store Profile:** `https://www.fab.com/sellers/Tuckaway%20Studio`
- **Support Email:** `tuckawaystudio@gmail.com`

If you encounter any import, pivot, or material question, reach out by email — we reply quickly and keep all Tuckaway Studio kits clean and forward-compatible.
