# Audio Analysis

Audio Analysis is an add-on package of five measurement tools. Each opens in its own panel, and a tool you haven't added uses no CPU. It needs DSP Toolbox 0.2.0 or newer.

## Install it

1. On the [Releases page](https://github.com/inboxes/dsp-toolbox/releases?q=analysis), download `org.dsptb.analysis-<version>.zip`. Don't unzip it.
2. In the app, choose **Modules > Install from .zip...** and pick the zip.
3. Press **Add** next to the tool you want in the Module Browser.

## The tools

| Tool | What it shows | Good for |
|---|---|---|
| **Pitch** | The pitch of one voice or instrument, as frequency, note and cents | Checking tuning |
| **Onset** | Where new sounds start, with an approximate tempo | Drums and rhythm |
| **MFCC** | A heatmap of the coefficients speech and music tools use to describe timbre | Comparing sounds |
| **Spectral Features** | Plots of brightness, noisiness and level | Seeing how a sound changes |
| **File Analysis** | A report on the whole file, with a spectrogram | Checking a finished file |

Pitch works on one note at a time, so a chord or a full mix gives uneven readings. Use a single voice or instrument. For a full mix, try the Spectrogram's Log axis with its note grid.

Move the mouse over any chart to read the measured value at that point.

## File Analysis

Open an audio file, add **File Analysis**, and press **Run**. You can use the app normally while it runs, and **Cancel** stops it. The report shows the integrated loudness, loudness range, true and sample peak, DC offset per channel and duration.

The report reads the file from disk again at its own sample rate, so the numbers describe the file itself, not the copy resampled for your audio device. If the file has moved since you opened it, the run stops and the **Log** panel says why.

## Save the numbers

**Export CSV** saves a spreadsheet file, and the panel shows where. Files go to `%LOCALAPPDATA%\DSPToolbox\exports`. The live tools save what's in their history window, so raise **History** to keep more.
