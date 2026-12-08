# DACSpec

**DACSpec** is a desktop app for spectroscopy in high-pressure experiments with the diamond anvil cell (DAC). It brings the routine analysis steps of a beamtime or lab session into one program:

- **Pressure calibration:** fit the ruby R1/R2 fluorescence lines, or use the high-frequency edge of the diamond Raman band, and get the pressure.
- **Raman analysis:** subtract the background, find peaks and fit them with Gaussian, Lorentzian, pseudo-Voigt or Voigt profiles. Then rank reference spectra from your own library against the measured spectrum.
- **Compression series:** stack many spectra or show them as a heatmap, and follow how each peak shifts with pressure.
- **Spectra from figures:** extract a spectrum from a published figure image. OCR reads the axis values.

DACSpec runs on Windows, macOS and Linux with nothing to install. Results can be exported as CSV files and high-resolution figures.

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

Read them online:

- [User manual](https://hjh90-gorogoro.github.io/DACSpec-releases/manual/MANUAL_KO.html): every tab, explained in full.
- [Tutorial](https://hjh90-gorogoro.github.io/DACSpec-releases/manual/TUTORIAL_KO.html): step by step, with screenshots.

To read them offline, download `MANUAL_KO.html` and `TUTORIAL_KO.html` from the **Assets** of the [latest release](../../releases/latest) and open them in a web browser. Each file is self-contained, pictures included.
