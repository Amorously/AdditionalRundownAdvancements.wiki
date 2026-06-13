# Getting Started
Having an decent understanding of the following resources may help you when working with ARA: [the modding wiki's newbie guide](https://gtfo-modding.gitbook.io/wiki/guides/the-complete-newbie-guide) and [datablocks page](https://gtfo-modding.gitbook.io/wiki/reference/datablocks) as a refresher. If you ever have any questions, check the wiki or ask in the [modding discord](https://discord.com/channels/782438773690597389/1264277162685628528).\
I strongly recommend changing the language mode of VSCode to "JSON With Comments" so that it doesn't complain about comments, and utilizing "Format Document" (Alt+Shift+F, or via right click context menu) when copy-pasting to auto-format your file.

![lang mode](https://github.com/user-attachments/assets/97bf4f9b-0b09-4a3c-929d-d437052b49ac)\
<img width="879" height="619" alt="image" src="https://github.com/user-attachments/assets/6bbae05c-9d23-4eab-8903-6f88a72e0959" />
![format doc](https://github.com/user-attachments/assets/91cf8b9b-df25-420f-bc0e-9b460032a4d5)

## Custom Files
Download MTFO and ARA and launch the game once. MTFO should create a folder called `Custom` in the same directory where you store your datablocks. If for some reason you do not see this folder, then create one called "Custom" and launch the game again. A subfolder in the Custom folder called `AdditionalRundownAdvancements` will auto-generate with an additional subfolder `LevelLayout` and template file.

## Your First Custom Datablock World Event Object
Now that you have the `AdditionalRundownAdvancements` folder setup, you need to create a `.json` file in the `LevelLayout` subfolder. For now, all ARA data is read from this subfolder. Name the file whatever you like (example: "A1.json"). DO NOT put your ARA data inside the auto-generated template file! It will get overwritten. You will need to create a unique file for each level that uses ARA features.\
The format for these files is specificed on the homepage. Let's copy and paste the following trimmed code block:
```jsonc
{
  "MainLevelLayout": 0,
  "Zones": [
    {
      "DimensionIndex": "Reality",
      "Layer": "MainLayer",
      "LocalIndex": "Zone_0",
      "WorldEventObjects": [
        {
          "WorldEventObjectFilter": "MyCoolWorldEventObject3",
          "AreaIndex": 0,
          "Position": {
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
          }
        }
      ]
    }
  ]
}
```
Let's step through what this is doing:
  1. The MainLevelLayout field is how ARA matches datablocks to the active level. This will always be the main layer's LevelLayoutDataBlock persistentID for reality. 
  2. The Zones field is a list `[]` of CustomZoneData blocks. This example only has one block. All Zones are identified by a "global index". You can think of this as a coordinate or tuple of the DimensionIndex, Layer, and LocalIndex fields. You can determine this by using the CConsole `F2` menu. 
  3. The WorldEventObjects field is an array `[]` of WE_CustomData blocks. This example only has one block. All WorldEventObjects must have WorldEventObjectFilter, Position and/or AreaIndex fields. 

Because we cannot have persistentIDs of 0, make sure to change this to the level layout of your level. When you drop into your level and run the CConsole command ``WorldEventGizmo -showall`` you will see a new world event object, indicated by the gizmo in the elevator at the center of the void. 

LiveEdit is an active feature in ARA; hot reloading does nothing for this mod. When editing ARA datablocks, save the file and you will see a message in the console stating that changes were successfully applied, or if there is a parsing error to correct. While in the level, try changing the Position field and save the file. Note that you may need to refresh the gizmo by running the CConsole command again to for the gizmmo to update. LiveEdit cannot create or destroy ARA world event objects mid-level, it can only reposition or resize them. You will need to redrop into the level for any other changes. If everything saved and updated successfully, you should see the world event object move to the new location.

