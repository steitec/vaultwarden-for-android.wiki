These are true of the current build. They are written down because finding them
yourself is worse than being told. The full write-ups are in
[`docs/DEVELOPMENT.md`](https://github.com/steitec/vaultwarden-for-android/blob/main/docs/DEVELOPMENT.md)
and [`docs/BACKLOG.md`](https://github.com/steitec/vaultwarden-for-android/blob/main/docs/BACKLOG.md).

## Filling

| Situation | What happens | Workaround |
|---|---|---|
| Login asks for the email first, password on a later screen (web.de, Google, Microsoft) | No badge on the first screen, since it has no password field; the second screen usually has no username field left to fill | Open the panel and tap the entry |
| Username is a dropdown (`<select>`), e.g. FRITZ!Box with FRITZ!Benutzer | Password is filled, dropdown is not — looks like a partial success | Pick the user in the dropdown yourself |
| Page on `http://[::1]` | No badge; a limitation of Manifest V2 match patterns | Open the panel and tap the entry |
| Entry with a TOTP secret | Marked `TOTP`, but no code is shown | Use your authenticator app |
| Badge tapped while locked, then unlocked with the master password instead of the PIN | The pending fill is lost | Tap the badge again |

## Editing

- Entries belonging to an organization can be read and filled, not changed or
  deleted. Use the web vault.
- Deleting moves an entry to the trash; it cannot be deleted permanently here.
- Writing needs the server; there is no offline queue.

## Not implemented

Save-password prompts, Sends, attachments, card and identity items, passkeys,
more than one account, push sync.

## Not yet verified on a phone

The automated suites cannot reach these; they still need a run on a real
device:

- The full manual checklist on **release** Firefox with the signed build (the
  complete run of 2026-08-26 was on Nightly).
- **Unlocking without a PIN**: still PIN-less after a Firefox restart, and still
  open after a long sleep.
- **The editor**: create on the phone and fill; edit an entry with notes and
  find the notes intact; delete and find the entry in the web vault's trash.
