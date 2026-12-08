# NOTICE

This package is a **repack of a third-party plugin**, published so that it can be
installed with the ordinary dsh plugin command.

## Upstream

- Project: `dsh-browser` 鈥?<https://github.com/omdsh-dev/dsh-browser> (also reachable as `Lum1104/dsh-browser`)
- Plugin package: `@yuxianglin/dsh-bridge-browser` (upstream keeps `"private": true`
  and is **not** published to npm; upstream ships it through `scripts/install.ps1`,
  which also builds the browser extension)
- Author: Yuxiang Lin
- License: MIT (see `LICENSE`, kept verbatim)

This repack tracks upstream `main` (upstream 0.1.7, commit 305efcb) plus the local
changes listed below. The `lib/` and `extension/` directories are built from that
source.

## What this repack changes

1. **Package identity.** Published under the `@shallbay` scope as
   `@shallbay/dsh-bridge-browser`, with `"private"` removed, so `dsh plugin add` can
   resolve it from the registry. The plugin's internal identity
   (`export const name = 'bridge-browser'`) is unchanged.
2. **Peer ranges widened** from exact `0.2.2-rc.5` pins to `>=0.2.0-0 <0.3.0`, so the
   plugin is installable across the 0.2.x line instead of one exact build.
3. **Browser extension bundled** under `extension/`, so a single package delivers both
   halves (the WebSocket bridge plugin and the MV3 extension).
4. **Extra discovery ports** 鈥?`19387` (the port DSH Desktop used before the
   discovery beacon existed) is appended to the legacy probe list, so an older host
   that is still running keeps being found.
5. **New page actions** (this repack only, not upstream):
   - `browser_select` 鈥?select an option in a native `<select>` by value, visible
     label, or option index; also lists the options when called without one.
   - `browser_drag` 鈥?press, interpolated moves, release as paired pointer/mouse
     events, from one element to another element or to viewport coordinates.
   - `browser_scroll` 鈥?scrolls the nearest scrollable container when the page itself
     cannot move, accepts an explicit element target, and dispatches a wheel event
     when DOM scrolling does nothing (virtual lists, lazy loading).
6. **Chrome minimum lowered from 125 to 124** in the extension manifest: upstream
   declares 125 without a code path that requires it (the newest extension API this
   build touches is `chrome.sidePanel`, Chrome 114), and the previous 0.1.4 build ran
   on Chrome 116. Raise it back once a feature actually needs 125.
7. **Extension version aligned to the package version** (1.1.0 instead of upstream's
   0.1.7), so the plugin and its bundled MV3 extension report the same version.
9. **UI entry points repointed to this project**: the panel's GitHub link, its update check (now the repository's `package.json` version), the update command and the uninstall command all target this project and npm instead of upstream.
8. Build and test scripts, `devDependencies` and tsbuildinfo are not part of the
   tarball's runtime surface.

## What this repack does NOT change

Upstream runtime behaviour other than the additions above. Tool schemas, approvals,
snapshot format and the bridge protocol come from upstream.

## Maintenance

Upstream owns the code. Re-running the upstream installer would rebuild the plugin
and extension without these changes, so this repack must be regenerated from
upstream `main` after such an update.
