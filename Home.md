<html>
<body>
<!--StartFragment--><html><head></head><body><h1>WBC Viewer Wiki</h1>
<p>Welcome to the <strong>WBC Viewer</strong> documentation. This wiki provides a comprehensive technical breakdown of the reverse-engineered <strong>.wbc</strong> binary format used by Webshots Desktop v1.x (1999–2003), the history of the platform, and instructions for building the recovery tools.</p>
<hr>
<h2>Navigation</h2>
<ul>
<li><a href="#quick-reference">Quick Reference</a></li>
<li><a href="#wbc-format-specification">WBC Format Specification</a>
<ul>
<li><a href="#file-header">File Header</a></li>
<li><a href="#image-table">Image Table</a></li>
<li><a href="#image-descriptor-block">Image Descriptor Block</a></li>
<li><a href="#image-data-layout">Image Data Layout</a></li>
<li><a href="#validation">Validation</a></li>
<li><a href="#defragmentation">Defragmentation</a></li>
<li><a href="#format-generations">Format Generations</a></li>
</ul>
</li>
<li><a href="#webshots-history">Webshots History</a>
<ul>
<li><a href="#origins-1995">Origins (1995)</a></li>
<li><a href="#the-classic-era-19992001">The Classic Era (1999–2001)</a></li>
<li><a href="#growth-and-encryption-20022004">Growth and Encryption (2002–2004)</a></li>
<li><a href="#acquisitions-and-decline-20042012">Acquisitions and Decline (2004–2012)</a></li>
<li><a href="#legacy-status">Legacy Status</a></li>
</ul>
</li>
<li><a href="#building-and-usage">Building and Usage</a>
<ul>
<li><a href="#compilation">Compilation</a></li>
<li><a href="#usage-guide">Usage Guide</a></li>
<li><a href="#keyboard-shortcuts">Keyboard Shortcuts</a></li>
</ul>
</li>
</ul>
<hr>
<h2>Quick Reference</h2>

Property | Value
-- | --
File extension | .wbc
Magic bytes | AB 16 FA 95 (LE: 0x95FA16AB)
Header size | 0x21A0 (8,608 bytes)
Max images per archive | 160
Image table offset | 0x0898
Image table entry size | 40 bytes
Descriptor block magic | E2 CD 71 F0 (LE: 0xF071CDE2)
Descriptor block size | 0x828 (2,088 bytes)
Image data | Raw JPEG + uncompressed BMP thumbnail
Encryption | None (Classic format)
Byte order | Little-endian throughout


<hr>
<p><strong>Repository:</strong> <a href="https://github.com/coreynguyen/WBC_Viewer">coreynguyen/WBC_Viewer</a></p></body></html><!--EndFragment-->
</body>
</html># WBC Viewer Wiki

Welcome to the **WBC Viewer** documentation. This wiki provides a comprehensive technical breakdown of the reverse-engineered **.wbc** binary format used by Webshots Desktop v1.x (1999–2003), the history of the platform, and instructions for building the recovery tools.

---

## Navigation

- [[Quick Reference](#quick-reference)](#quick-reference)
- [[WBC Format Specification](#wbc-format-specification)](#wbc-format-specification)
  - [[File Header](#file-header)](#file-header)
  - [[Image Table](#image-table)](#image-table)
  - [[Image Descriptor Block](#image-descriptor-block)](#image-descriptor-block)
  - [[Image Data Layout](#image-data-layout)](#image-data-layout)
  - [[Validation](#validation)](#validation)
  - [[Defragmentation](#defragmentation)](#defragmentation)
  - [[Format Generations](#format-generations)](#format-generations)
- [[Webshots History](#webshots-history)](#webshots-history)
  - [[Origins (1995)](#origins-1995)](#origins-1995)
  - [[The Classic Era (1999–2001)](#the-classic-era-19992001)](#the-classic-era-19992001)
  - [[Growth and Encryption (2002–2004)](#growth-and-encryption-20022004)](#growth-and-encryption-20022004)
  - [[Acquisitions and Decline (2004–2012)](#acquisitions-and-decline-20042012)](#acquisitions-and-decline-20042012)
  - [[Legacy Status](#legacy-status)](#legacy-status)
- [[Building and Usage](#building-and-usage)](#building-and-usage)
  - [[Compilation](#compilation)](#compilation)
  - [[Usage Guide](#usage-guide)](#usage-guide)
  - [[Keyboard Shortcuts](#keyboard-shortcuts)](#keyboard-shortcuts)

---

## Quick Reference

| Property | Value |
|----------|-------|
| **File extension** | `.wbc` |
| **Magic bytes** | `AB 16 FA 95` (LE: `0x95FA16AB`) |
| **Header size** | `0x21A0` (8,608 bytes) |
| **Max images per archive** | 160 |
| **Image table offset** | `0x0898` |
| **Image table entry size** | 40 bytes |
| **Descriptor block magic** | `E2 CD 71 F0` (LE: `0xF071CDE2`) |
| **Descriptor block size** | `0x828` (2,088 bytes) |
| **Image data** | Raw JPEG + uncompressed BMP thumbnail |
| **Encryption** | None (Classic format) |
| **Byte order** | Little-endian throughout |

---

## WBC Format Specification

The `.wbc` (Webshots Collection) file is a flat binary container holding up to 160 images. All values are stored in **little-endian** format. This specification was reverse-engineered from hex analysis of original Webshots Desktop v1.x archive files.

### Overview

```
┌──────────────────────────────────┐  0x0000
│         File Header              │
│       (0x21A0 / 8,608 bytes)     │
│                                  │
│  ┌────────────────────────────┐  │  0x0000  Magic + Version + Title
│  │  Fixed Header Fields       │  │
│  └────────────────────────────┘  │
│  ┌────────────────────────────┐  │  0x0894  Image Count
│  │  Image Table               │  │  0x0898  Table Entries (160 × 40)
│  │  (6,404 bytes)             │  │
│  └────────────────────────────┘  │
├──────────────────────────────────┤  0x21A0
│       Image Block 0              │
│  ┌────────────────────────────┐  │
│  │  Descriptor (0x828 bytes)  │  │
│  ├────────────────────────────┤  │
│  │  JPEG Data (variable)      │  │
│  ├────────────────────────────┤  │
│  │  BMP Thumbnail (variable)  │  │
│  └────────────────────────────┘  │
├──────────────────────────────────┤
│       Image Block 1              │
│           ...                    │
├──────────────────────────────────┤
│       Image Block N              │
└──────────────────────────────────┘
```

### File Header

**Total size:** `0x21A0` (8,608 bytes)

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| `0x0000` | 4 | uint32 | **Magic number** — `0x95FA16AB` (bytes: `AB 16 FA 95`) |
| `0x0004` | 4 | — | Reserved |
| `0x0008` | 4 | uint32 | **Format version** |
| `0x000C` | 256 | char[256] | **Collection title** — null-terminated ASCII string |
| `0x010C` | … | — | Padding / unknown fields |
| `0x0894` | 4 | uint32 | **Image count** — number of valid entries (0–160) |
| `0x0898` | 6,400 | array | **Image table** — 160 entries × 40 bytes each |

The image table always reserves space for 160 entries regardless of how many images are stored. The image count field at `0x0894` indicates how many entries are actually valid.

### Image Table

The table begins at offset `0x0898`. Entry *i* is located at `0x0898 + (i × 40)`.

**Entry Structure (40 bytes):**

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| `0x00` | 4 | uint32 | **Block offset** — absolute file offset to this image's descriptor block |
| `0x04` | 4 | uint32 | **Block size** — total size of the image block (descriptor + JPEG + BMP) |
| `0x08` | 4 | — | Reserved |
| `0x0C` | 4 | uint32 | **Timestamp** — Unix epoch (seconds since 1970-01-01) |
| `0x10` | 24 | — | Reserved |

The block offset points to the beginning of the image's descriptor block. All image data (descriptor, JPEG, BMP) is stored contiguously starting at that offset.

### Image Descriptor Block

Every image block begins with a descriptor of **0x828 (2,088) bytes**, followed by the raw image data. The descriptor has its own magic number for validation.

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| `0x000` | 4 | uint32 | **Descriptor magic** — `0xF071CDE2` (bytes: `E2 CD 71 F0`) |
| `0x004` | 4 | uint32 | Descriptor size |
| `0x008` | 4 | uint32 | Block size |
| `0x00C` | 256 | char[256] | **Filename** — original source filename, null-terminated ASCII |
| `0x10C` | 256 | char[256] | **Title** — display title of the image |
| `0x20C` | 256 | char[256] | **Credit** — photographer / source attribution |
| `0x30C` | 128 | char[128] | **Description** — text description of the image |
| `0x38C` | 8 | char[8] | **Extension** — file extension string (e.g. `"jpg"`) |
| `0x394` | 4 | uint32 | **JPEG size** — size of the full-resolution JPEG data in bytes |
| `0x398` | 4 | uint32 | **BMP size** — size of the thumbnail BMP data in bytes |
| `0x39C` | … | — | Reserved |
| `0x42C` | 4 | uint32 | **Timestamp** — Unix epoch (duplicate of table entry) |
| `0x430` | … | — | Padding to 0x828 |

### Image Data Layout

Immediately following the descriptor, the image data is stored as two contiguous blobs:

| Region | Offset from Block Start | Size |
|--------|------------------------|------|
| **Descriptor** | `+0x000` | `0x828` (fixed) |
| **JPEG Data** | `+0x828` | `jpegSize` (variable) |
| **BMP Thumbnail** | `+0x828 + jpegSize` | `bmpSize` (variable) |

**JPEG Data:** The full-resolution image stored as a standard JPEG stream, starting with the SOI marker (`FF D8`). This data can be extracted directly and saved as a `.jpg` file with no further processing — no decryption, no decompression, no re-encoding.

**BMP Thumbnail:** A small preview image stored as an uncompressed Windows BMP. Contains a standard `BITMAPFILEHEADER` + `BITMAPINFOHEADER` followed by raw pixel data in 24-bit BGR format (bottom-up DIB). When loading into a GDI `HBITMAP` via `CreateDIBSection`, the bytes copy directly with no channel swapping required.

### Validation

When parsing a `.wbc` file, the following checks should be performed in order:

1. **File size** — Must be at least `0x21A0` bytes (minimum header size)
2. **File magic** — First 4 bytes must equal `0x95FA16AB`
3. **Image count** — Value at `0x0894` must be between 0 and 160
4. **Block bounds** — Each image's `blockOffset + 0x828` must not exceed the file size
5. **Descriptor magic** — First 4 bytes at each block offset must equal `0xF071CDE2`
6. **Data bounds** — `blockOffset + 0x828 + jpegSize + bmpSize` must not exceed the file size

If any check fails mid-parse, stop at the last valid entry rather than rejecting the entire file. This allows partially corrupt archives to still yield recoverable images.

### Defragmentation

When images are deleted from a WBC archive by the original Webshots software, the image table entries are removed and the count is decremented, but the actual data blocks may remain in the file as dead space. Over time this can waste significant disk space.

Defragmentation rewrites the archive by:

1. Reading all valid image blocks sequentially
2. Packing them contiguously after the header (starting at `0x21A0`)
3. Rebuilding the image table with updated block offsets
4. Truncating the file to remove trailing dead space

### Format Generations

| Format | Magic | Era | Encryption | Notes |
|--------|-------|-----|------------|-------|
| **Classic WBC** | `AB 16 FA 95` | 1999–2003 | None | **This specification** |
| WBZ | `43 AB 91 67` | 2002–2012 | XOR / bit-shift | Encrypted JPEG headers (~first 100 bytes) |
| WB1 | varies | 2000s | Partial | Single-image format |
| WBD | varies | 2000s | Varies | Desktop data file |

The later encrypted formats apply XOR-based obfuscation to the first ~100 bytes of the JPEG stream, making the images unreadable without the corresponding decryption routine. These formats are **not** covered by this specification.

---

## Webshots History

### Origins (1995)

Webshots was created by Auralis, Inc. in San Diego, California. Founded by Andrew Laakmann, Danna Stillman, Nick Wilder, and Narendra Rocherolle, it began as a sports-oriented screensaver sold at retail for desktop computers. The founders migrated the desktop software to the web and created one of the earliest photo-sharing services online.

### The Classic Era (1999–2001)

The Webshots Desktop application (v1.x) became the premier wallpaper manager for Windows. Users could browse and download curated collections of high-resolution photography — nature, landscapes, travel, cityscapes, wildlife — stored locally in `.wbc` collection files. The format was designed for efficiency: the software could memory-map a collection file and instantly browse thumbnails without extracting anything to disk.

These early archives used a simple proprietary container with no encryption — raw JPEGs and BMP thumbnails packed behind a fixed-size header. This is the format that WBC Viewer targets.

Webshots became profitable by 2001 through a combination of advertising revenue, freemium subscriptions, and merchandise sales. By 2000, it was already ranked the #1 online photo destination.

### Growth and Encryption (2002–2004)

As premium content became a larger revenue stream, later versions of Webshots Desktop (v2.0+) introduced encrypted file formats to protect paid content. The `.wbz` format used **XOR-based obfuscation** on the first ~100 bytes of JPEG headers to prevent third-party extraction. The `.wbc` format itself gained encrypted variants that are incompatible with the classic container.

By 2004, Webshots was grossing $15 million per year with over 200,000 paid subscribers, ranking as the #1 photo-sharing site and a top-50 web media property per ComScore. Alexa ranked it as the second-largest English-language privately held web media property, behind only weather.com.

### Acquisitions and Decline (2004–2012)

**2004** — CNET Networks acquired Webshots for **$71 million** in cash. During this period, the photo-sharing landscape was fragmenting: Flickr gained traction with bloggers, Facebook Photos dominated at universities, Photobucket became the default on MySpace, and SmugMug carved out professional photography.

**2007** — CNET sold Webshots to American Greetings for **$45 million** in cash.

**2010** — American Greetings bundled the Kiwee Toolbar with the Webshots Desktop installer, generating user complaints and controversy.

**2012** — American Greetings sold Webshots to Threefold Photos, Inc. in October. The original image hosting service was shut down on December 1, 2012.

**2013** — Threefold Photos launched "Webshots Wallpaper & Screensaver" (Smile by Webshots), using entirely new file formats that could **not** open legacy `.wbc` or `.wb1` files.

### Legacy Status

When the original Webshots service shut down and the new application dropped backward compatibility, millions of `.wbc` collection files became orphaned. Users who had downloaded curated collections over the years — sometimes hundreds of images each — found themselves unable to open their own files.

The original Webshots Desktop v1.x software still functions on modern Windows but is no longer distributed. Third-party tools exist (XnView, Ultimate Webshots Converter, BioniX Wallpaper), but the `.wbc` format itself was never publicly documented.

This project provides a lightweight, dependency-free viewer alongside a fully documented format specification, so that these files can be recovered and the format is preserved for archival purposes.

---

## Building and Usage

### Compilation

WBC Viewer is a single-file C++ application (~2,100 lines) using the Win32 API with **no external dependencies**. It uses `OleLoadPicture` for JPEG decoding, memory-mapped file I/O, and owner-drawn controls for consistent theming.

**Requirements:**
- [[TDM-GCC 32-bit](https://jmeubank.github.io/tdm-gcc/)](https://jmeubank.github.io/tdm-gcc/) or any MinGW distribution
- [[Code::Blocks](https://www.codeblocks.org/)](https://www.codeblocks.org/) (optional — project file included)

**MinGW command line:**

```bash
g++ -o WBC_Viewer.exe wbc_viewer.cpp ^
    -DUNICODE -D_UNICODE ^
    -DWINVER=0x0501 -D_WIN32_WINNT=0x0501 ^
    -lgdi32 -lole32 -loleaut32 -lcomctl32 ^
    -lcomdlg32 -lshlwapi -luuid -ldwmapi ^
    -mwindows
```

Or open `WBC_Viewer.cbp` in Code::Blocks and build (F9). The project is pre-configured for TDM-GCC 32-bit.

The `-DWINVER=0x0501` flag targets Windows XP as the minimum platform. Dark title bar support (`DwmSetWindowAttribute`) is runtime-loaded and gracefully degrades on older systems.

### Usage Guide

**Opening files** — Drag and drop any `.wbc` file onto the window, use File → Open (`Ctrl+O`), or pass the path as a command-line argument.

**Browsing** — The thumbnail strip on the left shows BMP previews. Click any thumbnail or use ← / → arrow keys to navigate. The status bar displays the image index, filename, dimensions, and zoom level.

**Zoom and pan** — Mouse wheel zooms anchored to the cursor position. Click and drag to pan when zoomed in. Zoom range is 5%–1600%.

**Exporting:**
- `Ctrl+S` — Export the current image as JPEG (raw extraction, no re-encoding)
- `Ctrl+Shift+S` — Batch export the entire collection to a folder

**Defragmentation** (`F5`) — Rewrites the archive to reclaim dead space from deleted image slots, packing all valid blocks contiguously and truncating the file.

**Themes** — View → Theme offers Auto (follows Windows 10/11 system preference), Dark, and Light modes. Auto defaults to Light on Windows XP/7/8 where the system preference registry key doesn't exist.

### Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Ctrl+O` | Open archive |
| `Ctrl+S` | Export current image |
| `Ctrl+Shift+S` | Export all images |
| `←` / `→` | Previous / Next image |
| `+` / `-` | Zoom in / out |
| `0` or `1` | Actual size (100%) |
| `F` | Fit to window |
| `F5` | Defragment archive |
| Double-click | Toggle fit ↔ 100% |

---

**Repository:** [[coreynguyen/WBC_Viewer](https://github.com/coreynguyen/WBC_Viewer)](https://github.com/coreynguyen/WBC_Viewer)