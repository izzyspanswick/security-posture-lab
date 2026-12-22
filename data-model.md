# IAM data model (fictional example)

> All names, accounts, owners and numbers in this file are invented.
> Controls and checks come from public CIS and Prowler data.

## 1. Scope
- Product: The product development, source code, build pipelines. A breach here could reach customers through shipped software.
- - Sales: Manages customer contracts, customer accounts, customer data. A breach here exposes customer information and contractual details.

| Account | Fake ID | Environment | Attack surface | Owner | Operator | IAM users | Console users | Access keys | Attached policies |
|---|---|---|---|---|---|---|---|---|---|
| prod-build | 111111111111 | Production | Product | VP Engineering | Platform team lead | 60 | 45 | 40 | 35 |
| dev-sandbox | 222222222222 | Development | Product | VP Engineering | Developer tools team | 8 | 0 | 14 | 10 |
| sales-crm | 333333333333 | Production | Sales | VP Sales Operations | IT systems manager | 12 | 10 | 4 | 8 |

## 2. Controls
## 3. Measurement record
## 4. Invented measurements
## 5. Rules
## 6. Open questions
## 7. Contrast: vendor trust
