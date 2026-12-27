# Radar Tools

All the tools in one plug-in.

**English** · [Português](README.pt.md) · [Download](download) · [Manual in PDF](manual/Radar-Tools-Manual-EN.pdf)

![Radar Tools](images/screen-radar.png)

## Install and use, in short

1. Download [`Radar-Tools-Setup.exe`](download/Radar-Tools-Setup.exe?raw=true), close EuroScope and open the installer. Choose the **Plugins** folder of the package of your vACC.
2. Open EuroScope: **OTHER SET** > **Plug-ins...** > **Load** > **Radar-Tools.dll**. In the same window, move your displays to the list **Allowed to draw on types**.
3. Close and open EuroScope once. The windows open from **Shortcut...**, in the top bar.

## Introduction

### What it is

**Radar Tools** is the plug-in of LPPC Tools on its own: all the lists, windows and alerts in one file, for any airport and any vACC. If you control at Faro, use the project **LPPC-Tools** instead: it has the same plug-in with the maps, the font and the profiles.

### What it is for

- Have everything with only one file to install.
- Open only the windows you need.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in the folder [`download`](download). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`Radar-Tools-Setup.exe`](download/Radar-Tools-Setup.exe?raw=true) | Installer. This is the easiest way. |
| [`Radar-Tools.zip`](download/Radar-Tools.zip?raw=true) | The plug-in, this manual and the licences, to copy by hand. |
| [`Radar-Tools.dll`](download/Radar-Tools.dll?raw=true) | Only the plug-in. |

### With the installer

1. Close EuroScope.
2. Open **Radar-Tools-Setup.exe**. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends.

### By hand

1. Close EuroScope.
2. Copy **Radar-Tools.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### Loading the plug-in in EuroScope

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **Radar-Tools.dll**.
3. Click **Radar Tools** in the list at the top. Below it, move the displays where you want to see it (for example, **Standard ES radar screen**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** close EuroScope and install over it, or replace **Radar-Tools.dll** with the new one. The positions of the windows are kept.

**To remove:** in **OTHER SET** > **Plug-ins...**, select **Radar Tools**, press **Unload** and delete the file. EuroScope goes back to what it was: none of its files are changed.

### Which airport

The plug-in works with the airport of your callsign: with `LPPT_TWR` it is Lisbon, with `EGLL_GND` it is Heathrow. If the callsign does not tell (at a centre, for example), it uses the airport of the active runway in EuroScope.

To choose by hand, type `.LFRAIRPORT` and the ICAO code, for example `.LFRAIRPORT EGLL`. `.LFRAIRPORT` alone goes back to automatic.

## On the radar

### The radar with Radar Tools

![The radar with Radar Tools](images/screen-radar-numbered.png)

## Step by step

### First time

1. Open EuroScope. **Loaded** appears in the **INFO** tab of the Message Window.
2. Close and open again: the labels now use the radar font.
3. Press **Shortcut...**, in the top bar, to open the windows you want.

### Working

1. Click an aircraft: the Extended Label opens and you can write to it.
2. The mouse wheel zooms. Over a list, it scrolls the list.
3. <kbd>F11</kbd> changes the radar to full screen and back.

> [!NOTE]
> Each tool has its own manual, in its own project.

## Commands

| Command | What it does |
|---|---|
| `.LFRDEP` | Departure List. |
| `.LFRSECT` | Sector List. |
| `.LFRETWR` | ETWR List. |
| `.LFRTML` | Traffic Management List. |
| `.LFRUNC` | Uncontrolled List. |
| `.LFRLOST` | Lost List. |
| `.LFRCLOCK` | Clock. |
| `.LFREXT` | Extended Label. |
| `.LFRSENSOR` | Sensor Status. |
| `.LFRPOS` | Positions online. |
| `.LFR2ND` | Second radar. |
| `.LFRMSG` | Message Window. |
| `.LFRMET` | METAR and TAF. |
| `.LFRNOTAM` | NOTAM button. |
| `.LFRSEQ` | Runway strips. |
| `.LFRARR` | DEP / ARR List. |
| `.LFRTIMER` | Timer. |
| `.LFRTRF 315` | Aircraft beyond range, up to FL315. |
| `.LFRSTCA` | Conflict alert for VFR. |
| `.LFRAIRPORT XXXX` | Chooses the airport. |
| `.LFRTIDY` | Arranges the windows of the ground radar. |
| `.LFRHELP` | Shows all the commands. |

## If something goes wrong

| Problem | What to do |
|---|---|
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/Radar-Tools/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `mod199.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh Radar-Tools
```

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
