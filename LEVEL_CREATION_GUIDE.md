# CreaSiege - Level Creation Guide

## Table of Contents
1. [Introduction](#introduction)
2. [Understanding Level Structure](#understanding-level-structure)
3. [Mission Types](#mission-types)
4. [Creating Your First Level](#creating-your-first-level)
5. [Creating a Rescue Mission Level](#creating-a-rescue-mission-level)
6. [Creating a Destroy Enemies Level](#creating-a-destroy-enemies-level)
7. [Asset Bundle Workflow](#asset-bundle-workflow)
8. [Adding Level to Menu](#adding-level-to-menu)
9. [Testing Your Level](#testing-your-level)
10. [Advanced Techniques](#advanced-techniques)
11. [Troubleshooting](#troubleshooting)

---

## Introduction

This guide will walk you through the complete process of creating a new level for CreaSiege. Levels in CreaSiege are Unity scenes that are packaged as asset bundles and loaded dynamically based on player selection from the menu.

### Prerequisites

Before creating a level, you should be familiar with:
- Unity Editor basics
- Scene creation and GameObject manipulation
- Unity Prefab system
- Basic understanding of the CreaSiege game structure

### Level Creation Overview

The level creation process involves:
1. Creating a Unity scene with environment and objectives
2. Adding mission-specific components (Rescue or Destroy)
3. Building the scene as an asset bundle
4. Registering the level in `levels.json`
5. Testing the level in-game

---

## Understanding Level Structure

### How Levels Work

**Location:** `Assets/Scenes/levels/`

Levels in CreaSiege are:
- Individual Unity scenes stored in the `Assets/Scenes/levels/` directory
- Packaged as asset bundles for efficient loading
- Loaded additively on top of the main "Game" scene
- Configured via `levels.json` in `Assets/StreamingAssets/`

### Level Loading Process

```
Player selects level from menu
    ↓
levels.json is parsed
    ↓
DataManager.missionType is set
    ↓
"Game" scene loads
    ↓
Level scene loads additively from asset bundle
    ↓
Mission objectives activate
    ↓
Player builds vehicle and plays mission
```

### Key Files

| File/Directory | Purpose |
|---------------|---------|
| `Assets/Scenes/levels/LevelXX.unity` | Unity scene file |
| `Assets/StreamingAssets/levels.json` | Level registry and metadata |
| `Assets/StreamingAssets/levels/levelXX` | Compiled asset bundle |
| `Assets/Scripts/DataManager.cs` | Mission type definitions |
| `Assets/Scripts/RescueMission.cs` | Rescue mission logic |
| `Assets/Scripts/Enemy.cs` | Enemy behavior for destroy missions |

---

## Mission Types

CreaSiege supports three mission types, defined in `Assets/Scripts/DataManager.cs`:

### Mission Type Enum

```csharp
public enum MissionType
{
    None = 0,           // Free play mode (no objectives)
    RescuePeople = 1,   // Reach a target within a time limit
    DestroyEnemies = 2  // Eliminate all enemies in the level
}
```

### 1. None (Free Play)
- **Type Value:** 0
- **Objective:** No specific objective, free exploration
- **Use Case:** Sandbox testing, creative building

### 2. RescuePeople
- **Type Value:** 1
- **Objective:** Navigate to a target location and stay within range for a duration
- **Components Required:** RescueMission script with SphereCollider trigger
- **Win Condition:** Stay in proximity for timer duration
- **Example:** Level 01 - "First Rescue", Level 02 - "Asteroid Belt"

### 3. DestroyEnemies
- **Type Value:** 2
- **Objective:** Destroy all enemy ships in the level
- **Components Required:** Enemy GameObjects with Enemy script
- **Win Condition:** All enemies destroyed
- **Example:** Level 03 - "Pirates"

---

## Creating Your First Level

Let's create a simple level step-by-step.

### Step 1: Create the Unity Scene

1. **Open Unity Editor**
2. **File → New Scene**
3. **Delete default objects** (Main Camera, Directional Light - not needed as Game scene provides these)
4. **File → Save Scene As...**
   - Navigate to: `Assets/Scenes/levels/`
   - Name: `Level04.unity`
   - Click **Save**

### Step 2: Add Environment

Add visual elements to your level:

#### Option A: Simple Asteroid Field

1. **Right-click in Hierarchy → 3D Object → Sphere**
2. **Rename to "Asteroid01"**
3. **Set Transform:**
   - Position: (0, 0, 20)
   - Scale: (5, 5, 5)
4. **Add Material:**
   - Create or assign a rocky material
5. **Duplicate** (Ctrl+D) and position several asteroids around the space

#### Option B: Use Belt Window Tool

CreaSiege includes a tool for generating asteroid belts:

1. **Window → Belt** (in Unity menu)
2. **Configure settings:**
   - Prefab: Assign asteroid prefab
   - Count: 50
   - Radius: 100
   - Min/Max Scale: 1-10
3. **Click "Generate"**

### Step 3: Add Spawn Point (Optional)

Define where the player starts:

1. **Create Empty GameObject**
2. **Rename to "PlayerSpawn"**
3. **Set Position:** (0, 0, 0) or desired start location
4. **Add tag:** "Respawn" (if implementing respawn system)

### Step 4: Choose Mission Type

Now decide what type of mission your level will be. Proceed to the appropriate section below.

---

## Creating a Rescue Mission Level

Rescue missions require the player to navigate to a target and stay within proximity for a duration.

### Implementation Components

**Required Script:** `Assets/Scripts/RescueMission.cs`

**Key Properties:**
- `timerDuration`: Time (in seconds) player must stay in range (default: 3.0)
- `SphereCollider`: Trigger zone defining proximity area

### Step-by-Step: Rescue Mission

#### 1. Create Mission Target GameObject

In your level scene (e.g., `Level04.unity`):

1. **Right-click in Hierarchy → Create Empty**
2. **Rename to "MissionTarget"**
3. **Set Position:** Where you want the rescue target to be (e.g., `(50, 0, 50)`)

#### 2. Add RescueMission Script

1. **Select MissionTarget GameObject**
2. **Inspector → Add Component**
3. **Type:** "RescueMission" and select the script
4. **Configure Properties:**
   - **Timer Duration:** 3.0 (or adjust as desired)

#### 3. Add Sphere Collider Trigger

1. **With MissionTarget selected → Add Component → Sphere Collider**
2. **Configure:**
   - **Is Trigger:** ✓ (checked)
   - **Radius:** 15 (adjust based on difficulty - smaller = harder)

#### 4. Add Visual Indicator (Optional but Recommended)

Help players see the target:

1. **Right-click MissionTarget → 3D Object → Sphere**
2. **Rename to "TargetVisual"**
3. **Configure:**
   - Scale: (2, 2, 2)
   - Material: Bright color (e.g., green or yellow)
4. **Optional: Add rotating script or particle effect**

Example rotation script (`RotateObject.cs`):
```csharp
using UnityEngine;

public class RotateObject : MonoBehaviour
{
    public Vector3 rotationSpeed = new Vector3(0, 50, 0);

    void Update()
    {
        transform.Rotate(rotationSpeed * Time.deltaTime);
    }
}
```

#### 5. Test Collision Detection

To verify your setup:

1. **Select MissionTarget**
2. **Check that:**
   - RescueMission script is attached
   - SphereCollider has "Is Trigger" enabled
   - Radius is appropriate for gameplay

### Example Rescue Mission Setup

```
MissionTarget (GameObject)
├─ RescueMission (Script)
│  └─ timerDuration: 3.0
├─ SphereCollider
│  ├─ Is Trigger: ✓
│  └─ Radius: 15
└─ TargetVisual (Child GameObject)
   ├─ MeshRenderer (Sphere)
   └─ RotateObject (Script)
```

### Rescue Mission Variations

**Easy Mission:**
- Large trigger radius (20+)
- Short timer duration (2-3 seconds)
- Open space, few obstacles

**Medium Mission:**
- Medium trigger radius (10-15)
- Standard timer (3-5 seconds)
- Some asteroids/obstacles

**Hard Mission:**
- Small trigger radius (5-10)
- Long timer duration (5-10 seconds)
- Dense asteroid field
- Moving obstacles

---

## Creating a Destroy Enemies Level

Destroy missions require the player to eliminate all enemy ships.

### Implementation Components

**Required Prefab:** `Assets/Prefabs/Enemy.prefab`

**Key Components:**
- `Enemy.cs`: Health management and destruction detection
- `EnemyWeapon.cs`: Optional weapon for enemies to fight back
- Rigidbody: Physics and movement
- Colliders: Hit detection

### Step-by-Step: Destroy Mission

#### 1. Add Enemy Prefab to Scene

1. **In Project window, navigate to:** `Assets/Prefabs/`
2. **Locate:** `Enemy.prefab`
3. **Drag and drop** into your level scene Hierarchy
4. **Position the enemy** (e.g., `(30, 0, 30)`)

#### 2. Configure Enemy Properties

1. **Select Enemy GameObject in Hierarchy**
2. **Inspector → Enemy (Script)**
3. **Configure:**
   - **Life:** 100 (default health, adjust for difficulty)

#### 3. Add Enemy Weapon (Optional)

To make enemies fight back:

1. **With Enemy selected → Add Component**
2. **Search for:** "EnemyWeapon"
3. **Configure weapon properties:**
   - Damage
   - Fire rate
   - Projectile type

#### 4. Add Multiple Enemies

For varied difficulty:

1. **Duplicate the enemy** (Ctrl+D)
2. **Position around the level**
3. **Vary properties:**
   - Different health values
   - Different positions (some behind cover)
   - Different weapon loadouts

#### 5. Add Enemy Movement (Advanced)

For moving enemies, create a simple patrol script:

**Create:** `Assets/Scripts/EnemyPatrol.cs`

```csharp
using UnityEngine;

public class EnemyPatrol : MonoBehaviour
{
    public Transform[] waypoints;
    public float moveSpeed = 5f;
    public float rotationSpeed = 2f;

    private int currentWaypoint = 0;
    private Rigidbody rb;

    void Start()
    {
        rb = GetComponent<Rigidbody>();
    }

    void FixedUpdate()
    {
        if (waypoints.Length == 0) return;

        // Move toward current waypoint
        Transform target = waypoints[currentWaypoint];
        Vector3 direction = (target.position - transform.position).normalized;

        // Move
        rb.velocity = direction * moveSpeed;

        // Rotate toward target
        Quaternion targetRotation = Quaternion.LookRotation(direction);
        transform.rotation = Quaternion.Slerp(transform.rotation, targetRotation, Time.fixedDeltaTime * rotationSpeed);

        // Check if reached waypoint
        if (Vector3.Distance(transform.position, target.position) < 2f)
        {
            currentWaypoint = (currentWaypoint + 1) % waypoints.Length;
        }
    }
}
```

**Setup Patrol:**
1. **Create Empty GameObjects** for waypoints
2. **Name them:** "Waypoint1", "Waypoint2", etc.
3. **Position them** where you want the enemy to patrol
4. **Add EnemyPatrol script** to Enemy
5. **Assign waypoints** in Inspector

### Example Destroy Mission Setup

```
Level04 (Scene)
├─ Environment
│  ├─ Asteroid01
│  ├─ Asteroid02
│  └─ ...
├─ Enemy01 (Prefab Instance)
│  ├─ Enemy (Script) - Life: 100
│  ├─ EnemyWeapon (Script)
│  └─ Rigidbody
├─ Enemy02 (Prefab Instance)
│  ├─ Enemy (Script) - Life: 150
│  └─ EnemyPatrol (Script)
└─ Enemy03 (Prefab Instance)
   └─ Enemy (Script) - Life: 75
```

### Destroy Mission Variations

**Easy Mission:**
- 1-2 enemies
- Low health (50-75)
- Stationary
- No weapons

**Medium Mission:**
- 3-5 enemies
- Medium health (100-150)
- Some stationary, some moving
- Basic weapons

**Hard Mission:**
- 5+ enemies
- High health (150-200)
- All moving with patrols
- Strong weapons
- Enemies positioned strategically

---

## Asset Bundle Workflow

After creating your level scene, you need to package it as an asset bundle.

### Step 1: Assign Asset Bundle Name

1. **In Project window, select your level scene**
   - Example: `Assets/Scenes/levels/Level04.unity`

2. **Inspector → Bottom section**
   - Look for **AssetBundle** dropdown (bottom-right)

3. **Click AssetBundle dropdown → New...**

4. **Enter bundle name:**
   - Format: `levels/levelXX` (lowercase)
   - Example: `levels/level04`
   - Press **Enter**

5. **Verify:**
   - AssetBundle field should now show: `levels/level04`

### Step 2: Build Asset Bundles

#### Option A: Use Menu Command

1. **Unity Menu → Assets → Build AssetBundles**
   - This menu item is created by `Assets/Scripts/Editor/BuildAssetBundles.cs`

2. **Wait for build to complete**
   - Check Console for "Asset Bundles built successfully!"

3. **Verify output:**
   - Navigate to: `AssetBundles/StandaloneWindows/levels/`
   - You should see:
     - `level04` (the bundle file)
     - `level04.manifest` (metadata file)

#### Option B: Build Programmatically

If the menu item doesn't exist, create the build script:

**Create:** `Assets/Scripts/Editor/BuildAssetBundles.cs`

```csharp
using UnityEditor;
using System.IO;

public class BuildAssetBundles
{
    [MenuItem("Assets/Build AssetBundles")]
    static void BuildAllAssetBundles()
    {
        string assetBundleDirectory = "AssetBundles/StandaloneWindows";

        if (!Directory.Exists(assetBundleDirectory))
        {
            Directory.CreateDirectory(assetBundleDirectory);
        }

        BuildPipeline.BuildAssetBundles(
            assetBundleDirectory,
            BuildAssetBundleOptions.None,
            BuildTarget.StandaloneWindows
        );

        UnityEngine.Debug.Log("Asset Bundles built successfully!");
    }
}
```

### Step 3: Copy to StreamingAssets

The game loads bundles from `StreamingAssets`, so you need to copy them:

1. **Navigate to:**
   - Source: `AssetBundles/StandaloneWindows/levels/level04`

2. **Copy files:**
   - `level04` (bundle file)
   - `level04.manifest` (optional but recommended)

3. **Paste to:**
   - Destination: `Assets/StreamingAssets/levels/`

4. **Verify:**
   - Your bundle should now be in `Assets/StreamingAssets/levels/level04`

**Important:** The game will NOT see your level until it's in StreamingAssets!

### Asset Bundle Best Practices

**Naming Convention:**
- Always use lowercase
- Use forward slashes for categories: `levels/levelname`
- Be consistent: `level01`, `level02`, etc.

**Organization:**
- Keep level bundles in `levels/` category
- Keep part bundles in `parts/` category

**Rebuilding:**
- Rebuild bundles after ANY changes to the scene
- Remember to copy to StreamingAssets after rebuilding

---

## Adding Level to Menu

Once your asset bundle is ready, register the level in `levels.json`.

### Step 1: Open levels.json

**Location:** `Assets/StreamingAssets/levels.json`

Open this file in a text editor.

### Step 2: Understand JSON Structure

```json
{
  "levels": [
    {
      "name": "Display Name",
      "type": 1,
      "path": "levelXX",
      "description": "Mission description shown in menu."
    }
  ]
}
```

**Fields:**

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Display name shown in level selection menu |
| `type` | number | Mission type (0=None, 1=Rescue, 2=Destroy) |
| `path` | string | Asset bundle path without "levels/" prefix |
| `description` | string | Description text shown in menu |

### Step 3: Add Your Level Entry

#### Example: Rescue Mission

```json
{
  "levels": [
    {
      "name": "First Rescue",
      "type": 1,
      "path": "level01",
      "description": "A person is drifting across the Space and need help to be rescued."
    },
    {
      "name": "Asteroid Belt",
      "type": 1,
      "path": "level02",
      "description": "Navigate through a dangerous asteroid field to reach the stranded pilot."
    },
    {
      "name": "Deep Space Rescue",
      "type": 1,
      "path": "level04",
      "description": "A mining crew is lost in deep space. Find them before their oxygen runs out!"
    }
  ]
}
```

#### Example: Destroy Mission

```json
{
  "levels": [
    {
      "name": "Pirate Attack",
      "type": 2,
      "path": "level03",
      "description": "Space pirates are threatening the trade routes. Eliminate all hostiles."
    },
    {
      "name": "Enemy Outpost",
      "type": 2,
      "path": "level05",
      "description": "Destroy the enemy base and all defending ships."
    }
  ]
}
```

### Step 4: Validate JSON

**Important:** JSON must be perfectly formatted or the game will fail to load levels!

**Common mistakes:**
- Missing commas between objects
- Trailing comma after last object
- Unescaped quotes in strings
- Wrong bracket types

**Validate using:**
- Online JSON validator: https://jsonlint.com/
- Text editor with JSON validation (VS Code, Sublime, etc.)

### Step 5: Save and Test

1. **Save `levels.json`**
2. **Launch the game**
3. **Check menu scene** - your level should appear in the level selection list

---

## Testing Your Level

### Testing Checklist

Before considering your level complete, test these aspects:

#### 1. Level Loads Correctly
- [ ] Level appears in menu
- [ ] Clicking level loads Game scene
- [ ] Level scene loads additively without errors
- [ ] No missing prefabs or assets

#### 2. Mission Objectives Work
For Rescue Missions:
- [ ] Target is visible and positioned correctly
- [ ] Trigger zone activates when player enters
- [ ] Timer counts down properly
- [ ] Mission completes when timer finishes
- [ ] UI shows timer and objective

For Destroy Missions:
- [ ] All enemies are present
- [ ] Enemies can take damage
- [ ] Enemies are destroyed when health reaches 0
- [ ] Mission completes when all enemies destroyed
- [ ] UI shows enemy count

#### 3. Environment is Playable
- [ ] Spawn point allows vehicle building
- [ ] Obstacles are positioned well
- [ ] Level boundaries prevent player from flying too far
- [ ] Visual elements render correctly
- [ ] No collision issues with environment

#### 4. Performance
- [ ] Frame rate is acceptable (30+ FPS)
- [ ] No excessive lag or stuttering
- [ ] Particle effects don't cause performance drops

### Testing Procedure

#### Step 1: Test in Unity Editor

1. **Open Game.unity scene**
2. **Press Play**
3. **Test level selection:**
   - Does your level appear in the list?
   - Does clicking it load correctly?
4. **Build a test vehicle**
5. **Enter Play mode**
6. **Test mission objectives**
7. **Check console for errors**

#### Step 2: Test in Build

1. **Build the game:**
   - File → Build Settings
   - Click "Build And Run"

2. **Test in standalone build:**
   - Levels may behave differently in builds vs editor
   - Check that asset bundles load properly

### Common Testing Issues

**Level doesn't appear in menu:**
- Check `levels.json` syntax
- Verify bundle is in `StreamingAssets/levels/`
- Check bundle name matches "path" in JSON
- Restart game after changes

**Mission doesn't complete:**
- For Rescue: Check SphereCollider "Is Trigger" is enabled
- For Destroy: Verify enemies have Enemy script
- Check DataManager.missionType is set correctly

**Assets missing in level:**
- Rebuild asset bundle
- Ensure all dependencies are included
- Check for missing prefab references

**Performance issues:**
- Reduce particle effects
- Optimize mesh complexity
- Reduce number of physics objects
- Use occlusion culling

---

## Advanced Techniques

### Adding Background Music

Add audio to your level:

1. **In your level scene, create Empty GameObject**
2. **Rename to "LevelAudio"**
3. **Add Component → Audio Source**
4. **Configure:**
   - Audio Clip: Assign your music file
   - Play On Awake: ✓
   - Loop: ✓
   - Volume: 0.5

### Creating Moving Obstacles

Make asteroids that move:

**Create:** `Assets/Scripts/MovingObstacle.cs`

```csharp
using UnityEngine;

public class MovingObstacle : MonoBehaviour
{
    public Vector3 moveDirection = Vector3.forward;
    public float moveSpeed = 2f;
    public float moveDistance = 20f;

    private Vector3 startPosition;
    private float traveledDistance = 0f;

    void Start()
    {
        startPosition = transform.position;
    }

    void Update()
    {
        // Move forward
        transform.position += moveDirection.normalized * moveSpeed * Time.deltaTime;
        traveledDistance += moveSpeed * Time.deltaTime;

        // Reverse direction when distance reached
        if (traveledDistance >= moveDistance)
        {
            moveDirection = -moveDirection;
            traveledDistance = 0f;
        }
    }
}
```

### Adding Hazards

Create damage zones:

**Create:** `Assets/Scripts/HazardZone.cs`

```csharp
using UnityEngine;

public class HazardZone : MonoBehaviour
{
    public float damagePerSecond = 10f;
    public ParticleSystem hazardEffect;

    void OnTriggerStay(Collider other)
    {
        // Damage any parts in the zone
        Part part = other.GetComponentInParent<Part>();
        if (part != null)
        {
            part.GetDamage(damagePerSecond * Time.deltaTime);
        }
    }
}
```

Setup:
1. Create GameObject with SphereCollider (Is Trigger: ✓)
2. Add HazardZone script
3. Add particle effect (fire, radiation, etc.)
4. Position in level as danger area

### Dynamic Lighting

Add atmosphere with lights:

1. **Create Directional Light**
   - Rotation: (-30, 50, 0) for sunlight effect
   - Color: Slight yellow/orange for warmth
   - Intensity: 0.8

2. **Create Point Lights** on asteroids or stations
   - Range: 20-50
   - Color: Blue/green for sci-fi effect
   - Intensity: 2

3. **Add Light to Target** (Rescue missions)
   - Helps guide player
   - Makes target more visible

### Environmental Storytelling

Add visual details:

- **Debris fields:** Broken ship parts, cargo containers
- **Space stations:** Background structures (non-interactive)
- **Planet backdrops:** Distant planets or moons
- **Nebula effects:** Colored particle systems for atmosphere

### Difficulty Scaling

Create variants of the same level:

**Level04_Easy.json entry:**
```json
{
  "name": "Rescue Mission - Easy",
  "type": 1,
  "path": "level04_easy",
  "description": "Training rescue mission with minimal obstacles."
}
```

In the scene:
- Easy: Large trigger radius, few obstacles, longer timer
- Hard: Small trigger radius, dense obstacles, shorter timer

---

## Troubleshooting

### Problem: Level doesn't appear in menu

**Possible Causes:**
1. `levels.json` has syntax error
2. Bundle not in StreamingAssets
3. Path mismatch between JSON and bundle filename

**Solutions:**
- Validate JSON at jsonlint.com
- Verify bundle exists: `Assets/StreamingAssets/levels/levelXX`
- Check "path" value matches bundle name exactly (case-sensitive)
- Restart the game after changes

### Problem: Level loads but mission doesn't work

**For Rescue Missions:**

**Check:**
- [ ] GameObject has RescueMission script
- [ ] SphereCollider component exists
- [ ] SphereCollider "Is Trigger" is enabled
- [ ] Radius is appropriate (not 0)

**Debug:**
```csharp
// Add to RescueMission.cs OnTriggerEnter
void OnTriggerEnter(Collider other)
{
    Debug.Log($"Trigger entered by: {other.gameObject.name}");
    // ... rest of code
}
```

**For Destroy Missions:**

**Check:**
- [ ] Enemy prefab has Enemy script
- [ ] Enemy "life" value is > 0
- [ ] Enemies are not inside colliders
- [ ] Colliders on enemies are not set to trigger

**Debug:**
```csharp
// Add to Enemy.cs GetDamage
public void GetDamage(float _amount)
{
    Debug.Log($"Enemy took {_amount} damage. Health: {life}");
    // ... rest of code
}
```

### Problem: Assets missing or pink materials

**Causes:**
- Prefabs referenced in scene not included in bundle
- Materials not assigned
- Shaders not compatible

**Solutions:**
1. **Check prefab references:**
   - All prefabs used in scene should be in asset bundle
2. **Assign materials:**
   - Select objects with pink materials
   - Inspector → Material → Assign proper material
3. **Rebuild bundle:**
   - Assets → Build AssetBundles
   - Copy to StreamingAssets

### Problem: Performance issues / Low FPS

**Common Causes:**
1. Too many colliders
2. Complex particle systems
3. High poly meshes
4. Too many physics objects

**Optimization:**
- Use simple colliders (sphere, box) instead of mesh colliders
- Limit particle system "Max Particles" to 100-500
- Use low poly models for asteroids
- Combine static meshes
- Disable shadows on small objects

### Problem: Bundle won't build

**Error: "Building Asset Bundle failed"**

**Check:**
- [ ] Scene is saved
- [ ] No compile errors in scripts
- [ ] Output directory exists (`AssetBundles/StandaloneWindows/`)

**Solutions:**
- Window → Console - check for errors
- Fix any script compilation errors first
- Manually create output directory if missing

### Problem: Level works in Editor but not in Build

**Causes:**
- Resources not in StreamingAssets
- Different bundle platform target

**Solutions:**
1. **Verify StreamingAssets:**
   - Check `Assets/StreamingAssets/levels/levelXX` exists
   - This folder is included in builds automatically

2. **Rebuild for correct platform:**
   - Ensure BuildTarget matches your build platform
   - Windows: `BuildTarget.StandaloneWindows`
   - Mac: `BuildTarget.StandaloneOSX`

---

## Summary

You now know how to:

1. ✅ Create a new Unity scene for a level
2. ✅ Add environment objects and obstacles
3. ✅ Set up Rescue mission objectives with RescueMission script
4. ✅ Set up Destroy mission objectives with Enemy prefabs
5. ✅ Build and package levels as asset bundles
6. ✅ Register levels in `levels.json`
7. ✅ Test levels in both editor and builds
8. ✅ Troubleshoot common issues

### Quick Reference: Level Creation Steps

1. Create Unity scene in `Assets/Scenes/levels/`
2. Add environment (asteroids, structures)
3. Add mission components:
   - **Rescue:** GameObject + RescueMission + SphereCollider (trigger)
   - **Destroy:** Enemy prefabs with Enemy script
4. Save scene
5. Assign asset bundle name: `levels/levelXX`
6. Build asset bundles: Assets → Build AssetBundles
7. Copy bundle to `Assets/StreamingAssets/levels/`
8. Edit `levels.json` to add level entry
9. Test in game

### Next Steps

- Experiment with different environment layouts
- Combine mission types (e.g., rescue while enemies attack)
- Create level progression (easy → medium → hard)
- Add custom scripts for unique level mechanics
- Design themed level sets (asteroid belt, nebula, space station, etc.)

### Additional Resources

- **ARCHITECTURE.md** - Understand the codebase structure
- **MODIFYING_GUIDE.md** - Learn to add custom parts and mission types
- **QUICK_START.md** - Basic game setup and controls

---

**Happy Level Creating!**

For questions or issues, check the Unity Console for error messages and refer to the Troubleshooting section above.
