# Troubleshooting

## Table of Contents

- [Troubleshooting](#troubleshooting)
  - [Table of Contents](#table-of-contents)
    - [Group policies error when executing the activation script for the virtual environment for Zephyr on Windows](#group-policies-error-when-executing-the-activation-script-for-the-virtual-environment-for-zephyr-on-windows)
    - [`west` not found after following the installation guide from Zephyr](#west-not-found-after-following-the-installation-guide-from-zephyr)
    - [No connection with J-Link possible in Dev-Container](#no-connection-with-j-link-possible-in-dev-container)
    - [`Module pylink has no attribute JLink` when running `west upload_fs`](#module-pylink-has-no-attribute-jlink-when-running-west-upload_fs)
  - [Additional references](#additional-references)

### Group policies error when executing the activation script for the virtual environment for Zephyr on Windows

Set the group policies to allow the execution of local scripts when using Windows and a virtual environment for Zephyr. Otherwise the Zephyr installation fails. Open a power shell as administrator and run `set-executionpolicy remotesigned` to allow the execution of local scripts.

### `west` not found after following the installation guide from Zephyr

1. Open a new console and check it again to make sure that the environment variables are correctly loaded
2. If Python is installed on the system partition you need to install `west` by calling `pip3 install west` instead of `pip3 install -U west`

### No connection with J-Link possible in Dev-Container

1. Make sure that the firmware on the programmer is the same as in the Segger software bundle version 7.94b
2. Otherwise [install the tools](https://www.segger.com/downloads/jlink/) with version 7.94b first
3. Use `J-Link Configurator` to update the firmware of your programmer
4. Make sure that you have attached the programmer with WSL

```ps
$ usbipd wsl list

BUSID  VID:PID    DEVICE                                                        STATE
...
12-1   1366:0105  JLink CDC UART Port (COM22), J-Link driver                    Not attached
...

$ usbipd wsl attach --busid 12-1
```

You can test the connection by running `/opt/SEGGER/JLink/JLinkExe -autoconnect 1 -device Cortex-m33 -if swd -speed 4000` in a terminal of the development container.

### `Module pylink has no attribute JLink` when running `west upload_fs`

A wrong Python module is installed. Please run

```sh
pip uninstall pylink
pip install pylink-square
```

## Additional references

- [Troubleshooting West](https://docs.zephyrproject.org/latest/develop/west/troubleshooting.html)
- [Troubleshooting devicetree](https://docs.zephyrproject.org/latest/build/dts/troubleshooting.html)
- [Using J-Link in Docker Container](https://wiki.segger.com/J-Link_Docker_Container)
- [Connect USB devices to WSL](https://learn.microsoft.com/en-us/windows/wsl/connect-usb)
