**Vaultwarden for Android** is an unofficial Firefox for Android add-on for a
self-hosted [Vaultwarden](https://github.com/dani-garcia/vaultwarden) vault. It
signs in to your own server, unlocks with a PIN, and fills usernames and
passwords into login pages from a badge in the password field.

> **Unofficial.** Not affiliated with, endorsed by, or connected to the
> Vaultwarden project or to Bitwarden, Inc. It is a third-party client that
> speaks the Bitwarden client API a Vaultwarden server implements.

## Status

- **[Install it from addons.mozilla.org](https://addons.mozilla.org/firefox/addon/vaultwarden-for-android/)**:
  listed since 2026-12-11, version **[1.1.0](https://github.com/steitec/vaultwarden-for-android/releases/tag/v1.1.0)**. Firefox keeps it up to date.
- 1.1.0 (2026-12-15) syncs by itself when the panel opens and after the badge
  fills a form, shows the server and account in the panel header, and has
  buttons that look like buttons. Checked on the phone with Firefox Nightly 164.
- Before that, 1.0.1 had the same code as
  **[0.4.0](https://github.com/steitec/vaultwarden-for-android/releases/tag/v0.4.0)**
  (the badge on the first screen of email-first logins; before that: creating,
  changing and trashing entries; fills a username dropdown; fields stay
  reachable above the on-screen keyboard; a list to choose from when several
  entries match). Every manual check passed on release Firefox 160 with the
  signed 0.3.2 on 2026-11-22, the checks for 0.3.4 on Firefox 161 on
  2026-11-23, and those for 0.4.0 on Firefox 161 on 2026-11-27. Every version is tagged; what changed in each one is in the
  [changelog](https://github.com/steitec/vaultwarden-for-android/blob/main/CHANGELOG.md).
- In daily use by its author since 2026-08-29 on release Firefox for Android,
  from a build signed by Mozilla.
- Each [release](https://github.com/steitec/vaultwarden-for-android/releases)
  also carries the file signed by Mozilla, for installing from a file; or build
  and sign it yourself. [[Installing on your phone]] walks through all three ways.
- Requires Firefox for Android 142 or newer. Tested against Vaultwarden 1.37.4;
  creating or changing entries on 1.37.4 needs 0.3.2 or later.
- No third-party security audit has been done. Mozilla's review for the
  listing is not one.

## Where to start

| If you want to … | read |
|---|---|
| get it onto your phone | [[Installing on your phone]] |
| learn what the panel and the badge do | [[Everyday use]] |
| know what is protected and what is not | [[Security model]] |
| know what it cannot do before you rely on it | [[Known limitations]] |
| find out why something does not work | [[Troubleshooting]] |
| build, test or change the code | [[Building from source]] |
| see what changed in each version | [Changelog](https://github.com/steitec/vaultwarden-for-android/blob/main/CHANGELOG.md) |

The [README](https://github.com/steitec/vaultwarden-for-android#readme) and the
documents in [`docs/`](https://github.com/steitec/vaultwarden-for-android/tree/main/docs)
are the full reference. This wiki is the shorter, task-oriented way in.

## At a glance

- Sign-in with email and master password, including two-step login by
  authenticator app or email code.
- PBKDF2 or Argon2id key derivation, whichever the server asks for.
- PIN unlock (six or more characters), or an opt-in mode without PIN and idle lock.
- Autofill badge in a page's password field, and in the email field of an
  email-first login (username only); entries matched by registrable
  domain.
- Offline: the last sync is kept as ciphertext, so the vault stays readable
  without a network.
- Locks after 15 minutes idle by default, also when the phone was asleep.
- Create, change and trash logins, with a password generator.
- No analytics, no telemetry, no third-party requests. Only your server is
  contacted.

## Screenshots

Taken on a phone (the panel in dark mode, with 1.1.0). Every name, username,
the account email and the server in them are made up.

| | | | |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/wiki/steitec/vaultwarden-for-android/images/screen-login-badge.png" alt="GitHub's login page with a key badge at the end of the password field" width="200"> | <img src="https://raw.githubusercontent.com/wiki/steitec/vaultwarden-for-android/images/screen-vault-list.png" alt="The add-on panel, unlocked: server and account above the status, then the buttons and entries such as Amazon, Bank, Dropbox and eBay, each with a small Edit button" width="200"> | <img src="https://raw.githubusercontent.com/wiki/steitec/vaultwarden-for-android/images/screen-unlock.png" alt="The add-on panel saying the vault is locked, with a PIN field and an Unlock button" width="200"> | <img src="https://raw.githubusercontent.com/wiki/steitec/vaultwarden-for-android/images/screen-editor.png" alt="The editor for a new entry with name, website, username and a generated password" width="200"> |
| A login page: the badge sits in the password field. A key means the vault is locked. | The panel with the vault list | Unlocking with the PIN | A new entry with a generated password |
