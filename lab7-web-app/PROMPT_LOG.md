# Lab 7 Prompt Log: AI-Assisted Prototype (index_v1 → v2 → v3)

This log is copied word for word from Section 4, "AI Conversation Evidence," of the Lab 7 report (`Lab7_Process_Improvement_Evidence.pdf`). It records the prompt behind each version of the prototype, a summary of each response, and the fixes made after testing. Rubric criterion B6 asks for "what prompts or iterations were required to build it" and says "the prompt log is committed." This file is that log.

| Version | File | What changed |
|---|---|---|
| Draft 1: as-is process | `index_v1.html` | Static page documenting the current email-based process |
| Draft 2: improved process | `index_v2.html` | Validated online request form, duplicate check, auto-routing, live pipeline tracker |
| Draft 3: innovative process | `index_v3.html` | Pre-decision compliance and sizing check, weighted committee scorecard with quorum rules, decision memo, SLA dashboard, CSV export |

To run the prototype, open any `index_v*.html` file in a browser. No server is needed, because the data lives in the browser's localStorage.

---

The assignment specifies ChatGPT; I completed it with Claude (Anthropic), the AI assistant available in my working environment (see the AI Usage Statement at the end). The prompts are tool-agnostic and can be run in ChatGPT unchanged. Drafts 1 and 2 use the lab's prompt templates filled in with this project's details; the Draft 3 prompt specifies the redesign. Response summaries are condensed.
Prompt 1: Draft 1 (As-Is Process)
PROMPT
You are a web development assistant. Create a simple, responsive, single-page website using HTML, CSS, Bootstrap, and only client-side JavaScript.
 
Organization or business area: Summit Ridge Student Investment Fund, a student-managed investment fund (finance) that manages a $1.25 million endowment portfolio for a university foundation
Business process: The equity research request process: how a student analyst's stock idea is submitted, assigned, researched, pitched, and voted on by the Investment Committee
Process users: Student analysts, sector portfolio managers, the Investment Committee, the trader, and the faculty advisor
Current process problem: Requests are sent by email or group chat with inconsistent information, the coverage list is a spreadsheet updated once a week, and fund position limits are only checked after the committee votes
 
The webpage should represent the current or basic version of this process.
 
Include:
1. A navigation bar with Home, About, and Contact links
2. A hero section explaining the organization and process
3. An "About the Process" section explaining who uses the process and why
4. A "Process Updates" or "Current Information" section
5. A footer with contact or social media links
6. A responsive Bootstrap layout
 
Use realistic content related to my chosen process. Add comments in the code to explain the main sections.
 
Provide the complete code in one file that I can save as index_v1.html.
Response summary. A single Bootstrap 5 page with a navy and gold theme: navbar, hero with a "Fund at a glance" card, user-role cards, the six current process steps (email the PM, wait for assignment, research, email the deck, show-of-hands vote, post-vote limit check and trade), an inputs/resources/outputs/customers summary, static Process Updates with the committee schedule, contact cards, and a footer. Each section is commented. Saved as index_v1.html.
Prompt 2: Draft 2 (Improved Process)
PROMPT
Using my previous webpage as the starting point, improve the business process and webpage functionality.
 
The process is: the equity research request process at Summit Ridge Student Investment Fund.
 
Implement these two process improvements:
1. An online research request form that replaces email. Required fields: analyst name, .edu email, ticker, company, sector, request type, an investment thesis of at least 40 characters, and a target committee date that must be a Thursday at least 7 days out. Add a live check that blocks a request for a ticker already in the pipeline, and route each request automatically to its sector's portfolio manager with a confirmation ID.
2. A searchable research pipeline status tracker that replaces the weekly coverage spreadsheet. Show every request with its analyst, assigned PM, status (Submitted, Assigned, In Research, Ready for Committee, Approved, Declined), and days open, with a search box, sector and status filters, and clickable status counts. New form submissions should appear immediately and be saved in the browser.
 
The improvements must make the process more efficient, effective, integrated, or easier to use.
 
Requirements:
1. Keep the site responsive using Bootstrap.
2. Add working client-side functionality using HTML, CSS, and JavaScript only.
3. Clearly label or comment the new features in the code.
4. Explain how each new feature improves the business process.
5. Do not remove the core information from Draft 1.
 
Provide the complete revised code in one file that I can save as index_v2.html.
Response summary. Kept all Draft 1 content and updated steps 1 and 2 of the process to the new online flow. Added the request form (Bootstrap validation plus custom rules for .edu email, ticker format, thesis length, and Thursday dates; live duplicate warning; sector-to-PM routing hint; success message with the new request ID) and the pipeline tracker (12 sample requests, search, filters, status chips, localStorage persistence, reset button). Both features are marked "NEW" on the page, commented in the code, and paired with a "How this improves the process" note. Saved as index_v2.html.
Revision after testing. The thesis length message did not appear because it was not placed directly after the text box; it was moved, and the duplicate warning was changed to appear while typing rather than only after clicking Submit.
Prompt 3: Draft 3 (Innovative Process)
PROMPT
Using my Draft 2 webpage as the starting point, redesign the research request process from idea to trade. Keep everything from Draft 2 and keep the site in one working HTML file that uses Bootstrap and client-side JavaScript only (no server or database; use sample data and localStorage).
 
The process being improved: the PM checks fund limits in a holdings spreadsheet only after the Investment Committee votes, the committee votes by show of hands with no common criteria, results are recorded in hand-written minutes, and nobody measures how long requests sit in each stage.
 
Add these features:
1. Pre-trade compliance and position-sizing check. Use sample fund holdings ($1.25M fund value, $90,000 cash) and the fund's policy: no position over 8%, no sector over 25%, at least 2% cash after the trade. The user picks a request from the pipeline, enters share price and shares, and sees pass/fail for each rule, a sector exposure chart, and the largest compliant size, with buttons to apply that size and to attach the result to the request. Why: it moves the limit check before the vote and connects research with portfolio management, so the committee never approves a trade that has to be resized later.
2. Committee scorecard and digital vote. For requests that are Ready for Committee, members score the pitch 1-5 on investment thesis (30%), valuation (30%), risk (20%), and catalyst (20%) and enter For/Against/Abstain counts. Require quorum (5 of 7) and an attached compliance check before a decision can be recorded; approval requires a majority For, a weighted score of at least 3.0, and a passing compliance check. Recording the decision should update the pipeline status and open a decision memo the trader can copy. Why: consistent criteria, enforced rules, and a documented hand-off to trading.
3. Process dashboard with service-level alerts. Show KPIs (open requests, requests over SLA, approval rate, average days from idea to decision), a live process map with the count at each stage, the requests that exceeded their stage's time limit (Submitted 2 days, Assigned 3, In Research 14, Ready for Committee 7), and open requests by sector team. Clicking a stage should filter the pipeline. Why: managers can find bottlenecks and measure the process.
4. In the pipeline tracker, add buttons that move a request to its next stage with a time-stamped history, a history view, and a CSV export for the faculty advisor.
 
Clearly label and comment the new features, explain on the page how each one improves process quality, and keep the layout responsive. Provide the complete code in one file I can save as index_v3.html.
Response summary. Added all four features to the Draft 2 page. The compliance check calculates position, sector, and cash weights after the trade, draws current versus post-trade sector exposure against the 25% cap, and names the binding limit (for ADBE, the Technology sector cap limits the buy to 64 shares). The scorecard computes the weighted score live, shows a checklist of every decision rule, disables recording until quorum and compliance are met, and produces a decision memo in a pop-up window. The dashboard, process map, and SLA list update whenever a request changes. Navigation gained a Dashboard link and a Workflow menu. Saved as index_v3.html.
Revisions after testing. Attaching a compliance result was resetting the "days in stage" clock, so attachments are now stored as notes rather than stage changes; and the pipeline table was too wide for a laptop screen, so the request ID now sits under the ticker and the analyst and PM share one column.
5. Reflection
My web project represents the equity research request process at a student-managed investment fund: the path a stock idea takes from an analyst's email to a committee vote and a trade. Building the Draft 1 as-is page made the weaknesses easy to see. Requests arrived as free-form emails with whatever details the analyst remembered, the coverage list was a spreadsheet updated once a week, so two analysts could research the same stock, and nobody could see where a request stood without emailing the PM. The biggest flaw was sequencing: fund position limits were checked only after the committee had already voted.
Draft 2 added an online request form and a live pipeline tracker. The form changed process structure by adding a validated intake step and a rule that routes each request to its sector PM, and it changed process resources by replacing email. The tracker was mainly a resource change, a shared system replacing a static spreadsheet, but it also broke down an information silo because analysts and PMs now see the same data.
