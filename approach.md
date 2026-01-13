# Approach: Universal Workflow Reverse Engineering

## 1. Core Mental Model

Any SaaS workflow can be reduced to the following chain:

User Intent  
→ UI State Changes  
→ Network Requests  
→ API Contracts  
→ Data Dependencies  

The UI is not the system of record.  
The API is the system of record.

Effective automation requires understanding how user intent is translated into API-level state transitions.

---

## 2. Intent Decomposition

The first step is to break the user request into atomic, goal-oriented actions.

For the promotion workflow, the intent decomposes into:
- Resolve customer group identity
- Create a promotion entity
- Attach conditional logic
- Attach discount actions
- Attach a coupon code

Each atomic goal must map to at least one API query or mutation.

---

## 3. UI to API Mapping

For each UI interaction:
- Trigger the action in the browser
- Observe Network traffic
- Identify the GraphQL operation
- Capture request payloads and response fields

Only state-changing mutations and entity-fetching queries are considered workflow-critical.

---

## 4. Signal vs Noise Filtering

Modern SaaS platforms emit significant background traffic:
- Settings lookups
- UI hydration queries
- Layout persistence calls

These are filtered out by prioritizing:
- Mutations
- Queries returning business entities
- Requests whose outputs are reused in later API calls

---

## 5. Semantic Gap Resolution

UI terminology is human-friendly, while APIs use internal representations.

Examples observed:
- “Order total > $100” → minimum_order_amount = 10000
- “VIP customer group” → customerGroupId
- “20% discount” → order_percentage_discount with integer argument

All semantic gaps are explicitly mapped.

---

## 6. Dependency Graph Construction

Workflows are modeled as dependency graphs rather than linear scripts.

Dependencies are detected by observing identifiers returned from one API call and reused in subsequent calls.

Examples:
- promotionId returned by CreatePromotion is required by UpdatePromotion
- customerGroupId must be resolved before applying customer-group conditions

Each dependency is represented symbolically.

---

## 7. Structural Standardization

Each workflow step is normalized into:
- API operation name
- Required inputs
- Generated outputs
- Explicit dependencies

This enables workflows to be replayed, modified, and executed by an automation engine.

---

## 8. Universal Generalization

This methodology applies to any SaaS platform such as Salesforce, Jira, or HubSpot.

The algorithm remains unchanged:
- Decompose intent
- Observe UI-driven API calls
- Resolve semantic gaps
- Build dependency graphs
- Encode workflows as machine-readable plans

The platform changes, but the process does not.
