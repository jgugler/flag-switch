# Flag Switch

A small browser extension for Chrome and Firefox for switching test cookies on stage. Paste in a cookie name, list the values it accepts, and flip between them from a segmented control.

![The Flag Switch popup with two live flags: a green dot and outline mark each live override, and the live bar offers All off](store/screenshots/1-switch.png)

<p>
  <img src="store/screenshots/2-all-sites.png" width="49%" alt="The All tab, listing every flag grouped by domain">
  <img src="store/screenshots/3-add-flag.png" width="49%" alt="The add form, where a pasted URL in the Domain field is cleaned up to its host name">
</p>

## Install

Each [GitHub release](https://github.com/jgugler/flag-switch/releases) carries a zip for Chrome and a Mozilla-signed `.xpi` for Firefox.

**Chrome**

1. Unzip the folder somewhere permanent, it stays on disk while the extension is installed.
2. Open `chrome://extensions` and turn on Developer mode.
3. Click "Load unpacked" and pick the `flag-switch` folder.
4. Pin it to the toolbar.

**Firefox** (140 or newer)

1. Download `flag-switch-<version>.xpi` from the latest [release](https://github.com/jgugler/flag-switch/releases) and open it in Firefox (drag it into a window, or File → Open File).
2. Confirm the install prompt.
3. Pin it to the toolbar from the extensions (puzzle) menu.

The `.xpi` is signed by Mozilla, so it stays installed, and Firefox updates it automatically when a new release is published.

For development, load the folder instead: `about:debugging#/runtime/this-firefox`, "Load Temporary Add-on", pick `manifest.json`. A temporary add-on is removed when Firefox restarts.

## Use

1. Open the stage page you want to test.
2. Click the icon, then Add flag.
3. Cookie name: `checkout-ab`. Values: `a, b`. Domain: leave empty.
4. The flag appears with an `Off | a | b` control. Click a value to set the cookie, click Off to delete it.

Off is neutral; when a variant is set the card shows a green dot and outline and the toolbar icon a green count, so you can see at a glance whether an override is live on the page you are looking at.

In Firefox, flags work in container tabs and private windows too: cookies go to the cookie store of the tab you are on. Import continues in a tab, since Firefox closes the popup when a file picker opens.

## Behaviour and defaults

- **Scope.** With Domain empty, the cookie is written for the exact host of the current tab, on path `/`. Fill in Domain, for example `.stage.example.com`, if the app reads the cookie across subdomains.
- **Tabs.** This site lists flags whose domain matches the current tab (domain-less flags always match). All lists every flag regardless of domain, grouped by domain, with domain-less flags grouped under the current host first.
- **Domain accepts a pasted URL.** `https://shop.stage.example.com/checkout?x=1` becomes `shop.stage.example.com` when you leave the field, protocol, port, path and casing are stripped. A leading dot you typed is kept.
- **Lifetime.** 90 days, so it survives a browser restart. Change `COOKIE_DAYS` in `popup.js` if you want session only behaviour.
- **Secure.** Set automatically when the page is https.
- **Badge.** The toolbar icon shows a count of the overrides live on the current tab, so you can tell without opening the popup.
- **Reload on change.** On by default, toggle in the footer.
- **Storage.** Flags live in the browser's synced extension storage, so they follow your Chrome profile or Firefox account (if add-on sync is on).

## Sharing with the team

Export writes a `flag-switch.json` with the flag list. Anyone with the extension can import it, duplicates by name and domain are skipped. Handy if the devs want to hand over a ready made set instead of a list in a chat message.

## Publish

The store package is just the runtime files, none of the docs or dev tooling. The same zip goes to both stores, the manifest carries the settings for both browsers:

```bash
zip -r flag-switch-$(python3 -c "import json;print(json.load(open('manifest.json'))['version'])").zip manifest.json background.js popup.html popup.css popup.js icons fonts LICENSE
```

**Chrome:** upload the zip to the [Chrome Web Store Developer Dashboard](https://chrome.google.com/webstore/devconsole). `STORE.md` carries the listing text and the review answers.

**Firefox** is distributed unlisted: Mozilla signs it, the GitHub release hosts it, and installs update themselves through `updates.json`. For each release:

1. Raise `version` in `manifest.json`, build the zip, and check it with `npx web-ext lint --self-hosted --source-dir <unzipped folder>`.
2. Upload the zip on the [Firefox Add-on Developer Hub](https://addons.mozilla.org/developers/) as "On your own" (unlisted). Signing is automatic, usually within minutes.
3. Download the signed file, rename it to `flag-switch-<version>.xpi`, and attach it to the GitHub release `v<version>`. The release carries only this `.xpi` and the Chrome zip; the zip you uploaded to Mozilla stays local.
4. Add the version to `updates.json`, its `update_link` pointing at that release asset, and push. Installed copies pick it up within a day.

Do step 4 only after the `.xpi` is attached; a listed version whose download is missing makes Firefox's update check fail.

## Privacy

Flag Switch collects no data. It talks only to the browser's cookie and storage APIs on your own machine: cookies are read and written by name, solely for the flags you registered, and your flag list lives in the browser's synced extension storage under your own profile. There is no server, no analytics and no network request of any kind.

## License

MIT, see [LICENSE](LICENSE).
