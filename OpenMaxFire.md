# What can I do with OpenMaxFire?

**Try the everyday controls in the simulator or replay a recorded session to study a real problem without connecting a stove.** The desktop, browser and terminal apps in version 0.14.0 share the same Python library. Connected stove access in these apps is read-only.

[How the simulator works](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Using-the-simulator) · [Later development builds](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Development-versions) · [Desktop and browser comparison](https://github.com/OpenMaxFire/OpenMaxFire/blob/19ba98e30a8f201a9bca65531418baab6042dd1f/docs/research-record/preview-12.md)

[Get the app](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Getting-started) · [Find a BixCheck feature](https://github.com/OpenMaxFire/OpenMaxFire/wiki/BixCheck) · [Use the terminal](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Command-line)

**Interested in firmware updates?** [OMF-BL v1.0](https://github.com/OpenMaxFire/OpenMaxFire/wiki/OMF1) is the experimental OpenMaxFire bootloader for recovery after interrupted updates. You can [try the recovery demo](https://github.com/OpenMaxFire/OpenMaxFire/wiki/OMF1#try-it-without-a-stove) without installing anything on your stove. The service app works with the original bootloader.

## Try this on the desktop

![OpenMaxFire desktop showing the simulator at heat level four with fuel B selected](https://raw.githubusercontent.com/OpenMaxFire/OpenMaxFire/main/docs/app/images/desktop.png)

1. Look for **Simulator / MaxFire 2.06**. On **Overview**, the example stove starts at level 4 on fuel B.
2. Choose **6**, then tap **−** once. You should now have 5 selected. **Current heat** shows what the stove is doing. The highlighted level shows what you requested.
3. Try **Stop stove**, then **Start stove**. A level can remain selected while the stove is off. Real [startup and cooling](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Normal-cycle) take time.
4. Use **Stove status** to change the simulated thermostat or fuel switch. Open **Switches & trim** to try other inputs. Selecting a bank in **Fuel settings** only changes which settings you are viewing or editing.

## Where do I find it?

| I want to… | Desktop tab | Browser page |
| --- | --- | --- |
| Check heat and power | Overview | Overview |
| See sensors and warnings | Monitor | Telemetry, Flue monitor, Fault history |
| Inspect fuel tables | Fuel settings | Fuel settings |
| Preview [QuickCal](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Calibration) | Fuel presets | Fuel presets |
| [Record or open a file](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Logging) | Logs & replay | Data logging, Replay |
| See [factory tests](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Checkout) | Checkout | Checkout |
| Save [settings](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Backups-and-restore) | Backups & reports | Backups & reports |

## Why are controls unavailable?

- **Replay** reads a saved file. It cannot change the stove.
- **Simulation** can change virtual settings and demonstrate outputs. Its readings and presets are teaching examples, never tuning recommendations.
- **Connected read** can show live readings and save data. The app disables control, setting changes and output tests on real connections.
- **Bench writes** belong to [separate research tools](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Bench-results). No firmware programming command is included in this app.

**Connection** starts a new session when you change sources. Save your work first. Different [firmware versions](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Firmware) expose different controls. For example, 2.02 has no matched QuickCal calculator.

## How do I recognize a connected reading?

Opening a port can reset hardware. Only use an independently verified, isolated [J3 connection](https://github.com/OpenMaxFire/OpenMaxFire/wiki/J3-and-J5) with no reset lead. On the desktop, **Connection → Serial (read only)** lists available devices. Check the selected port even if the app preselects one. **Auto baud** checks the serial speed. After acknowledging read-only access and choosing **Connect**, look for **Read only**, the expected port and the exact firmware version. If identification fails, see [Connection problems](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Connection-problems).

### Sources

[App guide](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/app/README.md) · [Shared workspace](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/src/openmaxfire/app/workspace.py) · [Safety policy](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/SAFETY.md)

---

[All guides](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Home)  /  **OpenMaxFire**  /  Next • [Install the app](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Getting-started)
