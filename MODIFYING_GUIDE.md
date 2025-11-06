# CreaSiege - Modification Guide

## Table of Contents
1. [Creating a New Part Type](#creating-a-new-part-type)
2. [Adding Custom Properties](#adding-custom-properties)
3. [Creating New Weapon Types](#creating-new-weapon-types)
4. [Modifying Physics Behavior](#modifying-physics-behavior)
5. [Adding New Mission Types](#adding-new-mission-types)
6. [Creating Custom UI Elements](#creating-custom-ui-elements)
7. [Advanced: Asset Bundle Workflow](#advanced-asset-bundle-workflow)
8. [Testing and Debugging](#testing-and-debugging)

---

## Creating a New Part Type

### Goal
Create a new "Shield" part that provides damage protection to the vehicle.

### Step 1: Create the Script

**Location:** `Assets/Scripts/Parts/Shield.cs`

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Shield : Part
{
    [Header("Shield Settings")]
    public float absorptionRate = 0.5f;  // Absorbs 50% of damage
    public ParticleSystem shieldEffect;   // Visual feedback

    private bool isActive = false;
    private Property keyProperty;

    void Start()
    {
        // Add key binding property
        keyProperty = new Property(Property.Type.Key, KeyCode.E);
        properties.Add(keyProperty);
    }

    void Update()
    {
        // Check if shield should be active
        if (DataManager.instance.mode == DataManager.Mode.Play)
        {
            isActive = Input.GetKey(keyProperty.keyValue.asValue);

            // Update visual effect
            if (shieldEffect != null)
            {
                if (isActive && !shieldEffect.isPlaying)
                    shieldEffect.Play();
                else if (!isActive && shieldEffect.isPlaying)
                    shieldEffect.Stop();
            }
        }
    }

    // Override damage to provide protection
    public override void GetDamage(float _amount)
    {
        if (isActive)
        {
            // Reduce damage based on absorption rate
            float absorbedDamage = _amount * absorptionRate;
            float remainingDamage = _amount - absorbedDamage;

            Debug.Log($"Shield absorbed {absorbedDamage} damage");
            base.GetDamage(remainingDamage);
        }
        else
        {
            base.GetDamage(_amount);
        }
    }
}
```

### Step 2: Create the Prefab

1. **In Unity Hierarchy:**
   - Right-click → **3D Object → Cube**
   - Rename to "Shield"

2. **Configure Transform:**
   - Scale: (1, 0.2, 1)
   - Position: (0, 0, 0)

3. **Add Components:**
   - **Add Component → Physics → Rigidbody** (set to Kinematic, remove later)
   - **Add Component → Mesh Collider**
   - **Add Component → Scripts → Shield** (the script we created)

4. **Add Connection Joints:**
   - Right-click Shield → **Create Empty**
   - Rename to "Joint0"
   - Add Component → **Sphere Collider**
   - Set Is Trigger = true
   - Set Radius = 0.15
   - Add Component → **Scripts → PartJoint**
   - Position at (0, -0.1, 0)

   Repeat for additional joints as needed.

5. **Configure Shield Script:**
   - Set Mass = 2
   - Set Health = 50
   - Assign Material

6. **Add Visual Effect (Optional):**
   - Right-click Shield → **Effects → Particle System**
   - Rename to "ShieldEffect"
   - Configure blue/cyan particle effect
   - Set Looping = true
   - Set Play On Awake = false
   - Drag to Shield script's "Shield Effect" field

7. **Remove Rigidbody:**
   - Remove Rigidbody component from Shield (Part script manages physics)

8. **Create Prefab:**
   - Drag Shield GameObject to `Assets/Prefabs/Parts/`
   - Delete from Hierarchy

### Step 3: Add to Asset Bundle

1. **Select Shield Prefab** in Project window
2. **In Inspector:**
   - Bottom section: **AssetBundle → New...**
   - Enter name: "parts/07_shield"
   - Press Enter

3. **Build Asset Bundles:**
   - Menu: **Assets → Build AssetBundles**
   - Wait for completion

### Step 4: Test the Part

1. **Open Game.unity**
2. **Press Play**
3. **New "Shield" button should appear** in part list
4. **Select and place shield** on vehicle
5. **Test in Play mode:**
   - Press assigned key (E by default) to activate
   - Observe particle effect
   - Test damage reduction by taking enemy fire

---

## Adding Custom Properties

### Goal
Add a custom "Float" property for adjustable values (e.g., thruster power).

### Understanding the Property System

Properties are defined in `Assets/Scripts/Properties/Property.cs` and support three types:
- **Key**: KeyCode binding
- **Float**: Numeric slider
- **Bool**: Toggle switch

### Step 1: Add Property to Part Script

**Example: Adjustable Thruster Power**

Edit `Assets/Scripts/Parts/Thruster.cs`:

```csharp
public class Thruster : Weapon
{
    public float basePower = 10f;       // Default power
    private Property powerProperty;     // New property

    void Start()
    {
        // Existing key property
        keyProperty = new Property(Property.Type.Key);
        properties.Add(keyProperty);

        // New power property
        powerProperty = new Property(Property.Type.Float, 10f);
        powerProperty.floatMin = 5f;     // Minimum value
        powerProperty.floatMax = 20f;    // Maximum value
        properties.Add(powerProperty);
    }

    void Update()
    {
        if (DataManager.instance.mode == DataManager.Mode.Play)
        {
            // ... existing code ...

            // Use dynamic power value
            float currentPower = powerProperty.floatValue.asValue;
            rb.AddForceAtPosition(transform.up * currentPower, transform.position);
        }
    }
}
```

### Step 2: Update UI (if needed)

The property UI is automatically generated by `UIPartProperties.cs`. No changes needed unless adding a new property type.

### Step 3: Test

1. **Open Game.unity**
2. **Press Play**
3. **Place a Thruster**
4. **Switch to Select tool**
5. **Click the thruster**
6. **Properties panel should show:**
   - Key binding selector
   - Power slider (5-20 range)

---

## Creating New Weapon Types

### Goal
Create a "Laser Cannon" that fires continuous beam instead of projectiles.

### Step 1: Create Laser Script

**Location:** `Assets/Scripts/Parts/LaserCannon.cs`

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class LaserCannon : Weapon
{
    [Header("Laser Settings")]
    public LineRenderer laserBeam;
    public float laserDamage = 5f;
    public float laserRange = 50f;
    public Transform laserOrigin;

    private Property keyProperty;
    private Property followCameraProperty;
    private bool isFiring = false;

    void Start()
    {
        // Add properties
        keyProperty = new Property(Property.Type.Key, KeyCode.Mouse0);
        followCameraProperty = new Property(Property.Type.Bool, false);

        properties.Add(keyProperty);
        properties.Add(followCameraProperty);

        // Initialize laser beam
        if (laserBeam != null)
        {
            laserBeam.enabled = false;
            laserBeam.startWidth = 0.1f;
            laserBeam.endWidth = 0.1f;
        }
    }

    void Update()
    {
        if (DataManager.instance.mode == DataManager.Mode.Play)
        {
            // Check if firing
            isFiring = Input.GetKey(keyProperty.keyValue.asValue);

            if (isFiring)
            {
                FireLaser();
            }
            else
            {
                if (laserBeam != null)
                    laserBeam.enabled = false;
            }

            // Rotate to face camera if enabled
            if (followCameraProperty.boolValue.asValue)
            {
                RotateToCamera();
            }
        }
        else
        {
            // Edit mode - disable laser
            if (laserBeam != null)
                laserBeam.enabled = false;
        }
    }

    void FireLaser()
    {
        if (laserBeam == null || laserOrigin == null)
            return;

        // Enable laser visual
        laserBeam.enabled = true;

        // Set start position
        Vector3 startPos = laserOrigin.position;
        laserBeam.SetPosition(0, startPos);

        // Raycast for hit detection
        RaycastHit hit;
        Vector3 endPos;

        if (Physics.Raycast(startPos, laserOrigin.forward, out hit, laserRange))
        {
            endPos = hit.point;

            // Apply damage to hit objects
            Part targetPart = hit.collider.GetComponentInParent<Part>();
            if (targetPart != null)
            {
                targetPart.GetDamage(laserDamage * Time.deltaTime);
            }

            Enemy targetEnemy = hit.collider.GetComponentInParent<Enemy>();
            if (targetEnemy != null)
            {
                targetEnemy.GetDamage(laserDamage * Time.deltaTime);
            }
        }
        else
        {
            endPos = startPos + laserOrigin.forward * laserRange;
        }

        // Set end position
        laserBeam.SetPosition(1, laserOrigin.InverseTransformPoint(endPos));
    }

    void RotateToCamera()
    {
        Camera cam = Camera.main;
        if (cam != null)
        {
            Vector3 targetDir = cam.transform.forward;
            Quaternion targetRotation = Quaternion.LookRotation(targetDir);
            transform.rotation = Quaternion.Slerp(transform.rotation, targetRotation, Time.deltaTime * 5f);
        }
    }
}
```

### Step 2: Create Laser Prefab

1. **In Unity Hierarchy:**
   - Create Empty GameObject named "LaserCannon"

2. **Add Visual Model:**
   - Add Cube as child, scale to (0.3, 0.3, 0.6)
   - Rename to "CannonBody"

3. **Add Laser Origin:**
   - Create Empty as child of LaserCannon
   - Rename to "LaserOrigin"
   - Position at (0, 0, 0.3) - front of cannon

4. **Add Line Renderer:**
   - Add Component → **Effects → Line Renderer** to LaserCannon
   - Set Positions: 2 elements
   - Position 0: (0, 0, 0)
   - Position 1: (0, 0, 1)
   - Set Material: Create bright red/blue material
   - Set Width: 0.1

5. **Add Script:**
   - Add Component → **LaserCannon** script
   - Assign Laser Origin field
   - Assign Line Renderer component
   - Set Laser Damage = 5
   - Set Laser Range = 50

6. **Add Joints and Colliders** (same as Shield example)

7. **Create Prefab:**
   - Drag to `Assets/Prefabs/Parts/`
   - Assign AssetBundle: "parts/08_lasercannon"

8. **Build Asset Bundles**

### Step 3: Test

1. Test in Game.unity
2. Fire laser with assigned key
3. Verify continuous damage to targets
4. Check visual beam rendering

---

## Modifying Physics Behavior

### Goal
Add gravity zones that affect vehicle movement.

### Step 1: Create Gravity Zone Script

**Location:** `Assets/Scripts/GravityZone.cs`

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class GravityZone : MonoBehaviour
{
    [Header("Gravity Settings")]
    public Vector3 gravityDirection = Vector3.down;
    public float gravityStrength = 20f;
    public bool useLocalDirection = false;

    [Header("Zone Settings")]
    public float zoneRadius = 10f;

    private List<Rigidbody> affectedBodies = new List<Rigidbody>();
    private SphereCollider zoneCollider;

    void Start()
    {
        // Add sphere collider for zone
        zoneCollider = gameObject.AddComponent<SphereCollider>();
        zoneCollider.isTrigger = true;
        zoneCollider.radius = zoneRadius;
    }

    void Update()
    {
        // Apply gravity to all bodies in zone
        foreach (Rigidbody rb in affectedBodies)
        {
            if (rb != null)
            {
                Vector3 gravityDir = useLocalDirection ? transform.TransformDirection(gravityDirection) : gravityDirection;
                rb.AddForce(gravityDir.normalized * gravityStrength, ForceMode.Acceleration);
            }
        }
    }

    void OnTriggerEnter(Collider other)
    {
        Rigidbody rb = other.GetComponentInParent<Rigidbody>();
        if (rb != null && !affectedBodies.Contains(rb))
        {
            affectedBodies.Add(rb);
            Debug.Log($"Object entered gravity zone: {rb.name}");
        }
    }

    void OnTriggerExit(Collider other)
    {
        Rigidbody rb = other.GetComponentInParent<Rigidbody>();
        if (rb != null && affectedBodies.Contains(rb))
        {
            affectedBodies.Remove(rb);
            Debug.Log($"Object exited gravity zone: {rb.name}");
        }
    }

    void OnDrawGizmosSelected()
    {
        // Visualize zone in editor
        Gizmos.color = Color.cyan;
        Gizmos.DrawWireSphere(transform.position, zoneRadius);

        Gizmos.color = Color.yellow;
        Vector3 gravityDir = useLocalDirection ? transform.TransformDirection(gravityDirection) : gravityDirection;
        Gizmos.DrawRay(transform.position, gravityDir.normalized * 3f);
    }
}
```

### Step 2: Add to Level

1. **Open any level scene** (e.g., `Level01.unity`)
2. **Create Empty GameObject**
3. **Rename to "GravityZone"**
4. **Add GravityZone script**
5. **Configure:**
   - Gravity Direction: (0, -1, 0) for downward
   - Gravity Strength: 20
   - Zone Radius: 15

6. **Position in level** where you want gravity effect

### Step 3: Modify Vehicle Physics

Edit `Assets/Scripts/VehicleEditorController.cs` to add custom drag:

```csharp
// Around line 350 in Update()
void Update()
{
    if (mode == DataManager.Mode.Play)
    {
        // Existing code...

        // Add variable drag based on Ctrl key
        if (Input.GetKey(KeyCode.LeftControl) || Input.GetKey(KeyCode.RightControl))
        {
            rb.drag = 5f;           // Increased from default
            rb.angularDrag = 5f;
        }
        else
        {
            rb.drag = 0.5f;         // Normal drag
            rb.angularDrag = 0.5f;
        }
    }
}
```

### Step 4: Advanced - Custom Physics Materials

1. **Create Physics Material:**
   - Right-click in Project → **Create → Physics Material**
   - Name: "BouncyPart"

2. **Configure Material:**
   - Dynamic Friction: 0.3
   - Static Friction: 0.3
   - Bounciness: 0.8
   - Friction Combine: Average
   - Bounce Combine: Maximum

3. **Apply to Part:**
   - Select any Part prefab
   - Find Collider component
   - Assign "BouncyPart" to Material field

4. **Test:** Parts will now bounce on collision

---

## Adding New Mission Types

### Goal
Create a "Collect Items" mission type.

### Step 1: Extend MissionType Enum

Edit `Assets/Scripts/DataManager.cs`:

```csharp
// Around line 27
public enum MissionType
{
    None,
    RescuePeople,
    DestroyEnemies,
    CollectItems      // New mission type
}
```

### Step 2: Create Collectible Script

**Location:** `Assets/Scripts/Collectible.cs`

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class Collectible : MonoBehaviour
{
    [Header("Collectible Settings")]
    public int pointValue = 10;
    public ParticleSystem collectEffect;

    private bool collected = false;

    void OnTriggerEnter(Collider other)
    {
        if (collected)
            return;

        // Check if player vehicle touched collectible
        VehicleEditorController vehicle = other.GetComponentInParent<VehicleEditorController>();
        if (vehicle != null)
        {
            Collect();
        }
    }

    void Collect()
    {
        collected = true;

        // Play effect
        if (collectEffect != null)
        {
            Instantiate(collectEffect, transform.position, Quaternion.identity);
        }

        // Notify mission manager
        CollectMission mission = FindObjectOfType<CollectMission>();
        if (mission != null)
        {
            mission.OnItemCollected(pointValue);
        }

        // Destroy collectible
        Destroy(gameObject);
    }
}
```

### Step 3: Create Mission Manager

**Location:** `Assets/Scripts/CollectMission.cs`

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

public class CollectMission : MonoBehaviour
{
    [Header("Mission Settings")]
    public int requiredItems = 5;
    public float timeLimit = 60f;

    [Header("UI")]
    public Text itemCountText;
    public Text timerText;

    private int itemsCollected = 0;
    private float timeRemaining;
    private bool missionComplete = false;

    void Start()
    {
        timeRemaining = timeLimit;
        UpdateUI();
    }

    void Update()
    {
        if (missionComplete)
            return;

        // Update timer
        timeRemaining -= Time.deltaTime;

        if (timeRemaining <= 0)
        {
            FailMission();
            return;
        }

        UpdateUI();
    }

    public void OnItemCollected(int points)
    {
        itemsCollected += points;

        Debug.Log($"Collected item! Total: {itemsCollected}/{requiredItems}");

        if (itemsCollected >= requiredItems)
        {
            CompleteMission();
        }

        UpdateUI();
    }

    void CompleteMission()
    {
        missionComplete = true;
        Debug.Log("Mission Complete!");

        // Show victory UI
        // Load next level or return to menu
        // Add your completion logic here
    }

    void FailMission()
    {
        missionComplete = true;
        Debug.Log("Mission Failed - Time's up!");

        // Show failure UI
        // Return to menu or retry
    }

    void UpdateUI()
    {
        if (itemCountText != null)
            itemCountText.text = $"Items: {itemsCollected}/{requiredItems}";

        if (timerText != null)
            timerText.text = $"Time: {Mathf.CeilToInt(timeRemaining)}s";
    }
}
```

### Step 4: Create Mission Level

1. **Create new scene:** `Assets/Scenes/levels/Level04.unity`

2. **Add Environment:**
   - Asteroids, obstacles, etc.

3. **Add Mission Manager:**
   - Create Empty GameObject: "MissionManager"
   - Add CollectMission script
   - Set Required Items = 5
   - Set Time Limit = 60

4. **Create Collectibles:**
   - Create Sphere GameObject
   - Scale to 0.5
   - Add SphereCollider (Is Trigger = true)
   - Add Collectible script
   - Add Particle System for effect
   - Create Prefab
   - Place 5+ instances in level

5. **Add UI:**
   - Add Canvas with Text elements
   - Assign to CollectMission script fields

6. **Build Asset Bundle:**
   - Assign scene to bundle: "levels/level04"
   - Build bundles

### Step 5: Add to levels.json

Edit `Assets/StreamingAssets/levels.json`:

```json
{
  "levels": [
    {
      "name": "Treasure Hunt",
      "type": 3,
      "path": "level04",
      "description": "Collect all items before time runs out!"
    }
  ]
}
```

---

## Creating Custom UI Elements

### Goal
Add a speed indicator to the gameplay UI.

### Step 1: Create UI Script

**Location:** `Assets/Scripts/UI/SpeedIndicator.cs`

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

public class SpeedIndicator : MonoBehaviour
{
    [Header("References")]
    public Text speedText;
    public Slider speedSlider;
    public Image speedBarFill;

    [Header("Settings")]
    public float maxDisplaySpeed = 50f;
    public Color slowColor = Color.green;
    public Color fastColor = Color.red;

    private Rigidbody vehicleRb;

    void Start()
    {
        // Find vehicle rigidbody
        VehicleEditorController vehicle = FindObjectOfType<VehicleEditorController>();
        if (vehicle != null)
        {
            vehicleRb = vehicle.GetComponent<Rigidbody>();
        }

        // Initialize slider
        if (speedSlider != null)
        {
            speedSlider.maxValue = maxDisplaySpeed;
            speedSlider.value = 0;
        }
    }

    void Update()
    {
        if (vehicleRb == null || DataManager.instance.mode != DataManager.Mode.Play)
        {
            // Hide in edit mode
            gameObject.SetActive(false);
            return;
        }

        gameObject.SetActive(true);

        // Calculate speed
        float speed = vehicleRb.velocity.magnitude;

        // Update text
        if (speedText != null)
        {
            speedText.text = $"Speed: {speed:F1} m/s";
        }

        // Update slider
        if (speedSlider != null)
        {
            speedSlider.value = Mathf.Clamp(speed, 0, maxDisplaySpeed);
        }

        // Update color based on speed
        if (speedBarFill != null)
        {
            float t = Mathf.Clamp01(speed / maxDisplaySpeed);
            speedBarFill.color = Color.Lerp(slowColor, fastColor, t);
        }
    }
}
```

### Step 2: Add to UI Canvas

1. **Open Game.unity**
2. **Expand Canvas in Hierarchy**
3. **Right-click Canvas → UI → Panel**
4. **Rename to "SpeedIndicator"**

5. **Configure Panel:**
   - Anchor: Bottom-right
   - Width: 200
   - Height: 80
   - Position: (-120, 60)

6. **Add Text:**
   - Right-click SpeedIndicator → **UI → Text**
   - Name: "SpeedText"
   - Text: "Speed: 0.0 m/s"
   - Font Size: 16
   - Anchor: Top

7. **Add Slider:**
   - Right-click SpeedIndicator → **UI → Slider**
   - Name: "SpeedSlider"
   - Anchor: Bottom
   - Remove Handle (delete Handle Slide Area child)

8. **Add Script:**
   - Select SpeedIndicator panel
   - Add Component → **SpeedIndicator**
   - Assign Speed Text field
   - Assign Speed Slider field
   - Expand Slider → Fill → Image component
   - Assign to Speed Bar Fill field

9. **Test:**
   - Press Play
   - Enter Play mode in game
   - Speed should update as vehicle moves

### Step 3: Advanced - Custom Property UI

To add a custom property type (e.g., Color picker):

Edit `Assets/Scripts/UI/UIPartProperties.cs`:

```csharp
// Around line 40, in foreach loop:
foreach (Property p in properties)
{
    switch (p.type)
    {
        case Property.Type.Key:
            // Existing code...
            break;

        case Property.Type.Float:
            // Existing code...
            break;

        case Property.Type.Bool:
            // Existing code...
            break;

        case Property.Type.Color:  // New type
            GameObject colorPrefab = Resources.Load<GameObject>("ColorProperty");
            GameObject colorUI = Instantiate(colorPrefab, contentParent);

            // Configure color picker UI
            ColorProperty colorProp = colorUI.GetComponent<ColorProperty>();
            colorProp.SetProperty(p);
            break;
    }
}
```

---

## Advanced: Asset Bundle Workflow

### Creating Asset Bundles from Scratch

#### Step 1: Configure Asset Bundle Names

1. **Select asset** in Project window
2. **Inspector → Bottom section**
3. **AssetBundle dropdown → New...**
4. **Enter name:** `category/assetname` (e.g., "parts/mypart")
5. **Press Enter**

#### Step 2: Build Bundles

Create editor script: `Assets/Editor/BuildAssetBundles.cs`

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

This adds **Assets → Build AssetBundles** menu item.

#### Step 3: Load Custom Bundles

```csharp
// In your script:
AssetBundle bundle = AssetBundleManager.LoadBundle("parts/mypart");
GameObject prefab = AssetBundleManager.GetAssetFromBundle<GameObject>("parts/mypart", "MyPartPrefab");
Instantiate(prefab);
```

### Testing Bundles Without Building

For rapid iteration, you can bypass bundles during development:

Edit `Assets/Scripts/DataManager.cs`:

```csharp
public GameObject GetPrefabFromName(string _name)
{
    // Development mode - load from Resources instead of bundles
    #if UNITY_EDITOR
    GameObject prefab = Resources.Load<GameObject>($"Parts/{_name}");
    if (prefab != null)
        return prefab;
    #endif

    // Production - load from bundles
    foreach (var kvp in m_partDictionary)
    {
        if (kvp.Value.name == _name)
            return kvp.Value;
    }

    return null;
}
```

Place development prefabs in `Assets/Resources/Parts/` for quick testing.

---

## Testing and Debugging

### Debug Logging

Add comprehensive logging:

```csharp
void AttachPart()
{
    Debug.Log($"Attaching {part.name} to joint {joint.name}");
    Debug.Log($"Part position: {part.transform.position}");
    Debug.Log($"Joint position: {joint.transform.position}");

    // Your code here

    Debug.Log($"Attachment complete. Total parts: {GetComponentsInChildren<Part>().Length}");
}
```

### Visual Debugging

Use Gizmos for visualization:

```csharp
void OnDrawGizmos()
{
    // Draw joint connections
    foreach (PartJoint joint in GetComponentsInChildren<PartJoint>())
    {
        Gizmos.color = joint.isAttached ? Color.green : Color.red;
        Gizmos.DrawWireSphere(joint.transform.position, 0.2f);
    }

    // Draw center of mass
    Gizmos.color = Color.yellow;
    Gizmos.DrawSphere(transform.TransformPoint(rb.centerOfMass), 0.3f);
}
```

### Unit Testing Parts

Create test scene:

1. **Create new scene:** "TestScene"
2. **Add test vehicle** with specific configuration
3. **Add test script:**

```csharp
using UnityEngine;

public class PartTester : MonoBehaviour
{
    void Start()
    {
        TestPartAttachment();
        TestDamageSystem();
        TestSerialization();
    }

    void TestPartAttachment()
    {
        Debug.Log("Testing part attachment...");

        // Create test vehicle
        GameObject vehicle = new GameObject("TestVehicle");
        vehicle.AddComponent<VehicleEditorController>();

        // Load part prefab
        GameObject partPrefab = Resources.Load<GameObject>("Parts/Bloc");
        GameObject part = Instantiate(partPrefab);

        // Test attachment logic
        // Assert expected behavior

        Debug.Log("Part attachment test complete");
    }

    void TestDamageSystem()
    {
        Debug.Log("Testing damage system...");

        // Create part
        GameObject partObj = new GameObject("TestPart");
        Part part = partObj.AddComponent<Part>();
        part.health = 100;

        // Apply damage
        part.GetDamage(25);
        Debug.Assert(part.health == 75, "Damage not applied correctly");

        part.GetDamage(80);
        Debug.Assert(partObj == null, "Part should be destroyed");

        Debug.Log("Damage system test complete");
    }

    void TestSerialization()
    {
        Debug.Log("Testing serialization...");

        // Create and save vehicle
        VehicleEditorController vehicle = FindObjectOfType<VehicleEditorController>();
        vehicle.Serialize("TestVehicle");

        // Verify file exists
        string path = DirectoryManager.GetDataDirectory() + "/Vehicles/TestVehicle.vehicle";
        Debug.Assert(System.IO.File.Exists(path), "Vehicle file not created");

        Debug.Log("Serialization test complete");
    }
}
```

### Performance Profiling

1. **Window → Analysis → Profiler**
2. **Enter Play mode**
3. **Monitor:**
   - CPU usage (Update loops)
   - Memory (Part instantiation)
   - Rendering (Particle effects)
   - Physics (Collision detection)

### Common Issues and Solutions

#### Parts Not Attaching
```csharp
// Add debug visualization
void OnDrawGizmos()
{
    PartJoint[] joints = GetAllJointInRadius();
    foreach (PartJoint j in joints)
    {
        Gizmos.color = Color.cyan;
        Gizmos.DrawLine(transform.position, j.transform.position);
    }
}
```

#### Physics Instability
```csharp
// Increase solver iterations in VehicleEditorController.Start()
rb.solverIterations = 20;
rb.solverVelocityIterations = 10;
```

#### Serialization Errors
```csharp
// Validate JSON before saving
try
{
    string json = JsonUtility.ToJson(vehicleData, true);
    Debug.Log("JSON preview:\n" + json);
}
catch (System.Exception e)
{
    Debug.LogError($"Serialization failed: {e.Message}");
}
```

---

## Best Practices

### Code Organization
- Keep scripts focused on single responsibility
- Use regions for long scripts:
  ```csharp
  #region Attachment Logic
  // Code here
  #endregion
  ```

### Performance
- Cache component references in Start()
- Avoid GetComponent() in Update()
- Use object pooling for projectiles
- Limit particle system max particles

### Maintainability
- Comment complex algorithms
- Use meaningful variable names
- Follow Unity naming conventions
- Keep serialized fields grouped

### Version Control
- Commit often with clear messages
- Test before committing
- Use .gitignore for Library/Temp folders
- Include asset bundle manifests

---

## Next Steps

You now have the knowledge to:
1. Create custom parts with unique behaviors
2. Add dynamic properties to existing parts
3. Implement new weapon types
4. Modify physics and game mechanics
5. Create new mission types
6. Extend the UI system

**Experiment and have fun building!**

For more information:
- [ARCHITECTURE.md](ARCHITECTURE.md) - Deep dive into code structure
- [QUICK_START.md](QUICK_START.md) - Setup and basics
- [README.md](README.md) - Project overview
