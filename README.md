# TM2213 Mobile Programming — Student e-Portfolio (VerdentEye)

Responsive single-page student e-Portfolio showcasing coursework progression across **Labs 1–5** and **VerdentEye Projects 1 & 2**, aligned with **UN SDG 15: Life on Land**.

## Student Profile

| Field | Details |
| :--- | :--- |
| **Name** | SOXSAI A/L SANG |
| **Matric No.** | A211067 |
| **Programme** | COMPUTER SCIENCE - NT |
| **Course** | TM2213 Mobile Programming |
| **Instructor** | MOHAMAD NORIZAL BIN ABDULLAH |
| **SDG Theme** | SDG 15 — Life on Land |
| **Application Series** | VerdentEye (5-Screen Prototype → 9-Screen Connected App) |

---

## Coursework & Demo Links

### Lab Submissions (1–5)

| Lab | Topic | Key Focus | Video Demo |
| :--- | :--- | :--- | :--- |
| **Lab 1** | UI | Jetpack Compose layouts, rows, columns, typography, spacing, and image components | [Watch Demo](https://www.youtube.com/watch?v=pCHCKaKYtN4) |
| **Lab 2** | Interaction | Reactive state updates, input handling, and button-driven recomposition | [Watch Demo](https://www.youtube.com/watch?v=vrqRzkx43f8) |
| **Lab 3** | Material Design | Material 3 colour schemes, typography scales, cards, and elevation | [Watch Demo](https://www.youtube.com/watch?v=rA0Si61miGs) |
| **Lab 4** | Navigation | Navigation Compose routes, back-stack handling, and shared ViewModel state (`Report Sighting` → `Sighting Confirmation`) | [Watch Demo](https://www.youtube.com/watch?v=guZfOys5F9E) |
| **Lab 5** | Room | Local SQLite persistence (`verdenteye_database`), entities, DAOs, and Kotlin Coroutines across 5 screens | [Watch Demo](https://www.youtube.com/watch?v=Z2sOye9CRk0) |

### Projects — VerdentEye

| Project | Summary | Screens | Repository | Video Demo |
| :--- | :--- | :--- | :--- | :--- |
| **Project 1** | Species Sighting Logger & Risk Estimator (Lab 4 + working features; `minSdk 33`, `compileSdk 37`) | 5 — Home, Add Sighting, Risk Calculator, Detail, Summary List | [GitHub](https://github.com/soxsai/a211067_soxsai_drnorizal_project1) | [Watch VSR](https://www.youtube.com/watch?v=ItS1xTPksq0) |
| **Project 2** | Connected Conservation Field Logger with offline Room DB (`verdenteye.db`), Retrofit + iNaturalist REST API v1 (`/v1/observations`), CameraX, GPS (`FusedLocationProviderClient`), and Firebase Firestore (`community_sightings`) | 9 — Home, Add Sighting, Detail, Summary List, Explorer, CameraX, GPS, Community, Cloud Detail | [GitHub](https://github.com/soxsai/a211067_soxsai_drnorizal_project2) | [Watch VSR](https://www.youtube.com/watch?v=1_7Rkj5p1po) |

> **Project 2 Firebase Note:** Cloud sync requires adding your own `google-services.json` from Firebase Console inside `app/` and enabling Cloud Firestore for package `com.example.a211067_soxsai_drnorizal_project1`.

---

## Learning Journey

`Lab 1 (Compose UI)` → `Lab 2 (State & Input)` → `Lab 3 (Material 3)` → `Lab 4 (Navigation)` → **`Project 1 (5-Screen App)`** → `Lab 5 (Room DB)` → **`Project 2 (Full Stack)`**

---

## e-Portfolio Features (`index.html`)

- Single self-contained HTML file with inline CSS and JavaScript (no build step or external framework required).
- Sticky responsive header with mobile navigation toggle and active section highlighting via `IntersectionObserver`.
- Embedded YouTube demo videos for Labs 1–5 and VSR videos for Projects 1 & 2.
- Interactive title-only screenshot galleries (24 phone-ratio slots) with automatic dashed placeholder cards if a PNG file is missing.
- Shared lightbox preview modal supporting click-to-enlarge, project screen-chip shortcuts, Prev/Next buttons, and keyboard navigation (`Escape`, `ArrowLeft`, `ArrowRight`).
- Sections always render visible (`opacity: 1`) even if JavaScript is blocked.

---

## Repository Structure & Screenshot Checklist

Place all 24 screenshots inside an `images/` folder beside `index.html` using these exact filenames:

```text
.
├── index.html
├── README.md
└── images/
    ├── lab1-01-ui.png
    ├── lab2-01-interaction.png
