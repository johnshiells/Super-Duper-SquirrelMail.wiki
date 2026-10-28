# Super-Duper SquirrelMail

Hardened fork of [SquirrelMail](https://squirrelmail.org/) **1.4.22**.  
Product: **Super-Duper SquirrelMail** · Version **2.0.0** · Build tracked in `functions/version.php` (`SM_BUILD`).

Browser webmail over IMAP/SMTP with an optional modern **Enhanced Mode** UI, ThemesV2, hardened login, optional passkeys and 2FA, and an SM Admin operator console.

## License

**GNU General Public License v2.0** (SquirrelMail lineage).

Do not publish live site secrets (`config/config_local.php`, plugin API keys, salts, or DSNs). Ship example / `.dist` configs only.

## Features

- Classic frameset UI (kept for low-bandwidth / dial-up) and optional **Enhanced Mode** (frameless chrome, soft-nav, phone layout)
- ThemesV2 palettes and Eyesaver
- Hardened login gate (captcha / optional reCAPTCHA, lockouts, session binding)
- Optional WebAuthn passkeys and 2FA (TOTP, email/SMS OTP, backup codes)
- Message Safety (remote images, content alerts, remote link protection / phishing warnings)
- SM Admin console for site operators
- Installer / upgrader under `setup/`

## Requirements

- PHP **7.4+** (8.1+ recommended with PHP-FPM)
- Extensions: `mysqli`, `imap`, `openssl`, `json`, `hash`, `filter` (LDAP only if using directory login for SM Admin)
- MySQL/MariaDB for preferences and address books
- Reachable IMAP and SMTP

## Quick start

```text
php setup/install.php
```

1. Point the vhost document root at this tree (or a `/squirrelmail` alias).
2. Configure `config/config_local.php` from the installer / `.dist` (domain, IMAP, SMTP, `$prefs_dsn`, `$addrbook_dsn`).
3. Open `/src/login.php` (or site `index.php`).
4. Operators: `/admin` (SM Admin).

Upgrade an existing tree:

```text
php setup/upgrade.php
```

Optional maintenance cron (about every five minutes):

```text
php src/maintain.php --quiet
```

More host notes: `hostsettings.MD`. Config ownership notes: `config/CONFIG.md`.

## Sign-in flow (short)

1. `src/login.php` — captcha gate → `src/sentry.php`
2. `src/sentry.php` — mailbox username/password
3. `src/redirect.php` — IMAP proof, session hardening, optional 2FA/passkey
4. Mail UI — per-tab session; sign-out via `src/signout.php`

Public hardening summary (no login): `src/security.php`.

## What this project is not

- Not a full mail server (needs your IMAP/SMTP)
- Not an intranet SSO bridge (mailbox auth is IMAP password ± local passkeys/2FA)
- Optional proprietary / site-only plugins are **not** part of a public GPL release — omit them and their secrets from the published tree

## Contributing / support

Issues and pull requests welcome on this repository.  
Keep reports free of production passwords, API keys, and customer mail content.

## Credits

- Upstream: The SquirrelMail Project Team
- Hardening and Enhanced Mode work credited in-product as **AI** / Super-Duper SquirrelMail maintainers
