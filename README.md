<h1 align="center">Passmark Osforensics - Digital Forensics Investigation Toolkit for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-8957e5?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><i>Passmark Osforensics - digital forensics, file signature analysis, deleted file recovery, memory imaging</i></p>

<p align="center"><img src="./assets/cover.png" alt="Passmark Osforensics on Windows, reference page banner" width="100%"></p>

<h2 align="center">Windows Installer</h2>

<p align="center">
  <a href="https://giangward.github.io/passmark-osforensics/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Passmark Osforensics

Passmark OSForensics is a digital forensics platform from Passmark Software for Windows investigators. It bundles file signature analysis, deleted file recovery, memory imaging, and timeline correlation into a single investigation workspace.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 4 GB | 16 GB or more |
| Network | Internet access for activation | Isolated analysis LAN or offline activation |
| Storage | 2 GB free for install plus evidence space | SSD with dedicated evidence volume |
| Case data | NTFS or FAT32 evidence drive | Write-blocked evidence source, separate output disk |

## Recipes

### Recipe 1: Create a case and add an evidence drive

Set up a working case before touching any source media.

1. Open OSForensics and click **New Case** on the start panel.
2. Name the case, choose the case folder, and set the examiner field.
3. Click **Add Device** and select the physical drive or image file.
4. Confirm the hash calculation completes before proceeding.

**Gotcha:** Never mount a live evidence drive read-write. Use a hardware write blocker or add it as an image.

### Recipe 2: Recover deleted files from an NTFS volume

Pull back deleted files before they are overwritten.

1. Select the evidence device in the left tree and open **Deleted Files**.
2. Choose the partition and click **Scan** to enumerate recoverable entries.
3. Sort by deletion time or file type to narrow the list.
4. Tick the target files, then click **Recover** and pick an output folder on a separate disk.

**Gotcha:** Recovered file names may be lost. Rely on file signature detection rather than extension when triaging.

### Recipe 3: Run file signature analysis on a suspect folder

Verify that file contents match their extensions.

1. Open **File Signature Analysis** from the main toolbar.
2. Point it at the folder or device to scan and start the analysis.
3. Review rows flagged as mismatched between header and extension.
4. Export the results to CSV for the case report.

**Gotcha:** Office documents are ZIP containers, so a docx flagged as ZIP is expected. Check the inner structure before calling it a mismatch.

### Recipe 4: Capture a memory image from a running system

Acquire volatile memory while the machine is still live.

1. Launch **OSForensics Capture Memory** on the target host.
2. Select the output path and choose the raw or AFF4 image format.
3. Start the capture and wait for the progress bar to finish.
4. Record the MD5 and SHA-1 hashes shown in the completion dialog.

**Gotcha:** Memory images are large. Confirm free space on the destination exceeds installed RAM before starting.
​
### Recipe 5: Build a timeline from file system artifacts
​
Correlate timestamps across the case into one view.

1. Open **Timeline** and choose the device or folder to include.
2. Select the artifact sources (MFT, registry, event logs) for the run.
3. Set the time range and click **Generate**.
4. Filter the timeline by keyword or timestamp cluster to isolate activity.

**Gotcha:** Timezone handling matters. Set the correct offset for the evidence source or events shift by hours.

### Recipe 6: Extract and search the registry offline

Inspect registry hives without booting the suspect system.

1. Go to **Registry Viewer** and load the hive files (SAM, SYSTEM, SOFTWARE, NTUSER.DAT).
2. Browse to the key of interest or use the search field.
3. Right-click a value to export or copy it into the case notes.
4. Save the search results as part of the case evidence list.

**Gotcha:** NTUSER.DAT is per-user. Load each profile hive separately or you will miss user-specific keys.
​
## FAQ

### Can OSForensics image a drive while Windows is running?

Yes, it can capture a live memory image and acquire logical or physical drive images from a running system, though a write blocker and offline acquisition remain best practice for evidentiary work.

### Does OSForensics verify evidence integrity with hashing?

Yes. Devices, images, and memory captures are hashed with MD5 and SHA-1, and hashes are stored in the case for later verification.

### Can I analyze a disk image instead of a physical drive?

Yes. Add the image file (raw, E01, or AFF) through the Add Device dialog and OSForensics treats it as a readable evidence source.

### Does OSForensics support building a case timeline from multiple sources?

Yes. The Timeline module merges MFT, registry, and event log timestamps into a single correlated view for the case.

## Notes

OSForensics is a commercial product of Passmark Software. Windows is a trademark of Microsoft Corporation. Feature names and menu paths referenced here follow the current Passmark OSForensics release and may change between versions.

<!-- m:626a15c43c -->

