# DRHP cross-check

*A showcase of a private project. The code isn't public yet.*

A tool that reads an Indian draft IPO filing (a DRHP, as filed with SEBI) and checks it two ways: against the SEBI ICDR Regulations, and against its own numbers.

A DRHP runs to 500–650 pages. The same figure (revenue, a loan balance, a share count) can appear in a dozen places, and the rules a company must meet are spread across eligibility, capital-structure and disclosure sections. Errors in it are usually small and easy to miss: a total that doesn't add up, a balance copied wrongly between two tables, a ratio computed from the wrong row.

This tool finds those errors and turns each one into a specific question a reviewer can put to the issuer, citing the page it comes from.

## What it checks

- **Eligibility.** It recomputes the main-board entry tests (net tangible assets, operating profit, net worth) from the restated financial statements. It then checks that the route the filing claims fits the numbers.
- **Promoter holding.** It works out the lowest possible post-issue promoter stake, or, when the issue is sized in rupees, the share price below which the minimum holding would be breached.
- **Internal consistency:**
  - shareholding tables add up;
  - every lettered formula printed in the document (for example "(C / F)") recomputes;
  - headline figures quoted across the document match the restated statements.
- **Related-party transactions:**
  - the summary matches the restated notes;
  - percentages recompute;
  - loan balances roll forward from period to period (opening + taken − repaid = closing).
- **Litigation:**
  - the stated materiality threshold recomputes from its own policy;
  - the contingent-liability figures match the notes;
  - creditor and case tables add up.
- **Objects of the issue:** fund-deployment tables add up across rows and years.

## How it works

- **Deterministic checks.** No language model is involved in any check. Each finding is plain arithmetic on numbers read from the document, so it can be reproduced and audited.
- **Every number is cited.** A finding quotes the exact line it used and its printed page number. The citation is matched against that page again before the finding is reported.
- **It refuses rather than guesses.** If a table row has an unexpected number of cells, a unit is unclear or a table looks only partly read, the check is reported as "could not be checked". It is never flagged on a guess.
- **Questions, not accusations.** A difference can have a legitimate reason (a narrower definition, a later event), so each flag is worded as a question for the banker.
- **Output** is a self-contained HTML report that groups findings into questions, items that couldn't be checked, notes and passes, with the working shown for each one.

## Status

- **Under active development.** It has been run on real DRHPs from different sectors, and every flag it raised was checked by hand against the source PDF.
- **Formats handled:** ₹ million / lakh / crore, Indian digit grouping, different section and statement titles, and both Offer-for-Sale and fresh-issue-only offers.
- **Tests:** 70 unit and end-to-end tests.
- **Built with:** Python standard library only, plus poppler's `pdftotext`.

## Rules used

The regulations are taken from the SEBI (Issue of Capital and Disclosure Requirements) Regulations, 2018, in SEBI's consolidated text as amended up to 21 March 2026. These include Regulations 6, 14 and 229 and the definitions in 2(1).

*Not legal or investment advice.*
