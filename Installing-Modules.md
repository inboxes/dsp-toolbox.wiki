# Installing Modules

**Modules run as native code, with the same access to your files as the app. They aren't sandboxed. Only install modules from people you trust.**

## Where to get modules

Modules from this project are on the [Releases page](https://github.com/inboxes/dsp-toolbox/releases). Each has its own release, named after the module, with a zip called `org.dsptb.<name>-<version>.zip`. The newest app release doesn't list them, so look further down the page or search for the module's name. If a module needs a newer app than yours, the app says so when you install it.

## Install

1. Choose **Modules > Install from .zip...**, or press the same button in the Module Browser.
2. Read the warning, press **Choose .zip...**, and pick the module's zip.
3. The module appears in the Module Browser.

Modules go in the `modules` folder next to the app. If the app can't write there, for example under `Program Files`, it says so: move the app to a folder you can write to.

If you're updating a module the app already knows about, the new version is applied the next time you start the app.

The app refuses a zip that has unsafe file paths or symbolic links, is damaged or too large, or was built for an incompatible module interface. These checks cover the zip, not the safety of the module's code.

## Install by hand

Choose **Modules > Open modules folder**, copy the module's folder there (it must contain `module.json`), then press **Rescan** in the Module Browser.

## Remove a module

Close the app, then delete the module's folder from the `modules` folder next to the app. Sessions that use it keep their settings in a placeholder.

## Updating the app

Unzip a new version over the old folder to keep your modules. If you unzip it somewhere new, copy your modules' folders across or install them again.

Installing a zip replaces any copy of that module, whatever its version, including one that came with the app.

Modules installed with version 0.1.0 were kept in `%LOCALAPPDATA%\DSPToolbox\modules`. The app no longer loads them from there, so install them again.
