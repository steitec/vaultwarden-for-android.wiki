Release Firefox for Android installs an add-on only if it carries **Mozilla's
signature**. Being signed is not the same as being *listed* on
addons.mozilla.org (AMO): an *unlisted* signature makes the add-on installable
for you and visible to nobody else.

## The easy way: addons.mozilla.org

The add-on is
**[listed on addons.mozilla.org](https://addons.mozilla.org/firefox/addon/vaultwarden-for-android/)**
since 2026-12-11. You need release Firefox for Android **142 or newer**.

1. Open the link above **in Firefox for Android** and tap **Add to Firefox**.
2. Confirm the permission prompt (access to all https sites).
3. **⋮ → Extensions** lists *Vaultwarden for Android*. The panel opens from the
   **⋮ menu**; Firefox for Android has no extension toolbar.

Then continue with [[Everyday use]]. Firefox installs new versions by itself.
Mozilla reviews listed add-ons, but that review is not a security audit: read
the [[Security model]] first.

## From a file: download a release

Every [release](https://github.com/steitec/vaultwarden-for-android/releases)
from 0.3.4 on carries the add-on as a file signed by Mozilla, for when you would
rather not install from the store page. From 1.0.1 on it is the same file
addons.mozilla.org serves. You need release Firefox for Android **142 or newer**.

1. **Download** `vaultwarden-for-android-<version>.xpi` from the latest release,
   on the phone. Firefox saves it to *Downloads*; it does not install an add-on
   straight from a web link, which is why the next step exists. Optionally check
   it against the release's `SHA256SUMS` on a computer:
   `sha256sum -c SHA256SUMS`.
2. **Install it.** In Firefox: **⋮ → Settings → About Firefox**, tap the Firefox
   logo **five times**. Back in **Settings → Advanced** there is now **Install
   add-on from file**. Choose the `.xpi` in *Downloads* and confirm the
   permission prompt (access to all https sites).
3. **Check it.** **⋮ → Extensions** lists *Vaultwarden for Android*. The panel
   opens from the **⋮ menu**; Firefox for Android has no extension toolbar.

Then continue with [[Everyday use]].

What you are trusting: the file is the build of the release's tag plus Mozilla's
signature, and nobody outside the project has audited it — read the
[[Security model]] first. To update, install a newer file over the old one, or
install from addons.mozilla.org over it (same add-on ID); your account, PIN and
cached vault are kept. Downgrades are refused.

## Building and signing it yourself

For installing a change of your own, or for trusting only what you built. The
rest of this page is that route.

The complete version, with every pitfall found on the first real walk-through
(2026-08-29), is
[`docs/PRIVATE-INSTALL.md`](https://github.com/steitec/vaultwarden-for-android/blob/main/docs/PRIVATE-INSTALL.md).

### The three routes

| Route | Public? | Installs on release Firefox for Android? |
|---|---|---|
| **Unlisted** — sign only, keep the file yourself | no | **yes**, from a file |
| Listed, visible | yes | yes, from AMO (this is how the maintainer's build is published) |
| Listed, then set to "invisible" | no | **no** — invisible also removes the download |

Use the first one.

### What you need

- An AMO account with **two-factor authentication** turned on. AMO enforces it
  for developers; without it you never reach the API key page.
- Node.js 22.23.4 and the repository checked out (see [[Building from source]]).
- `adb`, if you want to push the file over USB. Any other way of getting a file
  onto the phone works too.
- Release Firefox for Android (`org.mozilla.firefox`) **142 or newer**. Installing
  from a file works from 122 on, but the add-on itself requires 142.

### Steps

1. **API keys.** On <https://addons.mozilla.org/developers/addon/api/key/>
   generate a JWT issuer and secret. The secret is shown once. Put both into the
   environment of the shell you sign from — not into the repository and not into
   `.bashrc`:

   ```bash
   export WEB_EXT_API_KEY='user:12345:67'
   export WEB_EXT_API_SECRET='<64 hex characters>'
   ```

2. **Pick a version you have not signed before.** AMO refuses a version number it
   has already seen, in either channel. Bump `version` in `src/manifest.json`
   if needed.

   **The add-on ID.** `vaultwarden-android@steitec.net` is registered to the
   maintainer's AMO account, and AMO refuses an upload of it from any other
   account. Put an ID of your own into `browser_specific_settings.gecko.id`
   (for example `vaultwarden-android@your-domain.example`) and keep it from then
   on: it is what ties updates to the installed add-on. Your build is then a
   separate add-on from the release file, with its own sign-in and storage.

3. **Build and package** (needs a clean working tree, because the source archive
   is made from `HEAD`):

   ```bash
   npm ci
   npm run package
   ```

   The add-on lint inside it must report 0 errors, 0 warnings, 0 notices.

4. **Sign, unlisted:**

   ```bash
   npm run sign:unlisted
   ```

   After a few minutes the signed file lands in `web-ext-artifacts/`. AMO picks
   the file name; only the `-<version>.xpi` ending is predictable. Keep a copy:
   the folder is not under version control and not backed up.

5. **Copy it to the phone:**

   ```bash
   XPI=$(ls -t web-ext-artifacts/*.xpi | head -1)
   adb push "$XPI" /sdcard/Download/
   ```

   It must be a local file. Firefox for Android does not install an XPI
   straight from a web link.

6. **Install it.** In Firefox: **⋮ → Settings → About Firefox**, tap the Firefox
   logo **five times**. Back in **Settings → Advanced** there is now **Install
   add-on from file**. Choose the `.xpi` in *Downloads* and confirm the
   permission prompt (access to all https sites).

7. **Check it.** **⋮ → Extensions** lists *Vaultwarden for Android*. The panel
   opens from the **⋮ menu**; Firefox for Android has no extension toolbar. A
   wrongly signed file would have been refused as "corrupt" in step 6, so getting
   here is the signature check.

Then continue with [[Everyday use]].

## Updating

Installed from addons.mozilla.org, Firefox updates it by itself. With the
release file, download the new one and install it over the old one, or switch
to the store version by installing it from addons.mozilla.org. Building your own, bump the version,
repeat steps 3–6 and install over the old one. Either way the ID stays the
same, so the account, PIN and cached vault are kept. Downgrades are refused.

An `update_url` for automatic updates is possible, but an add-on carrying one
can never be submitted to the listed channel, so it is not used here.
