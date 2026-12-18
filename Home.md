# Bixby MaxFire 110 and 115

I put these guides together while working on my own MaxFire 115. You can use them to find a connector, read the lights or see how the controller works on the **110 and 115**.

![OpenMaxFire Software for the MaxFire 110 and 115. Live readings, diagnostics and simulation.](https://raw.githubusercontent.com/OpenMaxFire/OpenMaxFire/main/docs/openmaxfire.svg)

**[Get OpenMaxFire](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Getting-started)** · [Explore the app](https://github.com/OpenMaxFire/OpenMaxFire/wiki/OpenMaxFire) · [Find a BixCheck feature](https://github.com/OpenMaxFire/OpenMaxFire/wiki/BixCheck) · [Record and replay](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Logging)

I’m building OpenMaxFire as a cross-platform replacement for BixCheck. You can monitor temperatures and fan speeds, check fault lights and replay a saved session on **Windows, macOS or Linux**. Use the desktop app, browser dashboard or terminal. Real stove connections are read-only. Try the heat and power controls in the simulator, even without a stove.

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

**Don’t see your firmware?** I’m still missing some Bixby releases, including 2.73. Email [contact@openmaxfire.com](mailto:contact@openmaxfire.com) or [open a GitHub issue](https://github.com/OpenMaxFire/OpenMaxFire/issues/new?template=preservation_lead.yml) with your model and version to [request support](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Contribute#report-unsupported-firmware).

![OpenMaxFire Bootloader v1 for the MaxFire 110 and 115. Experimental prototype.](https://raw.githubusercontent.com/OpenMaxFire/OpenMaxFire/main/docs/omf1.svg)

**[Meet the OpenMaxFire Bootloader](https://github.com/OpenMaxFire/OpenMaxFire/wiki/OMF1)** · [Compare with stock](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Bootloaders) · [Try the offline demo](https://github.com/OpenMaxFire/OpenMaxFire/wiki/OMF1#try-it-without-a-stove)

Flashing means replacing the program that runs your stove. I built **OMF1** because I couldn’t get the factory bootloader to update my stove reliably. It gives the computer longer to connect and checks the whole program before starting it. In simulation, it stayed ready for a fresh copy after every update I interrupted. I still need to verify a full update on a real board.

## Browse the guides

| Section | Topics |
| --- | --- |
| **The MaxFire** | [Identify your model](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Identify-your-stove) · [Parts and airflow](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Inside-the-stove) · [Panel controls](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Using-the-panel) · [A normal cycle](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Normal-cycle) · [Cleaning schedule](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Maintenance) |
| **Hardware** | [What plugs in where?](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Connector-directory) · [Main board](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Main-board) · [Auxiliary board](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Auxiliary-board) · [Ribbons and switches](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Panel-and-harnesses) · [J3 and J5](https://github.com/OpenMaxFire/OpenMaxFire/wiki/J3-and-J5) |
| **Troubleshooting** | [Start with a symptom](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Troubleshooting) · [Fault lights](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Fault-lights) · [No power, fuel or flame](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Starting-problems) · [Unexpected stops](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Unexpected-shutdown) · [Serial problems](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Connection-problems) · [After an update](https://github.com/OpenMaxFire/OpenMaxFire/wiki/After-an-update) |
| **Bixby software** | [Firmware versions](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Firmware) · [Memory and startup](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Memory-and-startup) · [Operating states](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Operating-states) · [BixCheck versions](https://github.com/OpenMaxFire/OpenMaxFire/wiki/BixCheck) |
| **Settings and backups** | [Formats 04, 05 and 07](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Data-formats) · [EEPROM map](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Settings-map) · [Will my settings carry over?](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Upgrades-and-migration) · [Calibration](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Calibration) · [Backup and restore](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Backups-and-restore) |
| **Signals and diagnostics** | [Read a recording](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Signals) · [Telemetry fields](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Telemetry-fields) · [Serial messages](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Serial-protocol) · [Control examples](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Commands) · [Factory Checkout](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Checkout) · [Flue monitor](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Flue-monitor) |
| **Bootloaders** | [OpenMaxFire Bootloader v1](https://github.com/OpenMaxFire/OpenMaxFire/wiki/OMF1) · [Compare loaders](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Bootloaders) · [Stock loader](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Stock-loader) · [Custom firmware](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Custom-firmware) · [Patches and recovery](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Patches-and-recovery) |
| **OpenMaxFire** | [Choose an interface](https://github.com/OpenMaxFire/OpenMaxFire/wiki/OpenMaxFire) · [Install the app](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Getting-started) · [Terminal guide](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Command-line) · [Python API](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Python-API) · [Logs and replay](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Logging) · [Hardware projects](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Project-hardware) |
| **Research and records** | [Bench results](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Bench-results) · [Simulator results](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Simulator-results) · [Evidence guide](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Evidence) · [Manuals and downloads](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Archive) · [Help fill gaps](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Contribute) · [Glossary](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Glossary) |

## About these guides

I maintain OpenMaxFire independently. In the [evidence guide](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Evidence), I explain how to tell factory instructions, saved recordings, owner reports and simulations apart. Use the [technical library](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/README.md) for original analyses and the [preservation manifest](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/preservation/MANIFEST.md) for exact files and hashes.
