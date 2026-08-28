# Keyforge

**A browser-based password toolkit** — generate strong random passwords, memorable passphrases, and PINs; analyze their strength in real time; and encrypt or decrypt sensitive text with a passphrase.

Keyforge is a dependency-free static web application. All generation, analysis, and cryptography run in the user's browser — nothing is transmitted to or stored on any server, regardless of where the app is hosted.

Developed by **Dheeraj** · [dheerajnambr@gmail.com](mailto:dheerajnambr@gmail.com)

---

## Contents

- [Overview](#overview)
- [Features](#features)
- [Security analysis](#security-analysis)
- [Cipher — text encryption](#cipher--text-encryption)
- [Getting started](#getting-started)
- [Deployment](#deployment)
- [Architecture](#architecture)
- [Security model](#security-model)
- [Project structure](#project-structure)
- [Documentation](#documentation)

---

## Overview

Keyforge offers four modes from a single screen:

```mermaid
flowchart LR
    KF(("Keyforge"))
    KF --> R["Random<br/>8–64 characters<br/>configurable character sets"]
    KF --> P["Passphrase<br/>3–10 random words<br/>capitalization · appended number"]
    KF --> N["PIN<br/>4–12 digits<br/>numeric codes"]
    KF --> C["Cipher<br/>encrypt / decrypt any text<br/>passphrase-protected"]

    R --> A["Live security analysis<br/>score · entropy · crack time"]
    P --> A
    N --> A
    C --> A
```

Every change — moving the length slider, flipping a toggle, switching modes — immediately produces a new result and refreshes the analysis panel.

## Features

### Generation

| Mode | Range | Options |
|------|-------|---------|
| **Random** | 8–64 characters | Uppercase, lowercase, digits, special characters, skip look-alikes (`O 0 l 1 I`), no-repeats |
| **Passphrase** | 3–10 words | Capitalize words, append a random number |
| **PIN** | 4–12 digits | — |

All randomness comes from the browser's cryptographically secure generator (`crypto.getRandomValues()`) with rejection sampling, which eliminates modulo bias.

### Usability

- **One-click copy** — click the password itself, the Copy button, or any history entry; a toast confirms the copy
- **Recent history** — the last five results, kept only in the browser's local storage, clearable at any time
- **Keyboard shortcut** — `Space` generates a new password
- **Deep links** — open a mode directly with `?mode=random`, `?mode=phrase`, `?mode=pin`, or `?mode=cipher`
- **Built-in documentation** — an illustrated, step-by-step guide at `help.html`, plus an About dialog with version and author information

## Security analysis

The analysis panel evaluates the current password (or Cipher passphrase) as you type:

- **Score gauge** — an animated 0–100 rating with a verdict: *Weak*, *Fair*, *Strong*, or *Fortress*
- **Entropy** — randomness in bits
- **Time to crack** — estimated at 10¹⁰ guesses per second
- **Composition** — counts of uppercase, lowercase, digit, and symbol characters
- **Checklist** — 12+ characters, 3+ character classes, 60+ bits of entropy, no character runs or sequences

## Cipher — text encryption

The Cipher tab encrypts any text with a passphrase into a single portable string (a `KF1.…` blob) and decrypts it back. The blob is safe to store or share through any channel — it is unreadable without the passphrase.

```mermaid
sequenceDiagram
    actor U as User
    participant App as Keyforge UI
    participant WC as WebCrypto API

    rect rgba(124, 92, 255, 0.08)
        note over U, WC: Encryption
        U ->> App: Plaintext + passphrase
        App ->> App: Generate random salt (16 B) and IV (12 B)
        App ->> WC: Derive key — PBKDF2-SHA-256, 600,000 iterations
        WC -->> App: 256-bit AES key
        App ->> WC: Encrypt — AES-256-GCM
        WC -->> App: Ciphertext + authentication tag
        App -->> U: KF1.&lt;salt&gt;.&lt;iv&gt;.&lt;ciphertext&gt;
    end

    rect rgba(34, 211, 238, 0.08)
        note over U, WC: Decryption
        U ->> App: KF1 blob + passphrase
        App ->> App: Read salt and IV from the blob
        App ->> WC: Re-derive key from passphrase + salt
        App ->> WC: Decrypt and verify authentication tag
        alt Passphrase correct, blob intact
            WC -->> App: Plaintext
            App -->> U: Original text
        else Wrong passphrase or tampered blob
            WC -->> App: Authentication failure
            App -->> U: Explicit error — never incorrect output
        end
    end
```

**Design properties**

- **AES-256-GCM** authenticated encryption — tampering or a wrong passphrase causes an explicit failure, never silently wrong output
- **PBKDF2-SHA-256** key derivation at 600,000 iterations, in line with current OWASP guidance
- A fresh random salt and IV for every encryption, carried inside the blob — encrypting the same text twice yields different blobs
- Versioned envelope (`KF1` prefix) so the format can evolve without breaking existing blobs
- Any copy of Keyforge — hosted or local — can decrypt a blob, given the correct passphrase

> ⚠️ **Passphrase loss is permanent.** The passphrase is the only key. There is no recovery mechanism, reset, or backdoor: if the passphrase is lost, the encrypted data cannot be recovered by anyone.

## Getting started

Keyforge is a static site with no build step and no runtime dependencies.

**Open directly**

```bash
open index.html
```

**Or serve locally** — any static file server, on any port:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

> The Cipher feature uses the WebCrypto API, which browsers enable in secure contexts: `https://`, `localhost`, or a local file. Password generation works everywhere.

## Deployment

Deploy the project folder to any static host — no server-side code, database, or environment configuration is required, and no specific port is assumed.

| Platform | Approach |
|----------|----------|
| **GitHub Pages** | Push the folder to a repository and enable Pages |
| **Netlify / Vercel / Cloudflare Pages** | Point the project at the folder; no build command needed |
| **nginx / Apache / any web server** | Serve the folder as static files over HTTPS |

Example nginx site configuration:

```nginx
server {
    listen 443 ssl;
    server_name keyforge.example.com;
    root /var/www/keyforge;
    index index.html;
}
```

Serve over **HTTPS** in production — it is required for the WebCrypto API and for clipboard access on modern browsers.

## Architecture

```mermaid
flowchart TB
    subgraph Host["Static host — any web server, any port"]
        F["index.html · help.html · img/"]
    end

    subgraph Browser["User's browser (all logic executes here)"]
        UI["UI layer<br/>mode tabs · slider · toggles · dialogs"]
        RNG["CSPRNG<br/>crypto.getRandomValues()<br/>+ rejection sampling"]
        GEN["Generator engine<br/>random · passphrase · PIN"]
        ANA["Analysis engine<br/>entropy · score · crack time · checklist"]
        CIraw["Cipher engine<br/>PBKDF2-SHA-256 → AES-256-GCM"]
        LS[("localStorage<br/>recent history — this device only")]
    end

    F -- "HTML · CSS · JS (static assets only)" --> UI
    UI --> GEN
    UI --> CIraw
    RNG --> GEN
    RNG --> CIraw
    GEN --> ANA
    CIraw --> ANA
    GEN --> LS

    style Host fill:#f5f5f5,stroke:#999,color:#333
```

The host's only role is delivering static assets. After the page loads, no further network communication takes place — passwords, passphrases, plaintext, and encrypted blobs are processed exclusively in the browser.

## Security model

| Property | Implementation |
|----------|----------------|
| Randomness | `crypto.getRandomValues()` (CSPRNG) with rejection sampling — uniform distribution, no modulo bias |
| Encryption | AES-256-GCM (authenticated) via the native WebCrypto API |
| Key derivation | PBKDF2-SHA-256, 600,000 iterations, unique 16-byte salt per encryption |
| Integrity | GCM authentication tag — tampering and wrong passphrases fail explicitly |
| Data in transit | None — no telemetry, no analytics, no API calls |
| Data at rest | Password history only, in the browser's local storage, user-clearable |

## Project structure

```
password_generator/
├── index.html   # the application — markup, styles, and logic
├── help.html    # illustrated help & documentation page
├── img/         # screenshots used by the help page
└── README.md
```

## Documentation

- **In-app guide** — open `help.html` (or the Help button in the header) for an illustrated walkthrough of every feature
- **About dialog** — the About button in the header shows version, author, and privacy information

## Notes

- Fonts (Sora, JetBrains Mono) load from Google Fonts; if unavailable, the app falls back to system fonts and remains fully functional
- If the interface changes, regenerate the help-page screenshots in `img/` so the documentation stays accurate
