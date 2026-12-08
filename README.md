# DACSpec

Desktop app for high-pressure (diamond anvil cell) spectroscopy:

- **Image / Extraction:** extract a spectrum from a figure image (OCR reads the x axis).
- **Ruby pressure:** fit the ruby R1/R2 lines and calculate pressure.
- **Diamond edge:** pressure from the diamond Raman edge.
- **Raman fitting:** baseline, peak finding and peak fitting.
- **Raman matching:** rank reference spectra against a measured spectrum.
- **Stack / Heatmap:** stack many spectra and follow peaks with pressure.

This repository holds the downloads only. The source code is not published here.

## Download

Open the [latest release](../../releases/latest) and download the file for your system (under **Assets**):

| System | File | How to start |
|---|---|---|
| Windows 10/11 (64-bit) | `DACSpec-<version>-windows-x64.exe` | Double-click. If SmartScreen warns, choose **More info → Run anyway**. |
| macOS 12+, Apple silicon (M1 and later) | `DACSpec-<version>-macos-arm64.zip` | Unzip, then right-click **DACSpec.app → Open** the first time (the app is not notarized by Apple). |
| macOS 12+, Intel | `DACSpec-<version>-macos-x64.zip` | Same as above. |
| Linux (glibc 2.35+, e.g. Ubuntu 22.04+) | `DACSpec-<version>-linux-x64.tar.gz` | `tar xzf` it, then run `./DACSpec`. |

Nothing to install: each file contains everything, OCR included. The Windows and Linux files unpack themselves to a temporary folder on every start, so they take a few seconds to open.

For the Raman matching tab, choose your reference library folder in the tab (it is remembered), or put a `raman_library` folder next to `DACSpec.exe` / `DACSpec.app`.

## Manual (Korean)

- `MANUAL_KO.html`: the full user manual, tab by tab.
- `TUTORIAL_KO.html`: a step-by-step tutorial with screenshots.

Download them from the **Assets** of the [latest release](../../releases/latest) (or from the [`manual`](manual) folder here) and open them in a web browser. Each file is self-contained, pictures included, so it works offline. GitHub shows the HTML source if you click the file in this repository, so download it instead.
