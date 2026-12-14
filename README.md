# Credit Transfer / Course Equivalence System — NUBTK → KKBAU

**Files**

| File | Where it goes |
|---|---|
| `index.html` | GitHub repository (GitHub Pages) — frontend, works alone in the browser |
| `Code.gs` | Google Apps Script only — backend, never put it in the public repo |
| `data/*.csv` | Extracted curricula + initial equivalence suggestions (reference / checking) |
| `templates/*.csv` | Upload formats for a new curriculum or a student course list |

## What it does

1. **Curricula** — NUBTK (source, 84 courses, 160-credit program) and KKBAU
   Diploma/Equivalent (target, 96 courses, 156.25 credits) are **pre-loaded**
   from the two uploaded PDFs, including course contents. Either side can be
   replaced by uploading CSV / JSON / PDF / TXT; parsed courses are shown for
   checking before use (PDF parsing is heuristic — verify the list).
2. **Student courses** — upload CSV/Excel, paste rows, add manually, or load
   the sample student. Columns: `code, title, credit, grade` (semester optional).
3. **Equivalence review** — exact-title pairs are paired automatically. All
   other pairs are suggestions scored from title + course-content similarity.
   **Details** shows both contents side by side with common keywords
   highlighted; the admin approves / rejects / marks "no equivalent", or picks
   a different target course from the dropdown. The same target may be approved
   for two source courses (e.g. Thesis Part A + B) — earned credits combine,
   target credit counts once.
4. **Policy & result** — defaults implement your policy:
   - grade must be **C+ or higher** (UGC scale, C+ = 2.50);
   - **earned credit ≥ target (KKBAU) credit**;
   - accepted credit = the KKBAU credit of the equivalent course;
   - **diploma waiver**: KKBAU 1st semester (9 courses, **20.00 credits**) is
     counted inside exchangeable credits and never double-counted;
   - elective acceptance capped at 17.25 credits (KKBAU optional requirement;
     set 0 for no cap).
   Output: exchangeable credits, earned credits not accepted (with reason per
   course), remaining credits, remaining core course list, elective credits
   still needed. Export CSV or print the report (signature lines included).

All policy values are editable in step 4. Work is auto-saved in the browser
(localStorage); the PIN is kept only for the browser session.

## Deploy the frontend (GitHub Pages)

1. Create a public repository, e.g. `credit-transfer`.
2. Upload **`index.html` by file upload** (not paste — it is ~273 KB and a
   paste can truncate).
3. Settings → Pages → Deploy from branch → `main` / root.
4. Open `https://<username>.github.io/credit-transfer/`.

The app is fully usable at this point without the backend.

## Deploy the backend (Google Sheet + Apps Script) — optional but recommended

Saving to the Sheet keeps approved equivalences as institutional memory: the
next student from the same university gets those pairs pre-approved, and each
student case can be reopened.

1. Create a Google Sheet → Extensions → Apps Script.
2. Replace `Code.gs` with the supplied file. **Change `ADMIN_PIN`** at the top.
3. Run `setup()` once from the editor and approve access
   (creates tabs: Courses, Meta, Equivalences, Cases, CaseData).
4. Deploy → New deployment → Web app → Execute as: **Me**,
   Who has access: **Anyone**. Copy the `/exec` URL.
5. In the frontend, step 1 → Backend box: paste the URL + PIN → **Test
   connection** → **Save curricula to Sheet**.

Notes:
- Frontend ↔ backend uses GET with chunked upload for large payloads
  (POST to `/exec` is unreliable — same lesson as the Debt Tracker).
- "Anyone" access + PIN: anyone with the URL still needs the PIN for every
  action except `ping`. Treat the PIN as a shared admin password; the Sheet
  itself stays private to your account.
- After editing `Code.gs`, deploy a **new version** of the same deployment so
  the `/exec` URL stays the same.
- Apps Script web apps don't support multi-login: if the Sheet/Apps Script
  won't open, make sure the browser's default Google account is the owner.

## Data notes — please check these source-document issues

Extracted 2026-12-14 from `OBE_Syllabus_EEE_Modified.pdf` (NUBTK, Dec 2022) and
`Diploma_Final_Updated.pdf` (KKBAU, June 2023, revised Jan 2024).
KKBAU core credits sum to 139.00 + 17.25 optional = **156.25** ✓;
diploma-waived 1st semester = **20.00** ✓.

Flagged, not silently "fixed" (distribution-table title used, note kept on the course):
- KKBAU `EEE 0714 2208` outline title says "Electrical Machine II Sessional";
  distribution table says **Digital Electronics Sessional**.
- KKBAU `EEE 0713 4256` outline title says "Programmable Logic Controller
  Sessional"; distribution table says **Power System Protection Sessional**.
- KKBAU `EEE 0714 2206` (Electrical Machine II Sessional) outline has no
  content text; a generic lab description is shown.
- NUBTK has **no course outlines** for Electronics I, Electronics I Lab,
  Project/Thesis Part A/B — they are included from the distribution table
  with no content, so matching for them is title-only.
- NUBTK codes/titles differ between its own tables (e.g. Chemistry CHM 1201 vs
  CHM 1101; ME 1201 vs ME 2101; Year-3 Sem-1 lists "EEE 3101 Digital Signal
  Processing" while the outline EEE 3101 is Digital Electronics and DSP is
  EEE 4221). Matching therefore uses title + content first, code second —
  check the student's transcript title, not only the code.
- NUBTK Control Systems outline is duplicated in the PDF; included once.

Initial machine matching over all 84 NUBTK courses
(`data/initial_equivalence_suggestions.csv`): **22 exact-title, 52 suggested,
10 no clear match** (e.g. Artificial Intelligence, Optoelectronics, MOS
Devices have no KKBAU counterpart). These are suggestions only.

## Known limits

- One source course cannot be split across two target courses (many-to-one is
  supported; one-to-many is not). Decide such cases manually and note them.
- PDF curriculum upload parses the two outline styles in these documents and
  plain code/title/credit lines; other layouts may need the CSV template.
- PDF/Excel reading loads pdf.js / SheetJS from a CDN, so those two uploads
  need internet. Everything else works offline.
