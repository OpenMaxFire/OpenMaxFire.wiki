# Bixby MaxFire 110 and 115

Find a connector, identify a fault light or see how the controller works. These guides cover the **Bixby MaxFire 110 and 115**.

![OpenMaxFire Software for the MaxFire 110 and 115. Live readings, diagnostics and simulation.](https://raw.githubusercontent.com/OpenMaxFire/OpenMaxFire/main/docs/openmaxfire.svg)

**[Get OpenMaxFire](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Getting-started)** · [Explore the app](https://github.com/OpenMaxFire/OpenMaxFire/wiki/OpenMaxFire) · [Find a BixCheck feature](https://github.com/OpenMaxFire/OpenMaxFire/wiki/BixCheck) · [Record and replay](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Logging)

OpenMaxFire is an open-source alternative to BixCheck for **Windows, macOS and Linux**. Monitor temperatures and fan speeds, check fault lights and replay saved sessions from the desktop app, browser dashboard or terminal. Real stove connections are read-only. Try the heat and power controls in the simulator without connecting a stove.

| I want to… | Start here |
| --- | --- |
| Identify a loose plug | **[What plugs in where?](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Connector-directory)** · [Main board photo](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Main-board) · [Small board photo](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Auxiliary-board) |
| Decode flashing lights | **[All 13 light patterns](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Fault-lights)** · [The fan turns but light 6 flashes](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Unexpected-shutdown#airflow-and-the-exhaust-fan) |
| Find out why it stopped | [Troubleshoot by symptom](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Troubleshooting) · [No ignition](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Starting-problems) · [Normal cooldown](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Normal-cycle) |
| Check a firmware change | [Identify firmware](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Firmware) · [Compare data formats](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Data-formats) · [Settings after an update](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Upgrades-and-migration) |
| Try OpenMaxFire without a stove | [Install and run the simulator](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Getting-started) · [Find a BixCheck feature](https://github.com/OpenMaxFire/OpenMaxFire/wiki/BixCheck) |
| Find the original instructions | [Model 115 manual](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/preservation/original/manuals/7346103.pdf) · [Wiring diagram, Figure 37](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/preservation/original/manuals/7346103.pdf#page=33) |

> **Before inspection** let normal shutdown finish, allow the stove to cool completely and unplug it. A connector number only identifies a socket on a particular board. Main J5 and auxiliary J5 have very different jobs. For smoke, overheating or a CO alarm, [start here](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Troubleshooting#smoke-or-overheating).
>
> **Modifications are at your own risk.** To the extent permitted by law, OpenMaxFire is not responsible or liable for stove damage, a bricked controller, malfunctions, fire, injury or property damage caused by tampering or modifications.

**Don’t see your firmware?** Some Bixby releases, including 2.73, are missing from the archive. Email [contact@openmaxfire.com](mailto:contact@openmaxfire.com) or [open a GitHub issue](https://github.com/OpenMaxFire/OpenMaxFire/issues/new?template=preservation_lead.yml) with your model and version to [request support](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Contribute#report-unsupported-firmware).

![OMF-BL v1.0, the OpenMaxFire bootloader for the MaxFire 110 and 115. Experimental prototype.](https://raw.githubusercontent.com/OpenMaxFire/OpenMaxFire/main/docs/omf1.svg)

**[Meet OMF-BL v1.0](https://github.com/OpenMaxFire/OpenMaxFire/wiki/OMF1)** · [Compare with stock](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Bootloaders) · [Try the offline demo](https://github.com/OpenMaxFire/OpenMaxFire/wiki/OMF1#try-it-without-a-stove)

Flashing replaces the program that runs the stove. The factory bootloader gives the computer about a fifth of a second to connect. The OpenMaxFire bootloader extends that window to about 1.7 seconds after checking a valid program. In simulation, it waited for a fresh copy after every interrupted update. A full update on a real board remains unverified.

## Browse the guides

| Section | Topics |
| --- | --- |
| **The MaxFire** | [Identify your model](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Identify-your-stove) · [Parts and airflow](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Inside-the-stove) · [Panel controls](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Using-the-panel) · [A normal cycle](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Normal-cycle) · [Cleaning schedule](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Maintenance) |
| **Hardware** | [What plugs in where?](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Connector-directory) · [Main board](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Main-board) · [Auxiliary board](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Auxiliary-board) · [Ribbons and switches](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Panel-and-harnesses) · [J3 and J5](https://github.com/OpenMaxFire/OpenMaxFire/wiki/J3-and-J5) |
| **Troubleshooting** | [Start with a symptom](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Troubleshooting) · [Fault lights](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Fault-lights) · [No power, fuel or flame](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Starting-problems) · [Unexpected stops](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Unexpected-shutdown) · [Serial problems](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Connection-problems) · [After an update](https://github.com/OpenMaxFire/OpenMaxFire/wiki/After-an-update) |
| **Bixby software** | [Firmware versions](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Firmware) · [Memory and startup](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Memory-and-startup) · [Operating states](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Operating-states) · [BixCheck versions](https://github.com/OpenMaxFire/OpenMaxFire/wiki/BixCheck) |
| **Settings and backups** | [Formats 04, 05 and 07](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Data-formats) · [EEPROM map](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Settings-map) · [Will my settings carry over?](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Upgrades-and-migration) · [Calibration](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Calibration) · [Backup and restore](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Backups-and-restore) |
| **Signals and diagnostics** | [Read a recording](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Signals) · [Telemetry fields](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Telemetry-fields) · [Serial messages](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Serial-protocol) · [Control examples](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Commands) · [Factory Checkout](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Checkout) · [Flue monitor](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Flue-monitor) |
| **Bootloaders** | [OMF-BL v1.0](https://github.com/OpenMaxFire/OpenMaxFire/wiki/OMF1) · [Compare loaders](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Bootloaders) · [Stock loader](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Stock-loader) · [Custom firmware and the planned OMF-CFW v1.0](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Custom-firmware) · [Patches and recovery](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Patches-and-recovery) |
| **OpenMaxFire** | [Choose an interface](https://github.com/OpenMaxFire/OpenMaxFire/wiki/OpenMaxFire) · [Install the app](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Getting-started) · [Terminal guide](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Command-line) · [Python API](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Python-API) · [Logs and replay](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Logging) · [Hardware projects](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Project-hardware) |
| **Research and records** | [Bench results](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Bench-results) · [Simulator results](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Simulator-results) · [Evidence guide](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Evidence) · [Manuals and downloads](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Archive) · [Help fill gaps](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Contribute) · [Glossary](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Glossary) |

## About these guides

OpenMaxFire is an independent project. The [evidence guide](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Evidence) explains how to distinguish factory instructions, recorded observations, owner reports and simulations. The [technical library](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/README.md) contains detailed analyses. The [preservation manifest](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/preservation/MANIFEST.md) lists the original files and their hashes.
