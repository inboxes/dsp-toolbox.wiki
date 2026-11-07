# Audio Setup

Open **Audio > Settings**. Make your changes, then press **Apply**. **Revert** returns to the settings in use.

## Backends

| Backend | Latency | Sharing | Use it when |
|---|---|---|---|
| **WASAPI shared** | Higher | Other apps keep playing | You want it to just work. This is the default. |
| **WASAPI exclusive** | Low | The app takes over the device, so other apps can't play on it | You want low latency without extra drivers. |
| **ASIO®** | Low, set by the driver | Depends on the driver | Your audio interface has an ASIO driver. |

![ASIO Compatible](https://raw.githubusercontent.com/inboxes/dsp-toolbox/main/docs/images/asio-compatible.png)

## Sample rate and buffer size

- **Sample rate:** in shared mode, the app uses the device's mix rate, which you set in the Windows sound settings. The other backends can choose it.
- **Buffer size:** smaller buffers lower the delay but need more CPU. Start with 256 frames. If you hear clicks or the underrun count rises in the status bar, use a larger buffer.

The window shows the delay through the app. The status bar shows the DSP load and the underrun count.

## ASIO

Choose **ASIO** as the backend, pick your driver, and press **Apply**. One driver handles both input and output, and the app uses its first two channels of each.

- **Driver control panel** opens your driver's own settings. With ASIO, the driver may set the buffer size, and the window tells you if it differs from what you asked for.
- If you have no ASIO driver, [FlexASIO](https://github.com/dechamps/FlexASIO/releases) is a free driver that runs on top of Windows audio. It's a separate project with its own licence.

ASIO is a registered trademark of Steinberg Media Technologies GmbH.

## Silence everything

If something goes wrong with the sound, press **Esc** or choose **Audio > Mute output**.
