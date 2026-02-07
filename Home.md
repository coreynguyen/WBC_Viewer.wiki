<html>
<body>
<!--StartFragment--><html><head></head><body><h1>WBC Viewer Wiki</h1>
<p>Welcome to the WBC Viewer documentation. This wiki covers the reverse-engineered WBC binary format used by Webshots Desktop v1.x and the tools built to read it.</p>
<h2>Pages</h2>
<ul>
<li><strong><a href="https://claude.ai/chat/WBC-Format-Specification">WBC Format Specification</a></strong> — Complete binary layout of the <code>.wbc</code> container: header, image table, descriptor blocks, and embedded image data</li>
<li><strong><a href="https://claude.ai/chat/Webshots-History">Webshots History</a></strong> — Background on Webshots Desktop, its various format generations, and why these files need a dedicated recovery tool</li>
<li><strong><a href="https://claude.ai/chat/Building-and-Usage">Building &amp; Usage</a></strong> — Compilation instructions, system requirements, and usage guide</li>
</ul>
<hr>
<h2>Quick Reference</h2>

Property | Value
-- | --
File extension | .wbc
Magic bytes | AB 16 FA 95 (LE: 0x95FA16AB)
Header size | 0x21A0 (8,608 bytes)
Max images per archive | 160
Image table entry size | 40 bytes
Descriptor block magic | E2 CD 71 F0 (LE: 0xF071CDE2)
Descriptor block size | 0x828 (2,088 bytes)
Image data | Raw JPEG + uncompressed BMP thumbnail
Encryption | None (plaintext)
Byte order | Little-endian throughout

</body></html><!--EndFragment-->
</body>
</html># WBC Viewer Wiki

Welcome to the WBC Viewer documentation. This wiki covers the reverse-engineered WBC binary format used by Webshots Desktop v1.x and the tools built to read it.

## Pages

- **[[WBC Format Specification](https://claude.ai/chat/WBC-Format-Specification)](WBC-Format-Specification)** — Complete binary layout of the `.wbc` container: header, image table, descriptor blocks, and embedded image data
- **[[Webshots History](https://claude.ai/chat/Webshots-History)](Webshots-History)** — Background on Webshots Desktop, its various format generations, and why these files need a dedicated recovery tool
- **[[Building & Usage](https://claude.ai/chat/Building-and-Usage)](Building-and-Usage)** — Compilation instructions, system requirements, and usage guide

---

## Quick Reference

| Property | Value |
|----------|-------|
| File extension | `.wbc` |
| Magic bytes | `AB 16 FA 95` (LE: `0x95FA16AB`) |
| Header size | `0x21A0` (8,608 bytes) |
| Max images per archive | 160 |
| Image table entry size | 40 bytes |
| Descriptor block magic | `E2 CD 71 F0` (LE: `0xF071CDE2`) |
| Descriptor block size | `0x828` (2,088 bytes) |
| Image data | Raw JPEG + uncompressed BMP thumbnail |
| Encryption | None (plaintext) |
| Byte order | Little-endian throughout |