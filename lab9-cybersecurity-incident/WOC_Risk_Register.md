# WOC Risk Register: Capital Decision Support System

The three most important risks of the recommended solution (one shared data source, an ROI-by-location dashboard, and a standard approval workflow), with controls sized for a mid-sized retailer with limited IT staff. This register is the source of slide 9 in the final deck. The risks come from what the Lab 9 ransomware investigation showed: an account that kept access it no longer needed, sessions that survived a password reset, and backups no one had tested in 11 months.

| # | Risk (in business terms) | Likelihood | Impact | Recommended control | Owner |
|---|---|---|---|---|---|
| 1 | **The wrong people see or change capital data.** More people touch one shared source, and former staff can keep access. | Medium | High | Role-based access (most people view, few edit), MFA on every account, quarterly access review, end all sessions when someone leaves | Finance Director + IT lead |
| 2 | **Bad data leads to bad approvals.** Merging three stores' spreadsheets creates duplicates and mismatched numbers. | High | High | Validated request form, one named data owner, monthly reconciliation to accounting, change log on edits | Finance Director |
| 3 | **Data loss or downtime.** Ransomware, accidental deletion, or a vendor outage. | Low–Medium | High | Daily backups with one copy that can't be altered, quarterly restore test, monthly export so decisions can continue | IT lead or managed IT provider |

Every control is a setting or a routine rather than a major purchase. The AI drafting use case (slide 8) adds its own guardrails: AI drafts only, every number traces to the data source, the Finance Director signs off, and anything unverified stays marked `[VERIFY]`.
