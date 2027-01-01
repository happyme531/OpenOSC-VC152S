# OpenOSC for Victor VC152S

Independently maintained **Victor VC152S** port of [OpenOSC](https://github.com/bve/OpenOSC) — open-source firmware for the **Victor VC152S** (as well as upstream ZT703S / ZT706S) handheld oscilloscope multimeters.

> [!NOTE]
> This repository tracks upstream [bve/OpenOSC](https://github.com/bve/OpenOSC) and maintains the Victor VC152S hardware port, USB two-stage installation (`VC152REC.PTS` + `.OSC`), CI builds, and VC152S-specific fixes independently.

[**VC152S Installation Guide**](docs/VC152S.md#installation-over-usb) · [CI Artifacts (Actions)](https://github.com/happyme531/OpenOSC-VC152S/actions) · [Issues](https://github.com/happyme531/OpenOSC-VC152S/issues) · [Upstream OpenOSC](https://github.com/bve/OpenOSC) · [Upstream User Guide (Wiki)](https://github.com/bve/OpenOSC/wiki)

<a name="screenshots"></a>
<a href="https://github.com/bve/OpenOSC/wiki/Screenshot-Gallery"><img src=".github/images/scope.png" width="32%" alt="Two-channel oscilloscope"></a>
<a href="https://github.com/bve/OpenOSC/wiki/Screenshot-Gallery#multimeter"><img src=".github/images/multimeter-charge.png" width="32%" alt="Multimeter with charge counter"></a>
<a href="https://github.com/bve/OpenOSC/wiki/Screenshot-Gallery#signal-generator"><img src=".github/images/generator.png" width="32%" alt="Signal generator"></a>

[View the screenshot gallery](https://github.com/bve/OpenOSC/wiki/Screenshot-Gallery) · [Controls](https://github.com/bve/OpenOSC/wiki/Controls) · [Menu map](https://github.com/bve/OpenOSC/wiki/Menu-Map) · [Ko-fi blog](https://ko-fi.com/val23/posts) · [Support the project](#support-the-project)

> [!WARNING]
> **OpenOSC is in active development.** You install the firmware at your own risk.
>
> The USB port shares ground with the measurement inputs. Read the [USB precautions](https://github.com/bve/OpenOSC/wiki/USB-and-Remote-Mode) before connecting a computer.

## Features

| Instrument | What you can do |
| --- | --- |
| [Oscilloscope](https://github.com/bve/OpenOSC/wiki/Oscilloscope) | Capture two channels with up to 512K points. Read a current clamp (100, 10 or 1 mV/A) in amperes. Use [MATH](docs/SCOPE_MATH.md) to combine or filter signals. Explore Phosphor, FFT and waterfall views or run a [Bode sweep](https://github.com/bve/OpenOSC/wiki/Bode-Analyzer). |
| [Protocol decoders](https://github.com/bve/OpenOSC/wiki/Protocol-Decoders) | Inspect buses including UART, CAN FD, I²C, I3C, SMBus, SWD, cJTAG and [MIDI](docs/DECODER_MIDI.md). Export events to CSV. |
| [Multimeter](https://github.com/bve/OpenOSC/wiki/Multimeter) | Measure temperature, charge, 4–20 mA loops and current with a [clamp](docs/DMM_CURRENT_CLAMP.md). [Check parts against limits](docs/DMM_QC_CHECK.md), record readings and review sessions on the device. |
| [Signal generator](https://github.com/bve/OpenOSC/wiki/Signal-Generator) | Generate standard waveforms, play a custom sample table or [clone a signal from Scope](docs/WAVEFORM_CLONE.md). |
| [Plugins](https://github.com/bve/OpenOSC/wiki/Plugins) | Load a plugin from SPI Flash under **Settings → Plugins**. STM32 and GD32H737 use the same files. See [device support and the C guide](docs/PLUGINS.md), [experimental extensions for Measurements, MATH and Decoder](docs/PLUGIN_EXTENSIONS.md) and [example source code](sdk/plugins/examples). |
| [Remote control](https://github.com/bve/OpenOSC/wiki/USB-and-Remote-Mode) | Use [SCPI](https://github.com/bve/OpenOSC/wiki/SCPI-Reference) and [client apps](https://github.com/bve/OpenOSC/wiki/Third-Party-Applications) over USB or, on the ZT models, an optional [ESP32-C3 or ESP32-S3](https://github.com/bve/OpenOSC/wiki/Mod-ESP32-C3-Wireless-Module). |

[Where settings moved](https://github.com/bve/OpenOSC/wiki/Menu-Map#moved-settings) · [Compare stable and pre-release features](https://github.com/bve/OpenOSC/wiki/Releases-and-Versioning)

## Installation

<a name="how-it-works"></a>
<a name="step-1-install-the-recovery-bootloader-standard-update"></a>
<a name="optional-back-up-the-factory-block"></a>
<a name="step-2-install-the-openosc-firmware-through-recovery"></a>

- **Victor VC152S** — Follow the [VC152S USB installation guide](docs/VC152S.md#installation-over-usb). Use `VC152REC.PTS` for Recovery and the VC152S `.OSC` for the application. The standalone application includes Simplified Chinese and English.
- **First install on ZT703S or ZT706S** — Follow the [two-step guide](https://github.com/bve/OpenOSC/wiki/Installation) for your model. Install Recovery (`.ZTK`) through the factory updater, then the application (`.OSC`) through Recovery. The [factory block backup](https://github.com/bve/OpenOSC/wiki/Installation#optional-back-up-the-boot-block) is optional.
- **Already running OpenOSC** — See [Updating](https://github.com/bve/OpenOSC/wiki/Updating). Choose the standalone `.OSC` for your model or extract your model and [language](https://github.com/bve/OpenOSC/wiki/Updating#choose-a-language) from the localized ZIP.

<a name="going-back-to-the-stock-firmware"></a>

OpenOSC keeps the factory bootloader and factory calibration intact. [Return to stock firmware](https://github.com/bve/OpenOSC/wiki/Installation#going-back-to-the-stock-firmware) · [Troubleshooting](https://github.com/bve/OpenOSC/wiki/Troubleshooting)

<a name="copying-screenshots"></a>
<a name="custom-startup-image"></a>

[Copy screenshots](https://github.com/bve/OpenOSC/wiki/Screenshots-and-Captures) · [Customize the startup image](https://github.com/bve/OpenOSC/wiki/Files-on-the-Device#custom-startup-image) · [Settings](https://github.com/bve/OpenOSC/wiki/Settings-Menu)

## Building

Run `pio run` from the repository root with [PlatformIO](https://platformio.org/). See [Building](https://github.com/bve/OpenOSC/wiki/Building) for targets and outputs, [Translating](docs/TRANSLATING.md) for languages and [Architecture](https://github.com/bve/OpenOSC/wiki/Architecture-Overview) for the source layout. The first FULL application build needs internet access to download the [plugin engine](vendor/wamr/README.md).

[OpenOSC LITE](docs/LITE.md) is an optional firmware configuration with the oscilloscope, multimeter and signal generator. It shares Recovery and calibration data with FULL.

## Contributing

[Report a bug](https://github.com/bve/OpenOSC/issues/new/choose) · [Contribution guide](CONTRIBUTING.md) · [Code of Conduct](CODE_OF_CONDUCT.md) · [Security policy](SECURITY.md)

<a name="releases"></a>
<a name="retro-gaming"></a>
<a name="other-devices"></a>

[FAQ and other devices](https://github.com/bve/OpenOSC/wiki/FAQ) · [OpenOSC-RetroGo](https://github.com/bve/OpenOSC-RetroGo)

## Support the project

If OpenOSC is useful to you, you can [support its development](https://github.com/bve/OpenOSC/wiki/Support-the-project) with a donation.

- [Ko-fi](https://ko-fi.com/val23)
- [Liberapay](https://liberapay.com/Val23)

## License

<a name="third-party-components"></a>

[GNU GPL v3.0](LICENSE). [Third-party components](https://github.com/bve/OpenOSC/wiki/Building#third-party-components) retain their own licenses. Product names and trademarks belong to their respective owners. OpenOSC is independent of the device manufacturer.
