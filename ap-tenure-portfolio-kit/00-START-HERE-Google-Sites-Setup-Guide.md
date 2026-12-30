# Ming Chin Lin — Assistant Principal Tenure Portfolio (`P.S. 170 · 20K170`)
### Google Sites Setup Guide, Design System & Compliance Kit

Welcome to your personalized **Executive Editorial** Google Sites kit for **Ming Chin Lin’s NYC DOE Assistant Principal Tenure Portfolio** at **P.S. 170 — The Ralph A. Fabrizio School (DBN: `20K170`, District 20, Brooklyn, NY)**, covering the 5-year probationary period **`May 2022 – 2027`**.

Every page, banner, chart, and copy-paste embed widget is aligned verbatim to the official **NYC DOE Assistant Principal Tenure Decision-Making Framework** (3 Pillars, 10 Indicators, target tier: **“Exceeds”** = *most effective level for at least 2 consecutive years*), citywide, District 20, and school-wide priorities, **4 consecutive years of 4/4 “Excellent” NYC DOE School Quality Snapshots (`2022–23 → 2025–26`)**, and the **live 2026 Panorama NYC School Survey**.

---

## 1. What’s Inside This Kit

```text
ap-tenure-portfolio-kit/
├── 00-START-HERE-Google-Sites-Setup-Guide.md   ← You are here
├── design-studio.html                          ← Double-click in Chrome/Edge: live P.S. 170 preview,
│                                                  12 downloadable 1920×480 PNG banners,
│                                                  4 real P.S. 170 1600×840 PNG data charts,
│                                                  and 6 one-click copy embed widgets
├── resume/                                     ← Privacy-safe 2-page Executive AP Resume
│   ├── Ming-Chin-Lin-AP-Executive-Resume.html  ← Print-to-PDF layout (Lin_AP_Executive_Resume_2026.pdf)
│   └── Ming-Chin-Lin-AP-Executive-Resume.md    ← Google-Docs-ready editable copy
├── pages/                                      ← 12 personalized P.S. 170 Google Sites blueprints
│   ├── 01-home.md
│   ├── 02-principal-recommendation.md
│   ├── 03-leadership-philosophy.md
│   ├── 04-executive-resume.md
│   ├── 05-student-learning-data.md
│   ├── 06-mtss-equity-systems.md
│   ├── 07-teacher-coaching-supervision.md
│   ├── 08-curriculum-professional-learning.md
│   ├── 09-school-culture-operations.md
│   ├── 10-family-slt-community.md
│   ├── 11-endorsements-and-voices.md
│   └── 12-professional-growth-and-gallery.md
└── google-sites-embeds/                        ← 6 responsive, zero-scrollbar HTML embed widgets
    ├── 01-home-kpi-strip.html
    ├── 02-domain-navigation-cards.html
    ├── 03-academic-growth-chart.html
    ├── 04-teacher-coaching-chart.html
    ├── 05-endorsement-quote-cards.html
    └── 06-leadership-timeline-resume.html
```

---

## 2. 15-Minute Google Sites Custom Theme Setup

Open [sites.google.com](https://sites.google.com), click **Blank site**, and name it:
`Ming Chin Lin | Assistant Principal Tenure Portfolio — P.S. 170 (20K170)`

Go to **Themes → Custom → Create theme** *(Warm Ivory Paper & Classic Slate — Digital Binder Aesthetic)*:

### A. Brand Colors & WCAG 2.1 AA Contrast
| Setting | Hex Code | Usage |
|---|---|---|
| **Primary Accent (Classic Slate Blue)** | `#2C4A6E` | Thin underline rules, links, active nav underlines, primary chart bars (`8.9:1` on white) |
| **Canvas (Pure White)** | `#FFFFFF` | Primary reading sections, Home binder cover, top bar, footer |
| **Subtle Surface (Warm Linen)** | `#FAF8F4` | Alternating bands, Title-only page headers, table headers, note strips |
| **Body Ink (Deep Charcoal)** | `#202124` | Headings, body copy, active `Home` nav fill (`16.1:1` on white) |
| **Muted Gray (Captions / Eyebrows)** | `#5F6368` | Eyebrow labels, metadata, captions, inactive nav (`5.9:1` on white) |
| **Hairline Border / Divider** | `#E5E2DC` | Thin horizontal rules, table borders, accordions, photo frames |
| **Secondary Chart Series (Stone / Sand)** | `#9C968E` / `#DDD8CE` | District 20 and NYC comparison bars |

### B. Alternating Section Styles
- **Style 1 (White):** `#FFFFFF` · Title `#202124` · Text `#202124` · Links `#2C4A6E`
- **Style 2 (Warm Linen):** `#FAF8F4` · Title `#202124` · Text `#202124` · Links `#2C4A6E`
- **Style 3 (Editorial Emphasis):** Use Warm Linen `#FAF8F4` with thin `#E5E2DC` top/bottom hairlines for quotes and 3-metric rows — **no heavy dark navy footer or banner blocks**.

### C. Typography (`Themes → Edit → Text`, Google Sites Native)
- **Cover Title Stack & Headings (H1/H2):** `Lora` (Regular `400` / Medium `500`), `#202124`
- **Subheadings / Quotes:** `Lora` Italic (`400`) for quotes; `Open Sans` SemiBold (`600`) for labels
- **Normal Text:** `Open Sans` Regular (`400`), `15–16px` rendered (`line-height: 1.72`), `#202124`
- **Small / Captions:** `Open Sans` Regular (`400`), `12–13px`, `#5F6368`

### D. Header Style, Corners & Navigation Bar (`Settings → Navigation`)
- **Home Page Cover:** White 2-column layout — Left: P.S. 170 school logo stacked over rectangular portrait (**sharp `0px` square corners, zero frames/shadows**); Right: centered airy uppercase **Lora** title stack. Follow with **1 wide horizontal school/community photo** (sharp `0px` corners, zero text overlaid on image).
- **Inner Page Headers:** Set Google Sites *Header type* → **`Title only`** on Warm Linen `#FAF8F4`, centered `Lora` title with one crisp `48×3px` `#2C4A6E` underline rule (zero stock photos, zero dark gradients).
- **Navigation Mode:** **Top** (6 concise tabs — zero `More ⌄` overflow on `1280×800` laptops), **White** solid bar, clean text brand (`Ming Chin Lin`), sharp square-cornered active `Home` highlight (`#202124` fill / white text).
- **Footer:** Quiet single-line light footer (`#FFFFFF` with `1px` top `#E5E2DC` hairline).

---

## 3. Exact 6-Tab / 9-Page Site Map

| # | Top-Level Nav Tab | Dropdown Subpage Title | URL Slug | Banner File (`design-studio.html`) |
|---|---|---|---|---|
| 1 | **Home** | *(top-level — Bio, Leadership Philosophy & Highlights)* | `/home` | `01-banner-home.png` |
| 2 | **Leadership Profile** ▾ | Principal Recs & Evaluations | `/principal-recommendation` | `02-banner-principal-recommendation.png` |
| 3 | **Leadership Profile** ▾ | Executive Resume | `/executive-resume` | `04-banner-executive-resume.png` |
| 4 | **School Improvement** | *(top-level — Student Outcomes & Three-Tier Support)* | `/student-outcomes` | `05-banner-student-outcomes.png` |
| 5 | **AP Practice** ▾ | Teacher Coaching & Observation Reports | `/teacher-coaching` | `07-banner-teacher-coaching.png` |
| 6 | **AP Practice** ▾ | Instructional Programs & PDSA | `/instructional-programs` | `08-banner-instructional-programs.png` |
| 7 | **Professional Contributions** ▾ | Dual Language Program | `/dual-language-program` | `09-banner-dual-language-program.png` |
| 8 | **Professional Contributions** ▾ | Relationships & Community | `/community-relationships` | `10-banner-community-relationships.png` |
| 9 | **PD & Gallery** | *(top-level)* | `/growth-and-gallery` | `12-banner-growth-and-gallery.png` |

---

## 4. Google Drive Mirror Folder Structure (`Lin_AP_Tenure_Portfolio_2022-2027`)

```text
Lin_AP_Tenure_Portfolio_2022-2027/
├── 01_Principal_Rec_and_OP352/
│   ├── 2027_Principal_Sainz_Tenure_Statement_Lin.pdf         [TBD — pending Ms. Holli Sainz]
│   ├── 2025-06_Principal_Wu_Recommendation_Redacted.pdf      [deduplicate & redact phone]
│   ├── 2024-02_Principal_Wu_Cultural_Festival_Commendation.pdf
│   ├── 2023-2024_OP352_AP_Evaluation_Lin_Redacted.pdf        [REQUIRED by Toolkit]
│   └── 2024-2025_OP352_AP_Evaluation_Lin_Redacted.pdf        [REQUIRED by Toolkit]
├── 02_Resume_and_Credentials/
│   ├── Lin_AP_Executive_Resume_2026.pdf                      [export from resume/*.html]
│   └── NYSED_SDL_SBL_ESOL_Redacted.pdf                       [optional; redact File/EIS #]
├── 03_School_Improvement/
│   ├── State_Test_Performance_Comparison_2022-2026.png
│   ├── 2025_Dual_Language_vs_School_vs_D20.pdf
│   ├── 2026_District20_Ranking_Highlights_Summary.pdf
│   └── 2022-2026_School_Quality_Snapshot_and_Panorama.pdf
├── 04_AP_Practice/
│   ├── Deep_Comprehension_PDSA_11232026_Redacted.pdf         [blur Class 4-404 student names!]
│   ├── DL_Model_Site_Executive_Overview_12slides_Redacted.pdf [extract from 57-slide deck]
│   ├── Anonymized_Coaching_Cycle_Summary_Redacted.pdf        [NO raw APPR EvaluatorForm PDFs!]
│   └── STARS_Tier2_Schedule_Excerpt_Redacted.pdf             [TBD]
├── 05_Professional_Contributions/
│   ├── 2025-26_CEP_Key_Pages_Extract.pdf                     [pp. 1,13,15,17,23,53,81,125-6,216,221]
│   ├── 2026-05_District20_CEC_Recognition.pdf                [verify Media Consent]
│   └── 2024-10_Chancellor_Visit_Documentation.pdf            [verify Media Consent]
├── 06_Endorsements/
│   └── Stakeholder_Letters_Redacted/                         [optional teacher/parent/SLT PDFs]
└── 07_Curated_Gallery/
    └── [Clean names: DL_Classroom_Literacy_Oct2025.jpg — NEVER IMG_XXXX.MOV]
```

**Sharing & Permissions (NY Ed Law § 2-d, Part 121 & A-820):**
- Set the published Google Site and Drive folder to **named `@schools.nyc.gov` reviewers** (Principal Ms. Holli Sainz, Superintendent Dr. David Pretto, Deputy Superintendent, Field Liaison) — **never** *"Anyone on the internet with the link"* when internal artifacts or student media appear.
- Test the published URL in a secondary reviewer session to confirm zero *"Request Access"* or blank iframe boxes.
- **Never embed raw live student-level Google Sheets** — use static anonymized PDFs or PNG charts from `design-studio.html`.

---

## 5. Pre-Submission 7-Gate NYC DOE Compliance & QA Checklist

- [ ] **FERPA (`20 U.S.C. § 1232g`) & Chancellor’s Reg A-820:** Zero student full names, identifiable first names, OSIS/NYCIS IDs, DOBs, or identifiable IEP/ELL/discipline records. Specifically verify **Class 4-404 writing photos** (`PDSA Cycle`) and **DL Deck Slides 19, 21–24 (incl. body text on Slide 24!), 30, 36, 45, 52** are blurred/cropped before use.
- [ ] **Small-Cell Suppression:** Every subgroup cell with **`n < 5`** (or **`n < 10`** for sensitive intersections) is suppressed or aggregated.
- [ ] **NY Ed Law § 3012-c & § 3012-d (APPR Confidentiality):** Zero raw teacher `EvaluatorForm` PDFs, 7-digit DOE Teacher IDs, co-teacher/paraprofessional names, or TIP/IAP plans published online. Use anonymized summaries (`Grade 3 ELA Teacher A`, `Grade 4 ICT Teacher B`).
- [ ] **NY Ed Law § 2-d & 8 NYCRR Part 121:** Site & Drive restricted to named `@schools.nyc.gov` reviewers; zero raw student/APPR sheets embedded or stored in public git repos.
- [ ] **Educator Personal PII:** Redact home street address, personal cell phone, personal email, DOE File #, EIS/Employee ID, and DOB on resumes, certificates, Mr. Wu’s June 2025 letter, and OP 352s. Use `mlin5@schools.nyc.gov` and `Brooklyn, NY` only.
- [ ] **NYCPS Media Consent:** Verify signed current-year Media Consent for recognizable student faces/voices in `DL Deck`, `May 2026 CEC` photo, `Oct 2024 Chancellor visit`, and any Instagram stills.
- [ ] **School Safety OpSec:** Zero building floorplans, evacuation rally points, camera maps, lockbox codes, radio channels, or tactical BRT procedures.
- [ ] **Viewport & Accessibility QA:** Tested at **`1280×800`** (6 tabs, zero `More ⌄` overflow) and **`390×844`** mobile (zero horizontal scroll); WCAG 2.1 AA contrast (`>= 4.5:1`); all `[TBD]` tags resolved.

---

## 6. Remaining Upload-Only Items *(All Written Copy & Credentials Are Finalized!)*

1. **Ms. Holli Sainz’s Signed Tenure Statement** — ready-to-personalize draft saved in [docs/04-principal-sainz-tenure-statement-draft.md](../docs/04-principal-sainz-tenure-statement-draft.md) *(Upload Slot `02-A`)*
2. **Mr. Tony Wu’s Two Letters (Cleaned & Phone-Redacted PDFs)** — June 23, 2025 Recommendation & Feb 16, 2024 Cultural Festival Commendation *(Upload Slots `02-B` & `02-C`)*
3. **Your 2 Annual AP Evaluations (`OP 352 / ABC Form`, Redacted PDFs)** — all 4 completed years confirmed **Satisfactory** *(Upload Slots `02-D` & `02-E`)*
4. **Headshot & Candid Student/Event Photos** — drop into Drive `Photos/` subfolder; numbered slots are ready on Pages `01`, `10`, and `12` *(we’ll write tailored subtitles once uploaded!)*
