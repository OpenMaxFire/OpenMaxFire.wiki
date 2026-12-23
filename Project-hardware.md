# Which OpenMaxFire hardware exists?

**The app works in simulation without any hardware.** Bench testing covered a prototype serial cable on one controller. The two larger designs are engineering references. Neither is ready to order, assemble or install.

> **Modifications are at your own risk.** To the extent permitted by law, OpenMaxFire is not responsible or liable for stove damage, a bricked controller, malfunctions, fire, injury or property damage caused by tampering or modifications. [Read the safety guidance](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/SAFETY.md).

Looking for the existing Bixby parts inside a stove? Start with [What plugs in where?](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Connector-directory) or [look inside the original 9067-0604 controller](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Board-study).

| Project | Purpose | Evidence |
| --- | --- | --- |
| [P0 serial cable](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/hardware/openmaxfire-j3-service-cable/CURRENT_STATUS.md) | Connect a computer to the main controller’s J3 serial interface | Assembled. Read tests and settings backups recorded on one 2.06 controller. |
| [Portable service adapter](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/hardware/openmaxfire-service-adapter/README.md) | Provide isolated J3 access and a separate main-board J5 path for an external programmer | Design proposal. One service path at a time. |
| [Full controller](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/hardware/openmaxfire-controller/CURRENT_STATUS.md) | Add a local supervisor, networking and thermostat fallback while keeping Bixby’s combustion controls | Paused. The board layout has an unresolved clearance problem and no accepted route. |

## What did the cable prove?

P0 combines an FTDI USB serial cable and an ADuM1201-class isolator. The archived 2.06 test at 9,600 baud completed **150 controller reads without timeout**. Two 256-byte settings backups matched and passed checksum checks.

That test established communication on the tested pair. It did not demonstrate a successful J3 firmware update or prove electrical safety during power transitions. An earlier automatic reset experiment caused unexpected resets when the serial port changed state. The project retired that design.

## Does the app need a PICkit?

No. A PICkit is a separate programmer. Reading runtime data and programming a chip are different jobs. The [bench reports](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Bench-results) distinguish J3 bootloader entry from reported PICkit programming through the main board.

**Identify the board before identifying the connector.** The auxiliary board also has a J5 label associated with a mains igniter circuit. Never connect a programmer to that socket. Refer to [J3 and J5](https://github.com/OpenMaxFire/OpenMaxFire/wiki/J3-and-J5) for the distinction. A USB connection can affect the target even when the software only reads.

### Sources

[Isolated cable test record](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/research/live/2026-09-09-isolated-cable/README.md) · [Hardware roadmap](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/ROADMAP.md) · [Service safety](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/guides/j5-service-safety.md)

---

[All guides](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Home)  /  **OpenMaxFire**  /  Previous • [Logs and replay](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Logging)  /  [Back to the index](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Home#browse-the-guides)
