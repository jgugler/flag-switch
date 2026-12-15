# Store submission notes

Everything the Chrome Web Store asks for, ready to paste, and the unlisted Firefox
Add-ons (AMO) signing flow.
One zip serves both stores. The package itself is
built with the zip command in the README ("Publish" section).

## Listing

- **Name:** Flag Switch
- **Summary** (from the manifest, 86/132 chars): Set test cookies on the current site
  and switch their values from a segmented control.
- **Category:** Developer Tools
- **Language:** English

**Description:**

> Flag Switch is for teams that test feature variants on stage environments with
> a/b test cookies.
>
> A developer registers a flag once: the cookie name and the values it accepts.
> From then on, switching is one click on a segmented Off/value control — no
> DevTools, no typing cookie values by hand, no wrong values.
>
> - Green means live: a LED dot, a card outline and a toolbar badge show at a
>   glance whether an override is active on the site in front of you.
> - The badge counts the overrides live on the current site.
> - "All off" removes every override on the site in one click.
> - Flags can be scoped to a host or a whole domain, exported as JSON and
>   imported by teammates.
> - The page reloads automatically after a change (can be turned off).
>
> Flag Switch talks only to Chrome's cookie and storage APIs. Nothing leaves
> your browser: no tracking, no analytics, no network requests.

**Screenshots** (1280×800 PNG, accepted by both stores, upload in this order):

1. `store/screenshots/1-switch.png` — the popup with two live flags, the live bar
   and the toolbar badge
2. `store/screenshots/2-all-sites.png` — the All tab grouped by domain
3. `store/screenshots/3-add-flag.png` — the add form with a pasted URL cleaned up

They show the real popup (curated, company-neutral data on `example.com` hosts),
rendered by `preview/shots.html?shot=N` through headless Chrome; the command is in
CLAUDE.md under Testing.

## Single purpose

> Flag Switch sets, switches and removes developer-defined test cookies (feature
> flags) on the website in the active tab, and shows whether such an override is
> currently active.

## Permission justifications

- **cookies** — the core function: reading, setting and removing the a/b test
  cookies the user has registered as flags. Cookies are only ever read or written
  by name, for flags the user created.
- **storage** — stores the user's flag list (cookie name, accepted values,
  optional domain) in `chrome.storage.sync` so it follows their Chrome profile.
- **Host permissions (http/https)** — the user chooses which site to set a test
  cookie on simply by having it open; stage environments live on arbitrary
  customer-specific domains, so the extension cannot enumerate them in advance.
  Host access is used exclusively for the cookies API and to read the active
  tab's URL to scope the flag list and the badge. No page content is read,
  no scripts are injected.
- **Remote code:** none. All code ships in the package; the extension makes no
  network requests of any kind (the font is bundled).

## Privacy / data usage declaration

- Collects **no** user data: no personally identifiable information, no
  health/financial/authentication/communication data, no location, no web
  history, no user activity, no website content.
- Nothing is transmitted anywhere; there is no server. All state lives in
  `chrome.storage.sync` under the user's own Chrome profile.
- Privacy policy URL: https://github.com/jgugler/flag-switch#privacy

## Pre-flight checklist

- [x] Manifest V3, no remote code, no inline scripts
- [x] Permissions minimal: `cookies`, `storage` + host permissions (no `tabs`)
- [x] One manifest for both browsers: `service_worker` for Chrome, `scripts` for
      Firefox (ignored by Chrome 121+, hence `minimum_chrome_version: 121`)
- [x] 16/48/128 px icons in the package, 128 required by the store
- [x] Bundled font ships with its OFL license (`fonts/LICENSE.txt`)
- [x] No console output, no eval, no innerHTML with dynamic content
- [ ] Test the zip via chrome://extensions → "Load unpacked" on the unzipped folder
      once more after packing
- [x] Screenshots taken (1280×800, `store/screenshots/`)
- [ ] Listing text pasted, justifications pasted
- [ ] Developer account has 2FA and the one-time $5 registration fee paid

## Firefox Add-ons (AMO), unlisted

Firefox is distributed unlisted: no public AMO page, no listing review. Submit at
https://addons.mozilla.org/developers/ → "Submit a New Add-on" → "On your own". The
same zip as for Chrome. AMO signs it automatically; the signed `.xpi` goes on the
GitHub release and `updates.json` tells installed copies about it (README, Publish).

- **Updates:** `gecko.update_url` points at `updates.json` on the main branch. It is
  baked into every signed version, so never remove it or move the file.

- **Add-on ID:** `flag-switch@jgugler.github.io` (in the manifest). Permanent once
  the first version is signed; every later upload must keep it.
- **Minimum version:** Firefox 140 on desktop, 142 on Android (`gecko_android`), the
  first releases that understand the data-consent key below.
- **Data collection:** declared in the manifest as
  `data_collection_permissions: { required: ["none"] }`, so Firefox shows "collects no
  data" at install. AMO requires this key for new add-ons.
- **Source code:** not requested — nothing is minified, transpiled or bundled; the
  zip is the source.
- **License:** MIT (see `LICENSE`). Unlisted submissions ask for no category,
  description or screenshots.
- **Firefox for Android:** leave it unticked; the popup is untested there.
- **Notes for reviewers** (optional for unlisted; paste if asked):

  > Flag Switch sets, switches and removes developer-defined test cookies on the
  > site in the active tab. Host permissions are used only for the cookies API and
  > to read the active tab's URL; no content scripts, no remote code, no network
  > requests. Container tabs and private windows are supported by passing the tab's
  > cookieStoreId. Import opens the popup page in a tab (popup.html?import) because
  > Firefox closes action popups when a file picker opens.

### AMO checklist

- [x] `npx web-ext lint` on the package: 0 errors. The one expected warning,
      BACKGROUND_SERVICE_WORKER_IGNORED, is the Chrome half of the shared manifest
- [ ] Re-lint with `--self-hosted` after adding `update_url`
- [ ] Tested via about:debugging → "Load Temporary Add-on", including a container
      tab and the Import flow
- [ ] Firefox account with 2FA (required for AMO submissions)
- [ ] Signed `.xpi` renamed to `flag-switch-1.0.0.xpi` and attached to release v1.0.0
