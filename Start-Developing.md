# Start developing

## Table of Contents

- [Start developing](#start-developing)
  - [Table of Contents](#table-of-contents)
  - [Recommended tools](#recommended-tools)
    - [Software development](#software-development)
      - [Recommended plugins for Visual Studio Code](#recommended-plugins-for-visual-studio-code)
    - [Hardware development](#hardware-development)
      - [Recommended plugins for KiCad](#recommended-plugins-for-kicad)
    - [UI design](#ui-design)
  - [Setting up the environment](#setting-up-the-environment)
  - [Clone the source code](#clone-the-source-code)
  - [Building and Flashing](#building-and-flashing)
    - [Installing the nRF Connect extension for Visual Studio Code](#installing-the-nrf-connect-extension-for-visual-studio-code)
    - [Build and flash the APP core image](#build-and-flash-the-app-core-image)
    - [Build and flash the NET core image](#build-and-flash-the-net-core-image)
  - [Running and developing the ZSWatch SW without the actual ZSWatch HW](#running-and-developing-the-zswatch-sw-without-the-actual-zswatch-hw)

## Recommended tools

### Software development

- [Visual Studio Code](https://code.visualstudio.com/download)
- [Git](https://git-scm.com/downloads)

#### Recommended plugins for Visual Studio Code

- [nRF Connect](https://marketplace.visualstudio.com/items?itemName=nordic-semiconductor.nrf-connect)
- [Astyle](https://marketplace.visualstudio.com/items?itemName=chiehyu.vscode-astyle)
- [Todo Tree](https://marketplace.visualstudio.com/items?itemName=Gruntfuggly.todo-tree)

> **NOTE**
> We recomment to enable the `Format On Save` option in [VS Code](https://stackoverflow.com/questions/39494277/how-do-you-format-code-on-save-in-vs-code) to run `astyle` automatically.

### Hardware development

- [KiCad 7](https://www.kicad.org/download/)
- [KiCad Parts Library](https://github.com/Kampi/KiCad)
- [Fusion 360](https://www.autodesk.com/products/fusion-360/personal)

#### Recommended plugins for KiCad

- [KiBuzzard](https://github.com/gregdavill/KiBuzzard)

> **NOTE**  
> We do not support other versions than KiCad 7!

### UI design

- [SquareLine Studio](https://squareline.io/)
- [Figma](https://www.figma.com/)
- [Image to C converter](https://lvgl.io/tools/imageconverter)
- [Icon Library](https://www.flaticon.com/)

## Setting up the environment

You need to download and install the following tools for the build environment:

- [SEGGER J-Link](https://www.segger.com/downloads/jlink/#J-LinkSoftwareAndDocumentationPack)
- [nRF Command Line Tools](https://www.nordicsemi.com/Products/Development-tools/nrf-command-line-tools/download)
- [Zephyr](https://docs.zephyrproject.org/latest/develop/getting_started/index.html)

> **NOTE**  
> At this point it's not possible to use nRF Connect SDK as features and fixes not yet released in NCS are needed to build ZSWatch SW.

## Clone the source code

```sh
git clone https://github.com/jakkra/ZSWatch.git
git submodule update --init --recursive
cd app
west init -l .
west update
```

## Building and Flashing

> **NOTE**  
> Since the nRF5340 is a dual core microcontroller where the second core is designed to serve the Bluetooth Controller, the second image needs to be flashed for BLE operation.
>
> If you are building with Zephyr you need in addition manually compile and flash the `zephyr/samples/bluetooth/hci_rpmsg` sample and flash that to the NET core.
>
> For convenience there is uploaded a pre-compiled [hex image for NET CPU](app/child_image/GENERATED_CP_NETWORK_merged_domains.hex) if you don't want to recompile it yourself. Please check [Build and flash the NET core image](#build-and-flash-the-net-core-image) to see how it can be flashed to the MCU.

### Installing the nRF Connect extension for Visual Studio Code

To be able to build, flash and debug via Visual Studio Code please install [nRF Connect for VS Code Extension Pack](https://marketplace.visualstudio.com/items?itemName=nordic-semiconductor.nrf-connect-extension-pack).
[Here](https://nrfconnect.github.io/vscode-nrf-connect/get_started/build_app_ncs.html) you can also find a manual on how to deal with the nRF Connect extension.

### Build and flash the APP core image

From Visual Stuido Code:

- Open the ZSWatch **root** folder in Visual Studio Code, the nRF Connect plugin will then automatically detect the app and it should show under `Applications` in the plugin.
- Under this application press `Create new build configuration`
- Select `All boards` and search for `zswatch_nrf5340_cpuapp`
- Set the field `revision` to `1` or `3` depending on what version of ZSWatch is used.
- Press `Add fragment` and choose `debug.conf` for development othewrwise use `release.conf`.
- Press `Build Configuration`
- You should now see the build, debug etc. buttons.

> **TIPP**  
> You can use the `Erase and Flash to Board` option of the nRF Connect plugin next to the `Flash` option to speed up the programming process. This will decrease the time needed for the flash erase from ~32 s to 0.5 s.

From command line:

- Set the field `revision` in  `zswatch_nrf5340_cpuapp@<revision>` to `1` or `3` depending on what version of ZSWatch is used

> **NOTE**  
> If your watch is built before Aug. 1 2023 it's revision `1`, otherwise revision `3`.

- Replace `release.conf` with `debug.conf` if the build is for development.

Example of building for ZSWatch board:

```sh
west build --board zswatch_nrf5340_cpuapp@3 -- -DOVERLAY_CONFIG="boards/release.conf"
west flash
```

### Build and flash the NET core image

From command line:

- Navigate to `zephyr/samples/bluetooth/hci_rpmsg`
- Build it by using

```sh
west build --board zswatch_nrf5340_cpunet@3 -- -DBOARD_ROOT=<ZSWatch_ROOT>/app -DOVERLAY_CONFIG=nrf5340_cpunet_df-bt_ll_sw_split.conf
```

- Flash it usiing `nrfjprog`

```sh
nrfjprog -f NRF53 --coprocessor CP_NETWORK --program app/child_image/GENERATED_CP_NETWORK_merged_domains.hex --chiperase
```

> **NOTE**  
> This only needs to be done once, unless you do a full erase or recover of the nRF5340, which you typically don't do.

From Visual Studio Code:

- Add `zephyr/samples/bluetooth/hci_rpmsg` as an application
- Select `zswatch_nrf5340_cpunet` as board (Visual Studio Code should pick this one up automatically if you added the ZSWatch application earlier)
- Set revision depending on what version of ZSWatch is used
- Press `Add Fragment` under the `Kconfig fragments` field and select the `nrf5340_cpunet_df-bt_ll_sw_split.conf`
- Save it my clicking `Build Configuration`
- Run a build and flash the compiled firmware

## Running and developing the ZSWatch SW without the actual ZSWatch HW

TBD