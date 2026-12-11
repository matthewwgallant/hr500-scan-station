# HR500 Scan Station

A free scan app for the **Kodak HR500 Plus** film scanner on a Windows 10 or 11 PC.

**Beta 6.** It has only been used on one HR500 so far, its maker's. This page is for the first few owners trying it.

**[Download the latest Setup](https://github.com/matthewwgallant/hr500-scan-station/releases/latest)**

## What it does

- Scans 35 mm strips (Halse strip gate), 120 film (Halse 120 gate), mounted slides and 70 mm.
- Finds the frames by itself, or lets you move the film by hand.
- Has its own color, black-and-white and slide looks, with an Edit view for color, density and crop.
- Removes dust: infrared for color film and slides, Speck for black-and-white film.
- Needs no Kodak software, Kodak files or dongle.

## What you need

- A Kodak HR500 Plus.
- A 64-bit Windows 10 or 11 PC with administrator rights.
- A SCSI card with a working driver. The LSI 20320IE is the one known to work.
- A serial port (or USB-to-serial adapter) for the strip gate or slide drive.
- About 1 GB for the app, plus room for scans.

## Install

1. Download `HR500.Scan.Station.Setup.exe` from the [latest release](https://github.com/matthewwgallant/hr500-scan-station/releases/latest).
2. Double-click it. If Windows says "Windows protected your PC", click **More info**, then **Run anyway**. Windows says that because the app isn't signed.
3. Click **Yes**, then **Install**. The guide opens when it's done: SCSI card, calibration, first scan.

When a new version comes out, the app tells you and installs it with one click. Your rolls and settings stay.

## Before your first scan

- Close SAM, DP2 and the Kodak app. Only one program can use the scanner at a time.
- Take the strip gate **off** before you calibrate.
- Use film you can scan again some other way.

## Tell us how it went

Open an [issue](https://github.com/matthewwgallant/hr500-scan-station/issues): what worked, what didn't, your Windows version and your SCSI card. Good news helps too.

If something failed, add the newest log files from `C:\HR500 Scan Station\logs` and `C:\HR500 Scan Station\scanner\logs`. Issues are public, so look through the logs first. They can show folder names and your PC's network address.

## Terms

Free to use and to share. Not for sale. No warranty. See the [terms](TERMS.txt). The app's code is private, so this page holds only the download.

Made by Matthew Gallant. Not made by, connected with or supported by Kodak or Halse.
