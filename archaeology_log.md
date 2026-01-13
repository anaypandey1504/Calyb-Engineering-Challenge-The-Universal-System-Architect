## Customer Group Discovery

UI Path: Customers → Customer Groups  
Network Call: POST /admin-api  
GraphQL Operation: CustomerGroupList (query)

Query Details:
- customerGroups returns paginated items
- Each item includes id and name
- UI displays customer group names only

Observations:
- customerGroupId is required for promotion conditions
- ID must be dynamically resolved from this query
- Customer group lookup is a mandatory prerequisite step
- API supports filtering and pagination independent of UI

---

## Promotion Creation

UI Path: Marketing → Promotions → Create Promotion  
Network Call: POST /admin-api  
GraphQL Operation: CreatePromotion (mutation)

Input Structure:
- enabled: false (default)
- conditions: []
- actions: []
- couponCode is empty at creation

Observations:
- Promotion is created in an initial disabled state
- Conditions and actions are added in later mutations
- API returns promotionId as a critical dependency
- Mutation supports error responses via ErrorResult union

---

## Promotion Update (Conditions Write)

UI Action: Add condition to promotion  
GraphQL Operation: UpdatePromotion (mutation)

Input Structure:
- Entire promotion state is sent on update
- conditions is an array of configurable operations
- actions array exists even when empty
- Promotion remains disabled unless explicitly enabled

Condition Mapping:
- UI Label: Order total
- API Code: minimum_order_amount

Observations:
- Vendure updates promotion state via full replacement, not partial patches
- Each UI change triggers an UpdatePromotion mutation
- API uses internal condition codes distinct from UI labels
- UI allows duplicate conditions; API does not enforce uniqueness

---

## Discount Action

UI Label: Percentage discount (20%)  
GraphQL Operation: UpdatePromotion (mutation)

Action Mapping:
- action.code = "order_percentage_discount"
- argument.discount = "20"

Observations:
- Actions are persisted via the same UpdatePromotion mutation as conditions
- Conditions and actions are sent together as full promotion state
- Discount values are sent as integers, not decimals

---

## Coupon Code Attachment

UI Label: Coupon code = BF2024  
GraphQL Operation: UpdatePromotion (mutation)

Input Mapping:
- couponCode = "BF2024"
- coupon code persisted as part of promotion state

Observations:
- Coupon code depends on promotionId
- Coupon logic is decoupled from conditions and actions but stored in the same mutation
- Promotion remains disabled unless explicitly enabled

---

## Write Visibility Gotcha

Observation:
- Some UI actions do not expose a clearly isolated write mutation
- Vendure frequently performs a write followed by a read (promotion query)
- State confirmation via follow-up queries is sometimes required

Implication:
- Automation systems cannot rely solely on visible mutations
- State-diffing through read queries is necessary for reliability
