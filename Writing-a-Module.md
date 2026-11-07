# Writing a Module

You can write a module with only the SDK. You don't need the app's source code.

## What you need

- Visual Studio 2022 with the C++ workload, CMake 3.28 or newer, and Ninja.
- `dsptb-sdk-<version>.zip` from the [latest release](https://github.com/inboxes/dsp-toolbox/releases/latest), unzipped.

## Create and build

From a Visual Studio x64 developer prompt, with `<sdk>` as the unzipped SDK folder:

```powershell
<sdk>/tools/new-module.ps1 -Name "My Filter" -Id me.myfilter -Kind processor -OutDir C:/dev/modules
cd C:/dev/modules/myfilter
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH=<sdk>
cmake --build build
ctest --test-dir build --output-on-failure
```

`-Kind` is `processor`, which changes the audio, or `analyzer`, which only listens. The test runs `dsptb-cli validate`, which loads your module and checks that it follows the rules.

## Try it

Copy `build/bin/modules/me.myfilter` to the `modules` folder next to the app, then press **Rescan** in the app's Module Browser.

## Share it

Zip the package folder. Other people can install the zip with **Install from .zip...**.

## Rules for the audio thread

`process()` runs on the audio thread, so it must not allocate or free memory, take locks, read or write files, log, or throw exceptions. Use the SDK's `rt/` helpers to pass data between threads.

The full interface is in the [SDK reference](https://github.com/inboxes/dsp-toolbox/blob/main/docs/MODULE_SDK.md).

## Licensing

We encourage you to release your module as open source under a GPL-compatible licence. `new-module.ps1` sets `GPL-3.0-only` by default, and `-License` changes it.

A closed-source module is allowed under [MODULE-EXCEPTION.md](https://github.com/inboxes/dsp-toolbox/blob/main/MODULE-EXCEPTION.md). Commercial use of a closed-source module needs written permission from the project owner, and you may not distribute one in a package with a host build that includes ASIO.

![ASIO Compatible](https://raw.githubusercontent.com/inboxes/dsp-toolbox/main/docs/images/asio-compatible.png)

ASIO is a registered trademark of Steinberg Media Technologies GmbH.
