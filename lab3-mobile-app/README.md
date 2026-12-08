# Lab 3: Mobile App Prototype in Thunkable (Track E Milestone 3)

**Author:** Quinn McCarn · **Completed:** Sep 20, 2026 · **Tool:** Thunkable

| Project | Link |
|---|---|
| Part 1: Sales Lead Tracker (practice app) | https://x.thunkable.com/copy/113bc163eca0eefaa76b4e0671459227 |
| **Part 2: WOC ROI Calculator** (the WOC prototype) | https://x.thunkable.com/copy/a1ae14903d35c1dc42b6327eb68ab17a |

**What the WOC prototype does:** On the Home screen, a store manager enters an asset name, its initial cost, and its estimated annual revenue. Tapping **Calculate ROI** opens the Results screen, which shows the ROI percentage. It turns three raw numbers into a standard, repeatable metric before a capital request is made.

## Screenshots

Captured Dec 7, 2026 from the Thunkable project (designer, blocks, and Web Preview). The sample inputs below are illustrative: a $10,000 asset expected to bring in $17,520 a year, chosen to match the Park City High-End Skis average ROI (75.2%) on the Lab 2 dashboard.

| Screen | Screenshot |
|---|---|
| Live app, Home screen with sample inputs | ![Home screen](screenshots/04_preview_home_screen_sample_inputs.png) |
| Live app, Results screen after tapping **Calculate ROI** | ![Results screen](screenshots/05_preview_results_screen_roi.png) |
| Designer: Home (Screen1) and Results (Screen2) with the component tree | ![Designer](screenshots/01_designer_home_and_results_screens.jpg) |
| Blocks, Home: **Calculate ROI** sets `roiResult` = (revenue − cost) ÷ cost × 100, rounded to 2 decimals, then opens Results | ![Home blocks](screenshots/02_blocks_home_calculate_roi.jpg) |
| Blocks, Results: when the screen opens, the label shows "ROI: " + `roiResult` + "%" | ![Results blocks](screenshots/03_blocks_results_screen.jpg) |

## Consulting memo (from the Lab 3 submission)

My app tackles a problem I kept seeing with WOC store managers: they make capital investment decisions, like buying new equipment or expanding a service line, based on gut feeling instead of a clear, repeatable financial metric. The Home screen lets a manager quickly enter an asset name, its initial cost, and its estimated annual revenue, so there's no need to pull out a spreadsheet or do manual math on the spot. The most important interaction for my consulting recommendation is the Calculate ROI button. It's the one step that turns three raw numbers into an actionable percentage using the standard ROI formula, which shows that a data-driven decision tool can be just as fast as going with your gut. The Results screen matters almost as much, since showing the ROI clearly and right away is what would actually change a manager's behavior in the moment. In my final executive presentation, I'll walk through this exact interaction, entering sample numbers and tapping Calculate ROI, as a live demo to prove the concept actually works instead of just describing it on a slide. I'll also point back to the Results screen when I make the case that replacing gut-feeling investment decisions with this kind of quick calculation is a low-cost, high-impact change our team is recommending.
