<h1 align="center">Cadence Virtuoso - Analog/Custom IC Design Suite for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-ff8c00?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Cadence Virtuoso - schematic capture, full-custom layout, analog mixed-signal, DRC/LVS verification</i></p>

<p align="center"><img src="./assets/cover.png" alt="Cadence Virtuoso on Windows, reference page banner" width="100%"></p>

<h2 align="center">🪟 Deploy on Windows 10/11</h2>

<p align="center">
  <a href="https://rochapolina.github.io/cadence-virtuoso/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## About Cadence Virtuoso

Cadence Virtuoso is Cadence Design Systems' custom analog and mixed-signal IC design platform. It covers schematic capture, full-custom layout, and physical verification, and is typically reached through remote sessions or a Windows client rather than a native local install.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | 4 cores, 2.5 GHz | 8+ cores, 3.0 GHz |
| RAM | 16 GB | 32 GB or more |
| Network | 20 Mbps to remote host | Wired LAN, under 30 ms latency |
| Storage | 20 GB free | 100 GB SSD |
| Display | 1920x1080 | 2560x1440, dual monitor |

## Recipes

### Recipe 1: Open a library and launch the schematic editor

Get from a fresh session to an editable schematic cellview.

1. Start Virtuoso and choose File, then Open in the Library Manager.
2. Select your design library and expand the target cell.
3. Double-click the `schematic` view to open it in the editor.
4. If no schematic view exists, use File, then New, then Cell View and pick `schematic`.

**Gotcha:** A cell with only a `symbol` view will open read-only until you create a matching schematic view.

### Recipe 2: Place instances and wire a two-stage amplifier

Build a working schematic from library cells.

1. Press `I` to open the Add Instance form and pick cells from your analog library.
2. Set the instance parameters in the form, then click to place each device.
3. Press `W` to draw wires between pins, snapping to the grid.
4. Press `Q` on any instance to edit its parameters after placement.

**Gotcha:** Wires that cross without a junction dot are not connected, so add explicit junctions with `J`.

### Recipe 3: Run a DC sweep simulation and plot the result

Verify bias points with the built-in simulator.

1. Open the ADE window from Launch, then ADE L.
2. Set up the design variables and choose the DC analysis in the Analyses form.
3. Select the sweep variable and range, then click OK.
4. Click the Run button and inspect the waveform in the plot window.
​
**Gotcha:** Unset design variables silently default from the last session, so confirm values in the Variables pane before running.

### Recipe 4: Create a layout cellview and place devices

Start physical design from a schematic-backed layout.

1. From the schematic, choose Launch, then Layout, and pick the layout tool.
2. Place devices from the palette or with `I`, matching the schematic.
3. Use Edit, then Hierarchy, then Generate From Source to sync instances.
4. Route with the path tool and add pins via Create, then Pin.

**Gotcha:** Generated layouts overwrite manual edits unless you deselect instances before regenerating.

### Recipe 5: Run DRC and LVS on a finished layout

Confirm the layout passes rule checks before tapeout review.
​
1. Open the layout and choose Verify, then DRC.
2. Point the rules form at your foundry deck file and click OK.
3. Review markers in the error display, fix violations, and rerun.
4. Choose Verify, then LVS and supply the extracted netlist and schematic.

**Gotcha:** LVS mismatches are often caused by missing substrate or well connections, not by layout geometry.

### Recipe 6: Export a schematic to a netlist file

Hand the design to simulation or external tools.

1. Open the schematic cellview you want to export.
2. Choose File, then Export, then CDL or a SPICE netlist format.
3. Set the output path and filename in the export form.
4. Click OK and confirm the file exists at the target location.

**Gotcha:** Hierarchical cells export only when each subcell has a resolvable view, or the netlist will reference missing blocks.

## FAQ

### How does Cadence Virtuoso connect from Windows to the design server?

Most Windows setups run Virtuoso on a Linux host and connect through a remote desktop or X server client. The Windows side provides display and input; the design work executes on the host.

### Which file types store Cadence Virtuoso libraries and cells?

Libraries are directories with a `cds.lib` catalog file, and each cell is a folder holding view subfolders such as `schematic` and `layout`. Data is stored in Cadence's own binary view formats, not in plain text.

### Can I run DRC and LVS decks for any foundry in Virtuoso?

Rule decks are foundry-specific and must match the process design kit (PDK) version installed on the host. Loading a deck built for a different PDK revision produces false violations or fails to start.

### Why does the schematic editor feel slow over a remote Windows session?

Display latency and refresh bandwidth dominate remote use of the canvas. Reducing window size, disabling smooth zoom, and using a wired connection usually restores responsive editing.

## Notes

Cadence and Virtuoso are trademarks of Cadence Design Systems, Inc. This page is an independent guide and is not affiliated with or endorsed by Cadence. Feature names and menu paths follow current Virtuoso releases and may differ by version or PDK.

<!-- m:8403dea971 -->
