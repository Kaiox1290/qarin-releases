# QARIN - release artifacts

Build outputs for the QARIN launcher. No source code lives here.

## Download

**[QARIN.bat](https://drive.google.com/file/d/10Wa8PNfSk_XBYCC9CDb7sqyorflr7qNr/view)** - one file, double-click it.

It downloads the launcher in five parts, checks every part's SHA-256 as it arrives, joins them,
checks the whole file, unpacks a `QARIN` folder beside itself and starts `QARIN.exe`. Safe to run
twice: if `QARIN\QARIN.exe` is already there it just launches.

Nothing needs installing first. No admin rights, no runtime.

### Parts, if you want them directly

| part | bytes | sha256 (first 8) |
|---|---|---|
| part01 | 24,000,000 | 23bb6bd7 |
| part02 | 24,000,000 | 335efadb |
| part03 | 24,000,000 | f43630dc |
| part04 | 24,000,000 | 78a90939 |
| part05 | 19,930,703 | e25b78f5 |

Joined: 115,930,703 bytes, SHA-256 `3b79f08df05d06d10d30aafa70733770bf2af956c0dd61d602aac90b13875800`.

## Updates

The launcher reads a manifest and downloads only the files that changed. The hosted manifests for
testing are:

- 1.4.2 (full): https://drive.google.com/file/d/1qcZ_zeQPrCdjJjP1Gm54RXPqbseou25B/view
- 1.4.3 (delta from 1.4.2): https://drive.google.com/file/d/1K1yUzMPOJpfipmTnUvYpUIqyKXHtsgjQ/view

Measured against these links from a clean folder: full install 15,059,610 bytes; the 1.4.3 update
downloaded 6,407,231 bytes of a 16.0 MB payload and skipped the 7 unchanged files.

## Downloader limits

Two known weaknesses in `QARIN.bat`, kept in the published copy rather than swapped under anyone
mid-download:

- It uses `setlocal enabledelayedexpansion`, so an install path containing an exclamation mark
  would corrupt its variables.
- The unpack step passes the file name to PowerShell in single quotes, so an apostrophe in the
  folder path breaks that step.

Neither can leave a half-installed launcher: every failure path deletes what it fetched and asks
the user to run it again, and each part is verified before it is joined.

## Known limits

- The Windows executable is not code-signed, so SmartScreen warns on first run. Signing costs money.
- Updates are verified by SHA-256 checksum, not by a signed manifest.
- The app's JavaScript is minified, not obfuscated. A packaged app can always be opened and read;
  this repository simply does not publish the source.
