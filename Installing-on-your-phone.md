Release Firefox for Android installs an add-on only if it carries **Mozilla's
signature**. Being signed is not the same as being *listed* on
addons.mozilla.org (AMO): an *unlisted* signature makes the add-on installable
for you and visible to nobody else. That is the route described here.

The complete version, with every pitfall found on the first real walk-through
(2026-08-29), is
[`docs/PRIVATE-INSTALL.md`](https://github.com/steitec/vaultwarden-for-android/blob/main/docs/PRIVATE-INSTALL.md).

## The three routes

| Route | Public? | Installs on release Firefox for Android? |
|---|---|---|
| **Unlisted** — sign only, keep the file yourself | no | **yes**, from a file |
| Listed, visible | yes | yes, from AMO |
| Listed, then set to "invisible" | no | **no** — invisible also removes the download |

Use the first one.

## What you need

- An AMO account with **two-factor authentication** turned on. AMO enforces it
  for developers; without it you never reach the API key page.
- Node.js 22.23.4 and the repository checked out (see [[Building from source]]).
- `adb`, if you want to push the file over USB. Any other way of getting a file
  onto the phone works too.
- Release Firefox for Android (`org.mozilla.firefox`) **142 or newer**. Installing
  from a file works from 122 on, but the add-on itself requires 142.

## Steps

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
   if needed. Never change the add-on ID `vaultwarden-android@steitec.net`, it is
   what ties updates to the installed add-on.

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

The add-on does not update itself. Bump the version, repeat steps 3–6 and
install over the old one: same ID, so the account, PIN and cached vault are
kept. Downgrades are refused.

An `update_url` for automatic updates is possible, but an add-on carrying one
can never be submitted to the listed channel, so it is not used here.
