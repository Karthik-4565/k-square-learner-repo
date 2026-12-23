# Day 8 field report: Meridian's systems

## 1. Summary for the COO

We connected Meridian's four existing systems to display claim, customer, policy and premium information on a single page.

We automated three basic assessment checks and successfully validated them against four claims.

During integration, we discovered three differences between the IT guide and the actual systems.

These differences could cause incorrect financial information, incorrect claim decisions and processing delays.

Before building the production solution, we must agree with IT on which information sources to trust and how to work within their limitations.

## 2. The four systems, in one line each

- **ClaimDesk:** Maintains claim details, claimed amounts, received dates and assessment status.
- **CustomerHub:** Maintains customer contact details and copies of policy information.
- **PolicyMaster:** Maintains authoritative policy details, including validity, coverage, start dates and waiting periods.
- **Finance (FinPay):** Provides a nightly file containing premium payment records and receipt numbers.

Source: Meridian's IT guide and the information retrieved using `python3 pull_claim.py C-1204`.

## 3. The three mismatches, and why they matter for claims

### Mismatch 1 — Incorrect premium units

The IT guide states that Finance records premium amounts in rupees. However, the actual amounts are stored in paise.

Evidence:

`grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv`

The recorded amount was 1845000, representing a premium of Rs 18,450 rather than Rs 18,45,000.

Trusting the guide would display premium amounts 100 times higher than their actual value.

We corrected the conversion in the integration script and added a warning for suspicious premium amounts.

### Mismatch 2 — Inconsistent policy start dates

The IT guide states that CustomerHub and PolicyMaster contain matching policy start dates.

Evidence:

`python3 pull_claim.py C-1208`

- CustomerHub: 1 October 2021.
- PolicyMaster: 1 October 2026.

The five-year difference could cause a handler to incorrectly determine whether a policy's waiting period has been completed.

### Mismatch 3 — Lower system capacity

The IT guide states that PolicyMaster accepts 60 requests per minute.

Evidence:

`python3 check_limit.py`

Out of 15 requests, 10 succeeded and five were rejected with HTTP 429, meaning too many requests.

After waiting 60 seconds, we repeated the experiment and obtained identical results.

The observed capacity is 10 requests per minute, approximately 83.3% lower than documented.

Building around the documented capacity could cause frequent request failures and delays when multiple handlers use the application.

Whether this limit is shared across all users still requires confirmation from IT.

## 4. Trusted sources

We should use one authoritative source for each type of information.

| Information | Trusted source |
|---|---|
| Claim status | ClaimDesk |
| Customer contact details | CustomerHub |
| Policy start date and coverage | PolicyMaster |
| Premium payment records | Finance (FinPay) |

PolicyMaster should be trusted for policy start dates because it maintains the original policy information, while CustomerHub maintains a copy.

For claim C-1208:

- Claimed amount: Rs 3,40,000.
- Incident date: 20 November 2026.
- Authoritative policy start date: 1 October 2026.
- Required waiting period for joint replacement: 24 months.
- Actual elapsed period: 50 days.

Using CustomerHub's date would incorrectly suggest that the waiting period had been completed. This could result in an incorrect approval of a Rs 3,40,000 claim.

Our automated policy check currently verifies claim readiness, active policy status and the existence of a premium payment record.

All four validation cases produced the expected results:

| Claim | Expected | Actual |
|---|---|---|
| C-1201 | OK | OK |
| C-1202 | STOP | STOP |
| C-1203 | OK | OK |
| C-1206 | OK | OK |

However, an OK result only means that the claim can proceed to assessment. It does not confirm coverage eligibility, waiting-period completion or approval for payment.

## 5. What we still need from IT

Before building the production integration, we need:

- Confirmation that Finance amounts are stored in paise.
- Confirmation that PolicyMaster is the authoritative source for policy start dates.
- Confirmation of PolicyMaster's actual request limit and whether it is shared across users.
- Continued read-only access to the test systems during integration validation.
- Agreement on how to handle unavailable systems, outdated files and rejected requests.

We should also design the application to control request frequency and retry rejected requests safely.

No production write access is required for this stage.

The integration demonstrates that we can bring information from existing systems together without replacing them. However, the remaining limitations must be addressed before the application is ready for production.