# Where the IT guide and the systems do not match

The IT guide has three mistakes. We found the first one together in class. Find the other two this afternoon.

For each one, write what the guide says, what you saw (with the command you ran), and what would go wrong if we trusted the guide.

## Mismatch 1: the finance amount (found in class)

- **The guide says:** The amount column in the Finance CSV file
  contains premium payments in rupees.

- **What I saw (and the command):**
  I ran:
  `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv`

  The output was:
  `MM-POL-23310,2026-27,1845000,10/06/2026,FP-88103`

  The amount is stored in paise, not rupees.
  The actual premium is Rs 18,450, not Rs 18,45,000.
  I corrected this using `int(r['amount']) // 100`
  in pull_claim.py.

- **What would go wrong if we trusted the guide:**
  The system would display premium amounts 100 times higher
  than their actual value. This could mislead claims handlers,
  trigger incorrect warnings and cause financial reporting errors.

## Mismatch 2

## Mismatch 2

- **System:** CustomerHub and PolicyMaster.

- **The guide says:** The policy start date in CustomerHub
  always matches the date in PolicyMaster.

- **What I saw (and the command):**
  I ran `python3 pull_claim.py C-1208`.

  CustomerHub returned 2021-10-01.
  PolicyMaster returned 01/10/2026.

  There is a five-year difference between the two dates.
  PolicyMaster is the authoritative source for policy details.

- **What would go wrong if we trusted the guide:**
  The handler could incorrectly assume that the 24-month
  waiting period for knee replacement had been completed
  and wrongly approve a claim worth Rs 3,40,000.
  According to PolicyMaster, only 50 days had elapsed
  between the policy start date and the incident date.

## Mismatch 3

## Mismatch 3

- **System:** PolicyMaster.

- **The guide says:** PolicyMaster allows 60 API calls
  per minute, shared across all users.

- **What I saw (and the command):**
  I ran `python3 check_limit.py`.

  Out of 15 requests, 10 succeeded and 5 were refused
  with HTTP 429 (TOO MANY CALLS. TRY LATER).

  I waited 60 seconds and repeated the test.
  Both tests produced identical results.

  The observed limit is 10 calls per minute, rather
  than the documented 60. Whether this limit is shared
  across all users was not independently verified.

- **What would go wrong if we trusted the guide:**
  Our application would be designed for six times the
  observed API capacity. Requests could fail during
  concurrent usage, interrupting claims assessment
  and increasing processing delays.
