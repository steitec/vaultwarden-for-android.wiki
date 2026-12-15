These are true of the current build. They are written down because finding them
yourself is worse than being told. The full write-ups are in
[`docs/DEVELOPMENT.md`](https://github.com/steitec/vaultwarden-for-android/blob/main/docs/DEVELOPMENT.md)
and [`docs/BACKLOG.md`](https://github.com/steitec/vaultwarden-for-android/blob/main/docs/BACKLOG.md).

## Filling

| Situation | What happens | Workaround |
|---|---|---|
| Login asks for the email first, and the site does not mark the email field (`autocomplete="username"` or `"webauthn"`) | No badge on the first screen. Google, Microsoft, Amazon, web.de, GMX and PayPal do mark it and get the badge since 0.4.0 | Open the panel and tap the entry |
| Page on plain `http://`, e.g. a FRITZ!Box at `http://fritz.box` (only `http://localhost` and `http://127.0.0.1` are exempt) | No badge, and filling from the panel is refused with "Refusing to fill on an insecure page". On purpose: anyone on the network could read or fake an http page | Open the page over https, e.g. `https://fritz.box` (accept the self-signed certificate once) |
| Username is a dropdown (`<select>`), e.g. FRITZ!Box with FRITZ!Benutzer (over https) | Set only when the entry's username is exactly one of its options; not yet tried against a real FRITZ!Box | Make the username match, or pick the user yourself |
| Page on `http://[::1]` | No badge; a limitation of Manifest V2 match patterns | Open the panel and tap the entry |
| Entry with a TOTP secret | Marked `TOTP`, but no code is shown | Use your authenticator app |

## Editing

- Entries belonging to an organization can be read and filled, not changed or
  deleted. Use the web vault.
- Deleting moves an entry to the trash; it cannot be deleted permanently here.
- Writing needs the server; there is no offline queue.

## Not implemented

Save-password prompts, Sends, attachments, card and identity items, passkeys,
more than one account, push sync.

## Verified on a phone

Every manual check — install, PIN and PIN-less unlock, the editor, idle lock,
React and decoy forms, offline use, the wrong-PIN counter and sign-out — passed
on release Firefox 160 with the signed 0.3.2 on 2026-11-22. The entry list for
several matches and the check that only your own tap counts passed on Firefox
161 with the signed 0.3.4 on 2026-11-23, and the email-first screens (Google,
Microsoft, Amazon, web.de, GMX, PayPal) with the signed 0.4.0 on 2026-11-27.
The one item not run is the username
dropdown against a real FRITZ!Box.

