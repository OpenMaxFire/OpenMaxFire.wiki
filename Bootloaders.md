# Why change the bootloader?

A **bootloader** is the first program to run when the controller powers up. It can accept an update or start the main program that runs the stove. The [OpenMaxFire Bootloader (OMF-BL v1.0)](https://github.com/OpenMaxFire/OpenMaxFire/wiki/OMF1) adds a way to retry an interrupted update.

[What changed after v1.0?](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Development-versions) · [Which files preserve the bootloader?](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Firmware-files)

**Do I need to change mine?** Keep the stock loader for everyday use. You can use OpenMaxFire for monitoring and diagnostics without replacing it. OMF-BL v1.0 is a prototype for MaxFire 110/115 controllers with the PIC16F877A. The [physical trials](https://github.com/OpenMaxFire/OpenMaxFire/blob/19ba98e30a8f201a9bca65531418baab6042dd1f/docs/preservation/qualification.md) include completed transfers on each path. The public app has no firmware installer.

> **Modifications are at your own risk.** To the extent permitted by law, OpenMaxFire is not responsible or liable for stove damage, a bricked controller, malfunctions, fire, injury or property damage caused by tampering or modifications. [Read the safety guidance](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/SAFETY.md).

## What changes for an owner?

| Question | [Stock Bixby loader](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Stock-loader) | [OMF-BL v1.0](https://github.com/OpenMaxFire/OpenMaxFire/wiki/OMF1) |
| --- | --- | --- |
| How long does the computer have to connect on a normal start? | About 0.2 seconds after reset | About 1.68 seconds after checking the program. If the check fails, it keeps waiting. |
| What happened when the same simulated update stopped early? | Tried to start a mix of old and new code. | Waited for the computer to resend the entire program. |
| Can it restore the previous version automatically? | No | No |
| Which computer software works with it? | BixCheck Downloader and the separate OpenMaxFire stock bench tool | Experimental OpenMaxFire bootloader tools |
| Who writes the chip? | The PIC, in blocks of up to 16 words | The PIC, in ordered rows of four words |
| What does the PIC check? | Block checksum and local readback | Request checksum, row readback and the full application at completion and reset |

Both time windows are estimates for a 10 MHz controller. The [side-by-side test](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/reverse-engineering/bootloader.md#what-happens-during-a-failed-transfer) interrupted a 2.02 to 2.06 update at the same point. [Try the OMF-BL v1.0 recovery demo](https://github.com/OpenMaxFire/OpenMaxFire/wiki/OMF1#try-it-without-a-stove) without connecting a stove.

## Which job needs a programmer?

**Installing or repairing the loader** reaches the code that makes serial recovery possible. This is external programmer work, such as a PICkit using the board's J5 programming connection. **Updating the application** uses J3 and depends on a working loader already present on the PIC. Neither J3 protocol installs OMF-BL v1.0 over the stock loader.

An undated report estimated one stock entry and two OMF-BL v1.0 entries. Those observations establish only that the loader replied. The later [bench results](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Bench-results) include saved readbacks and restart checks. With [OMF-BL v1.1 and v1.2](https://github.com/OpenMaxFire/OpenMaxFire/blob/19ba98e30a8f201a9bca65531418baab6042dd1f/docs/preservation/custom-firmware.md), J3 can also export program memory. Settings need a separate read. Configuration and user IDs still require a full external capture.

## Which file do I have?

| File | What it contains |
| --- | --- |
| Complete PICkit image | Program, reset instructions, loader and, in the preserved full reads, EEPROM, configuration and IDs |
| BixCheck Downloader HEX | Selected application addresses. Omitted words can retain data from the previous version. |
| Stock loader extract or OMF-BL v1.0 HEX | Only part of the chip. **Neither is a complete replacement image.** |
| EEPROM backup | Saved settings and identity, without executable code |

Read [memory and startup](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Memory-and-startup) before comparing files. For settings that survive an update, see [upgrades and migration](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Upgrades-and-migration). For new code, see [custom applications](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Custom-firmware) and [proposed patches](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Patches-and-recovery).

## Sources

- [Stock images and Downloader protocol](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/reverse-engineering/bixcheck-downloader-protocol.md)
- [OMF-BL v1.0 design and limits](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/firmware/openmaxfire/README.md)
- [Interrupted updates and installation failures](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/research/bootloader/README.md)
- [Archived stock J3 sessions](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/flash-sessions/README.md)

---

[All guides](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Home)  /  **Bootloaders**  /  Next • [Stock loader](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Stock-loader)
