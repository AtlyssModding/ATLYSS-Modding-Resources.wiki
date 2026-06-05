This is a 2-in-1 guide for two different Unity game exporting methods, both achieve the same end-goal but have different use cases.
- [**AssetStudio**](../wiki/How-to-preview-&-export-game-assets#AssetStudio) ([**Download**](https://github.com/aelurum/AssetStudio/releases/latest) `AssetStudioModGUI-Net9_win64.zip`)
- [**AssetRipper**](../wiki/How-to-preview-&-export-game-assets#AssetRipper) ([**Download**](https://github.com/AssetRipper/AssetRipper/releases/latest) `AssetRipper_win_x64.zip`)

Scroll down to the Assets section and download the version suited for your machine, for Windows download the suggested ones above. Inside the zips is the programs, just extract them anywhere on your PC then find `AssetStudioModGUI` and `AssetRipper.GUI.Free` respectively.\
![Extraction](../raw/main/Wiki%20Dump/Exporting/01.png)
# AssetStudio
Running `AssetStudioModGUI.exe` opens a CMD window tied to the application. In the top left is dropdown menus, we'll use **File**, **Export**, **Filter Type** and later **Options**. (Tips: `Debug -> Show console logger` to hide the console. In the top right `Color Theme -> Dark Mode` to turn on dark mode.)

Click `"File -> Open Folder` then select `ATLYSS_Data` and click `Select Folder` in the bottom right. The directionary is probably `C:\Program Files (x86)\Steam\steamapps\common\ATLYSS` which you can paste into folder path at the top to get there.\
![File > Load Folder](../raw/main/Wiki%20Dump/Exporting/03.png)\
![Select Folder on ATLYSS_Data](../raw/main/Wiki%20Dump/Exporting/02.png)\
When it is done processing the assets there'll be objects in `Scene Hierarchy`. Don't worry about that and click on `Asset List` instead to see the big list of game assets!\
![Asset List tab](../raw/main/Wiki%20Dump/Exporting/04.png)\
Admittedly it's a bit overwhelming. Although you are able to preview Texture 2D and Mesh objects here.

Using the `Filter Type` menu you can specify what asset types to display, for example selecting `Texture2D` and `Mesh` only displays those assets. Double click and stretch the `Container` bar to change the sorting and see the full folder paths. These container strings represent folder trees in Unity Editor that developers use to keep their assets organised.

Generally the textures/meshes are in `_graphic` and audio is in `_sound`, currently advised to use AssetRipper to extract AudioClips as they'll be converted to WAV instead of OGG. Check out [**Vanilla Textures**](https://github.com/AtlyssModding/ATLYSS-Modding-Resources/tree/main/Vanilla%20Textures) and [**Clip Documentation**](https://github.com/kittycatto1/ZeinaKC-ModAudio-Route-Files/tree/Dominant/Clip%20Documentation)!

You can click on any of the Texture2D and Mesh objects to preview them in the right. At the bottom is controls for RGBA control and moving the 3D models!\
![Previewing a Texture2D](../raw/main/Wiki%20Dump/Exporting/05.png) ![Previewing a Mesh](../raw/main/Wiki%20Dump/Exporting/06.png)

Before we begin exporting we need to check `Options -> Export Options` to change `Group exported assets by` to `Container Path`.\
![Export Options](../raw/main/Wiki%20Dump/Exporting/07.png)

Now you can either right click on files you want to export (holding control or shift to select multiple files works) or use the `Export` dropdown options. After you do choose a  output folder and click select folder, it'll automatically open when complete.
![Right-click context menu](../raw/main/Wiki%20Dump/Exporting/08.png) ![Export dropdown options](../raw/main/Wiki%20Dump/Exporting/09.png)
# AssetRipper
Running `AssetRipper.GUI.Free.exe` opens a CMD window tied to the browser tab, ignore it. In the top left is dropdown menus, we'll only be using **File** and **Export**.\
![AssetRipper Console](../raw/main/Wiki%20Dump/Exporting/10.png)\
![AssetRipper Browser](../raw/main/Wiki%20Dump/Exporting/11.png)\
Click `"File -> Open Folder` then select `ATLYSS_Data` and click `Select Folder` in the bottom right. The directionary is probably `C:\Program Files (x86)\Steam\steamapps\common\ATLYSS` which you can paste into folder path at the top to get there. You can also use `Open File` to rip individual AssetBundles from mods like custom maps if you get to that point.\
![Select Folder on ATLYSS_Data](../raw/main/Wiki%20Dump/Exporting/02.png)\
The console will begin processing the assets and refresh the browser tab when complete, turning the button in the centre green. Click `Export -> Export All Files` then select a folder path and use `Export Primary Content`. You should ideally provide an empty folder or enable `Create Subfolder`!\
![AssetRipper Export](../raw/main/Wiki%20Dump/Exporting/12.png)\
The export may take a while as there is almost 10K files, inside the folder will be `Assets`, `Assemblies` and `Scripts`. From here you're on your own or a guide tells you to get something from here. [**Textures**](https://github.com/AtlyssModding/ATLYSS-Modding-Resources/tree/main/Vanilla%20Textures) are in `\Assets\Resources\_graphic` and [audio](https://github.com/kittycatto1/ZeinaKC-ModAudio-Route-Files/tree/Dominant/Clip%20Documentation) is in `\Assets\Resourcese\_sound`.\
![Assets Folder](../raw/main/Wiki%20Dump/Exporting/13.png)\