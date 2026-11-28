---
project_outline: "[[00-project/01-project-outline]]"
---

<!-- 5xl -->
# Receipt-based Shared Expense Allocation Application

Author: Yakuphan Kiris  
Neptun: JDCZNC  
Supervisor: Sári Dávid  
Project ID: 2026_SD_4

---
<!--@slide Specification summary-->

## Specification summary

**Problem**

Shared supermarket receipts include both personal and shared products. Manual splitting makes discounts, repayments, and later corrections difficult to track.

**First usable version**

- HUF supermarket receipts from Hungary
- Household groups with registered members and invitation codes
- One-off purchases with manually named participants
- Mobile receipt capture and a browser-based expense view

---
<!--@slide Main requirements-->

## Main requirements

- Users correct the extracted receipt before it affects any balance.
- Users split the receipt total equally or assign items manually.
- Manual sharing supports quantities, equal shares, percentages, and fixed amounts.
- The payer and every participant with a share approve the same receipt version.
- The application records repayments, refunds, history, duplicate warnings, and exportable summaries.

**The application uses HUF only in the first version. Bank transfers, multiple currencies, offline mode, and restaurant receipts remain outside scope.**

---
<!--@slide Group expense workflow-->

## Group expense workflow

```mermaid
flowchart LR
  A[Capture receipt] --> B[Review and correct]
  B --> C[Allocate shares]
  C --> D[Participant approval]
  D --> E[Update balances]
```

- The payer prepares the receipt and initial allocation.
- Participants can approve the version or submit a correction proposal.
- A new accepted version requires fresh approvals.
- Missing approvals keep the receipt pending and leave balances unchanged.

---
<!--@slide Financial consistency-->

## Financial consistency
<!--@set-scale 57%-->
```mermaid
flowchart LR
  E[Approved expense] --> L[Financial ledger]
  P[Confirmed repayment] --> L
  R[Approved refund] --> L
  C[Approved correction] --> L
  L --> B[Net group balances]
```

- Allocation defines each participant's responsibility.
- A repayment reduces debt only after the recipient confirms it.
- Refunds and corrections update the ledger, not a stored balance.

---
<!--@slide Initial technical proposal-->
## Initial technical proposal
<!--@set-scale 75%-->
| Area | Preferred direction | Alternative / note |
| ---- | ------------------- | ------------------ |
| Mobile | Flutter / Dart | .NET MAUI remains under evaluation |
| Web | Blazor Web App | Flutter Web remains under evaluation |
| Backend | ASP.NET Core Web API / C# | Centralises rules and permissions |
| Data | SQL Server with Entity Framework Core | Relational and transaction-based storage |
| Images | Private object storage | Database stores image metadata only |
| AI | OCR baseline plus LLM or multimodal processing | User review remains mandatory |

---
<!--@slide System architecture-->

## System architecture
<!--@set-scale 60%-->
```mermaid
flowchart LR
  M[Mobile client] --> A[ASP.NET Core API]
  W[Web client] --> A
  A --> R[Allocation and balance module]
  A --> D[(SQL Server)]
  A --> S[(Private image storage)]
  A --> X[AI integration adapter]
  X --> O[OCR and AI service]
```

- The API enforces group membership, receipt ownership, and approval permissions.
- Image storage remains private; authorised group members access receipt images through the application.
- The AI adapter cannot create approvals or financial movements.

---
<!--@slide Core data model-->

## Core data model
<!--@set-scale 40%-->
```mermaid
flowchart TB
  U[User] --> GM[Group membership]
  GM --> G[Group]
  G --> R[Receipt]
  R --> V[Receipt version]
  V --> I[Items and allocations]
  V --> A[Approvals]
  R --> F[Refunds]
  G --> P[Payments]
  I --> L[Approved ledger entries]
  P --> L
  F --> L
  L --> B[Net group balances]
```

Receipt versions preserve edit history. Approved ledger entries provide a traceable source for debts and receivables.

---
<!--@slide OCR and AI processing-->

## OCR and AI processing

```mermaid
flowchart LR
  A[Receipt image] --> B[OCR baseline]
  B --> C[Text and image regions]
  C --> D[LLM structured extraction]
  D --> E[Amount validation]
  E --> F[Editable receipt draft]
  F --> G[User review]
```

- OCR provides text and source regions from the original image.
- AI suggests structured fields such as item name, quantity, amount, and discount.
- Validation checks totals and flags uncertain or missing data.
- Evaluation compares OCR and OCR plus AI by recognition accuracy, correction effort, and entry time.

---
<!--@slide Semester 2 implementation plan-->

## Semester 2 implementation plan

```mermaid
flowchart LR
  A[Technology prototypes] --> B[Accounts and groups]
  B --> C[Manual allocation and balances]
  C --> D[Approvals, payments, refunds]
  D --> E[Receipt capture and OCR]
  E --> F[AI evaluation and final testing]
```

1. Compare the mobile and web technology alternatives with small prototypes.
2. Build and test the manual financial workflow before integrating AI.
3. Add receipt images, OCR, AI processing, duplicate warnings, exports, and reproducible evaluation data.

---
<!--@slide Open risks and next steps-->

## Open risks and next steps
<!--@set-scale 65%-->
| Risk                                                                | Response                                                             |
| ------------------------------------------------------------------- | -------------------------------------------------------------------- |
| OCR or AI extracts incorrect data                                   | Manual correction remains available; uncertain fields require review |
| AI service fails or becomes unavailable                             | Separate adapter and manual receipt entry protect existing data      |
| Rounding, refunds, or repeated approval affect balances incorrectly | Exact monetary values, transaction rules, and known-result tests     |
| Concurrent edits create conflicting versions                        | Version-specific approvals and backend concurrency checks            |
| Receipt images or group data become visible to others               | Private storage and backend authorisation checks                     |

**Next:** review the technical direction with the supervisor, prepare wireframes, validate prototypes, and begin the manual expense workflow.