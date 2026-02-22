We will be using [**r2modman**]() for this guide, as it runs into the least issues while maintaining a very high quality manager. There are technically [3 mod managers](https://github.com/AtlyssModding/ATLYSS-Modding-Resources/wiki/Links#mod-managers) but I won't provide assistance for those on this guide.
#
1. Download r2modman from Thunderstore or get the latest release from their Github, should be `r2modman-Setup-3.VERSION.exe`.
- [**Thunderstore page**](https://thunderstore.io/c/atlyss/p/ebkr/r2modman/) (Click "Manual Download" to get the zip file)
- [**Github releases**](https://github.com/ebkr/r2modmanPlus/releases)

You will need at least V3.1.55 if you are somehow unable to get latest. Linux users you will also want to get/use the AppImage release.\
More installing information: https://github.com/ebkr/r2modmanPlus?tab=readme-ov-file#installing

2. Once it's done downloading, run `r2modman-Setup-3.VERSION.exe` to start the installer. You don't need to extract the zip if you got it from Thunderstore.

3. After the install is done, open it up (or it automatically did). You will be greeted by the "Game Selection" screen, search or look for ATLYSS and hover over it to select it, "Set as default" means the mod manager will automatically open up with the game of choice, probably use that.

4. You should finally be at "Profile Selection". Mod managers allow you to create multiple profiles so you can install and manage your modlists as you wish. All profiles come with a "Default" profile, so just click on "Select Profile" and we can begin the modding.

5. This is where the mod manager will list and install the mods you have, to the left is all the buttons we can and will be using:
- `Start modded` (Run with the profile's mods by letting BepInEx load)
- `Start vanilla` (Run the game like you would through Steam)
- `Installed` (Your modlist, where we currently are)
- `Online` (The mods that are published on [Thunderstore's website](https://thunderstore.io/c/atlyss/). Do note mod managers refresh the list every couple hours)
- `Config editor` (Built-in editor for configuring mods)
- `Settings` (The manager's settings, very important for some things so we will return to it later)
- `Help` (Help for the manager, won't explain them here so give it a read!)

At the bottom left will be the profile's name, probably `Default` with a tiny "Profile", there is more buttons here!
- `Change profile` (Exit the current profile)
- `Export profile as a file` (Export your profile's mods and configuration files into a R2Z file to share)
- `Export profile as a code` (Export your profile's mods and configuration files into a code to share)
- `Import local mod` (Will explain this better later, practically install mods offline)

6. Clicking on the "Online" tab is where you'll be able to find and install mods. Click on the listing of the mod you would like to install, like `BepInExPack`, and it'll open a side-popup. Here you'll see a bunch of info, like "README", "CHANGELOG", and the mod's dependencies, the manager will automatically install the dependencies. Click on "Download", where you'll prompted to select a version, unless you have a specific reason, simply install the latest version!
- If you want to see NSFW mods, click on "Filter" in the top right and tick `Allow NSFW (potentially explicit) mods` on. NSFW mods get a indicator logo.
- "View online" sends you to the Thunderstore page of the mod.

7. Back to the "Installed" tab, you will see the mod you downloaded and its dependencies (if any). Now you can click Start modded, and launch the game!

Just before the game launches, a CMD window will appear named `BepInEx 5.VERSION - ATLYSS`, this is the BepInEx console log output window. Do not close it accidentally, it is attached to the game and will force close the game when it is closed! Exceptions, errors and warnings will be logged in here to notify when things have gone wrong, or just a lot of spam from mods doing their job. I'll show you how to configure the console later.

The contents of this output is all saved to a file called LogOutput.LOG, and if you have a problem with the game and/or mods, you will likely be asked to send it. You can go to the mod manager's settings and either search up "Copy log file contents to clipboard", or click on the Debugging tab and find it. For better explanations: [**Troubleshooting Standard**](https://github.com/AtlyssModding/ATLYSS-Modding-Resources/wiki/Troubleshooting-Standard).

Posting it on a Discord server with a log muncher bot like Pawsy or WrenchMan will get the log file automatically parsed and checked for any warnings or errors for quickly determining issues. Currently both of these only exist in ATLYSS 1 server each, but you can find and use WrenchMan in [**Atlyss Modding Central**](https://discord.gg/hQceRJ7pEW), which was designed specifically for ATLYSS.