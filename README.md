<p align="center">
  <img src="https://raw.githubusercontent.com/RAEN-DT/PyNetBridge/main/Assets/PyNetBridge.png" width="400"/>
</p>

<p align="center">
  <a href="https://github.com/RAEN-DT/PyNetBridge/releases"><img src="https://img.shields.io/github/v/release/RAEN-DT/PyNetBridge?label=release&color=f78166" alt="Release"/></a>
  <a href="https://pypi.org/project/pynet-mcp-bridge/"><img src="https://img.shields.io/pypi/v/pynet-mcp-bridge?label=pypi&color=2b7489" alt="PyPI"/></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue" alt="Python"/>
  <img src="https://img.shields.io/badge/platform-Windows-lightgrey" alt="Windows"/>
  <img src="https://img.shields.io/badge/hosts-Navisworks%20%C2%B7%20Revit%20%C2%B7%20Civil%203D%20%C2%B7%20Rhino%20%C2%B7%20Tekla%20%C2%B7%20Presto%20%C2%B7%20AVEVA%20UE%20%C2%B7%20Robot%20%C2%B7%20Bexel-orange" alt="Hosts"/>
  <img src="https://img.shields.io/badge/MCP-compatible-8A2BE2" alt="MCP"/>
  <img src="https://img.shields.io/badge/license-MIT-green" alt="License"/>
</p>

#

**PyNet Bridge** is the execution layer that allows AI models to control desktop BIM tools in real-time.

It connects Natural Language → Python → desktop BIM tools (Navisworks, Revit, AutoCAD, Rhino, Tekla Structures, RIB Presto, AVEVA UE, Robot Structural Analysis, BEXEL Manager), enabling AI to generate, execute, and refine BIM workflows autonomously.

Available integrations include **Navisworks Manage**, **Revit**, **Civil 3D**, **Rhino**, **Tekla Structures** (2023–2026), **RIB Presto** (budgets, COM API), **AVEVA UE** (E3D Design .NET API: Model, Draw and Paragon), **AVEVA Administration** (Admin and Lexicon modules), **Robot Structural Analysis** (2025–2027, RobotOM COM API) and **BEXEL Manager** (24–26, Bexel.API).

This bridge acts as the connective tissue between AI logic and the desktop APIs of those hosts, allowing for dynamic UI creation, script execution, and BIM process automation using natural language.


## 🎬 Demos & Tutorials

See PyNet Bridge in action — these recordings show the full natural-language → BIM-action workflow inside live Autodesk models.

| Demo | Description | Video |
| :--- | :--- | :--- |
| **⭐ Autonomous BIM Coordination (Revit + Navisworks)** | Claude Code drives **Revit and Navisworks simultaneously** to audit models, resolve clashes by tolerance rules, generate geometry, and self-correct API errors in real time. | [🎬 Watch here](https://www.youtube.com/watch?v=Vw7ig8TItng) |
| **PyNET + Codex Integration** | How to configure PyNet Bridge with Codex and query into Navisworks. | [🎬 Watch here](https://youtu.be/HdmbCO_pTN0) |

### ⭐ Featured: Autonomous BIM Coordination

In [this technical demo](https://www.youtube.com/watch?v=Vw7ig8TItng), Claude Code connects to **Navisworks and Revit at the same time** to run a full coordination workflow end-to-end:

* **Engineering criteria as a Skill** — the AI applies tolerance rules to decide which interferences to auto-approve.
* **Real-time data auditing** — validates model integrity and detects missing parameters (`PYNET_Classification`) before coordinating.
* **Autonomous geometry generation** — generates architectural sleeves (*pasatubos*) directly in Revit, with precise spatial rotation to match pipe angles.
* **Self-healing code** — hits a live Revit API data-type exception, analyzes the failure, rewrites the script on the fly, and completes the task.

## 🔄 How it works

1. The user describes a task in natural language.  
2. The AI generates a Python script.
3. PyNet Bridge validates and sends the script.
4. The PyNet plugin executes it inside Autodesk.
5. Results are returned back to the AI.

This is what turns AI from a chatbot into an execution engine for BIM.

---

## 🚀 What makes PyNet Bridge powerful

* **AI → Action:** Turns AI-generated code into real actions inside Navisworks/Revit  
* **Real-time Execution:** Run scripts instantly without leaving the BIM environment  
* **Dynamic UI Creation:** Let AI create tools, buttons and workflows on the fly  
* **Reliable Communication:** Fast and stable, entirely local  
* **Model-Aware Automation:** Operates directly on live BIM models  

---

## 🛠️ Installation

### ✅ Option A — Automatic installer (recommended)

Open PowerShell and run:

```powershell
irm https://raw.githubusercontent.com/RAEN-DT/PyNetBridge/main/install.ps1 | iex
```

This will automatically:
1. Check Python 3.10+ is installed
2. Install `uv` if missing, then `pynet-mcp-bridge` from PyPI with `uv` (never `pip`)
3. Auto-detect and configure all installed AI clients:
   - **Claude Desktop** (standard and Microsoft Store versions)
   - **Claude Code** (VS Code extension / CLI)
   - **Cline** (VS Code extension)
   - **Roo Code** (VS Code extension)
   - **Codex CLI** (`~/.codex/config.toml`)

The `pynet-mcp-bridge` package includes:
| Package | Purpose |
| :--- | :--- |
| **pynet-mcp-bridge** | MCP server that connects AI models with desktop BIM tools via PyNET |
| **mcp[cli]** (1.x) | Model Context Protocol SDK and CLI tools |
| **psutil** | System process detection (finds running Autodesk instances) |

> Restart your AI client(s) after installation to apply changes.

### 📦 Python Libraries Starter Pack (optional)

Install the recommended Python libraries for PyNET scripting:

```powershell
irm https://raw.githubusercontent.com/RAEN-DT/PyNetBridge/main/install-libraries.ps1 | iex
```

This installs:
| Library | Purpose |
| :--- | :--- |
| **pandas** | Data analysis and manipulation |
| **plotly** | Interactive charts and visualizations |
| **matplotlib** | Static plots and graphs |
| **dash** | Web dashboards from Python |

> These are the third-party libraries listed under [Allowed Python Imports](#allowed-python-imports). Standard library modules (`json`, `sys`, `re`, etc.) are already included with Python.

### Prerequisites
* **PyNet Platform** plugin installed in Navisworks/Revit.
* Python 3.10 or higher → [python.org](https://www.python.org/downloads/) — **Python 3.14 is supported.**
* **uv** → [docs.astral.sh/uv](https://docs.astral.sh/uv/) — **required.** Both the installer and the Claude plugin launch the server with `uv`, so it must be installed and on your `PATH`. Install it with `winget install astral-sh.uv`.
* **Git** → [git-scm.com](https://git-scm.com/downloads) — required for VS Code extensions (Claude Code, Cline, Roo Code) to function correctly.
* For Cline / Roo Code: **VS Code** → [code.visualstudio.com](https://code.visualstudio.com/)

---

### 🧩 Option B — Claude plugin

The repository is also a Claude plugin (`pynet-bridge`). Install it in Claude Code with:

```
/plugin install pynet-bridge --marketplace RAEN-DT/PyNetBridge
```

The plugin starts the bridge from this repository's source with:

```
uv run --frozen --isolated --no-dev --no-build --no-config --no-python-downloads server.py
```

`uv` installs only the dependencies pinned in `uv.lock` (`mcp` and `psutil`). The plugin needs `uv` on your `PATH` and the PyNet plugin installed in your host application.

What the bridge does on your machine:
* **Runs** a local MCP server over stdio. It starts no other programs.
* **Talks** to the PyNet plugin of each running host application through a local Windows named pipe (`\\.\pipe\tool_runner_<pid>`), and to the PyNet BIM Viewer for VS Code over `http://127.0.0.1` (loopback only).
* **Reads** the running process list (to find host applications) and the PyNet guides file in `%LOCALAPPDATA%`.
* **Sends** nothing to RAEN Digital Tools or any third party, and fetches nothing from the internet.

### 🔧 Option C — Manual installation

**1. Install the package:**

```bash
uv tool install pynet-mcp-bridge
```

Use **uv only** — do not install with `pip`. A pip copy lands in a different interpreter from the
`pynet-bridge` launcher, so upgrades and fixes silently miss the environment that actually runs.

**2. Configure Claude Desktop:**

Add the following to your `claude_desktop_config.json`:
- Standard: `%APPDATA%\Claude\claude_desktop_config.json`
- Microsoft Store: `%LOCALAPPDATA%\Packages\Claude_*\LocalCache\Roaming\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "pynet-bridge": {
      "command": "pynet-bridge",
      "args": []
    }
  }
}
```

**3. Configure Claude Code (VS Code extension):**

Add to `%USERPROFILE%\.claude.json`:

```json
{
  "mcpServers": {
    "pynet-bridge": {
      "type": "stdio",
      "command": "pynet-bridge",
      "args": []
    }
  }
}
```

**4. Configure Cline:**

Add to `%APPDATA%\Code\User\globalStorage\saoudrizwan.claude-dev\settings\cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "pynet-bridge": {
      "type": "stdio",
      "command": "pynet-bridge",
      "args": []
    }
  }
}
```

**5. Configure Roo Code:**

Add to `%APPDATA%\Code\User\globalStorage\rooveterinaryinc.roo-cline\settings\mcp_settings.json`:

```json
{
  "mcpServers": {
    "pynet-bridge": {
      "type": "stdio",
      "command": "pynet-bridge",
      "args": []
    }
  }
}
```

**6. Configure Codex CLI:**

Add to `%USERPROFILE%\.codex\config.toml`:

```toml
[mcp_servers.pynet-bridge]
command = "C:/Users/<user>/.local/bin/pynet-bridge.exe"
args = []
```

---

## 🛠️ Available MCP Tools

These tools allow AI to fully control the PyNet environment, from UI creation to script execution and system monitoring.
Once connected, the AI will have access to the full suite of PyNet tools:

### 🧠 Core capabilities exposed to AI

### 🔍 System & Connection
* **list_active_instances**: Scans the system for running host processes with an active PyNet connection. Tekla entries show which Tekla instance (PID, window title) each PyNET is bound to; with several Teklas active, the AI confirms the model before targeting a PID.
* **check_plugin_status**: Handshake ping to verify the plugin listener is responsive.

### 🏗️ Module (Tab) Management
* **get_pynet_ui_layout**: Fetches the full UI structure (ButtonsModules and ScriptButtons).
* **create_pynet_module**: Creates a new custom Tab (ButtonsModule) in the Ribbon.
* **update_pynet_module**: Renames a module (max 30 characters, unique within the application). Cloud modules are read-only.
* **delete_pynet_module**: Permanently deletes a module and all its contents.

### 🔘 Button Management
* **get_buttons_data**: Lists all script buttons for a specific module ID.
* **deploy_script_button**: Installs a new ScriptButton into a specific module (Name, Script, Icon, Tooltip).
* **update_script_button**: Updates metadata for an existing ScriptButton or moves it to another module.
* **delete_script_button**: Permanently removes a ScriptButton from a module by Id.

### 💻 Execution & Console Control
* **send_command**: Direct script execution in the PyNet engine (Target PID, Script Name, Content).
* **get_output_window_status**: Checks if the output window is currently available/visible.
* **configure_output_window**: Toggles the visibility of the PyNet log/output window.

### 🧊 BIM Viewer Control (VS Code)
Drives the PyNet BIM Viewer open in VS Code. Reads clash data from the loaded `.pnt` package and controls the 3D view over a local (`127.0.0.1`) connection — nothing leaves your machine.
* **viewer_status**: Reports whether a PyNet BIM Viewer is open (port, package, data dir).
* **viewer_list_clashes**: Reads the loaded package's `clashes.json` and returns each clash with its `pnt_id` identifiers.
* **viewer_load_package**: Loads a `.pnt` into the open viewer, pushes the models, and returns a summary.
* **viewer_highlight_clash**: Highlights a clash pair by `pnt_id` (element A red, element B green).
* **viewer_fit**: Fits the camera to all models in the viewer.
* **viewer_clear**: Clears highlights and ghosting in the viewer.

---

## 💡 Usage Examples

These are realistic prompts you can give your AI client once PyNet Bridge is connected.

### Example 1 — Discover a running model and query it (read-only)

> **Prompt:** "Connect to my open Navisworks model and tell me how many items are in the current selection."

The AI calls `list_active_instances` to find the running Navisworks process (e.g. `Navisworks (PID 12345)`), then calls `send_command` with a short Python script that reads the active document's selection. **Expected output:** a message like `Current selection contains 42 items.`

### Example 2 — Run a clash-detection summary

> **Prompt:** "Give me a summary of clash test results in the open model and export the counts as a table."

The AI calls `list_active_instances`, then `send_command` with a script that iterates the `DocumentClash` results using the whitelisted `Autodesk.Navisworks.Clash` assembly and returns counts per test. **Expected output:** a table such as `Test 'Structure vs MEP': 17 active, 3 resolved`.

### Example 3 — Build a custom ribbon tool on the fly

> **Prompt:** "Create a new ribbon tab called 'QA' and add a button that runs my hide-empty-layers script."

The AI calls `create_pynet_module` (returns a new module ID), then `deploy_script_button` with the button name, script path, icon and tooltip. **Expected output:** `Button 'Hide Empty Layers' deployed to module QA.` — visible immediately in the Autodesk ribbon.

> ℹ️ Every script sent via `send_command` / `send_command_by_path` is first validated by the built-in static analyzer (see [Safe AI Execution](#-safe-ai-execution)). Scripts that violate the import/call whitelist are rejected before reaching Autodesk.

---

## 🛡️ Safe AI Execution

PyNet Bridge includes a built-in validation layer that ensures all AI-generated scripts are safe and controlled before execution.

✔ Prevents unsafe operations  
✔ Blocks unauthorized system access  
✔ Guarantees controlled interaction with BIM models  

**AI remains powerful**, but within safe boundaries

Starting from **v1.1.1**, the MCP server includes a built-in static analyzer that validates every script before it reaches the host application. All scripts are parsed and inspected at the bridge level — **rejected scripts never leave the MCP server**.

### Allowed CLR Assemblies
Only these .NET references are permitted via `clr.AddReference`:
- **Common:** `System`, `System.Windows.Forms`, `System.Drawing`, `System.Collections.Generic`
- **Navisworks:** `Autodesk.Navisworks.Api`, `.ComApi`, `.Interop.ComApi`, `.Clash`
- **Revit:** `RevitAPI`, `RevitAPIUI`
- **AutoCAD / Civil 3D / Map 3D:** `AcMgd`, `AcCoreMgd`, `AcDbMgd`, `AecBaseMgd`, `AecPropDataMgd`, `AeccDbMgd`, `ManagedMapApi`
- **Rhino:** `RhinoCommon`, `Rhino.UI`, `Eto`, `Grasshopper`
- **Tekla Structures:** `Tekla.Structures`, `.Model`, `.Drawing`, `.Datatype`, `.Dialog`, `.Catalogs`, `.Plugins`
- **RIB Presto:** none needed — scripts drive Presto through the `__presto__` scope variable (COM)
- **AVEVA UE (Model, Draw, Paragon), Admin and Lexicon:** `Aveva.Core.Database`, `.Geometry`, `.Utilities`, `Aveva.ApplicationFramework`, `.Presentation`, `PMLNet`
- **Robot Structural Analysis:** `Interop.RobotOM` (imported as `from RobotOM import ...`; scripts cast the `__robot__` scope variable to `IRobotApplication`)
- **BEXEL Manager:** `Bexel.API` (namespace `Bexel.Api`: `from Bexel.Api import Project, Application`)
- **PyNet plugins:** `Raen.Core.Pynet.*`, `Raen.{Product}.Pynet.*` (any version — e.g. `Raen.Core.Pynet.Resources`, `Raen.Navisworks.Pynet.2024`, `Raen.Civil3D.Pynet.2026`, `Raen.Rhino.Pynet.8`, `Raen.Tekla.Pynet.2026`, `Raen.Presto.Pynet`, `Raen.Aveva.Pynet.*`, `Raen.Robot.Pynet.2027`, `Raen.Bexel.Pynet`)

### Allowed Python Imports
`clr`, `sys`, `json`, `re`, `time`, `datetime`, `pathlib`, `typing`, `threading`, `collections`, `xml`, `math`, `pandas`, `plotly`, `matplotlib`, `dash`, `webbrowser`, `psutil`, `functools`, `openpyxl`, `uuid`, `zipfile`, `io`, `mimetypes`, `difflib`, `csv`, `ifcopenshell`, `numpy`, `shapely`, `qgis`, `processing`, `pypdf`, `docx`, `rhinoscriptsyntax`, `scriptcontext`

### Allowed Python Submodules
Some modules are allowed at the submodule level only, preventing access to dangerous siblings:

| Allowed | Blocked | Reason |
| :--- | :--- | :--- |
| `http.server` | `http.client`, `http.cookiejar` | Allow local HTTP serving, block outbound requests |

### Blocked Python Imports
`os`, `subprocess`, `shutil`, `socket`, `ctypes`, `pickle`, `importlib`, `urllib`, `signal`, `multiprocessing`, `tempfile`, `glob`, `inspect`, `code`, `codeop`

### Blocked Calls
`eval`, `exec`, `compile`, `__import__`, `getattr`, `setattr`, `delattr`, `globals`, `locals`, `vars`, `breakpoint`, `open`

### Blocked Attribute Access
`__builtins__`, `__subclasses__`, `__globals__`, `__code__`

> Any script that violates these rules is immediately rejected with a descriptive error message, without ever being sent to the plugin.

---

## 📂 Project Structure

* **pynet_mcp/**: Core MCP server logic (FastMCP).
* **pyproject.toml** / **uv.lock**: Package configuration and pinned dependencies.
* **.claude-plugin/plugin.json**, **.mcp.json**, **server.py**: Claude plugin manifest, MCP server declaration and entry point.

---

## 📥 Getting Started

Start building autonomous BIM workflows in minutes.

Install the bridge, connect your AI client, and turn natural language into real actions inside your models.

---

## ❓ FAQs

Have questions about installation, configuration, or usage? Check the full FAQ page:

👉 [PyNet FAQs](https://github.com/RAEN-DT/PyNet/wiki/PyNET-FAQs)

---

## 🔗 How This MCP Fits Into the Ecosystem

This MCP is part of a modular system designed to enable AI-driven BIM automation across desktop BIM tools.

This repository is designed to work alongside:

- PyNet Platform → Executes scripts inside Navisworks, Revit, Civil 3D, Rhino, Tekla Structures, RIB Presto, AVEVA UE, Robot Structural Analysis & BEXEL Manager via Python.NET  
- PyNet Library → Gives the AI context with a Python scripts library 

Together, these components enable:

Natural Language → AI → Python Script → PyNet → Host application → BIM Action

| Component | Repository | Purpose |
| :--- | :--- | :--- |
| **PyNet Platform** | [PyNet](https://github.com/RAEN-DT/PyNet) | Navisworks, Revit, Civil 3D, Rhino, Tekla Structures, RIB Presto, AVEVA UE, Robot Structural Analysis & BEXEL Manager plugin — hosts the Python.NET engine |
| **PyNet Bridge (MCP)** | This repo | MCP server - connects AI models to PyNET with including secure scripts validation|
| **PyNet Library** | [PyNetLibrary](https://github.com/RAEN-DT/PyNetLibrary) | Script reference library and AI context |


## 🔒 Privacy Policy

PyNet Bridge runs **entirely on your local machine**. It does **not** collect, store, or transmit any personal data, telemetry, or analytics.

* **No data collection:** The server does not send any information to RAEN Digital Tools or any third party.
* **Local-only communication:** The MCP server talks to the PyNet plugin inside each host application through local Windows named pipes, and to the PyNet BIM Viewer only over the loopback address `127.0.0.1`. There are no remote endpoints — nothing leaves your computer.
* **Your scripts and model data** stay on your machine and are only processed by the AI client you have connected.

Full privacy policy: **https://privacy.raendt.com/**

## 🆘 Support

* **Issues / bug reports:** [GitHub Issues](https://github.com/RAEN-DT/PyNetBridge/issues)
* **FAQ:** [PyNet FAQs](https://github.com/RAEN-DT/PyNet/wiki/PyNET-FAQs)
* **Contact:** info@raendt.com

## 🖥️ Platform Support

PyNet Bridge is **Windows-only**. It relies on Windows-specific local communication facilities and on desktop BIM applications (Navisworks, Revit, Civil 3D, Rhino, Tekla Structures, RIB Presto, AVEVA UE, Robot Structural Analysis, BEXEL Manager), which are Windows products. macOS and Linux are not supported.

## 📄 License

This project is licensed under the MIT License.

---

mcp-name: io.github.RAEN-DT/pynet-mcp-bridge

<p align="center">
  <img src="https://raw.githubusercontent.com/RAEN-DT/PyNetBridge/main/Assets/RAENDigitalTools.png" alt="RAEN Digital Tools" width="180"><br/><br/>
  <sub>© 2026 RAEN Digital Tools · Todos los derechos reservados.<br/>
  Obra inscrita en el Registro de la Propiedad Intelectual de la Comunidad de Madrid.</sub>
</p>
