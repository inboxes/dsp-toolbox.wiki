# Spectrogram and Level Meter

Both are analyzers: they listen to the audio without changing it. Each one can listen **PRE** (before the processors) or **POST** (after them).

## Spectrogram

Time runs from right to left, frequency runs up, and colour shows level. Hover over it to read the frequency, nearest note, time and level. The white line shows the current spectrum.

| Parameter | Choices | Default | Notes |
|---|---|---|---|
| FFT size | 512 to 8192 | 4096 | Larger shows frequency more finely and time less finely. |
| Overlap | 50%, 75%, 87.5% | 75% | Higher gives smoother movement and uses more CPU. |
| Window | Hann, Blackman-Harris | Hann | |
| Channel | Mid, Left, Right, Side | Mid | |
| Frequency axis | Linear, Log, Mel | Log | |
| Colormap | Magma, Viridis, Inferno, Grey | Magma | |
| Freeze | On or off | Off | Stops the display so you can inspect it. |
| Note grid (Log axis) | On or off | Off | Draws a faint line on every semitone and labels each C, when the frequency axis is Log. |

A dark red tick at the top means the analyzer missed some audio, usually because the CPU was too busy.

## Level / Loudness Meter

The bars show peak and RMS levels for each channel, with a lamp that lights on clipping.

| Reading | Meaning |
|---|---|
| **Momentary** | Loudness over the last 0.4 seconds |
| **Short-term** | Loudness over the last 3 seconds, also shown in the history plot |
| **Integrated** | Loudness since the last reset, ignoring quiet passages |
| **Range** | How much the loudness varies, in LU |
| **True peak max** | Highest estimated peak between samples |
| **Sample peak max** | Highest sample value |

These follow EBU R128 and ITU-R BS.1770. Set **Target** to draw a reference line on the plot. **Reset** clears the integrated loudness, range, maximums and clip lamps.
