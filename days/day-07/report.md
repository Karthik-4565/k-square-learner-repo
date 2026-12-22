# Day 7 field report: would a handler use it?

## 1. Summary for the COO

**Recommendation: CHANGE.**

We built a working prototype using 10 fictional insurance claims and tested it with an AI playing Sunita, a senior claims handler.

The handler easily identified the oldest complete claim, missing documents and policy waiting-period restrictions.

However, she refused to use the original prototype because she could not safely correct an incorrect AI-generated bill amount.

We improved the bill verification process and successfully completed three tests on C-1204.

Before investing in the real application, we need to validate the remaining safety controls and test the improved workflow with real claims handlers.

## 2. What we showed

- **Claims inbox:** Displays complete claims in order of waiting time and separates claims with missing documents.
- **Claim summary:** Displays AI-generated assessments alongside customer document extracts, with bill discrepancy warnings and manual verification for C-1204.
- **Claim decision:** Provides actions based on document completeness, verification status and supervisor approval requirements.

## 3. What the handler corrected

| What she said | The rule for the real version | Test case |
|---|---|---|
| "The AI's Amount on bill is wrong." | Highlight differences between AI-generated amounts and original bills. | Open C-1204 and verify that the Rs 14,650 discrepancy is displayed. |
| "There's no option to adjust/correct the amount, hold it, or query the customer." | Allow handlers to record verified amounts and prevent approval until verification is complete. | Open C-1204. Verify that approval is blocked before verification. Enter Rs 1,30,350 and confirm. Approval should become available, with supervisor approval still required. |
| "Amount on bill says not found, and no bill text is shown under customer documents." | Prevent approval when the original bill cannot be verified. | Open C-1208 and verify that approval is unavailable while the bill remains unverified. |

## 4. One wrong AI answer

For claim C-1204, the AI reported the bill amount as Rs 1,45,000, while the original hospital bill showed Rs 1,30,350. The difference was Rs 14,650.

The original prototype did not highlight this error because the AI-generated claimed amount and bill amount were identical.

We improved the prototype to display the discrepancy, allow the handler to enter the verified bill amount and block approval until verification was completed.

Three tests were performed:

- Approval was blocked before bill verification.
- Entering and confirming Rs 1,30,350 enabled the approval action.
- The verified claim successfully moved to Awaiting supervisor.

All three tests passed.

The real version must verify amounts against original customer documents, preserve the original AI answer for reference and require human confirmation before approval.

This improvement was tested only on fictional claim C-1204. Verification of unavailable bills in other claims, incorrect manual inputs, real user access controls and acceptance by actual claims handlers remain untested.

## 5. The outcome statement

Reduce average claims processing time from 193 minutes to 140 minutes for claims without missing documents by the end of a three-month pilot, without increasing incorrect approvals, payment errors or policy violations.

The Day 6 analysis showed that 77 minutes were spent working and 116 minutes were spent waiting.

Removing unnecessary retyping saves an estimated 17 minutes, and removing unnecessary supervisor approval saves approximately 41 minutes on average.

This gives an estimated processing time of 135 minutes. The proposed target of 140 minutes leaves a small safety margin and represents a potential reduction of approximately 27.5%.

These are estimated business improvements, not measured results from the prototype.