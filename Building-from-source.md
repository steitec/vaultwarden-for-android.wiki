Full notes:
[`docs/DEVELOPMENT.md`](https://github.com/steitec/vaultwarden-for-android/blob/main/docs/DEVELOPMENT.md).

## Prerequisites

- Node.js **22.23.4** — the version this is developed and built on.
- Docker, only for the integration suite.

## Build and test

```bash
npm ci                    # exactly the lockfile's dependency tree
npm test                  # typecheck and unit tests; no network, no Docker
npm run build             # writes dist/
npm run lint:ext          # addons-linter against dist/
npm run test:integration  # starts a pinned Vaultwarden container, runs the live suite, removes it
```

The unit suite never touches the network. The integration suite talks only to
the container it starts on localhost and must never be pointed at a real vault.

`dist/` is rebuilt from scratch on every run and holds one self-contained script
per entry point:

```
dist/manifest.json
dist/background.js
dist/popup.js      dist/popup.html   dist/popup.css
dist/autofill.js
dist/icon-48.png   dist/icon-96.png
```

## Source layout

| Folder | Contents |
|---|---|
| `src/api/` | Bitwarden client API: identity (login), sync, ciphers (write) |
| `src/crypto/` | Key derivation (PBKDF2, Argon2id), key hierarchy, encrypted strings |
| `src/session/` | Session state, idle lock, PIN, storage record |
| `src/vault/` | Decryption, encryption for writes, URL and registrable-domain matching |
| `src/background/` | Background page: message handling, login, pending fills |
| `src/content/` | Content script: finds login fields, draws the badge, fills |
| `src/popup/` | The panel: screens, editor, password generator |
| `tests/` | Unit tests per folder, `tests/integration/` against a live container |

## Running on a phone during development

`web-ext run` installs an unsigned build over `adb`, which only **Firefox
Nightly** (`org.mozilla.fenix`) accepts. Release Firefox only takes a signed file
(see [[Installing on your phone]]).

1. Nightly: **Settings → About Firefox**, tap the logo five times, then turn on
   **Remote debugging via USB**.
2. Android settings: **Developer options → USB debugging** on. Both switches are
   needed.
3. Connect by USB, accept the prompt, check with `adb devices`. A device shown as
   `unauthorized` never got the prompt accepted.
4. Run:

   ```bash
   npm run build
   npm run start:android -- --android-device=<serial from adb devices>
   ```

**It does not reload on Android**, although `web-ext` says it will. Stop and
start it again after every change, or the phone silently keeps the old build.

## Contributing

See [`CONTRIBUTING.md`](https://github.com/steitec/vaultwarden-for-android/blob/main/CONTRIBUTING.md).
Security reports go through **Security → Report a vulnerability**, not the
issue tracker.
