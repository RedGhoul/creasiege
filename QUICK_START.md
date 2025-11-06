# CreaSiege - Quick Start Guide

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Project Setup](#project-setup)
3. [Opening the Project](#opening-the-project)
4. [Understanding the Editor](#understanding-the-editor)
5. [Building and Running](#building-and-running)
6. [First Steps in Development](#first-steps-in-development)
7. [Common Tasks](#common-tasks)
8. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### Required Software
- **Unity 2018.3.0f2** (exact version required)
  - Download from Unity Download Archive: https://unity3d.com/get-unity/download/archive
  - Install with **Windows Build Support** module

### Recommended Tools
- **Visual Studio 2017 or later** (or Visual Studio Code with C# extension)
- **Git** for version control
- **Text editor** for JSON file editing

### System Requirements
- **OS**: Windows 7 SP1+, macOS 10.12+, Ubuntu 16.04+
- **Graphics**: DX10, DX11, DX12 capable GPU
- **RAM**: 4GB minimum, 8GB recommended
- **Disk Space**: 2GB for project files

---

## Project Setup

### 1. Clone or Download the Repository

```bash
git clone <repository-url>
cd creasiege
```

### 2. Verify Directory Structure

Ensure these directories exist:
```
creasiege/
├── Assets/
├── ProjectSettings/
├── Packages/
├── AssetBundles/
├── Data/
│   └── Vehicles/
└── README.md
```

### 3. Install Dependencies

All dependencies are included:
- **Newtonsoft.Json.dll** in `Assets/Plugins/`
- Unity packages defined in `Packages/manifest.json`

No additional installation required.

---

## Opening the Project

### Step 1: Launch Unity Hub
1. Open **Unity Hub**
2. Click **Add** button
3. Navigate to the `creasiege` folder
4. Select the folder and click **Select Folder**

### Step 2: Set Unity Version
1. In Unity Hub, locate the CreaSiege project
2. Click the Unity version dropdown
3. Select **2018.3.0f2**
4. If not installed, click **Install** and download it first

### Step 3: Open Project
1. Double-click the project in Unity Hub
2. Unity will import all assets (first import takes 2-5 minutes)
3. Wait for compilation to complete

### Step 4: Verify Project is Working
1. Open `Assets/Scenes/Menu.unity`
2. Press **Play** button in Unity Editor
3. You should see the main menu
4. If errors appear, check [Troubleshooting](#troubleshooting)

---

## Understanding the Editor

### Scene Structure

The project has two main scenes:

#### 1. Menu Scene (`Assets/Scenes/Menu.unity`)
- Main menu interface
- Level selection system
- Entry point of the game

**Key GameObjects:**
- `Canvas` - UI elements
- `MenuManager` - Level loading logic

#### 2. Game Scene (`Assets/Scenes/Game.unity`)
- Main gameplay scene
- Vehicle editor and play mode
- Camera system

**Key GameObjects:**
- `DataManager` - Global state manager (DontDestroyOnLoad)
- `Vehicle` - Player's vehicle with VehicleEditorController
- `Main Camera` - OrbitalCamera component
- `Canvas` - Main UI (UIVehicleEditor)

#### 3. Level Scenes (`Assets/Scenes/levels/`)
- Level01.unity - First Rescue mission
- Level02.unity - Asteroid Belt mission
- Level03.unity - Pirates mission

**Loaded additively during Play mode**

### Project Window Organization

**Important Folders:**
- `Scripts/` - All C# code
  - `Parts/` - Vehicle part system
  - `UI/` - User interface scripts
  - `Properties/` - Property system
- `Scenes/` - Unity scenes
- `Prefabs/` - Reusable GameObjects
  - `Parts/` - Part prefabs
  - `UI/` - UI component prefabs
- `Materials/` - Visual materials
- `StreamingAssets/` - Runtime loaded files
  - `levels.json` - Level definitions

### Inspector Key Components

#### VehicleEditorController (on Vehicle GameObject)
- **Script**: Main gameplay controller
- **Rigidbody**: Vehicle physics
- **Properties**: Tool settings, preview materials

#### DataManager (singleton)
- **Mode**: Edit / Play
- **Mission Type**: None / Rescue / Destroy Enemies
- **Execution Order**: -1000 (starts first)

#### OrbitalCamera (on Main Camera)
- **Target**: What camera looks at
- **Distance**: Zoom range (5-15)
- **Rotation Speed**: Mouse sensitivity
- **Smooth Time**: Camera smoothness

---

## Building and Running

### Running in Unity Editor

**Quick Play:**
1. Open `Menu.unity` scene
2. Press **Play** button (or `Ctrl+P`)
3. Select a level from menu
4. Build your vehicle and press Play mode

**Direct Game Scene:**
1. Open `Game.unity` scene
2. Press **Play** button
3. Start building immediately (no level selected)

### Building Asset Bundles

Asset bundles must be built before creating a standalone build.

**Steps:**
1. In Unity Editor, go to **Assets → Build AssetBundles**
2. Wait for build to complete
3. Bundles are generated in `AssetBundles/StandaloneWindows/`

**Bundle Structure:**
```
AssetBundles/StandaloneWindows/
├── shared              # Materials, shared assets
├── levels/
│   ├── level01
│   ├── level02
│   └── level03
└── parts/
    ├── 00_bloc
    ├── 01_slopeedge
    ├── 02_roundedge
    ├── 03_thruster
    ├── 04_weapon
    ├── 05_octocylinder
    └── 06_octosphere
```

### Building Standalone Game

**Steps:**
1. Go to **File → Build Settings**
2. Click **Add Open Scenes** to add Menu and Game scenes
3. Select **Platform: PC, Mac & Linux Standalone**
4. Set **Target Platform: Windows**
5. Click **Build**
6. Choose output folder
7. Wait for build completion

**Build Output:**
```
Build/
├── CreaSiege.exe
├── CreaSiege_Data/
├── AssetBundles/          # Copy from project
├── Data/                  # Copy from project
└── UnityPlayer.dll
```

**Important:** Copy `AssetBundles/` and `Data/` folders to build directory.

---

## First Steps in Development

### 1. Explore Existing Parts

**View Part Prefabs:**
1. Navigate to `Assets/Prefabs/Parts/`
2. Double-click `Core.prefab`
3. Examine components:
   - **MeshRenderer** - Visual appearance
   - **Collider** - Physics collision
   - **Part** script - Part logic
   - **Joint0, Joint1...** - Connection points

**Key Properties:**
- `mass` - Affects vehicle weight
- `health` - Durability
- `isRoot` - Marks Core part
- `properties` - Configurable settings

### 2. Test Vehicle Building

**In Unity Editor:**
1. Open `Game.unity`
2. Press **Play**
3. Click part buttons in UI (left panel)
4. Move mouse to position part
5. Left-click to attach
6. Press **R** to rotate
7. Press **F** to switch joint
8. Click **Play** button to test vehicle

**Edit Mode Controls:**
- **Left-click**: Place/Select/Erase (depends on tool)
- **Right-click + drag**: Rotate camera
- **Scroll wheel**: Zoom
- **WASD**: Move camera
- **Space/Shift**: Up/Down
- **R**: Rotate preview part
- **F**: Switch joint
- **Delete**: Remove selected parts

**Play Mode Controls:**
- **WASD/Arrows**: Thruster activation (if bound)
- **Space/Shift**: Forward/backward thrust
- **Left-click**: Fire weapons
- **Right-click + drag**: Rotate camera
- **Ctrl**: Increase drag for stability

### 3. Create a Simple Vehicle

**Tutorial: Build a Basic Rocket**

1. **Start in Edit Mode**
   - Core part is already placed (cannot be removed)

2. **Add Thrusters**
   - Select "Thruster" from part list
   - Attach to bottom of Core
   - Press R to rotate if needed

3. **Add Weapon (Optional)**
   - Select "Weapon" from part list
   - Attach to front of Core

4. **Test in Play Mode**
   - Click **Play** button in UI
   - Observe vehicle physics
   - Test controls

5. **Save Vehicle**
   - Return to Edit mode
   - Click **Save** button
   - Enter name: "MyFirstRocket"
   - Vehicle saved to `Data/Vehicles/MyFirstRocket.vehicle`

### 4. Examine a Script

**Open VehicleEditorController.cs:**
1. Navigate to `Assets/Scripts/VehicleEditorController.cs`
2. Double-click to open in your IDE
3. Find the `Update()` method (line ~125)
4. Observe tool switching logic

**Key Code Sections:**
```csharp
// Line 125: Main update loop
void Update()
{
    switch (tool)
    {
        case Tool.Place: UpdatePlaceTool(); break;
        case Tool.Select: UpdateSelectTool(); break;
        case Tool.Erase: UpdateEraseTool(); break;
    }
}

// Line 149: Place tool logic
void UpdatePlaceTool()
{
    // Part preview movement
    // Joint detection
    // Attachment on click
}
```

### 5. Modify a Part Property

**Example: Change Thruster Power**

1. Open `Assets/Scripts/Parts/Thruster.cs`
2. Find line ~58:
   ```csharp
   rb.AddForceAtPosition(transform.up * power, transform.position);
   ```
3. Change `power` calculation or add multiplier:
   ```csharp
   rb.AddForceAtPosition(transform.up * power * 2f, transform.position);
   ```
4. Save file
5. Return to Unity Editor (auto-recompiles)
6. Test increased thrust in Play mode

---

## Common Tasks

### Add a New Level

**1. Create Level JSON Entry**

Edit `Assets/StreamingAssets/levels.json`:
```json
{
  "levels": [
    {
      "name": "New Mission",
      "type": 1,
      "path": "level04",
      "description": "Your mission description here..."
    }
  ]
}
```

**Mission Types:**
- `1` = Rescue People
- `2` = Destroy Enemies

**2. Create Level Scene**

1. In Unity: **File → New Scene**
2. Add environment objects (asteroids, obstacles)
3. For Rescue mission: Add RescueMission zone
4. For Destroy mission: Add Enemy prefabs
5. Save as `Assets/Scenes/levels/Level04.unity`

**3. Build Asset Bundle**

1. Select Level04.unity in Project window
2. In Inspector, set **AssetBundle → levels/level04**
3. Go to **Assets → Build AssetBundles**

### Save and Load Vehicles

**Programmatic Save:**
```csharp
VehicleEditorController vec = FindObjectOfType<VehicleEditorController>();
vec.Serialize("MyVehicle");  // Saves to Data/Vehicles/MyVehicle.vehicle
```

**Programmatic Load:**
```csharp
VehicleEditorController vec = FindObjectOfType<VehicleEditorController>();
StartCoroutine(vec.Deserialize("MyVehicle"));
```

**Manual File Editing:**
1. Navigate to `Data/Vehicles/`
2. Open any `.vehicle` file in text editor
3. JSON format allows manual editing
4. Change part names, properties, positions

### Add Custom Part Type

See [MODIFYING_GUIDE.md](MODIFYING_GUIDE.md#creating-a-new-part-type) for detailed steps.

### Debug Common Issues

**Enable Console Logs:**
1. In Unity: **Window → General → Console**
2. View runtime errors and warnings
3. Use `Debug.Log()` in scripts for custom logging

**Example Debugging:**
```csharp
void Update()
{
    Debug.Log("Current tool: " + tool);
    Debug.Log("Part count: " + GetComponentsInChildren<Part>().Length);
}
```

---

## Troubleshooting

### Unity won't open the project

**Solution:**
- Verify Unity version is exactly **2018.3.0f2**
- Delete `Library/` folder and reopen (forces reimport)
- Check Unity Hub for version compatibility warnings

### Asset bundle errors on play

**Error:** "Failed to load asset bundle..."

**Solution:**
1. Build asset bundles: **Assets → Build AssetBundles**
2. Verify bundles exist in `AssetBundles/StandaloneWindows/`
3. Check StreamingAssets path is correct

### Parts not appearing in UI

**Solution:**
1. Verify part prefabs are in `Assets/Prefabs/Parts/`
2. Check asset bundle assignments in Inspector
3. Rebuild asset bundles
4. Restart Unity Editor

### Vehicle falls apart in Play mode

**Causes:**
- Parts not properly attached
- Mass too high causing physics instability
- Joints disconnected

**Solution:**
1. Return to Edit mode
2. Check all parts are connected (green joints)
3. Reduce part count or mass values
4. Test with simple vehicle first

### Compilation errors

**Error:** "CS0246: The type or namespace..."

**Solution:**
1. Check all scripts are in `Assets/Scripts/`
2. Verify Newtonsoft.Json.dll is in `Assets/Plugins/`
3. Reimport scripts: Right-click → **Reimport**
4. Restart Unity Editor

### Camera not responding

**Solution:**
1. Verify OrbitalCamera component on Main Camera
2. Check target is set to Vehicle GameObject
3. Test with right-click + drag for rotation
4. Reset camera position in Inspector

### Standalone build crashes

**Solution:**
1. Copy `AssetBundles/` to build directory
2. Copy `Data/` to build directory
3. Verify levels.json is in correct location
4. Check Player.log in build directory for errors

**Player.log Location:**
- Windows: `%USERPROFILE%\AppData\LocalLow\CompanyName\GameName\`
- Mac: `~/Library/Logs/Company Name/Product Name/`
- Linux: `~/.config/unity3d/CompanyName/ProductName/`

---

## Next Steps

Now that you have the project running:

1. **Read the Architecture Guide**: [ARCHITECTURE.md](ARCHITECTURE.md)
   - Understand code flow and systems
   - Learn about key classes

2. **Follow Modification Tutorials**: [MODIFYING_GUIDE.md](MODIFYING_GUIDE.md)
   - Create custom parts
   - Add new weapons
   - Modify game mechanics

3. **Experiment:**
   - Build complex vehicles
   - Create new levels
   - Add visual effects
   - Adjust physics parameters

4. **Join Development:**
   - Report bugs via GitHub issues
   - Submit pull requests
   - Share custom content

---

## Additional Resources

### Unity Documentation
- Unity 2018.3 Manual: https://docs.unity3d.com/2018.3/Documentation/Manual/
- Scripting API: https://docs.unity3d.com/2018.3/Documentation/ScriptReference/

### C# Resources
- Microsoft C# Guide: https://docs.microsoft.com/en-us/dotnet/csharp/

### Project-Specific
- [ARCHITECTURE.md](ARCHITECTURE.md) - Code structure and systems
- [MODIFYING_GUIDE.md](MODIFYING_GUIDE.md) - Step-by-step modification guides
- [README.md](README.md) - Project overview

---

**Need help?** Check the troubleshooting section or open an issue on GitHub.
