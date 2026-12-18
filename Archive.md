# Manuals, photos and original software

**Start with the board family.** A file bearing the Bixby name can be for a different processor, a different settings layout or a different programming tool.

## At the stove

- [Model 115 owner manual, 2020866 Rev. A](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/preservation/original/manuals/7346103.pdf) · [Readable summary](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/manuals/maxfire-owner-manual-2020866-rev-a.md). Use the printed page numbers for fault charts on pp. 29–30 and wiring Figure 37 on p. 31. The PDF includes two front pages.
- [Installed photographs](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/hardware/installed-controller-photographs.md) · [Controller front and back](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/hardware/bare-controller-photographs.md) · [Photo and connector lookup](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Connector-directory).
- [Related 9067-0404 drawing](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/preservation/original/diagrams/maxfire-mother-board-pinout.jpg). The photographed board is 9067-0604. See [differences and unknowns](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Main-board).
- [BixCheck service manual](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/preservation/original/manuals/1394047.pdf) · [Which features correspond to which version?](https://github.com/OpenMaxFire/OpenMaxFire/wiki/BixCheck)

## Preserved software

This list covers the copies OpenMaxFire has recovered. Other Bixby releases exist. If you find an unlisted version, [email support](mailto:contact@openmaxfire.com) or [open a GitHub issue](https://github.com/OpenMaxFire/OpenMaxFire/issues/new?template=preservation_lead.yml) so we can investigate. [What to include](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Contribute#report-unsupported-firmware).

| Family | Internet Archive copy | What is preserved |
| --- | --- | --- |
| 110 / 115 | [2.02](https://archive.org/details/bixby-maxfire-110-115-firmware-2.02) | Original-controller read. No paired 5.x installer established. |
| 110 / 115 | [2.06 and BixCheck 5.0.21](https://archive.org/details/bixby-maxfire-110-115-firmware-2.06-bixcheck-5.0.21) | Vendor package with separate PICkit and Downloader files. |
| 110 / 115 | [2.70 and BixCheck 5.5.00](https://archive.org/details/bixby-maxfire-110-115-firmware-2.70-bixcheck-5.5.00) | The PC software contains an embedded application update. |
| 110 / 115 | [2.71 and BixCheck 5.5.01](https://archive.org/details/bixby-maxfire-110-115-firmware-2.71-bixcheck-5.5.01) | Later format 07 release. |
| 110 / 115 | [Stock bootloader](https://archive.org/details/bixby-maxfire-110-115-stock-bootloader) | Extracted regions for comparison. **Incomplete chip image.** |
| 120 / UBB | [3.01 and BixCheck 6.1.00](https://archive.org/details/bixby-maxfire-120-ubb-firmware-3.01-bixcheck-6.1.00) | Separate PIC18F4620 family, assembly 2051936. [Version notes](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/preservation/README.md). |

## Verify a file

Use the [manifest](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/preservation/MANIFEST.md) to match the exact file and SHA-256. A ZIP and a file extracted from it have different hashes. Check [provenance](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/preservation/PROVENANCE.md) before treating a derived image as a factory release. An exact file match does not certify suitability for a stove.

For the current project use [OpenMaxFire downloads](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/downloads/README.md). The original vendor files retain their original rights. Read [which images include settings](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Upgrades-and-migration) before comparing them.

---

[All guides](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Home)  /  **Research and records**  /  Previous • [Evidence guide](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Evidence)  /  Next • [Help fill gaps](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Contribute)
