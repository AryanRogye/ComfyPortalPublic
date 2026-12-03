<!-- Title -->
<h1 align="center">ComfyPortal</h1>

<!-- App Icon -->
<p align="center">
  <img
    src="./Assets/ComfyPortalIcon.png"
    alt="ComfyPortal App Icon"
    width="150"
    height="150"
  />
</p>

## Overview
ComfyPortal is a native macOS web browser built with SwiftUI, AppKit, and a modified version of WebKit.

Originally developed as a personal project, ComfyPortal aims to provide a customizable browsing experience while remaining lightweight and native to macOS.

## Downloads

ComfyPortal is available directly for macOS.
- [Download the latest release](https://github.com/AryanRogye/ComfyPortalPublic/releases/latest)
- [View previous releases](https://github.com/AryanRogye/ComfyPortalPublic/releases)

## Features

- Native macOS interface with customizable appearance
- Split tabs, pinned tabs, and visual tab switching
- Tab hibernation and automatic tab expiration
- Safari Web Extensions support, so extensions like uBlock Origin Lite and Bitwarden run right in the browser
- Built-in content blocking
- Private browsing and Keychain-backed password management
- Integrated Markdown notes editor
- Built-in MCP server for browser automation
- Task manager and JavaScript runner
- Automatic updates through Sparkle
- Picture-in-Picture support
- Ranked address bar suggestions
- Integrated AI sidebar with ChatGPT, Claude, and Gemini

ComfyPortal supports automatic updates.

## WebKit

ComfyPortal uses a modified version of WebKit maintained separately from the browser itself.

The modified WebKit source is available at [ComfyWebKit](https://github.com/AryanRogye/ComfyWebKit).

## Related Projects

- [ComfyPortal](https://github.com/AryanRogye/ComfyPortal) — The browser's source code.
- [ComfyWebKit](https://github.com/AryanRogye/ComfyWebKit) — Modified WebKit engine.
- [ComfyMarkdownStore](https://github.com/AryanRogye/ComfyMarkdownStore) — Markdown storage and UI components.
- [LocalShortcuts](https://github.com/AryanRogye/LocalShortcuts) — Native keyboard shortcut management.

## Requirements

- macOS 15.4 or later

## Project Status

ComfyPortal is actively developed and maintained as an independent project. Its source code is available at [ComfyPortal](https://github.com/AryanRogye/ComfyPortal), and its modified WebKit source at [ComfyWebKit](https://github.com/AryanRogye/ComfyWebKit).

Bug reports, feature requests, and feedback are welcome.

## Acknowledgements

ComfyPortal is built on open-source software. The full notices and license
texts ship inside the app under **Settings → Updates → Third-Party Notices**.

- **WebKit**: ComfyPortal bundles a modified WebKit. Parts of WebKit are
  licensed under LGPL-2.0 and LGPL-2.1, other parts under BSD-style licenses.
  The modified source is at [ComfyWebKit](https://github.com/AryanRogye/ComfyWebKit).
- **Content blocking rules**: the built-in blocker's rules are derived from
  [uBlock Origin Lite](https://github.com/uBlockOrigin/uBOL-home),
  [uBlock filters](https://github.com/uBlockOrigin/uAssets),
  [EasyList and EasyPrivacy](https://easylist.to),
  [Peter Lowe's list](https://pgl.yoyo.org/adservers/), and the
  [Malicious URL Blocklist](https://gitlab.com/malware-filter/urlhaus-filter).
  They are licensed under GPL-3.0. The rules and the scripts that generate them
  are in [`NetworkBlockingRules/`](NetworkBlockingRules/).
- **Swift packages**: Sparkle, Defaults, SwiftSoup, FaviconFinder, Hummingbird,
  the MCP Swift SDK, SwiftNIO, and other packages, under their MIT, Apache-2.0,
  and BSD licenses.

## License

The contents of this repository are licensed under the [MIT License](LICENSE),
except:

- [`NetworkBlockingRules/`](NetworkBlockingRules/), which is licensed under
  GPL-3.0.
- The ComfyPortal app itself (the release downloads and `updates/`), its name,
  and its icon, which are not covered by the MIT License.
