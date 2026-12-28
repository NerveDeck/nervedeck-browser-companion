# NerveDeck Browser Companion

[![CI](https://github.com/NerveDeck/nervedeck-browser-companion/actions/workflows/ci.yml/badge.svg)](https://github.com/NerveDeck/nervedeck-browser-companion/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/NerveDeck/nervedeck-browser-companion?display_name=tag)](https://github.com/NerveDeck/nervedeck-browser-companion/releases)
[![Downloads](https://img.shields.io/github/downloads/NerveDeck/nervedeck-browser-companion/total)](https://github.com/NerveDeck/nervedeck-browser-companion/releases)
[![License](https://img.shields.io/badge/license-AGPL--3.0-blue)](LICENSE)
[![Stars](https://img.shields.io/github/stars/NerveDeck/nervedeck-browser-companion?style=flat)](https://github.com/NerveDeck/nervedeck-browser-companion/stargazers)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-buy_me_a_coffee-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/codewrath)
[![GitHub Sponsors](https://img.shields.io/badge/GitHub_Sponsors-sponsor-EA4AAA?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/HarshalKudale)

A small extension for Chrome, Edge, Brave and other Chromium browsers, and for Firefox and Zen. It
lets the [NerveDeck](https://github.com/NerveDeck/nervedeck) `browser-plugin` control the browser through
its real extension APIs, instead of focusing the window and sending keyboard shortcuts.

Open NerveDeck, add a Browser Controls action and pick your browser from **Browser**: the list shows
the browsers that are connected right now. No browser listed? Check that the extension is installed
and enabled, and that NerveDeck is running.

## What it does

Everything the NerveDeck browser actions do runs in the browser: new / close / reopen / next /
previous tab, new window, private window, reload, hard reload, back, forward, stop, print, bookmark
the page, fullscreen, page zoom (the dial slider and hold zoom), open a URL, the bookmarks and
history wheels, and Custom Keybind (sent to the page as key events).

Not every action has an extension API in every browser. These still send a keyboard shortcut to the
browser (NerveDeck brings it to the front first): Focus Address Bar, Find in Page and Save Page in all
browsers, and Open Downloads / History / Bookmarks Manager in Firefox and Zen. Custom Keybind reaches
the page only (a page can ignore synthetic keys; browser shortcuts like Ctrl+T don't work through it).

**Private windows.** Browsers only let an extension open one after you allow it in private windows
(Chrome: *Allow in Incognito*; Firefox: *Run in Private Windows*).

## Install

- **Chrome, Edge, Brave and other Chromium browsers:** from the Chrome Web Store (in Edge, turn
  on *Allow extensions from other stores* when it asks).
- **Firefox and Zen:** from addons.mozilla.org.

Or load a build from a [release](https://github.com/NerveDeck/nervedeck-browser-companion/releases):

- **Chromium:** unzip `nervedeck-browser-companion-chrome-*.zip`, open `chrome://extensions`, turn on
  *Developer mode*, *Load unpacked*, pick the folder.
- **Firefox / Zen:** `about:debugging` → *This Firefox* → *Load Temporary Add-on…* → the
  `manifest.json` of the unzipped `…-firefox-*.zip` (temporary until you restart the browser).

The extension reads an optional `port` from its local storage (default `32147`), matching the
plugin's `BROWSER_PORT` setting.

## Privacy

It collects nothing and connects to nothing but NerveDeck on your own computer: see
[PRIVACY.md](PRIVACY.md).

## Development

See [CONTRIBUTING.md](CONTRIBUTING.md). This is one of the
[NerveDeck companions](https://github.com/NerveDeck/nervedeck-companion).

## License

GNU AGPL 3.0 or later, see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md) (versions released before were MIT).
Contributions go under the [CLA](https://github.com/NerveDeck/.github/blob/master/CLA.md). "NerveDeck" is a
trademark, see [TRADEMARKS](https://github.com/NerveDeck/.github/blob/master/TRADEMARKS.md).
