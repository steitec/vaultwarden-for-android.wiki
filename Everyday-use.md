The add-on's panel opens from Firefox's **⋮ menu**. Firefox for Android has no
extension toolbar.

## First sign-in

The panel asks for:

- **Server address** — the full `https://` URL of your Vaultwarden server.
- **Email** and **Master password** of your account.
- **PIN for unlocking on this device** — six or more characters.

If your account uses two-step login, the next screen asks for a code from your
**authenticator app** or from **email**. Other methods such as security keys are
not supported; the panel says so and the sign-in stops there. Enable the
authenticator-app or email method on your account, or sign in once with a full
Bitwarden client.

Firefox asks for no further permission during sign-in. The only prompt this
add-on ever causes is the one at install time.

## Locking and unlocking

- The vault locks after **15 minutes** without use, and also when the phone was
  asleep longer than that.
- **Lock** in the settings row locks at once.
- Unlock with your PIN. The panel warns how many attempts are left. After
  **five wrong PINs** the PIN is discarded: the panel shows **Sign in again**,
  where you enter the master password and choose a new PIN. The vault copy on
  the device is kept.

### Unlocking without a PIN

Off by default. In the settings, **Unlock without a PIN** → **Turn the PIN off**
changes two things:

- There is no PIN. After every Firefox start, the master password opens the
  vault.
- There is no idle lock. The vault stays open until you tap **Lock** or Firefox
  restarts — anyone holding your unlocked phone can fill your logins.

Nothing extra is written to disk in this mode: the key stays in memory only.
So whenever Android ends Firefox in the background, the next start asks for the
master password. With Firefox's battery setting on **Restricted** (Android
Settings → Apps → Firefox → Battery) that happens within minutes of the screen
going off; set it to **Unrestricted** or **Optimized** if you use this mode.
**Turn the PIN back on** returns to the normal mode with a new PIN. The
reasoning is in [[Security model]].

## Filling a login

When a page has a visible password field, the add-on draws a **badge** at the
right-hand end of that field. What it shows tells you what a tap will do:

| Badge | Means | A tap |
|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/steitec/vaultwarden-for-android/images/badge-fill.png" alt="End of a password field with a lock badge" width="156"> | **Lock**: exactly one entry matches this page | fills username and password at once |
| <img src="https://raw.githubusercontent.com/wiki/steitec/vaultwarden-for-android/images/badge-chooser.png" alt="End of a password field with a lock badge with three dots beside it" width="156"> | **Lock with three dots**: several entries match | opens a list of them under the field |
| <img src="https://raw.githubusercontent.com/wiki/steitec/vaultwarden-for-android/images/badge-unlock.png" alt="End of a password field with a key badge" width="156"> | **Key**: the vault is locked | remembers the request until you unlock |

No badge means the vault is unlocked and no entry matches the page, or the page
has no visible password field (and no marked email field, see below).

- Entries match by **registrable domain**: an entry for `example.com` is offered
  on `login.example.com` too.
- If the vault is locked, the badge appears on every login page (a locked vault
  cannot tell which entries match). Tapping it remembers the request; open the
  panel from the ⋮ menu and unlock — PIN or master password — within two
  minutes, and the fill happens without a second tap. Nothing visible happens
  on the tap itself; Android does not let an add-on open its panel.
- If **several entries** match the page, tapping the badge opens a list of
  them under the password field, with name and username. Tap one and it is
  filled. A tap anywhere else, or on the badge again, closes the list without
  filling. Since 0.3.4; before, the tap did nothing visible.

  <img src="https://raw.githubusercontent.com/wiki/steitec/vaultwarden-for-android/images/entry-list.png" alt="A password field with the list of three matching entries open below it: FRITZ!Box admin, FRITZ!Box guest, Old router" width="388">

- Only your own tap counts. A page's script cannot tap the badge for you
  (since 0.3.4).
- **Logins that ask for the email first** (Google, Microsoft, Amazon, web.de,
  GMX, PayPal and others): the badge already appears in the email field on the
  first screen, and a tap fills the **username only**. Tap "Next" yourself; on
  the password screen the badge fills the password. This works where the site
  marks the field as a sign-in name (`autocomplete="username"` or
  `"webauthn"`), which the big providers do; an unmarked field gets no badge,
  so newsletter and search fields stay clean. Since 0.4.0.
- Without a badge, open the panel and tap the entry there; it fills the current
  tab. Plain `http://` pages (e.g. `http://fritz.box`) are never filled, from
  the badge or the panel; open them over https. Only `http://localhost` and
  `http://127.0.0.1` are exempt.
- A username **dropdown** (e.g. FRITZ!Box with FRITZ!Benutzer, opened as
  `https://fritz.box`) is set when the
  entry's username is exactly one of its options; otherwise it is left alone
  and only the password is filled.
- Entries carrying a TOTP secret are marked `TOTP` in the list. Codes are not
  shown yet.

## Search and sync

The header shows the server, the account, and below them whether the vault is
locked and when it was last synced. The search field filters the list.

The vault syncs by itself when you open the panel (or unlock it) and after the
badge fills a form, at most once a minute. The list you had is shown at once
and updated when the sync is back; while it runs the header says "Syncing…",
and if it fails, "Sync failed". **Sync now** in the settings syncs right away
and shows an error if it cannot. Without a network, the last sync stays
readable. Since 1.1.0.

## Creating, changing and deleting entries

- **+** creates a new login; a new entry needs a name and a password. The
  password generator makes 20-character passwords by default.
- Changing an entry shows an **empty password field** even when it has a
  password, because the panel is never told the old one. Leave it empty to keep
  the stored password; typing one replaces it after a confirmation.
- Notes, custom fields, a TOTP secret and the folder are kept unchanged when you
  edit an entry here.
- **Deleting moves the entry to the trash.** The web vault can restore it; this
  add-on cannot delete permanently.
- Writing needs the server. There is no offline queue, so what you see is always
  what the server confirmed.
- Entries belonging to an organization can be filled, but changing or deleting
  them needs the web vault.

## Signing out

**Sign out** in the settings deletes the vault copy on this device after a
confirmation. The account on the server is not touched.
