# 3D Spatializer

The Spatializer places up to 8 sound sources around you and renders them for **headphones**, using Steam Audio. It won't give the same effect on speakers.

## Install it

The Spatializer is a separate download, because its audio engine and head measurements take about 90 MB unpacked, while the app itself is a 4 MB download.

1. On the [Releases page](https://github.com/inboxes/dsp-toolbox/releases?q=spatializer), download `org.dsptb.spatializer-<version>.zip`. Don't unzip it.
2. In the app, choose **Modules > Install from .zip...** and pick the zip.
3. Press **Add** next to **3D Spatializer** in the Module Browser.

## Try it

1. Open an audio file and press play.
2. Put on headphones and drag the numbered dot around the head in the top view.

## Place a source

- **Top view:** drag a dot to move it. Hold Shift while dragging to change its height.
- **Side view:** drag a dot to change its height and its front or back position.
- **Mouse wheel over a dot:** changes its distance.

Distances on the views are logarithmic, which gives you finer control close to your head. The red line marks how far you can place a source. Some HRTF sets also limit the height range, and the views show this.

## Choose a range

| Range | Reach | Good for |
|---|---|---|
| **Near** | Up to 2 m | Very close sounds, such as ASMR |
| **Mid** | Up to 10 m | Sounds in a room |
| **Far** | Up to 50 m | Large or distant sounds |

The range also sets how the sound gets quieter with distance and how much high frequency the air removes.

## Choose how a source moves

- **Static:** stays where you put it.
- **Orbit:** circles the listener or follows a figure-8.
- **Path:** follows keyframes. Each has a travel time and a hold time. Paths can play once, loop or go back and forth.

A path can follow the transport, so it stays in time with the file, or run on its own clock.

## HRTF sets

An HRTF set is a measurement of how sound reaches the two ears. **Automatic for the range** is the default: it uses SADIE II for Mid and Far, and KEMAR near-field data for Near. You can also choose a specific set or add your own. See [HRTF Sets](HRTF-Sets).

## Main parameters

| Parameter | What it does |
|---|---|
| **Distance attenuation** | Makes distant sources quieter. |
| **Air absorption** | Makes distant sources darker. |
| **HRTF interpolation** | **Bilinear** blends between measured directions. **Nearest** uses the closest one. |
| **Close-range ear difference** | Makes very close sources stronger in the near ear. It only applies to the built-in and SADIE sets, which weren't measured up close. |

## If it doesn't sound right

Everyone's ears are different, so a set measured on someone else may not sound outside your head. Try another set and compare with the same headphones, volume and range. See the tips in [HRTF Sets](HRTF-Sets).
