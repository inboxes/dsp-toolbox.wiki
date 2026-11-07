# Sessions, Export and Recording

## Sessions

A session saves your source, devices, modules, their order and settings, and the window layout. Use **File > Save** and **File > Open**. Session files end in `.dsptb.json`.

- **Autosave:** the app saves a recovery copy every 2 minutes, and offers it the next time you start if the app crashed.
- **Missing audio file:** the app asks you to find it.
- **Missing module:** a greyed-out placeholder keeps its saved settings, so saving the session again doesn't lose them. Install the module and they come back.

## Export

**File > Export Processed WAV** runs the loaded file through your enabled processors, faster than real time. You can cancel while it runs. Export needs a file source.

To do the same from the command line, use `dsptb-cli render`, which gives identical output for the same session and input.

## Record

Use **Audio > Record** to record to a 32-bit float WAV. **Choose folder...** in the same menu sets where it goes.

- **Input (PRE):** the signal before the processors.
- **Output (POST):** the signal after them.

Files are named `rec_YYYYMMDD_HHMMSS.wav`, and the status bar shows that a recording is running.
