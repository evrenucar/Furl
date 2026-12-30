# Using Furl

- [Desktop app](#desktop-app) · [Right-click menu](#right-click-menu) · [Compression levels](#compression-levels) · [Versioned folders (snapshots)](#versioned-folders-snapshots) · [Self-extracting archives](#self-extracting-archives)
- [Command line](#command-line) · [Supported archive formats](#supported-archive-formats) · [Symbolic links](#symbolic-links) · [Installation & updates](#installation--updates) · [Linux](#linux) · [Limits](#limits)

## Desktop app

Drag and drop files onto the Furl window to pack (**Furl**) them, or drop an archive to extract (**Unfurl**) it. Open archives work like a regular folder: browse directories, search, double-click to preview a file, drag files in or out, and delete entries. The visual strip at the top shows a breakdown of what is inside the archive.

| | |
|---|---|
| ![Furl Home view](images/home.png) | ![Creating a new archive](images/create.png) |

During an operation, live CPU and memory meters show resource usage:

- **Pause** halts work immediately so your PC stays responsive until you resume.
- **Background** keeps running at lower CPU and disk priority so other apps stay smooth.

When a job finishes, Furl shows a summary of the resulting size and time. In **Settings**, you can configure the theme (Light, Dark, or System), language (English or Simplified Chinese), Compact UI mode, default compression level, default output folder, and **Processor use** (how many threads Furl may use).

## Right-click menu

Furl groups all File Explorer actions under a single **Furl** submenu:

- On files/folders: **Furl here** (packs immediately with defaults) and **Furl into an archive...** (asks for name, format, level, and password).
- On archives: **Unfurl here**, **Unfurl to...**, and (for `.furl` archives) **Test archive**.

Quick menu operations show a compact progress window that closes automatically when finished.

![Compact progress window](images/small-window.png)

On Windows 11, an installed copy (`Furl-Setup.exe`) appears in the primary right-click menu. On recent Windows 11 updates that group third-party menus under **App extensions**, click **Customize menu** at the bottom to promote Furl back to the top level. Portable (non-installed) copies on Windows 11 appear under **Show more options**. On Windows 10, Furl appears directly in the standard right-click menu.

## Compression levels

| Level | Flag | Best For & Trade-offs |
|---|---|---|
| **Store** | `-0` | Packaging files with checksums and zero compression. |
| **Fast** | `-1` | Large folders when speed matters most. Leaves already-compressed files untouched. |
| **Balanced** | `-2` | Everyday default. On average, smaller than 7-Zip Ultra (`-mx9`) while packing dozens of times faster on modern multi-core PCs. |
| **Maximum** | `-3` | Archiving and sharing. Losslessly recompresses JPEGs and all supported already-compressed files (ZIP, Office, PNG, PDF, etc.) while staying fast to unpack. |
| **Ultra** *(experimental)* | `-4` | Smallest possible `.furl` size. Much slower to pack and up to **8× slower to unpack** than Maximum. Hidden in the desktop app until enabled in **Settings**. Because it is new, verify important archives after creation (`furl t` or **Test archive**). |

## Versioned folders (snapshots)

A single `.furl` archive can keep multiple point-in-time snapshots of a folder, much like an incremental backup. Furl checks file sizes and modification times, reads only new or changed files, and deduplicates shared content across versions — saving another snapshot of a 4,500-file folder takes under a second when little has changed. *(If a tool edits a file without changing its size or modification time, pass `--read-all` on the command line to force a full re-read.)*

In the desktop app, choose **Keep versions** when creating an archive, then open the **Versions** view to add new snapshots, switch between past states, extract files from any version, or delete old versions to reclaim space. On the command line, use `furl s`, `furl v`, and `furl f`.

Furl writes all new data to disk before updating the archive index, so a power outage mid-snapshot leaves all earlier versions intact.

<img alt="Archive versions list showing what each snapshot added" src="images/versions.png" width="640">

```bash
furl s work.furl D:\Work              # Save a new snapshot
furl s work.furl D:\Work --keep 5     # Save a snapshot and keep only the latest 5
furl v work.furl                      # List all versions in the archive
furl x work.furl -v 3 -o D:\Old       # Extract version 3
furl f work.furl 1-9                  # Delete versions 1 through 9 and reclaim space
```

If a file cannot be read during a snapshot — or an entire drive is disconnected — Furl carries that file forward from the previous version and warns you. When that happens, `--keep` will not delete older versions until all files are readable again.

## Self-extracting archives

Give a new archive the `.furl.exe` extension (or pass `-sfx` on the command line) to create a Windows self-extracting archive. Recipients on Windows 10 or 11 can double-click it to unpack without installing Furl. It adds ~1.6 MB for the extractor stub, prompts for a destination folder, and can optionally suggest a file to open afterward (for example, `setup.exe`, via `--open` on the CLI). Note that Windows hides `.exe` extensions by default, so recipients typically see `photos.furl` with Furl's icon.

Because Furl executables are not code-signed, Windows displays a "Windows protected your PC" / "unknown publisher" warning when running a `.furl.exe` downloaded from the internet.

<img alt="Self-extracting archive dialog prompting for a destination folder" src="images/self-extracting.png" width="460">

Self-extracting archives also accept command-line options for automation:

```bash
photos.furl.exe -s -o D:\Restored     # Silent extraction (no window; overwrites existing files)
photos.furl.exe -?                    # Show all options (-o/-d, -p, -y, -s)
```

> **Note:** In `.furl.exe`, `-s` means **silent mode** and **overwrites existing files without prompting** (unlike the `furl` CLI, where `-s` skips existing files). In `-s` mode, `.furl.exe` exits with `0` on success, `1` on error, `2` on invalid arguments, and `3` if a password is missing or wrong.

## Command line

### Commands

```bash
furl a photos.furl D:\Photos          # Create an archive or add files to an existing one
furl a photos.furl.exe D:\Photos      # Create a Windows self-extracting archive
furl x photos.furl -o D:\Restored     # Extract files
furl l photos.furl                    # List archive contents
furl t photos.furl                    # Verify every checksum without extracting
furl d photos.furl "old/*"            # Delete matching entries from an archive
furl i photos.furl                    # Show archive format, versions, and compression stats
furl m backup.furl D:                 # Experimental (Admin): image a live Windows drive as a .vhdx
furl m system.furl C: --disk          # Experimental (Admin): image the entire physical disk containing C:
```

*About `furl m` (experimental):* Captures a live Windows volume or physical disk (or a `.img`/`.vhdx` file on Windows or Linux) into a versioned `.furl` archive as a `.vhdx` virtual disk file. Extracting it writes a regular `.vhdx` file that you can mount in Windows — Furl never writes back over a physical drive.

### Common flags

| Flag | Description |
|---|---|
| `-0` to `-4` | Compression level (`-2` Balanced is the default; `-4` Ultra is `.furl`-only) |
| `-p <password>` | Encrypt a new archive or decrypt a password-protected one |
| `-o <folder>` | Output directory for extraction (default: current directory) |
| `-x <pattern>` | Exclude files matching a wildcard pattern (repeatable) |
| `-t <N>` | Limit worker threads (`0` uses all logical processors) |
| `-c <text>` | Attach a comment (`.furl`, `.furl.exe`, `.zip`) |
| `-v <N>` | Target a specific snapshot version (`x`, `l`, `t`, `i`) |
| `--keep <N>` | Keep only the latest `N` versions (`s`, `m`, `f`) |
| `--read-all` | Re-read every file during a snapshot regardless of unchanged size/timestamp |
| `-sfx`, `--open <name>` | Windows only: create a `.furl.exe` and optionally suggest a file to open after extraction |
| `--background` | Run at reduced CPU and disk I/O priority |
| `-y` / `-s` | Overwrite existing files without prompting (`-y`), or skip them (`-s`) |
| `--links-outside <mode>` | Windows only: handle links pointing outside input folders (`follow`, `skip`, `ask`) |
| `--no-card` | Windows only: disable optional Vulkan GPU acceleration when unpacking |
| `-q` | Quiet mode |

### Exit codes

- `0` — Success
- `1` — Operation failed or some files were skipped
- `2` — Invalid command-line arguments
- `130` — Interrupted via `Ctrl+C`

Run `furl` with no arguments for the complete list of commands and flags.

## Supported archive formats

When creating an archive, the file extension determines the format:

| Format | Open & Test | Create & Update | Passwords |
|---|---|---|---|
| **Furl** (`.furl`, `.furl.exe`) | Yes | Yes | Yes (encrypts filenames) |
| **ZIP** | Yes | Yes | Yes (filenames remain visible) |
| **7z** | Yes | Yes | Yes (encrypts filenames) |
| **TAR, TAR.GZ, TAR.BZ2, TAR.XZ** | Yes | Yes | No |
| **TAR.ZST** | Yes | Windows 11 & Linux only | No |
| **RAR, ISO, CAB, LZH, WIM, DEB, RPM, MSI, DMG, VHD, etc.** | Yes | Read-only | Open only |
| **Single-file `.gz`, `.bz2`, `.xz`, `.zst`** | Yes | Read-only | No |

Multi-core packing works across these writable formats as well. Furl cannot create RAR archives due to WinRAR's proprietary license. Because TAR and ISO formats do not store content checksums, `furl t` cannot verify their file data against corruption and will say so.

Furl reads `.furl` and standard `.zip` files itself. For other formats, it uses the system archive library and 7-Zip's library (`7z.dll` bundled next to Furl on Windows, or `7z.so` from 7-Zip 23+ on Linux), including `.7z` archives compressed with Zstandard.

## Symbolic links

A symbolic link or junction (a special link pointing to another file or folder) can reference files outside the folder you meant to pack.

- **Packing on Windows (desktop app):** Before packing anything outside the selected folder, Furl lists every external link and asks whether to include its target.
- **Packing on Windows (CLI):** Furl follows links by default and prints a notice; pass `--links-outside skip` to exclude external targets.
- **Packing on Linux (CLI):** Symbolic links are stored as links rather than following their targets.

![Dialog asking whether to include files referenced by external links](images/links.png)

- **Extracting on Windows:** Furl never creates symbolic links during extraction (from `.furl` or other formats) and reports any skipped links.
- **Extracting on Linux:** Symbolic links are extracted as links (created last, after all regular files); device nodes, pipes, and unresolvable hard links are skipped and reported.

## Installation & updates

On Windows, `Furl-Setup.exe` installs Furl into `Program Files` and lets you opt into File Explorer menu integration, `.furl` file association, "Open with" entries for other archives, and adding `furl` to your system `PATH` (so you can run `furl` from any terminal window). Most of these options can be changed later in **Settings**.

When update checks are enabled, Furl queries GitHub at most once per day, sending nothing except its current version number. Nothing is downloaded or installed until you click to confirm, and every update is verified against a signed release manifest (RSA/SHA-256) using a public key hardcoded in Furl, checking the downloaded installer's SHA-256 before running it. You can turn update checks off in **Settings**.

To downgrade to an older version, uninstall the newer one first.

## Linux

The Linux command-line binary (`furl`) is available for **x86-64** (with AVX2 / `x86-64-v3`) and **ARM64** (with CRC32 instructions). It runs on any distribution with **`glibc` 2.17 or newer** (most distros since 2014; Alpine/musl is not supported).

- `.furl` and standard `.zip` files require no external libraries.
- Other archive formats use `libarchive.so.13` and `7z.so` (7-Zip 23+) if installed on your system.
- Unix file permissions and symbolic links are preserved; file owners, ACLs, extended attributes, and hard links are not.

To install, extract the release archive and place `furl` somewhere on your `PATH` (for example, `~/.local/bin` or `/usr/local/bin`).

## Limits

- **Version compatibility:** Furl always opens archives created by older versions (back to 1.0), but archives created with Furl 1.6+ require Furl 1.6 or newer to open.
- **Multi-volume archives:** Furl can open split archives (such as `.7z.001`, `.zip.001`, and multi-part RAR), but cannot create them.
- **Corruption & recovery:** `.furl` archives detect corruption via checksums, but do not include repair data (recovery records). A damaged block affects every file that depends on it; all unaffected files still extract cleanly, and Furl lists which files were lost.
- **Memory usage:** On a 5.9 GB Rust build folder with 24 threads (Furl 1.6.0), peak RAM was **1.3 GB** (`-1`), **1.7 GB** (`-2`), **2.3 GB** (`-3`), and **2.4 GB** (`-4`) to pack, and up to **2.2 GB** to unpack. Limiting threads (via **Processor use** in Settings or `-t 4`) substantially reduces peak memory usage.
- **Unpreserved metadata:** File owners, ACLs, extended attributes, creation timestamps, and hard links (extracted as separate files) are not preserved.
