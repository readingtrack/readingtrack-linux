<p align="center">
  <img src="https://readingtrack.github.io/readingtrack-linux/icon.png" width="96" height="96" alt="">
</p>

<h1 align="center">ReadingTrack for Linux</h1>

<p align="center">
  <em>Read papers on Linux. Remember what you read.</em><br>
  A native GNOME app for the PDFs you want to learn from: highlight, write it in your own words,<br>
  turn it into review cards, and let Claude quiz you on it. Free, installs with Flatpak.
</p>

<p align="center">
  <a href="https://readingtrack.github.io/readingtrack-linux/"><strong>Download page</strong></a> ·
  <a href="https://readingtrack.github.io/readingtrack-linux/readingtrack.flatpakref"><strong>Install with Flatpak</strong></a> ·
  <a href="https://www.readingtrack.com/linux">readingtrack.com/linux</a>
</p>

![ReadingTrack for Linux: a paper with highlights and the Highlights sidebar](screenshots/light-03-reader.png)

## Install

```bash
flatpak install --user https://readingtrack.github.io/readingtrack-linux/readingtrack.flatpakref
```

Or open the [install file](https://readingtrack.github.io/readingtrack-linux/readingtrack.flatpakref) in GNOME Software
or KDE Discover. Updates arrive through Software or `flatpak update`.

- Runs on 64-bit (x86_64) Fedora, Ubuntu, Debian, Linux Mint, Pop!_OS, openSUSE, Arch and other distributions with
  Flatpak. On Ubuntu, install Flatpak first: `sudo apt install flatpak`.
- The GNOME runtime comes from Flathub, which is added for you. A Flathub listing is in preparation.
- Packages are signed with the ReadingTrack Flatpak key, fingerprint
  `152C B917 893A C963 B50E 12B8 D8E2 883A 68F7 E574`.

## What it does

- **A reader built for papers.** Fit width or page, thumbnails, the table of contents, search across every page,
  and your notes or a second paper side by side.
- **Highlights that come back.** Five colours and area highlights for figures and equations; turn a highlight into
  a card, and the daily review schedules it with FSRS.
- **Your own words.** Write what you understood beside each highlight, and keep Markdown notes linked to their
  sources.
- **Study with a goal.** Projects for a course, an exam or a literature review, with Write Studio for drafting;
  focus sessions, insights and your reading owl.
- **Take it with you.** Export an annotated PDF, Markdown for Obsidian or Anki cards; back up your library and
  restore it on Linux or Windows.
- **Your files stay on your computer.** No ads, no third-party tracking. A ReadingTrack account is optional and
  brings in the articles you saved on the web, in Chrome and on your phone.

## Screenshots

| | |
|:-:|:-:|
| ![Today](screenshots/light-01-today.png) | ![Library](screenshots/light-02-library.png) |
| Today: what needs you and what you were reading | Your library, searchable on every page |
| ![My understanding](screenshots/light-04-understanding.png) | ![Review](screenshots/light-10-review.png) |
| Your own words, right beside the highlight | Review cards made from your highlights |
| ![Notes](screenshots/light-12-notes-editor.png) | ![Project](screenshots/light-16-project.png) |
| Markdown notes linked to their sources | A project for a literature review |
| ![Focus](screenshots/light-06-focus.png) | ![Insights in dark mode](screenshots/dark-09-insights.png) |
| Focus sessions, with your reading owl | Insights, in dark mode |

Papers shown are from arXiv, shared under the Creative Commons Attribution 4.0 licence.

## Claude and Codex

ReadingTrack includes a local connection to your library (an MCP server). Preferences → Claude and Codex shows the
command, for example:

```bash
claude mcp add --scope user readingtrack -- flatpak run --command=rts-mcp com.boolescale.readingtrack
```

Then ask Claude for exam questions from your highlights, a quiz on a chapter, or a summary note. Cards Claude drafts
wait in Review → Suggested cards until you accept them. It runs on your computer, with your own Claude plan.

## This repository

The [download page](https://readingtrack.github.io/readingtrack-linux/) and the signed Flatpak repository live on
the `gh-pages` branch. [Releases](https://github.com/readingtrack/readingtrack-linux/releases) hold the
`readingtrack-linux-<version>-x86_64.tar.xz` archives. The app is free to use and closed source; see
[LICENSE](LICENSE).

## Feedback

Choose **Send Feedback** in the app's main menu, or
[open an issue](https://github.com/readingtrack/readingtrack-linux/issues). More at
[readingtrack.com](https://www.readingtrack.com/).
