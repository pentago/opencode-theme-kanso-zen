# aerc Email Client Configuration

Terminal email client configuration for five providers: **Gmail**, **ProtonMail**,
**iCloud**, **Outlook personal**, and **Office 365 (work)**.

Based on the [official aerc wiki](https://man.sr.ht/~rjarry/aerc/).

## Files

| File | Purpose |
|------|---------|
| `accounts.conf` | Per-account IMAP/SMTP credentials and settings |
| `aerc.conf` | Global UI, viewer, composer settings |
| `binds.conf` | Vi-inspired key bindings |
| `oama-config.yaml.example` | OAuth2 helper config template (Microsoft accounts) |

## Installation

```bash
mkdir -p ~/.config/aerc
cp accounts.conf aerc.conf binds.conf ~/.config/aerc/
chmod 600 ~/.config/aerc/accounts.conf   # credentials file must be private
```

---

## Per-provider Prerequisites

### Gmail

1. Google Account → **Security** → **2-Step Verification** → enable
2. Google Account → **Security** → **App Passwords** → create one, label it `aerc`
3. Paste the 16-character password into `accounts.conf` (or use a cred-cmd)

```ini
source   = imaps://you%40gmail.com:APP_PASSWORD@imap.gmail.com
outgoing = smtps://you%40gmail.com:APP_PASSWORD@smtp.gmail.com
```

Gmail SMTP automatically saves sent mail — no `copy-to` needed.

---

### ProtonMail

1. Install [Proton Bridge](https://proton.me/mail/bridge) and sign in
2. **Settings → Advanced settings → Export TLS certificates**
3. Install the cert:
   ```bash
   # Arch/Fedora (p11-kit):
   sudo trust anchor --store ~/.config/protonmail/bridge/cert.pem
   # Ubuntu — follow: https://ubuntu.com/server/docs/security-trust-store
   # macOS:
   cert install   # (from Bridge CLI)
   ```
4. Copy the **Bridge password** (shown in Bridge UI — not your Proton login)

Bridge listens on localhost with STARTTLS, so plain `imap://` and `smtp://` are correct:

```ini
source   = imap://you%40proton.me:BRIDGE_PASSWORD@127.0.0.1:1143
outgoing = smtp://you%40proton.me:BRIDGE_PASSWORD@127.0.0.1:1025
```

The first aerc launch will be slow while the local cache builds; subsequent starts are fast.

---

### iCloud

1. **appleid.apple.com** → Sign-In and Security → **App-Specific Passwords** → `+`
2. Label it `aerc`, copy the `xxxx-xxxx-xxxx-xxxx` password
3. Confirm **iCloud → Mail** is toggled **ON**

```ini
source        = imaps://you%40icloud.com:APP_PASSWORD@imap.mail.me.com:993
outgoing      = smtp+plain://you%40icloud.com:APP_PASSWORD@smtp.mail.me.com:587
smtp-starttls = yes
```

---

### Outlook Personal (OAuth2)

Microsoft personal accounts require OAuth2 (XOAUTH2). Use [oama](https://github.com/pdobsan/oama):

```bash
# 1. Install oama
# 2. Register an app in Azure (free personal Azure account):
#    portal.azure.com → Microsoft Entra → App registrations → New
#    - Supported types: "Accounts in any org directory … and personal Microsoft"
#    - Platform: Web → Redirect URI: http://localhost/
#    - API permissions: offline_access, email, Mail.Read, Mail.ReadWrite,
#      Mail.Send, IMAP.AccessAsUser.All, SMTP.Send
#    - Create a client secret
# 3. Fill in oama-config.yaml.example → copy to ~/.config/oama/config.yaml
# 4. Enable IMAP in Outlook: Settings → Mail → Sync email → POP and IMAP
oama authorize microsoft you@outlook.com
```

---

### Office 365 / Work (OAuth2 recommended)

Three options depending on what IT allows:

**Option A — Basic auth** (if tenant allows it): embed password directly.
**Option B — OAuth2 via oama** (recommended for Modern Auth tenants):

```bash
# Ask IT for a client_id/secret, or use Thunderbird's public client ID.
# Fill oama-config.yaml.example (microsoft-o365 section).
oama authorize microsoft you@company.com
```

**Option C — IMAP disabled**: use [Davmail](https://davmail.sourceforge.net/) as a
local IMAP/SMTP gateway. Set `O365Manual` login type for browser-based auth.

---

## Secure Password Storage

Avoid storing passwords in plain text. Use any of:

```ini
# pass (https://www.passwordstore.org/)
source-cred-cmd   = pass Email/gmail

# GNOME Keyring via secret-tool
source-cred-cmd   = secret-tool lookup service aerc account gmail

# 1Password CLI
source-cred-cmd   = op read "op://Personal/Gmail aerc/password"

# oama (Microsoft OAuth2)
source-cred-cmd   = oama access you@outlook.com
```

When using a cred-cmd, remove the password from the `source =` / `outgoing =` URLs
and use bare `user@host` URLs instead.
