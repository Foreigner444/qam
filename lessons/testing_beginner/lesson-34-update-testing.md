# Lesson 34: Update Testing: Partial, Full, Concurrent, Audit

## Module 3: CRUD Testing | Beginner Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Distinguish between partial (PATCH) and full (PUT) updates
- Test update validation and field-level modifications
- Identify and test concurrent update scenarios
- Verify audit trail updates after modifications
- Handle optimistic locking and conflict resolution

---

## Pattern: The Update Testing Framework

```
Update Testing Pattern:
├── VALID UPDATES
│   ├── Single field update
│   ├── Multiple field update
│   ├── All fields update
│   └── Update to same value (no-op)
├── PARTIAL vs FULL
│   ├── PATCH: Only sent fields change
│   ├── PUT: All fields required
│   └── Hybrid: Behavior documentation
├── VALIDATION
│   ├── Same rules as Create
│   ├── Immutable fields rejected
│   ├── State transition rules
│   └── Cross-field dependencies
├── CONCURRENT UPDATES
│   ├── Optimistic locking (version check)
│   ├── Last write wins
│   ├── Conflict detection
│   └── Merge strategies
└── AUDIT TRAIL
    ├── Modified timestamp
    ├── Modified by user
    ├── Change history
    └── Previous values (if tracked)
```

---

## Core Concepts

### Partial vs. Full Updates

| Type | HTTP Method | Behavior | Missing Fields |
|------|-------------|----------|----------------|
| **Partial** | PATCH | Only update sent fields | Unchanged |
| **Full** | PUT | Replace entire resource | Set to null/default |

> **Key Insight:** Understanding the difference is critical — sending a partial update with PUT could accidentally erase fields!

```
Example: Product with name, price, description

PATCH /products/123
{"price": 29.99}
Result: Only price changes, name and description preserved

PUT /products/123
{"price": 29.99}
Result: Name and description might be nulled (depends on implementation)
```

### Update Validation

Updates often have **additional** validation beyond Create:

| Validation Type | Description | Example |
|-----------------|-------------|---------|
| **Immutable** | Cannot change after create | Order ID, Created date |
| **Conditional** | Can only change in certain states | Cancel only if pending |
| **Cross-field** | Depends on other fields | End date > Start date |
| **Permission** | User role required | Only admin can change price |
| **Transition** | Valid state changes only | Shipped → Delivered (not → Pending) |

### Concurrent Update Handling

```
Concurrent Update Scenarios:
User A reads product (version 1)
User B reads product (version 1)
User A updates price to $25 → version 2
User B updates price to $30 → Conflict!

Resolution Strategies:
├── Last Write Wins: B's $30 overwrites A's $25
├── Optimistic Lock: B gets error, must refresh
├── Merge: If different fields, both apply
└── Manual: User resolves conflict
```

---

## Analytical Thinking Framework

### Update Test Design

```
Update Test Matrix:
├── Field-Level Tests
│   ├── Update each editable field individually
│   ├── Update multiple fields together
│   ├── Attempt to update immutable fields
│   └── Update to invalid values (validation)
│
├── Partial/Full Update Tests
│   ├── PATCH with single field
│   ├── PATCH with multiple fields
│   ├── PUT with all fields
│   ├── PUT with missing optional fields
│   └── Confirm PATCH preserves unspecified fields
│
├── Concurrent Update Tests
│   ├── Two users update different fields
│   ├── Two users update same field
│   ├── Update deleted item
│   └── Update while another is in progress
│
└── Audit Tests
    ├── Modified timestamp changes
    ├── Modified by user recorded
    ├── Version increments (if versioned)
    └── History captured (if tracked)
```

### Oracle Selection for Update

| Test | Oracle | Verification |
|------|--------|--------------|
| Valid update | Specification | Changes applied as expected |
| Validation | Specification | Errors match rules |
| Partial update | Specification | Unspecified fields preserved |
| Concurrent | Specification | Conflict handled per design |
| Audit | Specification | Metadata correctly updated |

---

## Micro-Execution Drills

### Drill 1: Partial vs Full Update Test (4 minutes)

Product has: name, price, description, category

Design tests to verify PATCH vs PUT behavior:

**Model Solution:**
```
PATCH VS PUT BEHAVIOR TESTS

Setup:
├── Product ID: 123
├── Name: "Widget"
├── Price: $19.99
├── Description: "A useful widget"
└── Category: "Tools"

PATCH Tests (Partial Update):

TC-U-001: Single Field PATCH
├── Request: PATCH /products/123 {"price": 24.99}
├── Expected: Price = $24.99
├── Verify: Name, Description, Category unchanged
└── Oracle: PATCH preserves unspecified fields

TC-U-002: Multiple Field PATCH
├── Request: PATCH /products/123 {"price": 29.99, "name": "Super Widget"}
├── Expected: Price = $29.99, Name = "Super Widget"
├── Verify: Description, Category unchanged
└── Oracle: Only specified fields change

PUT Tests (Full Replace):

TC-U-003: Full PUT
├── Request: PUT /products/123 {all fields with new price}
├── Expected: All fields present in response
├── Verify: Complete replacement
└── Oracle: PUT requires full object

TC-U-004: PUT Missing Optional Field
├── Request: PUT /products/123 {name, price, category, NO description}
├── Expected: Description = null or error (depends on implementation)
├── Verify: Document behavior
└── Oracle: PUT may clear unspecified fields

Comparison Test:

TC-U-005: Same Update via PATCH vs PUT
├── Both set price to $39.99
├── PATCH sends: {"price": 39.99}
├── PUT sends: {name, price, description, category}
├── Verify: Same end result for updated field
└── Verify: PATCH is simpler when updating one field
```

---

### Drill 2: Immutable Field Tests (3 minutes)

An order has immutable fields: order_id, created_date, customer_id

Test attempts to modify them:

**Model Solution:**
```
IMMUTABLE FIELD UPDATE TESTS

TC-U-010: Attempt to Update Order ID
├── Request: PATCH /orders/123 {"order_id": "999"}
├── Expected: Error or field ignored
├── Verify: Order ID remains 123
└── Oracle: Immutable fields cannot change

TC-U-011: Attempt to Update Created Date
├── Request: PATCH /orders/123 {"created_date": "2020-01-01"}
├── Expected: Error or field ignored
├── Verify: Created date unchanged
└── Oracle: System fields are protected

TC-U-012: Attempt to Change Customer
├── Request: PATCH /orders/123 {"customer_id": "different_customer"}
├── Expected: Error 400 "Cannot change customer"
├── Verify: Customer remains original
└── Oracle: Business rule - orders belong to original customer

TC-U-013: Immutable Field in Full PUT
├── Request: PUT /orders/123 {all fields, different customer_id}
├── Expected: customer_id ignored or error
├── Verify: Immutable fields preserved
└── Oracle: Immutability applies to all update methods
```

---

### Drill 3: Concurrent Update Scenario (5 minutes)

Two users editing the same product simultaneously:

**Model Solution:**
```
CONCURRENT UPDATE TESTS

Setup:
├── Product 123: name="Widget", price=$19.99, version=1
├── User A opens edit form (sees version 1)
└── User B opens edit form (sees version 1)

Scenario 1: Different Fields (Merge Possible)
├── User A: Changes name to "Super Widget"
├── User B: Changes price to $29.99
├── User A submits (name change, version → 2)
├── User B submits (price change, version = 1)
├── Expected behaviors:
│   ├── If merge: Both changes apply
│   ├── If optimistic lock: B gets conflict error
│   └── If last write: B overwrites A's name change
└── Verify: Document actual behavior

Scenario 2: Same Field (Conflict)
├── User A: Changes price to $25
├── User B: Changes price to $30
├── User A submits first (price = $25, version → 2)
├── User B submits (still has version 1)
├── Expected behaviors:
│   ├── Optimistic lock: "Product changed, refresh required"
│   ├── Last write: B's $30 wins
│   └── Conflict resolution UI: Choose value
└── Verify: No silent data loss

Scenario 3: Update Deleted Item
├── User A opens edit form
├── User B deletes the product
├── User A submits update
├── Expected: Error "Product no longer exists"
└── Verify: Clear error, no ghost update

Test for Optimistic Locking:
├── Include version in update request
├── If version mismatch → 409 Conflict
├── Error message explains conflict
└── UI allows refresh and retry
```

---

### Drill 4: Audit Trail Verification (3 minutes)

Verify audit information updates correctly:

**Model Solution:**
```
AUDIT TRAIL UPDATE TESTS

Setup:
├── Product created by user_a at 2024-03-01 10:00
├── Created: 2024-03-01 10:00:00
├── Created By: user_a
├── Modified: null (never modified)
├── Modified By: null
└── Version: 1

TC-U-020: First Update Audit
├── Action: user_b updates price at 2024-03-02 14:30
├── Verify Created: Still 2024-03-01 10:00:00 (unchanged)
├── Verify Created By: Still user_a (unchanged)
├── Verify Modified: 2024-03-02 14:30:xx (updated)
├── Verify Modified By: user_b (updated)
└── Verify Version: 2 (incremented)

TC-U-021: Second Update Audit
├── Action: user_a updates name at 2024-03-03 09:00
├── Verify Modified: 2024-03-03 09:00:xx (most recent)
├── Verify Modified By: user_a (most recent modifier)
└── Verify Version: 3 (incremented again)

TC-U-022: No-Change Update
├── Action: Submit update with same values
├── Expected: Modified timestamp might or might not update
├── Verify: Document behavior (true no-op or tracked?)
└── Oracle: Implementation decision

TC-U-023: History Tracking (if available)
├── Action: View change history
├── Verify: Previous values recorded
├── Verify: Who changed what and when
└── Verify: Can reconstruct past states
```

---

## Deep Dive

### How Update Operations Work

```
Update Request Flow:
[Update Request]
       │
       ↓
[Authorization] ← Can this user edit this resource?
       │
       ↓
[Validation] ← Are changes valid?
       │
       ↓
[Concurrency Check] ← Version conflict?
       │
       ↓
[Apply Changes] ← Update database
       │
       ↓
[Update Audit] ← Set modified timestamp/user
       │
       ↓
[Return Updated Resource]
```

### Mental Model: Editing a Document

Think of updates like **editing a shared document**:
- **Partial (PATCH):** Making tracked changes (only modified parts)
- **Full (PUT):** Replacing entire document
- **Concurrent:** Multiple editors, need conflict resolution
- **Audit:** Track changes, who made them, when

### State Transition Validation

Some updates are only valid in certain states:

```
Order State Transitions:
├── Pending → Processing ✓
├── Pending → Cancelled ✓
├── Processing → Shipped ✓
├── Processing → Pending ✗ (can't go back)
├── Shipped → Delivered ✓
├── Shipped → Cancelled ✓ (with conditions)
├── Delivered → Any ✗ (final state)
└── Cancelled → Any ✗ (final state)
```

### Common Update Bugs

| Bug Type | Symptom | Impact |
|----------|---------|--------|
| PATCH clears fields | Unspecified fields nulled | Data loss |
| Version not checked | Last write wins silently | Lost updates |
| Immutable field accepted | Critical data changed | Data integrity |
| Audit not updated | Modified time wrong | Audit trail broken |
| Invalid state transition | Cancelled order shipped | Business logic error |
| Validation bypassed | Invalid data saved | Data quality |

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Before/after comparison | Read before and after update | Every update test | Exactly what changed |
| Database inspection | Query record directly | Persistence verification | Actual stored values |
| Multi-tab testing | Two browsers same record | Concurrent updates | Conflict handling |
| Network inspection | Check request payload | PATCH vs PUT | What's being sent |
| Version tracking | Check version/etag | Concurrency | Version increments |
| Audit log review | Check system logs | Audit verification | Change tracking |
| Timestamp verification | Check modified dates | Audit accuracy | Correct timestamps |
| User context | Check modified_by | Multi-user testing | Correct user recorded |

---

## Bug Triage for Update Operations

### Update Bug Severity

| Bug | Severity | Reasoning |
|-----|----------|-----------|
| Updates not persisting | Critical | Data loss |
| Can update immutable fields | High | Data integrity violation |
| Concurrent updates overwrite | High | Lost updates |
| PATCH clears fields | High | Unexpected data loss |
| Audit trail not updated | Medium | Compliance issue |
| Validation differs from Create | Medium | Inconsistent behavior |
| Invalid state transition allowed | High | Business logic violation |

### Update Data Integrity Checks

```
Verify After Every Update:
├── Changed fields have new values
├── Unchanged fields still have old values
├── Modified timestamp updated
├── Modified by user correct
├── Version incremented (if applicable)
└── Related data not corrupted
```

---

## Professional Habits

### Documentation Habit
- **Do:** Document before and after state for updates
- **Do:** Note which fields were expected to change
- **Do:** Record version numbers for concurrency tests
- **Warning:** Don't assume partial update works — verify

### Communication Habit
- **Do:** Clarify PATCH vs PUT behavior with team
- **Do:** Report concurrent update handling gaps
- **Do:** Ask about state transition rules

### Time Management Habit
- **Do:** Test single field updates first (simplest)
- **Do:** Test concurrent scenarios with pair testing
- **Warning:** Don't skip audit verification

### Warning Signs
- PATCH seems to clear other fields → Wrong implementation
- Version never changes → No optimistic locking
- Two users can overwrite each other → Conflict handling missing
- Modified by shows wrong user → Audit bug

---

## Modern Practice

### Update in API Testing

```
API Update Testing:
├── PATCH /api/products/123
│   ├── Body: {"price": 29.99}
│   ├── Headers: If-Match: "version-1" (optimistic lock)
│   ├── Success: 200 OK with updated resource
│   └── Conflict: 409 with conflict details
│
└── PUT /api/products/123
    ├── Body: Complete product object
    ├── Success: 200 OK with replaced resource
    └── Validation error: 400 Bad Request
```

### Optimistic Locking Patterns

```
ETag-based Locking:
GET /products/123 → ETag: "abc123"
PUT /products/123
  Headers: If-Match: "abc123"
  
If current ETag = "abc123" → Update succeeds
If current ETag ≠ "abc123" → 412 Precondition Failed
```

### Event Sourcing and Updates

Modern systems may use event sourcing:
- Updates generate "ProductPriceChanged" events
- Current state reconstructed from events
- Full history preserved
- Audit is automatic

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│               UPDATE TESTING QUICK REFERENCE                │
├─────────────────────────────────────────────────────────────┤
│  PARTIAL (PATCH) vs FULL (PUT):                             │
│  • PATCH: Only sent fields change                           │
│  • PUT: Full replacement (may clear omitted fields)         │
│  • Verify: Unchanged fields stay unchanged                  │
│                                                             │
│  VALIDATION TESTS:                                          │
│  □ Same validation as Create                                │
│  □ Immutable fields rejected                                │
│  □ Valid state transitions only                             │
│  □ Cross-field validation                                   │
│                                                             │
│  CONCURRENT UPDATE TESTS:                                   │
│  □ Same field by two users → Conflict handling              │
│  □ Different fields → Merge or lock                         │
│  □ Update deleted item → Error                              │
│  □ Version/ETag mismatch → 409 Conflict                     │
│                                                             │
│  AUDIT VERIFICATION:                                        │
│  □ Modified timestamp updated                               │
│  □ Modified by user correct                                 │
│  □ Version incremented                                      │
│  □ Created fields unchanged                                 │
│                                                             │
│  STATE TRANSITIONS:                                         │
│  □ Valid transitions allowed                                │
│  □ Invalid transitions blocked                              │
│  □ Final states cannot change                               │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

Before moving to the next lesson, verify you can:
- [ ] Distinguish between PATCH and PUT behavior
- [ ] Test immutable field protection
- [ ] Design concurrent update test scenarios
- [ ] Verify audit trail updates correctly
- [ ] Test state transition validation
- [ ] Identify common update bugs

---

## Mini-Project: Complete Update Test Suite (40 minutes)

### Scenario
Design an Update test suite for a Task entity in a project management app.

### Task Entity
```
Task:
- ID (immutable)
- Title (required, 3-100 chars)
- Description (optional, max 1000 chars)
- Status (To Do, In Progress, Review, Done)
- Priority (Low, Medium, High)
- Assigned To (user ID)
- Due Date (optional)
- Created Date (immutable)
- Modified Date (system)
- Version (for optimistic locking)

State Transitions:
- To Do → In Progress ✓
- In Progress → Review ✓
- In Progress → To Do ✓ (blocked)
- Review → Done ✓
- Review → In Progress ✓ (needs work)
- Done → any ✗ (final)
```

### Assignment

**Part 1: Field Update Tests (10 minutes)**
Design tests for updating each field.

**Part 2: PATCH vs PUT Tests (10 minutes)**
Design tests to verify partial vs full update behavior.

**Part 3: State Transition Tests (10 minutes)**
Design tests for valid and invalid status changes.

**Part 4: Concurrent and Audit Tests (10 minutes)**
Design concurrent update and audit verification tests.

### Evaluation Criteria
- [ ] Each editable field has update tests
- [ ] Immutable fields are tested
- [ ] PATCH preserves unspecified fields
- [ ] State transitions tested (valid and invalid)
- [ ] Concurrent updates handled
- [ ] Audit trail verified

---

## Next Lesson Preview

In **Lesson 35: Delete Testing: Soft/Hard, Cascade, Recovery**, you'll learn how to test data removal operations — ensuring deletions work correctly and data can be recovered when needed.
