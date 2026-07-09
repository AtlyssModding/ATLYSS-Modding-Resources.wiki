We're going to be using [**GIMP**](https://www.gimp.org/downloads/) for optimising 2D assets like textures and icons, such as `icon.png` for Thunderstore packages. But the most important aspect (resolution) can be done in most image editing programs. I'll be using a 7.1MB 4096X4096 PNG to showcase results.

High-resolution textures or icons will obviously increase file size and take more disk storage, while also increasing memory (RAM) usage. But past a certain point the bottleneck can become more about file/folder counts than file size, try to optimise both with this guide and through removing unnecessary either files or alts.
#
## Resizing
Most image programs should have a rescaling option but I'll explain it for GIMP, main thing to note is Bilinear VS Nearest Neighbour as scaling techniques. Basically use Bilinear for most things (blurry) and Nearest Neighbour for pixel art. ATLYSS calls them "Smooth" and "Crunch" respectively but wew're dealing with the image itself.
1  Drop the image(s) you want to optimise into GIMP.
2. In the top left hover over "Image" then click "Scale Image",, choose the resolution you want.
3. Use "Linear" for Bilinear and "None" for Nearest Neighbour. I'll scale mine with linear to 256X256.

Complete! My image is obviously smaller and lower quality but still looks decent. 7.1MB -> 95.3KB (-98.7%).\
Ideally you should be using 32X32 for sprites, 64X64-128X128 for textures to fit the game's art style, anad you'll need 256X256 for thunderstore packages. Going past that makes textures cleaner but not matach the environment, at most you should go for 256X256-516X516. 4-Digital are unjustifiable and should be rescaled.

Item icons are automatically rescaled to 32X32 the UI, but in the 3D landscape they'll retain their resolution. Unless you intend to do something cool with this, you should keep them 32X32!\
![Rescaling](../raw/main/Wiki%20Dump/Opt_2D/01.png)
#
## Removing Unnecessary Data
1. Drop the image(s) you want to optimise into GIMP.
2. In the top left hover over "File" then click "Export as...", choose how you want to export.
3. Turn off all boxes then and optionally use "Save Defaults".
4. Don't mess with anything else unless you know what it is, and then export!

Complete! We did the most basic optimisation method here.\
Note: "Overwrite" (above "Export as...") reuses the settings you have set.\
![Exporting](../raw/main/Wiki%20Dump/Opt_2D/02.png)
#
## More Image Data
These can be found in the **Image** & **Layer** dropdown lists. They're extras you can mess with for further optimisation.

- `Image -> Precision` should never be anything more than "8 bit integer".
- `Image -> Mode` by changing from RGB to Indexed GIMP will generate an optimal palette with 2-256 colours.
  - Note: This can still optimise low-palette images but may affect image quality by reducing colours on high-palette ones!
- `Layer -> Transparency -> Remove Alpha Channel` for when the image doesn't (or shouldn't) feature any translucency or transparent areas

![Dropdowns](../raw/main/Wiki%20Dump/Opt_2D/03.png)\
![Options](../raw/main/Wiki%20Dump/Opt_2D/04.png)
#
### Results
Here is what the methods did to my 7.1MB and 95.3KB images.
```
- [Exporting]
  - 4096: 4.88MB (-31.3%)
  - 256 : 80.4KB (-15.7%)
- [Indexed (256)]
  - 4096: 1.18MB (-83.4%)
  - 256 : 25.9KB (-73.7%)
- [Remove Alpha Channel]
  - 4094: 4.47MB (-37.1%)
  - 256 : 72.9KB (-23.5%)
```
<sup>Exporting was combined with the other two.</sup>