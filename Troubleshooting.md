# Troubleshooting

## Table of Contents

- [Troubleshooting](#troubleshooting)
  - [Table of Contents](#table-of-contents)
  - [Debugging crashes](#debugging-crashes)
    - [Coredump](#coredump)
    - [Known issues](#known-issues)
      - [Group policies error when executing the activation script for the virtual environment for Zephyr on Windows](#group-policies-error-when-executing-the-activation-script-for-the-virtual-environment-for-zephyr-on-windows)
      - [`west` not found after following the installation guide from Zephyr](#west-not-found-after-following-the-installation-guide-from-zephyr)
      - [No connection with J-Link possible in Dev-Container](#no-connection-with-j-link-possible-in-dev-container)
      - [`Module pylink has no attribute JLink` when running `west upload_fs`](#module-pylink-has-no-attribute-jlink-when-running-west-upload_fs)
      - [Error on SDL_Init when executing POSIX](#error-on-sdl_init-when-executing-posix)
  - [Additional references](#additional-references)

## Debugging crashes

### Coredump

Use following command to decode a coredump on a FW build locally on same computer.
By passing the `--build_dir`, we can guess both the .elf and toolchain path.

```sh
west coredump --coredump_file cb.txt --build_dir app/<build_folder>
```

Use when FW has been for example downloaded from GitHub, then toolchain and `.elf` file needs to be provided in order to decode the coredump.

```sh
west coredump --coredump_file cb.txt --elf app/<build_folder>/zephyr/zephyr.elf --toolchain /home/user/ncs/toolchains/7795df4459/opt/zephyr-sdk
```

If `--coredump_file` is omitted, then the coredump will be retreived over RTT logs.
Note this requires FW built with logs over RTT enabled. After running below, go to settings -> Other -> Dump coredump over log and rest is automatic.

```sh
west coredump --build_dir app/<build_folder>
```

### Known issues

#### Group policies error when executing the activation script for the virtual environment for Zephyr on Windows

Set the group policies to allow the execution of local scripts when using Windows and a virtual environment for Zephyr. Otherwise the Zephyr installation fails. Open a power shell as administrator and run `set-executionpolicy remotesigned` to allow the execution of local scripts.

#### `west` not found after following the installation guide from Zephyr

1. Open a new console and check it again to make sure that the environment variables are correctly loaded
2. If Python is installed on the system partition you need to install `west` by calling `pip3 install west` instead of `pip3 install -U west`
3. Run `sudo ln -s $HOME/.local/bin/west /bin/west` to link west to your `PATH`

#### No connection with J-Link possible in Dev-Container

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

#### `Module pylink has no attribute JLink` when running `west upload_fs`

A wrong Python module is installed. Please run

```sh
pip uninstall pylink
pip install pylink-square
```

### Error on SDL_Init when executing POSIX

If you get this output

```sh
error: XDG_RUNTIME_DIR not set in the environment.
Error on SDL_Init (No available video device)
```` 

run the `sudo` command with the `-E` parameter

```sh
sudo -E ./build/zephyr/zephyr.exe --bt-dev=<hci index>
```

## Additional references

- [Troubleshooting West](https://docs.zephyrproject.org/latest/develop/west/troubleshooting.html)
- [Troubleshooting devicetree](https://docs.zephyrproject.org/latest/build/dts/troubleshooting.html)
- [Using J-Link in Docker Container](https://wiki.segger.com/J-Link_Docker_Container)
- [Connect USB devices to WSL](https://learn.microsoft.com/en-us/windows/wsl/connect-usb)
