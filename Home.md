# FenixModbusS7 — Documentation

**FenixModbusS7** is an industrial communication platform for monitoring and controlling devices over Modbus and Siemens S7 protocols. It lets you read data from PLCs, sensors and actuators, visualize it in real time, log it to a database, and expose it via a REST API.

---

## What Fenix Can Do

- Communicate with devices over **Modbus TCP**, **Modbus RTU**, **Modbus ASCII** and **Siemens S7-300/400**
- Display live data in **tables** and **charts**
- Store historical data in a local **SQLite database**
- Run custom **C# scripts** for automation and data processing
- Expose all data through a **REST API** for web dashboards and third-party integration
- Run as a **desktop client**, a **background server**, or a **headless web host**

---

## Applications

| Application | What It Does |
|-------------|-------------|
| **FenixModbusS7** | Desktop app — create projects, configure devices, watch live data, write scripts |
| **FenixServerS7** | Server app — runs in the background, hosts the REST API, ideal for gateways |
| **FenixServer Web** | REST API + standalone console host — HTTP access to all device data. Can run headless. |

---

## Documentation

| Section | Content |
|---------|---------|
| **[FenixModbusS7 — User Guide](https://github.com/dgsoftlabs/FenixModbusS7/wiki/FenixModbusS7)** | Complete walkthrough: setup, connections, tags, scripting, data visualization, editors, keyboard shortcuts, troubleshooting |
| **[FenixServerS7 — User Guide](https://github.com/dgsoftlabs/FenixModbusS7/wiki/FenixServerS7)** | Server setup, startup modes, monitoring connections, events log, API access |
| **[FenixServer Web — User Guide](https://github.com/dgsoftlabs/FenixModbusS7/wiki/FenixServerWeb)** | Standalone console mode, embedded mode, full API reference, code examples (cURL, Python, JavaScript) |

---

## System Requirements

| What | Details |
|------|---------|
| **Windows** | 10 / 11 (64-bit) or Windows Server 2016+ |
| **.NET** | .NET 10.0 Desktop Runtime (included in installer) |
| **Permissions** | Administrator rights required (for serial port and network access) |

---

## Project Files

Fenix uses the **`.pse`** format for project files (introduced in version 3.4.0). Old `.psx` and `.psf` files are automatically converted when opened.

---

## Links

- 🌐 [DGSoft Labs](https://dgsoftlabs.com)
- 📦 [GitHub Releases](https://github.com/dgsoftlabs/FenixModbusS7/releases)






















