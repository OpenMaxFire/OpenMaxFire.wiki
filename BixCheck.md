# Which BixCheck do I need?

BixCheck is Bixby’s Windows service program. **Match the program to the controller’s firmware.** The newest version in the archive is for a different stove family.

| BixCheck | Application | What to know |
| --- | --- | --- |
| No verified pairing | 2.02 | Format 04 has a different telemetry map. Use the recovered firmware and recordings as references. |
| 5.0.21 | 2.06 | Format 05, 9,600 baud, 71 named fuel settings. The vendor package includes a separate Downloader image. |
| 5.5.00 | 2.70 | Format 07, 82 settings. Selectable host speed. The application normally uses 19,200 baud. Includes the 2.70 payload. |
| 5.5.01 | 2.71 | Same format number, four additional PC telemetry records and a Wheat choice in place of the 2% ash Biomass preset. Includes the 2.71 payload. |
| 6.1.00 | 3.01 | MaxFire 120 and UBB with assembly 2051936. Different processor and protocol. Keep this package separate from 110/115 tools. |

**Why four additional records but only one more T field?** BixCheck can log derived values and data from auxiliary messages. Its table sizes of 30, 30 and 34 include entries that have no matching T number. See [flue history](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Flue-monitor).

## Where did that BixCheck function go?

| Task | OpenMaxFire desktop | Browser or terminal |
| --- | --- | --- |
| Watch a run | Overview and Monitor | Telemetry or `watch` |
| Select heat or power in simulation | Overview | Overview or `heat 6` |
| Investigate a warning | Monitor | Flue monitor, Fault history or `alarms` |
| Inspect settings | Fuel settings | Fuel settings or `settings` |
| Try QuickCal | Fuel presets | Fuel presets or `calibration --bank both` |
| Compare saved settings | Backups & reports | Backups & reports or `report` |
| Review a factory test | Checkout | Checkout or `checkout guide` |
| Record and replay | Logs & replay | Data logging, Replay or `log` |
| Individualize or Format | [Preview and limits](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Calibration) | No general live Format command |
| Download firmware | Outside the app | [Separate bench research](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Bench-results) |

The terminal examples refer to the [OpenMaxFire shell](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Command-line). Real connections in the desktop, browser and shell are read-only. The presence of a button in the simulator does not authorize a physical test.

[Get the archived releases](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Archive) · [Try OpenMaxFire](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Getting-started) · [Compare Checkout results](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Checkout)

## Sources

[BixCheck program comparison](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/reverse-engineering/bixcheck-comparison.md) · [Service packages](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/bixcheck/firmware-servicing.md) · [App navigation](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/app/README.md) · [120 and UBB](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/preservation/README.md)

---

[All guides](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Home)  /  **Bixby software**  /  Previous • [Operating states](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Operating-states)  /  [Back to the index](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Home#browse-the-guides)
