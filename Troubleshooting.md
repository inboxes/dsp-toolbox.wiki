# Troubleshooting

The log is at `%LOCALAPPDATA%\DSPToolbox\logs\dsptb.log`, and the **Log** panel shows the same messages.

| Problem | What to try |
|---|---|
| SmartScreen says "Windows protected your PC" | The app is unsigned. Choose **More info**, then **Run anyway**. You can check the download against `SHA256SUMS-<version>.txt`. |
| No sound | Check **Audio > Settings**, the output device and the master level in the Transport panel. Check that the transport is playing and that any muted module is on. |
| Clicks or dropouts | Use a larger buffer in **Audio > Settings**. Watch the underrun count in the status bar. Remove modules to find one that uses a lot of CPU. |
| Other apps go silent | WASAPI exclusive takes over the device. Switch to WASAPI shared. |
| Exclusive mode won't open | Another app may have the device, or the device may not support that format. Try another sample rate, or close the other app. |
| No ASIO drivers listed | Install your interface's driver, or [FlexASIO](https://github.com/dechamps/FlexASIO/releases), then press **Refresh devices**. |
| The buffer size differs from what I chose | An ASIO driver can choose its own. Change it in **Driver control panel**. |
| A module shows "Faulted" | It crashed, and the app turned it off to keep running. Restart to try it again, and report the problem to its author. |
| A module shows "Incompatible ABI" | It was built for a different version of the module interface. Get a matching version. |
| Install from .zip refuses a zip | The message gives the reason. See [Installing Modules](Installing-Modules). |
| An updated module hasn't changed | Restart the app. |
| A session opens with greyed-out modules | The module isn't installed. Install it, and its settings come back. |
| The 3D Spatializer isn't in the Module Browser | It's a separate download. See [3D Spatializer](3D-Spatializer). |
| The Spatializer doesn't sound 3D | Use headphones, and try another HRTF set. See [HRTF Sets](HRTF-Sets). |
| A custom HRTF set doesn't appear | It must end in `.sofa` and be in the folder shown under the HRTF list. Wait a few seconds. |
| The window layout is wrong | Right-click inside a panel and choose **Reset Layout**. |
| The app won't start | Check the log. To rule out your settings, set the `DSPTB_DATA_DIR` environment variable to an empty folder and start the app again. |

## Report a bug

Open an issue with your app version, Windows version, audio setup, the steps to reproduce it and, if you can, the log. Check the log for anything private first, because it contains file paths.

![ASIO Compatible](https://raw.githubusercontent.com/inboxes/dsp-toolbox/main/docs/images/asio-compatible.png)

ASIO is a registered trademark of Steinberg Media Technologies GmbH.
