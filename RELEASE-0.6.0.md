## JavaScript engine 0.6.0

Embedders can disable compilation from strings for a JavaScript realm. The runtime can use this to enforce script policy for supported pages.

**Matched versions** · [Waypoint 0.7.0 · Rustium 0.6.0](https://github.com/pramit-maity/waypoint-browser/tree/0.7.0/COMPONENTS.json)

### Install

- **Windows x64** · [Download the per-user installer](https://github.com/pramit-maity/waypoint-js/releases/download/0.6.0/waypoint-js-0.6.0-Setup-x64.exe). Close the previous version first. Open the installed shortcut or run `waypoint-js.exe --self-test` from the installation folder in a terminal. Remove it in Settings → Apps → Installed apps.
- **Debian / Ubuntu amd64** · [Download the Debian package](https://github.com/pramit-maity/waypoint-js/releases/download/0.6.0/waypoint-js-0.6.0-amd64.deb), run `sudo apt install ./waypoint-js-0.6.0-amd64.deb` in the download folder, then run `waypoint-js --self-test`.
- **Portable** · Extract the Windows ZIP or Linux tar.xz and keep the files together. The [source ZIP](https://github.com/pramit-maity/waypoint-js/releases/download/0.6.0/waypoint-js-0.6.0-source.zip) and SHA256SUMS.txt are attached below.

### Limits

The console runs JavaScript with Boa. A web page also needs a DOM, network host and rendering engine.

Development preview for public test data. The Windows binaries are unsigned. Avoid private accounts and sensitive data. Review the [source and license](https://github.com/pramit-maity/waypoint-js/tree/0.6.0) before using or distributing the code.
