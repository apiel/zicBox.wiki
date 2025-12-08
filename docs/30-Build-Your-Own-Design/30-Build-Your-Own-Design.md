
The zicBox community has been growing — and lately, more people are not just using existing builds but creating their **own designs**.  
Building your own version means working with both **hardware** and **software**, and zicBox was made to give you the flexibility to do just that.

## Supported Platforms

zicBox currently runs on:

- **Raspberry Pi Zero 2W**
- **Raspberry Pi 3 & 4**
- **Desktop (Linux)**
  
There are also [**experiments with ESP32**](https://github.com/apiel/zicEsp32), and ongoing refactoring to extract an independent **audio library** that can run on microcontrollers as well.  
Optimizing for MCUs is challenging — limited RAM and the lack of full floating-point support make things tricky compared to the RPi, which has more memory and processing power.

> 💡 If you want to target an MCU, prefer boards that handle floating point efficiently, such as the **ESP32-P4**.


### Desktop Development

🖥️ Development is primarily done on **Linux desktop**, which is the most convenient environment to start.  
Before deploying on the Raspberry Pi, it’s recommended to first **build and test on desktop**.  
That’s how all development is done here:  
90% of the time is spent developing and testing on desktop, and once stable, it’s cross-compiled and uploaded to the Pi.

zicBox also runs on **Windows via WSL**, though Mac support is currently unknown.

For ESP32 development, the process is similar — development is done on desktop using **SDL to simulate** the display and hardware (buttons, encoders, DAC, etc.), which makes iteration much faster. Because microcontrollers are more limited, testing on the real device is still essential to ensure performance and stability.

## Displays & Rendering

A common question is about supported display.

- On **desktop**, zicBox uses **SDL** for rendering. This is fine for development purpose and testing but inefficient on low-power devices.  
- On **Raspberry Pi**, it runs **without X server**, rendering directly to the **Linux framebuffer** (this supports **DSI** displays and likely **HDMI**, though untested).
- SPI displays are supported — currently drivers exist for **ST7789**.
- On **ESP32**, there are versions for **monochrome displays** (e.g. SSD1306, SH1107), it should also be usuable on RPi.

On **x86 platforms**, zicBox assumes you’re running the application in **desktop mode**.  
Under the hood, it automatically uses **SDL** for rendering, allowing the interface to display directly in your desktop environment.

On **Raspberry Pi**, the default behavior is to render directly to the **Linux framebuffer**.  
If you prefer to render to an **SPI display**, you can specify it in the configuration by setting: `"renderer": "ST7789"`. To render in **desktop mode** (not recommended), you’ll need to modify the **Makefile** and enable **SDL** during the build process.


## Framework Architecture

The zicBox framework is designed with multiple layers for flexibility and reuse:

### Core & Shared Code
- Low-level **audio** and **utility helpers** (shared across Linux and MCU versions)
- **Drawing library** for graphics primitives (also shared)

### Platform-Specific Layers
- For **ESP32**, everything above the shared layer is implemented in **C++ with ESP-IDF**.  
- For **Linux** (RPi & desktop), zicBox uses a **plugin-based modular system** for both **audio** and **UI**.

### Plugin System
All major features are built as **plugins** that follow a defined interface, so you can mix and match them to create your own builds.

Plugin categories include:
- **Audio plugins**
- **UI component plugins**
- **Controller plugins**

Each design is described using a large **JSON configuration file**, which defines tracks, plugins, and the user interface.

Because these files can get complex, it’s often better to **generate them programmatically**.  
You can use any language — for example:
- **TypeScript + JSX** (used here)
- **Lua**
- **Python**
- ...
- Or even pure **C++**, bypassing JSON entirely

## UI & Audio Separation

zicBox is built around a **clear separation between audio and UI**, allowing deep customization.  
You can:
- Use the **default UI engine** (lightweight and portable)  
- Or integrate your own, such as **LVGL** or another favorite UI framework.

The system includes:
- A **multithreaded audio engine**, distributing tracks across CPU cores for maximum performance  
- A lightweight **UI view system**, with hardware input (encoders, buttons, etc.) forwarded to manage both UI and audio interactions.

## Get Started

To get started 🚀, it’s best to begin by exploring an **existing project** — for example, the **Pixel** build.  
This will help you understand how zicBox projects are structured and how the configuration system works.

### 1. Setup

Before building or running the application, install the required development packages:

```sh
sudo apt-get update
sudo apt-get install -y \
    build-essential \
    libsndfile1-dev \
    libasound2-dev \
    libsfml-dev
```

We use TypeScript to generate the config file.
Make sure you have **Node.js** installed on your system: 

```sh
sudo apt-get install npm
```

After cloning the repository for the first time, install the dependencies:

```sh
npm install
```

### 2. Build the Configuration

To generate the configuration files for the Pixel project, run:

```sh
npm run build:pixel
```

Or, if you want **hot reloading** while editing:

```sh
npm run dev:pixel
```

### 3. Run the Application

Once the configuration is built, launch the application (in another terminal if you’re using dev mode):

```sh
make
```

The **Zic Pixel UI** should now be visible.  
You can interact with it using your **keyboard and mouse** to simulate buttons and encoders:

```
Q W E R
A S D F
Z X C V
```

Use your **mouse wheel** and scroll over an encoder value on the screen to simulate turning an encoder.

### 4. Edit and Reload

Try editing something to see how changes are reflected in real time.

Open the file:

```
config/pixel/ui/constants.ts
```

Change the color value of `ColorTrack1`, save the file, and if you’re running in **dev mode**, it should **automatically reload** — showing the updated color instantly.

### 5. Understanding the Structure

Now that you’ve seen how things update, here’s what’s happening:

- The **TypeScript files** in `config/pixel/` are used to **generate JSON configuration files**.  
- These JSON files are then **loaded by zicBox** to configure the **UI** and **audio tracks**.

For example:  
- The audio setup is defined in `config/pixel/audio/index.ts`  
- The UI layout is defined in `config/pixel/ui/`  

The UI code looks similar to HTML, but it’s **not web-based** — there’s **no HTML, CSS, or DOM events**.  
It’s a purely static layout definition that zicBox uses to build the interface views and place components.

### 6. Choose Your Own Approach

Once you’re comfortable, you can decide how you want to define your builds:

- Continue using **TypeScript** to generate your configuration
- Use **another language** like **Lua**, **Python**, or whatever you are familiar to generate JSON  
- Or **bypass JSON entirely** and define everything directly in **C++**

> 💡 In the future, an example project written entirely in C++ will be provided — although using configuration files will likely remain the most convenient approach.



# 31 WSL Development Environment

This guide covers setting up a Windows + WSL2 development environment for ZicBox, enabling:
- Local x86 testing with audio via WSLg
- ARM64 cross-compilation for Raspberry Pi Zero 2W
- Fast iteration without deploying to hardware

## Prerequisites

- Windows 10/11 with WSL2 (Ubuntu 22.04+ recommended)
- WSLg enabled (automatic in recent Windows 11 / WSL updates)
- Node.js 18+ (for TypeScript config generation)

## WSL2 Setup

### 1. Install Required Packages

```bash
# Core build tools
sudo apt update
sudo apt install -y build-essential git

# Audio libraries (x86)
sudo apt install -y libasound2-dev libsndfile1-dev

# Graphics (for local SFML UI)
sudo apt install -y libsfml-dev

# Audio utilities (for WSLg audio routing)
sudo apt install -y pulseaudio-utils alsa-utils libasound2-plugins
```

### 2. Configure ALSA → PulseAudio Bridge (WSLg Audio)

WSLg provides PulseAudio at `/mnt/wslg/PulseServer`. Configure ALSA to route through it:

```bash
# Create ~/.asoundrc
cat > ~/.asoundrc << 'EOF'
pcm.!default { type pulse }
ctl.!default { type pulse }
EOF
```

Verify audio works:
```bash
pactl info  # Should show "Server Name: pulseaudio"
```

### 3. Create Missing Data Folders

```bash
cd /mnt/e/zicBox  # or your workspace path
mkdir -p data/audio/er1
mkdir -p data/workspaces/pixel/default
```

## Building & Running Locally (x86)

### Build Configuration

```bash
npm install           # Install TypeScript dependencies
npm run build:pixel   # Generate config.json from TypeScript
```

### Build x86 Binary + Plugins

```bash
make                  # Builds ./build/x86/zic and plugins
```

### Run Locally

```bash
./build/x86/zic       # Launches SFML window with audio
```

**Expected warnings (safe to ignore in WSL):**
- `can't open /dev/gpiomem` – No GPIO in WSL
- `Failed to open wpa_supplicant.conf` – No WiFi config needed
- Missing clip files – Normal for fresh start

## ARM64 Cross-Compilation (for Raspberry Pi)

### 1. Install ARM64 Cross-Compiler

```bash
sudo apt install -y g++-aarch64-linux-gnu
```

### 2. Add ARM64 Package Architecture

```bash
sudo dpkg --add-architecture arm64

# Add Ubuntu ports repository for ARM64 libs
sudo tee /etc/apt/sources.list.d/arm64-ports.list << 'EOF'
deb [arch=arm64] http://ports.ubuntu.com/ubuntu-ports noble main restricted universe multiverse
deb [arch=arm64] http://ports.ubuntu.com/ubuntu-ports noble-updates main restricted universe multiverse
EOF

sudo apt update
```

### 3. Install ARM64 Libraries

```bash
sudo apt install -y libsndfile1-dev:arm64 libasound2-dev:arm64
```

### 4. Build for ARM64

```bash
# Build a single plugin
aarch64-linux-gnu-g++ \
  -DPLUGIN_INCLUDE=\"SynthMultiEngine.h\" \
  -shared -fPIC -O3 \
  -I. -Ilibs \
  -L/usr/lib/aarch64-linux-gnu \
  plugins/audio/SynthMultiEngine.cpp \
  -o build/pixel_arm64/libs/audio/libzic_SynthMultiEngine.so \
  -lsndfile

# Or use makefile (requires zicOs toolchain for full build)
make buildPi
```

## Plugin Development Workflow

### Fast Iteration Cycle

1. **Edit plugin** (e.g., `plugins/audio/MultiEngine/FmEngine.h`)
2. **Test locally** (x86 build, no audio hardware needed for parameter testing)
3. **Cross-compile** for ARM64
4. **Deploy** single `.so` file to Pi
5. **Restart** zicBox service on Pi

### Build Single Plugin (x86)

```bash
g++ -DPLUGIN_INCLUDE=\"SynthMultiEngine.h\" \
  -shared -fPIC -O3 \
  -I. -Ilibs \
  plugins/audio/SynthMultiEngine.cpp \
  -o build/x86/libs/audio/libzic_SynthMultiEngine.so \
  -lsndfile
```

## Troubleshooting

### No Audio in WSL

1. Check PulseAudio server: `pactl info`
2. Verify `.asoundrc` exists with pulse config
3. Install `libasound2-plugins` for ALSA-Pulse bridge

### ALSA "Unknown PCM default" Error

The `.asoundrc` file is missing or incorrect. Recreate it:
```bash
echo 'pcm.!default { type pulse }' > ~/.asoundrc
echo 'ctl.!default { type pulse }' >> ~/.asoundrc
```

### ARM64 Library Not Found

Ensure ports.ubuntu.com is configured for arm64 architecture:
```bash
cat /etc/apt/sources.list.d/arm64-ports.list
```

### "undefined symbol" on Pi

Missing library in link step. Add required `-l` flags:
```bash
-lsndfile   # For sf_open, sf_read, etc.
-lasound    # For ALSA functions
```

## Project Structure Reference

```
zicBox/
├── build/
│   ├── x86/              # Desktop build output
│   │   ├── zic           # Main executable
│   │   └── libs/audio/   # x86 plugin .so files
│   └── pixel_arm64/      # ARM64 build output
│       └── libs/audio/   # ARM64 plugin .so files
├── plugins/
│   └── audio/
│       ├── SynthMultiEngine.cpp/.h
│       └── MultiEngine/
│           ├── FmEngine.h
│           ├── AdditiveEngine.h
│           └── ...
├── config/
│   └── pixel/            # TypeScript config source
├── config.json           # Generated UI/audio config
└── data/
    ├── audio/            # Sample files, wavetables
    └── workspaces/       # Saved presets
```
