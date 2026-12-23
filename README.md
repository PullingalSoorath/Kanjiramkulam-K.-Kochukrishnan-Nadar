# Kanjiramkulam K. Kochukrishnan Nadar Charitable Trust
### Archival Web Portal, 14-Volume Bibliography & Thanusree Ayurveda Siddha Marma Centre

![Stack](https://img.shields.io/badge/Stack-Vite%20%7C%20Firebase-1F5A46?style=flat-square)
![Auth](https://img.shields.io/badge/Access-Developer--Gated%20Trustee%20Desk-7A491E?style=flat-square)
![Registry](https://img.shields.io/badge/Reg.-553%2F2007-FAF8F4?style=flat-square&labelColor=181614)
![Locale](https://img.shields.io/badge/Languages-English%20%7C%20Malayalam-2E4A3E?style=flat-square)

> **Stewardship Note:** Built for **PullingalSoorath** to preserve the life, manuscripts, and publications of **Kanjiramkulam K. Kochukrishnan Nadar (1907–1993)** alongside the **Thanusree Ayurveda Siddha Marma Research, Training & Treatment Centre** in Mulaninna, Thiruvananthapuram.

---

## Overview & Highlights
- **7-Section Archival Navigation:** Home, Autobiography, Publications, Research Pillars, Trust, Thanusree, and Visit / Contact.
- **Bilingual Experience:** English & Malayalam labels tailored to the *Travancore Heritage & Deep Teak* palette (`#FAF8F4`, `#7A491E`, `#1F5A46`).
- **Publication & Collation Catalog:** Covers the 14-volume corpus, `asset/books` cover scans, and explicit archival verification states (including *Villadichan Pattu* 1945 vs. 1962 notes).
- **Contact & Stewardship Workspace:** Validates and stores inquiries in Cloud Firestore (`trust_inquiries`) with reference IDs and optional `wa.me` handoff.
- **Protected `/trustee` Desk:** Firebase Auth (Email/Password + Google) with developer-approval gating (`pullingalsoorath@gmail.com` & `pullingalsoorath.dev@gmail.com`).

---

## Quick Start Checklist
- [ ] Configure Firebase project credentials via environment variables (never commit secrets).
- [ ] Enable **Email/Password** and **Google** sign-in in Firebase Authentication.
- [ ] Publish `firestore.rules` for `trust_inquiries` and `trustee_users`.
- [ ] Verify zero raw `[NEED TO CONFIRM]` tags on public release views.
- [ ] Run local build & preview before deploying.

```bash
npm install
npm run dev
