# Lab 2: Tableau BI Dashboard (Track E Milestone 1)

**Author:** Quinn McCarn · **Completed:** Sep 10, 2026 · **Tool:** Tableau Desktop

| File | Description |
|---|---|
| `Part2_WOC_Dashboard.twbx` | Packaged Tableau workbook (the data is included). Three worksheets and the dashboard "WOC Capital Investments — What Is Actually Working?" |
| `screenshots/WOC_Dashboard_Screenshot.png` | Export of the finished dashboard, so reviewers can see it without Tableau |

**Visualizations**
1. **Avg ROI by Asset Type**, split by location: only High-End Skis in Park City and E-Bikes in Downtown SLC have positive average ROI.
2. **Initial Cost vs Net Profit** (scatter): almost no relationship (r = −0.06). Spending more per asset doesn't buy a better return.
3. **Revenue vs Maintenance by Location**: maintenance is about 11–13% of revenue at all three stores, so the gap is a revenue and placement problem.

## Screenshot

![WOC Capital Investments dashboard](screenshots/WOC_Dashboard_Screenshot.png)

## Consulting memo (from the Lab 2 write-up)

Consulting question: How should Wasatch Outfitters Collective (WOC) use financial data and decision support systems to evaluate capital investments and improve location-specific investment decisions?
The most important insight across the three visualizations is that asset performance at WOC is driven almost entirely by the fit between an asset type and a specific location, not by the asset type itself or by the size of the investment. Of the twelve location-and-asset combinations in the dataset, only two are profitable — High-End Skis in Park City at a 75.2% average ROI and E-Bikes in Downtown SLC at 35.9% — and those two alone produced about $1.03 million in net profit while the remaining ten combinations lost roughly $1.72 million, leaving the $11.0 million portfolio at a net loss of $692,687 with 56.8% of individual investments underwater. The scatter plot reinforces this by showing almost no relationship between what WOC spent and what it earned (a correlation of –0.06), which means the company cannot buy its way to a better return by investing more per asset. This directly addresses the consulting question, because it shows that WOC's real problem is not a lack of financial data but a lack of any system that compares performance across location and asset type together — exactly the comparison that disappears when results are kept in separate spreadsheets by store. It also explains how intuition-based capital planning went wrong: the same e-bike investment that looks obviously successful in Downtown SLC destroys value in Park City and Sandy, so a manager generalizing from one store's experience will keep funding the wrong assets. In our final presentation, this dashboard becomes the evidence for the core recommendation, that WOC adopt a Financial Information System with a standardized ROI-by-location view built into the capital approval process before a fourth location is opened. We will lead with the ROI chart to establish that the problem is real and measurable, use the scatter plot to close off “we just need to spend more” as an alternative explanation, and use the revenue-versus-maintenance comparison to show that the gap is a revenue problem rather than runaway maintenance, since maintenance runs a consistent 11–13% of revenue at all three stores.
