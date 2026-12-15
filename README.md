# Studio Production Operations — Automation Case Study

**Changwook Gu** · Creative Operations, Digital Asset Manager
E-commerce fashion studio, Berlin · 01/2021 – 05/2026
Studio photography production and the asset workflow behind it.

This repository documents how a catalog photography studio automated its production chain (shoot list → capture → file naming → post-production → ERP upload), what changed measurably, and what was traded off. The automation was built to make the studio faster and more reliable; the photography and studio work stayed at the centre of the role.

---

## Measured result

Source: internal automation analysis reports (dated 23 March 2026), based on the studio's production tracking. The comparison is year over year for the same calendar window: **1 January – 23 March 2025 vs. 1 January – 23 March 2026**. The automation stack covered by this comparison went live between late February and mid-March 2026, so part of the 2026 window predates it.

| Metric                                  | 2025     | 2026     | Change     |
|-----------------------------------------|----------|----------|------------|
| Average correction/processing time      | 164.1 h  | 43.3 h   | −73%       |
| Share of items completed within 24 hours| 49.9%    | 82.3%    | +32.4 pp   |

No other figures in this repository are presented as measured results.

---

## How it was built

I defined the problems and requirements, designed the workflows, and tested and deployed each change in the studio.

- **Early tenure (Shopware period):** file renaming, moving and sorting were automated with macOS Automator. No AI tools were involved.
- **After the move to a new e-commerce platform and ERP:** the company's platform decision was made by the e-commerce manager and leadership; I led the studio-side transition of photography operations and asset data (file naming, uploading, storage). The automation in this repository was developed in that period.
- **AI-assisted development:** I did not write this code by hand. I directed ChatGPT, Claude and Gemini in parallel, cross-checked their output against each other, reviewed the results and asked for revisions before anything reached production. Some pieces were also set up following external documentation and tutorials.
- **Testing:** after an incident caused by deploying untested changes directly to production, changes went through a separate Apps Script test environment first, and the code moved under version control on GitHub.

---

## About the code in `src/`

The files in `src/` are **shortened, anonymized excerpts**. They show the approach; they are not a runnable project and not the production code. Endpoints, tokens, folder paths, product data and tuning constants are placeholders, and the files are not tested as published.

---

## Asset-data scope

Covered here: SKU-based file naming tied to ERP records, sidecar metadata that drives processing, retake/version handling, upload to the ERP and cloud storage, and per-SKU status tracking in a working sheet.

Not covered here: <!-- TODO (Gu): list only what you did not do — e.g. metadata taxonomy / controlled vocabulary design, rights and licence management, role-based permissions, administration of an enterprise DAM platform. Anything you did do belongs in "Covered", with a short description. -->

---

## What's in here

```
studio-ops-showcase/
├── README.md                    ← you are here
├── docs/
│   ├── workflow-overview.md     ← the daily process, before and after
│   ├── architecture.md          ← system topology and design choices
│   └── case-studies.md          ← three concrete problems and their fixes
├── src/                         ← anonymized excerpts, not runnable
│   ├── asset-workflow/          ← Google Apps Script: ERP ↔ Sheets ↔ cloud storage
│   ├── image-processing/        ← Python: footwear crop step
│   └── photoshop-automation/    ← JSX: batch export with category-based logic
└── examples/
    ├── sample-product-data.csv      ← synthetic rows
    └── sample-workflow-status.csv   ← synthetic rows
```

If you have ten minutes: this README, then `docs/case-studies.md`.
If you have thirty: add `docs/workflow-overview.md` and `docs/architecture.md`.

---

## Stack

- **Workflow and integration:** Google Apps Script, Google Sheets, REST APIs and webhooks against the ERP and a cloud file store
- **Studio-side automation:** macOS Automator, AppleScript, Photoshop JSX (ExtendScript)
- **Image processing:** Python with OpenCV and Pillow
- **Barcode scanning:** a small iOS app using Apple's Vision framework (AI-assisted; Swift is not a skill I claim independently)

The constraint behind these choices: no developer team, no infrastructure budget, and maintenance by one non-developer operator. `docs/architecture.md` covers the trade-offs.

---

## What was removed before publishing

- Employer name and brand identifiers (referred to as "the studio")
- Real API endpoints, tokens, account IDs and webhook URLs (replaced with `https://erp.example.com/...` and `YOUR_API_TOKEN_HERE`)
- Production folder paths (replaced with `/path/to/working/folder/`)
- Customer, supplier and colleague names
- Real product data (the CSV samples are synthetic)

---

## Background

Berlin-based, EU permanent resident, sixteen years in Germany. English and German B2; native Korean.
