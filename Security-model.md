The short version of
[`SECURITY.md`](https://github.com/steitec/vaultwarden-for-android/blob/main/SECURITY.md),
which has the full threat model.

**No third-party security audit has been done.** What exists instead is in the
repository and can be checked: unit tests over the cryptography, key hierarchy,
session and URL matching; an integration suite against a pinned Vaultwarden
container instead of mocks; and a recorded manual run on a real device
([`docs/VERIFICATION-2026-08-25.md`](https://github.com/steitec/vaultwarden-for-android/blob/main/docs/VERIFICATION-2026-08-25.md)).

## What it is built to protect

- **Decryption only in the background page.** The panel receives an entry's id,
  name, username, and whether it has a TOTP secret. There is no password field on
  what crosses that boundary.
- **A password reaches a page only on a tap**, in a message addressed to one tab.
- **No filling into third-party frames.** The fill script does not run in
  iframes, and a test asserts that.
- **A locked vault is inert.** No key survives a lock; even the refresh token is
  stored encrypted under the user key.
- **The idle lock is a deadline, not a timer.** The expiry time is stored and
  checked on every access, so a phone woken after eight hours wakes up locked.
- **PIN guessing is limited.** Five wrong PINs discard the PIN-wrapped key. Each
  attempt is counted and saved *before* it is tried.
- **Only your server.** Three network calls exist in the whole source, all to the
  address you entered. No analytics, no telemetry, no remote code.

## What it does not protect against

- **A compromised phone.** Whatever can read another process's memory can read
  an unlocked vault.
- **An offline attack on a copy of the phone's storage.** The PIN counter only
  limits guessing on the device. Your master password is what protects a copy.
- **A malicious server.** It cannot read the vault, but it chooses the key
  derivation settings and could withhold or replay data. The add-on trusts the
  server you point it at to be yours.
- **Someone holding your unlocked phone.** The idle lock and PIN are the limit;
  without a PIN, both are gone.
- **Firefox itself or another add-on** with access to all sites.
- **Subdomains you do not control.** An entry for `example.com` is offered on
  every subdomain of it. The Public Suffix List used for that is a snapshot from
  2026-08-07.

## What is stored on the phone

`browser.storage.local` holds one record: server address and email, the
server's own encrypted keys, the refresh token (encrypted), the PIN-wrapped user
key (absent in the mode without PIN), and the last sync exactly as the server
sent it — still encrypted. Next to that a few non-secret values: a device id,
the server's key derivation settings, the wrong-PIN counter, the time of the
last sync and three settings.

Nothing is stored in plaintext that the server did not already send in
plaintext.

## Permissions

The add-on asks for access to `https://*/*` plus `http://localhost` and
`http://127.0.0.1`, because the badge has to appear on login pages before you
tell it anything. `<all_urls>` is deliberately not requested.

Plain `http://` pages other than those two get no badge and are never filled,
not even from the panel: on an unencrypted page anyone on the network can read
what is typed in, or serve a fake page under the same name. That includes
routers at home such as `http://fritz.box`; open them over https instead.

## Reporting a vulnerability

Use **Security → Report a vulnerability** on the repository. Please do not open
a public issue for anything that would let someone read a vault.
