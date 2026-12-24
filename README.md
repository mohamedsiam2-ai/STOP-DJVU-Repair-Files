# Siam Native Recovery

Windows desktop application for attempting recovery and repair of damaged or STOP/Djvu-encrypted photos, documents, archives, and videos.

**Created by Mohamed Siam**  
Contact: MohamedSiam2@gmail.com  
[Facebook](https://www.facebook.com/mohamed.siam.3551)

## Features

- Single-file photo and document repair with drag-and-drop.
- Batch folder recovery, review gallery, and recovery history.
- RAW camera photo recovery and optional reference-based fallback.
- JPEG repair attempts with native diagnostics.
- Video repair tools for MP4/MOV and related formats.
- Built-in **Check Updates** button that checks GitHub Releases and offers to download a newer package.

> **Recovery is not guaranteed.** Encrypted or overwritten image data may be unrecoverable. In particular, JPEGs missing original Huffman tables may fail to decode. The app does not decrypt STOP/Djvu ransomware keys.

## Download and install

1. Open the [Releases page](https://github.com/mohamedsiam2-ai/STOP-DJVU-Repair-Files/releases).
2. Download the latest `Siam-Native-Recovery-*-Setup.exe` release asset.
3. Verify the SHA-256 checksum if one is published.
4. Run setup and open **Siam Native Recovery**.
5. Keep originals untouched and save recovered outputs to a separate location.

**Windows x64** is the intended target. A published, tested installer is required before these steps can be used; the source build kit is not itself an installer.

## Usage

See [User Guide](docs/USER-GUIDE.md), [Troubleshooting](docs/TROUBLESHOOTING.md), and [Release Process](docs/RELEASING.md).

## Updates

Use **Check Updates** to query this repository's published GitHub Releases. The updater downloads a selected release asset; installation is manual. The repository must be configured as `mohamedsiam2-ai/STOP-DJVU-Repair-Files` in `github-update.json`.

## Development

The source build kit uses .NET 8 WPF, a native GCC-based recovery engine, and Inno Setup for Windows packaging. See [Build Guide](docs/BUILDING.md).

## Support

For a reproducible bug report, include application version, Windows version, steps to reproduce, and diagnostic log. **Do not publicly upload private or encrypted personal files.**

## License

No open-source license has been selected. Publishing source code without a license does not grant permission to reuse it. Add a license only after the project owner chooses one.
