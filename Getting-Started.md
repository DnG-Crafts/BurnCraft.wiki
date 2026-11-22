# Getting Started

## 1. Install

BurnCraft is currently built from source. It runs on **Windows** 10 and 11, **macOS** and **Linux** (tested on Ubuntu 22.04).

1. Install **Rust** from [rustup.rs](https://rustup.rs) (1.88 or newer).
2. Install the build tools for your system:
   - **Windows:** the *Desktop development with C++* workload from the Visual Studio Build Tools.
   - **macOS:** the Xcode command line tools: `xcode-select --install`.
   - **Ubuntu / Debian:** `sudo apt install build-essential pkg-config libudev-dev libclang-dev libxkbcommon-dev libv4l-dev`. To use a USB laser without root, also run `sudo usermod -aG dialout $USER`, then restart the computer.
3. Download the BurnCraft source, open a terminal in its folder and run:

   ```bash
   cargo run --release -p burncraft
   ```

   The first build takes a few minutes. Afterwards the program is at `target/release/burncraft.exe` (Windows) or `target/release/burncraft` (macOS and Linux), and you can run it directly or make a shortcut to it.

   On **macOS**, run `sh scripts/macos-app.sh` instead to get **BurnCraft.app** (in `target/release`): drag it to Applications and open it like any other app, without a Terminal window.

   On **Linux**, `sh scripts/linux-install.sh` builds it and adds BurnCraft to the applications menu with its icon (`--remove` takes it out again).

## 2. Add your laser

BurnCraft starts with no machines. On the first run the **Devices** window opens by itself; later, open it with the **Devices** icon on the top toolbar or the **Devices** button in the Laser panel (which shows **Add your laser…** until a machine is added).

1. Open **Devices**.
2. If the laser is plugged in by USB and switched on, click **Find My Laser**. BurnCraft checks each port, lists the lasers it finds, and **Add Machine** sets one up with the right port and baud rate (and, for GRBL, the work area the controller reports).
3. Otherwise click **Create Manually** and follow the steps:
   - **Controller:** *Ruida* for most CO2 lasers, *GRBL* (or Marlin / Smoothieware) for diode lasers and hobby machines, or *Galvo* for fiber/UV markers.
   - **Connection:** for Ruida, *Ethernet* (enter the controller's IP address, e.g. `192.168.1.100`, and click **Check connection**) or *USB*. For G-code machines, the serial port and baud rate.
   - **Name**, **work area** (bed size) and **speed units** (mm/s for CO2, mm/min for diode), then the **origin** (which corner is the machine's home).
4. If the maker of your laser supplies a **`.lbdev` device file** (for example LaserPecker), click **Import…** instead (`.lbzip` bundles work too) - the work area, baud rate, start G-code and macros are filled in for you.

See [[Machines and Devices]] for every setting.

## 3. Connect

In the **Laser** panel (bottom right), pick your machine and click **Connect**. The status line shows *Ready* once it's talking to the laser. The **Move** tab (top right) then shows the head position and lets you jog it.

## 4. Your first job: a test square

1. Choose the **Rectangle** tool on the left (or press `R`) and drag out a square on the bed.
2. Click a colour in the **palette** at the top of the Cuts / Layers panel (top right) - this puts the square on that layer.
3. In **Cuts / Layers** (top right) set the layer's **Mode** to *Line*, and set a low **Speed** and **Power** for a score line (for example 100 mm/s and 15 % on a CO2 laser).
4. Press **Alt+P** to **Preview**: check the path and the estimated time.
5. Put scrap material on the bed, focus the laser, and click **Frame** in the Laser panel. The head traces the job's outline with the laser off, so you can check it's on the material.
6. Click **Start** and confirm.

Next, read [[The Workspace]] for a tour of the screen, or [[Layers and Cut Settings]] to learn what every setting does. Before your first real project, run a **material test** (Tools → Material Test…) to find good settings for your material - see [Makers and Generators](Makers-and-Generators#test-patterns).
