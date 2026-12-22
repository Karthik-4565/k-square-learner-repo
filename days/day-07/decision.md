# Decision: commit, change or stop

## 1. My recommendation

**CHANGE** — The prototype demonstrates potential to reduce claims processing time, but bill verification, safety controls and real handler acceptance must be validated before investing in production.

## 2. What the handler showed us

**Two things that worked:**

- The handler easily identified the oldest complete claim without wasting time on incomplete claims.
- The handler identified missing documents and policy waiting-period restrictions and refused inappropriate approvals.

**The one thing that must change first:**

The handler must be able to verify and correct incorrect AI-generated bill amounts before approving a claim.

This improvement was implemented for C-1204, and all three prototype verification tests passed.

## 3. Three checks before we spend money

- **Business priority:** Ask the COO whether faster claims handling is among Meridian Mutual's top five business priorities.
- **Decision authority:** Confirm with the COO and compliance team whether the supervisor approval rule can be changed.
- **Real bottleneck:** Claims without missing documents take an average of 193 minutes, consisting of 77 minutes of work (40%) and 116 minutes of waiting (60%). Removing unnecessary retyping and supervisor approval addresses part of this delay.

## 4. The outcome statement

**Reduce average claims processing time from 193 minutes to 140 minutes for claims without missing documents by the end of a three-month pilot, without increasing incorrect approvals, payment errors or policy violations.**

### Estimated time reduction

| Measure | Minutes |
|---|---:|
| Current average processing time | 193 |
| Remove unnecessary data entry | -17 |
| Remove supervisor approval for claims of Rs 1 lakh or less | -41 |
| Estimated processing time | 135 |
| Proposed target with a safety margin | 140 |

The proposed target represents approximately a 27.5% reduction in processing time.

This is an estimate based on Day 6 process analysis, not a measured improvement from the prototype.

## 5. What the first real version must do

1. Highlight discrepancies between AI-generated bill amounts and original documents, and allow handlers to record verified amounts.
2. Prevent approval when required documents are missing or bill amounts remain unverified.
3. Require supervisor approval for claims above Rs 1 lakh and retain human responsibility for every claim decision.

## 6. What is not built yet

- Real customer data and document storage.
- Live AI extraction and verification of customer documents.
- Permanent database storage and claim status updates.
- User authentication and role-based access controls.
- Actual customer emails and missing-document requests.
- Finance integration and payment processing.
- Permanent audit records of claim decisions.
- Integration with existing insurance systems.

The prototype uses 10 fictional claims and simulated workflows. Testing was conducted with an AI playing Sunita, not a real claims handler. The improved bill verification workflow was tested only for C-1204.