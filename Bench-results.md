# What worked on an actual board?

**Private builds completed all 16 ordered stock firmware pairs on one detached spare with a J5 backup.** The [physical qualification record](https://github.com/OpenMaxFire/OpenMaxFire/blob/19ba98e30a8f201a9bca65531418baab6042dd1f/docs/preservation/qualification.md) separates those trials from the smaller set of stock updates that used only J3 as input. It also covers independent readback, settings failures and recovery.

[Results by task](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Test-results) · [Interpreting an incomplete update](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Update-results) · [Development test library](https://github.com/OpenMaxFire/OpenMaxFire/blob/19ba98e30a8f201a9bca65531418baab6042dd1f/docs/research-record/README.md)

The [December 20 preview report](https://github.com/OpenMaxFire/OpenMaxFire/blob/19ba98e30a8f201a9bca65531418baab6042dd1f/docs/app/preview-bench-20261220.md) adds two matching OMF-CFW v1.2 programmer readbacks. Automatic reconnection failed after both. The public app remains read-only on live controllers.

## Earlier undated bench report

This account comes from memory. No session date, programmer logs or independent chip images from before and after the test are available. The power source listed below corrects the earlier description of a separate bench supply.

| Question | Reported observation |
| --- | --- |
| How was the loose controller powered? | **120 V AC wall power** through the board’s usual input, with the appliance loads disconnected. There was no separate bench supply. |
| What worked on J5? | With the board powered, a PICkit 3 and its supplied ribbon could read, program and verify the chip in place. The gray wire was unused. Its pin number and function remain unconfirmed. |
| What worked on J3? | Roughly one entry into the stock bootloader and two into OMF-BL v1.0. These counts are estimates. The total number of attempts, complete responses and transfer results are unknown. |

This report does **not** establish safe electrical isolation, a universal cable orientation, a specific power requirement or compatibility with another programmer. A fuse and insulating tape do not establish protection against electric shock or a safe path to a USB-connected computer.

**Do not reproduce the energized setup.** These are observations on one board. Do not connect a programmer to an energized appliance or combine J3 with J5. The [two boards use J5 for different purposes](https://github.com/OpenMaxFire/OpenMaxFire/wiki/J3-and-J5).

## Earlier records with saved evidence

| Record | What the files support |
| --- | --- |
| [August 2026, 2.02](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/research/live/2026-08-23-fw202-control-faults/README.md) | Captured control traffic and flashing indicator behavior. The coverage varies by input and command. |
| [August 29–30, stock programming](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/flash-sessions/README.md) | A no-write loader entry and exit succeeded. Three programming sessions logged 12 block-zero attempts with reversed word bytes. No required completion reply was recorded. A programmer read showed three changed startup words. |
| [Original recovery](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/guides/pickit3-emergency-recovery.md) | External restoration brought back 2.02 identity and EEPROM evidence. A whole-chip post-restore read was not retained. |
| [August 30, 2.06](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/research/live/2026-08-30-fw206-compatibility/README.md) | Readings, cooldown, switch changes and configuration evidence. A checksum-only correction was observed on this controller. |
| [September, isolated cable](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/research/live/2026-09-09-isolated-cable/README.md) | Ten monitor cycles, 150 successful controller reads and two matching EEPROM backups. This particular recording contains no loader traffic. |

## How to read a future result

- **Entry** means a loader replied. A **rehearsal** checks the return to the application without writing.
- **Acknowledged** means the expected protocol replies arrived. Independent **readback** compares actual chip contents. **Restart** checks the handoff.
- The stock bench writer runs one internal rehearsal. Prior repetitions are optional. The separate disposable test has no rehearsal and writes a fixed idle program. The stock test can replace the startup row or the whole application. OMF-BL v1.0 replaces the whole application.
- The idle program cannot run a stove. The [offline results](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Simulator-results) do not qualify this procedure on mains-powered hardware.

[How evidence is classified](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Evidence) · [What to save next time](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Contribute) · [Research safety policy](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/SAFETY.md)

---

[All guides](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Home)  /  **Research and records**  /  Next • [Simulator results](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Simulator-results)
