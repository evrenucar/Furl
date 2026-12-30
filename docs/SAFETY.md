# Security & safety

Archives from untrusted sources are a common attack vector. This page explains what malicious archives can try against Furl, how Furl defends against them, how those defenses are tested, and what Furl does *not* protect you from.

For data integrity and reliability of your own archives, see [Is anything lost?](HOW-IT-WORKS.md#is-anything-lost).

## Summary

- Opening or extracting an archive never runs anything inside it and never writes outside your chosen destination folder.
- Extracting an archive can still place a malicious executable on your disk. **Furl is not an antivirus scanner** — always check untrusted files before running them.
- **Furl is young and has not undergone an independent professional security audit.** Everything documented here is tested by the project itself and reviewed informally by contributors and users.

## Defenses against malicious archives

| Attack Vector | How Furl Handles It |
|---|---|
| **Path traversal** (e.g., `..\..\Startup\x.exe` or `C:\x`) | `.furl` archives containing traversal paths are rejected outright. In third-party formats, traversal components and drive prefixes are stripped or neutralized so every extracted file stays inside your chosen destination folder. |
| **Windows reserved names & streams** (e.g., `CON`, `NUL`, `file.txt:hidden`) | Renamed automatically to safe, ordinary filenames. |
| **Symlink escapes** | On **Linux**, symbolic links are created last (after all regular files) and Furl never writes through an existing symlink. On **Windows**, Furl never creates symlinks during extraction. |
| **Silent file overwrites** | Interactive extractions prompt before overwriting; scripts never overwrite unless `-y` is passed. Existing files are only replaced after the new file finishes writing and passes its checksum. |
| **Memory exhaustion / zip bombs** (tiny archives claiming huge sizes) | All lengths and counts are validated before allocation, and `.furl` blocks enforce hard size caps. If the system still runs out of memory, the job fails cleanly with an error. |
| **Infinite loops / CPU stalls** | In Furl's own decoders, decoding loops enforce strict bounds, and clicking **Cancel** (or pressing `Ctrl+C`) stops work within a fraction of a second. |
| **Disk exhaustion** | **Not blocked.** Archives can legitimately expand to huge sizes. Both the desktop app and `furl l` show total uncompressed size beforehand, and Furl does not impose an automatic disk quota. |
| **Filename spoofing** (control characters, line breaks, invisible text-reversing characters / Unicode BiDi overrides) | Control and directional characters are sanitized so filenames cannot disguise their real names or extensions in listings. |
| **Memory corruption bugs** | See [Memory safety & testing](#memory-safety--testing) below. |

### Additional protections

- **Mark of the Web (Windows):** Windows tags downloaded files so it warns you before running untrusted executables. Files extracted from a tagged archive inherit that Mark of the Web.
- **Self-extracting archives (`.furl.exe`):** A self-extracting archive is an executable program — only double-click one from someone you trust. To inspect or extract a `.furl.exe` safely *without* running it, right-click it and open it with Furl. Self-extracting archives created by Furl always ask where to extract, refuse to load code libraries from the folder they sit in (preventing "DLL hijacking" via `LOAD_LIBRARY_SEARCH_SYSTEM32` — the desktop app and CLI restrict DLL search paths as well), and can only *suggest* a file to open afterward (never run it silently).
- **Encryption & tampering:** Password-protected `.furl` archives use authenticated encryption (AES-256-GCM), so tampering with the contents or metadata is detected. Unencrypted archives only use non-cryptographic checksums, which detect accidental corruption but cannot stop intentional modification. See [Passwords](HOW-IT-WORKS.md#passwords).

## Memory safety & testing

Most of Furl is written in safe Rust, which rules out buffer overflows and use-after-free bugs across the archive parser, index, and file-handling code. The innermost compression loops use `unsafe` Rust and SIMD instructions for speed, so security testing focuses heavily on those paths:

- **Continuous fuzzing:** A dedicated fuzzer generates deliberately malformed archives with *valid checksums* so invalid inputs reach deep into the decoders. It mutates header/index fields, corrupts third-party formats, injects out-of-memory failures and disk errors, and cancels jobs mid-flight. It runs on every commit in GitHub Actions (Windows and Linux) and for extended runs before each release.
- **Guard pages (`--guard`):** Places every memory allocation against an inaccessible guard page so a single out-of-bounds byte immediately crashes the test harness.
- **AddressSanitizer:** Monitors every memory access across the codecs and corrupted-archive tests (`tools/sanitize.py`).
- **Meta-testing:** Deliberately injected bugs are used to verify that the fuzzers and sanitizers actually catch failures.

### Third-party libraries

`.furl` and standard `.zip` files are parsed by Furl's own Rust code. Other formats (7z, RAR, TAR variants, ISO, etc.) rely on 7-Zip's `7z.dll` / `7z.so` or the OS `libarchive` library — meaning vulnerabilities in those libraries also affect Furl when opening those formats.

- Furl bundles a known version of `7z.dll` on Windows and updates it alongside Furl releases.
- By default, `libarchive` can spawn external helper binaries (like `lz4.exe` from the current directory) for filters it cannot decode internally. Since v1.5.7 (which also closed DLL search-path and folder-open hardening gaps — see [CHANGELOG.md](../CHANGELOG.md)), Furl explicitly disables all external-program filters, and an automated test plants decoy binaries to confirm none are ever launched.

## Automatic updates

When enabled, Furl checks GitHub at most once per day for new releases and transmits only its own version number. Updates require explicit user confirmation before downloading or installing, and Furl verifies each release manifest (RSA/SHA-256) against a hardcoded public signing key and checks the downloaded installer's SHA-256.

Because Furl's Windows binaries are not commercially code-signed (which requires an annual certificate), Windows SmartScreen may show an "unknown publisher" warning.

## Explicit non-goals (what Furl does not do)

- **No sandboxing:** Furl runs with your normal user permissions.
- **No antivirus scanning:** Extracted files are written directly to disk, where your system's antivirus inspects them.
- **No size/format hiding:** Even when encrypted, an observer can tell a file is a `.furl` archive and see its total size.
- **No rollback protection:** Anyone with write access to an archive file and an older copy of it can replace the file with the older version undetected (even if encrypted). In versioned archives, you can check the timestamp of the latest snapshot to spot stale copies.
- **Concurrent local tampering (TOCTOU):** If another local process swaps a destination folder or file for a symlink at the exact moment Furl is writing to it, Furl does not currently guard against every race condition (see [ROADMAP.md](ROADMAP.md)).

## Reporting a vulnerability

See [SECURITY.md](../SECURITY.md) for private vulnerability disclosure instructions. To run the security fuzz tests yourself, run Furl's workspace alias `cargo fuzz --only attacks` (see [DEVELOPMENT.md](DEVELOPMENT.md#testing) for setup details).
