This guide generally applies to Homebrewery packs, but still has other case uses outside of Homebrewery or modding in general, such as `icon.png` for Thunderstore packages. We'll be using [**GIMP**](https://www.gimp.org/downloads/), but the most important one (resolution) can be done in most image editing programs. I'll be using a 7.1MB 4096X4096 PNG to show results.

High resolution textures or icons will obviously increase file size and take more disk storage, while also increasing RAM usage. But past a certain point the bottleneck becomes more about file count than file size, try to optimise both with this guide and through removing either unnecessary files and alts.
## Resizing
This applies to any image program but I'll explain it in GIMP, main thing to note is bilinear VS nearest neighbour as scaling techniques. Basically use bilinear for most things (blurry), and nearest neighbour for pixel art. ATLYSS calls them "Smooth" and "Crunchy" but we're dealing with the image itself.
1. Drop the image(s) you want to optimise into GIMP.
2. To the top left, hover over "Image", click "Scale Image...", and choose the resolution you would like.
3. Use "Linear" for bilinear and "None" for nearest neighbour. I'll scale mine with linear to 256X256.

Done, my image is obviously smaller and lower quality but still looks good. 7.1MB -> 80.4KB.\
Ideally you should use 32X32 for item icons, 64X64-128X128 for textures to fit the game's art style, and you'll need 256X256 for Thunderstore packages. Going past that will make the texture cleaner but not match the environment, at most you should go for 256X256-516X516. 4-Digit resolutions are unjustifiable and should be rescaled.

For item icons, the UI will rescale them to 32X32 but when you drop them or use "Showcase", they'll retain their resolution. Unless you want to do something cool with that, you should keep them 32X32!
#
## Removing Unnecessary Data
1. Drop the image(s) you want to optimise into GIMP.
2. To the top left, hover over "File", click "Export As...", and choose how you want to export it.
3. Turn off all the boxes you get, use "Save Defaults" if you would like.
4. Don't mess with anything else unless you know what it is, and then export!

And done, we did the most basic form of it. My PNG from earlier went from 7.1MB to 4.88MB while looking the exact same!\
Note: Overwrite, which is above "Export As..." uses the same settings you have set!
#
## More Image Data
These can be found in "Image" and "Layer", they're extras you can mess with as well for optimisation.
- **Image**
  - `Precision`: Should never be anything more than "8 bit integer".
  - `Mode`: If you want to be fancy, you can change the mode from RGB to Indexed and have GIMP generate an optimal palette with 2-256 colours. Be careful with this as it can affect image quality by reducing colours.
- `Layer` -> `Transparency:` If the texture does not (or should not) feature any translucency or transparent areas, you can use "Remove Alpha Channel".

Combining these together on my 7.1MB image:
- 4096X4096 with RGB mode: 4.47MB
- 4096X4096 with everything: 1.18MB
- 256X256 with RGB: 72.8KB
- 256X256 with everything: 25.8KB