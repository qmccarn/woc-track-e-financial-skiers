# Lab 9: Cybersecurity Crisis Investigation (course Milestone 9: Cybersecurity and Privacy Risk)

**Author:** Quinn McCarn · **Submitted:** Nov 15, 2026 · **Tool:** UBot (the course's AI investigation assistant)

"Operation Silent Shipment" is a simulated ransomware incident at **Harborview**, a fictional retailer and distributor. Everyone named in these files is fictional, and the IP addresses come from ranges reserved for documentation. As an IS consultant, the student interviews stakeholders, examines the evidence, checks the AI assistant's claims, and briefs the board on what to decide in the first four hours.

| File | Description |
|---|---|
| `Lab9_Investigation_Workbook.xlsx` | Three sheets. **Evidence Register**: 12 evidence items, each with observation, interpretation, confidence, and decision impact. **Incident Timeline**: confirmed vs. inferred events. **AI Verification Log**: UBot's claims checked against the evidence |
| `Lab9_Investigation_Workbook.md` | The same workbook as text, so it can be read on GitHub without downloading |
| `Lab9_Board_Decision_Memo.pdf` / `.docx` | One-page memo to the Board Cyber Risk Committee: situation, business impact, five decisions with owners and tradeoffs, communications, known uncertainty, and the NIST CSF link. The PDF is an export of the submitted `.docx` |
| `Lab9_Board_Briefing_and_Reflection.pdf` | A 3-minute board briefing script and the individual reflection |

**Key findings from the memo**
- **Confirmed:** ransomware encrypted four servers after an unsigned deployment job ran outside the approved maintenance window. A help desk account's login token kept working after a password change. A 2.4 GB transfer left the file server.
- **Not proven:** that data was stolen, who is responsible, and whether the attack is still spreading. The ransom note's claims are labeled as attacker assertions, and its "backups are destroyed" claim is contradicted by the backup report.
- **Five decisions, each with an owner and a tradeoff:**
  1. Revoke the account's sessions and tokens.
  2. Isolate the affected servers and preserve evidence.
  3. Run conditional manual fulfillment, at about 25% of normal throughput.
  4. Bring in the insurer, forensics, and the FBI, with no ransom contact.
  5. Test the protected backup without promising a restoration time.

## How it carries over to WOC

WOC's capital decisions will depend on one shared financial data source and a dashboard, so the risks Lab 9 exposes apply directly:

- **Over-privileged accounts:** an account kept a deployment role after its project ended.
- **Reset passwords, live sessions:** changing a password did not end the session tokens that were still in use.
- **Untested recovery:** there had been no full recovery test in 11 months.
- **Unverified AI claims:** claims were trusted before being checked against the evidence.

The controls are the same ones WOC should build into its Financial Information System:

- role-based access with regular reviews
- revoking sessions and tokens, not just resetting passwords
- tested backups
- human verification of AI-generated analysis before it reaches leadership

The deck's governance slide needs at least three WOC risks, each with likelihood, impact, and a control. Lab 9 is the evidence base for those risks.
