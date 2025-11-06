# CreaSiege - Game Architecture Documentation

## Table of Contents
1. [Overview](#overview)
2. [Project Structure](#project-structure)
3. [Game Initialization Flow](#game-initialization-flow)
4. [Core Systems](#core-systems)
5. [Data Flow](#data-flow)
6. [Key Classes Reference](#key-classes-reference)

---

## Overview

CreaSiege is a Unity-based vehicle construction and control game inspired by Besiege. Players build spacecraft using modular parts and complete missions in space environments.

**Engine**: Unity 2018.3.0f2
**Language**: C# (.NET Framework)
**Total Code**: ~2,946 lines across 29 classes

### Game Loop
```
Menu Scene → Game Scene → Level Scene (Additive)
     ↓             ↓              ↓
Level Selection | Edit Mode | Play Mode | Mission Complete
```

---

## Project Structure

```
/home/user/creasiege/
├── Assets/
│   ├── Scripts/                    # C# source code
│   │   ├── Parts/                  # Vehicle part system
│   │   │   ├── Part.cs             # Base part class (261 lines)
│   │   │   ├── PartJoint.cs        # Connection system (84 lines)
│   │   │   ├── Thruster.cs         # Propulsion parts (80 lines)
│   │   │   └── Gun.cs              # Weapon parts (109 lines)
│   │   ├── Properties/             # Dynamic property system
│   │   │   └── Property.cs         # Generic property wrapper (113 lines)
│   │   ├── UI/                     # User interface controllers
│   │   │   ├── UIVehicleEditor.cs  # Main UI controller (293 lines)
│   │   │   ├── UIMenu.cs           # Menu system (150 lines)
│   │   │   ├── UIPartProperties.cs # Property editor panel (65 lines)
│   │   │   └── VehiclePanel.cs     # Save/load UI (47 lines)
│   │   ├── DataManager.cs          # Global state manager (169 lines)
│   │   ├── VehicleEditorController.cs  # Main gameplay controller (419 lines)
│   │   ├── OrbitalCamera.cs        # Camera system (184 lines)
│   │   ├── CameraTarget.cs         # Camera targeting (78 lines)
│   │   ├── Enemy.cs                # Enemy AI (37 lines)
│   │   ├── EnemyWeapon.cs          # Enemy weapons (51 lines)
│   │   ├── Projectile.cs           # Bullet physics (59 lines)
│   │   ├── RescueMission.cs        # Mission logic (58 lines)
│   │   ├── Debris.cs               # Destroyed parts (44 lines)
│   │   └── AssetBundleManager.cs   # Asset loading (64 lines)
│   ├── Scenes/
│   │   ├── Menu.unity              # Main menu (79 KB)
│   │   ├── Game.unity              # Main game scene (308 KB)
│   │   └── levels/                 # Mission levels
│   │       ├── Level01.unity       # First Rescue mission
│   │       ├── Level02.unity       # Asteroid Belt mission
│   │       └── Level03.unity       # Pirates mission
│   ├── Prefabs/                    # Reusable GameObjects
│   │   ├── Managers/               # System managers
│   │   ├── Parts/                  # Vehicle part prefabs
│   │   └── UI/                     # UI components
│   ├── Materials/                  # Shader materials
│   ├── Models/                     # 3D assets
│   ├── Textures/                   # Image assets
│   ├── Shader/                     # Custom shaders (3 files)
│   ├── Plugins/                    # Newtonsoft.Json.dll
│   ├── Resources/                  # Runtime-loaded resources
│   └── StreamingAssets/            # Asset bundles and config
│       └── levels.json             # Level definitions
├── AssetBundles/                   # Compiled asset bundles
│   └── StandaloneWindows/
│       ├── levels/                 # Level bundles (01-03)
│       └── parts/                  # Part bundles
├── Data/                           # Runtime persistent data
│   └── Vehicles/                   # Saved vehicle files (.vehicle)
├── ProjectSettings/                # Unity configuration
└── Packages/                       # Package dependencies
```

---

## Game Initialization Flow

### Detailed Startup Sequence

```
1. Unity Engine Start
   ↓
2. Menu.unity Scene Loaded
   ↓
3. UIMenu.Start()
   ├─ Load levels.json from StreamingAssets
   ├─ Parse JSON using Newtonsoft.Json
   ├─ Create level selection buttons
   └─ Display menu UI
   ↓
4. Player Selects Level
   ↓
5. Game.unity Scene Loaded
   ↓
6. DataManager.Start() [Execution Order: -1000]
   ├─ Create singleton instance
   ├─ Load shared asset bundle
   ├─ Initialize game state (mode, missionType)
   └─ DontDestroyOnLoad() - persist across scenes
   ↓
7. VehicleEditorController.Start()
   ├─ Register mode change listeners
   ├─ Register part selection listeners
   ├─ Load default vehicle (Basic.vehicle)
   └─ Initialize vehicle rigidbody
   ↓
8. UIVehicleEditor.Start()
   ├─ Call DataManager.LoadPartBundles()
   ├─ Extract part prefabs from bundles
   ├─ Generate part selection buttons
   ├─ Register UI event listeners
   └─ Set initial mode to EDIT
   ↓
9. Level Scene Loaded Additively
   ├─ Instantiate enemies (if DestroyEnemies mission)
   ├─ Instantiate rescue zones (if Rescue mission)
   └─ Set mission objectives
   ↓
10. Gameplay Ready
    ├─ EDIT MODE: Player constructs vehicle
    └─ PLAY MODE: Player controls vehicle and completes mission
```

---

## Core Systems

### 1. Vehicle Construction System

The vehicle building system uses a joint-based attachment mechanism.

#### Part Hierarchy
```
Vehicle GameObject
├── VehicleEditorController (script)
├── Rigidbody (physics)
└── Children:
    ├── Core (Part, isRoot=true) - Mandatory center piece
    ├── Thruster (Part, Weapon)
    ├── Gun (Part, Weapon)
    ├── Bloc (Part)
    └── ... more parts
```

#### Key Components

**Part.cs** (`Assets/Scripts/Parts/Part.cs:1`)
- Base class for all vehicle parts
- Properties:
  - `isRoot`: Marks the mandatory Core part
  - `mass`: Affects vehicle physics
  - `health`: Damage tracking
  - `m_rootJoint`: Connection point to parent
  - `angle`: Rotation around attachment point
  - `properties[]`: Configurable parameters

**Key Methods:**
- `AttachTo(PartJoint joint)`: Position part relative to joint
- `Detach()`: Remove from parent
- `Destroy()`: Handle destruction with explosion
- `DestroyRecursively()`: Cascade destruction to children
- `Serialize()/Deserialize()`: Save/load vehicle data

**PartJoint.cs** (`Assets/Scripts/Parts/PartJoint.cs:1`)
- Connection points on parts
- Uses SphereCollider trigger (radius configured per part)
- Bidirectional connection tracking
- Detection logic:
  ```csharp
  // Finds joints within 2.0f radius using Physics.OverlapSphere
  PartJoint GetNearestJoint(Vector3 position)
  List<PartJoint> GetAllJointInRadius()
  ```

#### Specialized Part Types

**Thruster** (`Assets/Scripts/Parts/Thruster.cs:1`)
- Adds `Key` property for activation binding
- Applies force in transform.up direction
- Auto-align mode: activates based on orientation
- Manual mode: responds to key binding
- Particle system for visual feedback

**Gun** (`Assets/Scripts/Parts/Gun.cs:1`)
- Properties: Follow Camera, Angle A/B, Key Binding
- Turret head with smooth rotation
- Auto-aim at camera direction (Play mode)
- Fire rate: 1 projectile per 0.3 seconds
- Spawns projectiles at `shotStart` transform

### 2. Physics System

#### Mass and Center of Mass
```csharp
// VehicleEditorController.cs:388
void ComputeCenterOfMass()
{
    Vector3 com = Vector3.zero;
    float massSum = 0f;

    foreach (Part part in GetComponentsInChildren<Part>())
    {
        massSum += part.mass;
        com += (part.mass * part.localPosition) / massSum;
    }

    rb.centerOfMass = com;
    rb.mass = massSum;
}
```

#### Physics States
- **Edit Mode**: Rigidbody is kinematic (frozen)
- **Play Mode**: Rigidbody is dynamic (physics-enabled)
- **Stability**: Hold Ctrl to increase drag for precise control

### 3. Game Mode System

#### Mode Switching Flow
```
EDIT MODE
├─ Vehicle editing tools active
├─ Physics disabled (kinematic)
├─ UI shows part list and tools
└─ Vehicle saved to tmp.vehicle
    ↓ [Player presses Play button]
PLAY MODE
├─ Load vehicle from tmp.vehicle
├─ Enable physics (dynamic)
├─ Load level additively
├─ Activate controls and weapons
└─ Mission timer starts
    ↓ [Mission complete or return to Edit]
BACK TO EDIT MODE
├─ Save current state to tmp.vehicle
├─ Reload vehicle
├─ Disable physics
└─ Destroy debris and level objects
```

**Implementation:** `DataManager.cs:56`
```csharp
public enum Mode { Edit, Play }
public Mode mode { get; set; }  // Triggers onModeChange event
```

### 4. Tool System

**VehicleEditorController.cs:419** manages four tools:

#### Place Tool
- Preview part movement with mouse raycast
- Snap to nearest joint within 2.0f radius
- **Controls:**
  - Left-click: Attach part
  - R key: Rotate 90 degrees
  - F key: Switch attachment joint
  - Preview disabled during UI hover

#### Select Tool
- Left-click: Select single part
- Ctrl+Click: Multi-select
- Delete key: Remove selected parts recursively
- Shows properties in UI panel

#### Erase Tool
- Single-click destruction
- Recursive deletion of child parts
- Immediate center of mass recalculation

#### Clear Tool
- Removes all non-root parts
- Triggered via UI button
- Preserves Core part

### 5. Mission System

**Mission Types:**
```csharp
// DataManager.cs:27
public enum MissionType
{
    None,              // Free play
    RescuePeople,      // Reach target within time limit
    DestroyEnemies     // Eliminate all enemies
}
```

**RescueMission.cs** (`Assets/Scripts/RescueMission.cs:1`)
- Trigger zone detection (`OnTriggerEnter/Exit`)
- Timer countdown when player nearby
- Auto-completion when timer reaches 0

**Enemy System:**
- `Enemy.cs`: Health, damage, death explosion
- `EnemyWeapon.cs`: Auto-targeting, random fire intervals (1-2s)
- Spawns enemy projectiles toward player

### 6. Camera System

**OrbitalCamera.cs** (`Assets/Scripts/OrbitalCamera.cs:1`)
- Orbital movement around target
- Mouse controls: Right-click + drag to rotate
- Scroll wheel: Zoom (range 5-15 units)
- Collision detection with environment
- Smooth damped movement

**CameraTarget.cs** (`Assets/Scripts/CameraTarget.cs:1`)
- Switches target between Edit and Play modes
- Manual mode toggle (middle mouse button)
- Smooth camera repositioning

### 7. Asset Bundle System

**AssetBundleManager.cs** (`Assets/Scripts/AssetBundleManager.cs:1`)
- Static utility class for bundle management
- Caches loaded bundles in Dictionary
- Methods:
  - `LoadBundle(string path)`: Load from StreamingAssets
  - `UnloadBundle(string name)`: Release from memory
  - `GetAssetFromBundle<T>(string bundleName, string assetName)`
  - `ListBundles(string bundleName)`: List all assets

**Bundle Structure:**
```
AssetBundles/StandaloneWindows/
├── shared                      # Materials, effects
├── levels/
│   ├── level01                 # Mission scenes
│   ├── level02
│   └── level03
└── parts/
    ├── 00_bloc                 # Part prefabs
    ├── 01_slopeedge
    ├── 02_roundedge
    ├── 03_thruster
    ├── 04_weapon
    ├── 05_octocylinder
    └── 06_octosphere
```

---

## Data Flow

### Vehicle Serialization

#### Save Flow
```
VehicleEditorController.Serialize()
  ↓
For each Part:
  └─ Part.Serialize()
       ↓
     For each Property:
       └─ Property.Serialize()
  ↓
JSONVehicle object created
  ↓
JsonUtility.ToJson()
  ↓
File.WriteAllText("Data/Vehicles/{name}.vehicle")
```

#### Load Flow
```
File.ReadAllText("Data/Vehicles/{name}.vehicle")
  ↓
JsonUtility.FromJson<JSONVehicle>()
  ↓
For each JSONPart:
  ├─ DataManager.GetPrefabFromName(prefabName)
  ├─ Instantiate(prefab)
  ├─ Part.Deserialize(jsonPart)
  └─ Part.AttachTo(parentJoint)
  ↓
VehicleEditorController.ComputeCenterOfMass()
```

#### JSON Format
```json
{
  "version": "0.0.1",
  "name": "MyVehicle",
  "parts": [
    {
      "id": 0,
      "prefabName": "Core",
      "partTargetId": -1,
      "rootJoint": 0,
      "constraintJoint": -1,
      "angle": 0.0,
      "properties": [
        {
          "type": "Key",
          "keyValue": 119,
          "floatValue": 0.0,
          "boolValue": false
        }
      ]
    }
  ]
}
```

### Input Event Flow

#### Edit Mode
```
Update() in VehicleEditorController
├─ Mouse movement → OrbitalCamera.Rotate()
├─ Scroll wheel → OrbitalCamera.Zoom()
├─ WASD/Arrows → CameraTarget.Move()
├─ Space/Shift → CameraTarget.MoveVertical()
├─ R key → RotatePreview()
├─ F key → SwitchRootJoint()
├─ Left click → PlacePart() / SelectPart() / ErasePart()
└─ Delete → DeleteSelected()
```

#### Play Mode
```
Update() in Thruster/Gun
├─ Key bindings → Thruster.ApplyForce()
├─ Mouse position → Gun.RotateTurret()
├─ Left click → Gun.Fire()
└─ Camera controls → OrbitalCamera movement
```

### Damage and Destruction Flow
```
Projectile.OnTriggerEnter()
  ↓
Part.GetDamage(amount)
  ↓
health -= amount
  ↓
if (health <= 0):
  Part.Destroy()
    ├─ Instantiate(explosion)
    ├─ Create Debris for children
    ├─ DestroyRecursively()
    └─ Update vehicle mass
```

---

## Key Classes Reference

### Core Systems

| Class | File | Lines | Responsibility |
|-------|------|-------|----------------|
| **DataManager** | DataManager.cs | 169 | Singleton manager for game state, asset loading, mode management |
| **VehicleEditorController** | VehicleEditorController.cs | 419 | Main controller for vehicle editing, tools, physics |
| **AssetBundleManager** | AssetBundleManager.cs | 64 | Static utility for loading/caching asset bundles |

### Part System

| Class | File | Lines | Responsibility |
|-------|------|-------|----------------|
| **Part** | Parts/Part.cs | 261 | Base part class with attachment, damage, serialization |
| **PartJoint** | Parts/PartJoint.cs | 84 | Connection point logic and joint detection |
| **Thruster** | Parts/Thruster.cs | 80 | Propulsion part with force application |
| **Gun** | Parts/Gun.cs | 109 | Weapon part with turret and firing |

### UI System

| Class | File | Lines | Responsibility |
|-------|------|-------|----------------|
| **UIVehicleEditor** | UI/UIVehicleEditor.cs | 293 | Main gameplay UI controller |
| **UIMenu** | UI/UIMenu.cs | 150 | Menu system and level selection |
| **UIPartProperties** | UI/UIPartProperties.cs | 65 | Property editor panel |
| **VehiclePanel** | UI/VehiclePanel.cs | 47 | Save/load vehicle UI |

### Camera System

| Class | File | Lines | Responsibility |
|-------|------|-------|----------------|
| **OrbitalCamera** | OrbitalCamera.cs | 184 | 3D orbital camera with zoom and rotation |
| **CameraTarget** | CameraTarget.cs | 78 | Camera target switching and movement |

### Mission System

| Class | File | Lines | Responsibility |
|-------|------|-------|----------------|
| **RescueMission** | RescueMission.cs | 58 | Rescue objective logic with timer |
| **Enemy** | Enemy.cs | 37 | Enemy AI with health and weapons |
| **EnemyWeapon** | EnemyWeapon.cs | 51 | Enemy shooting behavior |

### Utilities

| Class | File | Lines | Responsibility |
|-------|------|-------|----------------|
| **Projectile** | Projectile.cs | 59 | Bullet physics and collision detection |
| **Debris** | Debris.cs | 44 | Destroyed part handling |
| **Property** | Properties/Property.cs | 113 | Generic property wrapper system |
| **DirectoryManager** | DirectoryManager.cs | 31 | Data folder management |

---

## Architecture Patterns

### 1. Singleton Pattern
**DataManager** ensures single global instance:
```csharp
public static DataManager instance = null;

[DefaultExecutionOrder(-1000)]
void Start()
{
    instance = this;
    DontDestroyOnLoad(gameObject);
}
```

### 2. Component System
MonoBehaviours attached to GameObjects for modular behavior:
- Vehicle entity: `VehicleEditorController`
- Part entities: `Part`, `Thruster`, `Gun`
- Enemy entities: `Enemy`, `EnemyWeapon`

### 3. Observer Pattern
UnityEvents for decoupled communication:
```csharp
// DataManager.cs
onModeChange.AddListener(HandleModeChange);
onPartChange.AddListener(UpdatePartPreview);
```

### 4. Property System
Generic `Property` wrapper with `Ref<T>` for serialization:
```csharp
public class Ref<T>
{
    private T[] m_ref;  // Array for JSON serialization
    public T asValue { get; set; }
}
```

### 5. Static Utility Pattern
**AssetBundleManager** provides centralized asset loading without instantiation.

---

## Navigation Guide for New Developers

| **Want to understand...** | **Start with...** |
|---------------------------|-------------------|
| How parts attach | `PartJoint.cs:AttachTo()` |
| How vehicles are saved | `VehicleEditorController.cs:Serialize()` |
| How thrusters work | `Thruster.cs:Update()` |
| How weapons fire | `Gun.cs:ShootCoroutine()` |
| How missions work | `RescueMission.cs` + `DataManager.missionType` |
| How enemies attack | `Enemy.cs` + `EnemyWeapon.cs` |
| How camera controls work | `OrbitalCamera.cs` + `CameraTarget.cs` |
| How UI updates | `UIVehicleEditor.cs` event listeners |
| How assets load | `AssetBundleManager.cs` static methods |
| How modes switch | `DataManager.mode` property |

---

## Configuration Files

### levels.json
**Location:** `Assets/StreamingAssets/levels.json`

```json
{
  "levels": [
    {
      "name": "First Rescue",
      "type": 1,
      "path": "level01",
      "description": "A person is drifting across the Space..."
    }
  ]
}
```

### Vehicle Files (.vehicle)
**Location:** `Data/Vehicles/`
**Format:** JSON using Unity's JsonUtility

---

## Technical Insights

1. **Joint Detection**: Uses `Physics.OverlapSphere` on "Joints" layer for real-time placement feedback
2. **Physics Optimization**: Center of mass calculated only on structural changes, not every frame
3. **Dynamic Content**: Asset bundles enable infinite expansion without rebuilds
4. **State Preservation**: Temporary vehicle file (`tmp.vehicle`) preserves state during mode transitions
5. **Recursive Destruction**: Breaking parts cascade through attached children for realistic destruction
6. **Distributed Forces**: Thrusters use `AddForceAtPosition()` at joint locations for realistic physics

---

**For more information, see:**
- [Quick Start Guide](QUICK_START.md)
- [Modification Guide](MODIFYING_GUIDE.md)
