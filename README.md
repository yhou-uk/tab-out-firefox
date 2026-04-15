# Tab Out for Firefox

**Keep tabs on your tabs.** Firefox port of the [Tab Out](https://github.com/zarazhangrui/tab-out) Chrome extension.

Tab Out replaces your new tab page with a dashboard of everything you have open. Tabs are grouped by domain, with homepages (Gmail, X, LinkedIn, etc.) pulled into their own group. Close tabs with a satisfying swoosh + confetti.

No server. No account. No external API calls. Just a Firefox extension.

---

## Install

1. Open Firefox and go to `about:debugging#/runtime/this-firefox`
2. Click **"Load Temporary Add-on"**
3. Navigate to this folder and select `manifest.json`
4. Open a new tab to see Tab Out

> **Note:** Temporary add-ons are removed when Firefox restarts. For permanent installation, the extension needs to be signed via [addons.mozilla.org](https://addons.mozilla.org/).

---

## Features

- **See all your tabs at a glance** on a clean grid, grouped by domain
- **Homepages group** pulls Gmail inbox, X home, YouTube, LinkedIn, GitHub homepages into one card
- **Close tabs with style** with swoosh sound + confetti burst
- **Duplicate detection** flags when you have the same page open twice, with one-click cleanup
- **Click any tab to jump to it** across windows, no new tab opened
- **Save for later** bookmark tabs to a checklist before closing them
- **Localhost grouping** shows port numbers next to each tab so you can tell your projects apart
- **Expandable groups** show the first 8 tabs with a clickable "+N more"
- **100% local** your data never leaves your machine
- **Pure Firefox extension** no server, no Node.js, no npm, no setup beyond loading the extension

---

## What changed from the Chrome version

| Area | Chrome (original) | Firefox (this port) |
|------|-------------------|---------------------|
| Manifest | `service_worker` | `background.scripts` |
| API namespace | `chrome.*` | `browser.*` (native Promises) |
| Extension URLs | `chrome-extension://` | `moz-extension://` |
| New tab detection | `chrome://newtab/` | `about:newtab` |
| Gecko settings | N/A | `browser_specific_settings.gecko` added |

All features are identical. No functionality was removed or changed.

---

## Tech stack

| What | How |
|------|-----|
| Extension | Firefox Manifest V3 (requires Firefox 109+) |
| Storage | browser.storage.local |
| Sound | Web Audio API (synthesized, no files) |
| Animations | CSS transitions + JS confetti particles |

---

## Credits

This is a Firefox port of **Tab Out**, originally built by [Zara](https://x.com/zarazhangrui).

- Original repo: [github.com/zarazhangrui/tab-out](https://github.com/zarazhangrui/tab-out)

---

## License

MIT (same as the original)
