# ScreenSlick Companion

The desktop companion app for [ScreenSlick](https://screenslick.com), the screen recorder and video editor for making polished product demos.

The companion adds native recording superpowers that a browser can't provide on its own:

- **Native screen recording** of full displays, individual windows, or custom areas
- **Cursor and click telemetry** for smooth automatic zooms that follow your mouse
- **Microphone and system audio capture** as separate editable tracks
- **Instant editor handoff**: stop recording and your footage opens in the ScreenSlick editor, ready to edit

## Download

Grab the latest installer from the [Releases page](https://github.com/deifosv/screenslick-companion/releases/latest), or download directly:

**[ScreenSlick-Companion-Setup.exe](https://github.com/deifosv/screenslick-companion/releases/latest/download/ScreenSlick-Companion-Setup.exe)**

### Requirements

- Windows 10 or 11 (64-bit)

### A note on Windows SmartScreen

The installer is not yet code-signed, so Windows may show a "Windows protected your PC" warning. Click **More info**, then **Run anyway**. Code signing is on the roadmap.

## How it works

1. Install and launch ScreenSlick Companion. It runs a local bridge on `127.0.0.1:17373` that only [screenslick.com](https://screenslick.com) (or your paired editor) can talk to.
2. Open the [ScreenSlick recording studio](https://screenslick.com/record-studio) and pair it with the companion (one click, approved on your machine).
3. Record. When you stop, the recording opens in the editor automatically.

Recordings are stored locally on your machine and are only transferred into the editor in your own browser. Nothing is uploaded to a server during recording.

## Troubleshooting

- **The editor says the import was blocked or "Failed to fetch":** a browser extension (ad blocker or privacy tool) may be blocking pages from reaching local apps. Allow screenslick.com in the extension, or use the editor's **Package** button to import the recording folder manually.
- **Can't find a recording:** use the folder button in the companion to open the local recordings folder.

## Support

Questions or bug reports: open an [issue](https://github.com/deifosv/screenslick-companion/issues) or reach out via [screenslick.com](https://screenslick.com).
