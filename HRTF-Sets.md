# Installing extra HRTF sets

An **HRTF set** is a measurement of how sound reaches your two ears from every direction. The 3D Spatializer uses one to place sounds around your head. Everyone's ears are different, so a set measured on someone else may sound more or less "outside your head" for you. Trying a few sets is the best way to find a good one.

## What comes with the 3D Spatializer

These sets are bundled because their licences allow it:

| Set | Used for | Source | Licence |
|---|---|---|---|
| Steam Audio built-in | Fallback, and selectable in the list | Valve | Steam Audio is Apache-2.0; see the note below |
| `near-kemar-20cm`, `near-kemar-50cm` | Near range (very close sounds) | KEMAR near-field set (Li et al.) | CC BY 4.0 |
| `mid-sadie-d1` | Mid and Far ranges | SADIE II, subject D1 (University of York) | Apache-2.0 |

By default, **Auto** uses SADIE for Mid and Far and KEMAR for Near.

**Note on the built-in set.** Steam Audio's third-party notices list the CIPIC HRTF Database (Copyright (c) 2001 The Regents of the University of California). Those terms allow use for any purpose if the copyright notice is kept, and ask commercial products to send CIPIC a written acknowledgment. We haven't established whether the built-in set derives from CIPIC, so its data may carry these terms as well as Apache-2.0.

Full attribution is in `HRTF-SETS.md` and `SteamAudio-THIRDPARTY.md`, which are in the module's folder.

## Sets you can download yourself

We **don't bundle** these sets, because their licences add conditions that the project does not take on in its downloads: share-alike (CC BY-SA 4.0 is one-way compatible with GPLv3, but each set's licence still has to be checked), non-commercial only, or no clear licence. You are free to download them for your own use. Read and follow each dataset's licence.

| Dataset | Why it isn't bundled | Where to get it | What to pick |
|---|---|---|---|
| **ARI HRTF database** (Acoustics Research Institute, Austria): 250+ listeners, elevation −30° to +80° | CC BY-SA 3.0 (share-alike) | [oeaw.ac.at/isf/hrtf](https://www.oeaw.ac.at/isf/hrtf), via the "SOFA format" links | One subject's "HRTF B" (short) `.sofa` file |
| **TH Köln Neumann KU100 sets** (dummy head, full sphere, also with headgear) | CC BY-SA 4.0 (share-alike) | [sofacoustics.org/data/database/thk/](https://sofacoustics.org/data/database/thk/) | A single-distance KU100 HRIR file |
| **TU Berlin KEMAR, multiple distances** (Wierstorf et al., horizontal plane only) | CC BY-NC-SA 3.0 (non-commercial) | Search "Wierstorf KEMAR HRIR multiple distances" | One distance; needs slicing (see "Advanced") |
| **CIPIC** (UC Davis, 45 subjects) | Not bundled as its own set. The notice carried by Steam Audio allows any use if the copyright notice is kept; check the terms that come with your download | SOFA conversions on the [SOFA database page](https://sofacoustics.org/data/database/) | One subject's `.sofa` file |
| **Your own personal HRTF** (for example Genelec Aural ID, which delivers a SOFA file) | Personal data, yours only | From the service you used | The `.sofa` file they give you |

Other permissively licensed sets, such as **HUTUBS** (CC BY 4.0) and **SONICOM** (MIT), could be bundled later. You can also install them now the same way.

## How to install a set

1. **Check the file.** It must be a `.sofa` file that:
   - uses the `SimpleFreeFieldHRIR` convention (most HRTF downloads do)
   - has **one distance only**. Files with several distances fail to load; see "Advanced".
   - has a single sampling rate. 44.1 or 48 kHz is best.
2. **Open the custom HRTF folder.** It's `%LOCALAPPDATA%\DSPToolbox\hrtf`, and the Spatializer panel shows the path under the **HRTF set** list. Copy the `.sofa` file into that folder. (A portable copy of the app also reads `assets\custom` inside the Spatializer's module folder.)
3. **Pick it.** Wait a couple of seconds. The set appears in the **HRTF set** list as `custom/<file name>`. Select it.
4. **Check the status line** under the list. It shows which set is in use. If the file couldn't be loaded, a message explains why, and the previous set stays active.

## Tips for choosing
- Test with a short sound that has lots of treble, such as pink noise or hi-hats. Move it in a slow circle around your head.
- Listen for: front and back stay distinct; the sound feels outside your head; up and down are noticeable.
- Change only the HRTF set between tries. Keep the same headphones, volume and Range.
- Sets measured on dummy heads (KEMAR, KU100) are "average". A set measured on a real person may suit you much better or much worse.

## Advanced: multi-distance files
Some datasets put many distances in one file. The Spatializer needs one distance per file. The developer tool `dsptb-sofa` cuts one distance out:

```
dsptb-sofa info  big-file.sofa
dsptb-sofa slice big-file.sofa my-set-50cm.sofa 0.5 "50 cm shell"
```

`dsptb-sofa` is in the app folder, next to `dsptb-cli`.

## Troubleshooting
| Problem | Fix |
|---|---|
| The set doesn't appear in the list | Make sure the file ends in `.sofa` and is in the folder shown under the list; wait 2–3 seconds |
| "Failed to load" message | Usually a multi-distance file or a different convention; see "Advanced" |
| Sound goes to the edge and stops moving up or down | That set has no measurements above or below a certain angle. Near-field sets are often limited to about −25° to +35° |
| Everything sounds muffled | Try another set, and check your headphone EQ |
