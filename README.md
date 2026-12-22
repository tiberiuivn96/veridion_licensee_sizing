# Licensee Sizing & Registry Audit — Veridion Assessment

## 1. Overview & What I Focused On (Cut List)

A client wants revenue and employee counts for a list of software licensees to price contracts fairly. Instead of forcing a number onto every row, the real value is knowing when official filings work, when a model helps, and when an honest blank protects the client from bad pricing.

**What I prioritized vs. what I cut:**
- **Went deep on:** Manual verification of 15 tricky sample companies against official government/company sources, also spent some time to discover the patterns from the 100 list and analyze what would be the harder ones and to have like different examples; building and testing an honest range-based sizing model on 822k Romanian company filings; and auditing all 4.12M rows of Romania's national trade register.
- **Deliberately cut:** Shallow lookups across all 100 rows, scraping third-party aggregator websites, and merging the separate Romanian large-company balance-sheet file (verified large Romanian entities directly on mfinante.gov.ro instead).

**Files in this repository:**
- `outputs/client_licensee_sizing.xlsx`- Final 15-row client deliverable with verified figures, scope labels, alternative metrics, and plain-English audit notes.
- `outputs/part1_matches.csv`- The work I did as a 1st step in identifying any helpful data on the 15 selected companies.
- `quant_model_and_register.ipynb` Google Colab notebook containing the DuckDB SQL audit and LightGBM modeling code.
- *Note on raw data:* Official Romanian open datasets (`od_firme.csv`, `od_stare_firma.csv`, `web_uu_an2024.txt` from `data.gov.ro`) were processed in Google Colab via DuckDB and excluded from GitHub due to file size limits.

---

## 2. Part 1 — Matching & Sizing the 15 Sample Licensees

1. Never mix scopes (don't copy a global parent's revenue onto a local subsidiary, and don't force a bank or public agency into a commercial turnover box). Here is the case of the 2 Siemens different companies and the Banca Transilvania bank from Romania.
2. An honest blank beats a guessed number (if an account is unidentifiable, confidential, or outside our model's scope, leave revenue blank and explain why). Provided examples in the sheet audit_notes
3. Always check if the company is actually alive, not just "active on paper". Here is the case of ALIN PANIFICATIE S.R.L - Marked as active (funcțiune) in Romania's trade register (ONRC), yet absent from 2024 ANAF financial filings with no filings after March 2023. Treated as dormant (0) rather than guessing bakery revenue; reflects the wider ~43% gap of active-on-paper corporates that do not file. Client should check if the license is actually in use.

| Category | Count | Entities | Approach Used |
| **Active — Reported Commercial** | 4 | Yazaki Romania (`IN-016`), Cargill Agricultura (`IN-020`), Qnity Electronics (`IN-029`), Ace Hardware (`IN-091`) | Verified directly from `mfinante.gov.ro` (FY2025), SEC Form 10-K, or audited annual release. |
| **Active — Regulated / Public** | 2 | Banca Transilvania (`IN-030`), Transport for London (`IN-044`) | Left commercial revenue blank; used **Total Assets + Headcount** (BT Q3 2026) and **Annual Operating Costs** (TfL FY2025/26). |
| **Active — Subsidiary (No Standalone P&L)** | 2 | Siemens Industry Software Shanghai (`IN-003`), Siemens Gamesa (`IN-008`) | Left standalone revenue blank; listed parent scale separately (`Siemens AG` vs. `Siemens Energy AG`) and flagged contract scope. |
| **Active — Private (No Public P&L)** | 2 | Tischlerei Thünemann KG (`IN-065`), Mistral AI (`IN-053`) | **Modeled** `IN-065` as a genuine SME (with cross-border caveat). **Refused** revenue for `IN-053` (confidential accounts, wrong NAF code, hyper-growth AI lab outside SME scope; reported lagged INSEE 100–199 staff band). |
| **Dormant, Defunct, or Unresolvable** | 5 | Alin Panificație (`IN-063`), Wirecard (`IN-082`), Steyn Holding (`IN-086`), Uber Eats (`IN-069`), Phoenix Group (`IN-073`) | Verified `0` for dormant/insolvent/struck-off firms; refused to guess for brand-only (`Uber Eats`) or missing-country (`Phoenix Group`) rows. |

**Key traps caught during verification:**
  - **Siemens AG vs. Siemens Energy AG:** Siemens Gamesa was delisted in 2023 and belongs to Siemens Energy AG, a separate corporate group from Siemens AG.
  - **Latest filings vs. model year:** Used FY2025 filings from `mfinante.gov.ro` for client pricing on Yazaki and Cargill, while keeping FY2024 to benchmark our 2024 model fairly. Basically did some research and looked for the most recent data where available
  - **Ace Hardware nuance:** Its $10.043B FY2025 figure is corporate wholesale revenue sold to ~5,250 independent member stores, not total retail checkout sales.
  - **Contract & spelling traps:** Qnity spun off from DuPont in Nov 2025; `Tischlerei Thünemann` was missing its `ü` umlaut; `Steyn Holding` was struck off in Luxembourg in July 2020.]

---

## 3. Part 1 — Quantitative Sizing Model & Its Honest Limits

I used Gemini Pro Neon on maximized thinking to build the data using only public trade-register clues (industry code, county, company age, legal form, number of authorized activities-no balance-sheet fields).

### Data Cleaning Funnel (`web_uu_an2024.txt` + ONRC)
- **822,292** raw filers in `web_uu_an2024.txt`
- **821,715** matched to ONRC (`od_firme.csv`) after deduplicating lookup tables to prevent duplicate joins
- **743,554** cleanly active & non-distressed in ONRC
- **721,906** with valid incorporation age (0–40 years)
- **581,464** final revenue modeling set (`revenue > 0`) | **452,278** final employee modeling set (`employees > 0`)
- 
The model beats a simple industry average and hits its 80% coverage target, **but** the typical 80% revenue range is still **46.7× wide**. In contrast, headcount is much tighter (**4.4×** wide). This proves trade-register metadata alone cannot tightly price a company without web/digital signals. I have also observed that many of the companies in the analyzed finance data have 0 revenue and

## 4. Part 1 — Scaling to 100 and 10,000 Licensees

1. **Clean & check identity first:** Standardize spelling/diacritics and kick missing-country or brand-only rows (`Uber Eats`, `Phoenix Group`) straight back to the client.
2. **Verify life & sort by type:** Cross-check trade register status against recent tax filings to catch dormant firms; route banks/public agencies to non-revenue metrics and large/listed firms straight to official filings (SEC, full national balance sheets).
3. **Model only confirmed private SMEs:** Add digital signals (website, job listings, LinkedIn headcount) to narrow the 46.7× revenue gap, and adjust for country wage/price differences.
4. **Focus human review where deal value is highest:** At 100 rows, review all exceptions manually (~1–2 days); at 10,000 rows, automate Steps 1–3 and reserve human audits for the top 5–10% of accounts and M&A/spin-off alerts.]

---

## 5. Part 1 — Presenting This to the Client ("The Room")

- **Clean up 1 in 3 accounts first:** 5 of the 15 rows are dead, dormant, or unidentifiable (`Wirecard`, `Steyn Holding`, `Alin Panificație`, `Uber Eats`, `Phoenix Group`).
- **Confirm contract scope:** Ask whether pricing covers local subsidiaries or global parents (`Siemens Shanghai`, `Siemens Gamesa`), and confirm `Qnity`'s contract transferred after the DuPont spin-off.
- **Why blanks are good news:** Leaving revenue blank on banks, public agencies, confidential startups, and ambiguous names prevents awkward mispricing during renewal talks.
- **Use SME estimates for broad pricing tiers** (e.g., Micro / Small / Mid), not as exact revenue quotes.]

---

## 6. Part 5 — Full Romanian Trade Register Audit (4.12M Rows)

I audited the entire `od_firme.csv` + `od_stare_firma.csv` dump using DuckDB — to see if `Alin Panificație` (marked active in ONRC, yet absent from 2024 tax filings) was a rare glitch or a nationwide issue and knowing the context from some media content I recalled about.

| Full ONRC Register Audit Metric | Count | Share / Context |
| Total rows in `od_firme.csv` | 4,116,356 | Full national register |
| Unique valid CUIs (`CUI > 0`) | 3,924,591 | Excludes missing/zero and historical duplicate rows |
| Clean active unique CUIs (`funcțiune`, non-distressed) | 1,751,279 | **44.6%** of unique CUIs (over half the register is dead/struck off) |
| Clean active corporate CUIs (`SRL, SA, SC, SNC, SCS`) | 1,296,486 | Active commercial companies |
| Active corporates that filed `web_uu_an2024` | 743,560 | **57.4%** (**42.6%** did not file `web_uu_an2024`) |
| Active corporates with `revenue > 0` AND `employees > 0` | 443,762 | **34.2%** of active corporates |
| Addresses hosting 100+ registered firms | 467 | Top address: **Str. Bucureștii Noi 136, Sector 1, Bucharest** (**20,391** total / **12,505** active firms) |
| Invalid, missing, or future incorporation dates | 195,492 | **4.75%** of all rows |
| Rows with a populated `WEB` field | 11,419 | **0.28%** of all rows (web enrichment is essential) |

For a B2B data product — you cannot trust "active" in a trade register by itself, you cannot assume one street address equals one real office, and you cannot rely on the registry for company websites. Given the analysis above I figured out that there is still a lot of research to be done on individual entities and this task could be also a combination of the 2 routes I was made to choose from.

---

## 7. Three Discussion Topics for the Interview

1. **Wide ranges vs. saying "we don't know":** When registry-only data produces a 46.7× revenue range, should a vendor ship broad size bands (anchored on headcount) or refuse revenue estimates until web signals are added? I think this leads to another investigation and to a problem which is suitable to our country. We need more data and we need the companies to fill in their financials in order to make correct assumptions.
2. **Subsidiary vs. parent pricing:** When a client signs a local subsidiary (`Siemens Shanghai`, `Yazaki Romania`), should a data vendor report strict legal-entity figures, ultimate parent totals, or always require both? I think the local subsidiary should report separately because it has it's own number of employees at least that's how I was used to understand it.
3. **Redefining "active":** Since 42.6% of legally "active" Romanian corporates didn't file `web_uu_an2024` and 12,505 active firms share one Bucharest mailbox, should "active" require a recent tax, payroll, or live-web proof of life? No, I think there should be serious investigations on these maters and eliminate the so called 'active' companies from the reports, I don't think they should exist at all if they are not providing financial data and are not complying to the regulations.
