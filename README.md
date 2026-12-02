# RecoverySuite

> **Closed-source project.** The code is in a private repository, so this page is an overview only. It is not a plan: built and tested: version 1.5 with a Windows installer and a native Mac version.
> Demos and screen shares are available on request.


A free data-recovery suite for Windows, written in C# on .NET 8 with a WPF interface, plus a native Mac version in Swift. Current version: 1.5.

**Problem:** I needed a file back that had been deleted, and recovery tools are expensive or ad-filled.

## What it does
- Reads **NTFS, FAT12/16/32, exFAT, ReFS, ext2/3/4, HFS+ and APFS**, and finds deleted files in them.
- **Deep scan** carves free space for **157 file types**, and names found documents after their titles.
- Finds **lost partitions** on a physical disk and scans a single folder quickly.
- Makes **byte-for-byte backups** that tolerate bad sectors and verify with SHA-256.
- Opens **disk images** (raw, ISO, VHD, VMDK, E01, VDI, qcow2), can mount an image as a drive, and shows **drive health** (SMART).
- Shows a recovery chance for each file, finds duplicates, and resumes an interrupted scan.
- No telemetry and no licence keys.

## Engineering
- **639 automated tests.**
- Self-contained Windows installer (not distributed here).
- Mac version: native Swift/AppKit data-recovery and disk tools (separate private repo).

---
By [Farhan Siraj](https://github.com/farhansiraj). Built with Claude Code under my direction; open-source bases are credited above.
