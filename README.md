# Furl

**Small archives in seconds.** Furl is an open-source archiver for Windows (desktop app, right-click menu, command-line tool) and Linux (command-line tool). Its `.furl` format averages smaller archives than 7-Zip at its strongest setting (`-mx9`) while packing far faster on multi-core CPUs. It also opens and manages ZIP, 7z, RAR, TAR, and dozens of other formats.

**[Download the latest release](https://github.com/rockenrooster/Furl/releases/latest)** — use `Furl-Setup.exe` to install on Windows, or download the portable ZIP to run without installing. Linux binaries are available for x86-64 and ARM64.

![An archive open in the Furl Windows app](docs/images/archive.png)

## Compression & speed

On a modern desktop PC, Furl's default setting produces smaller archives than 7-Zip Ultra (`-mx9`) on average while finishing in seconds instead of minutes.

<!-- evidence: graph-overview -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/overview-dark.svg">
  <img alt="What becomes of 1 GB. Furl Fast: size 257 MB, time to pack 1.55 s, time to unpack 1.52 s; Furl Balanced: size 220 MB, time to pack 3.37 s, time to unpack 2.61 s; Furl Maximum: size 197 MB, time to pack 9.42 s, time to unpack 3.65 s; Furl Ultra: size 172 MB, time to pack 14.4 s, time to unpack 10.5 s; zstd: size 326 MB, time to pack 2.44 s, time to unpack 3.11 s; 7-Zip: size 244 MB, time to pack 103 s, time to unpack 10.6 s; 7-Zip Ultra: size 235 MB, time to pack 145 s, time to unpack 11.6 s" src="docs/images/overview-light.svg">
</picture>
<!-- end -->

*Average across 14 public datasets (3.7 GB total, normalized per GB via geometric mean), measured with Furl 1.6.0, 7-Zip 26.06, and `zstd` 1.6.0 on a 12-core/24-thread Ryzen 9 3900X (Windows 11, warm cache, antivirus off). Furl uses all 24 threads; default `zstd` caps at 4 and 7-Zip Ultra scales poorly past a few.*

<!-- evidence: levels -->
- **Balanced** (default, `-2`): **7% smaller** than 7-Zip Ultra (`-mx9`), **43× faster** to pack and **4× faster** to unpack on 12 cores (38% slower to pack than default `zstd`, 16% faster to unpack).
- **Maximum** (`-3`): **16% smaller** than 7-Zip Ultra, **15× faster** to pack, and **3× faster** to unpack.
- **Fast** (`-1`): **21% smaller** than default `zstd` and faster in both directions on 12 cores.
- **Ultra** (`-4`, experimental — opt-in in Settings): **27% smaller** than 7-Zip Ultra, but slow to pack and up to **8× slower** to unpack than Maximum (near 7-Zip Ultra unpack speeds).
<!-- end -->

### Results depend on file type

<!-- evidence: graph-kinds -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/kinds-dark.svg">
  <img alt="Smaller or larger than 7-Zip Ultra? Packages, packed files: Balanced −18 %; Office files, PDF, mail: Balanced −11 %; Sound: Balanced −10 %; Photographs and pictures: Balanced −7 %; Other text (JSON, XML, logs): Balanced −6 %; Databases, science, maps: Balanced −6 %; Games and 3D: Balanced −6 %; Source code: Balanced −4 %; Windows and Linux programs: Balanced +1 %; Fonts and translations: Balanced +4 %; Video: Balanced +6 %; Programs for ARM, Java, web: Balanced +7 %" src="docs/images/kinds-light.svg">
</picture>
<!-- end -->

See the [full benchmarks](docs/BENCHMARKS.md) — including the workloads where 7-Zip or `zstd` win, and commands to measure your own files.

## Trade-offs & limitations

- **Young, Furl-only format:** Only Furl opens `.furl` archives, and version 1.0 came out in December 2026. Keep separate backups of anything you cannot afford to lose. When sharing with people who don't have Furl, create a standard ZIP/7z archive or a Windows self-extracting `.furl.exe`.
- **Higher RAM usage than `zstd`:** Expect a few hundred megabytes for typical archives, and ~1.5–2.5 GB when packing multi-gigabyte folders across many threads. Lowering thread count (under **Processor use** in Settings, or with `-t`) cuts memory use substantially.
- **Needs many CPU cores for top speed:** Furl does heavier compression work per byte than `zstd` and relies on parallel cores to stay fast. On PCs with 8 or fewer cores, default `zstd` packs faster on most workloads.
- **Unsigned Windows builds & no security audit:** Furl does not have a paid code-signing certificate, so Windows SmartScreen warns on first run and Windows Defender can slow down extracting thousands of small files. Furl has also not had an independent professional security audit (see [Security & Safety](docs/SAFETY.md)).

## Key features

- **Incremental versioned archives:** Save multiple snapshots of a folder in one `.furl` archive. Only changed files take extra time and space, and any past version can be browsed, extracted, or deleted.
- **Lossless recompression of already-compressed files:** Unpacks and recompresses ZIP, Office documents (DOCX/XLSX/PPTX), JAR/APK/NuGet packages, PNG, GIF, and PDF (selectively at Balanced, fully at Maximum/Ultra), plus JPEG photos (Maximum/Ultra only) — restoring every original file bit-for-bit.
- **Self-extracting Windows archives (`.furl.exe`):** Package files into a standalone executable for Windows 10/11 recipients who don't have Furl installed.
- **Password encryption (AES-256):** Protect archives with AES-256 encryption — contents, file names, and sizes are all hidden.
- **Partial recovery from damaged archives:** If part of an archive is corrupted, Furl extracts every unaffected file and reports exactly which files were lost. (It detects corruption, but does not repair damaged data.)
- **All-in-one archive tool:** Create and update `.furl`, `.furl.exe`, ZIP, 7z, and TAR (`.tar`, `.tar.gz`, `.tar.bz2`, `.tar.xz`, `.tar.zst`), and open RAR, ISO, CAB, WIM, DMG, RPM, DEB, and more.

| | | |
|---|---|---|
| ![Creating a new archive](docs/images/create.png) | ![Browsing archive versions](docs/images/versions.png) | ![Unfurling progress view](docs/images/unfurling.png) |

See [Using Furl](docs/GUIDE.md) for a walkthrough of the desktop app, right-click menu, and all features.

## Quick start

**On Windows:** Run `Furl-Setup.exe`, then right-click any file or folder and pick **Furl** — or drop files directly onto the Furl window.

**On the command line (Windows & Linux):**

```bash
furl a photos.furl D:\Photos          # Pack files into an archive (or add to an existing one)
furl x photos.furl -o D:\Restored     # Extract an archive
furl l photos.furl                    # List archive contents
furl t photos.furl                    # Verify archive integrity (checksums)
furl s work.furl D:\Work              # Save a new incremental version (snapshot) of a folder
```

Use `-1` through `-4` to pick a compression level (`-0` stores without compression), `-p <password>` to encrypt or decrypt, and run `furl` with no arguments for the full command list.

## System requirements

- **Windows:** Windows 10 (version 1809 or newer) or Windows 11 on a 64-bit Intel/AMD PC with AVX2 support (most Core/Ryzen PCs from ~2013–2015 onward; older PCs and some budget Celeron/Pentium laptops without AVX2 are not yet supported).
- **Linux (command-line tool only):** 64-bit x86-64 (with AVX2 / `x86-64-v3`) or ARM64 (with CRC32 instructions), `glibc` 2.17+ (most distros since 2014; Alpine/musl is not supported).
- **macOS:** Not supported.

## Documentation

- **[Using Furl](docs/GUIDE.md)** — desktop app, right-click menu, compression levels, snapshots, formats, CLI flags, and limits
- **[How Furl Works](docs/HOW-IT-WORKS.md)** — plain-English explanation of the compression pipeline, encryption, and trade-offs
- **[Benchmarks](docs/BENCHMARKS.md)** · **[Security & Safety](docs/SAFETY.md)** · **[Changelog](CHANGELOG.md)** · **[Roadmap](docs/ROADMAP.md)**
- **For developers:** [Development Guide](docs/DEVELOPMENT.md) · [File Format Spec](docs/FORMAT.md) · [Contributing](CONTRIBUTING.md)

Found a file type that Furl compresses poorly, or ran into a bug? [Open an issue](https://github.com/rockenrooster/Furl/issues) — real-world edge cases help most.

## License

Furl is open-source software under the [MIT License](LICENSE). See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for third-party licenses (including the bundled 7-Zip `7z.dll`).
