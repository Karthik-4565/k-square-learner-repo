Hi Farhan,

Thank you for sharing the IT guide and providing access to the test systems. While integrating the four systems, I noticed three differences.

**Finance:** The guide says amounts are in rupees, but `grep MM-POL-23310 finance-drop/premiums_paid_2026-12-22.csv` returns 1845000 for a premium of Rs 18,450. Could you confirm that amounts are stored in paise?

**CustomerHub:** Running `python3 pull_claim.py C-1208` shows a policy start date of 2021-10-01 in CustomerHub and 01/10/2026 in PolicyMaster. Can we treat PolicyMaster as the authoritative source for policy dates?

**PolicyMaster:** Running `python3 check_limit.py` twice returned 10 successful calls followed by five HTTP 429 responses, rather than the documented limit of 60 calls per minute. Could you confirm the actual shared rate limit?

We only need read-only access to the test systems until the integration validation is complete. No production write access is required.

Thank you for your support.

Regards,  
Karthik