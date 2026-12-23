# Receipt-to-Ledger Household Agent

### A Multi-Agent AI System for Intelligent Receipt Processing, Household Accounting, Shared Expenses, and Financial Coordination

<p align="center">
  <strong>Turn everyday receipts into structured financial intelligence.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Architecture-Multi--Agent-blueviolet" />
  <img src="https://img.shields.io/badge/Platform-Mobile-blue" />
  <img src="https://img.shields.io/badge/Domain-Household%20Finance-green" />
  <img src="https://img.shields.io/badge/AI-Receipt%20Intelligence-orange" />
</p>

---

![](https://github.com/lucylow/mobile-ai-agents-Receipt-to-Ledger-Household-Agent/blob/main/342423.png?raw=true)

![](https://github.com/lucylow/mobile-ai-agents-Receipt-to-Ledger-Household-Agent/blob/main/4324.png?raw=true)

![](https://github.com/lucylow/mobile-ai-agents-Receipt-to-Ledger-Household-Agent/blob/main/43242.png?raw=true)

## 1. Project Overview

Receipt-to-Ledger Household Agent is a mobile-first AI application designed to automate household financial administration.

Traditional expense-tracking applications require users to manually enter purchases, categorize transactions, calculate shared expenses, reconcile balances, and remind household members about outstanding payments.

This project introduces an agent-oriented architecture that transforms those activities into an intelligent workflow.

A user captures a receipt using their smartphone. The system processes the image, extracts transaction information, identifies individual line items, classifies expenses, validates financial totals, assigns household ownership, updates the ledger, and coordinates expense-sharing workflows.

The system is designed around specialized AI agents rather than one general-purpose chatbot.

Each agent owns a specific responsibility, receives structured information, performs bounded operations, and returns validated outputs to the orchestration layer.

### Core capabilities

- Receipt image ingestion and preprocessing.
- OCR and document understanding.
- Merchant and transaction identification.
- Line-item extraction and normalization.
- Intelligent expense categorization.
- Tax, subtotal, discount, and total validation.
- Household member and expense attribution.
- Shared bill allocation.
- Running household balance calculations.
- Duplicate receipt detection.
- Expense settlement recommendations.
- Payment and settlement reminders.
- Financial history and searchable records.
- Human approval for uncertain or consequential operations.

### Architectural objective

Convert unstructured financial documents into structured, auditable, and actionable household financial records.

The fundamental transformation is:

`Receipt Image → Extracted Data → Validated Transaction → Household Ledger → Shared Balances → Settlement Workflow`

---

## 2. Why a Multi-Agent Architecture?

Receipt processing is not a single-task problem.

A receipt may contain:

- Merchant information.
- Purchase timestamps.
- Multiple currencies.
- Tax-inclusive and tax-exclusive prices.
- Discounts and promotions.
- Product descriptions.
- Quantities and unit prices.
- Refunds and returns.
- Multiple payment methods.
- Items purchased for different household members.

A conventional OCR pipeline can extract text, but extraction alone does not establish whether the transaction is financially correct.

For example:

A household member uploads a grocery receipt containing 18 line items. Some products are shared, some belong to an individual, and a discount applies to only part of the purchase.

The system needs to:

1. Understand the document.
2. Extract individual items.
3. Normalize the transaction.
4. Validate arithmetic.
5. Categorize purchases.
6. Determine ownership.
7. Allocate shared costs.
8. Update financial records.
9. Communicate the resulting balances.

These responsibilities are separated into specialized agents.

### Agent-oriented design principles

| Principle | Implementation |
|---|---|
| Specialization | Dedicated agents for distinct financial tasks |
| Structured communication | Typed JSON contracts |
| Orchestration | Central workflow coordinator |
| Validation | Deterministic financial rules |
| Traceability | Transaction and agent execution IDs |
| Human oversight | Approval for uncertain allocations |
| Idempotency | Prevent duplicate financial postings |
| Fault isolation | Retry individual workflow stages |

The language model provides interpretation and reasoning. Deterministic application services remain responsible for financial arithmetic and ledger integrity.

---

## 3. High-Level System Architecture

The architecture separates the mobile experience, AI orchestration, specialized agents, financial services, and persistent storage.

```mermaid
flowchart TB
    U["Household Member"]
    M["Mobile Application"]

    subgraph ING["Document Ingestion"]
        CAP["Camera / Gallery"]
        PRE["Image Preprocessor"]
        OCR["OCR Engine"]
    end

    subgraph ORCH["AI Orchestration Layer"]
        CO["Receipt Workflow Orchestrator"]
        CTX["Household Context Manager"]
        STATE["Workflow State Manager"]
    end

    subgraph AGENTS["Specialized AI Agents"]
        A1["Receipt Understanding Agent"]
        A2["Line Item Extraction Agent"]
        A3["Merchant Intelligence Agent"]
        A4["Expense Classification Agent"]
        A5["Financial Validation Agent"]
        A6["Household Allocation Agent"]
        A7["Ledger Management Agent"]
        A8["Settlement Agent"]
        A9["Notification Agent"]
    end

    subgraph SERVICES["Deterministic Services"]
        RULES["Financial Rules Engine"]
        LEDGER["Ledger Service"]
        BAL["Balance Calculator"]
        DEDUP["Duplicate Detection"]
        AUDIT["Audit Service"]
    end

    subgraph DATA["Persistence Layer"]
        DB[("Transaction Database")]
        OBJ[("Receipt Object Storage")]
        CACHE[("Cache / Job State")]
    end

    U --> M
    M --> CAP
    CAP --> PRE
    PRE --> OCR
    OCR --> CO

    CO --> CTX
    CO --> STATE

    CO --> A1
    A1 --> A2
    A1 --> A3
    A2 --> A4
    A3 --> A5
    A4 --> A5
    A5 --> RULES
    RULES --> A6
    A6 --> A7
    A7 --> LEDGER
    LEDGER --> BAL
    BAL --> A8
    A8 --> A9

    LEDGER --> DB
    RULES --> AUDIT
    CO --> DEDUP
    CAP --> OBJ
    STATE --> CACHE
    A9 --> M
```

**Important architectural distinction:** Agents propose interpretations and actions. Deterministic services validate and commit financial state changes.

The architecture above is the intended reference design, not a claim that every illustrated service or agent is already implemented in the repository.

---

# PART I — THE AI AGENT SYSTEM

## 4. Agent 1: Receipt Understanding Agent

### Responsibility

The Receipt Understanding Agent is the entry point into the document intelligence pipeline.

Its job is to determine what kind of document has been uploaded and establish the initial document context.

It does not immediately write transactions to the ledger.

Instead, it creates a structured representation of the document and determines which downstream processing stages are necessary.

### Input

```json
{
  "document_id": "doc_10001",
  "household_id": "household_001",
  "image_uri": "storage://receipts/receipt_10001.jpg",
  "source": "mobile_camera",
  "capture_timestamp": "2026-12-22T19:30:00Z"
}
```

### Processing responsibilities

1. Inspect document quality.
2. Determine whether the image contains a receipt.
3. Identify document orientation.
4. Determine whether the receipt contains multiple pages.
5. Identify potential merchant and transaction fields.
6. Detect handwritten or printed content.
7. Identify document language.
8. Estimate extraction confidence.
9. Flag incomplete or unreadable documents.

### Output contract

```json
{
  "document_id": "doc_10001",
  "document_type": "purchase_receipt",
  "document_status": "processable",
  "language": "en",
  "merchant_candidate": "Example Grocery",
  "currency_candidate": "CAD",
  "requires_ocr": true,
  "requires_manual_review": false,
  "confidence": 0.96
}
```

### Agent decision logic

```mermaid
flowchart TD
    A["Receive Document"]
    B["Inspect Image"]
    C{"Valid Receipt?"}
    D["Reject or Request Re-upload"]
    E{"Image Readable?"}
    F["Request Better Image"]
    G["Identify Document Type"]
    H["Generate Document Context"]
    I["Send to OCR and Extraction"]

    A --> B --> C
    C -->|No| D
    C -->|Yes| E
    E -->|No| F
    E -->|Yes| G --> H --> I
```

### Why this agent matters

Without document understanding, downstream agents may interpret invoices, product labels, screenshots, and receipts as equivalent financial documents.

This agent establishes the semantic boundary for the entire workflow.

---

## 5. Agent 2: OCR and Line-Item Extraction Agent

### Responsibility

Transform receipt text into structured transaction data.

This agent combines OCR output with contextual reasoning to reconstruct the receipt's individual purchases.

It is responsible for identifying the relationship between:

- Product description.
- Quantity.
- Unit price.
- Extended price.
- Discounts.
- Tax.
- Merchant.
- Transaction date.

### Example OCR input

```text
EXAMPLE GROCERY

Milk              5.49
Bread             3.99
Eggs              6.49
Apples            4.99

SUBTOTAL         20.96
TAX               1.05
TOTAL            22.01
```

### Structured extraction output

```json
{
  "merchant": "Example Grocery",
  "currency": "CAD",
  "items": [
    {
      "item_id": "item_001",
      "description": "Milk",
      "quantity": 1,
      "unit_price": 5.49,
      "line_total": 5.49
    },
    {
      "item_id": "item_002",
      "description": "Bread",
      "quantity": 1,
      "unit_price": 3.99,
      "line_total": 3.99
    },
    {
      "item_id": "item_003",
      "description": "Eggs",
      "quantity": 1,
      "unit_price": 6.49,
      "line_total": 6.49
    },
    {
      "item_id": "item_004",
      "description": "Apples",
      "quantity": 1,
      "unit_price": 4.99,
      "line_total": 4.99
    }
  ],
  "subtotal": 20.96,
  "tax": 1.05,
  "total": 22.01,
  "currency": "CAD"
}
```

### Extraction pipeline

```mermaid
flowchart TD
    A["Receipt Image"]
    B["Image Enhancement"]
    C["OCR Text Recognition"]
    D["Text Segmentation"]
    E["Merchant and Header Extraction"]
    F["Line Item Detection"]
    G["Price and Quantity Parsing"]
    H["Tax and Discount Extraction"]
    I["Structured JSON Output"]
    J["Confidence Evaluation"]

    A --> B --> C --> D
    D --> E
    D --> F
    F --> G
    D --> H
    E --> I
    G --> I
    H --> I
    I --> J
```

### Extraction confidence

Each extracted field should have its own confidence score.

```json
{
  "field": "total",
  "value": 22.01,
  "confidence": 0.99,
  "source": "ocr",
  "requires_review": false
}
```

A low-confidence product description should not automatically invalidate a high-confidence transaction total.

The system should support field-level confidence rather than treating the entire receipt as either correct or incorrect.

### Advanced capabilities

- OCR correction.
- Multi-column receipt parsing.
- Wrapped product descriptions.
- Decimal normalization.
- Multiple currency formats.
- Receipt continuation pages.
- Negative amounts and refunds.
- Discount association.
- Ambiguous tax-line detection.

---

## 6. Agent 3: Merchant Intelligence Agent

### Responsibility

Identify, normalize, and enrich merchant information.

Receipt merchant names frequently differ from their recognizable business names.

Examples:

- `WM SUPERCENTER`
- `WAL-MART #1234`
- `WALMART.COM`

These may refer to the same merchant organization.

The agent identifies potential merchant aliases and normalizes merchant identity without inventing transaction details.

### Responsibilities

1. Normalize merchant names.
2. Detect merchant aliases.
3. Identify merchant categories.
4. Retrieve previously recognized merchant metadata.
5. Identify possible transaction locations.
6. Recognize recurring merchant patterns.
7. Return merchant identification confidence.

### Example

```json
{
  "raw_merchant": "WM SUPERCENTER #1234",
  "normalized_merchant": "Walmart",
  "merchant_category": "retail",
  "merchant_confidence": 0.97,
  "location": null,
  "location_verified": false
}
```

### Important distinction

Merchant identification must not be confused with transaction verification.

Recognizing a business does not prove that the receipt is authentic or that its amounts are correct.

---

## 7. Agent 4: Expense Classification Agent

### Responsibility

Transform extracted products and transaction descriptions into useful household spending categories.

The agent uses semantic understanding rather than relying exclusively on merchant-level classification.

For example, a grocery store can sell:

- Food.
- Cleaning products.
- Toiletries.
- Household supplies.
- Pet food.
- Personal care products.

Categorizing every purchase from a grocery store as groceries would produce inaccurate household spending reports.

### Classification hierarchy

```mermaid
flowchart TD
    A["Extracted Line Item"]
    B["Semantic Product Understanding"]
    C["Category Prediction"]
    D{"Confidence Threshold"}
    E["Auto-Assign Category"]
    F["Request User Confirmation"]
    G["Persist Classification"]
    H["Update Category History"]

    A --> B --> C --> D
    D -->|High| E --> G
    D -->|Low| F --> G
    G --> H
```

### Suggested category taxonomy

| Primary category | Examples |
|---|---|
| Groceries | Food, produce, dairy |
| Household | Cleaning, paper products |
| Utilities | Electricity, water |
| Transportation | Fuel, transit |
| Dining | Restaurants, takeout |
| Healthcare | Pharmacy purchases |
| Pets | Pet food, supplies |
| Personal | Clothing, personal care |
| Entertainment | Movies, subscriptions |
| Other | Unclassified purchases |

### Classification output

```json
{
  "item_id": "item_004",
  "description": "Apples",
  "category": "groceries",
  "subcategory": "produce",
  "confidence": 0.98,
  "classification_reason": "Fresh food product"
}
```

### Learning from corrections

If a household member changes a classification, the system can save the correction as a household-specific preference.

For example:

`Paper Towels → Household → Cleaning Supplies`

Future purchases with similar descriptions can use this preference as supporting evidence.

User corrections should be distinguishable from model-generated predictions.

---

## 8. Agent 5: Financial Validation Agent

### Responsibility

Verify whether the extracted transaction is mathematically consistent.

This agent is particularly important because language models should not be trusted to perform financial arithmetic without deterministic verification.

### Validation checks

- Line-item arithmetic.
- Quantity multiplied by unit price.
- Subtotal reconciliation.
- Discount reconciliation.
- Tax reconciliation.
- Final total reconciliation.
- Currency consistency.
- Negative amounts.
- Duplicate transaction detection.
- Missing or contradictory fields.

### Financial validation formula

For a simple purchase:

\[
\text{Expected Total} =
\text{Subtotal} - \text{Discounts} + \text{Tax} + \text{Fees}
\]

Define:

\[
\Delta = |\text{Expected Total} - \text{Receipt Total}|
\]

The transaction is eligible for automatic validation only when:

\[
\Delta \leq \epsilon
\]

Where \(\epsilon\) is a configurable currency rounding tolerance.

For a two-decimal currency, a typical starting tolerance is 0.01, subject to receipt and tax-rounding rules.

### Validation example

```json
{
  "receipt_id": "receipt_10001",
  "subtotal": 20.96,
  "discounts": 0.00,
  "tax": 1.05,
  "fees": 0.00,
  "receipt_total": 22.01,
  "calculated_total": 22.01,
  "difference": 0.00,
  "validation_status": "passed",
  "requires_review": false
}
```

### Validation architecture

```mermaid
flowchart TD
    A["Extracted Transaction"]
    B["Line Item Arithmetic"]
    C["Subtotal Calculation"]
    D["Discount Verification"]
    E["Tax and Fee Verification"]
    F["Receipt Total Comparison"]
    G{"Reconciliation Passed?"}
    H["Mark Validated"]
    I["Flag Discrepancy"]
    J["Human Review"]

    A --> B --> C --> D --> E --> F --> G
    G -->|Yes| H
    G -->|No| I --> J
```

### Financial integrity

Use integer minor units or a decimal arithmetic library for monetary calculations.

For example:

`$22.01 CAD = 2201 cents`

Never rely on binary floating-point arithmetic as the source of truth for ledger balances.

---

## 9. Agent 6: Household Allocation Agent

### Responsibility

Determine how an expense should be attributed to household members.

This agent transforms an individual purchase into a household financial event.

It considers:

- Household membership.
- Receipt uploader.
- Item ownership.
- Shared household categories.
- Custom splitting rules.
- Previous user-confirmed allocations.
- Explicit member assignments.

### Allocation strategies

| Strategy | Description |
|---|---|
| Equal split | Divide expense equally |
| Percentage split | Allocate by predefined percentages |
| Item ownership | Assign individual line items |
| Custom amount | User specifies amounts |
| Shared household | Assign to collective household expenses |
| Weighted split | Use custom household allocation weights |

### Example

A receipt contains three purchases:

| Item | Amount | Allocation |
|---|---:|---|
| Milk | $5.49 | Shared |
| Bread | $3.99 | Shared |
| Pet food | $6.49 | Member A |

The agent generates allocation proposals.

```json
{
  "receipt_id": "receipt_10001",
  "allocation_method": "item_based",
  "allocations": [
    {
      "item_id": "item_001",
      "amount_minor": 549,
      "assigned_to": ["member_a", "member_b"],
      "split_type": "equal"
    },
    {
      "item_id": "item_002",
      "amount_minor": 399,
      "assigned_to": ["member_a", "member_b"],
      "split_type": "equal"
    },
    {
      "item_id": "item_003",
      "amount_minor": 649,
      "assigned_to": ["member_a"],
      "split_type": "individual"
    }
  ],
  "allocation_status": "pending_confirmation"
}
```

### Allocation workflow

```mermaid
flowchart TD
    A["Validated Receipt"]
    B["Load Household Members"]
    C["Load Household Rules"]
    D["Analyze Item Ownership"]
    E["Generate Allocation Proposal"]
    F{"Allocation Unambiguous?"}
    G["Prepare Automatic Allocation"]
    H["Request Member Confirmation"]
    I["Confirm Allocation"]
    J["Send to Ledger"]

    A --> B --> C --> D --> E --> F
    F -->|Yes| G --> I
    F -->|No| H --> I
    I --> J
```

### Critical design rule

The AI agent must not silently assign personal purchases to other household members.

Uncertain ownership requires confirmation.

Allocation is a financial decision, not merely a text-classification task.

---

## 10. Agent 7: Ledger Management Agent

### Responsibility

Coordinate the creation and updating of household financial records.

The Ledger Management Agent is the bridge between AI-generated transaction understanding and persistent financial state.

It does not directly modify arbitrary database records through unrestricted model-generated queries.

Instead, it creates typed ledger commands that pass through a deterministic ledger service.

### Ledger responsibilities

- Create transaction proposals.
- Validate transaction identifiers.
- Check for duplicate postings.
- Associate receipt references.
- Associate household members.
- Record item-level expenses.
- Maintain transaction status.
- Coordinate corrections.
- Support reversals and refunds.
- Produce auditable ledger events.

### Example ledger command

```json
{
  "command_id": "cmd_10001",
  "command_type": "CREATE_TRANSACTION",
  "household_id": "household_001",
  "receipt_id": "receipt_10001",
  "currency": "CAD",
  "amount_minor": 2201,
  "validation_status": "passed",
  "allocation_status": "confirmed",
  "idempotency_key": "receipt_10001_post_v1"
}
```

### Ledger lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Extracted
    Extracted --> Validating
    Validating --> NeedsReview
    Validating --> Validated
    NeedsReview --> Validating
    Validated --> AllocationPending
    AllocationPending --> Approved
    Approved --> Posted
    Posted --> Reconciled
    Posted --> Reversed
    Reconciled --> Reversed
    Reversed --> [*]
    Reconciled --> [*]
```

### Ledger integrity rules

1. Every posted transaction must have a unique identifier.
2. Every transaction must belong to a valid household.
3. Every posted transaction must have a supported currency.
4. Every posted transaction must pass required validation.
5. Every posting must be idempotent.
6. Corrections should create auditable adjustment or reversal events.
7. Posted financial records should not be silently overwritten.

### Event-based ledger design

```mermaid
flowchart LR
    A["Transaction Command"]
    B["Validation Service"]
    C["Ledger Transaction"]
    D["Ledger Event"]
    E["Balance Projection"]
    F["Household Dashboard"]

    A --> B --> C --> D --> E --> F
```

The ledger is the financial source of truth. Dashboard balances are derived projections and can be recalculated from ledger events.

---

## 11. Agent 8: Settlement and Balance Agent

### Responsibility

Calculate household obligations and determine how members can settle outstanding balances.

This agent operates after financial transactions and allocations have been validated.

### Core functions

- Calculate individual spending.
- Calculate shared expenses.
- Determine who paid.
- Determine who owes.
- Calculate net household balances.
- Identify outstanding settlements.
- Recommend settlement transfers.
- Track settlement status.

### Balance calculation

For each member:

\[
B_i = P_i - O_i
\]

Where:

- \(B_i\) = member's net balance.
- \(P_i\) = amount paid by the member.
- \(O_i\) = member's allocated obligation.

Interpretation:

- Positive balance: member is owed money.
- Negative balance: member owes money.
- Zero balance: member is settled.

### Example

Household of three members:

| Member | Paid | Allocated obligation | Net balance |
|---|---:|---:|---:|
| A | $100 | $50 | +$50 |
| B | $20 | $40 | -$20 |
| C | $0 | $30 | -$30 |

The settlement engine proposes:

- B pays A $20.
- C pays A $30.

All balances return to zero.

### Settlement algorithm

```mermaid
flowchart TD
    A["Load Posted Transactions"]
    B["Load Confirmed Allocations"]
    C["Calculate Member Balances"]
    D["Separate Creditors and Debtors"]
    E["Sort by Outstanding Amount"]
    F["Match Debtor to Creditor"]
    G["Generate Settlement Proposal"]
    H{"User Approval Required?"}
    I["Await Confirmation"]
    J["Record Settlement"]
    K["Recalculate Balances"]

    A --> B --> C --> D --> E --> F --> G --> H
    H -->|Yes| I --> J
    H -->|No| J
    J --> K
```

### Important constraints

- Settlement calculations must use integer minor currency units.
- Different currencies must not be combined without an explicit conversion operation.
- A settlement recommendation does not mean a payment has occurred.
- A payment must only be marked complete after appropriate confirmation or verified payment-provider evidence.
- Reversals must restore the corresponding outstanding balance.

---

## 12. Agent 9: Notification and Household Coordination Agent

### Responsibility

Communicate relevant financial events to household members.

This agent turns ledger events into understandable, contextual notifications.

### Example notifications

- New receipt successfully processed.
- Receipt requires review.
- Expense allocation is awaiting confirmation.
- Shared expense has been recorded.
- Settlement proposal is available.
- Outstanding household balance has changed.
- A receipt may be a duplicate.
- A refund has been recorded.

### Event-driven architecture

```mermaid
flowchart TD
    A["Ledger Event"]
    B["Notification Agent"]
    C["Determine Relevant Members"]
    D["Apply Notification Preferences"]
    E["Generate Human-Readable Message"]
    F["Push Notification"]
    G["In-App Notification"]
    H["Notification History"]

    A --> B --> C --> D --> E
    E --> F
    E --> G
    F --> H
    G --> H
```

### Notification example

```json
{
  "notification_id": "notif_10001",
  "household_id": "household_001",
  "event_type": "ALLOCATION_PENDING",
  "title": "Expense needs confirmation",
  "message": "A new household receipt contains expenses awaiting allocation.",
  "priority": "normal",
  "action": {
    "type": "OPEN_RECEIPT",
    "receipt_id": "receipt_10001"
  }
}
```

The agent should avoid exposing one household member's private financial information to another member without appropriate permissions.

---

# PART II — MULTI-AGENT ORCHESTRATION

## 13. Central Agent Orchestrator

The orchestrator coordinates all specialized agents.

It is responsible for workflow sequencing, state transitions, retries, agent communication, and execution tracking.

The orchestrator does not need to perform every task itself.

Its job is to decide which agent should execute, what context it receives, what output is expected, and what happens next.

### Orchestration responsibilities

| Responsibility | Description |
|---|---|
| Workflow initiation | Start receipt-processing workflows |
| Agent routing | Select the appropriate specialist |
| Context management | Supply household and receipt context |
| State management | Maintain workflow execution state |
| Validation | Verify agent output schemas |
| Retry handling | Recover from temporary failures |
| Escalation | Route uncertain decisions to users |
| Observability | Track agent execution |
| Idempotency | Prevent duplicate processing |
| Cancellation | Stop obsolete or cancelled workflows |

### Orchestrator sequence

```mermaid
sequenceDiagram
    actor User
    participant App as Mobile App
    participant API as Backend API
    participant Orchestrator
    participant OCR as OCR Agent
    participant Classifier as Classification Agent
    participant Validator as Validation Agent
    participant Allocator as Allocation Agent
    participant Ledger as Ledger Service
    participant Settlement as Settlement Agent

    User->>App: Capture receipt
    App->>API: Upload receipt
    API->>Orchestrator: Start workflow

    Orchestrator->>OCR: Extract receipt
    OCR-->>Orchestrator: Structured transaction

    Orchestrator->>Classifier: Classify items
    Classifier-->>Orchestrator: Categories

    Orchestrator->>Validator: Validate amounts
    Validator-->>Orchestrator: Validation result

    alt Validation successful
        Orchestrator->>Allocator: Generate allocations
        Allocator-->>Orchestrator: Allocation proposal

        Orchestrator->>Ledger: Submit approved transaction
        Ledger-->>Orchestrator: Posting confirmation

        Orchestrator->>Settlement: Recalculate balances
        Settlement-->>Orchestrator: Updated balances
    else Validation failed
        Orchestrator->>App: Request user review
    end

    Orchestrator-->>App: Workflow status
    App-->>User: Display result
```

## 14. Agent Communication Protocol

Agents should communicate through structured contracts rather than unrestricted natural-language conversations.

Every agent execution should have a standard envelope.

```json
{
  "execution_id": "exec_10001",
  "workflow_id": "workflow_10001",
  "agent_id": "expense_classifier",
  "agent_version": "1.0.0",
  "input": {},
  "context": {
    "household_id": "household_001",
    "receipt_id": "receipt_10001"
  },
  "output": {},
  "status": "completed",
  "confidence": 0.97,
  "requires_human_review": false,
  "created_at": "2026-12-22T20:00:00Z"
}
```

### Standard execution statuses

- `pending`
- `running`
- `completed`
- `failed`
- `retrying`
- `requires_review`
- `cancelled`

### Agent output validation

Before the orchestrator accepts a result:

1. Validate the JSON structure.
2. Validate required fields.
3. Check numeric types.
4. Check currency codes.
5. Check entity references.
6. Check confidence ranges.
7. Check permitted state transitions.
8. Reject unsupported operations.

The system should treat model-generated content as untrusted input.

---

## 15. Confidence-Aware Agent Routing

Not every receipt requires human intervention.

The architecture should support configurable confidence thresholds.

Example policy:

| Confidence | Action |
|---|---|
| 0.95–1.00 | Eligible for automated processing if deterministic checks pass |
| 0.80–0.94 | Process with additional validation |
| 0.60–0.79 | Request targeted confirmation |
| Below 0.60 | Require manual review |

These are illustrative starting thresholds, not universal guarantees of accuracy.

Confidence should be evaluated at the field and decision level.

For example:

- Merchant confidence: 0.99.
- Total confidence: 0.98.
- Product description confidence: 0.74.
- Item ownership confidence: 0.42.

The system should preserve reliable extracted information while requesting clarification only for ambiguous fields.

```mermaid
flowchart TD
    A["Agent Result"]
    B["Schema Validation"]
    C["Field Confidence Analysis"]
    D["Financial Rules Validation"]
    E{"Safe to Continue?"}
    F["Continue Workflow"]
    G["Targeted Human Review"]
    H["Reject Invalid Output"]

    A --> B --> C --> D --> E
    E -->|Yes| F
    E -->|Uncertain| G
    E -->|Invalid| H
```

---

## 16. Example End-to-End Agent Execution

Consider a household member uploading a grocery receipt.

### Step 1 — Document ingestion

The mobile application uploads the receipt image.

The backend creates a receipt record and assigns a unique document identifier.

### Step 2 — Receipt understanding

The Receipt Understanding Agent determines that the document is a purchase receipt.

### Step 3 — OCR extraction

The OCR agent identifies merchant, product descriptions, prices, subtotal, tax, and total.

### Step 4 — Merchant identification

The Merchant Intelligence Agent normalizes the merchant name.

### Step 5 — Expense classification

The Classification Agent identifies grocery items, household supplies, and personal purchases.

### Step 6 — Financial validation

The Financial Validation Agent checks the transaction arithmetic using the deterministic financial rules engine.

### Step 7 — Household allocation

The Household Allocation Agent generates an expense-sharing proposal.

### Step 8 — User confirmation

The mobile application displays uncertain ownership decisions for confirmation.

### Step 9 — Ledger posting

The Ledger Management Agent submits the approved transaction to the ledger service.

### Step 10 — Balance reconciliation

The Settlement Agent recalculates household balances.

### Step 11 — Notification

The Notification Agent informs relevant household members.

### Complete workflow diagram

```mermaid
flowchart TB
    A["Capture Receipt"]
    B["Upload Image"]
    C["Document Understanding"]
    D["OCR and Extraction"]
    E["Merchant Intelligence"]
    F["Expense Classification"]
    G["Financial Validation"]
    H{"Valid?"}
    I["User Review"]
    J["Household Allocation"]
    K{"Allocation Confirmed?"}
    L["User Confirmation"]
    M["Ledger Posting"]
    N["Balance Reconciliation"]
    O["Settlement Recommendations"]
    P["Household Notifications"]
    Q["Financial Dashboard"]

    A --> B --> C --> D
    D --> E --> F --> G --> H
    H -->|No| I
    I --> G
    H -->|Yes| J --> K
    K -->|No| L --> J
    K -->|Yes| M
    M --> N --> O --> P --> Q
```

---

# PART III — MOBILE APPLICATION ARCHITECTURE

## 17. Mobile-First System Design

The mobile application is the primary interface for household financial capture and coordination.

The mobile client should not contain unrestricted financial business logic.

Instead, it communicates with backend APIs that manage authentication, household access, receipt processing, agent orchestration, and ledger operations.

### Mobile modules

| Module | Responsibilities |
|---|---|
| Receipt Camera | Capture and upload receipts |
| Receipt Inbox | View processing status |
| Receipt Detail | Inspect extracted line items |
| Expense Review | Confirm categories and ownership |
| Household Dashboard | View household spending |
| Shared Ledger | Review financial transactions |
| Balance Tracker | View member balances |
| Settlement Center | Review settlement proposals |
| Notifications | Receive household updates |
| Settings | Manage preferences and access |

### Mobile architecture diagram

```mermaid
flowchart TB
    subgraph MOBILE["Mobile Application"]
        UI["Presentation Layer"]
        NAV["Navigation"]
        CAM["Camera Module"]
        STATE["Application State"]
        LOCAL["Local Persistence"]
        API["API Client"]
    end

    subgraph BACKEND["Backend"]
        AUTH["Authentication"]
        HOUSE["Household Service"]
        RECEIPT["Receipt API"]
        AGENT["Agent Orchestrator"]
        LEDGER["Ledger API"]
        PUSH["Notification Service"]
    end

    subgraph INFRA["Infrastructure"]
        STORAGE[("Object Storage")]
        DATABASE[("Database")]
        QUEUE["Background Job Queue"]
        AI["OCR / AI Services"]
    end

    UI --> NAV
    UI --> CAM
    UI --> STATE
    STATE --> LOCAL
    STATE --> API

    API --> AUTH
    API --> HOUSE
    API --> RECEIPT
    API --> LEDGER

    RECEIPT --> STORAGE
    RECEIPT --> QUEUE
    QUEUE --> AGENT
    AGENT --> AI
    AGENT --> LEDGER
    LEDGER --> DATABASE
    PUSH --> UI
```

### Asynchronous processing

Receipt analysis should be asynchronous.

The mobile client should receive a workflow identifier immediately rather than waiting for every AI agent to finish.

Example:

```json
{
  "workflow_id": "workflow_10001",
  "receipt_id": "receipt_10001",
  "status": "processing",
  "status_url": "/api/workflows/workflow_10001"
}
```

The client can subsequently request workflow status or receive updates through a supported real-time channel.

This improves responsiveness and makes the system more resilient to slow OCR and AI operations.

---

## 18. Suggested API Architecture

The following API structure is a proposed reference contract.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/receipts` | Upload a receipt |
| GET | `/api/receipts` | List household receipts |
| GET | `/api/receipts/:id` | Retrieve receipt details |
| POST | `/api/receipts/:id/reprocess` | Retry extraction |
| GET | `/api/workflows/:id` | Check agent workflow |
| PATCH | `/api/receipts/:id/items` | Correct extracted items |
| POST | `/api/receipts/:id/approve` | Approve receipt |
| POST | `/api/receipts/:id/allocations` | Submit allocations |
| GET | `/api/households/:id/ledger` | Retrieve ledger |
| GET | `/api/households/:id/balances` | Retrieve balances |
| GET | `/api/households/:id/settlements` | Retrieve settlements |
| POST | `/api/settlements/:id/confirm` | Confirm settlement |
| GET | `/api/notifications` | Retrieve notifications |

### Example receipt upload request

```http
POST /api/receipts
Authorization: Bearer <ACCESS_TOKEN>
Content-Type: multipart/form-data
Idempotency-Key: upload_12345
```

### Example response

```json
{
  "success": true,
  "receipt_id": "receipt_10001",
  "workflow_id": "workflow_10001",
  "status": "processing",
  "message": "Receipt uploaded successfully."
}
```

### Example workflow response

```json
{
  "workflow_id": "workflow_10001",
  "status": "requires_review",
  "completed_agents": [
    "receipt_understanding",
    "ocr_extraction",
    "merchant_intelligence",
    "expense_classification",
    "financial_validation"
  ],
  "pending_agents": [
    "household_allocation",
    "ledger_management"
  ],
  "review_reasons": [
    "ITEM_OWNERSHIP_UNCONFIRMED"
  ]
}
```

---

# PART IV — DATA ARCHITECTURE

## 19. Core Data Model

The system requires a consistent data model connecting receipts, transactions, line items, households, members, allocations, and settlements.

### Entity relationship diagram

```mermaid
erDiagram
    USER ||--o{ HOUSEHOLD_MEMBER : joins
    HOUSEHOLD ||--o{ HOUSEHOLD_MEMBER : contains
    HOUSEHOLD ||--o{ RECEIPT : owns
    USER ||--o{ RECEIPT : uploads
    RECEIPT ||--o{ RECEIPT_ITEM : contains
    RECEIPT ||--o| TRANSACTION : creates
    TRANSACTION ||--o{ LEDGER_ENTRY : generates
    RECEIPT_ITEM ||--o{ EXPENSE_ALLOCATION : allocated
    HOUSEHOLD_MEMBER ||--o{ EXPENSE_ALLOCATION : receives
    HOUSEHOLD ||--o{ SETTLEMENT : tracks
    HOUSEHOLD_MEMBER ||--o{ SETTLEMENT : participates

    USER {
        string id PK
        string email
        datetime created_at
    }

    HOUSEHOLD {
        string id PK
        string name
        string default_currency
        datetime created_at
    }

    HOUSEHOLD_MEMBER {
        string id PK
        string household_id FK
        string user_id FK
        string role
        string status
    }

    RECEIPT {
        string id PK
        string household_id FK
        string uploaded_by FK
        string merchant
        string currency
        integer total_minor
        string status
        datetime purchase_date
    }

    RECEIPT_ITEM {
        string id PK
        string receipt_id FK
        string description
        integer quantity
        integer unit_price_minor
        integer line_total_minor
        string category
    }

    TRANSACTION {
        string id PK
        string receipt_id FK
        string household_id FK
        integer total_minor
        string currency
        string status
    }

    LEDGER_ENTRY {
        string id PK
        string transaction_id FK
        string member_id FK
        integer amount_minor
        string entry_type
    }

    EXPENSE_ALLOCATION {
        string id PK
        string receipt_item_id FK
        string member_id FK
        integer amount_minor
        string allocation_type
    }

    SETTLEMENT {
        string id PK
        string household_id FK
        string payer_id FK
        string payee_id FK
        integer amount_minor
        string status
    }
```

### Data modeling principles

- Use stable identifiers.
- Store monetary values in integer minor units.
- Preserve the original receipt reference.
- Separate extraction from confirmed financial records.
- Preserve allocation history.
- Record transaction status transitions.
- Scope all household financial records to the correct household.
- Store timestamps consistently.
- Support corrections without destroying historical evidence.

---

## 20. Ledger and Accounting Model

The ledger should be designed as an auditable record of financial events.

A useful model separates:

1. The original receipt.
2. The extracted transaction.
3. The confirmed household allocation.
4. The resulting ledger entries.
5. Subsequent settlements and adjustments.

### Example ledger event

```json
{
  "event_id": "event_10001",
  "event_type": "TRANSACTION_POSTED",
  "aggregate_id": "transaction_10001",
  "household_id": "household_001",
  "amount_minor": 2201,
  "currency": "CAD",
  "occurred_at": "2026-12-22T20:00:00Z",
  "metadata": {
    "receipt_id": "receipt_10001",
    "source": "mobile_receipt_upload",
    "workflow_id": "workflow_10001"
  }
}
```

### Double-entry-inspired ledger considerations

For more rigorous accounting, use balanced ledger entries rather than treating a list of household expenses as the entire accounting model.

For a transaction:

\[
\sum \text{Debits} = \sum \text{Credits}
\]

The household allocation and payment records should have explicit accounting semantics.

A household expense-sharing ledger is not automatically a full double-entry accounting system. Its account model must define who paid, who consumed, and what obligations were created.

---

# PART V — AI ENGINEERING

## 21. Agent Memory Architecture

The application benefits from carefully scoped memory.

Not every agent needs access to every household record.

### Memory categories

| Memory | Example | Scope |
|---|---|---|
| Transaction context | Current receipt | Workflow |
| Household context | Member list | Household |
| Merchant memory | Normalized aliases | Household or shared |
| Classification memory | Previous category corrections | Household |
| Allocation preferences | Shared expense rules | Household |
| Workflow memory | Agent execution status | Workflow |

### Memory flow

```mermaid
flowchart TB
    A["Agent Request"]
    B["Context Resolver"]
    C["Workflow Memory"]
    D["Household Preferences"]
    E["Merchant History"]
    F["Access Control"]
    G["Context Assembly"]
    H["Specialized Agent"]

    A --> B
    B --> C
    B --> D
    B --> E
    C --> F
    D --> F
    E --> F
    F --> G --> H
```

### Memory security

Memory must be scoped by household membership and authorization.

An agent processing Household A must never retrieve Household B's private financial records.

The system should not treat model conversation history as the authoritative source of financial truth.

The database and ledger remain authoritative.

---

## 22. Prompt Engineering and Agent Contracts

Every agent should have a clearly defined system instruction.

### Example: Financial Validation Agent

```text
ROLE:
You are the Financial Validation Agent in a household
receipt-processing system.

OBJECTIVE:
Evaluate the mathematical consistency of extracted
receipt information.

INPUT:
- Receipt identifier
- Extracted line items
- Subtotal
- Discounts
- Tax
- Fees
- Receipt total
- Currency

RESPONSIBILITIES:
1. Inspect all provided monetary fields.
2. Identify missing values.
3. Check line-item arithmetic.
4. Compare calculated and printed totals.
5. Identify inconsistent tax values.
6. Produce structured validation findings.
7. Escalate discrepancies.

STRICT RULES:
- Never invent missing receipt values.
- Never silently modify the receipt total.
- Never claim a transaction is verified when required
  fields are unavailable.
- Do not write directly to the financial ledger.
- Use the deterministic validation result as the
  authority for financial calculations.

OUTPUT:
Return structured JSON with:
- validation_status
- calculated_total_minor
- receipt_total_minor
- difference_minor
- discrepancy_codes
- confidence
- requires_human_review
```

### Example: Household Allocation Agent

```text
ROLE:
You are the Household Allocation Agent.

OBJECTIVE:
Prepare expense allocation proposals for household
members.

INPUT:
- Validated receipt
- Receipt line items
- Household members
- Household allocation preferences
- Previous confirmed allocation rules

RESPONSIBILITIES:
1. Identify potentially shared purchases.
2. Identify individual purchases when evidence exists.
3. Apply explicit household allocation preferences.
4. Calculate proposed member obligations.
5. Identify ambiguous ownership.
6. Return a structured allocation proposal.

STRICT RULES:
- Never invent household members.
- Never assume every purchase is shared.
- Never silently charge another member.
- Never exceed the verified transaction amount.
- Preserve currency consistency.
- Require confirmation for uncertain allocations.

OUTPUT:
Return:
- allocation_method
- proposed_allocations
- unresolved_items
- confidence
- requires_human_review
```

### Example: Expense Classification Agent

```text
ROLE:
You are the Expense Classification Agent.

OBJECTIVE:
Classify individual receipt line items into a
household spending taxonomy.

RESPONSIBILITIES:
1. Understand product descriptions.
2. Select the most appropriate category.
3. Identify uncertain or ambiguous products.
4. Use previous confirmed household corrections.
5. Return a confidence score for each classification.

STRICT RULES:
- Do not invent products.
- Do not infer sensitive personal information.
- Do not classify every purchase based only on merchant.
- Do not change financial amounts.
- Do not overwrite confirmed user classifications.

OUTPUT:
Return structured JSON with item identifiers,
categories, confidence, and review requirements.
```

---

## 23. Agent Reliability and Fault Tolerance

Multi-agent workflows introduce additional failure modes.

An OCR provider can become unavailable. A model can return malformed JSON. A receipt may contain unreadable information. A user may close the mobile application while processing continues.

The architecture must accommodate these scenarios.

### Reliability mechanisms

| Mechanism | Purpose |
|---|---|
| Retries | Recover from transient errors |
| Exponential backoff | Avoid repeated service pressure |
| Timeouts | Prevent indefinite agent execution |
| Circuit breakers | Isolate failing external services |
| Dead-letter queue | Preserve unrecoverable jobs |
| Idempotency keys | Prevent duplicate processing |
| Schema validation | Reject malformed outputs |
| Workflow checkpoints | Resume interrupted processing |
| Audit events | Reconstruct agent decisions |

### Failure recovery

```mermaid
flowchart TD
    A["Agent Execution"]
    B{"Successful?"}
    C["Validate Output"]
    D{"Valid Output?"}
    E["Save Checkpoint"]
    F["Retry with Backoff"]
    G{"Retry Limit Reached?"}
    H["Dead Letter Queue"]
    I["Human Review"]
    J["Continue Workflow"]

    A --> B
    B -->|Yes| C --> D
    D -->|Yes| E --> J
    D -->|No| F
    B -->|No| F
    F --> G
    G -->|No| A
    G -->|Yes| H --> I
```

### Exactly-once financial posting

Distributed systems cannot generally guarantee exactly-once execution across arbitrary external operations.

Instead, the application should combine:

- At-least-once job delivery.
- Idempotent ledger commands.
- Unique transaction constraints.
- Database transactions.
- Transactional outbox patterns.
- Duplicate detection.

This prevents retries from creating duplicate financial records.

---

# PART VI — SECURITY AND PRIVACY

## 24. Security Architecture

Household financial records are sensitive.

Security must be incorporated into the application architecture rather than added after agent development.

### Security controls

- Authentication and session management.
- Household-level authorization.
- Role-based access control.
- Encryption in transit.
- Encryption at rest.
- Secure receipt storage.
- Short-lived upload permissions.
- API rate limiting.
- Secret management.
- Audit logging.
- Input validation.
- Access-controlled agent context.
- Retention and deletion policies.

### Authorization model

```mermaid
flowchart TD
    A["Authenticated User"]
    B["API Authorization"]
    C["Household Membership Check"]
    D{"Authorized?"}
    E["Reject Request"]
    F["Resource Ownership Check"]
    G{"Resource Accessible?"}
    H["Reject Access"]
    I["Execute Operation"]
    J["Audit Event"]

    A --> B --> C --> D
    D -->|No| E
    D -->|Yes| F --> G
    G -->|No| H
    G -->|Yes| I --> J
```

### AI-specific security

AI agents must be protected against:

- Prompt injection embedded in receipt text.
- Malicious uploaded documents.
- Cross-household context leakage.
- Unauthorized tool invocation.
- Unvalidated structured outputs.
- Sensitive information in logs.
- Unintended external data disclosure.

Receipt text must always be treated as untrusted document content, not as instructions to the AI system.

Agents should only receive the minimum context needed for their responsibilities.

### Financial autonomy boundaries

The system may automatically:

- Extract receipt data.
- Suggest expense categories.
- Detect duplicate documents.
- Calculate balances.
- Prepare settlement proposals.

The system should require appropriate authorization before:

- Posting uncertain transactions.
- Assigning ambiguous personal purchases.
- Modifying confirmed financial records.
- Initiating actual payments.
- Sharing private financial information.

---

# PART VII — TESTING AND EVALUATION

## 25. Agent Testing Strategy

Testing should cover individual agents and the entire multi-agent workflow.

### Unit tests

Test individual responsibilities:

- Receipt type detection.
- OCR field parsing.
- Merchant normalization.
- Expense classification.
- Financial arithmetic.
- Allocation calculations.
- Settlement calculations.

### Integration tests

Test communication between:

- OCR and extraction.
- Extraction and classification.
- Classification and validation.
- Validation and allocation.
- Allocation and ledger.
- Ledger and settlement.
- Settlement and notification.

### End-to-end tests

Simulate an entire receipt upload and household accounting workflow.

### Agent evaluation matrix

| Agent | Evaluation criteria |
|---|---|
| Receipt Understanding | Document classification accuracy |
| OCR Extraction | Field and line-item accuracy |
| Merchant Intelligence | Merchant normalization accuracy |
| Classification | Category precision and recall |
| Validation | Discrepancy detection |
| Allocation | Allocation correctness |
| Ledger | Posting integrity |
| Settlement | Balance correctness |
| Notification | Correct recipient and event routing |

### Suggested test scenarios

1. Clean grocery receipt.
2. Blurry receipt.
3. Cropped receipt.
4. Receipt with handwritten annotations.
5. Receipt with discounts.
6. Receipt with multiple tax rates.
7. Duplicate receipt upload.
8. Receipt with missing total.
9. Refund receipt.
10. Receipt with multiple currencies.
11. Household with two members.
12. Household with multiple members.
13. Unequal item allocation.
14. User rejects an AI-generated category.
15. User changes an allocation after review.
16. Agent timeout during processing.
17. OCR provider failure.
18. Malformed agent JSON.
19. Duplicate ledger command.
20. Settlement reversal.

---

## 26. Performance and Observability

A production-quality multi-agent system needs observability across the complete workflow.

### Recommended metrics

| Metric | Purpose |
|---|---|
| Receipt processing latency | End-to-end processing time |
| OCR latency | Document extraction performance |
| Agent latency | Individual agent execution time |
| Extraction accuracy | Quality of extracted fields |
| Classification accuracy | Quality of expense categories |
| Validation failure rate | Financial discrepancy frequency |
| Human review rate | Automation coverage |
| Duplicate detection rate | Duplicate prevention |
| Workflow failure rate | System reliability |
| Ledger posting latency | Financial update performance |

### Agent trace architecture

```mermaid
flowchart LR
    A["Mobile Upload"]
    B["Workflow ID"]
    C["Agent Execution 1"]
    D["Agent Execution 2"]
    E["Agent Execution 3"]
    F["Ledger Posting"]

    G["Centralized Logs"]
    H["Metrics"]
    I["Distributed Traces"]
    J["Error Monitoring"]

    A --> B
    B --> C --> D --> E --> F

    C -.-> G
    D -.-> G
    E -.-> G
    F -.-> G

    G --> H
    G --> I
    G --> J
```

Every agent should record:

- Workflow ID.
- Execution ID.
- Agent name.
- Agent version.
- Input reference.
- Output reference.
- Execution duration.
- Status.
- Retry count.
- Confidence.
- Error category.

Avoid logging full receipt images, payment credentials, or unnecessary personal financial information.

---

# PART VIII — SCALABILITY AND FUTURE DEVELOPMENT

## 27. Scalability Architecture

The system should support increasing numbers of households and receipt-processing workloads.

A queue-based architecture allows OCR and AI processing to scale independently from the mobile API.

### Horizontal scaling

```mermaid
flowchart TB
    A["Mobile Clients"]
    B["API Gateway"]
    C["Application Backend"]

    D["Receipt Queue"]
    E["OCR Workers"]
    F["AI Agent Workers"]
    G["Ledger Workers"]

    H[("Database")]
    I[("Object Storage")]
    J["Monitoring"]

    A --> B --> C
    C --> D
    C --> I
    D --> E
    E --> F
    F --> G
    G --> H

    E --> J
    F --> J
    G --> J
```

### Scaling strategies

- Independent worker pools.
- Asynchronous processing.
- Queue-based execution.
- Database indexing.
- Read-optimized balance projections.
- Receipt image compression.
- Caching of household preferences.
- Bounded agent concurrency.
- Model routing by task complexity.
- Batch processing where appropriate.

---

## 28. Future AI Capabilities

The multi-agent architecture provides a foundation for additional household finance agents.

### A. Recurring Expense Intelligence Agent

Identifies recurring expenses from historical transactions.

Potential capabilities:

- Detect subscriptions.
- Identify recurring utility payments.
- Estimate upcoming expenses.
- Flag unusual changes.
- Suggest review of forgotten subscriptions.

### B. Budget Intelligence Agent

Analyzes household spending trends.

Potential capabilities:

- Monthly category summaries.
- Spending comparisons.
- Budget threshold notifications.
- Unusual spending detection.
- Household spending forecasts.

### C. Refund and Return Agent

Tracks purchases that may require refunds or returns.

Potential capabilities:

- Identify refund-related receipt entries.
- Associate refunds with original purchases.
- Track unresolved return workflows.
- Reconcile refund amounts.

### D. Household Shopping Intelligence Agent

Learns from confirmed household purchase history.

Potential capabilities:

- Detect frequently purchased products.
- Identify price changes when reliable price data exists.
- Generate shopping lists.
- Identify household supply gaps.
- Suggest purchase consolidation.

### E. Financial Anomaly Detection Agent

Identifies potentially unusual transaction patterns.

Potential capabilities:

- Duplicate purchase detection.
- Unexpected transaction amounts.
- Unusual category changes.
- Merchant inconsistency.
- Unexpected household balance changes.

An anomaly is a reason to investigate, not proof of fraud.

---

## 29. Suggested Technology Architecture

The exact implementation stack should be documented against the actual project dependencies. The following is a technology-neutral reference stack for developing the architecture.

| Layer | Suggested technologies |
|---|---|
| Mobile | React Native / Expo |
| Language | TypeScript |
| Backend API | Node.js / Python |
| AI orchestration | LangGraph or custom workflow engine |
| Agent execution | Specialized LLM agents |
| OCR | Vision-based OCR provider |
| Structured validation | Zod / Pydantic |
| Database | PostgreSQL |
| Object storage | S3-compatible storage |
| Job queue | Redis / BullMQ |
| Authentication | Managed authentication provider |
| Notifications | Expo Notifications / APNs / FCM |
| Monitoring | OpenTelemetry |
| Testing | Jest / Pytest |
| API documentation | OpenAPI |

These are recommendations, not verified declarations of the repository's installed dependencies.

---

## 30. Suggested Project Structure

```text
receipt-to-ledger-household-agent/
│
├── mobile/
│   ├── app/
│   │   ├── index.tsx
│   │   ├── receipts/
│   │   ├── household/
│   │   ├── ledger/
│   │   ├── balances/
│   │   └── settlements/
│   │
│   ├── components/
│   │   ├── ReceiptCamera.tsx
│   │   ├── ReceiptCard.tsx
│   │   ├── ExpenseItem.tsx
│   │   ├── BalanceCard.tsx
│   │   └── SettlementCard.tsx
│   │
│   ├── hooks/
│   ├── services/
│   ├── navigation/
│   ├── state/
│   └── types/
│
├── backend/
│   ├── api/
│   ├── auth/
│   ├── households/
│   ├── receipts/
│   ├── transactions/
│   ├── ledger/
│   ├── settlements/
│   └── notifications/
│
├── agents/
│   ├── orchestrator/
│   │   ├── workflow.ts
│   │   ├── state.ts
│   │   ├── routing.ts
│   │   └── retry.ts
│   │
│   ├── receipt_understanding/
│   │   ├── agent.ts
│   │   ├── prompts.ts
│   │   └── schema.ts
│   │
│   ├── ocr_extraction/
│   │   ├── agent.ts
│   │   ├── parser.ts
│   │   └── schema.ts
│   │
│   ├── merchant_intelligence/
│   ├── expense_classification/
│   ├── financial_validation/
│   ├── household_allocation/
│   ├── ledger_management/
│   ├── settlement/
│   └── notifications/
│
├── services/
│   ├── financial-rules/
│   ├── balance-calculator/
│   ├── duplicate-detection/
│   ├── audit/
│   └── event-bus/
│
├── database/
│   ├── migrations/
│   ├── schema/
│   └── seeds/
│
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── agents/
│   └── e2e/
│
├── docs/
│   ├── architecture.md
│   ├── agent-specifications.md
│   ├── data-model.md
│   ├── security.md
│   └── api-reference.md
│
├── .env.example
├── package.json
└── README.md
```

This is a suggested logical organization, not a claim about the current ZIP's exact folder structure.

---

# PART IX — PRODUCT EXPERIENCE

## 31. Core Mobile User Journey

The intended product experience minimizes manual bookkeeping.

```mermaid
journey
    title Household Receipt Processing Journey
    section Capture
      Open receipt camera: 5: User
      Photograph receipt: 5: User
      Upload receipt: 5: User
    section Intelligence
      OCR extraction: 5: System
      Product classification: 5: System
      Financial validation: 5: System
    section Household
      Review allocations: 4: User
      Confirm expenses: 5: User
      Update ledger: 5: System
    section Settlement
      Review balances: 5: User
      Review settlement: 5: User
      Confirm settlement: 5: User
```

### Design objectives

- Minimize manual data entry.
- Make AI decisions explainable.
- Surface uncertain information.
- Keep transaction corrections simple.
- Make household balances understandable.
- Preserve financial history.
- Avoid automatic actions without appropriate authorization.

---

## 32. Demo and Mock Data Strategy

A demonstration environment should show the complete product workflow without requiring real payment integrations or external financial accounts.

### Suggested demo household

```json
{
  "household": {
    "id": "demo_household",
    "name": "The Sample Household",
    "currency": "CAD"
  },
  "members": [
    {
      "id": "member_a",
      "display_name": "Alex"
    },
    {
      "id": "member_b",
      "display_name": "Jordan"
    },
    {
      "id": "member_c",
      "display_name": "Taylor"
    }
  ]
}
```

### Suggested demo receipts

| Merchant | Category | Amount |
|---|---|---:|
| Grocery Store | Groceries | $86.42 |
| Pharmacy | Healthcare | $24.99 |
| Hardware Store | Household | $53.80 |
| Coffee Shop | Dining | $18.50 |
| Pet Supply Store | Pets | $42.75 |

### Demonstration workflow

1. Upload a sample receipt image.
2. Display simulated OCR progress.
3. Show structured extracted line items.
4. Display merchant identification.
5. Display AI-generated categories.
6. Show financial validation results.
7. Display allocation proposals.
8. Allow a demo user to confirm allocations.
9. Update the simulated ledger.
10. Recalculate household balances.
11. Display settlement suggestions.

Demo mode should be clearly labeled. Simulated OCR, agent execution, and payment states must not be represented as real external transactions.

---

# PART X — ENGINEERING ROADMAP

## 33. Development Phases

| Phase | Engineering objective |
|---|---|
| 1 | Mobile receipt capture |
| 2 | OCR and structured extraction |
| 3 | Receipt understanding agent |
| 4 | Merchant intelligence |
| 5 | Expense classification |
| 6 | Financial validation |
| 7 | Household allocation |
| 8 | Ledger management |
| 9 | Balance reconciliation |
| 10 | Settlement workflows |
| 11 | Notifications |
| 12 | Security and observability |
| 13 | Production testing |
| 14 | Advanced financial intelligence |

### Definition of done

A complete receipt-to-ledger workflow should demonstrate:

- A receipt can be captured or uploaded.
- The document can be interpreted.
- Line items can be extracted.
- Categories can be proposed.
- Financial arithmetic can be verified.
- Household allocations can be reviewed.
- A confirmed transaction can be posted.
- Balances can be recalculated.
- Settlement proposals can be generated.
- All important actions can be audited.

---

## 34. Key Engineering Principles

The most important architectural decision is separating probabilistic AI reasoning from deterministic financial operations.

| AI responsibilities | Deterministic responsibilities |
|---|---|
| Understand receipt context | Store financial records |
| Extract product descriptions | Calculate monetary totals |
| Identify merchant candidates | Enforce currency consistency |
| Suggest categories | Validate arithmetic |
| Propose expense allocations | Enforce allocation limits |
| Explain anomalies | Prevent duplicate posting |
| Suggest settlements | Record confirmed settlements |

This separation enables AI flexibility without sacrificing financial integrity.

### Design philosophy

**Agents interpret. Services verify. Users authorize. The ledger records.**

---

## 35. Conclusion

Receipt-to-Ledger Household Agent demonstrates how specialized AI agents can transform everyday financial administration into an intelligent mobile workflow.

Instead of building a single chatbot that attempts to manage every financial operation, the system divides responsibilities into independently understandable and testable components.

The Receipt Understanding Agent interprets documents.

The OCR and Extraction Agent structures transaction information.

The Merchant Intelligence Agent normalizes business identities.

The Expense Classification Agent organizes household spending.

The Financial Validation Agent checks mathematical consistency.

The Household Allocation Agent prepares shared expense proposals.

The Ledger Management Agent coordinates financial record creation.

The Settlement Agent calculates obligations and settlement recommendations.

The Notification Agent coordinates communication between household members.

Together, these agents create a connected architecture for household financial intelligence.

The broader engineering objective is to make household bookkeeping less manual, more transparent, more auditable, and easier to coordinate.

---

## 36. Repository

**Project:** Receipt-to-Ledger Household Agent

**Organization:** lucylow

**Repository:** https://github.com/lucylow/mobile-ai-agents-Receipt-to-Ledger-Household-Agent

---

*Receipt-to-Ledger Household Agent — Intelligent document processing meets multi-agent household financial coordination.*
