# WOC Capital Investment Decision Support: Team Financial Skiers

**IS 3060-004, Fall 2026 · KPMG-Sponsored IS Consulting Challenge · Group 9**
**Project track:** Track E, Financial Analytics & Decision Support
**Client:** Wasatch Outfitters Collective (WOC), an outdoor recreation retailer with three stores: Downtown SLC, Sandy, and Park City

| Team member | Role | GitHub |
|---|---|---|
| Arden Fennimore | Project Manager / Designer | `ardenfennimore` |
| Mark Beatty | Writer | `MarkBeatty831` |
| Quinn McCarn | Researcher / Editor | `qmccarn` |

---

## Consulting question

> How should Wasatch Outfitters Collective (WOC) use financial data and decision support systems to evaluate capital investments and improve location-specific investment decisions?

## The WOC problem

WOC cannot tell which of its capital purchases are making money. In 2025 it made 400 capital investments worth about **$11.0 million** across e-bikes, guided tour vans, high-end skis, and store remodels. As a portfolio they **lost $692,687**, and **56.8%** of the individual investments are underwater.

The data to explain this exists, but it lives in separate spreadsheets: purchase cost in one, maintenance in another, revenue in a third. Nobody can compare performance by asset type and by location together. That comparison is exactly the one that matters:

- Only **2 of the 12** location-and-asset combinations are profitable: **High-End Skis in Park City** (75.2% average ROI) and **E-Bikes in Downtown SLC** (35.9%). Together they earned about $1.03M, while the other ten combinations lost about $1.72M.
- The same asset can create value at one store and destroy it at another. E-bikes win Downtown and lose in Park City and Sandy. Premium skis win in Park City and lose Downtown.
- Spending more per asset does not help. The correlation between initial cost and net profit is −0.06.
- Maintenance runs about 11–13% of revenue at every store, so the gap comes from revenue and asset placement, not runaway maintenance.

Capital decisions are therefore made on store managers' intuition. WOC is now planning a **fourth location**, its largest investment yet, and would make it with the same process.

**Stakeholders:**
- Finance Director: rebuilds each asset's history by hand.
- Store Managers: can only argue from experience when requesting equipment.
- Executive Leadership: lacks evidence for allocation decisions.
- Operations Managers: must balance day-to-day needs against long-term returns.

## Recommendation

> **WOC should combine its asset, maintenance, and revenue spreadsheets into one data source that feeds an executive ROI-by-location dashboard, and build that view into a standardized capital approval process, so leadership can compare returns by asset type and by location before approving spending on the fourth location.**

---

## Repository map

Each folder holds one course lab artifact, committed as evidence for the final recommendation.

| Folder | Course lab / milestone | Artifact | What it shows | Used in deck |
|---|---|---|---|---|
| [`lab2-tableau/`](lab2-tableau/) | Lab 2: Tableau BI (Track E Milestone 1; course Milestone 2) | `Part2_WOC_Dashboard.twbx`, `screenshots/`, consulting memo | The WOC dashboard "WOC Capital Investments: What Is Actually Working?": average ROI by asset type and location, initial cost vs. net profit, revenue vs. maintenance by location | Problem framing and dashboard evidence |
| [`lab3-mobile-app/`](lab3-mobile-app/) | Lab 3: Thunkable mobile app (Track E Milestone 3) | Thunkable project links, consulting memo, app screenshots | ROI Calculator prototype: a manager enters asset cost and expected revenue and gets an ROI before requesting capital | Solution design |
| [`lab5-cloud-vm/`](lab5-cloud-vm/) | Lab 5: Google Cloud VM (course Milestone 5) | `Lab5_Cloud_VM_Submission.pdf`, `screenshots/` | Two Compute Engine VMs with a web server, and a cost vs. capability recommendation (about $27 a month for a small startup; upgrade at about 10x growth) | Cloud platform evaluation (solution design) |
| [`lab7-web-app/`](lab7-web-app/) | Lab 7: AI-built web app (Track E Milestone 5; course Milestone 7) | `index_v1–v3.html`, screenshots, `PROMPT_LOG.md`, `Lab7_Prototype_Demo.mp4` (screen capture of v3 working), `Lab7_Process_Improvement_Evidence.pdf` | An AI-coded investment request workflow that evolved from email intake (v1) to a validated request form and pipeline tracker (v2), then to a pre-decision compliance check, a weighted committee scorecard, a decision memo, and an SLA dashboard (v3) | Process map, solution design, prototype demo |
| [`lab8-ai-social-media-assistant/`](lab8-ai-social-media-assistant/) | Lab 8: AI assistant (course Milestone 8) | `Lab8_AI_Social_Media_Assistant_Evidence.pdf` | A governed AI assistant: structured inputs, a knowledge base, brand and policy guardrails, reviewer flags, four documented tests, one failure, and the instruction revision that fixed it | AI opportunity and human oversight |
| [`lab9-cybersecurity-incident/`](lab9-cybersecurity-incident/) | Lab 9: Cybersecurity crisis investigation (course Milestone 9) | Investigation workbook (evidence register, timeline, AI verification log), board decision memo, board briefing and reflection, `WOC_Risk_Register.md` | A simulated ransomware incident: separating confirmed facts from assumptions, five owned decisions with tradeoffs, and the access, session, and backup control gaps that caused it | Cybersecurity, privacy, and governance |
| [`lab10-ai-outsourcing/`](lab10-ai-outsourcing/) | Lab 10: AI strategy & outsourcing (course Milestone 10) | `AI_Prototype_and_Outsourcing_Evidence.pdf`, model screenshots, test results, Upwork candidate search | A Teachable Machine image classifier that grades returned gear as Resellable or Worn/Damaged (9/10 correct on held-out images), plus a build / buy / outsource analysis | AI prototype and sourcing |
| [`presentation/`](presentation/) | Final deliverable | `FinancialSkiers_WOC_Final_Presentation.pdf` (12-slide deck), `SPEAKER_NOTES.md`, `IMPLEMENTATION_ROADMAP.md` | The 10-minute recommendation to WOC leadership. The recorded presentation (9 min 53 s, Dec 10, 2026) was submitted on Canvas | All |

### Artifacts built for other example clients

Per the instructor's Dec 1 guidance, some labs were completed for a different example organization. This is how each one carries over to WOC:

- **Lab 7** was built for a student investment fund's research-request process. That process is itself a capital approval workflow: request intake, a check against limits *before* the decision, a scored vote, and a documented hand-off. WOC needs the same pattern for capital requests. A store manager submits a request, Finance checks it against the ROI-by-location view, and leadership approves against standard criteria. Every request is time-stamped and tracked.
- **Lab 8** built an AI drafting assistant for a pro sports team's social media. The pattern that transfers is the control design: structured inputs, a fixed output format, reviewer flags, `[VERIFY]` placeholders for unconfirmed facts, and a human who approves before anything is used. WOC could apply it to AI-drafted capital-request summaries or monthly asset-performance commentary built from the dashboard.
- **Lab 5** sized a cloud VM for a startup. WOC, with limited IT staff, can host its Financial Information System on rented cloud capacity at a known monthly cost and scale it up as the fourth location comes online.
- **Lab 9** investigated a ransomware incident at a fictional retailer. Its root causes are the risks WOC's shared financial data would face: an account that kept privileges it no longer needed, sessions that outlived a password reset, untested backups, and AI claims that hadn't been verified. They are the basis for the deck's risk register.
- **Lab 10** built a condition-grading model for returned athletic gear. WOC's rental and repair operation has the same need: grading returned rental equipment would feed accurate maintenance data into the capital dashboard. The outsourcing analysis shows how WOC, which has limited IT staff, could source that work.

### Folder naming

The Lab 2 instructions name the Tableau folder `lab1-tableau`, after the older lab numbering. It is called `lab2-tableau` here to match the course's current lab numbers.

---

## Data

The source dataset is `woc_track_e_finance.csv`, provided by the course: 400 investment records with location, asset type, initial cost, YTD revenue, YTD maintenance, net profit, and ROI percent. It is packaged inside `lab2-tableau/Part2_WOC_Dashboard.twbx`. All figures in this README were recalculated from that file.

## AI use disclosure

The lab artifacts were produced with AI assistance, as each lab required, and each report documents its own tools. Lab 7 was coded with an AI assistant (Claude was used in place of ChatGPT; see `lab7-web-app/PROMPT_LOG.md`). Lab 8 was built and tested in ChatGPT. Lab 9 used UBot, the course's AI investigation assistant, and its claims are checked in the workbook's AI Verification Log. Lab 10 used Google Teachable Machine. The Lab 7 demo clip was recorded by running `index_v3.html` in a browser with an automated script; the captions were added during recording. This README was drafted with AI assistance (Claude) from the team's lab reports and proposal, and the team reviewed it. Every figure was checked against the source data.
