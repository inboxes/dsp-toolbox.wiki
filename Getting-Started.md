# Getting Started

## Install

1. Download `DSPToolbox-<version>-win64.zip` from the [latest release](https://github.com/inboxes/dsp-toolbox/releases/latest).
2. Unzip it anywhere. Keep the files together, because the app needs its `modules` folder and DLLs beside it.
3. Run `DSPToolbox.exe`.

You need Windows 10 22H2 or 11 (64-bit). If SmartScreen says "Windows protected your PC", the app is unsigned rather than known to be unsafe. Choose **More info**, then **Run anyway**. To check your download first, compare it with the release's `SHA256SUMS-<version>.txt`.

Keep the app in a folder you can write to, such as one in your user folder, because modules you install go in its `modules` folder. To remove the app and its modules, delete its folder. Your settings, sessions and logs are in `%LOCALAPPDATA%\DSPToolbox`, so delete that folder as well if you don't want to keep them.

## The window

| Panel | What it does |
|---|---|
| **Module Browser** | Lists installed modules. **Add** puts one in your session. |
| **Chain** | Shows what's running. Processors run from top to bottom, and you can drag a row to reorder it. Analyzers listen to the audio and are listed below. |
| **Transport** | Chooses File or Mic, and controls playback, looping and the master level. |
| **Log** | Shows messages from the app. |

Each module opens in its own panel. Drag a panel's title to move it, or right-click inside it to undock it or reset the layout.

## Your first session

Any WAV, FLAC or MP3 file works, such as a song or a voice recording.

1. Choose **File > Open Audio File** and pick your file. The Transport panel shows its waveform.
2. In the Module Browser, press **Add** next to **Spectrogram**. A new panel opens.
3. Press play in the Transport panel. The spectrogram scrolls as the sound plays, with low notes at the bottom and high notes at the top.
4. Press **Add** next to **Level / Loudness Meter** to see how loud it is.
5. Choose **File > Save** to keep the session. Opening it later brings back the file, the modules and their settings.

## Add more modules

The app comes with Spectrogram, Level / Loudness Meter and Gain. Larger modules are separate downloads, such as the [3D Spatializer](3D-Spatializer), which moves sounds around your head. See [Installing Modules](Installing-Modules).

## Use your microphone

In the Transport panel, choose **Mic**. If you're using speakers, turn the volume down first, because the sound from them can feed back into the mic. Headphones avoid this.

## Change a parameter

Each module has a **Parameters** section. Double-click or Ctrl+click a control to reset it, and right-click it to type a value. **Ctrl+Z** and **Ctrl+Y** undo and redo your changes.
