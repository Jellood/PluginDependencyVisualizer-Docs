# Plugin Dependency Visualizer (Unreal Engine 5)

**Plugin Dependency Visualizer** is a native C++ / Slate editor tool for Unreal Engine 5 that builds an interactive dependency graph of all engine and project plugins, calculates their disk footprint, and identifies safe-to-disable leaf plugins.

## Key Features
* **Interactive Dependency Graph:** Visualize all enabled or discovered plugins in a concentric layout with smooth zoom (Mouse Wheel) and pan (Right/Middle Mouse Drag).
* **Safe Leaf Detection (Green Nodes):** Automatically highlights active plugins that have zero active dependents and can be safely disabled without breaking other systems.
* **Color-Coded Dependencies:**
  * **Orange Lines:** Plugins that the selected node depends on (`Depends On`).
  * **Cyan Lines:** Active plugins that require the selected node (`Required By`).
* **Disk Size Auditor:** Calculates the disk footprint of every plugin asynchronously without freezing the editor.
* **Instant Search & Cascade Toggle:** Search any enabled or disabled plugin with autocomplete, inspect clickable dependency chains, and toggle single plugins or entire dependency chains directly in your `.uproject` file.

## Quick Start Guide
1. Enable **Plugin Dependency Visualizer** in `Edit -> Plugins -> Editor` and restart the editor if prompted.
2. Open the tool via the top toolbar button or `Window -> Plugin Dependency Visualizer`.
3. **Left-Click** any node (or use the **Search** bar on the right) to inspect its dependencies, disk size, and content status.
4. Click **Disable Plugin in .uproject** (or **Disable Plugin + N Dependents**) to update your project configuration, then click **Restart Unreal Editor Now** to apply changes.

## Support & Bug Reports
Found an issue or have a feature request? Please open a ticket in the [Issues tab](../../issues).
