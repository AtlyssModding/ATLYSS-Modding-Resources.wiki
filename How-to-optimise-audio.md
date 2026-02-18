Generally speaking, 96kbps OGG sounds as good as 128kbps MP3. [Here's a study demonstrating this.](https://listening-test.coresv.net/results.htm)\
Ideally use Mono (only one audio channel) when making SFXs for Homebrewery. The majority of sound effects are played in the 3D space around the camera so Stereo channels do not matter, they just waste file space, HB does not have any audio events that play from the speakers directly (Like background music would). If you're preparing files for use with ModAudio, keep this in mind too, since if you're replacing music or UI sounds you can keep it Stereo, but otherwise it's more efficient to make it Mono.

It is also worth noting that we're aiming to optimise file size here. RAM usage from non-streamed audio is dependent only on the sample rate and channel count, since the whole file is loaded into memory uncompressed in that case.

---
### FFMPEG
Before we start, you'll want to get FFMPEG first: https://www.gyan.dev/ffmpeg/builds/ffmpeg-release-essentials.7z \
Extract the zip and put the "bin" folder somewhere permanent, since we'll be using the path to it for the Environment Variables. We're only really using ``ffmpeg.exe``, I don't think you strictly need to keep any of the other files, which are for other usecases and file conversion templates. Just make sure you can get the file path for ``ffmpeg.exe`` itself.

---
### Batch Scripts
You'll need these batch script files, you can either paste them into a text editor and save them as .bat or download this: [Batch Scripts.zip](https://github.com/user-attachments/files/24394061/Batch.Scripts.zip)

**Mono**
```bat
@echo off
echo on
for %%a in (%*) do ffmpeg -i %%a -vn -map_metadata -1 -acodec libvorbis -b:a 96k -ac 1 "%%~na.ogg"
pause
```

**Stereo**
```bat
@echo off
echo on
for %%a in (%*) do ffmpeg -i %%a -vn -map_metadata -1 -acodec libvorbis -b:a 96k -ac 2 "%%~na.ogg"
pause
```

---
### Setup
Open "System Properties" by using Run (or Windows+R) -> ``sysdm.cpl``\
Click "Advanced" and then "Environment Variables" at the bottom right. There should be a listing called "Path" in both boxes.

When a path to a program is added to this variable, it acts as a CMD shortcut to it, allowing you to use the exe from anywhere (which is important since CMD always has an active directory of somewhere, and anything you try to do is relative to that).

So with the Path variable selected, click "Edit...", in the popup window click "New" and then paste into it the path to the folder that you put FFMPEG into, in my case the folder my ``ffmpeg.exe`` is inside is just called ``ffmpeg`` and it's in my Documents folder - So the path is just ``C:\Users\Catman\Documents\ffmpeg``\
Putting it in User Variables should be fine enough.

### Optimising the Audio
Once you're done with setup, you should then be able to drag and drop audio files onto the .bat files wherever you've got them, and they will do the job and put the converted files right next to the originals. Where you put the bat scripts doesn't matter like FFMPEG, but I'll suggest putting all of these together in a folder to keep yourself organised.

What the FFMPEG command is actually doing:
- Stripping the metadata from the file, we don't need any of that track info since we're just using the audio data.
- If using the Mono batch file: Downmixing all audio channels into a single mono channel, so left and right stereo channels will be mixed together into one.
- If using the Stereo batch file: Downmixing channels above Left and Right into conventional 2 channel Stereo, or maintaining the existing Stereo channels. If the file is Mono, it will convert it into Stereo by duplicating the single channel to the Left and Right channels, this is probably not very good when done this way and you shouldn't likely need to be doing that anyway.
- Encoding the file as Vorbis OGG at 96Kbps VBR. You could also use Opus OGG ("libopus") but I don't think it would make much difference on the file size ultimately.

#
## Axiom
I have recently been using [**Axiom UI**](https://axiomui.github.io/) which is pretty similar to all of this, but with a fancier UI. While easier it does take a bit more effort to set up and use than the earlier method. This is for advanced users who want to get fancier, I personally used it for downmixing my things to Mono after running into issues with the scripts. I also suggest looking into [Audacity](https://www.audacityteam.org/download/) for editing and as a bonus, [MP3Tag](https://www.mp3tag.de/en/download.html) as a dedicated tool for removing metadata.

1. Download Axiom from their Github: https://github.com/MattMcManis/Axiom/releases/tag/v1.9.6.1-alpha. If you didn't install FFMPEG earlier, you can get it in their release.
2. Extract the zip you got and run `axiom.exe`, you may read the other files they provided such as instructions, or make a shortcut to this as you might use it frequently.
3. Once you have it open, you may be a little overwhelmed, but we'll focus just on the top and right side of the screen. In the "Format" section change the "Container" to OGG and move on to the "Audio section", here we will want to change the following:
- Audio Codec: Vorbis
- Channel: Either Stereo or Mono, or just leave it on "Copy"
- Quality: Custom -> 96
- Sample Rate: 44.1K
4. Click on "Input" in the top left and choose the file you want to convert, if you want to do batch conversions, you can need to enable "Batch" in the bottom right and then select the folder of your choice.
5. Repeat for "Output", more necessary for Batch. I suggest making a "Input" and "Output" folder somewhere on your PC and making a backup of your audios first.
6. Convert. If everything went well, you should now have a Vorbis OGG file with 96kbps and 44.1K sample rate with either 1 or 2 audio channels.

As a last tip, you can use the presets feature to skip doing all of this every time.