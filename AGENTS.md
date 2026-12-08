# AGENTS.md

## Stack

Plain QML / Kirigami KDE Plasma 6 applet (`metadata.json` + `contents/ui/main.qml`) with no compile step. Shells out to the upstream `codexbar` CLI (`codexbar usage --format json --json-only` and `codexbar cost`) for all provider data.

## Commands

```sh
# Install / reload local checkout in Plasma
kpackagetool6 -t Plasma/Applet -u .
plasmashell --replace

# Test standalone without restarting the desktop panel (needs plasma-sdk)
plasmoidviewer -a com.tylxr.kodexbar

# Package .plasmoid (needs jq and zip; writes dist/KodexBar-<version>.plasmoid)
scripts/package.sh
```

## Conventions and pitfalls

- **Keep auth and provider config in CodexBar.** KodexBar is strictly a UI layer over `codexbar` and `~/.codexbar/config.json`; don't add direct provider API calls or credential storage to the widget.
- **Linux source fallback.** Upstream CodexBar includes macOS-only WebKit/browser sources. Keep `Best available` mode trying CLI defaults first, then falling back across Linux-capable CLI/OAuth/API sources.
- **Refresh safety.** Never allow overlapping `codexbar` invocations. Abort stuck runs after 5 minutes, back off repeated failures (x2, x4, x8, capped at 30 minutes), and keep the last good payload visible rather than blanking the UI.
- **Plasma-native & keyboard accessible.** Use Kirigami / Plasma theme colours (warning at 80%, negative at 95%) and keep keyboard navigation (`Tab`, `Enter`, `Space`) and middle-click refresh working.
- **Shell PATH caveat.** Plasma often launches without Homebrew or user shell paths, so keep the configurable absolute `Command` path setting working cleanly.

## Releases

1. Bump `KPlugin.Version` in `metadata.json`.
2. Push a matching `v<version>` tag. `.github/workflows/release.yml` verifies `metadata.json`, runs `scripts/package.sh`, and publishes the `.plasmoid` to a GitHub Release with generated notes.
