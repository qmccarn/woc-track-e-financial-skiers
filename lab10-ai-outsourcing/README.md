# Lab 10: AI Prototype & Outsourcing Decision (course Milestone 10: AI Governance and Sourcing Brief)

**Author:** Quinn McCarn · **Completed:** Nov 22, 2026 · **Tools:** Google Teachable Machine, Upwork (candidate search)

The example business is a sporting-goods buyback program that grades returned shoes as **Resellable** or **Worn / Damaged**. WOC's rental and repair operation needs the same kind of condition grading for returned equipment.

| File | Description |
|---|---|
| `AI_Prototype_and_Outsourcing_Evidence.pdf` / `.docx` | Evidence report: model, test results, outsourcing search, and cost estimate |
| `screenshots/01`–`07` | Trained model, test predictions (including one error and one borderline case), accuracy and confusion matrix, share link |
| `screenshots/08`–`10` | Upwork candidate searches used for the outsourcing analysis |
| `model_details.md` | Model settings, classes, validation, and held-out test results (9/10 correct) |
| `test_results.csv`, `upwork_candidates.csv` | Raw test results and candidate list |
| `image_credits.csv` | Credits for the Creative Commons training images |

**Live model:** https://teachablemachine.withgoogle.com/models/jj2tqK4Hh/

## Screenshots

| What it shows | Screenshot |
|---|---|
| Trained model | ![Trained model](screenshots/01_trained_model_full_view.jpg) |
| Correct: Resellable (100%) | ![Resellable](screenshots/02_test_class1_Resellable_100pct.png) |
| Correct: Worn / Damaged (100%) | ![Worn](screenshots/03_test_class2_WornDamaged_100pct.png) |
| Error: clean shoe called Worn (98%) | ![Error case](screenshots/04_test_error_clean_shoe_called_worn_98pct.png) |
| Borderline: Worn (75%) | ![Borderline](screenshots/05_test_borderline_worn_75pct.png) |
| Accuracy and confusion matrix | ![Confusion matrix](screenshots/06_under_the_hood_accuracy_confusion_matrix.png) |
| Upwork search: computer vision engineers | ![Upwork 1](screenshots/08_upwork_search1_computer_vision_engineers.png) |

