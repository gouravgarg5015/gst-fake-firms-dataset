# Appendix A Codebook — Author-coded High Court orders (30)

Version: 1.2 (26 December 2026)

Companion to *Fake Firms, Real Names: Identity Fraud at India's GST Registration Gate* (Gourav Garg, Working Paper, December 2026).

## File
`appendix-a-coded-orders.csv` — 30 rows, one per coded order.

## Columns
- `id`: row number matching Appendix A in the paper.
- `case_citation_source`: case citation/docket, and source URL where publicly linked (12 of 30 rows).
- `court`, `date`, `type` (Bail/Writ): as stated in the order/report.
- `mechanism`: one primary code per order — theft (documents allegedly used without knowledge/consent), mule (holder allegedly lent identity or was induced by loan/job/payment), forged (forged documents/firms central, consent unclear), hijacked (genuine registration taken over), unstated (order does not establish route). Where mule and forged both appear, code follows the identity holder's alleged participation.
- `amount_band`: amount band (heterogeneous bases: alleged ITC, evasion, turnover, demand, syndicate total; exact amount-basis field planned for expansion). **Must not be summed.**
- `unstated`: the order/report as read does not state the item (mechanism or amount); it does not mean the item was absent in the underlying case.
- `outcome`: bail granted/denied/dismissed or writ relief, as reported. Allegations are not guilt.
- `applicant_role_note`: split by row type — writ petitioner (writs); accused (alleged misuse/operator; not identity-theft victim) for theft bail; accused (alleged mule/facilitator/nominee — verify role in order) for mule bail; accused (forged-doc/firm bail) for forged bail; accused (mechanism unstated in order extract) for unstated bail.

## Sampling limits
Convenience sample of reported English orders, 2023–2026, collected court PDFs first, then Indian Kanoon/CaseMine and legal-news summaries. Supreme Court orders, pure ITC-denial cases without a fake-supplier element, unverifiable leads and duplicates from the same FIR/syndicate excluded. Not a representative universe; mechanism shares do not estimate national fraud shares.

## Accounting
20 bail orders (#5–#24) + 4 Rule 21/SCN writs (#25–#28) + 4 identity/hijack writs (#1–#4) + 1 appeal-direction writ (#29) + 1 dismissed writ (#30) = 30.

## Flags
- #14 cited as 2025 LiveLaw (Guj) 5, FIR C.R. No. 11191011240257 of 2024; amount kept `unstated`: no order text in files read states an amount; press-reported figure not coded.
