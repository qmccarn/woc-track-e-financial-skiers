# Speaker Notes: Final Executive Consulting Presentation

These are the speaker notes from the team deck ("Financial Skiers (final project)" in Google Slides), where they also appear under each slide. The deck is 12 slides, the top of the "approximately 10 to 12 slides" range in the assignment, and slides 1-11 line up with the slide numbers the grading rubric uses. The talk runs about 10 minutes. Mark and Quinn present; Arden is credited on the title slide but does not present.

Speaking time: Mark 4:15, Quinn 5:45.

| Slide | Topic | Rubric | Speaker | Time | Running total |
|---|---|---|---|---|---|
| 1 | Title + recommendation | B1 | Mark | 0:30 | 0:30 |
| 2 | The problem | B1 | Mark | 0:45 | 1:15 |
| 3 | Who it affects and why it matters | B1 | Mark | 0:45 | 2:00 |
| 4 | Data and dashboard evidence | B2 | Mark | 1:15 | 3:15 |
| 5 | Process: before and after | B3 | Quinn | 1:00 | 4:15 |
| 6 | The solution | B3 | Quinn | 0:45 | 5:00 |
| 7 | Platform evaluation | B3 | Quinn | 0:45 | 5:45 |
| 8 | AI opportunity | B4 | Quinn | 1:00 | 6:45 |
| 9 | Cybersecurity, privacy, and governance | B5 | Quinn | 1:00 | 7:45 |
| 10 | Prototype demonstration | B6 | Quinn | 1:15 | 9:00 |
| 11 | Implementation roadmap | B7 | Mark | 0:45 | 9:45 |
| 12 | Thank you / questions | B8 | Mark | 0:15 | 10:00 |

B8 (professional communication) is scored across the whole talk: stay under time, talk to the audience rather than reading the slides, and point to the evidence on each slide. Handoffs: Mark to Quinn after slide 4, Quinn to Mark after slide 10.

## Slide 1: Title + recommendation (B1)

*SPEAKER: Mark  |  TIME: 0:30  (running total 0:30)*

We're Financial Skiers: Mark Beatty, Quinn McCarn, and our teammate Arden Fennimore. We took Track E, Financial Analytics and Decision Support.

Our recommendation in one sentence: WOC should combine its asset, maintenance, and revenue spreadsheets into one data source with an ROI-by-location dashboard, and require that view in a standard capital approval process before it funds its fourth location.

The next ten minutes show why, how, and how to roll it out safely.

## Slide 2: The problem (B1)

*SPEAKER: Mark  |  TIME: 0:45  (running total 1:15)*

In 2025 WOC put $11 million into 400 capital assets: e-bikes, guided tour vans, high-end skis, and store remodels. As a portfolio those assets lost $692,687. 227 of the 400, or 56.8%, are underwater, and only 2 of the 12 asset-and-store combinations make money.

Why? It's not a lack of data. Purchase cost, maintenance, and revenue live in three separate spreadsheets, so nobody can compare returns by asset type and by store at the same time. So approvals rest on store managers' experience, and WOC is about to make its biggest decision yet, a fourth location, the same way.

## Slide 3: Who it affects and why it matters (B1)

*SPEAKER: Mark  |  TIME: 0:45  (running total 2:00)*

That gap hurts every stakeholder differently. The Finance Director rebuilds every asset's history by hand. Store managers can only argue from experience. Leadership has no evidence to compare requests across stores. And operations managers balance daily needs against long-term returns without seeing either.

Here's why this deserves a consulting engagement. The two winning combinations earned about $1.03 million. The other ten lost about $1.72 million. The same asset wins at one store and loses at another, so where WOC puts an asset matters more than what it buys. And the fourth location will be WOC's largest capital decision yet.

## Slide 4: Data and dashboard evidence (B2)

*SPEAKER: Mark  |  TIME: 1:15  (running total 3:15)*

This is our Lab 2 Tableau dashboard, built from all 400 investment records. Three things a WOC manager should notice.

First, the top chart: the same asset type produces opposite results by store. E-bikes return 35.9% Downtown but lose money in Park City and Sandy. High-end skis return 75.2% in Park City and minus 33% Downtown.

Second, bottom left: spending more per asset doesn't buy a better return. The correlation between cost and profit is essentially zero, minus 0.06.

Third, bottom right: maintenance is a steady 11 to 13 percent of revenue at every store, so the problem is where assets go, not upkeep.

The decision this supports: check an asset's ROI at that specific store before approving it. That's exactly the comparison WOC's three spreadsheets can't produce today.

The limits, honestly: it's one year of data, a one-year ROI charges the full purchase price so long-lived assets like remodels look worse, and revenue doesn't track how many months an asset was owned. So we treat ROI as directional, not precise.

## Slide 5: Process: before and after (B3)

*SPEAKER: Quinn  |  TIME: 1:00  (running total 4:15)*

Here's the process behind those numbers. Today a manager has an idea, makes an informal request, leadership approves it on intuition, WOC buys the asset, and the results land in three spreadsheets nobody connects.

The gaps in red: no ROI estimate when the request comes in, no store comparison when the decision is made, and no feedback loop, so this year's results never inform next year's requests.

The redesign closes each gap: a request form with an ROI calculator, a Finance check against the ROI-by-location dashboard before the decision, a scored committee decision, and results that flow back into one data source.

We mapped and prototyped this pattern in Lab 7. The as-is version checked limits only after the vote; the redesign moves the check before it. That's the step WOC is missing.

## Slide 6: The solution (B3)

*SPEAKER: Quinn  |  TIME: 0:45  (running total 5:00)*

The solution has four parts, and each one closes a gap from the process map. One data source that joins cost, maintenance, and revenue for every asset fixes the scattered spreadsheets. The ROI-by-location dashboard, checked before every approval, fixes the missing store comparison. The approval workflow, which we prototyped in Lab 7, replaces approval on intuition and closes the feedback loop.

And the ROI calculator is our Lab 3 app. A manager enters an asset, its cost, and its expected annual revenue, taps Calculate, and gets an ROI before submitting anything. This example returns 75.2%, the Park City high-end skis average.

## Slide 7: Platform evaluation (B3)

*SPEAKER: Quinn  |  TIME: 0:45  (running total 5:45)*

Where should it run? We compared three options on the Lab 5 criteria: cost, fit, scalability, and risk.

Keeping spreadsheets costs nothing new, but it can't produce the combined view and it breaks with a fourth store. An on-site server means buying hardware and needs IT staff WOC doesn't have. Cloud hosting wins: in Lab 5 a starter virtual machine cost about $27 a month, there are no servers to maintain, and it can be upsized in steps as WOC grows. The main risk is depending on one vendor, which a monthly data export handles. That figure doesn't include BI software licenses.

## Slide 8: AI opportunity (B4)

*SPEAKER: Quinn  |  TIME: 1:00  (running total 6:45)*

Our AI use case is specific and bounded: AI drafts the one-page summary for each capital request from the request and the dashboard data. The value is consistency and Finance's time: every request reaches the committee in the same format.

We tested this pattern in Lab 8 and saw how it fails. In Test 2 the assistant wrote that "opportunities are limited," a claim nothing supported. For WOC that would be a summary saying "this asset pays back in a year" with no data behind it. We revised the instructions so any unverified fact becomes a VERIFY placeholder flagged for the reviewer, reran the same input, and it passed.

So before WOC relies on it: AI drafts only and never approves or scores. Every number traces to the data source. The Finance Director signs off. And large requests, missing data, or an open VERIFY flag go to a person.

(If asked: Lab 10 shows a later option, an image model that grades returned rental gear, 9 of 10 correct on test images, with a person checking low-confidence grades.)

## Slide 9: Cybersecurity, privacy, and governance (B5)

*SPEAKER: Quinn  |  TIME: 1:00  (running total 7:45)*

One shared financial data source is valuable, which also makes it a target. Our Lab 9 ransomware investigation showed how these failures actually happen: an account that kept access it no longer needed, sessions that survived a password reset, and backups nobody had tested in 11 months.

So our three top risks, in business terms. One: the wrong people see or change capital data. Medium likelihood, high impact. Control: role-based access, MFA, a quarterly access review, and ending sessions when someone leaves.

Two: bad data leads to bad approvals. Merging three stores' files makes this high likelihood and high impact. Control: a validated form, one data owner, and a monthly reconciliation.

Three: data loss or downtime. Lower likelihood, high impact. Control: daily backups with a copy that can't be altered, and a quarterly restore test.

Every control is a setting or a routine, not a big purchase, which fits WOC's size.

## Slide 10: Prototype demonstration (B6)

*SPEAKER: Quinn  |  TIME: 1:15  (running total 9:00)*

[Switch to the live demo: open lab7-web-app/index_v3.html from the repo. It runs offline in any browser. If it won't open, stay on this slide; the screenshot is the backup.]

This is the working prototype. A request comes in through a validated form. Before anything reaches the committee, the tool checks it against limits. Here it fails one, so it flags the breach and recommends the largest size that fits. For WOC, that check becomes the ROI-by-location check.

Next the committee scores the request on weighted criteria, and the tool records the decision as a memo, which is WOC's audit trail.

We built it with an AI coding assistant in three iterations: version 1 documented the as-is email process, version 2 added the form, duplicate check, and tracker, and version 3 added the pre-decision check, scorecard, memo, and dashboard. Every prompt and fix is in PROMPT_LOG.md in our repo. To be transparent, we built it for a student investment fund's request process, which is the same approval pattern WOC needs.

## Slide 11: Implementation roadmap (B7)

*SPEAKER: Mark  |  TIME: 0:45  (running total 9:45)*

We'd roll this out in three phases, each with an owner and a target. In the first 30 days, Finance merges the three stores' files into one source, publishes the dashboard, and IT turns on access controls. By 90 days, every request goes through the form with an ROI and a store comparison. By 6 to 12 months, leadership plans the fourth location's asset mix from a full year of data, with a target of getting the underwater share below 40%, down from 56.8%.

The biggest adoption risk is store managers seeing this as paperwork. So the calculator stays at three inputs, each store sees its own winners first, and the pitch is simple: this data helps you win your requests.

## Slide 12: Thank you / questions (B8)

*SPEAKER: Mark  |  TIME: 0:15  (running total 10:00)*

To recap: one data source, one dashboard, and one approval process, in place before the fourth location. Thank you. We're happy to take questions.

Likely questions and who answers:
- "Why not just hire a financial analyst?" (Quinn) An analyst still has to rebuild three spreadsheets by hand; the data source and dashboard make the comparison permanent and repeatable.
- "How reliable is one year of data?" (Quinn) Directional only; that's why the 6-12 month phase re-checks the asset mix with 12 months of clean data before the fourth location.
- "What does it cost?" (Quinn) Cloud hosting starts around $27/month in our Lab 5 sizing, plus BI licenses; the controls are settings and routines, not purchases.
- "Who owns this day to day?" (Mark) The Finance Director owns the data and sign-off; IT or a managed provider owns access and backups.
