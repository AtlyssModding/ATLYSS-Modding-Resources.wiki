This is for downgrading [ATLYSS from Steam](https://store.steampowered.com/app/2768430/ATLYSS/) requiring you own the game, although it lacks Digital Rights Management (DRM). For a public archive of the pre-Steam versions and Kiseff (KisSoft)'s other games check out Yuka Tanga's uploads on [**Google Drive**](https://drive.google.com/drive/folders/1C0mClCrH7XW8qYI0FLEjPfjm0leqlssU) & [**Mega**](https://mega.nz/folder/kxEUHZRR#Gbi6ZKdfh_qzKX4Ey5nrhw).

The information was gathered through [SteamDB](https://steamdb.info/app/2768430/) -> [Depots](https://steamdb.info/app/2768430/depots/) -> [2768431](https://steamdb.info/depot/2768431/) -> [Manifests](https://steamdb.info/depot/2768431/manifests/). But you can skip this because you need to login with an unlocked Steam account (spent $5) to see the full list of ManifestIDs, which Mellodonix generously provided. Special thanks to Mello for the IDs and Saito for the method!
# Steam Console
We need to access the hidden Steam Console to download these. There's temporary & permanent methods:
- **Temporary:** Paste `steam://open/console` into Windows Run (Win + R) or browser address bar then press enter.
- **Permanent:**
1. Close then search for "Steam" and click "Open file location".
2. Right-click it and open "Properties"
3. Add ` -console` in the "Target" field. (E.G. `"C:\Program Files (x86)\Steam\Steam.exe" -console`)
4. Reopen, there should be a fifth tab named "Console" now.

![Console](../raw/main/Wiki%20Dump/Downgrading/01.png)\
There is numerous commands but the one we're using is **download_depot**: `download_depot [AppID] [DepotID] [ManifestID]`.
- **AppID** is the application identifier found in the page URL: `https://store.steampowered.com/app/**2768430**/ATLYSS/`.
- **DepotID** is the build identifier. Using SteamDB it's `2768431`.
- **ManifestID** is a sub-identifier of game builds. There's a complete list of them at the bottom.

For example here's what downloading the Steam release version (1.0.0B) looks like:
```
] download_depot 2768430 2768431 5349073531212103530
Downloading depot 2768431 (235 files, 122 MB) ... 
Depot download complete : "C:\Program Files (x86)\Steam\steamapps\content\app_2768430\depot_2768431" (manifest 5349073531212103530) 
```
There isn't any progress bars so wait until it's completed then go to the folder path and move it somewhere else, since downloading another depot overwrites the previous one.

You won't need Steam to launch the game unless you want multiplayer (No-DRM):
1. Click on "Games" in the top left
2. "Add a Non-Steam Game to My Library"
3. "Browse..." then find the folder and select `ATLYSS.exe`.

Congrats, Steam's P2P Networking should now work and you can join multiplayer on that version!\
![Non-Steam Game](../raw/main/Wiki%20Dump/Downgrading/02.png)\
<sup>Screenshot was edited for privacy reasons.</sup>
# Steam Depots
## January 2026
<details><summary><b>[4]</b></summary>

- `8793353090490843916` **[12026.a3 (Ghost)]**
- `7676972834816993900` **[12026.a3]**
- `8011520243057161611` **[12026.a2]**
- `4702605540463462057` **[12026.a1]**

</details>

## November 2025
<details><summary><b>[10]</b></summary>

- `158870484151717142`  **[112025.a4 (Ghost #2)]**
- `2776417803218085464` **[112025.a4 (Ghost #1)]**
- `8417874043952812196` **[112025.a4]**
- `543085774631439192`  **[112025.a3 (Ghost)]**
- `2702286317660129800` **[112025.a3]**
- `1538685087757328605` **[112025.a2]**
- `2833097565086977674` **[112025.a1 (Ghost #2)]**
- `5700403119271210021` **[112025.a1 (Ghost #2)]**
- `9159491107469382774` **[112025.a1 (Ghost #1)]**
- `5667522415354586137` **[112025.a1]**
</details>

## October 2025
<details><summary><b>[8]</b></summary>

- `7031762938407282628` **[102025.a5 (Ghost)]**
- `5579224321841071127` **[102025.a5]**
- `9155724052173069140` **[102025.a4]**
- `5879266600995834035` **[102025.a3]**
- `402024834059749718`  **[102025.a2 (Ghost)]**
- `5766947176110890905` **[102025.a2]**
- `1384632961654052102` **[102025.a1 (Ghost)]**
- `4555315827071529636` **[102025.a1]**
</details>

## August 2025
<details><summary><b>[5]</b></summary>

- `733523424182581588`  **[82025.a2]**
- `7005921075017565566` **[82025.a1 (Ghost #3)]**
- `3913327898274068443` **[82025.a1 (Ghost #2)]**
- `3788351069754737347` **[82025.a1 (Ghost #1)]**
- `105756504902761634`  **[82025.a1]**
</details>

## July 2025
<details><summary><b>[10]</b></summary>

- `1978581735112382589` **[72025.a8 (Ghost #3)]**
- `7443641791473098240` **[72025.a8 (Ghost #2)]**
- `5959336480253602618` **[72025.a8 (Ghost #1)]**
- `3369915024094742114` **[72025.a8]**
- `5107980885018770271` **[72025.a7]**
- `8174607173244282981` **[72025.a6 (Ghost)]**
- `4535317386195186985` **[72025.a6]**
- `9066084235235498008` **[72025.a5]**
- `4765729602018039997` **[72025.a4]**
- `1209555178241254436` **[72025.a3]**
</details>

## December 2024
<details><summary><b>[10]</b></summary>

- `5383564228950874292` **[Beta 1.6.2b]**
- `648232293159149815`  **[Beta 1.6.2a]**
- `8867448535512316124` **[Beta 1.6.0c]**
- `675454897029148140`  **[Beta 1.6.0b]**
- `7580826124301963005` **[Beta 1.6.0a]**
- `6396467756222567553` **[Beta 1.5.8a (Ghost #2)]**
- `4496582090266682612` **[Beta 1.5.8a (Ghost #1)]**
- `2433498225691207064` **[Beta 1.5.8a]**
- `1318393248757794529` **[Beta 1.5.5a (Ghost)]**
- `7532791085048846911` **[Beta 1.5.5a]**
</details>

## November 2024
<details><summary><b>[7]</b></summary>

- `2969055456272592239` **[Beta 1.5.0c]**
- `4566832034611958079` **[Beta 1.5.0b]**
- `1983988695294690586` **[Beta 1.5.0a (Ghost #1)]**
- `4964869231680679745` **[Beta 1.5.0a (Ghost #2)]**
- `1555277475787871096` **[Beta 1.5.0a (Ghost #1)]**
- `1978440775857523432` **[Beta 1.5.0a]**
- `5349073531212103530` **[Beta 1.0.0b]**
</details>