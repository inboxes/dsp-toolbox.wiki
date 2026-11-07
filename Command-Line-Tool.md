# Command-Line Tool

`dsptb-cli.exe` is next to the app. It works without the window, so it suits scripts and tests. Add `--help` to any command for all its options.

| Command | What it does |
|---|---|
| `devices` | Lists audio backends and devices. |
| `gen` | Generates a test signal: `sine`, `noise`, `pink`, `impulse`, `sweep`, `clicks` or `silence`. |
| `analyze` | Measures a WAV, FLAC or MP3 file, or runs an analyzer module over it. |
| `compare` | Compares two audio files, and exits with 1 if they differ. |
| `render` | Renders a WAV through a session's processors, offline. |
| `validate` | Runs the conformance checks on a module package. |
| `bench` | Times the audio engine without a device. |
| `probe` | Opens the real audio devices silently and measures them. |
| `latency` | Measures the acoustic round-trip delay, with the mic near the speaker. |

## Examples

```powershell
dsptb-cli devices
dsptb-cli gen sine --freq 1000 --dbfs -6 --out tone.wav
dsptb-cli analyze tone.wav --json
dsptb-cli compare a.wav b.wav --tolerance 0
dsptb-cli bench --block 256 --seconds 30
dsptb-cli latency --backend wasapi-exclusive --block 128
```

## `dsptb-sofa`

`dsptb-sofa.exe` prepares HRTF files for the Spatializer:

```powershell
dsptb-sofa info big-file.sofa
dsptb-sofa slice big-file.sofa my-set-50cm.sofa 0.5 "50 cm shell"
```

`info` prints a file's details, and `slice` copies the measurements at one distance (here 0.5 m) into a new file. See [HRTF Sets](HRTF-Sets).
