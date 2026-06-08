# Quickstart Guide
Welcome to the AdditionalRundownAdvancements wiki! ARA enables rundown devs to create world event objects, triggers, and animations without Unity, among other features (with more planned). If you have not used MTFO or mods with custom datablocks before then [click here](https://github.com/Amorously/AdditionalRundownAdvancements/wiki/Getting-Started)!

# Template
```jsonc
{
  "MainLevelLayout": 0,
  "Elevator": {
    "ForceDisableElevatorCargo": false,
    "OverrideDefaultElevatorCargoItems": false,
    "CustomElevatorCargoItems": [] 
  },
  "SetupWorldEventObjectOnAllTerminals": false,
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
          "Components": { /* See next section for component types */ }
        }
      ]
    }
  ]
}
```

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


**SetupWorldEventObjectOnAllTerminals**\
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
The area index of the WE object. Area A = 0, and so on. -1 will infer the area index based on the Position field. 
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
  <br>

# Components
ARA world event components replicate the other types of world event objects that the game utilizes. Note that the Components field is a [dictionary](https://gtfo-modding.gitbook.io/wiki/reference/datablocks#list-array-and-dictionary) (a collection of key objects mapped to value objects); it is structured differently than a list or array. You can add or remove component types as needed, but you can only have one of each key, or "component type", per object.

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

## WE_ChainedPuzzle
Creating a world event chained puzzle (WECP) requires setting up a few datablocks.\
First, we need to declare the component type in ARA. Note that since ARA does not currently have any customization for WECPs, we can set the value data to null. 
```json
"Components": {
  "WE_ChainedPuzzle": null
}
```
In your corresponding LevelLayoutDataBlock, add the following to your zone block:
```json
"WorldEventChainedPuzzleDatas": [
 {
   "ChainedPuzzle": 0,
   "WorldEventObjectFilter": "",
   "EventsOnScanDone": []
 },
]
```
To activate the WECP, we need to execute a Type 22 warden event.
```json
{
  "Type": 22,
  "WorldEventObjectFilter": ""
}
```

## WE_NavMarker
These are somewhat redundant if you are using the [AWO SpawnNavMarker event](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#spawnnavmarker).\
Declare the component type in ARA. The purple R8-style nav markers have the following values set:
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
In your corresponding LevelLayoutDataBlock, add the following to your zone block:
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
In vanilla, specific terminals always use the default terminal prefab. They must be placed above, below, or on valid nav mesh. The WE_SpecificTerminal component allows you to bypass both of these limitations. In order for ARA to know to bypass the limitations, set the PrefabOverride field to anything other than "None". Note that other geo decorations and markers are not aware of specific terminals, so you will have to position world event terminals accordingly with that in mind. 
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
Specific pickups (big pickup items spawned via world objects) are a rare feature used only in R7D1. They have the same nav mesh limitations as specific terminals where they must be placed above, below, or on valid nav mesh. The WE_SpecificPickup component allows you to bypass this.\
In your corresponding LevelLayoutDataBlock, add the following to your zone block:
```json
"SpecificPickupSpawningDatas": [
  {
    "PickupToSpawn": 0,
    "WorldEventObjectFilter": ""
  }
]
```
Unfortunately, specific pickups cannot be objective items. The WE_SpecificPickup component can alleviate this by executing warden events on the first pickup. Works with bots. It is highly recommended that you condition these events so that checkpoints and late-join players cannot retrigger the events.
```json
"Components": {
  "WE_SpecificPickup": {
    "EventsOnPickup": []
  }
}
```

## WE_CollisionTrigger
World event triggers are another type of world event object with an additional 3D collider component used purely for executing warden events. Collision triggers are simple in that they activate when a player touches the collider (bots are excluded).\
In your corresponding LevelLayoutDataBlock zone block, you should have a list field for EventsOnTrigger. Prepend the "WorldEventTriggerObjectFilter" field to all events you wish to be executed from the corresponding world event trigger. If you are using [AWO](https://thunderstore.io/c/gtfo/p/hirnukuono/AdvancedWardenObjective/), I suggest nesting your events under a [NestedEvent](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#nestedevent) for better organization. 
```json
"EventsOnTrigger": [
  {
    "WorldEventTriggerObjectFilter": "",
    "Type": 0
  }
]
```
Declare the component type and collider type in ARA. In the following code block, we are using a box collider. You can choose to use a box, sphere, or capsule collider for any ARA world event triggers (see other trigger components for examples).\
Box colliders require the following fields: Center, Size. The Center field is an offset from the Position field. Size corresponds to the size of the box, not the world event object. 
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
- If "IsToggle" is true, the world event trigger can be activated multiple times. This is generally undesirable for collision triggers.

## WE_LookatTrigger
A lookat trigger is type of world event trigger which executes warden events when a player (bots excluded) is within a set line-of-sight distance to its 3D collider.\
In your corresponding LevelLayoutDataBlock zone block, you should have a list field for EventsOnTrigger. Prepend the "WorldEventTriggerObjectFilter" field to all events you wish to be executed from the corresponding world event trigger. If you are using [AWO](https://thunderstore.io/c/gtfo/p/hirnukuono/AdvancedWardenObjective/), I suggest nesting your events under a [NestedEvent](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#nestedevent) for better organization. 
```json
"EventsOnTrigger": [
  {
    "WorldEventTriggerObjectFilter": "",
    "Type": 0
  }
]
```
Declare the component type and collider type in ARA. In this code block we are using a sphere collider. These are typically less common than box or capusle colliders. However, you can choose to use a box or capsule collider instead (see other trigger components for examples).\
Sphere colliders require the following fields: Center, Radius. The Center field is an offset from the Position field. Radius corresponds to the diameter of the sphere. 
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
- If "IsToggle" is true, the world event trigger can be activated multiple times. This is generally undesirable for lookat triggers.
- LookatMaxDistance is the furthest distance in meters the player can be to still activate the lookat trigger. 

## WE_InteractTrigger
An interact trigger is a somewhat complex type of world event trigger which executes warden events when the player completes an interaction prompt on the hud. Interact triggers can be optionally configured to only be interactible when a player is holding a certain type of big pickup item, and can remove the item from the player.\
In your corresponding LevelLayoutDataBlock zone block, you should have a list field for EventsOnTrigger. Prepend the "WorldEventTriggerObjectFilter" field to all events you wish to be executed from the corresponding world event trigger. If you are using [AWO](https://thunderstore.io/c/gtfo/p/hirnukuono/AdvancedWardenObjective/), I suggest nesting your events under a [NestedEvent](https://github.com/hirnukuono/AdvancedWardenObjective/wiki/AWO-Events-(20k)#nestedevent) for better organization. 
```json
"EventsOnTrigger": [
  {
    "WorldEventTriggerObjectFilter": "",
    "Type": 0
  }
]
```
Declare the component type and collider type in ARA. In this code block we are using a capsule collider. You can choose to use a box or sphere collider instead (see other trigger components for examples).\
Capsule colliders require the following fields: Center, Radius, Height. The Center field is an offset from the Position field. Radius impacts how wide the capusle will be. Height changes how tall the capsule collider will be. 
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
- If "IsToggle" is true, the world event trigger can be activated multiple times.
- InteractionText requires a TextDataBlock id. Strings are not supported at this time.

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
<br>


## WE_AnimationTrigger (WIP)
Animation triggers are a type of world event object used to play animations and toggle groups of GameObjects on or off. Animation triggers do not use 3D colliders, they are activated by a Type 15 warden event. 
```json
{
  "Type": 15,
  "Enabled": false,
  "WorldEventObjectFilter": ""
}
```
In ARA, WE_AnimationTriggers cannot currently toggle groups of objects or play animations. The WorldEventAnimationFilter field is required and will create a separate world event object with the given filter. Use the animation filter when executing a Type 15 warden event. This is subject to change in a future update. 
```json
"Components": {
  "WE_AnimationTrigger": {
      "WorldEventAnimationFilter": "",
      "PlayResetOnStartup": false,
      "ActivationMode": true
  }
}
```
- PlayResetOnStartup is only relevant if ActivationMode is false. This will disable the source world event object on elevator drop if PlayResetOnStartup is true. 
- ActivationMode will determine how the Enabled field in a Type 15 warden event toggles the object. 