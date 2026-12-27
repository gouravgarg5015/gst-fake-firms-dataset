# GST Fake Firms Dataset

Coded dataset of 30 Indian High Court bail and writ orders on fake GST registrations created through identity theft, paid or coerced mules, forged documents, and hijacked accounts.

This dataset supports the research paper **"Fake Firms, Real Names: Identity Fraud at India's GST Registration Gate"** by Gourav Garg (SSRN Abstract ID 7867819, under review).

## Contents

- `data/coded-orders.csv` — 30 coded orders with court, date, order type, fraud mechanism, amount band, outcome, and applicant role.
- `CODEBOOK.md` — coding rules and definitions for every field.

## Key finding

Among the 13 orders where the fraud mechanism was clearly coded, 7 involved identity theft and 6 involved paid or coerced mules. Biometric checks can stop theft, but they cannot stop a person who willingly lends his own identity for money. Registration-gate prevention and deterrence therefore have to work together.

## Method and limits

Orders were collected from public court sources and coded by hand. This is a convenience sample of litigated cases, not a representative sample of all fake registrations. Mechanism coding follows what each order itself states; where an order does not state the mechanism, the field is marked `unstated`.

## Maintainer

Gourav Garg — independent researcher working on tax compliance, digital identity security, and small-business reality in India.

## Licence

Data is shared for research and policy discussion. Court orders remain public records of their respective courts.
