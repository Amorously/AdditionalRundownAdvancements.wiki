# Quickstart Guide
Welcome to the AdditionalRundownAdvancements wiki! ARA enables rundown devs to create world event objects without Unity, among other features (with more planned). If you have not used MTFO or mods with custom datablocks before, I recommend first following the [wiki's newbie guide](https://gtfo-modding.gitbook.io/wiki/guides/the-complete-newbie-guide) to learn how to set up your datablocks and create a dev environment.

Before getting too deep into things, I suggest reading through the [datablocks page](https://gtfo-modding.gitbook.io/wiki/reference/datablocks) on the modding wiki as a refresher. If you ever have any simple questions, check the wiki first! I also strongly recommend changing the language mode of VSCode to "JSON With Comments" so that it doesn't complain about comments, and utilizing "Format Document" (Alt+Shift+F, or via right click context menu) when copy-pasting to auto-format your file!

![lang mode](https://github.com/user-attachments/assets/97bf4f9b-0b09-4a3c-929d-d437052b49ac)\
<img width="879" height="619" alt="image" src="https://github.com/user-attachments/assets/6bbae05c-9d23-4eab-8903-6f88a72e0959" />
![format doc](https://github.com/user-attachments/assets/91cf8b9b-df25-420f-bc0e-9b460032a4d5)


## Custom Files
MTFO should create a folder called "Custom" in the same directory where you store your datablocks. If for some reason you do not see this folder, then create one named "Custom". Launch the game once with ARA installed. Afterwards, a subfolder in the Custom folder called "AdditionalRundownAdvancements" and subfolder "LevelLayout" will auto-generate along with the following template file:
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
LiveEdit and creating a new template file are enabled by default. More subfolders for additional modules will be added in the future. 

## [Data](https://github.com/Amorously/AdditionalRundownAdvancements/wiki/ARA-Data)