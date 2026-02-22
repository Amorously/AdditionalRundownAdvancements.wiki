# Getting Started
Before getting too deep into things, I recommend following the [wiki's newbie guide](https://gtfo-modding.gitbook.io/wiki/guides/the-complete-newbie-guide) and [datablocks page](https://gtfo-modding.gitbook.io/wiki/reference/datablocks) as a refresher. If you ever have any simple questions, check the wiki first! I also strongly recommend changing the language mode of VSCode to "JSON With Comments" so that it doesn't complain about comments, and utilizing "Format Document" (Alt+Shift+F, or via right click context menu) when copy-pasting to auto-format your file!

![lang mode](https://github.com/user-attachments/assets/97bf4f9b-0b09-4a3c-929d-d437052b49ac)\
<img width="879" height="619" alt="image" src="https://github.com/user-attachments/assets/6bbae05c-9d23-4eab-8903-6f88a72e0959" />
![format doc](https://github.com/user-attachments/assets/91cf8b9b-df25-420f-bc0e-9b460032a4d5)

## Custom Files
MTFO should create a folder called `Custom` in the same directory where you store your datablocks. If for some reason you do not see this folder, then create one named "Custom" and launch the game once with ARA installed. Afterwards, a subfolder in the Custom folder called `AdditionalRundownAdvancements` will auto-generate along with another subfolder and template file. DO NOT put your ARA stuff inside the template! Instead, you should create your own `.json` files inside the same folder.\
LiveEdit is enabled by default in the BepInEx config file. When editing ARA files, save and re-drop into the level to see the changes applied. A message in the console will let you know that your changes were applied or if there was a parsing error in which you need to correct.