# Windows 10 IoT Core Samples BusTools prebuilts

This repository contains the code for BusTools extracted from the Windows 10 IoT Core Samples repository, and builds it using GitHub Actions.

| Architecture | Link (nightly.link) | dissonant.dev mirror |
|--------------|---------------------|----------------------|
| x64 | [BusTools prebuilt for x64.zip](https://nightly.link/serialuart/Windows-BusTools-prebuilts/workflows/build/develop/BusTools%20prebuilt%20for%20x64.zip) | [Mirror](https://cloud.dissonant.dev/s/dJ3g4nGt5zPErib) |
| x86 | [BusTools prebuilt for x86.zip](https://nightly.link/serialuart/Windows-BusTools-prebuilts/workflows/build/develop/BusTools%20prebuilt%20for%20x86.zip) | [Mirror](https://cloud.dissonant.dev/s/zEWDnYkx2M54SYP) |
| ARM64 | [BusTools prebuilt for ARM64](https://nightly.link/serialuart/Windows-BusTools-prebuilts/workflows/build/develop/BusTools%20prebuilt%20for%20ARM64.zip) | [Mirror](https://cloud.dissonant.dev/s/Fix8wDPW3es3yic) |
| ARM | [BusTools prebuilt for ARM](https://nightly.link/serialuart/Windows-BusTools-prebuilts/workflows/build/develop/BusTools%20prebuilt%20for%20ARM.zip) | [Mirror](https://cloud.dissonant.dev/s/M7zo7Rz9JZKgNt3) |

*(Note that the non-x64 binaries have not been tested - if they don't run, feel free to open an issue.)*

This bundle includes:

* GpioTestTool
* I2cTestTool
* MinComm (UART)
* PwmTestTool
* SpiTestTool

## Why?

This repository is a fork of the (now archived) [Windows 10 IoT Core Samples](https://github.com/microsoft/Windows-iotcore-samples) repository, which contained a set of tools for interacting with busses like I2C.

These are pretty useful for reverse engineering some obscure hardware - for instance, some Intel-based Windows tablets/2-in-1s have the camera PMIC and sensors connected over I2C; the recommended thing to do is to get the I2cGetTool from the repo, mess with the ACPI data to expose the I2C device, and get the data. (See [linux-surface wiki](https://github.com/linux-surface/linux-surface/wiki/Camera-Support#reverse-engineering-tips).)

I thought it was annoying that I had to set up the entirety of Visual Studio just to get these, so this repo has a GitHub Action that compiles them for all supported architectures (x64, x86, ARM64, ARM). That way you're not downloading a shady binary from the internet :)

Don't ask for support with these tools here; I only compiled them, my knowledge is firmly in the Linux world :D
