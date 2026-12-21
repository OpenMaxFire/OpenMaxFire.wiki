# Which firmware is in my MaxFire?

**Use the controller’s reported version.** A stove model, a filename and a settings format each answer a different question. A replacement chip can even report a different serial number from the stove’s nameplate.

For a saved OpenMaxFire session, find the firmware, build and data format under identity. Compare all three with the recorded profile. The table covers **MaxFire 110/115 with the PIC16F877A**.

| Application | Expected format | Normal serial rate | What distinguishes it |
| --- | --- | --- | --- |
| 2.02 | 04 | 9,600 | Original recovered controller. Operating state is T0C. T08 shows flashing lights. No paired BixCheck build recovered. |
| 2.06 | 05 | 9,600 | Operating state moves to T09. T08 now describes igniters. The preserved release includes separate programmer and Downloader files. |
| 2.70 | 07 | 19,200 | Expanded thermostat, lean-burn and trim settings. A change from 2.06 affects speed **and** settings layout. |
| 2.71 | 07 | 19,200 | Adds T1E, a low-burn threshold. The paired PC program changes fuel choices and flue logging. |

The loader listens at 9,600 even when the application runs at 19,200. [Identify the port](https://github.com/OpenMaxFire/OpenMaxFire/wiki/J3-and-J5) before investigating a [connection problem](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Connection-problems).

**Where does [OMF-BL v1.0](https://github.com/OpenMaxFire/OpenMaxFire/wiki/OMF1) fit?** This bootloader starts before any of these four programs. The version you see in a stove report identifies the main program. It cannot tell you which bootloader started it. [Compare bootloaders](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Bootloaders).

For a full programmer file, compare the [application and loader regions](https://github.com/OpenMaxFire/OpenMaxFire/blob/19ba98e30a8f201a9bca65531418baab6042dd1f/docs/preservation/image-identity.md) separately. Two programs with the same version can differ because earlier updates left different data in unused positions. The [archive review](https://github.com/OpenMaxFire/OpenMaxFire/blob/19ba98e30a8f201a9bca65531418baab6042dd1f/docs/preservation/archive-review.md) also explains the reconstructed 2.02 Downloader.

## Read a saved exchange

| Example reply | Meaning |
| --- | --- |
| `CR0b02` | Major version 02 |
| `CR0c70` | Minor version 70, giving **2.70** |
| `CR0807` | This program expects layout 07 |
| `AR0205` | The settings still carry layout 05. Stop here and [check the mismatch](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Upgrades-and-migration). |

This example combines the version fields with an [emulated update result](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/research/bootloader/audit/format-results.json). A program can identify itself correctly with incompatible settings. Read the full identity before choosing a software profile. The two 07 versions share a layout number.

## How full is the chip?

The [memory map](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Memory-and-startup) allows **7,808 logical application words**. The following counts distinguish what a file supplies from what an updated chip can contain.

| Version | Words in Downloader file | Positions skipped | Non-erased application words on two example histories |
| --- | ---: | ---: | --- |
| 2.02 | No separate file here | — | 7,802 on the original read |
| 2.06 | 7,599 | 209 | 7,802 after 2.02 • 7,732 in the factory image |
| 2.70 | 7,681 | 127 | 7,802 from the original line • 7,752 from factory 2.06 |
| 2.71 | 7,755 | 53 | 7,802 from the original line • 7,793 from factory 2.06 |

The two starting images are preserved. Later counts are predictions from applying the intervening updates in order. A skipped address retains its previous contents. A non-erased word can be code, data or a leftover. **None of these counts proves free patch space.**

## Other versions

**A missing version can be real.** For example, the archive contains references to **2.73** but no authenticated image. Leave unmatched firmware unclassified, even when the settings format looks familiar.

To request support, email [contact@openmaxfire.com](mailto:contact@openmaxfire.com) or [open a GitHub issue](https://github.com/OpenMaxFire/OpenMaxFire/issues/new?template=preservation_lead.yml). A [report with the model and version](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Contribute#report-unsupported-firmware) is enough to start.

See [model identification](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Identify-your-stove), [BixCheck versions](https://github.com/OpenMaxFire/OpenMaxFire/wiki/BixCheck) and the [archive](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Archive).

## Sources

[Four firmware builds](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/reverse-engineering/firmware-comparison.md) · [File counts](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/src/openmaxfire/firmware_catalog.py) · [Application reconstruction](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/tools/omf_images.py) · [Reproducible counts](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/tools/check_wiki.py)

---

[All guides](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Home)  /  **Bixby software**  /  Next • [Memory and startup](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Memory-and-startup)
