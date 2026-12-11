# Lab 7: AI-Built Process Improvement Web App (Track E Milestone 5 · course Milestone 7)

**Author:** Quinn McCarn · **Completed:** Oct 31, 2026 · **Tools:** HTML, Bootstrap, and client-side JavaScript, written with an AI coding assistant (Claude, in place of ChatGPT)

The example client for this lab is the Summit Ridge Student Investment Fund. Its equity research-request process works like WOC's capital-request process: requests come in, are checked against limits, go to a committee decision, and are handed off. The main README explains how it carries over to WOC.

| File | Description |
|---|---|
| `index_v1.html` | Draft 1, the as-is process. Ideas go by email, limits are checked only after the vote, and the vote is a show of hands |
| `index_v2.html` | Draft 2, the improved process. Validated online request form, live duplicate check, automatic routing, and a searchable pipeline tracker saved in the browser |
| `index_v3.html` | Draft 3, the innovative process. Pre-decision compliance and position-sizing check, weighted committee scorecard with quorum rules, decision memo, process dashboard with SLA alerts, stage history, and CSV export |
| `screenshots/` | 18 screenshots of each version and its key features (`v1_*`, `v2_*`, `v3_*`) |
| `PROMPT_LOG.md` | The prompts used to build each version, response summaries, and fixes made after testing |
| `Lab7_Prototype_Demo.mp4` | A 65-second captioned screen capture of `index_v3.html` working: a request is submitted and tracked, the compliance check flags a sector-limit breach before the vote, "Use largest compliant size" fixes it, and the committee vote produces a decision memo |
| `Lab7_Process_Improvement_Evidence.pdf` | The full Lab 7 report: process overview, as-is vs. redesigned comparison, improvement analysis, screenshots, AI conversation evidence, and reflection |

**To see it work,** watch [`Lab7_Prototype_Demo.mp4`](Lab7_Prototype_Demo.mp4), or open `index_v3.html` in any browser. There's no install or server; requests are saved in the browser.

## Screenshots

All 18 are in [`screenshots/`](screenshots/). The key ones:

| Version | Screenshot |
|---|---|
| v1, as-is (email intake) | ![v1 full page](screenshots/v1_full.png) |
| v2, form validation | ![v2 form validation](screenshots/v2_form_validation.png) |
| v2, pipeline tracker | ![v2 pipeline](screenshots/v2_pipeline.png) |
| v3, compliance check fails before the vote | ![v3 compliance fail](screenshots/v3_compliance_fail.png) |
| v3, weighted committee scorecard | ![v3 committee](screenshots/v3_committee.png) |
| v3, process dashboard with SLA alerts | ![v3 dashboard](screenshots/v3_dashboard.png) |
