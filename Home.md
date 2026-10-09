# Quickstart Guide
Welcome to the AdditionalRundownAdvancements wiki! ARA enables rundown developers to create world event objects, triggers, and animations without Unity, among other features (with more planned). If you have not used MTFO or mods with custom datablocks before then [click here](https://github.com/Amorously/AdditionalRundownAdvancements/wiki/Getting-Started)!

# Template
```jsonc
{
  "MainLevelLayout": 0,
  "Elevator": {
    "ForceDisableElevatorCargo": false,
    "OverrideDefaultElevatorCargoItems": false,
    "CustomElevatorCargoItems": [] 
  },
  "AutoWorldEventObjectPrefix": "WE_ARA_{0}_",
  "SetupWorldEventObjectOnAllTerminals": false,
  "Zones": [
    {
      "DimensionIndex": "Reality",
      "Layer": "MainLayer",
      "LocalIndex": "Zone_0",
      "HibernateSpawnAligns": [], 
      "EnemySpawnPoints": [],
      "BioscanSpawnPoints": [],
      "InvisibleWalls": [],
      "ForceGeneratorClusterMarkers": false,
      "SetupWorldEventObjectOnLightsInZone": false,
      "WorldEventObjects": [
        {
          "WorldEventObjectFilter": "",
          "InstanceIndex": 0,
          "AreaIndex": 0,
          "UseExistingFilterInArea": false,
          "UseRandomPosition": false,
          "RandomPositions": [],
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
          "Components": { /* See next section for component types */ }
        }
      ],
      "StaticEventsOnTrigger": [],
      "StaticWorldEventChainedPuzzleDatas": [],
      "StaticSpecificPickupSpawnDatas": [],
      "StaticSpecificTerminalSpawnDatas": []
    }
  ]
}
```
# Data

<details>
  <summary><b>MainLevelLayout (expand)</b></summary>

The ID of your LevelLayoutDB for the main layer in reality, required. One file per level.
- Type: uint

</details>

<details>
  <summary><b>Elevator (expand)</b></summary>
<br>

**ForceDisableElevatorCargo**\
Disable the elevator cargo container. For example, prevent the elevator cargo from spawning in a distribute power cells objective. 
- Type: bool
- Default: false

**OverrideDefaultElevatorCargoItems**\
Prevent any vanilla-spawned items from being added to the elevator cargo.
- Type: bool
- Default: fase

**CustomElevatorCargoItems**\
List of custom ItemDB IDs to be added to the elevator cargo.
- Type: uint[]

</details>

<details>
  <summary><b>Auto-WorldEvents (expand)</b></summary>
<br>

**AutoWorldEventObjectPrefix**\
This field changes the prefix used for automatically-generated world event objects such as lights and terminals, if used. 
- Type: string
- Default: `WE_ARA_{0}_`

By default, each WE object is formatted: `WE_ARA_{0}_X_Y_Z_W`. (The `{0}` in the string is replaced with the type of object it represents.) 
- Where **X** is the dimension index,
- **Y** is the layer type,
- **Z** is the local index,
- and **W** is the instance index (starting at 0).

**SetupWorldEventObjectOnAllTerminals**\
Adds a world event object on every traditionally-spawned terminal in the level, if true. This allows you to use a Type 21 warden event for any terminal in the level. 
- Type: bool
- Default: false

By default, each terminal WE object is formatted: `WE_ARA_Term_X_Y_Z_W`.
- Where **X** is the dimension index,
- **Y** is the layer type,
- **Z** is the local index,
- and **W** is the instance index (starting at 0). 

Example: ``WE_ARA_Term_0_0_0_0`` would equate to the first terminal in (Dimension 0, Layer 0, Zone 0). Reactor terminals are formatted slightly differently: ``WE_ARA_Term_X_Y_Z_Reactor``. SpecificTerminals are not included.

```json
{
  "Type": 21,
  "Enabled": false,
  "TerminalCommand": 0,
  "TerminalCommandRule": 0,
  "WorldEventObjectFilter": ""
}
```

</details>

<details>
  <summary><b>Zones (expand)</b></summary>
<br>

**Zones**\
An array of `ZoneCustomData` blocks.
- Type: ZoneCustomData[]

**DimensionIndex**\
Part of the global index... the dimension. 
- Type: eDimensionIndex (enum)
-  Default: 0

**Layer**\
Part of the global index... the layer.
- Type: LG_LayerType (enum: byte)
- Default: 0

**LocalIndex**\
Part of the global index... the zone.
- Type: eLocalZoneIndex (enum)
- Default: 0

**HibernateSpawnAligns**\
An array of Vector3 positions for static bosses (ex. Megamom). Note that the EnemyGroup has to have the correct SpawnPlacementType to use its corresponding indexed spawn align. You're likely better off using world event objects, though. 
- Type: Vector3[]

**EnemySpawnPoints**\
An array of Vector3 positions for SurvivalWaveSettings with an "m_survivalWaveSpawnType" of Type 5 (OnSpawnPoints). 
- Type: Vector3[]

**BioscanSpawnPoints**\
An array of Vector3 positions for static bioscans (example: T-scan paths). Somewhat redundant with [ECPC](thunderstore.io/c/gtfo/p/Inas07/ExtraChainedPuzzleCustomization/).
- Type: Vector3[]

**InvisibleWalls**\
An array of Vector3 Position/Rotation/Scale fields for invisible walls for players (enemies and projectiles/bullets can still pass through - aka layer 13). You can use these to fix softlocks or cheese spots in your layouts without needing to rely solely on custom assets or plugins to fix them.
- Type: CustomTransform[]

<details>
  <summary><b>(Expand)</b></summary>

```json
"InvisibleWalls": [
  {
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
    }
  }
]
```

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

Additionally, these invisible walls are eligible for live edit repositioning mid-level and ARAObjectsToActivate for WE_AnimationTrigger components. The filter used is based 
the global index and instance index in the array, formatted: ``ARA_InvisWall_X_Y_Z_W``. (Note: the prefix is *not* affected by the AutoWorldEventObjectPrefix field.)
- Where **X** is the dimension index,
- **Y** is the layer type,
- **Z** is the local index,
- and **W** is the instance index in the array definition (starting at 0).

Example: ``ARA_InvisWall_0_0_0_0`` would equate to the first invisble wall in the (Dimension 0, Layer 0, Zone 0) InvisbleWalls array definition.

**ForceGeneratorClusterMarkers**\
Attempts to force generator cluster markers in the zone to spawn in the correct area. Credits: [punmba](https://discord.com/channels/782438773690597389/783918553626836992/1407177782093414490).
- Type: bool
- Default: false

</details>

<details>
  <summary><b>WorldEventObjects (expand)</b></summary>
<br>

**SetupWorldEventObjectOnLightsInZone**\
Similiar to SetupWorldEventObjectOnAllTerminals, this field adds a world event object on every light in a zone, if true. This allows you to use a Type 23 warden event for any light in the zone. It is limited  per zone for convenience due to the high number of lights in a level. *These WE objects are more susceptible to light subseed rerolling.*
- Type: bool
- Default: false

By default, each light WE object is formatted: `WE_ARA_Light_X_Y_Z_W`. 
- Where **X** is the dimension index,
- **Y** is the layer type,
- **Z** is the local index,
- and **W** is the instance index (starting at 0). 

Example: ``WE_ARA_Light_0_0_0_0`` would equate to the first light in (Dimension 0, Layer 0, Zone 0). 

```json
{
  "Type": 23,
  "Enabled": false,
  "WorldEventObjectFilter": ""
}
```

**WorldEventObjects**\
An array of `WE_ObjectCustomData` blocks. 
- Type: WE_ObjectCustomData[]

**WorldEventObjectFilter**\
*Required.* A semi-unique string key for the world event object.\
If multiple WE objects share the same name, one will be randomly selected between them when queried. This can be useful for randomization with something like spawnpoints. 
- Type: string

**InstanceIndex**\
*Optional.* If the WorldEventObjectFilter is shared among multiple WE Objects, you can use this field to live edit reposition them. Starts at 0; represents the Xth occurrence of the filter. This field is ignored, otherwise, and if only the first occurrence of shared filters will be live edit repositioned.
- Type: int
- Default: 0

**AreaIndex**\
*Required.* The area index of the world event object. Area A = 0, and so on. -1 will infer the area index based on the Position field. 
- Type: int
- Default: 0

**UseExistingFilterInArea**\
If there is an existing WE object in the same area (i.e. built into the geo), you may add ARA functionality to it. Example: WE_SpecificTerminal's PrefabOverrides or nav mesh bypassing. You may also rotate and scale these objects, but you cannot reposition them. It is not recommended to add ARA components other than WE_SpecificTerminal or WE_SpecificPickup to these objects. 
- Type: bool
- Default: false

**UseRandomPosition**\
If there are no entries in RandomPositions, select a random point on the nav mesh and use that for the Position/Rotation/Scale fields. Otherwise randomly select an entry from RandomPosition (see below).
- Type: bool
- Default: false

**RandomPositions**\
If UseRandomPosition is true, randomly select an entry in the array and use that for the Position/Rotation/Scale fields.
- Type: CustomTransform[]

<details>
  <summary><b>(Expand)</b></summary>
<br>

```json
"RandomPositions": [
  {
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
    }
  }
]
```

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
</details>
  
<details>
  <summary><b>StaticDimensionWorldEvents (expand)</b></summary>
<br>

**StaticEventsOnTrigger**\
DimensionDB does not have a field for "EventsOnTrigger" in static dimensions. You can place those definitions in here exactly as you would for LevelLayoutDB, and they will be properly setup in the static dimension. 
- Type: List[WorldEventFromSourceData]

```json
"StaticEventsOnTrigger": [
  {
    "WorldEventTriggerObjectFilter": "",
    "Type": 0
  }
]
```

**StaticWorldEventChainedPuzzleDatas**\
DimensionDB does not have a field for "WorldEventChainedPuzzleDatas" in static dimensions. You can place those definitions in here exactly as you would for LevelLayoutDB, and they will be properly setup and traverse correctly in the static dimension. 
- Type: List[SpecificChainPuzzleSpawnData]

```json
"StaticWorldEventChainedPuzzleDatas": [
 {
   "ChainedPuzzle": 0,
   "WorldEventObjectFilter": "",
   "EventsOnScanDone": []
 }
]
```

**StaticSpecificPickupSpawnDatas**\
DimensionDB does not have a field for "SpecificPickupSpawningDatas" in static dimensions. You can place those definitions in here exactly as you would for LevelLayoutDB, and they will be properly setup and culled correctly in the static dimension. 
- Type: List[SpecificPickupSpawnData]

```json
"StaticSpecificPickupSpawnDatas": [
  {
    "PickupToSpawn": 0,
    "WorldEventObjectFilter": ""
  }
]
```

**StaticSpecificTerminalSpawnDatas**\
DimensionDB does not have a field for "SpecificTerminalSpawnDatas" in static dimensions. You can place those definitions in here exactly as you would for LevelLayoutDB, and they will be properly setup and culled correctly in the static dimension.\
These terminals maintain compatibility with [AWO TerminalSerialLookup (TSL)](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/Terminal-Serial-Lookup-(TSL)).
- Type: List[SpecificTerminalSpawnData]

```json
"StaticSpecificTerminalSpawnDatas": [
  {
    "WorldEventObjectFilter": "",
    "IsWardenObjective": false,
    "WardenObjectiveChainIndex": 0,
    "LocalLogFiles": [],
    "UniqueCommands": [],
    "StartingStateData": {
      "StartingState": 0,
      "UseCustomInfoText": false,
      "CustomInfoText": 0,
      "KeepShowingLocalLogCount": false,
      "AudioEventEnter": 0,
      "AudioEventExit": 0,
      "PasswordProtected": false,
      "PasswordHintText": "Password Required.",
      "GeneratePassword": false,
      "PasswordPartCount": 1,
      "ShowPasswordLength": true,
      "ShowPasswordPartPositions": false,
      "TerminalZoneSelectionDatas": []
    }
  }
]
```

</details>

# Components
ARA world event components replicate the other types of world event objects that the game utilizes. Note that the Components field is a [dictionary](https://gtfo-modding.gitbook.io/wiki/reference/datablocks#list-array-and-dictionary) (a collection of key objects mapped to value objects); it is structured differently than a list or array. You can add or remove component types as needed, but you can only have one of each key or "component type", per object. If the world event object does not have any components then you may omit the Components field for convenience.

<details>
  <summary><b>WorldEventComponent (expand)</b></summary>

- Type: enum
- Default: "None"
- Accepted values:
  - None
  - WE_ChainedPuzzle
  - WE_NavMarker
  - WE_CollisionTrigger
  - WE_LookatTrigger
  - WE_InteractTrigger
  - WE_SpecificTerminal
  - WE_SpecificPickup
  - WE_AnimationTrigger

</details>

<details>
  <summary><b>ColliderType (expand)</b></summary>

See world event triggers sections (WE_CollisionTrigger, WE_LookatTrigger, WE_InteractTrigger) for more info.
- Type: enum
- Default: "None"
- Accepted values:
  - None - (No colliders!)
  - Box - (Very common, used for most WE triggers.)
  - Sphere - (Less common?)
  - Capsule - (Somewhat common, used for security sensors.)

```json
"ColliderType": "Box",
"Center": {
  "x": 0.0,
  "y": 0.0,
  "z": 0.0
},
"Size": {
  "x": 1.0,
  "y": 1.0,
  "z": 1.0
}
```
```json
"ColliderType": "Sphere",
"Center": {
  "x": 0.0,
  "y": 0.0,
  "z": 0.0
},
"Radius": 0.0
```
```json
"ColliderType": "Capsule",
"Center": {
  "x": 0.0,
  "y": 0.0,
  "z": 0.0
},
"Radius": 0.0,
"Height": 0.0,
```

</details>

## WE_ChainedPuzzle
Creating a world event chained puzzle (WECP) requires setting up a few things in json.\
First, we need to declare the component type in ARA. Note that since ARA does not currently have any customization for WECPs, we can set the value data to null. 
```json
"Components": {
  "WE_ChainedPuzzle": null
}
```
In your corresponding LevelLayoutDB, add the following to your zone block and populate the ChainedPuzzle (ChainedPuzzleDB id) and WorldEventObjectFilter fields. Note that you can execute warden events when the chained puzzle is completed, similar to EventsOnDoorScanDone.
```json
"WorldEventChainedPuzzleDatas": [
 {
   "ChainedPuzzle": 0,
   "WorldEventObjectFilter": "",
   "EventsOnScanDone": []
 }
]
```
To activate the WECP, we need to execute a Type 22 warden event.
```json
{
  "Type": 22,
  "WorldEventObjectFilter": ""
}
```
WECPs are compatible with [ECPC](thunderstore.io/c/gtfo/p/Inas07/ExtraChainedPuzzleCustomization/).

## WE_NavMarker
These are somewhat redundant if you are using the [AWO SpawnNavMarker event](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#spawnnavmarker).\
Declare the component type in ARA. The purple R8-style nav markers have the following values:
```json
"Components": {
  "WE_NavMarker": {
    "NavMarkerType": "Waypoint",
    "PlaceOnStart": true
  }
}
```
<details>
  <summary><b>NavMarkerType (expand)</b></summary>

- Type: enum
- Default: "Waypoint"
- Accepted values:
  - Player
  - Waypoint
  - NameOnly
  - Locator
  - BulkheadMain
  - BulkheadSecondary
  - BulkheadThird
  - Guidance

</details>  

World event nav markers are toggled on/off via the Enabled field in a Type 17 warden event.
```json
{
  "Type": 17,
  "Enabled": false,
  "WorldEventObjectFilter": ""
}
```

## WE_SpecificTerminal
Specific terminals (terminals spawned via world event objects) do not need this ARA component type to be spawned in game. The WE_SpecificTerminal component is used for additional customization.\
In your corresponding LevelLayoutDB, add the following to your zone block and populate the WorldEventObjectFilter field. Note that the terminal fields here are nearly the same as normal terminals. I believe that "IsWardenObjective" and "WardenObjectiveChainIndex" are used for timed terminal sequence objectives?
```json
"SpecificTerminalSpawnDatas": [
  {
    "WorldEventObjectFilter": "",
    "IsWardenObjective": false,
    "WardenObjectiveChainIndex": 0,
    "LocalLogFiles": [],
    "UniqueCommands": [],
    "StartingStateData": {
      "StartingState": 0,
      "UseCustomInfoText": false,
      "CustomInfoText": 0,
      "KeepShowingLocalLogCount": false,
      "AudioEventEnter": 0,
      "AudioEventExit": 0,
      "PasswordProtected": false,
      "PasswordHintText": "Password Required.",
      "GeneratePassword": false,
      "PasswordPartCount": 1,
      "ShowPasswordLength": true,
      "ShowPasswordPartPositions": false,
      "TerminalZoneSelectionDatas": []
    }
  }
]
```
In vanilla, specific terminals always use the default terminal prefab. They must be placed above, below, or on valid nav mesh. The WE_SpecificTerminal component allows you to bypass both of these limitations. In order for ARA to know to bypass these limitations, set the PrefabOverride field to anything other than "None". Note that geo decorations and markers are not aware of specific terminals, so you will have to position them accordingly with that in mind.
```json
"Components": {
  "WE_SpecificTerminal": {
    "PrefabOverride": "None" 
  }
}
```
<details>
  <summary><b>PrefabOverride (expand)</b></summary>

Note that PrefabOverrides are complex-dependent! I.e. "ServiceCover" will only load if the service complex is loaded for the level. 
- Type: enum
- Default: "None"
- Accepted values:
  - None
  - Default
  - MiningCover
  - MiniTerminal
  - DataCenterCube
  - ServiceCover
  - CyberDeck
  - GardensCover
  - GardensShelf

</details>  

## WE_SpecificPickup
Specific pickups (big pickup items spawned via world objects) are a rare world event feature used only in R7D1. They have the same nav mesh limitations as specific terminals where they must be placed above, below, or on valid nav mesh. The WE_SpecificPickup component allows you to bypass this.\
In your corresponding LevelLayoutDB, add the following to your zone block and populate the PickupToSpawn (ItemDB id) and WorldEventObjectFilter fields:
```json
"SpecificPickupSpawningDatas": [
  {
    "PickupToSpawn": 0,
    "WorldEventObjectFilter": ""
  }
]
```
Unfortunately, specific pickups cannot be objective items. The WE_SpecificPickup component can alleviate this somewhat, however, by executing warden events on the first time the item is picked up. Works with bots. *It is highly recommended that you condition these events so that checkpoints and late-join players cannot re-trigger the events.*
```json
"Components": {
  "WE_SpecificPickup": {
    "EventsOnPickup": []
  }
}
```

## WE_CollisionTrigger
World event triggers are another type of world event object with an additional 3D collider component used purely for executing warden events. Collision triggers are simple in that they activate when a player touches the collider (bots are excluded).\
In your corresponding LevelLayoutDB zone block, you should have a list field for EventsOnTrigger. Prepend the "WorldEventTriggerObjectFilter" field to all events you wish to be executed from the corresponding world event trigger.\
If you are using [AWO](https://thunderstore.io/c/gtfo/p/hirnukuono/AdvancedWardenObjective/), I suggest nesting your events under a [NestedEvent](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#nestedevent) for better organization and [EOS](https://thunderstore.io/c/gtfo/p/Amorously/ExcellentObjectiveSetup/) event compatibility. 
```json
"EventsOnTrigger": [
  {
    "WorldEventTriggerObjectFilter": "",
    "Type": 0
  }
]
```
Declare the component type. Then choose to use a either a box, sphere, or capsule collider for the ARA world event trigger:

<details>
  <summary><b>BoxCollider (expand)</b></summary>

```json
"Components": {
  "WE_CollisionTrigger": {
    "ColliderType": "Box",
    "Center": {
      "x": 0.0,
      "y": 0.0,
      "z": 0.0
    },
    "Size": {
      "x": 1.0,
      "y": 1.0,
      "z": 1.0
    },
    "IsToggle": false
  }
}
```
- The Center field is an offset from the Position field. 
- Size corresponds to the size of the box collider, not the world event object. 
- If "IsToggle" is true, the world event trigger can be activated multiple times. This is typically undesirable for collision triggers.

</details>
  <br>

<details>
  <summary><b>SphereCollider (expand)</b></summary>

```json
"Components": {
  "WE_CollisionTrigger": {
    "ColliderType": "Sphere",
    "Center": {
      "x": 0.0,
      "y": 0.0,
      "z": 0.0
    },
    "Radius": 0.0,
    "IsToggle": false
  }
}
```
- The Center field is an offset from the Position field. 
- Radius corresponds to the diameter of the sphere collider.
- If "IsToggle" is true, the world event trigger can be activated multiple times. This is typically undesirable for collision triggers.

</details>
  <br>

<details>
  <summary><b>CapsuleCollider (expand)</b></summary>

```json
"Components": {
  "WE_CollisionTrigger": {
    "ColliderType": "Capsule",
    "Center": {
      "x": 0.0,
      "y": 0.0,
      "z": 0.0
    },
    "Radius": 0.0,
    "Height": 0.0,
    "IsToggle": false
  }
}
```
- The Center field is an offset from the Position field. 
- Radius impacts how wide the capusle collider will be. 
- Height affects how tall the capsule collider will be. 
- If "IsToggle" is true, the world event trigger can be activated multiple times. This is typically undesirable for collision triggers.

</details>


## WE_LookatTrigger
World event triggers are another type of world event object with an additional 3D collider component used purely for executing warden events. A lookat trigger is type of world event trigger which executes warden events when a player (bots excluded) is within a set line-of-sight distance to its 3D collider.\
In your corresponding LevelLayoutDB zone block, you should have a list field for EventsOnTrigger. Prepend the "WorldEventTriggerObjectFilter" field to all events you wish to be executed from the corresponding world event trigger.\
If you are using [AWO](https://thunderstore.io/c/gtfo/p/hirnukuono/AdvancedWardenObjective/), I suggest nesting your events under a [NestedEvent](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#nestedevent) for better organization and [EOS](https://thunderstore.io/c/gtfo/p/Amorously/ExcellentObjectiveSetup/) event compatibility. 
```json
"EventsOnTrigger": [
  {
    "WorldEventTriggerObjectFilter": "",
    "Type": 0
  }
]
```
Declare the component type. Then choose to use a either a box, sphere, or capsule collider for the ARA world event trigger:

<details>
  <summary><b>BoxCollider (expand)</b></summary>

```json
"Components": {
  "WE_LookatTrigger": {
    "ColliderType": "Box",
    "Center": {
      "x": 0.0,
      "y": 0.0,
      "z": 0.0
    },
    "Size": {
      "x": 1.0,
      "y": 1.0,
      "z": 1.0
    },
    "IsToggle": false,
    "LookatMaxDistance": 0.0
  }
}
```
- The Center field is an offset from the Position field. 
- Size corresponds to the size of the box collider, not the world event object. 
- If "IsToggle" is true, the world event trigger can be activated multiple times. This is typically undesirable for lookat triggers.
- LookatMaxDistance is the furthest line-of-sight distance in meters players can be to still activate the lookat trigger. 

</details>
  <br>

<details>
  <summary><b>SphereCollider (expand)</b></summary>

```json
"Components": {
  "WE_LookatTrigger": {
    "ColliderType": "Sphere",
    "Center": {
      "x": 0.0,
      "y": 0.0,
      "z": 0.0
    },
    "Radius": 0.0,
    "IsToggle": false,
    "LookatMaxDistance": 0.0
  }
}
```
- The Center field is an offset from the Position field. 
- Radius corresponds to the diameter of the sphere collider.
- If "IsToggle" is true, the world event trigger can be activated multiple times. This is typically undesirable for lookat triggers.
- LookatMaxDistance is the furthest line-of-sight distance in meters players can be to still activate the lookat trigger. 

</details>
  <br>

<details>
  <summary><b>CapsuleCollider (expand)</b></summary>

```json
"Components": {
  "WE_LookatTrigger": {
    "ColliderType": "Capsule",
    "Center": {
      "x": 0.0,
      "y": 0.0,
      "z": 0.0
    },
    "Radius": 0.0,
    "Height": 0.0,
    "IsToggle": false,
    "LookatMaxDistance": 0.0
  }
}
```
- The Center field is an offset from the Position field. 
- Radius impacts how wide the capusle collider will be. 
- Height affects how tall the capsule collider will be. 
- If "IsToggle" is true, the world event trigger can be activated multiple times. This is typically undesirable for collision triggers.
- LookatMaxDistance is the furthest line-of-sight distance in meters players can be to still activate the lookat trigger. 

</details>


## WE_InteractTrigger
World event triggers are another type of world event object with an additional 3D collider component used purely for executing warden events. An interact trigger is a somewhat complex type of world event trigger which executes warden events when the player completes an interaction prompt on the hud. Interact triggers can be optionally configured to only be interactible when a player is holding a certain type of big pickup item, and can also remove the item from the player.\
In your corresponding LevelLayoutDB zone block, you should have a list field for EventsOnTrigger. Prepend the "WorldEventTriggerObjectFilter" field to all events you wish to be executed from the corresponding world event trigger.\
If you are using [AWO](https://thunderstore.io/c/gtfo/p/hirnukuono/AdvancedWardenObjective/), I suggest nesting your events under a [NestedEvent](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#nestedevent) for better organization and [EOS](https://thunderstore.io/c/gtfo/p/Amorously/ExcellentObjectiveSetup/) event compatibility.  
```json
"EventsOnTrigger": [
  {
    "WorldEventTriggerObjectFilter": "",
    "Type": 0
  }
]
```
Declare the component type. Then choose to use a either a box, sphere, or capsule collider for the ARA world event trigger:

<details>
  <summary><b>BoxCollider (expand)</b></summary>

```json
"Components": {
  "WE_InteractTrigger": {
    "ColliderType": "Box",
    "Center": {
      "x": 0.0,
      "y": 0.0,
      "z": 0.0
    },
    "Size": {
      "x": 1.0,
      "y": 1.0,
      "z": 1.0
    },
    "IsToggle": false,
    "InteractionText": 0,
    "CarryItemInsertType": "None",
    "CarryItemTransform": {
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
      }
    },
    "RemoveItemOnInsert": false,
    "ItemStateAfterInsert": "Default" 
  }
}
```
- The Center field is an offset from the Position field. 
- Size corresponds to the size of the box collider, not the world event object. 
- If "IsToggle" is true, the world event trigger can be activated multiple times. This is may be undesirable for interact triggers.
- InteractionText requires a TextDB id. Strings are not supported at this time.

<details>
  <summary><b>CarryItemInsertType (expand)</b></summary>

CarryItemInsertType determines whether a certain type of pickup must be held by the player for the interact trigger to be interactible. This field can be somewhat limiting in that certain items, such as the MWP, are classified internally as a SmallHSU. 
- Type: enum
- Default: "None"
- Accepted values:
  - None
  - PowerCell
  - SmallHSU
  - Crate

</details>  
<br>

- CarryItemTransform is the world position of where to place a "consumed" big pickup.
- If RemoveItemOnInsert is true, remove the item from the player.

<details>
  <summary><b>ItemStateAfterInsert (expand)</b></summary>

Determines the logic for how a "consumed" big pickup item is placed in the world. 
- Type: enum
- Default: "Default"
- Accepted values:
  - Default
  - Inserted_Visible_NotInteractable
  - Inserted_Disabled

</details>
</details>
  <br>

<details>
  <summary><b>SphereCollider (expand)</b></summary>

```json
"Components": {
  "WE_InteractTrigger": {
    "ColliderType": "Sphere",
    "Center": {
      "x": 0.0,
      "y": 0.0,
      "z": 0.0
    },
    "Radius": 0.0,
    "IsToggle": false,
    "InteractionText": 0,
    "CarryItemInsertType": "None",
    "CarryItemTransform": {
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
      }
    },
    "RemoveItemOnInsert": false,
    "ItemStateAfterInsert": "Default" 
  }
}
```
- The Center field is an offset from the Position field. 
- Radius corresponds to the diameter of the sphere collider.
- If "IsToggle" is true, the world event trigger can be activated multiple times. This is may be undesirable for interact triggers.
- InteractionText requires a TextDB id. Strings are not supported at this time.

<details>
  <summary><b>CarryItemInsertType (expand)</b></summary>

CarryItemInsertType determines whether a certain type of pickup must be held by the player for the interact trigger to be interactible. This field can be somewhat limiting in that certain items, such as the MWP, are classified internally as a SmallHSU. 
- Type: enum
- Default: "None"
- Accepted values:
  - None
  - PowerCell
  - SmallHSU
  - Crate

</details>  
<br>

- CarryItemTransform is the world position of where to place a "consumed" big pickup.
- If RemoveItemOnInsert is true, remove the item from the player.

<details>
  <summary><b>ItemStateAfterInsert (expand)</b></summary>

Determines the logic for how a "consumed" big pickup item is placed in the world. 
- Type: enum
- Default: "Default"
- Accepted values:
  - Default
  - Inserted_Visible_NotInteractable
  - Inserted_Disabled

</details>
</details>
  <br>

<details>
  <summary><b>CapsuleCollider (expand)</b></summary>

```json
"Components": {
  "WE_InteractTrigger": {
    "ColliderType": "Capsule",
    "Center": {
      "x": 0.0,
      "y": 0.0,
      "z": 0.0
    },
    "Radius": 0.0,
    "Height": 0.0,
    "IsToggle": false,
    "InteractionText": 0,
    "CarryItemInsertType": "None",
    "CarryItemTransform": {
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
      }
    },
    "RemoveItemOnInsert": false,
    "ItemStateAfterInsert": "Default" 
  }
}
```
- The Center field is an offset from the Position field. 
- Radius impacts how wide the capusle collider will be. 
- Height affects how tall the capsule collider will be.
- If "IsToggle" is true, the world event trigger can be activated multiple times. This is may be undesirable for interact triggers.
- InteractionText requires a TextDB id. Strings are not supported at this time.

<details>
  <summary><b>CarryItemInsertType (expand)</b></summary>

CarryItemInsertType determines whether a certain type of pickup must be held by the player for the interact trigger to be interactible. This field can be somewhat limiting in that certain items, such as the MWP, are classified internally as a SmallHSU. 
- Type: enum
- Default: "None"
- Accepted values:
  - None
  - PowerCell
  - SmallHSU
  - Crate

</details>  
<br>

- CarryItemTransform is the world position of where to place a "consumed" big pickup.
- If RemoveItemOnInsert is true, remove the item from the player.

<details>
  <summary><b>ItemStateAfterInsert (expand)</b></summary>

Determines the logic for how a "consumed" big pickup item is placed in the world. 
- Type: enum
- Default: "Default"
- Accepted values:
  - Default
  - Inserted_Visible_NotInteractable
  - Inserted_Disabled

</details>  
</details>

## WE_AnimationTrigger
Animation triggers are a type of world event object used to play animations and toggle groups of GameObjects on or off. *Note: WE_AnimationTrigger components cannot play animations or reference non-ARA-created objects.*
```json
"Components": {
  "WE_AnimationTrigger": {
    "WorldEventAnimationFilter": "",
    "PlayResetOnStartup": false,
    "ActivationMode": true,
    "ARAObjectsToActivate": []
  }
}
```
- The WorldEventAnimationFilter field is only required if using the WE_AnimationTrigger component in conjunction with other components (leave it empty, otherwise). This will create a separate world event object with the given animation filter. I recommend using unique names for these.
- PlayResetOnStartup is only relevant if "ActivationMode" is false. This will disable the source world event object on elevator drop if "PlayResetOnStartup" is true. 
- The ActivationMode field controls how the Enabled field in a Type 15 warden event affects the object. When "ActivationMode" is true, setting Enabled to true enables the source object (and false disables it). When "ActivationMode" is false, setting Enabled to true disables the source object (and false enables it).
- ARAObjectsToActivate is an array of strings `["A", "B"]`. It currently only recognizes filters of world event objects and invisible walls created by ARA. If there are any shared fitlers, *all* corresponding WE objects will be used.

Animation triggers do not use 3D colliders, they are instead activated by a Type 15 warden event. 
```json
{
  "Type": 15,
  "Enabled": false,
  "WorldEventObjectFilter": ""
}
```