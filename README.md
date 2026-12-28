# Radar Tools

All the tools in one plug-in.

**English** · [Português](README.pt.md) · [Download](download) · [Manual in PDF](manual/Radar-Tools-Manual-EN.pdf)

![Radar Tools](images/screen-radar.png)

## Install and use, in short

1. Download [`Radar-Tools-Quick.exe`](download/Radar-Tools-Quick.exe?raw=true), close EuroScope and double-click it. It installs everything by itself.
2. Open EuroScope: it is already on.
3. Close and open EuroScope once. The windows open from **Shortcut...**, in the top bar.

There is also the normal installer, the `.zip` and the single files: see [Installation](#installation).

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
| [`Radar-Tools-Quick.exe`](download/Radar-Tools-Quick.exe?raw=true) | Quick. Double-click it and it is done: it finds EuroScope, installs the tool and switches it on. Double-click it again to take it out. |
| [`Radar-Tools-Setup.exe`](download/Radar-Tools-Setup.exe?raw=true) | Normal. Installer where you choose the folder. |
| [`Radar-Tools.zip`](download/Radar-Tools.zip?raw=true) | The plug-in, this manual and the licences, to copy by hand. |
| [`Radar-Tools.dll`](download/Radar-Tools.dll?raw=true) | Only the plug-in. |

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

| Tool | What it does |
|---|---|
| [Departure List](https://github.com/pmlgdfp/Departure-List) | The departure list of your airport |
| [ETWR List](https://github.com/pmlgdfp/ETWR-List) | Flights that are going to enter your sector |
| [Sector List](https://github.com/pmlgdfp/Sector-List) | All the flights of your sector in one list |
| [Traffic Management List](https://github.com/pmlgdfp/Traffic-Management-List) | Sequence of the arrivals, with time and holding |
| [Uncontrolled List](https://github.com/pmlgdfp/Uncontrolled-List) | Flights that belong to nobody |
| [Lost List](https://github.com/pmlgdfp/Lost-List) | Flights that lost the radar signal |

### Aircraft and labels

| Tool | What it does |
|---|---|
| [Radar Labels](https://github.com/pmlgdfp/Radar-Labels) | Aircraft labels with a font that is easy to read |
| [Extended Label](https://github.com/pmlgdfp/Extended-Label) | Everything about a flight in a black box |
| [CPDLC Labels](https://github.com/pmlgdfp/CPDLC-Labels) | See on the callsign who is connected by CPDLC |
| [Always Callsign](https://github.com/pmlgdfp/Always-Callsign) | The callsign always visible in the label |
| [Traffic Beyond Range](https://github.com/pmlgdfp/Traffic-Beyond-Range) | See aircraft beyond the EuroScope range |
| [Conflict Alert](https://github.com/pmlgdfp/Conflict-Alert) | Conflict alert between two aircraft |

### Maps, routes, colours and font

| Tool | What it does |
|---|---|
| [Second Radar](https://github.com/pmlgdfp/Second-Radar) | A second map inside the radar |
| [Routes and Vectors](https://github.com/pmlgdfp/Routes-and-Vectors) | Route with times, vectors and directs on the map |
| [VFR Routes](https://github.com/pmlgdfp/VFR-Routes) | The route of VFR flights, with times |

### Windows, bar, mouse and keyboard

| Tool | What it does |
|---|---|
| [Message Window](https://github.com/pmlgdfp/Message-Window) | All the messages in a window with tabs |
| [METAR Bar](https://github.com/pmlgdfp/METAR-Bar) | METAR, TAF and ATIS letter in the top bar |
| [NOTAM Window](https://github.com/pmlgdfp/NOTAM-Window) | The NOTAMs of the airports inside the radar |
| [Airport ATIS](https://github.com/pmlgdfp/Airport-ATIS) | The ATIS of any airport, made and updated by itself |
| [Radar Clock](https://github.com/pmlgdfp/Radar-Clock) | The radar clock, in UTC |
| [Active Positions](https://github.com/pmlgdfp/Active-Positions) | Positions online and their frequencies |
| [Sensor Status](https://github.com/pmlgdfp/Sensor-Status) | State of the radars and other sensors |
| [Full Screen](https://github.com/pmlgdfp/Full-Screen) | EuroScope in full screen with the F11 key |
| [Radar Mouse](https://github.com/pmlgdfp/Radar-Mouse) | The mouse as on a radar system |
| [Radar Keys](https://github.com/pmlgdfp/Radar-Keys) | The F keys as on a radar keyboard |

### Tower and ground

| Tool | What it does |
|---|---|
| [Runway Sequence](https://github.com/pmlgdfp/Runway-Sequence) | Electronic runway strips, for the tower |
| [DEP ARR List](https://github.com/pmlgdfp/DEP-ARR-List) | Departures and arrivals on the ground radar |
| [DEP ARR Timer](https://github.com/pmlgdfp/DEP-ARR-Timer) | Seconds until each arrival and since each departure |

These change files of your vACC, so they are installed separately: [Aircraft Symbols](https://github.com/pmlgdfp/Aircraft-Symbols), [Ground Traffic Filter](https://github.com/pmlgdfp/Ground-Traffic-Filter), [Altitude Alert](https://github.com/pmlgdfp/Altitude-Alert), [TopSky Fonts](https://github.com/pmlgdfp/TopSky-Fonts), [Radar Colours](https://github.com/pmlgdfp/Radar-Colours), [Radar Font](https://github.com/pmlgdfp/Radar-Font), [Airline Callsigns](https://github.com/pmlgdfp/Airline-Callsigns).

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
| `.LFRSYNC` | Switches the sharing with the other controllers on or off. |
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

The installers are in [`installer`](installer) (NSIS). [`plugon.cpp`](installer/plugon.cpp) is what switches the plug-ins on in the EuroScope profiles.

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
