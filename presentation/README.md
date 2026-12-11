# Final Executive Consulting Presentation

The deck is [`FinancialSkiers_WOC_Final_Presentation.pdf`](FinancialSkiers_WOC_Final_Presentation.pdf), exported from the team's Google Slides file "Financial Skiers (final project)". It has 12 slides (the assignment asks for "approximately 10 to 12"), and slides 1–11 match the slide numbers the grading rubric uses. The talk was recorded over Zoom on Dec 10, 2026 (9 min 53 s), presented by Mark Beatty and Quinn McCarn, and the recording was submitted on Canvas with the deck. Speaker notes, timing, and speakers for every slide are in [`SPEAKER_NOTES.md`](SPEAKER_NOTES.md); the same notes appear under each slide in the deck.

**Recommendation (on slide 1):** Combine WOC's asset, maintenance, and revenue spreadsheets into one data source with an ROI-by-location dashboard, and require that view in a standard capital approval process before WOC funds its fourth location.

Each row lists the rubric criterion the slide answers and the repo evidence it draws on.

| Slide | Headline | Rubric (points) | Evidence in this repo |
|---|---|---|---|
| 1 | Financial Skiers + one-sentence recommendation | B1 Problem framing (15) | n/a |
| 2 | WOC put $11M into capital in 2025 and can't see which assets pay off | B1 Problem framing (15) | Main README: $11.0M invested, $692,687 net loss, 56.8% underwater, 2 of 12 combos profitable; three root causes |
| 3 | Every stakeholder pays for not knowing which assets work, and the fourth location raises the stakes | B1 Problem framing (15) | Stakeholder pain points and gains (Finance Director, store managers, leadership, operations); +$1.03M vs. −$1.72M recalculated from all 400 records |
| 4 | Location fit, not spending, drives return: only 2 of 12 asset-and-store combos make money | B2 Data and dashboard (15) | [`lab2-tableau/screenshots/WOC_Dashboard_Screenshot.png`](../lab2-tableau/screenshots/WOC_Dashboard_Screenshot.png): three things to notice, the decision it supports, and data limits |
| 5 | Today capital is approved with no ROI check; the redesign puts one before every decision | B3 Process and solution (15) | Current vs. future process map with gaps flagged; pattern from Lab 7 (v1 as-is → v3 redesign) |
| 6 | The solution: one data source, one dashboard, and one approval workflow | B3 Process and solution (15) | Four components, each tied to a gap on slide 5; Lab 3 ROI calculator ([`04_preview_home_screen_sample_inputs.png`](../lab3-mobile-app/screenshots/04_preview_home_screen_sample_inputs.png), result 75.20%) |
| 7 | Cloud hosting fits WOC best on cost, fit, scalability, and risk | B3 Process and solution (15) | Spreadsheets vs. on-site server vs. cloud on the Lab 5 criteria; ~$27/month starter VM from [`lab5-cloud-vm/`](../lab5-cloud-vm/) |
| 8 | AI can draft each capital request's summary, if every number is verified and a person signs off | B4 AI opportunity (10) | Lab 8 Test 2 failure and fix ([`04_test2_linkedin_before_fix.png`](../lab8-ai-social-media-assistant/screenshots/04_test2_linkedin_before_fix.png) → [`07_test2_linkedin_after_fix.png`](../lab8-ai-social-media-assistant/screenshots/07_test2_linkedin_after_fix.png)); four oversight and escalation rules |
| 9 | Three risks come with one shared data source; each has a control WOC can afford | B5 Cybersecurity and governance (10) | Risk register (likelihood, impact, control, owner) from the Lab 9 investigation: [`WOC_Risk_Register.md`](../lab9-cybersecurity-incident/WOC_Risk_Register.md) |
| 10 | Our working prototype puts the check before the vote; we built it with AI in three iterations | B6 Prototype demo (10) | Screen-capture demo [`Lab7_Prototype_Demo.mp4`](../lab7-web-app/Lab7_Prototype_Demo.mp4) of [`lab7-web-app/index_v3.html`](../lab7-web-app/index_v3.html); prompts in [`PROMPT_LOG.md`](../lab7-web-app/PROMPT_LOG.md); backup screenshot [`v3_compliance_fail.png`](../lab7-web-app/screenshots/v3_compliance_fail.png) |
| 11 | Roll out in three phases, each with an owner and a measurable target | B7 Roadmap (5) | [`IMPLEMENTATION_ROADMAP.md`](IMPLEMENTATION_ROADMAP.md): 30 days / 60–90 days / 6–12 months with actions, owners, metrics, and the store-manager adoption challenge |
| 12 | Thank you / questions | B8 Communication (5, whole talk) | n/a |

To see the prototype working, watch [`lab7-web-app/Lab7_Prototype_Demo.mp4`](../lab7-web-app/Lab7_Prototype_Demo.mp4) (65 seconds, captioned: request form, pipeline, a limit breach caught before the vote, the largest compliant size, and the decision memo), or open `lab7-web-app/index_v3.html` in any browser. It needs no install or server.
