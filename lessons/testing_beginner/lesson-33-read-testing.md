# Lesson 33: Read Testing: Retrieval, Filtering, Sorting, Pagination

## Module 3: CRUD Testing | Beginner Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Test single item and list retrieval operations
- Verify filtering functionality across all filter types
- Test sorting in ascending, descending, and multi-field scenarios
- Validate pagination works correctly at boundaries
- Identify common Read operation bugs

---

## Pattern: The Read Testing Framework

```
Read Testing Pattern:
├── SINGLE ITEM RETRIEVAL
│   ├── Valid ID returns correct data
│   ├── Invalid ID returns appropriate error
│   ├── Deleted item not accessible
│   └── Unauthorized access prevented
├── LIST RETRIEVAL
│   ├── Returns expected items
│   ├── Empty state handled
│   ├── Large datasets handled
│   └── Performance acceptable
├── FILTERING
│   ├── Single filter works
│   ├── Multiple filters combine correctly
│   ├── Invalid filter values handled
│   └── Clear filter returns all
├── SORTING
│   ├── Ascending order correct
│   ├── Descending order correct
│   ├── Multi-field sorting works
│   └── Null values handled
└── PAGINATION
    ├── Page size respected
    ├── Page navigation works
    ├── Boundary pages correct
    └── Total count accurate
```

---

## Core Concepts

### Types of Read Operations

| Read Type | Description | UI Example | API Example |
|-----------|-------------|------------|-------------|
| **Single** | Get one item by ID | View product details | GET /products/123 |
| **List** | Get multiple items | Product catalog | GET /products |
| **Search** | Find by keyword | Search results | GET /products?q=keyword |
| **Filter** | Narrow by criteria | Filter by category | GET /products?category=electronics |

### Filtering Fundamentals

```
Filter Types:
├── Exact Match: category = "Electronics"
├── Contains: name contains "phone"
├── Range: price between 100-500
├── Multiple Values: status in [active, pending]
├── Date Range: created between dates
├── Boolean: in_stock = true
└── Null/Empty: description is null
```

### Sorting Basics

```
Sort Considerations:
├── Field: Which column to sort by
├── Direction: ASC (A-Z, 0-9) or DESC (Z-A, 9-0)
├── Stability: Same values maintain relative order
├── Null Handling: Nulls first or last?
├── Case Sensitivity: A vs a
└── Locale: Language-specific ordering
```

### Pagination Concepts

```
Pagination Methods:
├── Offset-based: page=2, limit=10 (items 11-20)
├── Cursor-based: after=cursor_value (next set)
└── Keyset: after_id=100 (items after ID 100)

Pagination Elements:
├── Page number (current page)
├── Page size (items per page)
├── Total items (all matching items)
├── Total pages (calculated)
├── Has next/previous (navigation)
└── Items array (current page data)
```

---

## Analytical Thinking Framework

### Read Test Coverage Matrix

```
Read Test Design:
├── Single Retrieval
│   ├── Valid ID → Correct data
│   ├── Invalid ID (non-existent) → 404 error
│   ├── Invalid ID (wrong format) → 400 error
│   ├── Deleted item → 404 or soft-delete behavior
│   └── Other user's item → 403 or filtered
│
├── List Retrieval
│   ├── No filters → All items (or paginated)
│   ├── Empty result → Empty array, not error
│   ├── One result → Array with one item
│   └── Many results → Proper pagination
│
├── Filtering
│   ├── Each filter type individually
│   ├── Multiple filters combined (AND logic)
│   ├── Conflicting filters (no results)
│   └── Invalid filter values
│
├── Sorting
│   ├── Each sortable field, both directions
│   ├── Default sort (if any)
│   ├── Invalid sort field
│   └── Sort with null values
│
└── Pagination
    ├── First page
    ├── Middle page
    ├── Last page
    ├── Beyond last page
    ├── Page size variations
    └── With filters (reduced total)
```

### Oracle Selection for Read

| Test | Oracle | Verification |
|------|--------|--------------|
| Single item | Consistency | Data matches created/updated state |
| List count | Statistical | Expected number returned |
| Filter | Specification | Only matching items returned |
| Sort | Specification | Order is correct |
| Pagination | Specification | Page boundaries correct |

---

## Micro-Execution Drills

### Drill 1: Single Item Retrieval Tests (3 minutes)

Design tests for viewing a single product by ID:

**Model Solution:**
```
SINGLE PRODUCT RETRIEVAL TESTS

Valid Cases:
├── TC-R-001: Existing product ID
│   ├── Action: GET /products/123
│   ├── Expected: Product data returned
│   └── Verify: All fields present and correct

├── TC-R-002: Newly created product
│   ├── Action: Create product, then GET by returned ID
│   ├── Expected: Same data as created
│   └── Verify: Create/Read consistency

Invalid Cases:
├── TC-R-003: Non-existent ID
│   ├── Action: GET /products/99999999
│   ├── Expected: 404 Not Found
│   └── Verify: Clear error message

├── TC-R-004: Invalid ID format
│   ├── Action: GET /products/abc (if ID is numeric)
│   ├── Expected: 400 Bad Request
│   └── Verify: Appropriate error

├── TC-R-005: Deleted product
│   ├── Action: Delete product, then GET
│   ├── Expected: 404 Not Found (or "deleted" state)
│   └── Verify: Deleted items not accessible
```

---

### Drill 2: Filter Combination Tests (5 minutes)

Products have: category, price, in_stock, rating. Design filter tests:

**Model Solution:**
```
FILTER COMBINATION TESTS

Single Filters:
├── Category = "Electronics" → Only electronics
├── Price > 100 → Only items over $100
├── In Stock = true → Only available items
└── Rating >= 4 → Only highly rated

Multiple Filters (AND logic):
├── Category = "Electronics" AND Price > 100
│   └── Expected: Electronics over $100
├── In Stock = true AND Rating >= 4
│   └── Expected: Available highly-rated items
├── All filters combined
│   └── Expected: Items matching ALL criteria

Edge Cases:
├── Conflicting filters (no possible results)
│   └── Category = "Electronics" AND Category = "Clothing"
│   └── Expected: Empty result, not error

├── Filter returns nothing
│   └── Price > 1000000
│   └── Expected: Empty array, count = 0

├── Clear filter
│   └── Remove filter, refresh
│   └── Expected: All items return

├── Invalid filter value
│   └── Price = "abc"
│   └── Expected: Error or ignored with warning
```

---

### Drill 3: Sort Verification Tests (4 minutes)

Test sorting products by name:

**Model Solution:**
```
SORT BY NAME TESTS

Test Data Setup:
├── Product A: name = "Apple"
├── Product B: name = "Banana"
├── Product C: name = "Cherry"
├── Product D: name = "apple" (lowercase)
└── Product E: name = null

Ascending (A-Z):
├── Action: Sort by name ASC
├── Expected order: Apple, Banana, Cherry (or apple, Apple, Banana, Cherry if case-insensitive)
├── Verify: Each item's name >= previous item's name
└── Note null handling: nulls first or last?

Descending (Z-A):
├── Action: Sort by name DESC
├── Expected order: Cherry, Banana, Apple
├── Verify: Each item's name <= previous item's name
└── Verify: Opposite of ASC order

Case Sensitivity:
├── Test: Where does "apple" appear vs "Apple"?
├── If case-insensitive: adjacent
├── If case-sensitive: may be separated
└── Document observed behavior

Null Values:
├── Test: Where do null names appear?
├── Options: First, last, or error
└── Document: Is this configurable?

Combined with Filter:
├── Action: Filter by category, sort by name
├── Verify: Only filtered items, correctly sorted
└── Verify: Filter and sort work together
```

---

### Drill 4: Pagination Boundary Tests (5 minutes)

Total items: 95. Page size: 10. Design pagination tests:

**Model Solution:**
```
PAGINATION BOUNDARY TESTS

Setup: 95 total items, page size 10

Page Calculation:
├── Pages needed: ceil(95/10) = 10 pages
├── Pages 1-9: 10 items each
└── Page 10: 5 items

Test Cases:

TC-P-001: First Page
├── Request: page=1, size=10
├── Expected: 10 items (items 1-10)
├── Verify: has_previous = false
└── Verify: has_next = true

TC-P-002: Middle Page
├── Request: page=5, size=10
├── Expected: 10 items (items 41-50)
├── Verify: has_previous = true
└── Verify: has_next = true

TC-P-003: Last Full Page
├── Request: page=9, size=10
├── Expected: 10 items (items 81-90)
├── Verify: has_next = true
└── Verify: Navigate to page 10 possible

TC-P-004: Last Partial Page
├── Request: page=10, size=10
├── Expected: 5 items (items 91-95)
├── Verify: has_next = false
└── Verify: total_items = 95

TC-P-005: Beyond Last Page
├── Request: page=11, size=10
├── Expected: Empty array OR redirect to last page
└── Verify: No error, graceful handling

TC-P-006: Page Size Change
├── Request: page=1, size=20
├── Expected: 20 items
├── Verify: total_pages = ceil(95/20) = 5
└── Verify: Pagination recalculates

TC-P-007: With Filter (Reduced Total)
├── Setup: Filter returns 23 items
├── Request: page=3, size=10
├── Expected: 3 items (items 21-23)
└── Verify: total_items = 23, total_pages = 3
```

---

## Deep Dive

### How Read Operations Work

```
Read Request Flow:
[Request] → [Auth Check] → [Parse Params] → [Build Query] → [Execute] → [Format] → [Response]

Filter/Sort/Page Processing:
├── Filters → WHERE clauses
├── Sort → ORDER BY clause
├── Pagination → LIMIT/OFFSET
└── Combined → Single optimized query
```

### Mental Model: Library Search

Think of Read operations like **searching a library**:
- **Single item:** Finding a specific book by call number
- **List:** Browsing all books
- **Filter:** Using the card catalog to narrow results
- **Sort:** Arranging books by author, title, or date
- **Pagination:** Only showing one shelf at a time

### Common Read Bugs

| Bug Type | Symptom | Impact |
|----------|---------|--------|
| N+1 query | Slow list loading | Performance |
| Wrong filter logic | Unexpected results | Data accuracy |
| Sort instability | Items jump between pages | Confusion |
| Off-by-one pagination | Missing or duplicate items | Data integrity |
| Case-sensitive search | Can't find items | Usability |
| Missing authorization | Access others' data | Security |

### Performance Considerations

```
Read Performance Tests:
├── Single item: Should be instant (<100ms)
├── List (small): < 500ms
├── List (paginated): < 1s
├── Complex filter: < 2s
└── Search: < 1s

Warning Signs:
├── Pagination slower on later pages
├── Filters don't use indexes
└── Large page sizes cause timeouts
```

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Network timing | F12 → Network | Performance | Request duration |
| Response inspection | Check response body | Data verification | Correct fields, values |
| Count verification | Compare UI count to total | Pagination | Accurate totals |
| Sort verification | Export and check order | Sort testing | Proper ordering |
| Filter SQL | Check generated query | Filter issues | Query correctness |
| Browser cache | Disable cache testing | Stale data | Fresh vs cached |
| API direct call | Test without UI | UI vs API differences | Backend behavior |
| Multiple browsers | Different sessions | Consistency | Same results |

---

## Bug Triage for Read Operations

### Read Bug Severity

| Bug | Severity | Reasoning |
|-----|----------|-----------|
| Returns wrong user's data | Critical | Security/privacy breach |
| Filter returns incorrect data | High | Data integrity concern |
| Pagination shows duplicates | High | Confusing, data issues |
| Sort doesn't work | Medium | Usability impact |
| Empty state shows error | Medium | UX issue |
| Slow performance | Medium | User experience |
| Wrong total count | Low | Minor inaccuracy |

### Common Read Test Gaps

```
Often Missed Tests:
├── Empty state (no results)
├── Single result (edge case)
├── Maximum results
├── Filter + sort + pagination combined
├── Deleted items in results
├── Concurrent data changes during read
└── Permission boundaries
```

---

## Professional Habits

### Documentation Habit
- **Do:** Document expected vs actual sort order
- **Do:** Capture pagination details (total, page, size)
- **Do:** Note filter combinations tested
- **Warning:** Don't assume default sort is correct

### Communication Habit
- **Do:** Report inconsistent filter results with examples
- **Do:** Clarify expected sort behavior for nulls
- **Do:** Ask about pagination limits

### Time Management Habit
- **Do:** Test happy path filtering first
- **Do:** Use boundary testing for pagination
- **Warning:** Don't test every filter combination (use pairwise)

### Warning Signs
- Pagination total doesn't match filter results → Count bug
- Same item on multiple pages → Pagination bug
- Filter returns items that don't match → Logic bug
- Sort seems random → No default sort or bug

---

## Modern Practice

### Read in API Testing

```
API Read Testing:
GET /api/products
├── Query params: ?category=electronics&sort=price&order=desc&page=1&limit=10
├── Response: Array + metadata (total, page_count)
├── Verify: Each item matches filter
├── Verify: Order is correct
└── Verify: Pagination metadata accurate
```

### Search vs. Filter

| Aspect | Search | Filter |
|--------|--------|--------|
| Input | Free text | Structured criteria |
| Matching | Fuzzy, relevance | Exact |
| Fields | Multiple (full-text) | Specific fields |
| Results | Ranked by relevance | All matching |

### Observability for Read Performance

Monitor read operations:
- Average response time by endpoint
- Slow query logging
- Cache hit rates
- Pagination depth (how far users go)

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│                READ TESTING QUICK REFERENCE                 │
├─────────────────────────────────────────────────────────────┤
│  SINGLE ITEM RETRIEVAL:                                     │
│  □ Valid ID returns correct data                            │
│  □ Invalid ID returns 404                                   │
│  □ Wrong format ID returns 400                              │
│  □ Unauthorized access returns 403                          │
│  □ Deleted item handled appropriately                       │
│                                                             │
│  FILTERING:                                                 │
│  □ Each filter works individually                           │
│  □ Multiple filters combine (AND)                           │
│  □ Empty result returns [], not error                       │
│  □ Invalid filter handled gracefully                        │
│                                                             │
│  SORTING:                                                   │
│  □ ASC order correct (A-Z, 0-9)                             │
│  □ DESC order correct (Z-A, 9-0)                            │
│  □ Null values handled consistently                         │
│  □ Case sensitivity as expected                             │
│                                                             │
│  PAGINATION:                                                │
│  □ First page: correct items, has_previous=false            │
│  □ Last page: remaining items, has_next=false               │
│  □ Beyond last: empty or redirect                           │
│  □ Total count accurate with filters                        │
│  □ No duplicates across pages                               │
│                                                             │
│  COMBINED:                                                  │
│  □ Filter + Sort works                                      │
│  □ Filter + Pagination works                                │
│  □ Sort + Pagination works                                  │
│  □ All three combined works                                 │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

Before moving to the next lesson, verify you can:
- [ ] Design single item retrieval tests
- [ ] Create filter test cases for various filter types
- [ ] Test sorting in both directions with null handling
- [ ] Verify pagination at all boundaries
- [ ] Combine filter, sort, and pagination testing
- [ ] Identify common Read operation bugs

---

## Mini-Project: Complete Read Test Suite (35 minutes)

### Scenario
Design a Read test suite for an order management system.

### Order Entity
```
Order:
- ID (unique)
- Customer Name
- Status (pending, processing, shipped, delivered, cancelled)
- Total Amount
- Created Date
- Shipped Date (nullable)

Features:
- Filter by: status, date range, customer name, amount range
- Sort by: created date, total amount, customer name
- Pagination: 20 per page default
```

### Test Data
```
Sample Orders (20 total):
- 5 pending (various amounts)
- 8 processing (various amounts)
- 4 shipped (various amounts)
- 2 delivered (various amounts)
- 1 cancelled
```

### Assignment

**Part 1: Retrieval Tests (10 minutes)**
Design single and list retrieval tests.

**Part 2: Filter Tests (10 minutes)**
Design filter tests including combinations.

**Part 3: Sort and Pagination Tests (15 minutes)**
Design comprehensive sort and pagination tests.

### Evaluation Criteria
- [ ] Single retrieval covers valid and invalid IDs
- [ ] Filters cover all filter types
- [ ] Filter combinations tested
- [ ] Sort tests cover all fields and null handling
- [ ] Pagination boundaries fully tested
- [ ] Combined scenarios (filter+sort+page) included

---

## Next Lesson Preview

In **Lesson 34: Update Testing: Partial, Full, Concurrent, Audit**, you'll learn how to test data modification operations — ensuring changes persist correctly and handle conflicts gracefully.
