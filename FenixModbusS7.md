# FenixModbusS7 — User Guide

This guide walks you through everything you can do with **FenixModbusS7**: from your first project to advanced scripting and data visualization.

---

## 1. Getting Started

### Launching the Application

You can start FenixModbusS7 from:

- **Desktop** — double-click the `FenixModbusS7` shortcut.
- **Start Menu** — *Start → FenixModbusS7*.
- **Installation folder** — run `FenixWPF.exe` directly (typically in `C:\Program Files (x86)\DGSoftLabs\FenixModbusS7\`).

> The application needs **Administrator rights** — a UAC prompt will appear on launch. This is required for serial port and network access.

### What Happens at Startup

1. A **splash screen** appears for about 2 seconds.
2. The app checks online for a **newer version** and notifies you if one is available.
3. If the window layout file got corrupted (e.g. after a crash), it's **automatically repaired** so the app starts cleanly.
4. If an unexpected error occurs, it's logged to the `Logs\` folder with a timestamp.

![Main window](lib/fenix-main-window.png)

You can also check for updates manually: **Help → Check For Updates**.

![Update check](lib/fenix-update-check.png)

### The Main Window

The main window is divided into dockable panels that you can drag, resize, float, or pin however you like. Your layout is saved automatically and restored next time.

| Panel | What It Shows |
|-------|---------------|
| **Solution Explorer** (left) | Your project tree — projects, connections, devices, tags, scripts. Right-click for actions, drag to reorganize. Color dots show driver status. |
| **Properties** (right) | Settings for whatever you selected in the tree. Grouped into expandable categories. |
| **Output** (bottom) | Messages from scripts (`Write()` calls) and system diagnostics. Has a scroll-lock toggle and clear button. |
| **Communication View** | Live log of all data sent and received — raw hex bytes, timestamps, tag names. Can be filtered and exported to CSV. |

### Keyboard Shortcuts

These work even when Fenix is in the background:

| Shortcut | Action |
|----------|--------|
| **Ctrl+Shift+R** | Stop all drivers → Save project → Start all drivers (full restart) |
| **Ctrl+Shift+S** | Save project → Start all drivers |
| **Ctrl+Shift+C** | Stop all drivers |

---

## 2. Creating a Project

A **Project** holds everything — connections, devices, tags, scripts, database settings.

1. Click **New** on the toolbar, or **File → New Project**.
2. Fill in:
   - **Project Name** *(required)* — unique name.
   - **Author** — who created it.
   - **Description** — what this project is for (optional but recommended).
3. Click **Save** and choose a folder.

![New Project dialog](lib/fenix-new-project-dialog.png)

The project is saved as a `.pse` file. You'll see it appear in the **Solution Explorer**.

![Solution Explorer](lib/fenix-solution-explorer.png)

> To change project settings later, select the project node and edit them in the **Properties** panel.

![Project properties](lib/fenix-project-properties.png)

---

## 3. Setting Up Communication Drivers

Before connecting to any device, make sure the right protocol drivers are installed:

1. Go to **Tools → Driver Configuration**.
2. The window lists all drivers found on your system with their name, version and file path.
3. Click **Reset** to force Fenix to re-scan for drivers on next startup.

![Driver configuration](lib/fenix-driver-configuration.png)

Fenix supports four protocols out of the box:

| Protocol | How It Connects |
|----------|----------------|
| **Modbus TCP** | Ethernet — IP address + port |
| **Modbus RTU** | Serial — COM port, baud rate, parity |
| **Modbus ASCII** | Serial — same as RTU but with ASCII framing |
| **Siemens S7-300/400** | Ethernet — ISO/TSAP protocol |

---

## 4. Adding a Connection

A **Connection** is the link between Fenix and a physical device (PLC, sensor, etc.).

1. In **Solution Explorer**, right-click your project → **Add Connection**.
2. Configure:
   - **Driver Name** — choose the protocol.
   - **Connaction Name** — e.g. "PLC_Line1".
   - **Releted params** — Parameters releted with selected parameters.
   .
3. Click **Save**.

![Add Connection](lib/fenix-add-connection-dialog.png)

### Adding a Device

After saving the connection, add a **Device** under it. A device groups tags that share a common address range.

1. Right-click the connection → **Add Device**.
2. Fill in:
   - **Name** — e.g. "Rack1", "RemoteIO_Station3".
   - **Device Address** — address offset applied to all tags in this device.
3. Click **OK**.

You can add multiple devices under the same connection — useful when a single PLC has several I/O modules at different address ranges.

![Add Device](lib/fenix-add-device-dialog.png)

---

## 5. Defining Tags

A **Tag** is a single data point — a temperature reading, a pump status, a counter value. Tags are what you actually read from and write to devices.

### Adding Tags

1. Right-click a **Device** node → **Add Tag**.
2. Fill in:
   - **Tag Name** — must be unique in the project.
   - **Data Type** — what kind of data: `Bool`, `Int16`, `Float`, `String`, etc.
   - **Memory Area** — which part of device memory to read:
     - *Modbus*: Coils, Discrete Inputs, Input Registers, Holding Registers
     - *S7*: DataBlock, Input, Output, Marker
   - **Start Address** — where to start reading.
   - **Bit/Byte** — for bit-level access (e.g. 3rd bit of register 2: Start=2, Bit=3).
   - **Bytes Order** — Big Endian or Little Endian (important for 32-bit values).
   - **DB** — DataBlock number *(S7 only)*.
3. Check **Add Range** to create many tags at once (e.g. 10 consecutive registers).
4. Click **Save**.

![Add Tags](lib/fenix-add-tags-dialog.png)

### Editing Tags

Double-click a tag in the tree to open its properties. You can change its name, color, data type, format string, and more.

![Tag properties](lib/fenix-tags-properties.png)

---

## 6. Internal Tags (No Hardware Required)

**Internal Tags** live only in Fenix's memory — they don't communicate with any device. Use them for calculations, temporary values, or script results.

1. Right-click **Internal Tags** → **Add Internal Tag**.
2. Give it a name and data type.

![Add Internal Tag](lib/fenix-add-internal-tag.png)

### Making Internal Tags Run on a Timer

1. Select the **Internal Tags** node.
2. In Properties, set the timer interval in milliseconds (e.g. `2000` = every 2 seconds).

![Timer setup](lib/fenix-internal-tag-timer.png)

### Formula Example

You can assign a formula to an internal tag. This example computes the average of five device tags:

```
(GetTag("Temp1") + GetTag("Temp2") + GetTag("Temp3") + GetTag("Temp4") + GetTag("Temp5")) / 5
```

![Formula in properties](lib/fenix-internal-tag-script.png)

---

## 7. C# Scripting

For anything more complex than a single formula, Fenix has a built-in **C# script editor**. Scripts run on a timer and have full access to all tags.

### How Scripts Work

Every script has three entry points:

| Method | When It Runs |
|--------|-------------|
| `Start()` | Once, when the script is first activated |
| `Cycle()` | Repeatedly, every time the timer ticks |
| `Stop()` | Once, when the script is deactivated |

Scripts can read any tag with `GetTag("TagName")` and write messages to the Output window with `Write("message")`.

### Setting Up a Script

1. **Create a timer** — right-click the project or Internal Tags → define a timer with your desired interval.
2. **Create a script** — right-click → **Add Script**. Choose C# as the language.
3. **Bind the timer** — in the script properties, select which timer triggers it.
4. **Write your code** — double-click the script to open the code editor.

![Timer list](lib/fenix-csharp-timers.png)
![Timer binding](lib/fenix-csharp-timer-select.png)
![Script editor](lib/fenix-csharp-script-editor.png)

> To temporarily pause a script without deleting it, set **Enable → false** in its properties.

### Example: Logging Data to CSV

```csharp
using System;
using ProjectDataLib;
using System.IO;

public class Script : ScriptModel
{
    StreamWriter file;

    public override void Start()
    {
        file = new StreamWriter("C:\\log.csv");
        Write("Logging started: " + DateTime.Now);
        file.WriteLine("Date;Tag10;Tag11");
    }

    public override void Cycle()
    {
        Write("Recording: " + DateTime.Now);
        file.WriteLine(DateTime.Now + ";" + GetTag("Tag10") + ";" + GetTag("Tag11"));
    }

    public override void Stop()
    {
        Write("Logging stopped: " + DateTime.Now);
        file.Close();
        file = null;
    }
}
```

![Output window with script messages](lib/fenix-script-output-window.png)

---

## 8. Editors & Data Visualization

FenixModbusS7 has five editors, each opened by right-clicking a node in the Solution Explorer:

| Editor | What It Does | Data Source |
|--------|-------------|-------------|
| **TableView** | Live data in an editable grid | Device |
| **ChartView** | Real-time trend charts with zoom | Device |
| **DBTableView** | Database table with snapshots and pivot | SQLite |
| **DBChartView** | Historical charts from database | SQLite |
| **ScriptEditor** | C# code editor with syntax highlighting | Script files |

To start viewing data: select a node, right-click → choose an editor, then click **▶ Start** (or **▶ Start All**).

![Start toolbar](lib/fenix-start-fetching-data.png)

---

### TableView

The main editor — shows tags in a table with live values. You can edit tag parameters and write values to devices directly from the grid.

![TableView](lib/editor-table-view-overview.png)

**Columns:**

| Column | What It Means |
|--------|--------------|
| **Color** | Tag color — also used in charts |
| **Tag Name** | Unique name in the project |
| **DB** | DataBlock number *(Siemens S7 only)* |
| **Start** | Memory address to read from |
| **Bit / Byte** | Sub-address for bit access (e.g. Start=2, Bit=3 = 3rd bit of 2nd register) |
| **Data Type** | `Bool`, `Byte`, `Int16`, `UInt16`, `Int32`, `UInt32`, `Float`, `Double`, `String` |
| **Memory Area** | Modbus: Coils, Discrete Inputs, Input Registers, Holding Registers. S7: DataBlock, Input, Output, Marker |
| **Bytes Order** | Big Endian / Little Endian for multi-byte values |
| **Value** | Current live value |
| **Progress** | Visual bar — driver communication status |
| **Set Value** | Write a new value to the device |
| **Description** | Your notes about this tag |

**What you can do:**
- Edit parameters inline without opening dialogs
- Watch values update in real time
- Write new values to devices
- Assign colors for quick identification
- Hide tags with the **Visibility** property (they stay active in scripts)

![Tag visibility](lib/editor-tag-visibility.png)

---

### TableView (Read Only)

A read-only variant of TableView — same columns, but no editing. Useful for monitoring-only workstations where you don't want accidental writes. Columns can be shown/hidden via the right-click context menu: Color, ChartView, Width, Tag Name, DB, Start, Bit/Byte, DataType, Memory Area, Bytes Order, Value, Description.

---

### Communication View

A detailed log of every communication frame sent and received. Essential for debugging connection problems.

**Columns (each can be toggled on/off):**

| Column | What It Shows |
|--------|--------------|
| **Index** | Sequential frame number |
| **Name** | Driver/connection name |
| **Direction** | Sent or Received |
| **Date and Time** | Timestamp of each frame |
| **Event Gap [ms]** | Time since previous frame |
| **Data [Hex]** | Raw bytes in hexadecimal with tag annotations |

**Toolbar actions:** Scroll lock toggle, Save to CSV, Copy to clipboard, Clear log. The status bar shows the total record count.

> When troubleshooting, open this view first — the raw hex data and timing gaps immediately reveal communication issues.

![Communication View](lib/fenix-client-communication-view.png)

### ChartView

Real-time trend charts powered by **OxyPlot**:

- **Multiple Y-axes** — each tag can have its own scale
- **Zoom & pan** — mouse wheel to zoom, drag to pan, reset button to go back
- **Colors match** TableView automatically
- **Live scrolling** — continuously updating time window

![ChartView](lib/editor-chart-view.png)

---

### DBTableView

Data stored in the SQLite database:

- **Snapshots** — save and compare data from different moments
- **Pivot grid** — cross-tabular view for analysis
- **CSV export** — with pivot support

![DBTableView](lib/editor-db-table-view.png)

---

### DBChartView

Historical charts from database records — analyze trends over hours, days, or weeks.

![DBChartView](lib/editor-db-chart-view.png)

---

### ScriptEditor

Built-in C# code editor powered by **AvalonEdit**. Features:

- **Syntax highlighting** — syntax coloring for C#, with a dropdown to switch languages
- **Find & Replace** — Ctrl+F / Ctrl+H
- **Undo/Redo** — full edit history
- **Line numbers** and **word wrap** toggles
- **Script API catalog** — press F2 for a reference of available methods (`GetTag`, `Write`, etc.)
- **Save** — Ctrl+S saves the script file

![Script editor](lib/fenix-csharp-script-editor.png)

## 9. Troubleshooting

### The app won't start

- Make sure no other instance is running (only one allowed).
- Run as Administrator.
- Check the `Logs\` folder for crash reports.

### Can't connect to a device

- Verify the IP address / COM port in the connection properties.
- Check that the driver is visible in **Tools → Driver Configuration**.
- Look at the **Communication View** for raw sent/received data — this often reveals the problem.

### Layout looks broken

- Close the app, delete `Layout_.xml` from your project folder, restart. The layout will reset to default.

### Script isn't running

- Check that a timer is assigned to the script.
- Check that **Enable** is set to `true` in the script properties.
- Look at the **Output** window for error messages.