# ReadingTrack for Linux

Read PDFs, highlight what matters, write it in your own words and review it before you forget.
ReadingTrack keeps your library on your computer. A ReadingTrack account is optional and brings in the articles
you saved on the web, in Chrome and on your phone.

![ReadingTrack on Linux](screenshots/light-01-today.png)

## Install

From Flathub (once it's listed):

```bash
flatpak install flathub com.boolescale.readingtrack
```

This repository holds the Flatpak manifest, the screenshots for the store listing and the release archives the
manifest installs. The app is closed source and free to use; see [LICENSE](LICENSE).

## Releases

Each [release](https://github.com/readingtrack/readingtrack-linux/releases) has
`readingtrack-linux-<version>-x86_64.tar.xz`, built against the GNOME 51 runtime: the app, its local MCP server
for Claude and Codex (`rts-mcp`), the desktop file, AppStream metadata and icons. PDFium comes from
[bblanchon/pdfium-binaries](https://github.com/bblanchon/pdfium-binaries) through the manifest.

To build the Flatpak from this repository:

```bash
flatpak-builder --user --install-deps-from=flathub --install --force-clean build com.boolescale.readingtrack.yml
flatpak run com.boolescale.readingtrack
```

## Claude and Codex

Preferences → Claude and Codex shows the command to connect your library, for example:

```bash
claude mcp add --scope user readingtrack -- flatpak run --command=rts-mcp com.boolescale.readingtrack
```

## Feedback

Choose **Send Feedback** in the app's main menu, or [open an issue](https://github.com/readingtrack/readingtrack-linux/issues).
More at [readingtrack.com](https://www.readingtrack.com/).
