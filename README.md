# ✈️ LukTronics Aviologic

Aviologic connects your cockpit hardware to your flight simulator. It drives
ARINC 429 instruments and panels and synchro gauges from the simulator, and
lets you write small Python files ("logic files") for everything in between.

![Aviologic](https://raw.githubusercontent.com/wiki/luktronics-org/aviologic-binaries/images/home.png)

This repository hosts the **releases** of Aviologic and its **[user manual](https://github.com/luktronics-org/aviologic-binaries/wiki)**.

## What Aviologic supports

| | |
|---|---|
| **Simulators** | X-Plane 11 and 12<br>Microsoft Flight Simulator 2020 and 2024<br>ProSim, every aircraft (737, A320…)<br>Aerowinx PSX |
| **Interface hardware** | **ARI-10**: ARINC 429, 5 TX and 5 RX ports, 12.5k or 100k; ARINC 708 on a slot with its module (firmware v1.0.0 or newer)<br>**A429-8**: ARINC 429, 4 TX and 4 RX ports (firmware v4.0.0 or newer)<br>**SSD3-10**: synchro, 10 channels in 5 module slots: synchro, resolver, RVDT, tachometer and analog outputs, a 400 Hz reference, and inputs (firmware v3.2.0 or newer)<br>**SSD-10**: synchro, 10 output channels (firmware v2.6.0 or newer) |
| **Computer** | Windows 10 or 11, 64-bit. Linux and macOS on request. |
| **Logic files** | Python, written in Aviologic's own editor or any other. |

Each simulator connects in its own way: see
[Simulators](https://github.com/luktronics-org/aviologic-binaries/wiki/simulators).

## What it does

- **Boards** are found on the network by themselves, each drawn to scale with its channels live.
- **ARINC 429 cards**: drag equipment units onto a port, or make it a raw port for logic files; test a port live.
- **Equipment Editor**: edit labels on their 32-bit word; sniff a panel's labels or send a file's labels.
- **Synchro boards**: changes apply at once; test each output with a knob, zero and offset.
- **Simulators**: the Explorer finds the value you need: flip a switch, see what changed.
- **Logic files**: a built-in Python editor with completion, error marks and live data.
- **Vars and Datarefs**: everything live, copy a line of code, hold a value for a test.
- **Master caution**: CAUTION and ERROR as in a cockpit, and a dot on the tab with the problem.
- **Firmware updates** from the board's page.

## Download

1. Open [Releases](https://github.com/luktronics-org/aviologic-binaries/releases) and download `aviologic.exe` from the newest release. It is one file: nothing to install or extract.
2. Optional: check it against `md5sums.txt`. In PowerShell: `(Get-FileHash .\aviologic.exe -Algorithm MD5).Hash`
3. Also in each release: `CHANGE_LOG.md`, what changed, and `equipment-examples.zip`, ready-made ARINC equipment units.

## Getting started

1. [Install and start Aviologic](https://github.com/luktronics-org/aviologic-binaries/wiki/install).
2. [Add your boards](https://github.com/luktronics-org/aviologic-binaries/wiki/boards): they are found on your network by themselves.
3. Wire them: [an ARINC 429 card](https://github.com/luktronics-org/aviologic-binaries/wiki/arinc-card) to its equipment units, [a synchro board](https://github.com/luktronics-org/aviologic-binaries/wiki/synchro-board) to its gauges.
4. [Connect your simulator](https://github.com/luktronics-org/aviologic-binaries/wiki/simulators).
5. [Write your first logic file](https://github.com/luktronics-org/aviologic-binaries/wiki/logic-first-file).

Everything else is in the **[user manual](https://github.com/luktronics-org/aviologic-binaries/wiki)**.

## Reporting issues

Use the **Issues** tab to report a bug or ask for a feature. Please include:

- the build information: click the version (top right), then **Copy build info**, and paste it;
- the logs: on **Logs**, click **Export logs…** and attach the zip file;
- what you did, and what happened.

## Credits

Splash screen photo: [737 Overhead panel](https://unsplash.com/photos/a-close-up-of-a-control-panel-in-a-plane-0zeb4q6odlE)
by [Dan Lohmar](https://unsplash.com/@dlohmar) on [Unsplash](https://unsplash.com).

## License

See the `LICENSE` file.
