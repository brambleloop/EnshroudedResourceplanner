# Enshrouded Physical Production Line & Assembly Planner

An interactive, *Satisfactory*-style visual production flow calculator and hybrid freeform node-building sandbox designed specifically for **Enshrouded**.

Plan end-to-end crafting lines with 1-to-1 physical workstation instancing, exact per-machine `"Put inside:"` load manifests, critical path & bottleneck analysis, sequential station reuse, draggable base zones, and manual port-to-port wiring — all inside a **single, zero-build `index.html` file**.

---

## Overview & Live Usage

- **Zero-build single-file delivery:** The entire application is self-contained inside [`index.html`](./index.html) using React 18, ReactDOM 18, Babel Standalone, and Tailwind CSS via CDN.
- **Run locally:** Download or clone this repository and double-click `index.html` to open it directly in any modern browser — no build step, server, or package installation required. *(An internet connection is used to load CDN libraries and fonts.)*
- **Host on GitHub Pages:** Enable GitHub Pages on your repository's root branch and the planner works out of the box.
- **Automatic persistence:** All targets, custom recipes, node coordinates, zones, station unlocks, manual wires, and saved setups are automatically persisted in browser `localStorage`.

On first launch, the planner loads a ready-to-explore **`250x Explosive Arrow IV`** assembly line (with the **Mill** locked by default to demonstrate progression warnings and bottleneck highlighting).

---

## Features

### 1. Auto-Calculated Production Chains & In-Place Target Swapping
- **Multi-target planning:** Add one or more craftable goals from the searchable top-bar target selector and adjust target quantities live.
- **In-place Swap Recipe:** Click the swap button next to any target chip in the top bar (or **Swap Recipe** in a target node's floating action bar) to upgrade or replace a target recipe (for example, *Explosive Arrow II → III → IV*). Existing target coordinates, shared upstream machines, Zone Containers, and compatible manual wires are preserved while newly required upstream branches spawn cleanly without overlapping existing cards or zones.

### 2. 1-to-1 Physical Workstation Instancing & Parallel Scaling
- **Physical machine cards:** Every workstation instance is rendered as its own draggable card (e.g., `Laboratory #1`, `Laboratory #2`) displaying the exact items and quantities to `"Put inside:"`, assigned batch count, and run duration.
- **Scale without losing layout:** Adjust machine counts (`1` to `20`) from the **Assembly** sidebar tab (`-` / `+`) or click the **Duplicate (+1)** icon directly on any machine card or floating action bar. Existing nodes and zones stay locked in place while new duplicates spawn directly below their source machine (automatically expanding a containing Zone Container if needed).

### 3. Critical Path, Bottlenecks & Sequential Station Reuse
- **End-to-end Critical Path (CPM):** Automatically traces the slowest dependency chain from raw materials to final output, highlighting critical nodes and animated curved flow lines in amber/orange and marking the slowest station(s) as `BOTTLENECK`.
- **Assembly Timeline & Footprint:** Live sidebar readout of **Optimized Parallel** makespan, **Sequential Time**, time saved, and total physical workstations required per station type.
- **Sequential Station Reuse:** Link recipes that share the same workstation type (such as running *Wood Acid* and *Charcoal* sequentially on the same *Charcoal Kiln*) from the sidebar. Reuse chains render with dashed violet `Sequential Reuse` links, prevent circular dependencies, and update both makespan and machine footprint.

### 4. Hybrid Freeform Sandbox & Interactive Port Wiring
- **Freeform node spawning:** Use **+ Add Workstation** and **+ Add Raw Resource** in the canvas toolbar to spawn any workstation (`Hunter`, `Workbench`, `Manual Crafting`, `Charcoal Kiln`, `Grinding Stones`, `Laboratory`, `Mill`, `Smelter`, `Kiln`, `Trader`, or custom stations) or raw resource stack directly onto the canvas alongside or independent of auto-generated targets.
- **In-node recipe & quantity controls:** Click a workstation's recipe title to choose or switch recipes (filtered to that workstation by default, with a **Show all recipes** toggle), edit target output quantity or batches directly on the card, or edit raw stack quantities inline.
- **Drag-to-connect & drag-to-rewire:**
  - Drag from any right-edge **Output Port** to a compatible left-edge **Input Port** to create a manual material wire (with live Bezier preview, port compatibility snapping, and cycle prevention).
  - Drag the destination endpoint handle on any existing flow wire to rewire it to another compatible input port.
- **Floating Wire Control Bar:** Click any flow wire or quantity pill badge to override its exact transfer quantity, click **Match Needed** (syncing the wire and single-output source stack to the target machine's exact need), or click **Delete Wire**.
- **Live Supply-Demand Balance & 1-Click Auto-Spawn:** Every ingredient row displays live supply status (`Balanced ✓` in green, shortfall in amber/red with a highlighted input port, or surplus in blue). Under-supplied machines display an **Auto-Spawn Missing Inputs** button to automatically generate and wire missing raw or craftable inputs to the left.

### 5. Flexible Raw Stack Splitting & Gathering Checklist
- **Consolidated vs. Auto-Split modes:** Toggle between **Consolidated** raw stacks (with a per-item **Split / Edit** modal offering custom stack sizes, **Match Each Machine**, and per-machine routing) and **Auto-Split** (one raw stack per consuming machine).
- **Raw Materials Gathering Checklist:** Switch to the sidebar's **Raw Materials** tab to view deduplicated total raw requirements across both auto and custom nodes, stack counts, and an interactive check-off progress tracker.

### 6. Draggable Assembly Zone Containers & Subtree Isolation
- **Zone Containers:** Click **Add Zone** to drop movable, resizable dashed room containers (*Basement: Alchemy Lab*, *Courtyard: Charcoal Kilns*, etc.) with inline renaming, live node counters, and 5 color themes (*Alchemy Indigo*, *Forge Amber*, *Courtyard Green*, *Workshop Blue*, *Smelter Crimson*). Dragging a zone moves all enclosed nodes together.
- **Subtree Isolation:** Click any craftable node to open its contextual floating bar with **Select Chain** (auto-splitting shared raw stacks so the branch is self-contained) and **Isolate Zone** (carving the entire upstream dependency chain into a neatly arranged, dedicated Zone Container).
- **Multi-Select & Group Actions:** Switch between **Pan** and **Select** (box-select) modes or hold `Shift + Drag` to marquee-select multiple nodes, drag them together, **Wrap in Zone**, or **Delete Selected**.

### 7. Workstation Unlock Progression Warnings
- **Stations Manager:** Open the top-bar **Stations** menu to toggle which workstations you have unlocked in-game (with **Unlock All** and **Default** quick actions; `Mill` is unchecked by default).
- **Non-blocking alerts:** Locked stations never block planning—instead, a top warning banner lists each locked station and affected items with a 1-click unlock button, while locked machine cards display a red `LOCKED` indicator on the canvas.

### 8. Undo/Redo, Named Setups & JSON Backups
- **30-step Undo / Redo:** Full state history covering node moves, zone edits, machine scaling, wiring, deletions, and configuration changes.
- **Setups & Profiles (`enshrouded_assembly_setup_v2`):** Save, overwrite, load, or delete named setups from the top bar or the **Setups, Profiles & JSON Backups** modal, and export/import complete workspace backups via clipboard or `.json` file.

### 9. Built-In Recipe Database & JSON Editor
- Preloaded with **28 Enshrouded items** (15 craftables and 13 raw resources, including Explosive Arrows II–IV, Flint/Iron/Obsidian Arrows, Black Powder, Nitrate, Coal Powder, Shroud Sand, Wood Acid, Charcoal, Iron Bar, Iron Dust, and Diamond Dust).
- Open **Recipe Database** in the top bar to switch between the **Visual Form** editor (`+ Craftable`, `+ Raw Item`, edit ingredients/times/stations, delete) and the **Raw JSON** editor (validate, copy, paste, or reset to defaults).

---

## Controls & Keyboard Shortcuts

| Input | Action |
| --- | --- |
| `Ctrl + Z` / `Cmd + Z` | Undo last change (up to 30 steps) |
| `Ctrl + Y` / `Cmd + Shift + Z` | Redo change |
| `Delete` / `Backspace` | Delete selected flow wire or selected/pinned node(s) |
| `Escape` | Clear node and wire selection |
| `Mouse Wheel` | Cursor-centered zoom (`18%` – `200%`) |
| `Drag` (empty canvas, Pan mode) | Pan canvas |
| `Shift + Drag` (or **Select** mode) | Box-select (marquee) multiple nodes |
| `Shift / Ctrl / Cmd + Click` (node) | Add/remove node in multi-selection |
| `Drag` Output Port → Input Port | Wire a manual material connection |
| `Drag` wire endpoint handle | Rewire an existing flow wire to another compatible port |
| `Click` flow wire or quantity pill | Open Floating Wire Control Bar (edit qty, Match Needed, delete) |

---

## Quick Start & Customization

### Run Locally
1. Download [`index.html`](./index.html) (or clone the repository).
2. Double-click `index.html` to open it in Chrome, Firefox, Edge, or Safari.
3. Select or swap your target item(s) in the top bar, scale workstations in the sidebar, or click **+ Add Workstation** / **+ Add Raw Resource** to build custom lines freely.

### Adding New Enshrouded Recipes (Built-In Editor)
You do not need to edit any code to add new items or update wiki values:
1. Click **Recipe Database** in the top-right bar.
2. Use the **Visual Form** tab (`+ Craftable` / `+ Raw Item`) **or** switch to the **Raw JSON** tab to paste new entries into the JSON array.
3. Click **Save Changes**.

#### Craftable Recipe Schema
```json
{
  "id": "iron_bar",
  "name": "Iron Bar",
  "type": "craftable",
  "output": 1,
  "time": 120,
  "station": "Smelter",
  "ingredients": [
    { "id": "iron_ore", "qty": 2 },
    { "id": "charcoal", "qty": 2 }
  ]
}
```

#### Raw Resource Schema
```json
{
  "id": "iron_ore",
  "name": "Iron Ore",
  "type": "raw",
  "stackSize": 50
}
```

> **Field notes:** `time` is in seconds (`0` for instant recipes such as Hunter arrows or Manual Crafting). Any new `station` name added to a recipe automatically appears in the **Stations** unlock manager and **+ Add Workstation** spawner.

### Forking & Extending the Single-File Codebase
All logic and UI reside inside the `<script type="text/babel">` block of [`index.html`](./index.html), organized into clearly marked sections:

- **Storage Keys & Recipe Database:** `STORAGE_PREFIX` (`enshrouded_assembly_planner_v2_`), `DEFAULT_RECIPES`, `BASE_WORKSTATIONS`, `DEFAULT_UNLOCKED_STATIONS`, and `ZONE_THEMES`.
- **Production & Graph Engine:** `computeAssemblyPlan`, `getLiveEdgeGeometry`, `computeMachineScaleUpdate`, `computeIsolatedZoneLayout`, `computeAutoSpawnMissingInputs`, and `computeSwapTargetRecipe`.
- **UI Components:** `TopBar`, `LockedWarningBanner`, `Sidebar`, `AssemblyCanvas`, `RawSplitModal`, `RecipeDatabaseModal`, `SetupsModal`, and `App`.

To customize default recipes, workstations, or theme colors permanently for your fork, edit the constants near the top of the `<script>` tag in `index.html` and commit—no build tooling is required.
