# How Furl works

Furl packs files and folders into a single **archive** file and extracts them back identically. This page explains why `.furl` archives are small, why packing finishes quickly on multi-core PCs, how Furl ensures nothing is lost, and what the trade-offs are.

Each section starts with a plain-English summary. Expand **In more detail** for the algorithms, parameters, and source links — or leave them collapsed and still get the full picture.

Jump straight to: [Is anything lost?](#is-anything-lost) · [Where is the catch?](#where-is-the-catch) · [Check it yourself](#check-it-yourself)

## Overview

Most real-world files repeat the same patterns over and over. Furl finds duplicate data anywhere in an archive and stores it only once. For everything else, it picks a compression method suited to the data: one for text, others for programs, audio, images, and tables of numbers. Files that are already compressed (like ZIPs, Office documents, PNGs, and JPEGs) are unpacked, recompressed more tightly, and rebuilt bit-for-bit identically when you extract them. All CPU cores run at the same time to keep total waiting time low.

Furl is 100% lossless: every file comes out byte-for-byte identical, verified by checksums. The main trade-off is memory — Furl uses much more RAM than simpler, speed-focused compressors like `zstd`.

## From folder to archive

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 20, "rankSpacing": 30}}}%%
flowchart TD
    files["Files and folders"] --> sort["Sort by type"]
    sort --> unwrap["Unpack already-compressed files"]
    unwrap --> once["Store repeats once"]
    once --> look["Inspect & pick method"]
    look --> text["Text"]
    look --> code["Programs"]
    look --> sound["Audio & images"]
    look --> full["Hardly shrinks"]
    text --> blocks["Pack in parallel blocks"]
    code --> blocks
    sound --> blocks
    full --> blocks
    blocks --> check["Verify & save"]
    check --> archive["Archive"]
```

1. **Sort by type.** Files with the same extension are placed next to each other. Grouping similar files together lets the compressor find far more shared patterns.
2. **Unpack already-compressed files.** ZIPs, Word documents, and PNG images barely shrink if compressed as-is. Furl unpacks their inner data so it can be compressed alongside everything else.
3. **Store repeats once.** Whether the same photo lives in two folders or an old build sits beside a new one, Furl stores shared chunks once and replaces duplicates with a short reference — no matter how far apart they are.
4. **Inspect content, not just filenames.** Furl looks at the actual bytes of each chunk. When the best compression method isn't obvious, it runs quick trials on a small sample and picks the winner.
5. **Pack in parallel blocks.** Data is split into **blocks** shared across all CPU cores. You get the exact same archive bytes whether you pack on 1 core or 16.
6. **Verify and save safely.** Every block and file gets a **checksum** so corruption is caught immediately. At the end, Furl re-reads the archive index to verify it, and only then renames the temporary file to the final archive name.

<details>
<summary><b>In more detail</b></summary>

- **Sorting & grouping:** Files are ordered by extension, then directory and filename, forming one solid stream split into **groups** of up to 256 MiB in direct mode (up to 320 MiB for a single-group archive to avoid a tiny trailing group), or 192 MiB multi-group / 240 MiB coded in thorough mode (up to 384–480 MiB with references/reconstructions; the format reader ceiling is 512 MiB). While one group is compressing, the next is already being read from disk.
- **Deduplication:** Within a group, content-defined rolling sampling inspects ~1 in 64 positions (48-byte window) and removes long repeats starting at 512 bytes (256 bytes across text blocks). Across multiple groups, Furl splits data into ~1 KB content-defined chunks and tracks 128-bit fingerprints, finding duplicates gigabytes apart without holding old groups in RAM. References always point directly to the original occurrence (no reference chains), keeping single-file extraction fast.
- **Classification:** Every 64 KB chunk is profiled by byte frequency and structural signatures (e.g., executable headers/opcodes). On large inputs, Fast and Balanced sample 1/8 of the data to stay fast.
- **Trial sampling:** Samples of 64–128 KB (from up to 16 offsets for text at Maximum) are compressed with 2–3 candidate codecs; the smallest wins. When candidates are close, Maximum re-tests with 512 KB. Chunks that shrink by less than 2% are stored raw or routed to the fastest path. For small text inputs (up to 2 MB in a single-group archive), Balanced and above simply compress the whole input with every candidate in parallel and keep the smallest.
- **Block sizing:** Fast uses 512 KB–1 MB LZ blocks (up to 3 MB for small-file text, 4 MB stored); Balanced uses 1–8 MB (plus 4 MB stored); Maximum uses up to 16 MB for BWT, 4 MB for LZ/Columns, and up to 64 MB for audio/image `Samples` blocks. Larger blocks improve compression ratio; smaller blocks give more cores parallel work.
- **Determinism:** No compression decision depends on thread count or scheduling timing. Automated tests pack the same data with 1, 2, 5, 32, and 100 threads and assert byte-identical output.

Source: [`writer.rs`](../crates/furl-engine/src/archive/writer.rs), [`earlier.rs`](../crates/furl-engine/src/archive/earlier.rs), [`repeats.rs`](../crates/furl-engine/src/archive/repeats.rs), [`classify.rs`](../crates/furl-engine/src/archive/classify.rs).

</details>

## Compression levels

You decide how much time to trade for smaller archives (`-0` stores files uncompressed with checksums):

| | Fast (`-1`) | Balanced (`-2`, default) | Maximum (`-3`) | Ultra (`-4`, experimental) |
|---|---|---|---|---|
| **Best for** | Speed-critical bulk jobs | Everyday archiving | Archiving & sharing | Smallest size at any speed |
| **Core strategy** | Fast repeat-matching | Text sorting + fast matching | Deeper searches, larger blocks, method trials | Adds byte- and bit-level statistical prediction |
| **Already-compressed files** | Left untouched | Unpacked selectively where worthwhile | Unpacked wherever possible | Unpacked wherever possible |
| **JPEG photos** | Stored as-is | Stored as-is | Losslessly ~20% smaller | Losslessly ~20% smaller |
| **Unpack speed** | Fastest | Fast | Fast | Slow (up to 8× slower than Maximum) |

<!-- evidence: how-levels -->
| | Fast (`-1`) | Balanced (`-2`) | Maximum (`-3`) | Ultra (`-4`) | zstd | 7-Zip Ultra |
|---|---:|---:|---:|---:|---:|---:|
| 101 MB of source code | 22.0 MB in 0.17 s | 17.8 MB in 0.58 s | 17.1 MB in 0.92 s | 15.0 MB in 1.37 s | 26.5 MB in 0.54 s | 20.0 MB in 23.8 s |
| A folder of 5.9 GB | 1,203 MB in 3.49 s | 783 MB in 12.9 s | 763 MB in 23.4 s | 734 MB in 57.3 s | 1,680 MB in 9.07 s | 947 MB in 231 s |

Measured with Furl 1.6.0 on a 12-core PC (`zstd` at default `-3`, 7-Zip Ultra at `-mx9`). See [BENCHMARKS.md](BENCHMARKS.md) for all numbers.
<!-- end -->

**Ultra (`-4`)**, introduced in Furl 1.6, adds statistical prediction byte by byte for text and bit by bit for programs and tables. That trims another ~10% off source code and 5–9% off programs compared to Maximum, but because unpacking has to redo the exact same predictions, it can take up to 8× longer. In the desktop app, Ultra stays hidden until you opt in via **Settings**. One exception: large natural-language texts (such as Wikipedia dumps) currently compress better at Maximum than Ultra.

When packing thousands of small files, reading them from disk takes most of the time. Balanced uses that spare CPU time to compress small-file folders nearly as thoroughly as Maximum.

<details>
<summary><b>In more detail</b></summary>

- **Fast (`-1`):** Still runs word substitution, executable operand splitting, and audio/image prediction, then compresses everything else with independent 512 KB–1 MB LZ77 + static Huffman blocks.
- **Balanced (`-2`):** Uses a cache-friendly single-pass pipeline with 2 MB BWT text blocks by default. It switches to a deeper path (8 MB text blocks, longer LZ77/rANS searches) for small-file folders (average file size ≤ 48 KB), large folders (> 320 MiB / ~335 MB with average file ≤ 2 MB, skipping groups with > 15% random/incompressible data), and text payloads ≤ 64 MB.
- **Maximum (`-3`):** Evaluates both BWT (up to 16 MB blocks) and global-index LZ77 on every text region, searches across the full group, unpacks all supported pre-compressed streams (plus PNG line-filter reversal), and enables lossless JPEG recompression.
- **Ultra (`-4`):** Adds context-mixing (`codec/mix`) for text, bit-level context prediction (`codec/foretell`) for binaries/tables, and weighted bit-level BWT coding (`codec/weighed`). Everything else matches Maximum.

Every block records its own codec in the archive metadata, so unpacking never requires knowing which level was used.

Source: [`direct.rs`](../crates/furl-engine/src/archive/direct.rs), [`thorough.rs`](../crates/furl-engine/src/archive/thorough.rs), [`group.rs`](../crates/furl-engine/src/archive/group.rs).

</details>

## Compression methods

Open **Info** in the desktop app or run `furl i photos.furl` to see how much of an archive used each method.

### Repeat matching

In `"the cat sat on the mat, the cat sat on the hat"`, the second `"the cat sat on the"` doesn't need to be stored again — just a short pointer: *go back 24 bytes and copy 18*. ZIP, 7-Zip, and `zstd` all use variations of this idea. Fast uses it for almost everything; higher levels use it for programs and repetitive data.

<details>
<summary><b>In more detail</b></summary>

This is LZ77 (1977), where implementations differ in search distance, parsing strategy, and entropy coding:

- **Fast (`codec/quick`):** Encodes literals and match tokens with static order-1 Huffman codes in 256 KB segments.
- **Balanced and above (`codec/lz`):** Uses adaptive context-mixed probability models with **range ANS (rANS)** entropy coding. Each model tracks 16 symbol probabilities packed into a single 256-bit SIMD register so all probabilities update in one vector instruction.
- **Maximum (and thorough Balanced):** Uses optimal parsing to pick the lowest-cost sequence of matches across each block rather than greedily picking the longest match. A group-wide match index (`FarIndex`) lets blocks reference data up to 1 GB back in earlier blocks. During unpacking, blocks still entropy-decode in parallel first, and cross-block match references are resolved in a fast final pass.

Source: [`codec/quick`](../crates/furl-engine/src/codec/quick), [`codec/lz`](../crates/furl-engine/src/codec/lz).

</details>

### Text & source code

First, Furl builds a custom list of frequent words so common words like `"because"` take 1–2 bytes instead of 7.

Next, Furl rearranges characters so identical ones cluster together. In English text, whenever `"he "` appears, the character before it is almost always `"t"` (from `"the "`). Sorting every position by the text that *follows* it groups those preceding characters into long runs like `"ttttttttTttttt"`, which shrink into compact counts (`8×t, 1×T, 5×t`). The original text can be reconstructed from that sorted order with zero loss.

<details>
<summary><b>In more detail</b></summary>

- **Word dictionary (`codec/text/words.rs`):** Built dynamically per group (1-byte tokens for the most frequent words, 2-byte tokens for the rest, with case flags). UTF-16 text (common on Windows) is losslessly narrowed to UTF-8 first (`codec/text/wide.rs`).
- **Sorting (`codec/bwt`):** The Burrows-Wheeler Transform (1994, also used in `bzip2`), preceded by a context-hashed LZP pre-filter (`codec/text/lzp.rs`) to strip long repeats. Output runs are coded with adaptive rANS (`codec/runs.rs`).
- **BWT vs. LZ77 selection:** Highly repetitive source code or generated text often compresses better with LZ77. Maximum (and thorough Balanced) benchmark both on samples, accounting for mode-switching overhead.
- **Context mixing (`codec/mix`, Ultra only):** For source code and structured text (JSON, XML), Ultra predicts each byte using a dozen contexts (last 2–5 bytes, current word, previous word, byte directly above on the previous line, etc.). When the models agree — roughly 3 out of 4 bytes — almost zero bits are spent. This trims 10–25% off text compared to BWT/LZ77, at up to ~3× slower decompression, and is only selected when it saves at least 3–5%.
- **Structured binary tables:** Non-text data with short repeating patterns can also use BWT in reverse byte order (since preceding bytes carry stronger context for numeric prefixes).
- **Weighted BWT (`codec/weighed`, Ultra only):** Replaces the standard run coder with an 8-model bit-level log-odds mixer, saving another 2–6% for ~6× the coding work.

Source: [`codec/text`](../crates/furl-engine/src/codec/text), [`codec/bwt`](../crates/furl-engine/src/codec/bwt), [`runs.rs`](../crates/furl-engine/src/codec/runs.rs), [`weighed.rs`](../crates/furl-engine/src/codec/weighed.rs), [`codec/mix`](../crates/furl-engine/src/codec/mix).

</details>

### Executables & programs

Compiled programs are full of instructions like `"jump forward 5,312 bytes"`. Even when a program calls the same function over and over, that jump distance changes at every place it's called, hiding the repeated pattern. Furl separates the instructions from the numbers so each compresses much better on its own.

<details>
<summary><b>In more detail</b></summary>

- **x86 / x86-64 (`codec/exe`):** Disassembles machine code (including code embedded inside other files), leaving opcodes in place while routing jump targets, addresses, immediates, and Windows PE metadata tables (relocations, exceptions, targets) into dedicated instruction-aware side streams.
- **ARM64 (`codec/targets.rs`):** Because ARM64 instructions are fixed-width, converting relative `BL` and `ADRP` offsets into absolute addresses makes repeated calls to the same function look identical, shrinking ARM64 code by 5–6%. Other architectures, `.NET`, and Java bytecode fall back to general binary codecs.
- **Bit-level context prediction (`codec/foretell`, Ultra only):** Predicts binaries and tables using 12 byte-history contexts (spanning the previous 2–5 and 8 bytes, fixed-width record stride, etc.) plus the previous byte and 2 match pointers, combined with 8 bit-level probability tables. Roughly half of all bytes are predicted on the first guess; the rest are coded bit-by-bit. This shrinks large executables by 5–9%, Java classes and mobile apps by 10–20%, and small databases by up to a third. Because decode is much slower, Ultra skips it on any block where it saves less than 1%.

Source: [`codec/exe`](../crates/furl-engine/src/codec/exe), [`codec/targets.rs`](../crates/furl-engine/src/codec/targets.rs), [`codec/foretell`](../crates/furl-engine/src/codec/foretell).

</details>

### Uncompressed audio & images

In raw audio recordings and uncompressed pictures, neighboring samples or pixels have very similar values. Instead of storing every raw number, Furl predicts the next one from its neighbors and stores only the tiny difference. After `1000, 1004, 1008`, Furl expects `1012`; if the actual number is `1013`, it only has to store `+1`. This handles WAV, AIFF, BMP, and many raw sensor recordings.

<details>
<summary><b>In more detail</b></summary>

WAV/RF64 and AIFF/AIFC headers declare exact sample formats (8- to 32-bit integers or 32-bit floats, up to 8 channels); for raw binaries, Furl detects sample layouts automatically.

- **Audio:** Computes a 24-tap least-squares linear predictor every 256 samples, followed by an adaptive LMS (least-mean-squares) residual filter.
- **Images:** Uses an adaptive LMS filter predicting each pixel from its left and top neighbors.
- Prediction residuals are coded with rANS models conditioned on local error magnitude.

Source: [`sounds.rs`](../crates/furl-engine/src/archive/sounds.rs), [`codec/samples`](../crates/furl-engine/src/codec/samples).

</details>

### Numeric tables

GPS tracks, price histories, and instrument readings are long tables where every row has the same layout, yet exact numbers rarely repeat verbatim. Furl works through them column by column and stores only the small changes between rows (such as timestamps advancing by 1 second, or coordinates moving slightly).

Computer decimal files also hide artificial noise: a sensor reading of `48.1371` stored as a standard high-precision number has noisy trailing binary digits. Furl detects the hidden unit step (such as `0.0001`) and stores exact whole multiples instead — while still restoring every original bit identically.

<details>
<summary><b>In more detail</b></summary>

- **Record detection:** Finds the dominant stride where bytes correlate best across rows (up to 256-byte records), then runs a dynamic-programming pass over candidate 1-, 2-, 4-, and 8-byte fields (bytes, integers, and 4-/8-byte IEEE-754 floats) to pick the lowest-cost column layout.
- **Unit discovery:** Analyzes the smallest non-zero deltas in a column to recover decimal scales (`1/10`, `1/100`, `1/1000`) or even converted constants (such as degrees-to-radians factors).
- Outlier values (like NaNs or sentinels) are stored verbatim; every number decodes bit-for-bit identically.
- Cuts GPS tracks by ~60% and two-decimal price tables by ~50% compared to LZ77. Runs at all levels whenever a quick sample confirms it helps.

Source: [`codec/columns`](../crates/furl-engine/src/codec/columns).

</details>

### JPEG photographs

JPEG photos are already compressed by the camera. Furl **never alters image quality**. Instead, it undoes only the final lossless packing step inside JPEG, re-encodes the exact same image numbers more efficiently, and rebuilds the bit-identical JPEG file on extraction. This typically trims ~20% off JPEG sizes. Because it takes extra CPU time, it runs only at **Maximum** and **Ultra**.

<details>
<summary><b>In more detail</b></summary>

JPEG represents each 8×8 pixel block as 64 quantized DCT coefficients packed with static Huffman codes. Furl decodes that Huffman layer (supporting baseline and multi-scan progressive JPEGs, including JPEGs embedded inside other files), predicts each coefficient from neighboring blocks to the left and above, and codes the residuals with rANS. Nearly identical duplicate photos fall back to cross-file deduplication when that yields smaller output. (Inspired by Dropbox's Lepton, implemented from scratch in Rust.)

During packing, Furl immediately reconstructs the JPEG and compares it bit-for-bit against the original; if even a single bit differs, it stores the original bytes untouched.

Source: [`photos.rs`](../crates/furl-engine/src/archive/photos.rs), [`codec/jpeg`](../crates/furl-engine/src/codec/jpeg).

</details>

### Already-compressed & text-encoded files

Inside a ZIP archive, patterns look like random noise because another compressor already packed them. Furl unpacks supported formats — ZIP, Office files (DOCX/XLSX/PPTX), JAR/APK/NuGet packages, GZIP, PNG, GIF, and PDF — compresses their contents alongside the rest of your archive, and rebuilds the exact original files on extraction. If an unpacked file also appears elsewhere in your folder, deduplication shrinks it to nearly zero bytes.

Furl does the same for files stored inside text (such as email attachments, inline pictures in web pages or SVGs, and certificates). Text encodings like Base64 inflate files by a third and hide their inner structure; Furl decodes them back to raw bytes — and even unpacks compressed files inside them.

Rebuilding the *exact* original compressed file is tricky because there are many valid ways to pack the same data. Fortunately, almost all files come from a few standard libraries. Furl mimics the original packer and records a tiny patch log wherever the original differed.

<details>
<summary><b>In more detail</b></summary>

- **DEFLATE replay (`codec/replay`):** Recognizes 69 packer/level profiles across `zlib`, `zlib-ng`, `zlib-rs`, and Intel-zlib. It picks the closest match, records compact correction notes (typically ≤ 0.1% of the compressed size), and round-trip verifies the exact reconstructed bytes during packing. If verification fails — or if correction notes exceed 1/3 of the compressed size (common with exhaustive optimizers like Zopfli or 7-Zip's Deflate) — Furl falls back to storing the original bytes. (Conceptually similar to `precomp`/`preflate`, implemented in Rust; see [THIRD-PARTY-NOTICES.md](../THIRD-PARTY-NOTICES.md).)
- **GIF (`codec/replay/gif.rs`):** Unpacks LZW image streams (recording only dictionary reset points) and compresses the raw pixel indices, typically cutting 25–33% off GIF image data.
- **Base64 & hex (`codec/replay/letters.rs`):** Detects long runs of Base64 (6 bits/char) or hex (4 bits/char), distinguishing true encoded payloads from camelCase text via 4-character alignment checks, and records line-wrapping metadata in ~10 bytes.
- **PNG scanline unfiltering (`codec/lines.rs`, Maximum/Ultra):** Reverses PNG row filters when smaller so raw pixels go through Furl's image predictor, then re-applies the original filters on extraction.
- **Budgeting:** Replaying other packers costs time during both packing and unpacking. **Balanced** therefore opens only the highest-payoff files — up to **16 MiB** (in the first group) **plus 1/8 of the group's input size**, skipping streams that expand more than 64×. **Maximum** and **Ultra** open everything supported.

<!-- evidence: how-packed -->
On 260 MB of software packages, Balanced produces 220 MB in 0.54 s, Maximum produces 109 MB in 5.87 s, and 7-Zip Ultra produces 228 MB in 23.5 s.
<!-- end -->

Source: [`opened.rs`](../crates/furl-engine/src/archive/opened.rs), [`codec/replay`](../crates/furl-engine/src/codec/replay).

</details>

### Incompressible data

MP3 audio, H.264/HEVC/AV1 video, RAR/7z archives, and encrypted files cannot be meaningfully shrunk by any lossless compressor. Furl detects incompressible chunks via quick sampling and stores them raw without wasting CPU time.

## Unpacking

Extraction reverses the pipeline: all CPU cores decompress blocks in parallel, duplicate chunks are copied into place, and pre-compressed files (ZIPs, PNGs, JPEGs) are reconstructed bit-for-bit. When extracting a single file from a large archive, Furl reads only the specific blocks that file depends on.

<details>
<summary><b>In more detail</b></summary>

- **Scheduling:** The slowest blocks are dispatched first so all CPU cores finish together instead of waiting on one straggler. Reconstructing unpacked ZIP/PNG/JPEG streams runs last once their raw payloads are ready.
- **Optional GPU acceleration (Windows):** Inverting the Burrows-Wheeler Transform involves random memory accesses and accounts for over half the decode time on large Maximum-level text archives. On Windows, for workloads with ≥ ~700 MB of BWT symbols (in ≥ 4 MB blocks), Furl can offload BWT inversion to a discrete GPU with a Vulkan 1.3 driver (`vulkan-1.dll`). Every GPU-decoded block is checksum-verified and transparently retried on the CPU if anything fails; pass `--no-card` to disable GPU use.

Source: [`read.rs`](../crates/furl-engine/src/archive/read.rs), [`decode.rs`](../crates/furl-engine/src/archive/decode.rs), [`card/vulkan.rs`](../crates/furl-engine/src/card/vulkan.rs).

</details>

## Is anything lost?

No. Every file is restored byte-for-byte identically, including photos, audio, and nested archives. Furl enforces this with two safeguards:

- **End-to-end checksums:** Every block is checksum-verified before decompression, and every output file is verified once complete. If a checksum fails, Furl reports the error and does not keep the corrupted file.
- **Round-trip verification while packing:** Whenever Furl recompresses a JPEG or an already-compressed file (ZIP/PNG/GIF/PDF), it reconstructs the original file during packing and compares every bit. On any mismatch, it falls back to storing the original bytes untouched.

For threats from *untrusted* archives, see [Security & Safety](SAFETY.md).

Two responsibilities remain yours: Furl does not automatically re-unpack every archive right after creation (run **Test archive** in the desktop app or `furl t photos.furl` to verify an archive in memory without writing files), and while Furl detects post-creation disk corruption, it cannot repair damaged blocks — always keep separate backups of irreplaceable files.

Furl has had bugs in the past, documented openly in [CHANGELOG.md](../CHANGELOG.md): v1.5.0 created some Maximum-level archives that required a later Furl version to open, and versions before 1.5.5 packed Windows symbolic links as empty files. Both are fixed.

<details>
<summary><b>In more detail</b></summary>

- **Metadata:** Stores filenames, last-modified timestamps, basic attributes (such as `hidden`), and Unix permissions on Linux. Does not store owners, ACLs, extended attributes, or creation dates.
- **Symbolic links:** On Windows, Furl follows symlinks when packing (the desktop app prompts before including links pointing outside the input folder; the CLI prints a notice and supports `--links-outside skip`) and never creates symlinks when extracting. On Linux, symlinks are stored and extracted as links.
- **Partial recovery:** If an archive is damaged on disk, every file that doesn't depend on the damaged block still extracts cleanly, and Furl lists which files were lost. Because solid blocks and deduplication share data across files, one bad block can affect multiple files (whereas uncompressed stored files like videos at Balanced only lose the single file containing the damage, unless encrypted). A failed file never overwrites an existing copy on disk. Hard I/O read errors (e.g., unreadable disk sectors) abort the operation immediately.
- **Atomic writes:** New archives write to a temporary name until complete. Overwriting an existing file during extraction writes to a temporary file and swaps it in only after verification. Modifying an archive keeps the old copy until the new one is safely flushed to disk.
- **Testing & fuzzing:** Automated suites in [`crates/furl-tests`](../crates/furl-tests) verify round-trip byte equality across synthetic data at every level, test mid-job cancellation and simulated power loss, open frozen archives from every past release back to v1.0.0, and run continuous fuzzing on Windows and Linux. See [DEVELOPMENT.md](DEVELOPMENT.md#testing).
- **Checksum strength:** Uses a fast 64-bit SIMD tree hash (32 bits stored per block) designed to catch accidental corruption. To protect against intentional tampering, use a password.

</details>

## Versioned folders (snapshots)

A single `.furl` archive can act as an incremental backup of a folder. On each new snapshot, Furl compares file sizes and timestamps, reads only modified or new files, and stores only the new content. Every past version can be browsed or extracted like a standalone archive, and deleting old versions reclaims their disk space. A power loss mid-snapshot leaves all previous versions intact.

<details>
<summary><b>In more detail</b></summary>

- **Crash-safe ledger:** Versioned archives append new data to the end. Two alternating 4 KB ledger pages near the start of the file (at offsets 4096 and 8192) track the active state. Furl flushes all new data to disk before updating the inactive ledger page; if power fails beforehand, the previous page remains valid. Each page also stores a backup copy of the archive header (format v5+).
- **Accurate file metadata:** Furl reads size and modification time directly from each open file handle rather than directory listings (which can lag on Windows for hard links or open files).
- **Missing files & drives:** If a file is unreadable or a drive is temporarily disconnected during a snapshot, Furl preserves the file from the previous version, warns you, and suppresses `--keep` pruning until the source is complete again. If two source folders with the same name are archived together and one disappears, ambiguous files are preserved alongside current ones with disambiguating suffixes rather than silently dropped.
- **Cross-version deduplication:** Changed files are compared against their previous versions; files ≥ 64 KB are indexed in ~64 KB chunks with truncated 192-bit SHA-256 fingerprints so renamed or moved files aren't stored twice.
- **Automatic sanity check:** Starting with version 2, newly added files (up to 2 GB total) are read back and verified before the new snapshot is committed.

Source: [`versions.rs`](../crates/furl-engine/src/archive/versions.rs), [`ledger.rs`](../crates/furl-engine/src/archive/ledger.rs), [`older.rs`](../crates/furl-engine/src/archive/older.rs).

</details>

## Passwords

Password-protecting a `.furl` archive encrypts everything — file contents, filenames, and file sizes — using **AES-256**. There is no backdoor or recovery mechanism: if you forget the password, the data cannot be recovered.

A `.furl` archive is either entirely encrypted with one password or completely unencrypted. Attempting to add files with `-p` to an unencrypted `.furl` archive is rejected rather than silently storing them unprotected.

<details>
<summary><b>In more detail</b></summary>

Every data block, the index, and every versioned ledger page are individually encrypted and authenticated with **AES-256-GCM** using random 12-byte nonces. Additional Authenticated Data (AAD) binds each block to its group offset and block index, and binds the index and version ledger pages to the archive header (format v5+), preventing silent reordering or header tampering.

The encryption key is derived from your password via **PBKDF2-HMAC-SHA512** with 210,000 iterations and a random 16-byte salt. This slows down brute-force attacks, though weak/short passwords remain guessable. On Windows, Furl uses Windows CNG (`BCrypt`) for AES-256-GCM, PBKDF2-HMAC-SHA512, and AES-CBC; on Linux, it uses RustCrypto's `aes-gcm` and `sha2` (`Sha512`, wrapped by Furl's own PBKDF2-HMAC-SHA512 implementation), plus Furl's own SHA-256 implementation (`base/sha256.rs`) for chunk fingerprints and `.7z` key derivation.

Note that even on an encrypted archive, anyone can see that it is a `.furl` file and inspect its total byte size.

Source: [`crypto.rs`](../crates/furl-engine/src/archive/crypto.rs), [`linux/crypto.rs`](../crates/furl-engine/src/base/system/linux/crypto.rs).

</details>

## Where is the catch?

<!-- evidence: how-catch -->
Across our 7 held-out internal [benchmarks](BENCHMARKS.md) (data not used when choosing methods), Balanced averages 5% smaller archives than 7-Zip Ultra (`-mx9`) — and 7% smaller across the 14 public datasets — with packing times ranging from 42% faster to 67% slower than default `zstd` across our 16 internal sets. Four factors explain that performance:
<!-- end -->

- **Using every CPU core:** The benchmark PC has 12 cores (24 threads) and Furl uses all of them, whereas default `zstd` caps at 4 threads. Added up across all cores, Furl does *more* CPU work than `zstd`, not less.
- **Modern CPU vector instructions:** Modern Intel/AMD chips process 32 bytes in a single step (AVX2 / `x86-64-v3`: most Intel Core CPUs since 2013 and AMD Ryzen/Excavator since 2015, though some budget Celeron/Pentium laptops lack it). On Linux ARM64, Furl maps those steps onto 16-byte NEON instructions.
- **Picking methods that fit the data:** Using specialized methods avoids slow brute-force searches. On plain small text folders without special structure, the lead over 7-Zip narrows.
- **Reading many files at once:** For folders, `zstd` relies on `tar`, which reads files one by one. Furl reads many files in parallel. On a single large file, that advantage disappears.

### What you pay

- **Memory:** On the 5.9 GB Rust build folder (24 threads, Furl 1.6.0), Balanced peaked at **1.7 GB** to pack and **2.1 GB** to unpack; Maximum peaked at **2.3 GB** and **2.2 GB**. By comparison, `zstd` needed ~0.1 GB. Part of Maximum's RAM (up to ~512 MB for far-repeat indexing) is purely a speed cache — on 8 GB machines or under memory pressure, Furl automatically uses less RAM and makes extra passes while producing the exact same archive. Fewer threads also lower RAM substantially: packing 189 MB of executables (`vlc-3.0.21`) took **725 MB** at Balanced with 24 threads, **392 MB** with 4 threads (`-t 4` or **Processor use** in Settings), and **311 MB** with 1 thread (and **486 / 320 / 286 MB** at Fast). If memory runs out, Furl fails cleanly without corrupting files.
- **High CPU utilization:** Furl uses every available core by default; pass `-t 4` (or use **Background**) to keep your PC free. On machines with 8 or fewer cores, `zstd` packs faster on most workloads ([thread & core numbers](BENCHMARKS.md#few-cores)).
- **Ecosystem maturity:** Version 1.0 shipped in December 2026, whereas ZIP and 7z have decades of universal tooling. Other archivers cannot open `.furl` files.

### Where other tools win

<!-- evidence: how-tar -->
- **Source code in a single `.tar` file:** Balanced is 10% larger than 7-Zip Ultra and 35% slower to pack than `zstd`.
<!-- end -->
- **Single-type text folders** (especially XML, C headers, and HTML): 7-Zip's specialized text mode (PPMd) can beat Furl Balanced and Maximum (though not Ultra).
- **Raw speed on single files:** `zstd -1` (and `zstd -T0` on some inputs) packs single files faster than Furl, producing larger archives. Furl Maximum is always slower to pack than default `zstd` and often slower to unpack.
- **Thousands of tiny files with Windows Defender enabled:** Benchmarks run with antivirus off. Because Furl binaries are unsigned, Windows Defender inspects files extracted by Furl more aggressively than Windows' built-in `tar`, which can make unpacking thousands of tiny files noticeably slower.

## FAQ

**Is Furl just a wrapper around an existing compressor?**
No. The `.furl` format, engine, and every `.furl` codec were written specifically for Furl (originally in C++, rewritten in Rust for v1.2). While the underlying ideas (LZ77, BWT, rANS, context mixing, JPEG DCT re-encoding, DEFLATE replay) are well-known techniques, `furl-engine` uses zero third-party compression libraries for `.furl` — its only crate dependencies handle OS APIs, Vulkan GPU loading, and Linux cryptography ([`crates/furl-engine/Cargo.toml`](../crates/furl-engine/Cargo.toml)). An unmodified copy of 7-Zip's `7z.dll` is bundled alongside Furl solely to handle non-Furl formats like 7z and RAR (and writing 7z/TAR.XZ/TAR.BZ2 on Windows 10). See [THIRD-PARTY-NOTICES.md](../THIRD-PARTY-NOTICES.md).

**What if Furl is abandoned one day?**
Your existing binary keeps working offline forever — `furl.exe` needs no installation or internet access, so you can archive a copy right alongside your data. The full Windows and Linux source code is MIT-licensed, the format is documented in [FORMAT.md](FORMAT.md), and regression tests enforce backward compatibility with every released version since v1.0.0. For long-term interchange with other tools, Furl can also create standard ZIP, 7z, and TAR archives.

**Can I use my PC normally while Furl is packing?**
Yes. Because Furl uses all available cores, heavy jobs can cause UI stutter. Click **Background** in the desktop app (or pass `--background` on the command line) so every other program gets CPU and disk priority. In an internal 60 Hz frame-timing test alongside `furl a -3` on a 16-core PC, 3.4% of frames arrived late beside normal Furl, versus 0% in Background mode ([RESEARCH.md](RESEARCH.md)). On an idle PC, Background mode adds no extra time unless reading heavily from an SSD (where low I/O priority can take up to 1.5× longer).

**Why should I trust self-published benchmarks?**
You shouldn't take them on faith — they were measured by the project on one machine. That is why [BENCHMARKS.md](BENCHMARKS.md) documents every condition, publishes 14 third-party public datasets alongside Furl's own sets, and highlights the cases where Furl loses. Archive sizes are identical on any machine; speeds will vary with your CPU, storage, and antivirus software.

## Check it yourself

### Verify bit-for-bit integrity (Windows PowerShell)

Pick any folder (for example, `D:\Photos`) and test a full round-trip:

```powershell
furl a test.furl D:\Photos          # Pack the folder
furl t test.furl                    # Decompress in memory and check all checksums
furl x test.furl -o D:\Unpacked     # Extract to a fresh directory (D:\Unpacked\Photos)
```

*(If you're using the portable ZIP instead of the installer, use `.\furl.exe`.)*

Now verify independently using Windows' own SHA-256 hashing. If the final command outputs nothing, every filename and byte matches:

```powershell
function Sums($folder) {
    Get-ChildItem -LiteralPath $folder -Recurse -File -Force | Get-FileHash |
        ForEach-Object { $_.Hash + $_.Path.Substring($folder.Length) }
}
Compare-Object (Sums D:\Photos) (Sums D:\Unpacked\Photos)
```

Use full paths without a trailing `\`. On Linux, simply run `diff -r ~/photos ~/unpacked/photos`.

### Run the benchmark script

With Windows, Python 3.12+, 7-Zip, `zstd`, and the Furl repository:

```bash
python bench\compare.py --furl path\to\furl.exe --zstd path\to\zstd.exe D:\Photos
```

The script packs and unpacks your folder with each tool in turn, verifies byte-exact extraction, and reports sizes, times, and peak RAM. See [BENCHMARKS.md](BENCHMARKS.md#do-it-yourself) and [DEVELOPMENT.md](DEVELOPMENT.md#measuring) for details.

## Glossary

- **Block:** An independent chunk of data compressed and checksummed as a unit.
- **Byte:** The basic unit of file size (1 KB = 1,000 bytes, 1 MB = 1,000,000 bytes, 1 GB = 1,000,000,000 bytes in Furl's benchmark tables).
- **Checksum:** A compact fingerprint computed from a block's or file's bytes to detect accidental corruption.
- **Core / Thread:** A physical processing unit inside your CPU (**core**) and a concurrent stream of execution running on it (**thread**).

## Further reading

- [BENCHMARKS.md](BENCHMARKS.md) — complete results, methodology, and losses
- [FORMAT.md](FORMAT.md) — binary specification of the `.furl` format
- [RESEARCH.md](RESEARCH.md) — compression experiments, including ideas that didn't pan out
- [DEVELOPMENT.md](DEVELOPMENT.md) — building, testing, fuzzing, and benchmarking Furl
- [`crates/furl-engine/src`](../crates/furl-engine/src) — engine source code
