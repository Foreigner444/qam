# Lesson 31: CRUD Pattern Fundamentals: Create, Read, Update, Delete

## Module 3: CRUD Testing | Beginner Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Explain the CRUD pattern and its importance in testing
- Identify CRUD operations for any data entity
- Apply systematic CRUD testing to ensure complete coverage
- Recognize relationships between CRUD operations
- Use CRUD as a foundation for comprehensive data testing

---

## Pattern: The CRUD Testing Framework

```
CRUD Testing Pattern:
├── CREATE (C)
│   ├── Can I add new entities?
│   ├── Are validations enforced?
│   ├── Are defaults applied?
│   └── Are duplicates handled?
├── READ (R)
│   ├── Can I view single entities?
│   ├── Can I list/search entities?
│   ├── Does filtering work?
│   └── Does pagination work?
├── UPDATE (U)
│   ├── Can I modify entities?
│   ├── Are partial updates supported?
│   ├── Are concurrent updates handled?
│   └── Is audit trail updated?
└── DELETE (D)
    ├── Can I remove entities?
    ├── Is soft vs hard delete clear?
    ├── Are cascades handled?
    └── Can I recover deleted items?
```

---

## Core Concepts

### What is CRUD?

CRUD represents the four basic operations on persistent data:

| Operation | Description | Common UI Actions | API Methods |
|-----------|-------------|-------------------|-------------|
| **Create** | Add new data | "New", "Add", "Submit" | POST |
| **Read** | View/retrieve data | "View", "Search", "List" | GET |
| **Update** | Modify existing data | "Edit", "Save", "Update" | PUT, PATCH |
| **Delete** | Remove data | "Delete", "Remove", "Archive" | DELETE |

> **Key Insight:** Every data entity in an application (users, products, orders, comments) should support these four operations. Testing all four ensures complete data lifecycle coverage.

### Why CRUD Testing Matters

```
Without CRUD Testing:
├── Create works → but can't view what was created
├── Read works → but can't fix errors
├── Update works → but leaves orphaned data
└── Delete works → but loses data unexpectedly

With CRUD Testing:
├── Full data lifecycle verified
├── User journeys complete
├── Data integrity maintained
└── Edge cases covered
```

### CRUD Operations Are Connected

```
CRUD Dependency Chain:
[CREATE] → [READ] → [UPDATE] → [DELETE]
    │         ↑          ↑          ↑
    │         └──────────┴──────────┘
    └─────────────────────────────────┘
    
Create produces data that Read retrieves
Read verifies Create succeeded
Update modifies what Create produced
Delete removes what Create produced
Read verifies Update and Delete effects
```

---

## Analytical Thinking Framework

### Identifying Entities for CRUD Testing

```
Entity Identification Questions:
├── What data does the application store?
│   ├── Users, accounts, profiles
│   ├── Products, items, inventory
│   ├── Orders, transactions, bookings
│   ├── Content: posts, comments, messages
│   └── Settings, preferences, configurations
├── For each entity:
│   ├── Can users CREATE it?
│   ├── Can users READ it?
│   ├── Can users UPDATE it?
│   └── Can users DELETE it?
└── Are there admin-only operations?
```

### Oracle Selection for CRUD

| Operation | Primary Oracle | Verification |
|-----------|----------------|--------------|
| Create | Specification | Data matches what was submitted |
| Read | Consistency | Data matches what was created |
| Update | Specification | Data reflects changes |
| Delete | Specification | Data no longer accessible |

### CRUD Testing Priority

```
Risk-Based CRUD Priority:
├── HIGH PRIORITY (Test First):
│   ├── Create: Core entities (users, orders)
│   ├── Read: Data display/retrieval
│   ├── Delete: Data loss potential
│   └── Update: Data integrity
├── MEDIUM PRIORITY:
│   ├── Create: Secondary entities
│   ├── Read: Filtering, pagination
│   └── Update: Edge cases
└── LOWER PRIORITY:
    ├── Soft delete vs hard delete
    ├── Audit trail verification
    └── Bulk operations
```

---

## Micro-Execution Drills

### Drill 1: Identify CRUD Operations (3 minutes)

For an e-commerce product catalog, identify the CRUD operations:

| CRUD | Operation | UI Element |
|------|-----------|------------|
| C | ? | ? |
| R | ? | ? |
| U | ? | ? |
| D | ? | ? |

**Model Solution:**
| CRUD | Operation | UI Element |
|------|-----------|------------|
| C | Add new product to catalog | "Add Product" button, product form |
| R | View product details, browse catalog | Product page, catalog listing, search |
| U | Edit product information, update price | "Edit" button, inline editing |
| D | Remove product from catalog | "Delete" button, archive option |

---

### Drill 2: CRUD Checklist Creation (5 minutes)

Create a CRUD testing checklist for a "Contact" entity in a CRM:

**Model Solution:**
```
CONTACT ENTITY - CRUD CHECKLIST

CREATE:
├── [ ] Create contact with all required fields
├── [ ] Create contact with optional fields empty
├── [ ] Validation: missing required fields rejected
├── [ ] Validation: invalid email format rejected
├── [ ] Validation: phone format validated
├── [ ] Duplicate handling: same email address
├── [ ] Default values: created date auto-set
└── [ ] Confirmation: success message shown

READ:
├── [ ] View single contact details
├── [ ] List all contacts
├── [ ] Search by name
├── [ ] Search by email
├── [ ] Filter by status (active/inactive)
├── [ ] Sort by name, date, company
├── [ ] Pagination: navigate pages
└── [ ] Empty state: no contacts message

UPDATE:
├── [ ] Edit all fields
├── [ ] Partial update: single field
├── [ ] Update validation enforced
├── [ ] Modified date auto-updated
├── [ ] Concurrent edit handling
└── [ ] Cancel edit: no changes saved

DELETE:
├── [ ] Delete single contact
├── [ ] Confirmation before delete
├── [ ] Soft delete: contact archived
├── [ ] Related data handling (notes, activities)
└── [ ] Undo delete option (if available)
```

---

### Drill 3: CRUD Flow Test (4 minutes)

Write a complete CRUD flow test for a "Note" entity:

**Model Solution:**
```
CRUD FLOW TEST: Notes

PRECONDITION:
- Logged in as test user
- Parent entity exists (e.g., contact to attach note)

STEP 1: CREATE
├── Action: Click "Add Note"
├── Input: Enter note text "Test note content"
├── Submit: Click "Save"
├── Verify: Note appears in list
├── Oracle: Specification (note should be saved)
└── Expected: Note visible with correct text and timestamp

STEP 2: READ
├── Action: View notes list
├── Verify: Created note is visible
├── Action: Click note to view details
├── Verify: Full content displayed
├── Oracle: Consistency (matches what was created)
└── Expected: Note text, author, timestamp all correct

STEP 3: UPDATE
├── Action: Click "Edit" on the note
├── Input: Change text to "Updated note content"
├── Submit: Click "Save"
├── Verify: Note shows updated text
├── Verify: Modified timestamp updated
├── Oracle: Specification (changes should persist)
└── Expected: New text visible, timestamp changed

STEP 4: DELETE
├── Action: Click "Delete" on the note
├── Verify: Confirmation prompt appears
├── Confirm: Click "Yes, delete"
├── Verify: Note removed from list
├── Verify: Note not accessible via direct URL
├── Oracle: Specification (deleted items not visible)
└── Expected: Note no longer in list or searchable
```

---

### Drill 4: Entity Relationship CRUD (4 minutes)

A "Blog Post" has many "Comments". How does this affect CRUD testing?

**Model Solution:**
```
RELATED ENTITY CRUD CONSIDERATIONS

Parent: Blog Post
Child: Comments

CREATE:
├── Post must exist before comment can be created
├── Comment links to correct post
└── Post comment count increments

READ:
├── Reading post shows associated comments
├── Reading comment shows parent post link
├── List posts includes comment count
└── Filter posts by comment count

UPDATE:
├── Updating post doesn't affect comments
├── Updating comment doesn't affect post
├── Can comments be moved between posts?
└── What if post is locked/archived?

DELETE:
├── Delete post → What happens to comments?
│   ├── Cascade: Comments deleted too
│   ├── Orphan: Comments exist without post
│   └── Block: Can't delete post with comments
├── Delete comment → Post comment count decrements
└── Restore post → Are comments restored?

TEST CASES:
1. Create post, add comments, delete post → verify cascade
2. Delete single comment → verify post count updates
3. Try to comment on deleted post → should fail
```

---

## Deep Dive

### How CRUD Flows Work

```
CRUD Data Flow:
[User Interface]
       │
       ↓
[Application Layer] ← Validation, business logic
       │
       ↓
[Data Access Layer] ← ORM, queries
       │
       ↓
[Database] ← Actual storage

CREATE: UI → App (validate) → DB (insert) → Return new ID
READ: UI → App (authorize) → DB (select) → Return data
UPDATE: UI → App (validate) → DB (update) → Return updated
DELETE: UI → App (authorize) → DB (delete) → Return success
```

### Mental Model: Library Book System

Think of CRUD like a **library system**:
- **Create:** Add new book to catalog (cataloging)
- **Read:** Look up book, browse shelves (searching)
- **Update:** Change book status, update metadata (maintaining)
- **Delete:** Remove book from system (deaccessioning)

Every library operation maps to CRUD.

### CRUD vs. Business Operations

| User Action | Underlying CRUD | Additional Logic |
|-------------|-----------------|------------------|
| "Place Order" | CREATE order | Inventory check, payment |
| "Check Status" | READ order | Format for display |
| "Cancel Order" | UPDATE status (or DELETE) | Refund process |
| "Order History" | READ multiple | Filtering, pagination |

### Common CRUD Bugs

| Bug Type | CRUD Operation | Example |
|----------|----------------|---------|
| Validation bypass | Create/Update | Empty required field accepted |
| Orphaned records | Delete | Child records left when parent deleted |
| Stale data | Read | Cached data doesn't reflect updates |
| Lost updates | Update | Concurrent edits overwrite each other |
| Unauthorized access | All | User can access others' data |

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Database inspection | Query DB directly | Verify persistence | Data actually saved |
| API request capture | F12 → Network | Understand operations | Request/response bodies |
| Audit log review | Check system logs | Update verification | Change tracking |
| Session comparison | Two browsers | Concurrent updates | Conflict handling |
| Direct URL access | Modify URLs | Delete verification | Deleted item access |
| Cache clearing | Clear browser cache | Stale data | Fresh vs cached |
| Foreign key check | Query related tables | Cascade verification | Orphaned records |
| Soft delete check | Query with flags | Delete type | is_deleted flag |

---

## Bug Triage for CRUD Operations

### CRUD Bug Severity Guide

| Bug | Severity | Priority | Reasoning |
|-----|----------|----------|-----------|
| Can't create essential entity | Critical | P1 | Blocks core functionality |
| Wrong data displayed (Read) | High | P1-P2 | Data integrity concern |
| Updates not persisting | Critical | P1 | Data loss |
| Delete doesn't confirm | Medium | P2-P3 | UX, accidental deletion risk |
| Pagination broken | Medium | P3 | Usability when many records |
| Sort order wrong | Low | P3-P4 | Inconvenience |

### Data Integrity Red Flags

```
High Priority Indicators:
├── Data saved doesn't match input
├── Data visible to wrong users
├── Data lost without user action
├── Data corrupted on update
└── Deleted data still accessible
```

---

## Professional Habits

### Documentation Habit
- **Do:** Create CRUD checklist for every new entity
- **Do:** Note which CRUD operations exist for each entity
- **Do:** Document entity relationships affecting CRUD
- **Warning:** Don't assume all CRUD operations are implemented

### Communication Habit
- **Do:** Report CRUD gaps (e.g., "No way to delete")
- **Do:** Clarify expected delete behavior (soft vs hard)
- **Do:** Ask about cascade rules for related entities

### Time Management Habit
- **Do:** Test Create first (needed for other operations)
- **Do:** Use created data to test Read/Update/Delete
- **Warning:** Don't skip any CRUD operation assuming it works

### Warning Signs
- No delete option visible → Ask about intended behavior
- Can't find created data → Check Read/search
- Updates seem to not save → Check for validation errors
- Deleted items reappear → Check for soft delete/caching

---

## Modern Practice

### CRUD in API Testing

```
RESTful CRUD Mapping:
├── CREATE: POST /api/contacts
│   └── Request body: new contact data
├── READ: GET /api/contacts/{id}
│   └── Or GET /api/contacts for list
├── UPDATE: PUT /api/contacts/{id}
│   └── Or PATCH for partial updates
└── DELETE: DELETE /api/contacts/{id}
```

### CRUD with Feature Flags

When features are behind flags:
- CREATE might be flag-controlled (new entity types)
- UPDATE might enable new fields
- DELETE might change behavior (soft vs hard)

### Observability for CRUD

Monitor CRUD operations:
- Create rate (new records per time)
- Read patterns (what's being accessed)
- Update frequency (how often data changes)
- Delete volume (data being removed)

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│              CRUD TESTING QUICK REFERENCE                   │
├─────────────────────────────────────────────────────────────┤
│  CREATE:                                                    │
│  □ Valid creation succeeds                                  │
│  □ Required field validation                                │
│  □ Duplicate handling                                       │
│  □ Defaults applied                                         │
│                                                             │
│  READ:                                                      │
│  □ Single item retrieval                                    │
│  □ List/search retrieval                                    │
│  □ Filtering works                                          │
│  □ Sorting works                                            │
│  □ Pagination works                                         │
│                                                             │
│  UPDATE:                                                    │
│  □ Valid update succeeds                                    │
│  □ Partial update works                                     │
│  □ Validation enforced                                      │
│  □ Concurrent updates handled                               │
│                                                             │
│  DELETE:                                                    │
│  □ Delete removes/archives item                             │
│  □ Confirmation required                                    │
│  □ Cascade effects handled                                  │
│  □ Recovery option (if applicable)                          │
│                                                             │
│  ENTITY IDENTIFICATION:                                     │
│  What data entities exist?                                  │
│  What CRUD operations are available for each?               │
│  What relationships exist between entities?                 │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

Before moving to the next lesson, verify you can:
- [ ] Explain what CRUD stands for and why it matters
- [ ] Identify data entities in an application
- [ ] List CRUD operations for any given entity
- [ ] Create a CRUD testing checklist
- [ ] Understand how entity relationships affect CRUD testing
- [ ] Recognize common CRUD-related bugs

---

## Mini-Project: Complete CRUD Analysis (30 minutes)

### Scenario
Analyze and plan CRUD testing for a project management application.

### Application Features
- Users can create projects
- Projects contain tasks
- Tasks can be assigned to users
- Tasks have statuses (Todo, In Progress, Done)
- Users can add comments to tasks

### Assignment

**Part 1: Entity Identification (5 minutes)**
List all data entities and their relationships.

**Part 2: CRUD Matrix (10 minutes)**
Create a matrix showing which CRUD operations exist for each entity.

**Part 3: CRUD Checklist (15 minutes)**
Create a detailed CRUD checklist for the "Task" entity.

### Template

```
ENTITY IDENTIFICATION:
1. [Entity]: [Relationships]
2. [Entity]: [Relationships]
...

CRUD MATRIX:
| Entity | Create | Read | Update | Delete |
|--------|--------|------|--------|--------|
| [Entity] | [UI element] | [UI element] | [UI element] | [UI element] |
...

TASK CRUD CHECKLIST:
CREATE:
- [ ] ...

READ:
- [ ] ...

UPDATE:
- [ ] ...

DELETE:
- [ ] ...
```

### Evaluation Criteria
- [ ] All major entities identified
- [ ] Relationships clearly documented
- [ ] CRUD matrix is complete
- [ ] Task checklist covers all CRUD operations
- [ ] Checklist includes validation and edge cases

---

## Next Lesson Preview

In **Lesson 32: Create Testing: Validation, Defaults, Duplicates**, you'll dive deep into the Create operation — testing how data enters the system with proper validation and handling of edge cases.
