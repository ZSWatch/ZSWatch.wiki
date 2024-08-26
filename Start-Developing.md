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
    - [Using the nRF Connect extension for VSCode](#using-the-nrf-connect-extension-for-vscode)
      - [Installing the nRF Connect extension for Visual Studio Code](#installing-the-nrf-connect-extension-for-visual-studio-code)
      - [Build and flash the APP core image](#build-and-flash-the-app-core-image)
      - [Build and flash the NET core image](#build-and-flash-the-net-core-image)
    - [Using the command line](#using-the-command-line)
  - [Use Bosch BSEC2](#use-bosch-bsec2)
  - [Getting image resources into the watch](#getting-image-resources-into-the-watch)
  - [Running and developing the ZSWatch SW without the actual ZSWatch HW](#running-and-developing-the-zswatch-sw-without-the-actual-zswatch-hw)
    - [Native Posix](#native-posix)
      - [Preparation](#preparation)
      - [Running ZSWatch app](#running-zswatch-app)
      - [Tips](#tips)
    - [Native Posix + dev-kit dongle](#native-posix--dev-kit-dongle)
      - [Preparation](#preparation-1)
    - [nRF5340 dev kit](#nrf5340-dev-kit)
  - [Web Dashboard](#web-dashboard)

## Recommended tools

### Software development

- [Visual Studio Code](https://code.visualstudio.com/download)
- [Git](https://git-scm.com/downloads)

#### Recommended plugins for Visual Studio Code

- [nRF Connect](https://marketplace.visualstudio.com/items?itemName=nordic-semiconductor.nrf-connect)
- [Astyle](https://marketplace.visualstudio.com/items?itemName=chiehyu.vscode-astyle)
- [Todo Tree](https://marketplace.visualstudio.com/items?itemName=Gruntfuggly.todo-tree)

> **NOTE**
>
> We recomment to enable the `Format On Save` option in [VS Code](https://stackoverflow.com/questions/39494277/how-do-you-format-code-on-save-in-vs-code) to run `astyle` automatically.

### Hardware development

- [KiCad](https://www.kicad.org/download/)
- [KiCad Parts Library](https://github.com/Kampi/KiCad)
- [Fusion 360](https://www.autodesk.com/products/fusion-360/personal)

#### Recommended plugins for KiCad

- [KiBuzzard](https://github.com/gregdavill/KiBuzzard)

> **NOTE**
>
> We do not support other versions than KiCad 8!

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
>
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

There are two approaches to deal with Zephyr based projects:

- [Using the nRF Connect extension for VSCode](#using-the-nrf-connect-extension-for-vscode)
- [Using the command line](#using-the-command-line)

> **NOTE**
>
> Since the nRF5340 is a dual core microcontroller where the second core is designed to serve the Bluetooth Controller, the second image needs to be flashed for BLE operation.
>
> If you are building with Zephyr you need in addition manually compile and flash the `zephyr/samples/bluetooth/hci_rpmsg` sample and flash that to the NET core.
>
> For convenience there is uploaded a pre-compiled [hex image for NET CPU](app/child_image/GENERATED_CP_NETWORK_merged_domains.hex) if you don't want to recompile it yourself. Please check [Build and flash the NET core image](#build-and-flash-the-net-core-image) to see how it can be flashed to the MCU.

### Using the nRF Connect extension for VSCode

#### Installing the nRF Connect extension for Visual Studio Code

To be able to build, flash and debug via Visual Studio Code please install [nRF Connect for VS Code Extension Pack](https://marketplace.visualstudio.com/items?itemName=nordic-semiconductor.nrf-connect-extension-pack).
[Here](https://nrfconnect.github.io/vscode-nrf-connect/get_started/build_app_ncs.html) you can also find a manual on how to deal with the nRF Connect extension.

#### Build and flash the APP core image

From Visual Stuido Code:

- Open the ZSWatch **root** folder in Visual Studio Code, the nRF Connect plugin will then automatically detect the app and it should show under `Applications` in the plugin.
- Under this application press `Create new build configuration`
- Select `All boards` and search for `zswatch_nrf5340_cpuapp`
- Set the field `revision` to `1` or `3` depending on what version of ZSWatch is used.
- Press `Add fragment` and choose `debug.conf` for development othewrwise use `release.conf`.
- Press `Build Configuration`
- You should now see the build, debug etc. buttons.

> **TIPP**
>
> You can use the `Erase and Flash to Board` option of the nRF Connect plugin next to the `Flash` option to speed up the programming process. This will decrease the time needed for the flash erase from ~32 s to 0.5 s.

From command line:

- Set the field `revision` in  `zswatch_nrf5340_cpuapp@<revision>` to `1` or `3` depending on what version of ZSWatch is used

> **NOTE**
>
> If your watch is built before Aug. 1 2023 it's revision `1`, otherwise revision `3`.

- Replace `release.conf` with `debug.conf` if the build is for development.

Example of building for ZSWatch board:

```sh
west build --board zswatch_nrf5340_cpuapp@3 -- -DOVERLAY_CONFIG="boards/release.conf"
west flash
```

#### Build and flash the NET core image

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
>
> This only needs to be done once, unless you do a full erase or recover of the nRF5340, which you typically don't do.

From Visual Studio Code:

- Add `zephyr/samples/bluetooth/hci_rpmsg` as an application
- Select `zswatch_nrf5340_cpunet` as board (Visual Studio Code should pick this one up automatically if you added the ZSWatch application earlier)
- Set revision depending on what version of ZSWatch is used
- Press `Add Fragment` under the `Kconfig fragments` field and select the `nrf5340_cpunet_df-bt_ll_sw_split.conf`
- Save it my clicking `Build Configuration`
- Run a build and flash the compiled firmware

### Using the command line

- Set `revision` in `zswatch_nrf5340_cpuapp@\<revision\>` to `1` or `5` depending on what version of ZSWatch is used. If your watch is built before Aug. 1 2023 it's revision `1`, otherwise revision `3` or later.
- Replace `release.conf` with `debug.conf` if the build is for development.

Example of building for ZSWatch board:

```sh
west build app --build-dir zswatch_nrf5340_cpuapp@3_debug -p -b zswatch_nrf5340_cpuapp@3 -- -DOVERLAY_CONFIG=boards/debug.conf -DEXTRA_CONF_FILE="boards/bsec.conf" -DBOARD_ROOT=${PWD}/app
west flash
```

## Use Bosch BSEC2

To use the air quality features of the BME688 the Bosch BSEC2 binaries needs to be downloaded, this is optional.
By downloading (running below commands) you approve this [License](https://www.bosch-sensortec.com/media/boschsensortec/downloads/software/bme688_development_software/2023_04/license_terms_bme688_bme680_bsec.pdf).

```sh
west config manifest.group-filter +bsec2
west update
```

To enable the feature add below to `prj.conf` or build with `boards/bsec.conf` or use Kconfig to enable it.

```sh
CONFIG_BME680=n
CONFIG_EXTERNAL_USE_BOSCH_BSEC=y
```

## Getting image resources into the watch

Many images and icons are placed in external flash and not uploaded when flashing the watch. To upload the image resources into the external flash following needs to be done.

- Open VSCode
- `Ctrl` + `shift` + `P`
- Run task `Upload Raw FS`
- Or run `west upload_fs`

## Running and developing the ZSWatch SW without the actual ZSWatch HW

Depending on preference and available hardware, three options can be chosen:

- [Native Posix](#native-posix)
- [Native Posix + dev kit dongle](#native-posix--dev-kit-dongle)
- [nRF5340 dev kit](#nrf5340-dev-kit)
- [Web Dashboard](#web-dashboard)

### Native Posix

This option applicable if you host computer hardware have build-in bluetooth module and your host machine is Linux. This option does not require any hardware at all sine Zephyr support BlueZ([details](https://docs.zephyrproject.org/latest/connectivity/bluetooth/bluetooth-tools.html)) and also can emulate display peripheral.

#### Preparation

The `Display driver` emulator need to be installed ([Learn more](https://docs.zephyrproject.org/latest/boards/posix/native_posix/doc/index.html#peripherals) about nativ_posix peripherals):

```sh
sudo apt-get install pkg-config libsdl2-dev:i386
export PKG_CONFIG_PATH=/usr/lib/i386-linux-gnu/pkgconfig
```

To execute ZSWatch application on native posix fist make sure that you have [required](https://docs.zephyrproject.org/latest/connectivity/bluetooth/bluetooth-tools.html#using-bluez-with-zephyr) version of linux kernel and BlueZ.
Find a HCI index on your host using: `sudo hcitool dev` this is needed later. Usually `hci0` for internal and `hci1` fo external HCI.

#### Running ZSWatch app

To build ZSWatch application for native posix simply run:

```sh
cd <ZSWatch path>/app
west build -b native_posix
sudo btmgmt --index <hci index> power off
sudo ./build/zephyr/zephyr.exe --bt-dev=hci<hci_index>
```

#### Tips

If you want to be able to debug:

```sh
sudo gdb -ex=r --args build/zephyr/zephyr.exe --bt-dev=hci<hci index>
```

or add below in your `.vscode/launch.json`

```sh
{
	"version": "0.2.0",
	"configurations": [
		{
            "name": "Debug Native Posix",
            "type": "gdb",
            "request": "launch",
            "target": "${workspaceFolder}/build/zephyr/zephyr.exe",
            "cwd": "${workspaceRoot}",
            "valuesFormatting": "parseText",
            "arguments": "--bt-dev=hci0" // Fill in hciX
        }
	]
}
```

### Native Posix + dev-kit dongle

In case there is no built-in Bluetooth module on the host computer, an external nRF dev kit can be used as a BLE module. In fact, any external BLE module that supports the HCI interface can be used. In doing so, the application will run on the host machine and communicate with BLE controller over hci_usb/hci_uart depending on the hardware you have.

#### Preparation

Compile and flash the *zephyr/samples/bluetooth/hci_usb* application with following additions to prj.conf:

```sh
CONFIG_BT_EXT_ADV=y
CONFIG_BT_PER_ADV=y
CONFIG_BT_PER_ADV_SYNC=y
CONFIG_BT_PER_ADV_SYNC_MAX=2
```

> **NOTE**
>
> If hci_uart is used, a new HCI port must be attached, follow this [guide](https://docs.zephyrproject.org/latest/samples/bluetooth/hci_uart/README.html#using-the-controller-with-qemu-and-native-posix). Alternatively in case of using hci_usb you don't need to attach
> new HCI port, just physically connect USB to nRF USB port.

Make sure that new hci device appear using:

```sh
sudo hcitool dev
```

Next follow the [Preparation](#preparation) to install the `Display driver` emulator and the [Running ZSWatch app](#running-zswatch-app) instruction to execute the application.

### nRF5340 dev kit

This is possible, what you need is a [nRF5340-DK](https://www.digikey.se/en/products/detail/nordic-semiconductor-asa/NRF5340-DK/13544603) (or EVK-NORA-B1) and a breakout of the screen I use [https://www.waveshare.com/1.28inch-touch-lcd.htm](https://www.waveshare.com/1.28inch-touch-lcd.htm).

You may also add *any* of the sensors on the ZSWatch, Sparkfun for example have them all:

- [BMI270](https://www.sparkfun.com/products/17353)
- [BME688](https://www.sparkfun.com/products/19096)
- [BMP581](https://www.sparkfun.com/products/20170)
- [LIS2MDL](https://www.sparkfun.com/products/19851)

When using the nRF5340-DK all you need to do is to replace `zswatch_nrf5340_cpuapp` with `nrf5340dk_nrf5340_cpuapp` as the board in the compiling instructions above. You may also need to tweak the pin assignment in [app/boards/nrf5340dk_nrf5340_cpuapp.overlay](app/boards/nrf5340dk_nrf5340_cpuapp.overlay) for your needs.

## Web Dashboard

Visit [ZSWatch WebDashboard](https://jakkra.github.io/ZSWatch-Web-Dashboard) to connect and view sensor data in a browser that supports Web Bluetooth ([Source code](https://github.com/jakkra/ZSWatch-Web-Dashboard)).
