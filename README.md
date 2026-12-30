<div align="center">

**English** &nbsp;·&nbsp; [**کوردی (سۆرانی)**](README.ckb.md) &nbsp;·&nbsp; [**العربية**](README.ar.md)

<br />

<img src="assets/hero-en.png" alt="EPU Bologna — Native Android Companion for Erbil Polytechnic University Students" width="100%" />

<br /><br />

[**Download `v1.3.3` APK**](https://github.com/ProCraftKRD/EPU-Bologna-app/releases/latest) &nbsp;·&nbsp; Android 8.0+ &nbsp;·&nbsp; EN / CKB / AR &nbsp;·&nbsp; Direct HTTPS (Zero Ads)

<br />

[Problem & Context](#problem--domain-context) &nbsp;·&nbsp; [Capabilities](#core-capabilities) &nbsp;·&nbsp; [Engineering Highlights](#architecture--engineering-highlights) &nbsp;·&nbsp; [What's New](#whats-new-in-v133) &nbsp;·&nbsp; [Verification](#release-verification)

</div>

---

> [!NOTE]
> **Institutional Source Policy:** This application is built for **Erbil Polytechnic University (EPU)** students, so its full Kotlin source repository is kept private for institutional deployment and security. Compiled signed releases and documentation are hosted here. **For technical hiring managers or internship reviewers:** a live on-device demo and private architecture/code walkthrough are available upon request. For an inspectable public Kotlin codebase, see **[Zhmyrar](https://github.com/ProCraftKRD/Zhmyrar)**.

## Problem & Domain Context

Erbil Polytechnic University (EPU) students rely on the web-based Bologna Process portal (`@epu.edu.iq` / `bologna.epu.edu.iq`) and EPU Moodle to check ECTS module scores, semester progress, exam registrations, and strict per-module absence limits. On mobile browsers, checking updates repeatedly, switching between Kurdish Sorani / Arabic / English, and tracking absence thresholds creates daily friction.

**EPU Bologna** solves this as a native Android client connecting directly over HTTPS to the student's own portal session—with zero third-party ad networks, no intermediary credential servers, and full trilingual RTL/LTR support.

---

## Core Capabilities

<div align="center">
<img src="assets/features-en.png" alt="Cross-Language Grade Diffs, 8-Hour Absence Guard, Material You & Live Charts" width="100%" />
</div>

<br />

- **Cross-Language Grade Diff Engine:** Background monitoring (**15 min – 3 hr**) tracks numeric score and absence deltas rather than translated labels—preventing false notifications when switching between Kurdish Sorani, Arabic, and English.
- **3-View Grades & One-Tap Privacy Mask:** Switch cleanly between **Cards**, **Grid**, and full **Table** breakdowns, mask all visible marks (`••••`) in public with a single tap, and jump straight from an alert to the affected module or absence record.
- **8-Hour Absence Guard & Official Results:** Tracks per-module absence hours with live percentage bars and warning thresholds, calculates per-semester and total score averages (with an **Exclude F** toggle), and exports the official **Final Results** sheet directly to Print or PDF.
- **Interactive Exam Registration:** Native **Register**, **Freeze Mark**, **Drop**, **Withdraw**, and **Undo Drop** flows across Cards, Grid, and Table views with safety confirmation dialogs.
- **Integrated EPU Moodle:** Access courses, assignments (with file upload), quizzes, forums, grades, deadlines, calendar, messages (timestamps, copy/delete, block/unblock), private files, badges, and course catalog from the Home header or Portal ↔ Moodle tab.
- **Multi-Account & Temporary Login Token:** Switch between saved portal accounts with isolated per-account Moodle sessions and profiles, or share a revocable Temporary Login Token guarded by biometric/PIN authentication.
- **Material You Expressive + 7 Palettes:** Dynamic system theming alongside **EPU Navy**, **AMOLED Black**, **Yin & Yang**, **Emerald**, **Amethyst**, and **Sunset**, engineered with full RTL/Bidi precision.
- **Predictive Back & Floating Updater:** Live gesture destination previews across tabs and screens with synchronized headers, plus a non-blocking floating updater rendering formatted Markdown changelogs.

---

## Architecture & Engineering Highlights

| Area | Verified Implementation Approach |
| :--- | :--- |
| **Platform & Transport** | Native Android (Android 8.0+); direct HTTPS communication with `bologna.epu.edu.iq` using active `@epu.edu.iq` accounts — no ads or third-party data relays. |
| **Change Detection** | Numeric-delta diffing for grades and absence hours decoupled from localized UI strings, eliminating false-positive alerts across language switches. |
| **Session & Security Model** | Biometric / PIN app lock, screen-capture privacy, biometric-gated Temporary Login Tokens, and instant session + token revocation on sign-out. |
| **Background Reliability** | Configurable monitoring intervals (15 min – 3 hr) with OEM battery/autostart diagnostics and deep links for Xiaomi/HyperOS, Samsung, OPPO, Vivo, and Huawei. |
| **Localization & Accessibility** | Native English, Kurdish Sorani, and Arabic with full RTL/Bidi mirroring, portal language sync, and 7 Material You color palettes. |
| **Release Integrity** | Signed release APKs published with SHA-256 file and signing-certificate checksums for independent verification. |

---

## What's New in `v1.3.3`

- **Temporary Login Token:** Share temporary access to your account with someone you trust without ever sharing your email or password. Copy your token from **Settings → Account Session** (protected by fingerprint, face, or device PIN), and sign in with it directly from the **Login** screen.
- **Instant Revocation on Sign-Out:** Signing out of your account immediately revokes the active session and any Temporary Login Token shared from it, automatically logging out any other device using it.

---

## Release Milestones

| Version | Milestone |
| :--- | :--- |
| **`v1.3.3`** | Biometric-gated Temporary Login Token with instant revocation on sign-out |
| **`v1.3.2`** | Multi-account switching with isolated per-account Moodle sessions & profile sync |
| **`v1.3.1`** | Per-semester & total Final Results averages, **Exclude F** toggle, Moodle chat actions, Markdown updater |
| **`v1.3.0`** | Full integrated EPU Moodle client (courses, assignments, quizzes, messages, private files, badges) |
| **`v1.2.0`** | Native exam registration actions (Register, Freeze Mark, Drop, Withdraw, Undo Drop) |
| **`v1.1.0`** | Predictive back navigation & floating in-app updater |
| **`v1.0.0`** | Trilingual RTL/LTR parity, cross-language grade diff engine, 8-hour absence guard, Material You & PDF export |

---

## Release Verification

| Item | Value |
| :--- | :--- |
| **Latest Release** | [**`v1.3.3` Signed APK (3.78 MB)**](https://github.com/ProCraftKRD/EPU-Bologna-app/releases/latest) |
| **APK SHA-256** | `7404E64391D86FC250AAB9441246672416DE012A41566C59DCC77A8848E44FFF` |
| **Signing Certificate SHA-256** | `E1:53:A0:42:D8:74:2D:8F:C4:D9:D7:79:FB:42:AA:80:49:08:67:61:78:AB:81:18:55:CB:51:ED:96:B3:EA:6F` |

---

<div align="center">

Crafted by **Mohammed Sabir ([ProCraftKRD](https://github.com/ProCraftKRD))**

[Portfolio](https://procraftkrd.cc.cd/) &nbsp;·&nbsp; [Releases](https://github.com/ProCraftKRD/EPU-Bologna-app/releases/latest) &nbsp;·&nbsp; [Issues](https://github.com/ProCraftKRD/EPU-Bologna-app/issues) &nbsp;·&nbsp; [Telegram](https://t.me/ProCraftKRD)

</div>
