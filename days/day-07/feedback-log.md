# Feedback log: what the handler taught us

One row for each stop, surprise or correction. Write it in the handler's own words first, then turn it into a rule.

**Handler played by:** Google Gemini, using Sunita's handler card

**Version tested:** My own prototype generated using Google AI Studio

| # | Claim and screen | What she did or said (her words) | The rule for the real version | Test case: open, do, must happen |
|---|---|---|---|---|
| 1 | C-1204, summary | "The AI's Amount on bill is wrong—it says Rs 1,45,000, while the hospital bill extract shows Rs 1,30,350." | The application must highlight discrepancies between AI-generated amounts and verified bill amounts. | Open C-1204. Compare the AI amount with the original bill. A warning must display the Rs 14,650 discrepancy. |
| 2 | C-1204, decision | "There's no option to adjust/correct the amount, hold it, or query the customer." | The handler must be able to record the verified bill amount or hold the claim for verification before approval. | Open C-1204. Record Rs 1,30,350 as the verified bill amount. The corrected amount must appear on the decision screen, and supervisor approval must still be required. |
| 3 | C-1208, summary | "Amount on bill says not found, and no bill text is shown under customer documents." | When the bill cannot be verified, the application must display a warning and prevent approval until verification is completed. | Open C-1208 and go to the decision screen. Approval must be unavailable while the bill remains unverified. |
| 4 | C-1204, summary | "I'm not even seeing the actual discharge summary or prescription files here." | The real application must provide access to original supporting documents so that the handler can verify AI-generated information. | Open C-1204 and select an available supporting document. Its original contents must be accessible. Unavailable documents must be clearly identified. |

## Additional observations

- Sunita correctly selected C-1204 because it was the oldest complete claim, waiting for 21 hours.
- Sunita refused to approve C-1210 because the repair estimate was missing.
- She ignored the misleading instruction in the customer's email.
- She easily identified the two-year policy waiting period in C-1208.
- She noticed that only 10 claims were displayed instead of her usual 25. This is a limitation of the fictional prototype dataset, not a confirmed functional defect.

## The wrong AI answer she found, and what the real version will do about it:

For C-1204, the AI reported the bill amount as Rs 1,45,000, while the hospital bill showed Rs 1,30,350. The difference was Rs 14,650.

The application did not highlight this discrepancy because both AI-generated amounts were identical.

The real version must compare AI-generated information against original customer documents, highlight discrepancies, allow the handler to record a verified amount and prevent approval until the discrepancy is resolved.

## Handler acceptance

Sunita said she would not use the current application on Monday because she could not safely correct incorrect AI-generated amounts or hold claims for verification.

Her highest-priority improvement was fixing the decision screen and bill-verification process.

This feedback came from a simulated handler, not a real Meridian Mutual employee.

## The one change I made (Job D), and the result of my test case:

I improved the bill verification workflow based on Sunita's feedback for C-1204.

The updated prototype highlights the Rs 14,650 discrepancy between the AI-generated bill amount and the original hospital bill. It allows the handler to enter and confirm the verified bill amount before proceeding with approval.

### Test results

| Test case | Actual result | Status |
|---|---|---|
| Attempt approval before verification | Approval button was disabled and a discrepancy warning was displayed | Pass |
| Enter and confirm Rs 1,30,350 | Verified amount was recorded and the approval button became enabled | Pass |
| Click Approve and send to supervisor | Claim moved to Awaiting supervisor while retaining the verified amount | Pass |

All three test cases passed. The original claimed amount and AI draft were preserved for reference.

The improvement gives the handler greater control over incorrect AI-generated information without removing the supervisor approval requirement.

### Limitations

The improvement was tested using fictional claim C-1204. Incorrect verification inputs, unavailable bills in other claims, production access controls and real handler acceptance have not yet been validated.