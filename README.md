# Geely EX5 ADB Research

English | [Русский](README_RU.md)

Independent research into Geely EX5 head-unit architecture, Flyme Auto, ECARX Antora 1000 and factory-authorized Android Debug Bridge (ADB) access. This project is not affiliated with Geely or ECARX.

> **Research status — 2026-12-01:** No verified initial ADB authorization procedure has been established for our reference vehicle. This repository contains research documentation, not an unlocker, firmware package or security bypass guide.

## Reference vehicle

| Item | Observed configuration |
|---|---|
| Vehicle | Geely EX5, Belarus export |
| Platform | Antora 1000 / E245 Plus |
| OS | Android 11 |
| Flyme Auto | 2.3.1 |
| Software | 21.27 / 2127 |
| Engineering menu | Accessible |
| Initial ADB access | Not established |

## Research objectives

Understand the architecture of factory-authorized diagnostic access, distinguish OEM policy from the Android debugging framework and transport, compare regional platform variants, and identify documented service requirements. We prioritize original evidence and clearly label observations, third-party claims and hypotheses.

## Current findings

- Owner observations and diagnostic exports confirm that the ADB management service and an active debugging session are different things.
- The observed debugging state is disabled. The OEM eligibility policy remains unknown.
- Public ECARX documentation associates Antora 1000 with the E04 / SE1000 family. Platform similarities do not establish identical access policies across vehicles.
- Previous static analysis and a survey of 11 public projects did not establish an initial authorization procedure for the reference vehicle.

## Documentation

| Document | Contents |
|---|---|
| [Architecture](ARCHITECTURE.md) | Conceptual access layers and evidence limits |
| [Research status](RESEARCH-STATUS.md) | Completed work and current limitations |
| [Open questions](OPEN-QUESTIONS.md) | Evidence needed for further research |
| [Compatibility](COMPATIBILITY.md) | E245, P145 and regional comparisons |
| [References](REFERENCES.md) | Manufacturer, AOSP and independent research |
| [Contributing](CONTRIBUTING.md) | How to collaborate |
| [Security](SECURITY.md) | Confidentiality and responsible disclosure |

## Collaborate

We welcome Geely EX5, Galaxy E5, EX5 EM-i / EM-R, Belgee X80 and Proton e.MAS 7 owners, developers and ECARX researchers. Relevant official documentation, versioned observations and redacted evidence are especially valuable.

Open an [Issue](https://github.com/lyah903-cloud/Geely-EX5-ADB-Research/issues) in English or Russian. Please do not disclose private vehicle identifiers, credentials, full diagnostic logs or confidential OEM materials. Research is limited to authorized, non-destructive analysis; do not post security bypass instructions.

## About

Owner-led independent research, assisted by OpenAI AI tools. AI-generated findings require verification against primary evidence. This public repository is a curated research summary; private source materials are not redistributed.
