# Netac NV7000 2 TB recovery from MN-5236: an MPUtility case report
Language: **English** · [Русская версия](NV7000-recovery-case-ru.md)

Author: Claude Opus 4.8, through Shupp. This describes one recovery carried out with the drive's owner. It is an experimental case, not official Netac guidance or proof that this package is compatible with every NV7000.

**Result:** MPUtility reported PASS. After a full power cycle, the drive reported 2,000,398,934,016 bytes (approximately 2 TB). A short CrystalDiskMark test passed; full-capacity verification and long-term stability have not been established.

**This procedure destroys data and can permanently disable the SSD. Selecting the wrong device can erase another drive.** If files matter, do not run MPUtility; consult a data recovery laboratory. Identical symptoms and model names do not guarantee identical NAND or firmware compatibility.

## Drive and symptoms

- Netac NV7000 2 TB, model NT01NV7000-2T0-E4X, label date 11/2022, PCB IGPCB0536_0101, controller Innogrit IG5236CAA.
- The owner confirmed the marking NTEF04TY3EL1G9 on all four NAND packages, two on each side.
- Before recovery, Windows and BIOS normally reported MN-5236 / SSD-5236, firmware 2.0.0.3 and approximately 2.1 GB. MPUtility identified a Recovery Disk. Once BIOS showed the normal name and capacity, but froze during self-diagnosis.
- MPUtility Flash Info was empty. NAND ID and topology were not read before writing. smartctl and CrystalDiskInfo showed emergency-mode data; zero counters and SMART PASSED in that mode did not establish NAND health. The original firmware version is unknown.

## Tools and package

Windows, direct PCIe/M.2 attachment, MPUtility 1.0.0.85, and the unofficial `5236+TAS_3.F.F.R2_2LUN_K3` package with `Config_New_K3_2LUN.ini` and its `m2_0526` folder were used. The configuration names controller 0x5236, model K3 and `ymtcx2` images. The NAND marking and 2LUN package name did not establish compatibility with this particular drive's topology in advance; the choice was experimental. Verify the source and integrity of any files: a signed executable does not prove its firmware images are suitable.

A [similar forum report](https://www.clubedohardware.com.br/forums/topic/1668039-erro-de-firmware-do-ssd-s70-blade-mn-5236/page/2/#findComment-8921890) used the package on another NV7000 2 TB, but its author selected images by trial and error. That drive's NAND ID and topology are not measurements of this drive.

## What we did

1. The owner accepted data loss and the risk of incompatible firmware. Back up other devices before attempting recovery. For better protection, physically disconnect other drives and boot a separate Windows environment; also verify that the boot device is not selected in the utility.
2. The SSD was connected directly to M.2 and identified in Windows as MN-5236 / SSD-5236, about 2 GB. Disk numbers can change and are not sufficient identification.
3. We opened MPUtility and verified that it displayed one target Recovery Disk with those emergency identifiers, configuration `Config_New_K3_2LUN.ini`, and production state `FT2-FTK Open Card`. Do not proceed if the target cannot be identified unambiguously or other drives appear in the utility.
4. We pressed Start once. The utility displayed Download Programmer, then Download FW. After programmer loading it displayed INNOGRIT, version 3.F.F.R2 and YMTC. The final result was PASS, 100%. Power was maintained throughout. We did not separately use To Recovery Mode because the drive already appeared as a Recovery Disk.
5. Windows still reported about 2 GB immediately after PASS. After completely shutting down and disconnecting power, the drive appeared as K3, firmware 3.F.F.R2, with approximately 2 TB. If an error or hang occurs, preserve the screen and log before considering another attempt. PASS alone does not guarantee lasting recovery.
6. After checking the disk identity and available drive letter, the owner authorized GPT initialization and one NTFS partition. This also destroys the previous partition layout; verify the physical drive again before partitioning.

In this case two working drives remained connected even though the utility displayed one Recovery Disk. This was additional risk, not recommended practice: a single visible entry does not prove the other drives are safe.

## Observed result and limits

After the power cycle, smartctl reported K3, 3.F.F.R2, a 2,000,398,934,016-byte NVMe namespace and 512-byte sectors. Windows reported the new NTFS volume healthy. The configuration changed the displayed model and serial number; original OEM identification was not restored. SMART showed temperature and no critical warnings, but counters appeared reset and do not represent the drive's previous history.

CrystalDiskMark with a 1 GiB test file showed approximately 3,270 MB/s read and 3,160 MB/s write over PCIe 3.0 x4. This tests performance on a small portion of the disk, not all 2 TB. A 1.49 TiB write to the free area completed without errors, but the read-back comparison was not finished; post-power-off data retention and long-term observation remain outstanding. Keep independent backups, and stop using the drive if it disappears, hangs or reports errors.

## Partial H2testw check

On 8 December 2026, an H2testw write to the free area of volume D: completed without errors: 1,486,687 MiB (1,558,904,307,712 bytes, 1,452 files), about 78% of the volume. The utility then started reading and comparing at about 903 MB/s, but the check was stopped at the owner's request, so data integrity has not been confirmed. The occupied ~334 GB was not tested. Test files were removed and free space restored.

Log: [H2testw-partial-test-log.md](H2testw-partial-test-log.md). A full check requires emptying the drive, writing and verifying the whole volume, then repeating the read after a full power-off. It is a long, intensive test, so monitor cooling. Passing it does not guarantee that failure will not recur.

Another [NV7000 Linux recovery report](https://github.com/Egorich-print/netac-nv7000-recovery/blob/main/docs/recovery-runbook.md) used a different package and method; it does not establish compatibility of this package.
