<p align="center">
  <img src="assets/kodexbar-128.png" alt="KodexBar logo" width="96" height="96">
</p>

<h1 align="center">KodexBar</h1>

<p align="center">
  A KDE Plasma 6 panel widget for tracking AI usage limits and credits via the CodexBar CLI.
</p>

<p align="center">
  <a href="https://www.opendesktop.org/p/2380630/">KDE Store</a> ·
  <a href="https://github.com/tylxr59/KodexBar/releases/latest">Latest release</a> ·
  <a href="LICENSE">MIT License</a>
</p>

---

KodexBar brings [CodexBar](https://github.com/steipete/CodexBar)-style AI quota tracking to the KDE Plasma 6 panel. It shows usage percentages, reset countdowns, credit balances, local cost estimates, and provider status for Codex, Claude, OpenAI, Gemini, Copilot, OpenRouter, Bedrock, GroqCloud, and anything else supported by the upstream `codexbar` CLI. Authentication and provider settings stay in CodexBar (`~/.codexbar/config.json`); KodexBar handles the Plasma UI.

<p align="center">
  <img src="screenshot.png" alt="KodexBar widget screenshot">
</p>

## Highlights

- **Panel glance and detailed popup.** Show one or multiple providers side by side in the panel, with warning/critical theme colours at 80% and 95% used, and click for full session/weekly bars, credits, local cost summaries, and status.
- **Linux-ready.** `Best available` mode falls back automatically across Linux-capable CLI, OAuth, and API sources when macOS-only sources aren't available.
- **Resilient polling.** Refreshes never overlap, stuck runs time out cleanly, failures back off automatically, and the last good numbers stay visible.

## Quick start

Requires KDE Plasma 6 (`kpackagetool6`) and the [CodexBar CLI](https://github.com/steipete/CodexBar) with your provider credentials configured (`codex login`, `claude /login`, or API keys in `~/.codexbar/config.json`).

**1. Install the CodexBar CLI** (via Homebrew on Linux or a tarball from [CodexBar releases](https://github.com/steipete/CodexBar/releases/latest)):

```sh
brew install steipete/tap/codexbar
codexbar usage --format json --pretty
```

**2. Install the widget:**

- **KDE Store:** Right-click your panel → **Add Widgets…** → **Get New Widgets…** → search **KodexBar**.
- **Release package:** Download the `.plasmoid` from [Releases](https://github.com/tylxr59/KodexBar/releases/latest) and run `kpackagetool6 -t Plasma/Applet -i KodexBar-*.plasmoid` (use `-u` and `plasmashell --replace` to update, or `-r com.tylxr.kodexbar` to uninstall).

Then add **KodexBar** to your panel.

## Usage and configuration

- **Click** to toggle the popup, **middle-click** to refresh immediately, **hover** for a multi-provider summary tooltip, or navigate by keyboard (`Tab`, `Enter`/`Space`).
- Right-click → **Configure KodexBar…** to set the `codexbar` binary path, refresh interval (default 60s), provider/source selection, panel display options, status polling, and local cost summary. Selecting a specific provider/source directly is faster than `Best available`.

## Troubleshooting

- **Works in terminal but shows `No data` in Plasma:** Plasma doesn't always inherit your shell's `PATH`. Set the full absolute path to `codexbar` under **Command** in widget settings.
- **Verify CLI output first:** Run `codexbar usage --format json --json-only --source auto` in a terminal to confirm CodexBar itself returns data (or `codexbar cost --format json --pretty` if the cost section is missing).
- **Codex shows signed out:** Run `codex login` and refresh the widget.

## Acknowledgements and license

MIT. See [LICENSE](LICENSE). Built on [CodexBar](https://github.com/steipete/CodexBar) by [@steipete](https://github.com/steipete), with refresh reliability, colour coding, tooltips, and keyboard accessibility contributed via [@Yoryoboy](https://github.com/Yoryoboy)'s fork ([Yoryoboy/KodexBar](https://github.com/Yoryoboy/KodexBar)).
