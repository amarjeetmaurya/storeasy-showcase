<div align="center">

<h1>
  <img src="./assets/logo.png" alt="Storeasy Logo" width="56" align="absmiddle" />
  Storeasy
</h1>

**Zero-Knowledge, End-to-End Encrypted Cloud Storage**

> **Private Repository** — Source code is kept private. Live demo and architecture walkthrough available on request.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

[Overview](#overview) • [Screenshots](#screenshots) • [Architecture](#zero-knowledge-architecture) • [Features](#key-features) • [Tech Stack](#tech-stack) • [Roadmap](#roadmap)

</div>

---

## Overview

**Storeasy** is a privacy-first, zero-knowledge cloud storage platform built so that **only you** can read your files. All encryption and key derivation happen **client-side in the browser** using the Web Crypto API before any file leaves your device—meaning the server never sees your plaintext files, master password, or decryption keys.

---

## Screenshots

> Click any section below to expand/collapse screenshots. Click any image to view full-size.

<details open>
<summary><strong>1. Landing Page & Encrypted Drive</strong></summary>
<br />

<div align="center">
  <table>
    <tr>
      <td align="center">
        <img src="./assets/landing.png" alt="Storeasy Landing Page" width="440" />
        <br /><sub><b>Landing Page</b></sub>
      </td>
      <td align="center">
        <img src="./assets/dashboard.png" alt="Encrypted Drive Dashboard" width="440" />
        <br /><sub><b>Drive Dashboard (Grid View)</b></sub>
      </td>
    </tr>
  </table>
</div>

</details>

<details>
<summary><strong>2. Authentication & Zero-Knowledge Vault</strong></summary>
<br />

<div align="center">
  <img src="./assets/auth-page.png" alt="Sign In / Sign Up" width="560" />
  <br /><sub><b>Sign In / Sign Up (Google, GitHub & Email)</b></sub>
  <br /><br />
  <table>
    <tr>
      <td align="center">
        <img src="./assets/vault-unlock.png" alt="Master Password Vault Unlock" width="440" />
        <br /><sub><b>Master Password Vault Unlock</b></sub>
      </td>
      <td align="center">
        <img src="./assets/recovery-phrase.png" alt="12-Word Recovery Phrase" width="440" />
        <br /><sub><b>12-Word BIP-39 Recovery</b></sub>
      </td>
    </tr>
  </table>
</div>

</details>

<details>
<summary><strong>3. Account Settings, Passkey & Active Devices</strong></summary>
<br />

<div align="center">
  <table>
    <tr>
      <td align="center">
        <img src="./assets/security-devices.png" alt="Security, Passkey Unlock & Active Devices" width="440" />
        <br /><sub><b>Passkey Unlock, 2FA & Active Devices</b></sub>
      </td>
      <td align="center">
        <img src="./assets/account-settings.png" alt="Account Settings & Profile" width="440" />
        <br /><sub><b>Account Settings & Profile</b></sub>
      </td>
    </tr>
  </table>
</div>

</details>

<details>
<summary><strong>4. Subscription Plans & Billing</strong></summary>
<br />

<div align="center">
  <img src="./assets/billing-plans.png" alt="Subscription Plans & Billing" width="760" />
  <br /><sub><b>Plans & Billing (Razorpay Integration)</b></sub>
</div>

</details>

---

## Zero-Knowledge Architecture

Storeasy is designed so that **all encryption, decryption, and key derivation happen inside the browser** using the Web Crypto API. The backend acts strictly as an untrusted storage and session coordinator.

### High-Level System Architecture

```mermaid
flowchart LR
    subgraph Client["Browser (Trusted)"]
        UI["React + Vite + Tailwind"]
        Crypto["Web Crypto API<br/>(PBKDF2 · AES-KW · AES-256-GCM · HKDF)"]
        IDB["IndexedDB<br/>(WebAuthn PRF Envelope)"]
    end

    subgraph AWS["AWS Infrastructure"]
        CF["CloudFront + S3<br/>(Static Frontend CDN)"]
        Lambda["AWS Lambda<br/>(Node.js + Express + TypeScript)"]
        S3["AWS S3 Bucket<br/>(Encrypted Ciphertext Blobs)"]
    end

    subgraph Data["Data & Sessions"]
        Mongo["MongoDB<br/>(Users, Folders, File Metadata, Envelopes)"]
        Redis["Redis<br/>(Sessions & RediSearch)"]
    end

    CF --> UI
    UI <--> Crypto
    Crypto <--> IDB
    UI -- "AuthKey + Metadata + Presigned URLs" --> Lambda
    UI -- "Direct Ciphertext Upload / Download" --> S3
    Lambda <--> Mongo
    Lambda <--> Redis
    Lambda -- "Signs URLs / Manage Objects" --> S3
```

### Three-Envelope Vault Model

Every account has a random **256-bit Master Key (KEK)** that is wrapped in up to three independent envelopes:

```mermaid
flowchart TD
    PW["Master Password"] -->|PBKDF2-SHA256<br/>100,000 rounds| PWK["Password Key (AES-KW)"]
    REC["12-Word BIP-39 Phrase"] -->|PBKDF2-SHA256| RECK["Recovery Key (AES-KW)"]
    PASS["Passkey / Biometrics<br/>(WebAuthn PRF)"] -->|HKDF-SHA256| PRFK["Device Wrapping Key<br/>(AES-256-GCM)"]

    PWK --> E1["Envelope 1 (Server)"]
    RECK --> E2["Envelope 2 (Server)"]
    PRFK --> E3["Envelope 3 (IndexedDB)"]

    E1 --> KEK["Master Key (KEK)<br/>RAM Only"]
    E2 --> KEK
    E3 --> KEK

    KEK -->|AES-KW Unwrap| DEK["Per-File DEK (256-bit)"]
    DEK -->|AES-256-GCM<br/>96-bit IV + 128-bit Tag| FILE["Plaintext File in Browser"]
```

- **Key Derivation & Zero-Knowledge Login**: `PBKDF2-HMAC-SHA256` (100,000 iterations, 16-byte salt) derives 512 bits—the first 256 bits form the password wrapping key, and the second 256 bits derive an irreversible `authKey` (`HMAC-SHA256`) and `keyCheckHash` (`SHA-256`). Your raw Master Password is never sent to the server.
- **Per-File Encryption**: Each file gets its own random 256-bit **DEK** (`AES-256-GCM` with a random 12-byte IV and 16-byte auth tag). The DEK is wrapped with your Master Key (`AES-KW`) before upload.
- **Effortless Password Rotation**: Changing your Master Password only re-wraps **Envelope 1** locally in the browser—existing files on S3 are **never re-encrypted**, and **Envelope 2** (12-word recovery phrase) remains valid.
- **Hardware-Bound Passkey Unlock**: Uses the **WebAuthn `prf` extension** with discoverable passkeys (`residentKey: "required"`) to derive the local wrapping key on-demand via `HKDF-SHA-256`. The PRF secret never touches disk or IndexedDB; providers without PRF support safely fall back to Master Password.

### What the Server Sees vs. Never Sees

| Stored on Browser (Trusted) | Stored on Server / S3 (Untrusted) |
| :--- | :--- |
| Plaintext files & decrypted previews | Encrypted ciphertext blobs (S3) |
| Raw Master Password & 12-word phrase | Wrapped envelopes (`Envelope 1`, `Envelope 2`) & salt |
| WebAuthn PRF secret (RAM only during unlock) | Per-file wrapped DEK, IV & auth tag |
| Unwrapped Master Key (`KEK`) in RAM | Irreversible `authKey` & `keyCheckHash` |

---

## Engineering Highlights

- **Direct-to-S3 Encrypted Transfers**: Uploads and downloads use AWS S3 presigned URLs so encrypted ciphertext flows directly between the browser and S3 without buffering through AWS Lambda.
- **Hardware-Backed Local Unlock**: Upgraded local passkey unlock to the **WebAuthn `prf` extension**, deriving the wrapping key on-demand via `HKDF-SHA-256` without storing the secret in IndexedDB.
- **Zero-Re-Encryption Password Rotation**: Rotating the Master Password only re-wraps **Envelope 1** client-side—stored files and the 12-word recovery envelope remain untouched.

---

## Key Features

- **Encrypted File & Folder Drive**: Hierarchical folders, grid & list views, starred items, trash/restore, and real-time storage quota tracking.
- **Authentication & Access Control**: Email/password, Google & GitHub OAuth, 2FA/OTP verification, and Redis-backed session management.
- **Account & Billing**: Profile management, passkey / biometric security settings, storage breakdown, and subscription plan UI.
- **Admin Dashboard**: User management, status controls, and storage oversight.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, TypeScript, Vite, Tailwind CSS, TanStack Query |
| **Crypto** | Web Crypto API (`AES-256-GCM`, `AES-KW`, `PBKDF2-SHA256`, `HKDF-SHA-256`), WebAuthn PRF |
| **Backend** | Node.js, Express, TypeScript (Serverless on AWS Lambda) |
| **Cloud & Storage** | AWS Lambda, AWS S3 (Presigned URLs), AWS CloudFront |
| **Database & Cache** | MongoDB (Mongoose), Redis (Sessions & RediSearch) |
| **CI/CD & Quality** | GitHub Actions, Vitest, ESLint, TypeScript (`tsc`) |

---

## Project Structure

```text
storeasy/
├── client/                 # React + Vite + TypeScript frontend
│   └── src/
│       ├── apis/
│       ├── components/
│       ├── contexts/
│       ├── guards/
│       ├── pages/
│       └── utils/crypto/   # Web Crypto, envelopes, WebAuthn PRF
└── server/                 # Serverless Express + TypeScript (AWS Lambda)
    └── src/
        ├── config/         # DB, Redis, S3, Razorpay
        ├── controllers/
        ├── middlewares/
        ├── models/
        ├── routes/
        └── services/
```

---

## Roadmap

- [ ] **Google Drive Import** — Import files directly from Google Drive with client-side encryption before storage.
- [ ] **Encrypted File Sharing** — End-to-end encrypted sharing links and permission controls.
- [ ] **Flow Maturity & Polish** — Refine edge cases, UX feedback, and end-to-end reliability across all core flows.
