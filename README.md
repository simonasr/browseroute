<p align="center">
  <img src="docs/logo.png" width="128" height="128" alt="Browseroute">
</p>

# Browseroute

Route each `http`/`https` link to the browser you choose.

Browseroute is a macOS menu-bar app. It registers as the default web browser,
then opens every link in the matching browser: host suffix, host glob, or
host+path glob. Unmatched links, local files, and other schemes go to the
catch-all you mark as Default — nothing it is handed is dropped.

<p align="center">
  <img width="340" alt="Browseroute popover" src="docs/popover.png">
</p>

## Install

This is a source-only fork of [Danny's Browseroute](https://github.com/TerrifiedBug/browseroute).
You need macOS 14 or later and Apple developer tools with Swift 6.2 or later
(`swift --version`). This fork does not publish a signed download or a Homebrew cask.

`make install` quits Browseroute and replaces `/Applications/Browseroute.app`.
The fork uses the same app ID and routing preferences as upstream; install it
instead of, not alongside, the upstream app. Back up any existing app you want
to keep. If you installed the upstream cask, first run
`brew uninstall --cask browseroute` (without `--zap`, which removes preferences).

```bash
git clone https://github.com/simonasr/browseroute.git
cd browseroute
make install
open /Applications/Browseroute.app
```

The local build is ad-hoc signed and does not auto-update. To update, run
`git pull --ff-only`, then `make install` again.

Click the menu-bar icon (the branch arrow). Add your browsers, then click the
radio button beside one to make it the Default catch-all. Click its name or
chevron to edit its rules. Finally, Settings → Set as Default Browser… and accept
the system dialog.

Use the installed copy in `/Applications` for default-browser registration,
not a temporary copy in `build/`.

Turn on Settings → Launch at Login so routing stays instant. Otherwise macOS
cold-starts the app on every click. The Routing switch in the popover header
pauses matching: every link then opens in the Default catch-all.

## Rules

Browsers and patterns are edited in the popover. Rules are tried top to bottom;
the first match wins. Matching is case-insensitive.

| Pattern | Matches |
|---|---|
| `example.com` | apex and subdomains (`a.example.com`). Not `evil-example.com`. |
| `*.corp.com` | host glob (`a.corp.com`). Not the apex `corp.com`. |
| `github.com/work-org` or `github.com/work-org/*` | host + path. A pattern with `/` gets an implicit trailing `*` if it does not already end in `*`. |

Rules apply to `http` and `https`. If nothing matches — and for local files,
other schemes, and while routing is paused — it uses the Default catch-all. If
none is set, the first browser in the list. If the list is empty, Safari.

Outlook SafeLinks are unwrapped first, so matching uses the inner host.

Opening several links or files at once groups them by destination: each browser
gets its share in one go, in the order the items arrived.

If the chosen browser is missing, or it cannot open what it was handed, a
notification says so and the items open in the Default catch-all instead. If
that one fails too, nothing is opened.

Browseroute is also an Open With option in Finder for html, xhtml, svg, txt,
js, css, xml, png, jpeg, gif, webp, avif, and pdf files; choosing it opens the
file in the Default catch-all.

## Develop

Use Xcode 26 or later for the test suite and install the linters with
`brew install swiftformat swiftlint`.

```bash
make check    # lint + build + test
make run      # build a debug .app and launch it in the menu bar
```

The app is an `LSUIElement` agent, so it has no Dock icon.

## License

MIT © 2026 Danny
