# Architecture, Security & IP Protection — NELYS Enterprise R59

## 1. System Topology (Decoupled Local-First Stack)

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                    NELYS ENTERPRISE R59 (CLIENT BUILD)                  │
├─────────────────────────────────────────────────────────────────────────┤
│  Frontend Web Hub (HTML5 / CSS3 / Vanilla JS / Declarative JSON i18n)   │
│         ▲                                                               │
│         │ Local Bridge (Zero External Telemetry)                        │
│         ▼                                                               │
│  Python Core Engine • SQLite + FTS5 Memory • RPA & Media Pipelines      │
│         ▲                                                               │
│         ├──► 100% BYOK Connector (Customer's Own Gemini / API Keys)     │
│         └──► Ed25519 Cryptographic Gate (License + Code Provenance)     │
└─────────────────────────────────────────────────────────────────────────┘
```

## 2. Cryptographic Licensing & Code Provenance (Ed25519)

* **Asymmetric Offline Licensing (`NELYS1-...`):** Every commercial distribution is governed by Ed25519-signed license keys encoding client identity, plan tier (`CREATOR`, `PRO`, `ENTERPRISE_B2B`), maximum seat/machine count, and expiration timestamp. Validation executes locally without exposing customer usage to external servers.
* **Tamper-Evident Code Provenance (`BUILD_PROVENANCE.json` + `.sig`):** Every commercial build includes a deterministic SHA-256 manifest covering 553+ source files signed with the author's private Ed25519 key. Any unauthorized modification invalidates the cryptographic seal in real time inside the Diagnostics panel.
* **Automated Build Sanitizer:** Commercial releases are generated through an automated sanitizer pipeline that strips developer credentials, personal databases, and private issuer keys while verifying zero secret leaks (`leaks: []`).

## 3. Data Sovereignty & Compliance (BYOK • LGPD / GDPR)

* **100% Bring Your Own Key (BYOK):** Enterprises plug in their own AI provider credentials (such as Gemini API keys) directly into isolated local configuration files.
* **Zero Vendor Lock-In & Zero Data Retention:** Conversation history, FTS5 knowledge indexes, and operational logs stay strictly inside the client's local storage boundary.

## 4. Enterprise QA & Due-Diligence Readiness

* **74/74 Automated Tests Passing:** Full coverage across licensing validation, Ed25519 tamper detection, 4-language `i18n` parity (`PT-BR`, `EN-US`, `ES-ES`, `FR-FR`), B2B Tier-1 escalation, and clean-build verification.
* **Bilingual Handover Manuals:** Ships with complete technical handover documentation in Portuguese and English.
