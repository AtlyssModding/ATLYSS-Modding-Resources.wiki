We will be using r2modman (R2MM) for this guide, as it runs into the least issues while maintaining a very high quality manager. There are technically [3 mod managers](https://github.com/AtlyssModding/ATLYSS-Modding-Resources/wiki/Links#mod-managers) but information and images here will be strictly R2MM. For more help with r2modman, check out their [**Github Wiki**](https://github.com/ebkr/r2modmanPlus/wiki).
#
## Setting Up R2MM
1. Download r2modman from Thunderstore or get the latest release from their Github, should be `r2modman-Setup-3.VERSION.exe`.
- [**Thunderstore page**](https://thunderstore.io/c/atlyss/p/ebkr/r2modman/) (Click "Manual Download" to get the zip file)
- [**Github releases**](https://github.com/ebkr/r2modmanPlus/releases/latest)

You will need at least V3.1.55 if you are somehow unable to get latest. Linux users you will also want to get/use the AppImage release.\
More installing information: https://github.com/ebkr/r2modmanPlus?tab=readme-ov-file#installing

2. Once it's done downloading, run `r2modman-Setup-3.VERSION.exe` to start the installer. You don't need to extract the zip if you got it from Thunderstore.
3. After the install is done, open it up (or it automatically did). You will be greeted by the "Game Selection" screen, search or look for ATLYSS and hover over it to select it, "Set as default" means the mod manager will automatically open up with the game of choice, probably use that.
4. You should finally be at "Profile Selection". Mod managers allow you to create multiple profiles so you can install and manage your modlists as you wish. All profiles come with a "Default" profile, so just click on "Select Profile" and we can begin the modding.
5. This is where the mod manager will list and install the mods you have, to the left is all the buttons we can and will be using:
- **ATLYSS**
  - `Start modded` (Run with the profile's mods by letting BepInEx load)
  - `Start vanilla` (Run the game like you would through Steam)
- **Mods**
  - `Installed` (Your modlist, where we currently are)
  - `Online` (The mods that are published on [Thunderstore's website](https://thunderstore.io/c/atlyss/). Do note mod managers refresh the list every couple hours)
- **Other**
  - `Config editor` (Built-in editor for configuring mods)
  - `Settings` (The manager's settings, very important for some things so we will return to it later)
  - `Help` (Help for the manager, won't explain them here so give it a read!)

At the bottom left will be the profile's name, probably `Default` with a tiny "Profile", there is more buttons here!
- `Change profile` (Exit the current profile)
- `Export profile as a file` (Export your profile's mods and configuration files into a R2Z file to share)
- `Export profile as a code` (Export your profile's mods and configuration files into a code to share)
- `Import local mod` (Will explain this better later, practically install mods offline)
#
## Installing Mods
1. Clicking on the "Online" tab is where you'll be able to find and install mods. Click on the listing of the mod you would like to install, such as "BepInExPack" and it'll open a side-popup. After the side-popup is opened, you will see a bunch of information and buttons, like the `README`, `CHANGELOG`, and the mod's dependencies, the manager will automatically fetch the dependencies.
- If you want to see NSFW mods, click on "Filter" in the top right and tick `Allow NSFW (potentially explicit) mods` on. NSFW mods get a indicator logo.
2. Click on "Download", then "Download with dependencies", the latest vesrion will be auto-selected. Keep it that way unless you have a specific reason!
3. Back to the "Installed" tab, you will see the mod you downloaded and its dependencies (if any). Now you can click Start modded, and launch the game!

Just before the game launches, a CMD window will appear named `BepInEx 5.VERSION - ATLYSS`, this is the BepInEx console log output window. Do not close it accidentally, it is attached to the game and will force close the game when it is closed! Exceptions, errors and warnings will be logged in here to notify when things have gone wrong, or just a lot of spam from mods doing their job. I'll show you how to configure the console later.

The contents of this output is all saved to a file called LogOutput.LOG, and if you have a problem with the game and/or mods, you will likely be asked to send it. You can go to the mod manager's settings and either search up "Copy log file contents to clipboard", or click on the Debugging tab and find it. For better (universal) explanations: [**Troubleshooting Standard**](https://github.com/AtlyssModding/ATLYSS-Modding-Resources/wiki/Troubleshooting-Standard).

Posting it on a Discord server with a log muncher bot like Pawsy or WrenchMan will get the log file automatically parsed and checked for any warnings or errors for quickly determining issues. Currently both of these only exist in 1 ATLYSS server each, but you can find and use WrenchMan in [**Atlyss Modding Central**](https://discord.gg/hQceRJ7pEW), which was forked specifically for ATLYSS.
#
## Modpacks/Bundles
Now that you've figured out how to install mods by themselves, you can try installing modpacks (or bundles, will explain later). Modpacks in simple terms are packages with a lot of dependencies.

1. Go back to the "Online" tab, then on the top right, click on "Filter".
2. `Mods must contain at least one of these categories` -> Modpacks + Bundles (tick NSFW on if you want)
3. Click `Apply Filters`. Now you'll see all of the available modpacks/bundles, this is where you can make the best use of mod profiles, as modpacks are primarily used by communities.
- Modpacks have a special property to download the *exact* version listed on the pack, which can downgrade existing mods in your profile.
- Bundles serve the exact same purpose but remove the "exact" property, and what most modpacks use instead.

After installing a modpack, you can find the pack itself and disable it to avoid the "Other mods depend on this mod" popup that'll show up whenever you try to disable any of the mods it installed.\
It will still ask to update without enabling itself fortunately, though still includes the "downgrade" aspect for modpacks, which bundles do not have. Alternately just uninstall the modpack once done and install mods yourself, since updates only have the power to add more mods.
#
## Sharing Modlists
Besides modpacks, you can also share your profile's modlist or get someone else's modlist through two easy methods using R2MM!
1. After entering a profile, you can either click on the bottom left where it says profile or go into settings and search up "Export", could also easily find it in the "Profile" category.
2. Pick either "Export profile as code" or "Export profile as a file". (note that larger profiles will take longer to generate for and may lag)
- Exporting as code will open a popup with the code and automatically add it to your clipboard, now you can share it. (There is no time limit!)
- Exporting as file will open file explorer and ask you to choose a folder to save to, these can get pretty heavy pretty quick and Discord limits file uploads severely (10MB for non-nitro).

Exporting through code still creates a R2Z file like exporting through file does and automatically puts it into `..\AppData\Roaming\r2modmanPlus-local\ATLYSS\exports`, though this time its just the profile name without the added gibberish.

3. Exit the profile then click on "Import / Update".
4. Select either "From file" or "From code" depending on what you have.
5. Once it loads, click "Import" and select either "Import new profile" or "Update existing profile", I would suggest the first option most of the time.
- If you got hit with `These packages in the profile were not found on Thunderstore and will not be installed:`, probably ignore it and just click `I understand that some of the mods won't be imported`.

6. When you choose "Import new profile" you'll be prompted to name it, it'll be initially named after the profile it was exported from. Clicking "Update existing profile" it'll ask you to choose a profile.

And that is about it. The exports will fetch from the Thunderstore website for the mods, then directly copy what's in your `BepInEx/config` folder, be careful with that.
#
## Config Editor
I said I'll show you how to configure the console, so let's do that and learn how the config editor works.

After launching the game once with installed mods, they will automatically generate their CFG files (if any) into `BepInEx\config`, you can see the file paths in the config editor. R2MM will search in `BepInEx/config` for valid files, such as `.CFG` `.TXT`, `.JSON`, doing about the same in `BepInEx/plugins` but with several exceptions.

Clicking on one of the files, such as `BepInEx\config\BepInEx.cfg`, will give you three options: 
- `Edit Config` (Opens the file in the manager)
- `Open File` (Opens the file with your preferred application for that file type)
- `Delete`

Using "Edit Config" you can begin to edit `BepInEx.cfg`, you'll be given a list of sections at the left. Clicking on `Logging.Console` you'll be greeted by two options to hide the BepInEx console from earlier, and prevent closing it by accident, don't worry, your log will still be written! Do not mess with anything else besides these two unless you know what you're doing or instructed.
#
## Profile Folders
Like most applications, R2MM installs things into your AppData folder which includes your profiles and mods. We can go here to have a look at our BepInEx folders and files, here's two reliable methods to get here
- Through R2MM: `Settings` -> `Browse profile folder` -> Open the `BepInEx` folder.
- Through Run: Windows+R -> `..\AppData\Roaming\r2modmanPlus-local\ATLYSS\profiles\Default\BepInEx`. (Change "Default" if you're using a different profile name)

Once here, you can find `LogOutput.LOG` directly, `config` where your CFG files can be easily found, and `plugins` where R2MM installs all your mods. Opening that folder you'll see a lot of folders that use the `AUTHOR-NAME` format, opening one of them you'll probably see `icon.png` `manifest.json`, `README.md`, and sometimes `CHANGELOG.md`, these are metadata files used to upload to Thunderstore, and they're not of our concern unless you want something from them.

The files you'll see in these folders are likely to be different than how they're actually packaged. Mod packages come in `AUTHOR-MOD-VERSION` zips that are grabbed from Thunderstore and get extracted by R2MM, first downloading the extracted content into your cache (`..\AppData\Roaming\r2modmanPlus-local\ATLYSS\cache`), then installing them into the plugins folder, where it'll empty any folders it finds and drop them into the root of the folder.\
The last reason is why packages require `plugins` and `config` "override folders" to stop R2MM from destroying the whole folder and instead only delete the override folders. You can see the original packaging of the mods in your cache folder, where they're stored in version-named subfolders without having to manually download them from Thunderstore's website.

You don't need to worry about any of this as a user, but I brought it up in case you intended to mess with this, as some mods are folder sensitive, with exceptions like most code (.DLL) mods. For more information, read: [**Structuring your Thunderstore package**](https://github.com/ebkr/r2modmanPlus/wiki/Structuring-your-Thunderstore-package)
#
## Import Local Mod
"Import local mod" in summary allows you to install mods offline, assuming you have already have them downloaded. The structure from earlier still applies which is why I bothered to explain it, you will want a zip folder of the mod, you can get these by going on the Thunderstore page for it and clicking "Manual Download", do note that the `AUTHOR-MOD-VERSION` format of the zip file is what the mod manager will use for the import if there isn't valid `manifest.json` data.

1. After entering a profile, you can either click on the bottom left where it says profile or go into settings and search up "Import", could also easily find it in the "Profile" category.
2. Click `Select File` then select the zip folder of the mod you want to import.
3. Once successful, you'll be prompted with a UI of the data of the manifest.json (if present); Mod name, Author, Description, Version, etc. Whether or not its important varies, but you can just click "Import local mod" for now.

And congrats, we've installed a mod locally. If we didn't fill out any of the metadata, it'll just be "Unknown" for the author, the zip folder's name, and version "0.0.0" with no valid logo...\
If you went back to browse the folder, you can find it like any other mod using the `AUTHOR-MOD` format. Locally imported mods will be given a `mm_v2_manifest` file in the folder which acts as an easy indicator of how it was installed, it'll also have generated a mostly blank manifest.json if it was absent. The important thing here to note is if you imported a mod with the same author and mod name as an existing mod, and that mod updates to have a higher version than yours, then you will still be prompted to update! You can locally import mods by downloading them from Thunderstore to skip waiting a couple hours for mod managers to fetch them if you're impatient.