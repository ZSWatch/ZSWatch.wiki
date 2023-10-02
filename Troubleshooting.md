# Troubleshooting

## Table of Contents

- [Troubleshooting](#troubleshooting)
  - [Table of Contents](#table-of-contents)
    - [Group policies error when executing the activation script for the virtual environment for Zephyr on Windows](#group-policies-error-when-executing-the-activation-script-for-the-virtual-environment-for-zephyr-on-windows)
    - [`west` not found after following the installation guide from Zephyr](#west-not-found-after-following-the-installation-guide-from-zephyr)
  - [Additional references](#additional-references)

### Group policies error when executing the activation script for the virtual environment for Zephyr on Windows

Set the group policies to allow the execution of local scripts when using Windows and a virtual environment for Zephyr. Otherwise the Zephyr installation fails. Open a power shell as administrator and run `set-executionpolicy remotesigned` to allow the execution of local scripts.

### `west` not found after following the installation guide from Zephyr

1. Open a new console and check it again to make sure that the environment variables are correctly loaded
2. If Python is installed on the system partition you need to install `west` by calling `pip3 install west` instead of `pip3 install -U west`

## Additional references

- [Troubleshooting West](https://docs.zephyrproject.org/latest/develop/west/troubleshooting.html)
- [Troubleshooting devicetree](https://docs.zephyrproject.org/latest/build/dts/troubleshooting.html)
