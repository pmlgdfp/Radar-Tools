# Radar Tools

All the tools in one plug-in.

**English** · [Português](README.pt.md) · [Download](https://github.com/pmlgdfp/Radar-Tools/releases/latest) · [Manual in PDF](manual/Radar-Tools-Manual-EN.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Radar-Tools/total?label=downloads)

![Radar Tools](images/screen-radar.png)

## Install and use, in short

1. Download [`Radar-Tools-Quick.exe`](https://github.com/pmlgdfp/Radar-Tools/releases/latest/download/Radar-Tools-Quick.exe), close EuroScope and double-click it. It installs everything by itself.
2. Open EuroScope: it is already on.
3. Close and open EuroScope once. The windows open from **Shortcut...**, in the top bar.

There is also the normal installer, the `.zip` and the single files: see [Installation](#installation).

## For the package of a vACC

Everything in one file, with no installer: [**Radar-Tools-codigo.zip**](https://github.com/pmlgdfp/Radar-Tools/raw/main/download/Radar-Tools-codigo.zip). It has `Radar-Tools.dll`, the only thing that the package needs, its code and a read-me. The code can also be seen here, in [`src`](src).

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

Everything is on the project page, in [Releases](https://github.com/pmlgdfp/Radar-Tools/releases/latest). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`Radar-Tools-Quick.exe`](https://github.com/pmlgdfp/Radar-Tools/releases/latest/download/Radar-Tools-Quick.exe) | Quick. Double-click it and it is done: it finds EuroScope, installs the tool and switches it on. Double-click it again to take it out. |
| [`Radar-Tools-Setup.exe`](https://github.com/pmlgdfp/Radar-Tools/releases/latest/download/Radar-Tools-Setup.exe) | Normal. Installer where you choose the folder. |
| [`Radar-Tools.zip`](https://github.com/pmlgdfp/Radar-Tools/releases/latest/download/Radar-Tools.zip) | The plug-in, this manual and the licences, to copy by hand. |
| [`Radar-Tools.dll`](https://github.com/pmlgdfp/Radar-Tools/releases/latest/download/Radar-Tools.dll) | Only the plug-in. |

### The quick way

1. Close EuroScope.
2. Double-click **Radar-Tools-Quick.exe** and accept the permission request of Windows. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. When it says **Done**, open EuroScope: **Radar Tools** is already on in every profile of the package of your vACC.

> [!TIP]
> To take it out, open **Radar-Tools-Quick.exe** again and answer **Yes**. If the vACC sends a new package and the tool no longer appears, open it too: it switches the tool on again.

### The normal way, with the installer

1. Close EuroScope.
2. Open **Radar-Tools-Setup.exe**.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends. Then load the plug-in in EuroScope, as shown below.

### By hand

1. Close EuroScope.
2. Copy **Radar-Tools.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### Lines of the settings

Only by hand. The quick way and the installer already add them.

This way you do not have repeated windows of TopSky and Ground Radar, the conflict alert has a sound and the right button opens the Radar Menu.

| File | Where | What to type |
|---|---|---|
| `TopSkySettingsLocal.txt` (TopSky folder) | At the top | `Shortcut_RadarMenu_Combo=0x00` `Shortcut_RadarMenu=0x87` `Window_Clock=0` `Window_MsgIn=0` `Window_NOTAM=0` `List_Lost_Auto=0` `STCA_AlertSound=1` `STCA_Uncontrolled=1` `STCA_UseCFL=0` `STCA_LinPred_PredictionTime=80` |
| `GRpluginSettingsLocal.txt` (Ground Radar folder) | At the top | `Window_METAR=0` |
| `GRpluginSettingsLocal.txt` (Ground Radar folder) | At the bottom, for each airport | `[LPFR]` `List_Arrival=0` |

### Loading the plug-in in EuroScope

Only for the normal way and by hand. The quick way already does this.

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **Radar-Tools.dll**.
3. Click **Radar Tools** in the list at the top. Below it, move the displays where you want to see it (for example, **Standard ES radar screen**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** open **Radar-Tools-Quick.exe** of the new version, or close EuroScope and install over it. The positions of the windows are kept.

**To remove:** open **Radar-Tools-Quick.exe** again and answer **Yes**. By hand: in **OTHER SET** > **Plug-ins...**, select **Radar Tools**, press **Unload** and delete the file. EuroScope goes back to what it was.

### Which airport

The plug-in works with the airport of your callsign: with `LPPT_TWR` it is Lisbon, with `EGLL_GND` it is Heathrow. If the callsign does not tell (at a centre, for example), it uses the airport of the active runway in EuroScope.

To choose by hand, type `.LFRAIRPORT` and the ICAO code, for example `.LFRAIRPORT EGLL`. `.LFRAIRPORT` alone goes back to automatic.

## On the radar

### The radar with Radar Tools

![The radar with Radar Tools](images/screen-radar-numbered.png)

## Everything inside

The plug-in has all these tools. Each one also has its own project, with manual and installer.

### Lists

| Tool | What it does | Downloads |
|---|---|---|
| [Departure List](https://github.com/pmlgdfp/Departure-List) | The departure list of your airport | ![Departure-List](https://img.shields.io/github/downloads/pmlgdfp/Departure-List/total?label=) |
| [ETWR List](https://github.com/pmlgdfp/ETWR-List) | Flights that are going to enter your sector | ![ETWR-List](https://img.shields.io/github/downloads/pmlgdfp/ETWR-List/total?label=) |
| [Sector List](https://github.com/pmlgdfp/Sector-List) | All the flights of your sector in one list | ![Sector-List](https://img.shields.io/github/downloads/pmlgdfp/Sector-List/total?label=) |
| [Traffic Management List](https://github.com/pmlgdfp/Traffic-Management-List) | Sequence of the arrivals, with time and holding | ![Traffic-Management-List](https://img.shields.io/github/downloads/pmlgdfp/Traffic-Management-List/total?label=) |
| [Uncontrolled List](https://github.com/pmlgdfp/Uncontrolled-List) | Flights that belong to nobody | ![Uncontrolled-List](https://img.shields.io/github/downloads/pmlgdfp/Uncontrolled-List/total?label=) |
| [Lost List](https://github.com/pmlgdfp/Lost-List) | Flights that lost the radar signal | ![Lost-List](https://img.shields.io/github/downloads/pmlgdfp/Lost-List/total?label=) |

### Aircraft and labels

| Tool | What it does | Downloads |
|---|---|---|
| [Radar Labels](https://github.com/pmlgdfp/Radar-Labels) | Aircraft labels with a font that is easy to read | ![Radar-Labels](https://img.shields.io/github/downloads/pmlgdfp/Radar-Labels/total?label=) |
| [Extended Label](https://github.com/pmlgdfp/Extended-Label) | Everything about a flight in a black box | ![Extended-Label](https://img.shields.io/github/downloads/pmlgdfp/Extended-Label/total?label=) |
| [CPDLC Labels](https://github.com/pmlgdfp/CPDLC-Labels) | See on the callsign who is connected by CPDLC | ![CPDLC-Labels](https://img.shields.io/github/downloads/pmlgdfp/CPDLC-Labels/total?label=) |
| Always Callsign | The callsign always visible in the label |  |
| [Traffic Beyond Range](https://github.com/pmlgdfp/Traffic-Beyond-Range) | See aircraft beyond the EuroScope range | ![Traffic-Beyond-Range](https://img.shields.io/github/downloads/pmlgdfp/Traffic-Beyond-Range/total?label=) |
| [Conflict Alert](https://github.com/pmlgdfp/Conflict-Alert) | Conflict alert between two aircraft | ![Conflict-Alert](https://img.shields.io/github/downloads/pmlgdfp/Conflict-Alert/total?label=) |

### Maps, routes, colours and font

| Tool | What it does | Downloads |
|---|---|---|
| [Second Radar](https://github.com/pmlgdfp/Second-Radar) | A second map inside the radar | ![Second-Radar](https://img.shields.io/github/downloads/pmlgdfp/Second-Radar/total?label=) |
| [Routes and Vectors](https://github.com/pmlgdfp/Routes-and-Vectors) | Route with times, vectors and directs on the map | ![Routes-and-Vectors](https://img.shields.io/github/downloads/pmlgdfp/Routes-and-Vectors/total?label=) |
| VFR Routes | The route of VFR flights, with times |  |

### Windows, bar, mouse and keyboard

| Tool | What it does | Downloads |
|---|---|---|
| [Message Window](https://github.com/pmlgdfp/Message-Window) | All the messages in a window with tabs | ![Message-Window](https://img.shields.io/github/downloads/pmlgdfp/Message-Window/total?label=) |
| METAR Bar | METAR, TAF and ATIS letter in the top bar |  |
| NOTAM Window | The NOTAMs of the airports inside the radar |  |
| [Airport ATIS](https://github.com/pmlgdfp/Airport-ATIS) | The ATIS of any airport, made and updated by itself | ![Airport-ATIS](https://img.shields.io/github/downloads/pmlgdfp/Airport-ATIS/total?label=) |
| [Radar Clock](https://github.com/pmlgdfp/Radar-Clock) | The radar clock, in UTC | ![Radar-Clock](https://img.shields.io/github/downloads/pmlgdfp/Radar-Clock/total?label=) |
| [Active Positions](https://github.com/pmlgdfp/Active-Positions) | Positions online and their frequencies | ![Active-Positions](https://img.shields.io/github/downloads/pmlgdfp/Active-Positions/total?label=) |
| [Sensor Status](https://github.com/pmlgdfp/Sensor-Status) | State of the radars and other sensors | ![Sensor-Status](https://img.shields.io/github/downloads/pmlgdfp/Sensor-Status/total?label=) |
| [Full Screen](https://github.com/pmlgdfp/Full-Screen) | EuroScope in full screen with the F11 key | ![Full-Screen](https://img.shields.io/github/downloads/pmlgdfp/Full-Screen/total?label=) |
| [Radar Mouse](https://github.com/pmlgdfp/Radar-Mouse) | The mouse as on a radar system | ![Radar-Mouse](https://img.shields.io/github/downloads/pmlgdfp/Radar-Mouse/total?label=) |
| Radar Keys | The F keys as on a radar keyboard |  |

### Tower and ground

| Tool | What it does | Downloads |
|---|---|---|
| [Runway Sequence](https://github.com/pmlgdfp/Runway-Sequence) | Electronic strips for the tower: the parked aircraft in one list, the moving ones in the other | ![Runway-Sequence](https://img.shields.io/github/downloads/pmlgdfp/Runway-Sequence/total?label=) |
| [DEP ARR List](https://github.com/pmlgdfp/DEP-ARR-List) | Departures and arrivals on the ground radar | ![DEP-ARR-List](https://img.shields.io/github/downloads/pmlgdfp/DEP-ARR-List/total?label=) |
| [DEP ARR Timer](https://github.com/pmlgdfp/DEP-ARR-Timer) | Seconds until each arrival and since each departure | ![DEP-ARR-Timer](https://img.shields.io/github/downloads/pmlgdfp/DEP-ARR-Timer/total?label=) |

These change files of your vACC, so they are installed separately: [Aircraft Symbols](https://github.com/pmlgdfp/Aircraft-Symbols), [Ground Traffic Filter](https://github.com/pmlgdfp/Ground-Traffic-Filter), [Altitude Alert](https://github.com/pmlgdfp/Altitude-Alert), [TopSky Fonts](https://github.com/pmlgdfp/TopSky-Fonts), Radar Colours, [Radar Font](https://github.com/pmlgdfp/Radar-Font), Airline Callsigns.

## Step by step

### First time

1. Open EuroScope. **Loaded** appears in the **INFO** tab of the Message Window.
2. Close and open again: the labels now use the radar font.
3. Press **Shortcut...**, in the top bar, to open the windows you want.

### Working

1. Click an aircraft: the Extended Label opens and you can write to it.
2. The mouse wheel zooms. Over a list, it scrolls the list.
3. <kbd>F11</kbd> changes the radar to full screen and back. It no longer zooms in: use the wheel for that.

> [!NOTE]
> Each tool has its own manual, in its own project.

## Commands

| Command | What it does |
|---|---|
| `.LFRDEP` | Departure List. |
| `.LFRGDL` | Global Departure List: departures from aerodromes without a tower. |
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
| `.LFRSEQ` | RWY Sequence: strips of the moving aircraft. |
| `.LFRDSEQ` | DEP Sequence: strips of the parked departures. |
| `.LFRVL` | V and L buttons on the arrivals and T/O on the departures of the RWY Sequence. |
| `.LFRARR` | DEP / ARR List. |
| `.LFRTIMER` | Timer. |
| `.LFRTRF 315` | Aircraft beyond range, up to FL315. |
| `.LFRSTCA` | Conflict alert for VFR. |
| `.LFRAIRPORT XXXX` | Chooses the airport. |
| `.LFRTIDY` | Arranges the windows of the ground radar. |
| `.LFRSYNC` | Switches the sharing with the other controllers on or off. |
| `.LFRHELP` | Shows all the commands. |

## If something goes wrong

| Problem | What to do |
|---|---|
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/Radar-Tools/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `core/parts.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh Radar-Tools
```

The installers are in [`installer`](installer) (NSIS). [`plugon.cpp`](installer/plugon.cpp) is what switches the plug-ins on in the EuroScope profiles.

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
