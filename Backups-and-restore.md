# Which backup should I keep?

**Keep the original settings JSON for each MaxFire 110/115 controller and retain any complete programmer backup separately.** The JSON includes all 256 EEPROM bytes and the firmware identity. A printed settings report is useful for comparing values, but cannot restore the complete image. A settings backup alone cannot recover a missing program or [bootloader](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Bootloaders).

[How to identify a firmware file](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Firmware-files) · [Why a downgrade is different from a restore](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Settings-conversion)

## Choose the right record

| Record | What it contains | What it can establish |
| --- | --- | --- |
| OpenMaxFire EEPROM backup | All 256 bytes, controller identity, format and checksum results. New backups also include a SHA-256 fingerprint of the EEPROM bytes. | Exact byte comparison and a profile-matched restore preview. |
| BixCheck 5.5 Monitor report | All 82 named fuel settings | Displayed values can match even when reserved bytes differ. |
| Grouped BixCheck report | 70 settings | For format 07 this omits both thermostat values, six lean-burn settings and four flags. On 05 it omits A9A. |
| Complete programmer read | May include program memory, loader, EEPROM, configuration and user ID words | The actual captured regions must be checked separately before claiming full-device recovery. |

No matching BixCheck report format has been verified for firmware 2.02. Keep its JSON backup and compare the [decoded fields](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Settings-map).

The [preservation guide](https://github.com/OpenMaxFire/OpenMaxFire/blob/19ba98e30a8f201a9bca65531418baab6042dd1f/docs/preservation/image-identity.md#what-to-preserve) separates a settings backup, a J3 program export on later OMF loaders and a full programmer read. A downgrade can drop settings. Converting back cannot recreate them without the original.

## What makes two backups compatible?

1. Record the stove nameplate, board revision and capture date alongside the original file. Stored serial numbers can be placeholders or belong to a replacement board.
2. Check the exact firmware profile, [saved format and checksum](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Data-formats). The public exact-profile checker rejects a 2.70 backup for a 2.71 restore even though both use format 07. The private previews treat conversion to a new profile as a separate step. A raw byte dump alone lacks the required profile history.
3. Keep the original file unchanged. A fingerprint helps detect later changes to the saved bytes. The controller checksum separately tests its own covered range. Neither confirms that a file belongs to your stove.

OpenMaxFire checks for missing bytes, duplicate JSON keys and disagreement between the raw bytes and address table. A faithful backup can still contain an invalid controller checksum. Preserve it for diagnosis. Ordinary editing and restore require a valid starting image. The restore planner also protects identity, reserved locations and unknown bits.

## Compare a backup and a report in the simulator

Open **Backups & reports**, or start a fresh simulated session with `openmaxfire --profile 2.06 shell`. Enter the following lines in that shell, using new filenames in a writable directory.

```text
backup -o example-206.json
report -o example-206.txt
report example-206.txt
restore example-206.json
```

The first two commands save files on your computer. The last two compare them with the same simulated controller. With no intervening changes, expect matching reported fields and no restore changes. The restore command shown only previews. The desktop, browser and terminal applications keep physical connections read-only.

## When the checksum fails

On one archived 2.06 controller, three initial captures stored `D168`. Five later captures, including one after a cold start, stored the correct `576B`. All **254 other bytes stayed identical**. This is evidence for a checksum-only repair on that controller. It cannot establish that another image contains correct settings. Recalculating a checksum does not [convert a layout](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Upgrades-and-migration).

To reproduce the comparison from a source checkout with the package installed, run `python examples/replay_configuration.py`. It reads ten archived captures, including two matching 2.02 backups. No serial connection is needed.

For an interrupted operation, preserve the original backup, change record and traffic logs. Simulator recovery checks that the observed changes match the beginning of the recorded operation. It never rolls back automatically. See [After an update](https://github.com/OpenMaxFire/OpenMaxFire/wiki/After-an-update) for physical troubleshooting.

## Evidence

[Backup and restore rules](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/api/configuration.md) · [Report formats](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/reverse-engineering/configuration-reports.md) · [Archived comparison](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/examples/replay_configuration.py) · [Application walkthrough](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/app/README.md) · [Backup reader](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/src/openmaxfire/backup.py)

---

[All guides](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Home)  /  **Settings and backups**  /  Previous • [Calibration](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Calibration)  /  [Back to the index](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Home#browse-the-guides)
