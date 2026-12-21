# Something changed after a firmware update

**Keep the stove out of service until the program, saved settings and calibration have been checked.** Preserve the original image, backup, exact last message and session files before attempting another change. Losing communication does not tell you how much was written.

[Read an exact update message](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Update-results) · [Check the backup type](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Firmware-files) · [Understand a format change](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Upgrades-and-migration)

## Find the last thing that worked

| Last observation | What it establishes | Next question |
| --- | --- | --- |
| Only the USB port appears | The host can see the adapter | [Did the application or loader answer?](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Connection-problems) |
| A loader identifies | At least part of the loader is responding | [Which loader?](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Bootloaders) Did any programming command follow? |
| Stock shows E7 without E4 | The block checksum was accepted. Completion is uncertain. | [Why does byte order matter?](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Stock-loader) Keep the chip for independent readback. |
| OMF-BL v1.0 returns to recovery | The application might be incomplete or its stored integrity record invalid | [How does the loader decide to start?](https://github.com/OpenMaxFire/OpenMaxFire/wiki/OMF1) |
| An idle test ended and telemetry stopped | The disposable test deliberately leaves an idle loop | [Which test ran?](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Bench-results) That spare must be restored and independently verified before reuse. |
| Firmware reports the new version | A running program can answer identity reads | Compare the expected and stored layouts, checksum and calibration. |
| No loader or application can be identified | Wrong port, speed, timing, power problems and lost code are all possible | Preserve the evidence. A qualified technician can examine the chip independently. J3 needs a working resident loader. |

## A correct version with wrong settings

Suppose a report says **2.70**, expected **07**, stored **05**. That combination appeared in the emulator after an application change. The stove can read the wrong setting from a perfectly intact byte.

1. Keep a copy of the complete original backup and its controller identity.
2. Compare the expected and stored [data formats](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Data-formats), then the checksum. A matching checksum only checks the bytes covered by that layout.
3. Use the [migration guide](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Upgrades-and-migration) to see what needs a target-specific setup. A borrowed backup, an edited format label or a checksum repair cannot recreate a correct calibration.

**Do not test a questionable update by starting a fire.** A completed transfer, a matching chip readback and correct combustion behavior are separate checks.

## Sources

[Physical session analysis](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/reverse-engineering/physical-flash-session-forensics.md) · [Recovery study](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/research/bootloader/README.md) · [Spare test](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/guides/disposable-spare-write-test.md) · [External recovery record](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/guides/pickit3-emergency-recovery.md)

---

[All guides](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Home)  /  **Troubleshooting**  /  Previous • [Serial problems](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Connection-problems)  /  [Back to the index](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Home#browse-the-guides)
