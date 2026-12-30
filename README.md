# 2027 SEC EDGAR Filing Deadlines (10-K, 10-Q, Form NT 12b-25)

Machine-readable statutory filing calendar for calendar-year-end (December 31 FYE) U.S. domestic public issuers filing on SEC EDGAR during calendar year 2027. Includes Large Accelerated Filers (LAF), Accelerated Filers (AF), and Non-Accelerated Filers (NAF), Rule 12b-25 (`NT 10-K` / `NT 10-Q`) notice and extension windows, and observed 2027 SEC EDGAR federal holidays.

This repository provides four standalone files:

- `README.md` — Reference tables, rollover notes, and Form 12b-25 rules
- `sec_deadlines_2027.json` — Structured JSON dataset (statutory deadlines, extensions, and federal holidays)
- `sec_deadlines_2027.csv` — Flat tabular CSV for spreadsheets and compliance trackers
- `sec_deadlines_2027.ics` — RFC 5545 all-day iCalendar file (`VEVENT` entries for every deadline and SEC holiday)

Canonical reference guides:

- [2027 Form 10-K Filing Deadlines & Redline Checklist](https://filingdrift.io/guides/2027-10-k-deadlines)
- [Form 12b-25 (NT 10-K / NT 10-Q) Late Filing Guide](https://filingdrift.io/guides/form-12b-25-late-filings)
- [Indexed SEC Filing Archive](https://filingdrift.io/filings)

---

## Statutory Rollover Rule

Under SEC Exchange Act Rule 0-3 (17 CFR 240.0-3) and Regulation S-T Rule 13(a), when a statutory filing deadline falls on a Saturday, Sunday, or federal holiday observed by the SEC, the due date rolls forward to the next business day on which EDGAR accepts filings. Statutory windows are counted in calendar days from the issuer's fiscal period end date. Filer classification depends on public float as of the last business day of the issuer's second fiscal quarter.

---

## FY2026 Form 10-K Deadlines (Period End: December 31, 2026)

| Filer Category | Public Float Threshold | Statutory Window | Raw Calculated Date | 2027 Filing Deadline | NT 10-K Notice Due | Extended Due Date (+15 Days) | Rollover Note |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| Large Accelerated Filer (LAF) | >= USD 700M | 60 days | Mon, Mar 01, 2027 | **Mon, Mar 01, 2027** | Tue, Mar 02, 2027 | Tue, Mar 16, 2027 | None |
| Accelerated Filer (AF) | USD 75M to < USD 700M | 75 days | Tue, Mar 16, 2027 | **Tue, Mar 16, 2027** | Wed, Mar 17, 2027 | Wed, Mar 31, 2027 | None |
| Non-Accelerated Filer (NAF) | < USD 75M | 90 days | Wed, Mar 31, 2027 | **Wed, Mar 31, 2027** | Thu, Apr 01, 2027 | Thu, Apr 15, 2027 | None |

---

## 2027 Form 10-Q Deadlines (Calendar-Year-End Issuers)

| Period | Period End | Filer Category | Statutory Window | Raw Calculated Date | 2027 Filing Deadline | NT 10-Q Notice Due | Extended Due Date (+5 Days) | Rollover Note |
| :--- | :--- | :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| Q1 2027 | 2027-03-31 | Large Accelerated Filer (LAF) | 40 days | Mon, May 10, 2027 | **Mon, May 10, 2027** | Tue, May 11, 2027 | Mon, May 17, 2027 | None |
| Q1 2027 | 2027-03-31 | Accelerated Filer (AF) | 40 days | Mon, May 10, 2027 | **Mon, May 10, 2027** | Tue, May 11, 2027 | Mon, May 17, 2027 | None |
| Q1 2027 | 2027-03-31 | Non-Accelerated Filer (NAF) | 45 days | Sat, May 15, 2027 | **Mon, May 17, 2027** | Tue, May 18, 2027 | Mon, May 24, 2027 | 2027-05-15 is Saturday; 2027-05-16 is Sunday -> rolled forward to Monday, May 17, 2027 |
| Q2 2027 | 2027-06-30 | Large Accelerated Filer (LAF) | 40 days | Mon, Aug 09, 2027 | **Mon, Aug 09, 2027** | Tue, Aug 10, 2027 | Mon, Aug 16, 2027 | None |
| Q2 2027 | 2027-06-30 | Accelerated Filer (AF) | 40 days | Mon, Aug 09, 2027 | **Mon, Aug 09, 2027** | Tue, Aug 10, 2027 | Mon, Aug 16, 2027 | None |
| Q2 2027 | 2027-06-30 | Non-Accelerated Filer (NAF) | 45 days | Sat, Aug 14, 2027 | **Mon, Aug 16, 2027** | Tue, Aug 17, 2027 | Mon, Aug 23, 2027 | 2027-08-14 is Saturday; 2027-08-15 is Sunday -> rolled forward to Monday, Aug 16, 2027 |
| Q3 2027 | 2027-09-30 | Large Accelerated Filer (LAF) | 40 days | Tue, Nov 09, 2027 | **Tue, Nov 09, 2027** | Wed, Nov 10, 2027 | Mon, Nov 15, 2027 | None |
| Q3 2027 | 2027-09-30 | Accelerated Filer (AF) | 40 days | Tue, Nov 09, 2027 | **Tue, Nov 09, 2027** | Wed, Nov 10, 2027 | Mon, Nov 15, 2027 | None |
| Q3 2027 | 2027-09-30 | Non-Accelerated Filer (NAF) | 45 days | Sun, Nov 14, 2027 | **Mon, Nov 15, 2027** | Tue, Nov 16, 2027 | Mon, Nov 22, 2027 | 2027-11-14 is Sunday -> rolled forward to Monday, Nov 15, 2027 |

---

## 2027 SEC EDGAR Observed Federal Holidays

EDGAR does not accept filings on the following observed federal holidays (pursuant to 5 U.S.C. 6103(b)). When a holiday falls on a Saturday, the federal observance is the preceding Friday; when it falls on a Sunday, the federal observance is the following Monday.

| Observed Date | Weekday | Federal Holiday | Actual Date | Notes |
| :--- | :--- | :--- | :--- | :--- |
| 2027-01-01 | Friday | New Year's Day | 2027-01-01 | Observed Friday, Jan 1, 2027 |
| 2027-01-18 | Monday | Martin Luther King Jr. Day | 2027-01-18 | Third Monday in January |
| 2027-02-15 | Monday | Presidents' Day (Washington's Birthday) | 2027-02-15 | Third Monday in February |
| 2027-05-31 | Monday | Memorial Day | 2027-05-31 | Last Monday in May |
| 2027-06-18 | Friday | Juneteenth National Independence Day (Observed) | 2027-06-19 | Actual date June 19 is Saturday; observed Friday, June 18 |
| 2027-07-05 | Monday | Independence Day (Observed) | 2027-07-04 | Actual date July 4 is Sunday; observed Monday, July 5 |
| 2027-09-06 | Monday | Labor Day | 2027-09-06 | First Monday in September |
| 2027-10-11 | Monday | Columbus Day | 2027-10-11 | Second Monday in October |
| 2027-11-11 | Thursday | Veterans Day | 2027-11-11 | Fixed date; Thursday |
| 2027-11-25 | Thursday | Thanksgiving Day | 2027-11-25 | Fourth Thursday in November |
| 2027-12-24 | Friday | Christmas Day (Observed) | 2027-12-25 | Actual date Dec 25 is Saturday; observed Friday, Dec 24 |
| 2027-12-31 | Friday | New Year's Day 2028 (Observed) | 2028-01-01 | Actual date Jan 1, 2028 is Saturday; observed Friday, Dec 31, 2027 (5 U.S.C. 6103(b)) |

---

## Form 12b-25 (NT 10-K / NT 10-Q) Late Filing Rules

When a public issuer cannot file a periodic report on time, it must submit Form 12b-25 (tagged `NT 10-K` or `NT 10-Q` on EDGAR) no later than **one business day** after the original statutory due date. Filing Form 12b-25 grants a one-time automatic grace period provided the complete periodic report is submitted within the statutory extension window:

| Periodic Form | EDGAR Notice Tag | Form 12b-25 Submission Deadline | Extension Window |
| :--- | :--- | :--- | :---: |
| Form 10-K (Annual) | `NT 10-K` | Next business day after original due date | 15 calendar days |
| Form 10-Q (Quarterly) | `NT 10-Q` | Next business day after original due date | 5 calendar days |

Key items analysts inspect in Form 12b-25 filings:

- **Part III (Narrative):** Reasons the filing could not be completed without unreasonable effort or expense — routinely discloses ICFR material weakness evaluations, audit committee reviews, pending restatements (Item 4.02 risk), debt covenant waivers, or going-concern liquidity negotiations.
- **Part IV Item (3):** Affirmative indication of whether a significant change in results of operations from the corresponding period for the last fiscal year is anticipated to be reflected in the earnings statements.

Extended due dates that fall on a weekend or federal holiday roll forward to the next business day. See the full [Form 12b-25 Late Filing Guide](https://filingdrift.io/guides/form-12b-25-late-filings).

---

## Data Sources & Verification

- Statutory windows: SEC Exchange Act Forms 10-K and 10-Q General Instructions; Rule 12b-25 (17 CFR 240.12b-25).
- Weekend/holiday rollovers: SEC Exchange Act Rule 0-3 (17 CFR 240.0-3) and Regulation S-T Rule 13(a).
- Federal holidays: U.S. Office of Personnel Management (OPM) 2027 Federal Holiday Schedule (5 U.S.C. 6103(b)).
- Companion analysis guides: [2027 Form 10-K Deadlines](https://filingdrift.io/guides/2027-10-k-deadlines), [Form 12b-25 Late Filings](https://filingdrift.io/guides/form-12b-25-late-filings), and [Indexed SEC Filing Archive](https://filingdrift.io/filings).

---

*FilingDrift provides automated SEC filing extraction and factual text comparison for informational purposes only. Not investment advice. Not affiliated with the U.S. Securities and Exchange Commission.*
