# Quickstart Guide
Welcome to the AdditionalRundownAdvancements wiki! ARA enables rundown devs to create world event objects without Unity, among other features (with more planned). If you have not used MTFO or mods with custom datablocks before then [click here](https://github.com/Amorously/AdditionalRundownAdvancements/wiki/Getting-Started)!

# Template
```jsonc
{
  "MainLevelLayout": 0,
  "Elevator": {
    "ForceDisableElevatorCargo": false,
    "OverrideDefaultElevatorCargoItems": false,
    "CustomElevatorCargoItems": [] 
  },
  "SetupWorldEventObjectOnAllTerminals": true,
  "Zones": [
    {
      "DimensionIndex": "Reality",
      "Layer": "MainLayer",
      "LocalIndex": "Zone_0",
      "HibernateSpawnAligns": [], 
      "EnemySpawnPoints": [],
      "BioscanSpawnPoints": [],
      "ForceGeneratorClusterMarkers": false,
      "WorldEventObjects": [
        {
          "WorldEventObjectFilter": "",
          "AreaIndex": 0,
          "UseExistingFilterInArea": false,
          "UseRandomPosition": false,
          "Position": {
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
          },
          "Rotation": {
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
          },
          "Scale": {
            "x": 1.0,
            "y": 1.0,
            "z": 1.0
          },
          "Components": { // add or remove components as needed, max one of each type
            "WE_ChainedPuzzle": null,
            "WE_SpecificTerminal": {
              "PrefabOverride": "None" // Accepted enums: None, Default, MiningCover, MiniTerminal, DataCenterCube, ServiceCover, CyberDeck, GardensCover, GardensShelf
            },
            "WE_SpecificPickup": {
              "EventsOnPickup": []
            },            
            "WE_NavMarker": {
              "NavMarkerType": "Waypoint",
              "PlaceOnStart": true
            }
          }
        }
      ]
    }
  ]
}
```

# Data
For a quick breakdown on warden events and world events, see the [AWO Wiki](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/Quickstart-%E2%80%90-Warden-Events#world-events).

**MainLevelLayout**
ID of your LevelLayout for the main objective, required. One file per layout.
- Type: uint

<details>
  <summary><b>Elevator (expand)</b></summary>
<br>

**ForceDisableElevatorCargo**
Disable the elevator cargo container.
- Type: bool
- Default: false

**OverrideDefaultElevatorCargoItems**
Prevent any vanilla-spawned items from being added to the elevator cargo.
- Type: bool
- Default: fase

**CustomElevatorCargoItems**
List of ItemDataBlock IDs to be added to the elevator cargo.
- Type: uint[]

</details>

**SetupWorldEventObjectOnAllTerminals**
Add a world event object on *every* (normal) terminal in the level. This would allow you to use events such as Type 21 on any terminal.\
Each WE object is formatted like this `WE_ARA_Term_X_Y_Z_W`. Where **X** is the dimension index, **Y** is the layer type, **Z** is the local index, and **W** is the instance index. Example: ``WE_ARA_Term_0_0_0_0`` would get the first terminal in (Dimension 0, Layer 0, Zone 0). Reactor terminals are formatted slightly differently: ``WE_ARA_Term_X_Y_Z_Reactor``. SpecificTerminals are not included.
- Type: bool
- Default: false

<details>
  <summary><b>Zones (expand)</b></summary>
<br>

**Zones**
Per zone, fairly self-explanatory I hope.
- Type: ZoneCustomData[]

**HibernateSpawnAligns**
An array of Vector3 positions for static bosses (ex. Megamom). Note that the EnemyGroup has to have the correct SpawnPlacementType to use its corresponding indexed spawn align. You're probably better off using a world event object, though. 
- Type: Vector3[]

**EnemySpawnPoints**
An array of Vector3 positions for SurvivalWaveSettings with an m_survivalWaveSpawnType of 5 (OnSpawnPoints). 
- Type: Vector3[]

**BioscanSpawnPoints**
An array of Vector3 positions for static bioscans. Somewhat redundant with [ECPC](thunderstore.io/c/gtfo/p/Inas07/ExtraChainedPuzzleCustomization/).
- Type: Vector3[]

**ForceGeneratorClusterMarkers**
Attempts to force generator clusters to spawn. Credits: [punmba](https://discord.com/channels/782438773690597389/783918553626836992/1407177782093414490).
- Type: bool
- Default: false

</details>

<details>
  <summary><b>WorldEventObjects (expand)</b></summary>
<br>

**WorldEventObjects**
Per custom WE object, fairly self-explanatory I hope.
- Type: WE_ObjectCustomData[]

**WorldEventObjectFilter**
The semi-unique key for the WE object, required. If multiple WE objects share the same name, one will be randomly selected between them. 
- Type: string

**AreaIndex**
The area index of the WE object, required. Area A = 0 and so on.
- Type: int

**UseExistingFilterInArea**
If there is already an existing WE object in the same area, you may add ARA functionality to it. Example: WE_SpecificTerminal PrefabOverrides or nav mesh bypassing.
- Type: bool
- Default: false

**UseRandomPosition**
Select a random point on nav mesh and use that for the WE object Position. 
- Type: bool
- Default: false

**Position** 
- Type: Vector3
- Default: Vector3.zero

**Rotation** 
- Type: Vector3
- Default: Vector3.zero

**Scale** 
- Type: Vector3
- Default: Vector3.one

</details>

<details>
  <summary><b>Components (expand)</b></summary>
<br>

**Components**
Optional. A <u>[dictionary](https://gtfo-modding.gitbook.io/wiki/reference/datablocks?q=wardenobjectiveeven#list-array-and-dictionary)</u> of ARA WE object components. *You can have up to one of each type of component per object.*
- Type: Dictionary<WorldEventComponent, WE_ComponentCustomData>
- Default: (empty)
- Accepted Values:
  - None
  - WE_ChainedPuzzle: Setup up WE object for WE chained puzzles.
  - WE_NavMarker: Redundant with [AWO Nav Markers](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#spawnnavmarker). 
  - WE_CollisionTrigger: (Not yet implemented.)
  - WE_LookatTrigger: (Not yet implemented.)
  - WE_InteractTrigger: (Not yet implemented.)
  - WE_SpecificTerminal: Not necessary for SpecificTermials, use this for PrefabOverrides and nav mesh bypassing.
  - WE_SpecificPickup: Not necesary for SpecificPickups, use this nav mesh bypassing and EventsOnPickup.

**PrefabOverride**
The prefab to change to override a SpecificTerminal to. Is complex-dependent! LGTuner multicomplexing can bypass this.
- Type: TerminalPrefab (enum)
- Default: None
- Accepted Values:
  - None
  - Default
  - MiningCover
  - MiniTerminal
  - DataCenterCube
  - ServiceCover
  - CyberDeck
  - GardensCover
  - GardensShelf

**EventsOnPickup**
Events to execute on the item being picked up. Events only execute once. Note that you should probably condition these events. For now, late join players can re-trigger these events.
- Type: List<WardenObjectiveEventData>

**NavMarkerType**
- Type: eMarkerType (enum)
- Default: Waypoint
- Accepted Values:
  - Player
  - Waypoint
  - NameOnly
  - Locator
  - BulkheadMain
  - BulkheadSecondary
  - BulkheadThird
  - Guidance

**PlaceOnStart**
- Type: bool
- Default: true

**IsToggle**
- Type: bool
- Default: false

**ColliderType**
- Type: ColliderType (enum)
- Default: Box
- Accepted Values:
  - Box
  - Sphere
  - Capsule

**Center**
- Type: Vector3
- Default: Vector3.zero

**Size** 
- Type: Vector3
- Default: Vector3.one

**Radius**
- Type: float
- Default: 0.0

**Height**
- Type: float
- Default: 0.0

**Direction**
- Type: Axis (enum)
- Default: None
- Accepted Values: 
  - None
  - X
  - Y
  - Z

**LookatMaxDistance**
- Type: float
- Default: 0.0

**InteractionText**
- Type: LocaleText

**CarryItemInsertType**
- Type: eCarryItemInsertTargetType (enum)
- Default: None
- Accepted Values:
  - None
  - PowerCell
  - SmallHSU
  - Crate

**RemoveItemOnInsert**
- Type: bool
- Default: false

</details>