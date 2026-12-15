## Installing

| Symptom | Cause |
|---|---|
| `web-ext sign` fails with 401 | Wrong or expired AMO API keys. Generate new ones; the secret is shown once. |
| AMO rejects the upload: version already exists | That version was signed before, in either channel. Bump `version` in `src/manifest.json`. |
| `npm run package` refuses to run | The working tree has uncommitted changes. Commit or stash first. |
| No **Install add-on from file** in Settings | The five taps on the logo did not register, or Firefox is older than 122. Tap faster; check the version under About Firefox. |
| Firefox refuses to install the signed file | Firefox may be older than 142, the minimum the add-on declares. Update Firefox. |
| Firefox says the file is corrupt | The file is unsigned — probably `web-ext build` output instead of the file from `npm run sign:unlisted`. |
| The file picker does not show the `.xpi` | Open **Downloads** from the picker's side menu instead of "Recent". |
| Installed, but not listed under Extensions | An older Firefox that downloaded the file instead of installing it. Check the version. |

## Signing in

| Symptom | Cause |
|---|---|
| "Enter your server address as a full https:// URL." | The address needs the scheme, e.g. `https://vault.example.net`. |
| "Two-factor sign-in needed" and no code field | The account only offers a method the add-on cannot do, such as a security key. Enable authenticator app or email on the account. |
| Firefox asks for a permission during sign-in | Should never happen; the only prompt is at install time. Please report it as an issue. |

## Using it

| Symptom | Cause |
|---|---|
| No badge on a login page | No visible password field and an unmarked email field (email-first login on a site that does not set `autocomplete="username"`, or an add-on older than 0.4.0), a plain `http://` page other than `localhost` and `127.0.0.1` (e.g. `http://fritz.box`; use `https://fritz.box`), a `http://[::1]` page, or the field sits in an iframe. Open the panel and tap the entry. See [[Known limitations]]. |
| "Refusing to fill on an insecure page" | The page is plain `http://`. Nothing is filled there, on purpose. Open it over https. |
| Badge on a page with no matching entry | The vault is locked; a locked vault shows the badge on every login page. |
| Tapping the badge does nothing | While locked, nothing visible on the tap is normal: unlock within two minutes and the page is filled. With several matching entries, an add-on older than 0.3.4 cannot show the choice; update it, or open the panel from the ⋮ menu and tap the entry. |
| Password filled, login still fails | The username is a dropdown and the entry's username is not exactly one of its options, so it was left alone. Choose it yourself, or make the username match. |
| "The server could not save this change (status 422)." | Vaultwarden 1.37.4 or later with an add-on older than 0.3.2. Update the add-on. |
| In the editor, the password field or the save button is behind the keyboard and cannot be scrolled to | An add-on older than 0.3.3. Update it; until then, close the keyboard with the back gesture and scroll. |
| "This entry could not be decrypted, so there is nothing to fill." | The add-on could not decrypt this one entry with your keys; the rest of the vault is unaffected. Open the entry in the web vault to check it. |
| "Sign in again" instead of the PIN pad | Five wrong PINs discarded the PIN. Enter the master password and choose a new PIN on the same screen. In the mode without PIN this screen is normal after every Firefox start. |
| Without a PIN, the master password is asked for after every screen-off | Android ends Firefox in the background. Set Firefox's battery setting from Restricted to Unrestricted or Optimized. |
| "The add-on is not responding." | The background page did not answer. Close the panel and open it again; restart Firefox if it persists. |

## Seeing the add-on's log

Gecko does not pass an extension's console output to `adb logcat`. Connect the
phone by USB, open `about:debugging` in **desktop** Firefox, choose the phone
under *Setup*, and inspect the background page or the panel from there.
