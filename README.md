# University Credit Transfer Evaluation System

Complete build (Phases 1–5), version **1.0.0**. Exactly two code files:

- `index.html` — frontend, hosted on GitHub Pages. Contains no password and no Sheet ID.
- `Code.gs` — backend, deployed as a Google Apps Script web app with Google Sheets as the database.

Plus, for the first real pair, import-ready curricula in `imports/`:
`NUBTK_EEE_courses_import.csv` (84 courses) and `KKBAU_EEE_courses_import.csv` (96 courses).

## Deploy

### Backend
1. Open the Apps Script project that owns the web app link. Replace its code with `Code.gs` and confirm `CONFIG.SHEET_ID` at the top.
2. Project Settings → Script Properties: add `ADMIN_EMAIL` and `ADMIN_PASSWORD` (strong password; never paste it into a chat).
3. Run `setup()` once and authorize. It creates the tabs, stores a salted SHA-256 hash, deletes the plain password, and renames any same-name tab with different headers (e.g. V1 `Courses`) to `V1_<name>` instead of overwriting it. Safe to re-run.
4. Deploy → Manage deployments → edit the **existing** deployment → New version → Deploy. Execute as **Me**, access **Anyone**. Editing the existing deployment keeps the same `/exec` URL; a new deployment would create a different one.
5. Open `<web app URL>?action=health` — it must return `{"ok":true}`.
6. Repeat step 4 after every change to `Code.gs`. Keep the Sheet sharing private.

### Frontend
1. Upload `index.html` to the GitHub repository **by file upload** (not paste — a paste can truncate a large file), replacing the old one.
2. Settings → Pages → Deploy from a branch → `main` / root (free accounts need a public repository).
3. Open the published address, hard-refresh (Ctrl+Shift+R), and check the status pill reads **Backend connected · v1.0.0**. That pill proves the POST transport works from GitHub Pages; a version mismatch message means the backend deployment was not updated.

## First setup: NUBTK → KKBAU

In the Admin tab, in this order:

1. **Universities:** add *Northern University of Business and Technology Khulna* (NUBTK) and *Khulna Khan Bahadur Ahsanullah University* (KKBAU), both active. Each gets the Bangladesh UGC grade scale automatically (C+ = 2.50); edit only if a university differs.
2. **Curricula:** NUBTK — program `B.Sc. in EEE`, modality `Regular`, total credits `160`. KKBAU — program `B.Sc. in EEE`, modality `Diploma-Equivalent`, total credits `156.25`.
3. **Import courses:** import `imports/NUBTK_EEE_courses_import.csv` into the NUBTK curriculum (Replace), then `imports/KKBAU_EEE_courses_import.csv` into the KKBAU curriculum (Replace). Check the preview before importing.
4. **Policy** (target = KKBAU curriculum): minimum grade point `2.5`, credit rule *earned ≥ target*, max transfer credits blank, max elective credits `17.25`.
5. **Diploma waivers** (target = KKBAU, discipline `EEE`): tick these 9 courses (20.00 credits total) and save:
   `EEE 0713 1101`, `EEE 0713 1102`, `EEE 0714 1203`, `EEE 0714 1204`, `MATH 0541 1131`, `EEE 0713 2105`, `EEE 0713 2106`, `ME 0715 1222`, `GED 0231 1143`.
6. **Matching:** source = NUBTK curriculum, target = KKBAU curriculum, run suggestions (defaults: title 0.35 / contents 0.65 / threshold 0.25). Unflagged exact pairs are pre-decided; decide every remaining course as Equivalent, a picked course, or No equivalent. Watch for the amber "target also chosen for another course" warning — e.g. Physics I and Physics II both suggest KKBAU Physics, but it can count only once. Decisions already reviewed in a spreadsheet can be pasted under *Import decisions by course code*.
7. **Publish:** same source/target pair → Approve and publish. The server refuses until all 84 source courses have a decision. Only then does the combination appear for students.

## Rules implemented

- Accepted only when: published exact/equivalent match **and** earned credit ≥ target credit **and** grade ≥ minimum (default C+ = 2.50, source university's scale). Granted credit is the target course's credit.
- Each target course counts once; retakes use the best grade; a course outside the approved source curriculum is not exchangeable; diploma waivers are shown separately, counted in the exchangeable total, and never double-count with a match.
- Every rejected course shows all reasons. Results are provisional until the receiving university verifies documents.
- Matching only suggests (35% title + 65% TF-IDF contents by default); a human decides every non-exact pair. Labs never pair with theory, and different levels (Physics I/II) never pair. Equivalence is one-way; combining two old courses into one new course is not supported in version 1.
- Changing a published curriculum, replacing its courses, or editing a decision unpublishes the affected set until it is reviewed and published again.
- Student transcript files (CSV/XLSX/PDF) are read in the browser only and never uploaded or stored; nothing is evaluated until the student confirms the reviewed list. Scanned/image transcripts are entered by hand.

## Acceptance test (verified)

Target 160 credits, diploma waiver covering one unmatched 3-credit course:
cases accept 3 + reject (grade) + reject (credit) + accept 3 + reject (no equivalent) + waive 3
→ **exchangeable 9** (6 transfer + 3 waived), **not exchangeable 8**, **remaining 151**.

## Bug reports

Send: what you did, what you expected, what happened, browser console error, and the Apps Script execution log entry. Do not send the admin password.
