# U3V-CAM-GMAX4002 User Manual

**USB3 Vision industrial camera with Gpixel GMAX4002 global shutter sensor**

Models: **U3V-CAM-GMAX4002-C** (color) and **U3V-CAM-GMAX4002-M** (monochrome).

| Date | Version | Description |
|---|---|---|
| 2026/11/30 | 1.1 | Added Windows SDK software description |

> [www.inno-maker.com](https://www.inno-maker.com/) · [INNO-MAKER on GitHub](https://github.com/INNO-MAKER) · sales@inno-maker.com · support@inno-maker.com

## Table of Contents

1. [Product Overview](#1-product-overview)
2. [eBus Player Node Map & GenICam Parameters](#2-ebus-player-node-map--genicam-parameters)
3. [Trigger & Strobe Timing](#3-trigger--strobe-timing)
4. [Hardware](#4-hardware)
5. [Pleora eBus Player](#5-pleora-ebus-player)
6. [Key Function Operation Guide](#6-key-function-operation-guide)
7. [Aravis](#7-aravis)
8. [Software Description](#8-software-description)
9. [Packing List](#9-packing-list)
10. [Download](#10-download)

## 1. Product Overview

The U3V-CAM-GMAX4002-C and U3V-CAM-GMAX4002-M use the Gpixel GMAX4002 global shutter sensor. The sensor has 2048 × 1200 effective pixels, a 4.0 µm pixel pitch and a 1/1.7-inch optical format. [Gpixel product specification](https://gpixel.com/en/pro_details_1171.html)

### 1.1 Key Features

- Gpixel GMAX4002 global shutter sensor
- 2080 × 1216 readable sensor pixels; 2048 × 1200 effective pixels
- Monochrome `Mono8` model and color `Bayer8` model
- USB3 Vision interface with GenICam controls
- Free running and external `Line1` trigger modes

### 1.2 Specifications

#### Sensor & Imaging

| Parameter | Value |
|---|---|
| Readable pixels | 2080 × 1216 |
| Effective pixels | 2048 × 1200 |
| Pixel pitch | 4.0 µm × 4.0 µm |
| Optical format | 1/1.7 inch |
| Photosensitive area | 8.2 mm × 4.8 mm |
| Shutter | Global |
| Monochrome model | U3V-CAM-GMAX4002-M; `Mono8` |
| Color model | U3V-CAM-GMAX4002-C; `Bayer8` |
| Full-resolution frame rate | 55 FPS |

#### USB3 Vision / GenICam Standard Features

| Parameter | Value |
|---|---|
| Interface | USB3 Vision 1.0, SuperSpeed |
| ROI control | `Width`, `Height`, `OffsetX`, `OffsetY` |
| Acquisition control | Continuous acquisition; `TriggerMode`; `TriggerSelector`; `TriggerSource` |
| Analog gain | 0–15 |
| Exposure control | `ExposureMode`, `ExposureAuto`, `ExposureTime` |
| Device control | `DeviceTemperature`, `FindMe`, `DeviceReset` |

#### Electrical & I/O

| Parameter | Value |
|---|---|
| Power and data | USB3 Vision connector |
| External trigger | Isolated trigger input on `Line1` |
| Strobe | Output on the 6-pin I/O connector |

#### Mechanical & Environmental

#### Software & Compatibility

| Parameter | Value |
|---|---|
| Camera software | Pleora eBUS Player; Aravis |
| INNO-MAKER SDK | Shared U3V SDK for Windows across INNO-MAKER U3V cameras |

## 2. eBus Player Node Map & GenICam Parameters

Connect the camera in eBUS Player, open **Device Control**, and select **Guru** visibility. **RW** means readable and writable; **RO** means read only; **Exec** means a command. Node ranges were read from a U3V-CAM-GMAX4002-M sample identified by eBUS as `U3V2080-55GM` (serial number `0A512E1D`); color format and product ratings follow the product specification.

| No. | Key parameter | eBUS Player path | GenICam node(s) | Access | Range / values | Notes |
|---:|---|---|---|---|---|---|
| 1 | Region of interest | ImageFormatControl | `RegionSelector`, `Width`, `Height`, `OffsetX`, `OffsetY` | RW | `Region0`; Width 8–2080, step 8; Height 1–1212, step 1. At 2048 × 1200 ROI: OffsetX 0–32, OffsetY 0–12. | One region. |
| 2 | Image reversal | ImageFormatControl | `ReverseX`, `ReverseY` | RW | `False` / `True` |  |
| 3 | Pixel format | ImageFormatControl | `PixelFormat` | RW | U3V-CAM-GMAX4002-M: `Mono8`; U3V-CAM-GMAX4002-C: `Bayer8` |  |
| 4 | Analog gain | AnalogControl | `GainSelector`, `GainRaw` | RW | Analog gain 0–15; `GainRaw` 0–480, step 1 |  |
| 5 | Exposure | AcquisitionControl | `ExposureMode`, `ExposureAuto`, `ExposureTime` | RW | `Timed`; auto `Off` / `Once` / `Continuous`; `ExposureTime` 5–97,307,852 µs |  |
| 6 | Free running | AcquisitionControl | `AcquisitionMode`, `TriggerMode` | RW | `Continuous`; `TriggerMode=Off` |  |
| 7 | Software trigger | AcquisitionControl | `TriggerMode`, `TriggerSelector`, `TriggerSource`, `TriggerSoftware` | RW / Exec | `On`; `FrameStart`; `Software`; execute `TriggerSoftware` | 12 commands produced 12 consecutive `Mono8` frames. |
| 8 | External trigger | AcquisitionControl | `TriggerMode`, `TriggerSelector`, `TriggerSource`, `TriggerActivation` | RW | `On`; `FrameStart`; `Line1`; `RisingEdge` / `FallingEdge` | Both edges produced frames at 0.5 Hz. |
| 9 | Frame rate | AcquisitionControl | `ResultingFrameRate` | RO | 55 FPS on the tested firmware | A 300-frame `Mono8` capture measured 55.4 fps. |
| 10 | Temperature | DeviceControl | `DeviceTemperatureSelector`, `DeviceTemperature` | RW / RO | `Sensor`; °C |  |
| 11 | Find Me LED | DeviceControl | `FindMe` | Exec | Execute |  |
| 12 | Device reset | DeviceControl | `DeviceReset` | Exec | Execute |  |
| 13 | Timestamp | DeviceControl | `DeviceTimestamp`, `DeviceTimestampIncrement` | RO | 100 ns/tick |  |

## 3. Trigger & Strobe Timing

Set `TriggerMode=On`, `TriggerSelector=FrameStart`, `TriggerSource=Line1`, and select the input edge with `TriggerActivation`.

### 3.1 Trigger Signal on GMAX4002

### 3.2 ROI WV1: ROI Output Height

### 3.3 Trigger and STROBE Signals on Device Connector

A Raspberry Pi GPIO23 supplied a repeating 500 ms high / 1500 ms low signal to the `Line1` trigger input:

```bash
sudo gpioset -c gpiochip0 -t 500ms,1500ms 23=1
```

Connect GPIO23 to **Trig+** and Raspberry Pi ground to **Trig−**. The test used `Mono8`, 2080 × 1212 output, 2,000 µs exposure and continuous acquisition.

| Trigger configuration | Captured frames | Observation |
|---|---:|---|
| `FrameStart` / `Line1` / `RisingEdge` | 10 in a 20-second window | About 0.5 fps; contiguous block IDs; no bad frame |
| `FrameStart` / `Line1` / `FallingEdge` | 10 in a 20-second window | About 0.5 fps; contiguous block IDs; no bad frame |
| `AcquisitionStart` / `Line1` / `RisingEdge` | 9 in a 20-second window | About 0.5 fps between received frames; contiguous block IDs; no bad frame |


## 4. Hardware

### 4.1 Size Information

#### 4.1.1 2D Drawing

#### 4.1.2 Mechanical Drawings

### 4.2 Lens

#### 4.2.1 M12 Lens (Default)

#### 4.2.2 CS Lens (Optional)

### 4.3 I/O Connector Pinout

![I/O Connector Pinout Overview](https://raw.githubusercontent.com/INNO-MAKER/u3v-cam-imx296/main/docs/images/img-016.png)

#### 4.3.1 USB3.0 Connector

![USB3.0 Connector](https://raw.githubusercontent.com/INNO-MAKER/u3v-cam-imx296/main/docs/images/img-017.png)

**Part Number:** HC-ST-030-10B-L-Z-30-R

#### 4.3.2 Trigger/Strobe/IO Connector

![Trigger/Strobe/IO Connector Pinout](https://raw.githubusercontent.com/INNO-MAKER/u3v-cam-imx296/main/docs/images/img-018.png)

**Onboard Connector Part Number:** HR10A-7R-6P / HR10A-7R-6PB(73) / HR10A-7R-6P(73)

| PIN | Signal |
|-----|--------|
| PIN1 | GPIO_B33, Reserve |
| PIN2 | Trig + |
| PIN3 | GPIO_A33, Reserve |
| PIN4 | STROBE+ |
| PIN5 | STROBE– / GND_ISO / Trig– GND |
| PIN6 | GND |

#### 4.3.3 Trigger/Strobe/IO Cable

![Trigger/Strobe/IO Cable](https://raw.githubusercontent.com/INNO-MAKER/u3v-cam-imx296/main/docs/images/img-020.png)

**Cable Part Number:** 6-pin Hirose Connector Power & Trigger Cable, 1M  
**Connector:** HR10A-7P-6S

| Wire Color | Signal | PIN |
|-----------|--------|-----|
| White/Brown | Trigger + | PIN2 |
| Blue | STROBE+ | PIN4 |
| Yellow | STROBE– / Trigger– / GND_ISO | PIN5 |

#### 4.3.4 LED Indicators

| Color / State | Meaning |
|--------------|---------|
| Green (solid) | Power On |
| Flashing | Find Me |

### 4.4 Trigger IN Circuit Diagrams

#### 4.4.1 Trigger Circuit On Board (Internal)

![Trigger Circuit On Board](https://raw.githubusercontent.com/INNO-MAKER/u3v-cam-imx296/main/docs/images/img-021.png)

For example, VCC = 12 V, Vf = 1.25 V

There is a resistor on board (R4 = 200 Ω), so:

```
R_add = R1 – R4 = 537.5 – 200 = 337.5 Ω
```

#### 4.4.2 Trigger Circuit with Raspberry Pi 5 (External Wiring)

Raspberry Pi 5 GPIO23/GND can generate the `Line1` trigger signal.

![Trigger Circuit with Raspberry Pi 5](https://raw.githubusercontent.com/INNO-MAKER/u3v-cam-imx296/main/docs/images/img-022.png)

With libgpiod 2.x, run:

```bash
sudo gpioset -c gpiochip0 -t 500ms,1500ms 23=1
```

### 4.5 Strobe Out Circuit Diagrams

#### 4.5.1 Reference Outlet Circuit

![Strobe Out Reference Circuit](https://raw.githubusercontent.com/INNO-MAKER/u3v-cam-imx296/main/docs/images/img-024.png)

#### 4.5.2 Connection with Raspberry Pi 5

![Strobe Out Connection with Raspberry Pi 5](https://raw.githubusercontent.com/INNO-MAKER/u3v-cam-imx296/main/docs/images/img-027.png)

---

## 5. Pleora eBus Player

### 5.1 Installation Guide on Windows

#### 5.1.1 Install eBus Player

![eBus Player Installation](https://raw.githubusercontent.com/INNO-MAKER/u3v-cam-imx296/main/docs/images/img-031.png)

#### 5.1.2 Install Drivers

Find the eBus Driver Installation Tool from your application.

![eBus Driver Installation Tool](https://raw.githubusercontent.com/INNO-MAKER/u3v-cam-imx296/main/docs/images/img-033.png)

Click **Install** after the following window appears:

![eBus Driver Install Dialog](https://raw.githubusercontent.com/INNO-MAKER/u3v-cam-imx296/main/docs/images/img-034.png)

After the driver installs successfully, you can find the USB3 Vision device in Device Manager.

![Device Manager USB3 Vision Device](https://raw.githubusercontent.com/INNO-MAKER/u3v-cam-imx296/main/docs/images/img-035.png)

> **Note:** If you still cannot find the USB3 Vision device in Device Manager, follow the steps below to install the driver manually.

![Manual Driver Installation Path](https://raw.githubusercontent.com/INNO-MAKER/u3v-cam-imx296/main/docs/images/img-036.png)

The path depends on the folder where you installed your software:

```
C:\Program Files\Common Files\Pleora\eBUS SDK
```

or

```
XX:\XX\Common Files\Pleora\eBUS SDK
```

![eBUS SDK Path](https://raw.githubusercontent.com/INNO-MAKER/u3v-cam-imx296/main/docs/images/img-037.png)

#### 5.1.3 Launch eBus Player

Double-click **eBus Player** on your desktop.

![Launch eBus Player](https://raw.githubusercontent.com/INNO-MAKER/u3v-cam-imx296/main/docs/images/img-038.png)

### 5.2 Installation Guide on Linux

Tested with Raspberry Pi 5 OS (Debian Bookworm).

#### 5.2.1 Install eBus Player

Download the shared repository and install the Raspberry Pi package:

```bash
git clone https://github.com/INNO-MAKER/u3v-cam-imx296.git
cd 'u3v-cam-imx296/eBusPlayer&Aravis_PI5_Linux/ebus_for_raspberry_pi5'
sudo dpkg -i eBUS_SDK_JAI_Raspberry_Pi4_Pi5_linux-aarch64-arm-6.5.3-7155.deb
```
#### 5.2.2 Install Qt Libraries

After the eBus SDK installs, install the required Qt libraries:

```bash
sudo apt-get update
sudo apt-get install libqt5opengl5
```

> **Remark:** If you are running Trixie OS:
>
> ```bash
> echo "deb http://deb.debian.org/debian bookworm main" | sudo tee /etc/apt/sources.list.d/bookworm.list
> sudo apt update
> sudo apt install -t bookworm libavcodec59 libavformat59 libavutil57 libswscale6 libswresample4
> ```
>
> After installation, clean up:
>
> ```bash
> sudo rm /etc/apt/sources.list.d/bookworm.list
> sudo apt update
> ```

#### 5.2.3 Launch eBus Player

```bash
cd /opt/jai/ebus_sdk/linux-aarch64-arm/bin
sudo ./eBUSPlayerJAI
```

### 5.3 Open U3V-CAM-GMAX4002 via eBus Player

The following steps apply to both Linux and Windows.

#### 5.3.1 Select Device

Plug the USB cable into the computer and launch eBus Player.

Click **Select/Connect**, choose the connected camera, then click **OK**. The tested U3V-CAM-GMAX4002-M sample appeared as `U3V2080-55GM` with serial number `0A512E1D`.


#### 5.3.2 Set Mode

Click **Device Control**, choose **Guru** from Visibility.

**DEVICE Control → Guru**

![eBus Player Guru Mode](https://raw.githubusercontent.com/INNO-MAKER/u3v-cam-imx296/main/docs/images/img-040.png)

---

## 6. Key Function Operation Guide

### 6.1 Free Running Mode

![Free Running Mode](https://raw.githubusercontent.com/INNO-MAKER/u3v-cam-imx296/main/docs/images/img-041.png)

1. Set **TriggerMode** to **Off**
2. Click **Play**

### 6.2 Software Trigger

#### 6.2.1 Circuit Routing

No external trigger wiring is required.

#### 6.2.2 eBus Player Operation

1. Set **AcquisitionMode** to **Continuous**.
2. Set **TriggerMode** to **On**.
3. Set **TriggerSelector** to **FrameStart**.
4. Set **TriggerSource** to **Software**.
5. Click **Play** to start acquisition.

#### 6.2.3 Start Software Trigger

Execute **TriggerSoftware** once for each frame. With firmware `FRM2026_1013`, 12 commands produced 12 consecutive 2080 × 1212 `Mono8` frames, with no timeout or bad frame.

#### 6.2.4 FallingEdge / RisingEdge

### 6.3 Hardware Trigger

#### 6.3.1 Circuit Routing

Follow Chapter 4.4 & 4.5 for circuit routing.

#### 6.3.2 eBus Player Operation

![Hardware Trigger eBus Player Setup](https://raw.githubusercontent.com/INNO-MAKER/u3v-cam-imx296/main/docs/images/img-045.png)

1. **Trigger Mode:** On
2. **TriggerSelector:** FrameStart
3. **TriggerSource:** Line1
4. **TriggerActivation:** RisingEdge or FallingEdge, matching the input signal
5. Click **Play**

#### 6.3.3 Run Hardware Trigger Source

For the tested 0.5 Hz input, use Raspberry Pi 5 GPIO23 and libgpiod 2.x:

```bash
sudo gpioset -c gpiochip0 -t 500ms,1500ms 23=1
```

This holds GPIO23 high for 500 ms and low for 1500 ms, repeating until `Ctrl+C`. See Chapter 3.3 for the captured frame result.

#### 6.3.4 FallingEdge / RisingEdge

You can also select **FallingEdge** or **RisingEdge** from **Trigger Activation**.

Refer to [Chapter 3](#3-trigger--strobe-timing) for details.

---

## 7. Aravis

### 7.1 About Aravis

Aravis is an open-source software library for industrial vision cameras. It is widely used in robotics, industrial automation, scientific imaging, and research because of its reliability, speed, and excellent GenICam compliance.

Aravis is a lightweight, open-source vision library built on GLib/GObject, designed for high-performance video streaming from GenICam-compliant industrial cameras. It runs on Linux, macOS, and Windows.

| Category | Key Features |
|----------|-------------|
| Core Functionality | Implements GenICam standard for camera discovery, control, and image acquisition. Supports GigE Vision and USB3 Vision cameras. Works with many major brands (Basler, Allied Vision, FLIR, JAI, The Imaging Source, Dalsa, Smartek, etc.). |
| Protocol Support | Full GigE Vision 1.x and 2.x support (including GVSP packet resend and leader/trailer). USB3 Vision support. Multiple cameras can stream simultaneously on the same host. |
| Tools & Viewers | **arv-viewer**: GTK-based viewer with live display, histogram, ROI control, register inspection, and GenICam feature tree. **arv-fake-camera**: GigE Vision camera emulator for testing without real hardware. Command-line tools: `arv-tool`, `arv-register-viewer`, etc. |
| Integration | GStreamer plugin (`aravissrc`) for easy integration into multimedia pipelines (OpenCV, ROS, etc.). ROS 1 and ROS 2 drivers available (`camera_aravis` package). Python bindings via GObject introspection. |
| Performance | Zero-copy buffer handling when possible. Highly optimized for low latency and high frame rates. Supports jumbo frames, packet size tuning, and real-time kernel optimizations. |
| Build & Dependencies | Minimal dependencies: glib2, libxml2, zlib. Optional: libusb-1.0 (USB3 Vision), GTK4 (viewer), GStreamer, libnotify, etc. Can be compiled with Meson or CMake. |
| License & Community | Licensed under LGPL v2.1+, allowing use in both open-source and proprietary projects. Active community; contributions (code, bug reports, camera donations) are welcome. |

**Official repository:** https://github.com/AravisProject/aravis

### 7.2 Aravis Install Guide

You can refer to the link below for the latest version. We use aravis-0.8.35 on Raspberry Pi 5 for our demo.

https://aravisproject.github.io/aravis/aravis-stable/building.html#installing-aravis

#### 7.2.1 Download Source Code

Download from the shared repository and extract:

```bash
git clone https://github.com/INNO-MAKER/u3v-cam-imx296.git
cd 'u3v-cam-imx296/eBusPlayer&Aravis_PI5_Linux/aravis_for_raspberry_pi5'
tar -xf aravis-0.8.35.tar.xz
cd aravis-0.8.35
```
Install dependencies before building (Raspberry Pi Trixie OS):

```bash
sudo apt install libxml2-dev
sudo apt install libglib2.0-dev
sudo apt install gettext
sudo apt install gobject-introspection libgirepository1.0-dev \
    libgtk-3-dev \
    libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev
```

Build and install:

```bash
meson setup build
ninja -C build
sudo ninja -C build install
```

> **Note:** If you see errors during `meson setup build`:
>
> **(1)** The build can be configured at any time using `meson configure` in the build directory. On some platforms (like Ubuntu), you may need to configure the dynamic linker (ld):
>
> ```bash
> sudo ldconfig
> ```
>
> Install dependencies on Ubuntu 20.04:
>
> ```bash
> sudo apt install libxml2-dev libglib2.0-dev cmake libusb-1.0-0-dev gobject-introspection \
>     libgtk-3-dev gtk-doc-tools xsltproc libgstreamer1.0-dev \
>     libgstreamer-plugins-base1.0-dev libgstreamer-plugins-good1.0-dev \
>     libgirepository1.0-dev gettext
> ```
>
> **(2)** To reconfigure the build, check and install missing libraries, then re-run:
>
> ```bash
> sudo meson setup --reconfigure build
> sudo meson setup --wipe build
> ```

### 7.3 Launch Aravis

After installation:
```bash
arv-viewer-0.8
```

### 7.4 Aravis Key Parameters

1. Device Information
2. Region Size / Resolution
3. Save snapshot
4. Rotate Image to the Right
5. Flip Image Horizontally
6. Flip Image Vertically
7. Frame Rate, Exposure, Gain

---

## 8. Software Description

### 8.1 INNO-MAKER U3V SDK for Windows

The [INNO-MAKER U3V SDK](https://github.com/INNO-MAKER/u3v-cam-imx296/tree/main/InnoMaker_SDK) is shared across INNO-MAKER U3V cameras. Version 2.3.2 is provided for Windows 10/11 x64 in two packages:

| Package | Contents |
|---|---|
| `u3v-sdk-2.3.2-windows-x64.zip` | C/C++ SDK, `u3v_viewer.exe`, `u3v_cam.dll`, headers, import library and capture examples |
| `u3v-sdk-2.3.2-python-windows-x64.zip` | Python 3.8+ `u3v_cam` package for Windows, with capture and viewer examples |

Both packages use the same native camera library. The SDK supports camera discovery, image acquisition, ROI, exposure, gain and trigger control. Use the GMAX4002 node values in [Chapter 2](#2-ebus-player-node-map--genicam-parameters) and the trigger information in [Chapter 3](#3-trigger--strobe-timing) when configuring this camera.

### 8.2 Installation and Documentation

1. Download and extract the package for your development environment from the [shared SDK directory](https://github.com/INNO-MAKER/u3v-cam-imx296/tree/main/InnoMaker_SDK).
2. For the C/C++ package, follow `WINUSB_DRIVER_INSTALL.md` to install the bundled WinUSB driver, then launch `bin\u3v_viewer.exe` or run an example in `examples/`.
3. For the Python package, run `install_deps.bat` in the extracted directory, then use `run_basic_capture.bat` or `run_viewer.bat`.

See the shared SDK's [delivery overview](https://github.com/INNO-MAKER/u3v-cam-imx296/blob/main/InnoMaker_SDK/DELIVERY_OVERVIEW.md) and [DLL usage guide](https://github.com/INNO-MAKER/u3v-cam-imx296/blob/main/InnoMaker_SDK/DLL_USAGE.md) for the API and deployment details.

## 9. Packing List

## 10. Download

### 10.1 Software

- [Pleora eBUS and Aravis packages](https://github.com/INNO-MAKER/u3v-cam-imx296)
- [INNO-MAKER shared U3V SDK for Windows](https://github.com/INNO-MAKER/u3v-cam-imx296/tree/main/InnoMaker_SDK)
- [GMAX4002 sensor specifications](https://gpixel.com/en/pro_details_1171.html)
