# Meridian's systems map

## ClaimDesk

- **What it holds:** Claim ID, claim type, claimed amount, incident date, received date, claim status, customer ID and policy number.
- **Trusted source for:** Claim details and current claim status.
- **Owner (who says yes to access):** Claims Operations.
- **How we connect (ladder step and how):** Step 1 — Official API. REST API on port 8001 using `/claims/{claim_id}`. Returns JSON.
- **How fresh is the data:** Current recorded claim information, dependent on manual updates by claims handlers.
- **Does the IT guide match what you saw?** Yes, for the endpoints and claim information tested.
- **Exit plan:** Contact Claims Operations to restore API access. Use manual claim lookup until the connection is restored.

## CustomerHub

- **What it holds:** Customer name, phone number, city and copied policy information.
- **Trusted source for:** Customer identity and contact details.
- **Owner (who says yes to access):** Sales and Service.
- **How we connect (ladder step and how):** Step 1 — Official API. REST API on port 8002 using `/customers/{customer_id}`. Returns JSON.
- **How fresh is the data:** Customer records available at request time, but copied policy information may be outdated.
- **Does the IT guide match what you saw?** No. For C-1208, CustomerHub returned a policy start date of 2021-10-01, while PolicyMaster returned 01/10/2026.
- **Exit plan:** Contact Sales and Service to restore access. Use authorized manual customer lookup and continue trusting PolicyMaster for policy information.

## PolicyMaster

- **What it holds:** Policy number, product, status, start date, sum insured, covered members and waiting periods.
- **Trusted source for:** Policy validity, coverage, start dates and waiting periods.
- **Owner (who says yes to access):** Underwriting. Technical contact: Raghav Iyer.
- **How we connect (ladder step and how):** Step 1 — Official API. Read-only API on port 8003 using `/policy?no={policy_no}`. Returns XML.
- **How fresh is the data:** Policy records available at request time.
- **Does the IT guide match what you saw?** Partially. The XML response matches the guide, but the observed rate limit is 10 calls per minute instead of 60. This was verified twice.
- **Exit plan:** Queue requests, respect the observed rate limit and retry after a delay. Contact Underwriting if the API becomes unavailable. Use authorized manual policy verification when necessary.

## Finance file (from FinPay)

- **What it holds:** Policy number, payment period, premium amount, payment date and receipt number.
- **Trusted source for:** Recorded premium payments.
- **Owner (who says yes to access):** Finance.
- **How we connect (ladder step and how):** Step 3 — File drop. Read the latest CSV file from the `finance-drop` directory using Python's `csv.DictReader()`.
- **How fresh is the data:** Updated nightly at 2 AM according to the IT guide, covering payments through the previous day.
- **Does the IT guide match what you saw?** No. Premium amounts are stored in paise instead of rupees. For MM-POL-23310, the recorded amount of 1845000 represents Rs 18,450.
- **Exit plan:** Contact Finance if the file is missing, outdated or its format changes. Request payment confirmation before making a decision. Do not treat a missing record as proof of non-payment.

---

## The decision: one trusted source for each piece of data

| Piece of data | Trusted source | Why |
|---|---|---|
| Claim status | ClaimDesk | It maintains the claims workflow and recorded assessment status. |
| Customer's phone | CustomerHub | It maintains customer contact information. |
| Policy start date | PolicyMaster | It is the authoritative policy system. CustomerHub's copied date can be incorrect. |
| Premium paid | Finance (FinPay) | It maintains payment records and receipt numbers. |