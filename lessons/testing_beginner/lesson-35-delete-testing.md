# Lesson 35: Delete Testing: Soft/Hard, Cascade, Recovery

## Module 3: CRUD Testing | Beginner Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Distinguish between soft delete and hard delete operations
- Test cascade delete behavior for related entities
- Verify delete confirmation and prevention mechanisms
- Test data recovery and undelete functionality
- Identify delete-related data integrity issues

---

## Pattern: The Delete Testing Framework

```
Delete Testing Pattern:
├── DELETE TYPES
│   ├── Soft Delete: Flag as deleted, keep data
│   ├── Hard Delete: Remove from database
│   └── Archive: Move to separate storage
├── CASCADE EFFECTS
│   ├── Cascade: Child records deleted too
│   ├── Restrict: Block if children exist
│   ├── Orphan: Children left without parent
│   └── Set Null: Foreign key set to null
├── PROTECTION
│   ├── Confirmation required
│   ├── Permission checking
│   ├── Business rules (can't delete active items)
│   └── Undo/recovery period
├── VERIFICATION
│   ├── Item no longer in lists
│   ├── Item not accessible by ID
│   ├── Related data handled correctly
│   └── Audit trail updated
└── RECOVERY
    ├── Restore from soft delete
    ├── Unarchive
    └── Point-in-time recovery
```

---

## Core Concepts

### Soft Delete vs. Hard Delete

| Aspect | Soft Delete | Hard Delete |
|--------|-------------|-------------|
| **Data** | Marked as deleted, kept | Removed from database |
| **Recovery** | Easy to restore | Requires backup |
| **Storage** | Still uses space | Space freed |
| **Queries** | Must filter deleted | Automatically excluded |
| **Compliance** | May need hard delete eventually | Immediate compliance |

> **Key Insight:** Most production systems use soft delete to prevent accidental data loss and support data recovery.

```
Soft Delete Implementation:
├── Database: is_deleted = true, deleted_at = timestamp
├── Queries: WHERE is_deleted = false
├── Recovery: Set is_deleted = false
└── Hard delete: Actually remove when required

Hard Delete:
├── Database: DELETE FROM table WHERE id = X
├── Gone from queries automatically
├── No recovery without backup
└── May leave orphaned foreign keys
```

### Cascade Delete Behaviors

```
Parent-Child Relationship: Project → Tasks

CASCADE (Delete children with parent):
├── Delete Project → All Tasks deleted
├── Use when: Children meaningless without parent
└── Risk: Accidental mass deletion

RESTRICT (Block delete if children exist):
├── Delete Project with Tasks → Error
├── Use when: Must explicitly handle children first
└── Safest approach for important data

SET NULL (Clear foreign key):
├── Delete Project → Tasks.project_id = NULL
├── Use when: Children can exist independently
└── Risk: Orphaned records

NO ACTION (Application decides):
├── Database doesn't enforce
├── Application must handle appropriately
└── Risk: Orphaned records if not handled
```

### Delete Protection Mechanisms

| Protection | Purpose | Implementation |
|------------|---------|----------------|
| **Confirmation** | Prevent accidental deletes | "Are you sure?" dialog |
| **Permission** | Only authorized users | Role-based access |
| **Business rules** | Prevent invalid deletes | Can't delete active orders |
| **Grace period** | Allow recovery | Soft delete for 30 days |
| **Approval** | Required for critical data | Workflow approval |

---

## Analytical Thinking Framework

### Delete Test Design

```
Delete Test Matrix:
├── Basic Delete
│   ├── Delete single item → Removed/flagged
│   ├── Delete non-existent item → 404 error
│   ├── Delete already deleted → Error or no-op
│   └── Verify item no longer accessible
│
├── Soft vs Hard Delete
│   ├── After soft delete: Still in DB, filtered from queries
│   ├── After hard delete: Gone from database
│   ├── Soft → Hard transition (permanent delete)
│   └── Recovery from soft delete
│
├── Cascade Testing
│   ├── Delete parent with children
│   ├── Verify child handling (cascade/restrict/orphan)
│   ├── Delete child only (parent unaffected)
│   └── Multi-level cascades (grandchildren)
│
├── Protection Testing
│   ├── Confirmation dialog appears
│   ├── Cancel actually cancels
│   ├── Unauthorized delete blocked
│   └── Business rule violations blocked
│
└── Recovery Testing
    ├── Restore soft-deleted item
    ├── Restored item fully functional
    ├── Related data reconnected
    └── Audit shows delete and restore
```

### Oracle Selection for Delete

| Test | Oracle | Verification |
|------|--------|--------------|
| Delete action | Specification | Item removed/flagged per design |
| Cascade | Specification | Children handled per relationship |
| Protection | Specification | Rules enforced |
| Recovery | Specification | Restored item intact |

---

## Micro-Execution Drills

### Drill 1: Soft Delete Verification (4 minutes)

Test that soft delete works correctly for a product:

**Model Solution:**
```
SOFT DELETE VERIFICATION TESTS

Setup:
├── Product ID: 123, name: "Widget", is_deleted: false
└── Product visible in catalog

TC-D-001: Soft Delete Execution
├── Action: Click Delete on product 123
├── Confirm: Click "Yes, delete"
├── Verify UI: Product no longer in catalog list
├── Verify Search: Product not found in search
└── Expected: Product "deleted" from user perspective

TC-D-002: Soft Delete Database State
├── Action: Query database for product 123
├── Verify: Record still exists
├── Verify: is_deleted = true
├── Verify: deleted_at = current timestamp
└── Expected: Data preserved, just flagged

TC-D-003: Direct Access After Soft Delete
├── Action: Navigate to /products/123 directly
├── Expected options:
│   ├── 404 Not Found (filtered out)
│   ├── "This product has been deleted" message
│   └── Redirect to catalog
└── Verify: Consistent with soft delete design

TC-D-004: Delete in API
├── Action: GET /api/products
├── Verify: Product 123 not in list
├── Action: GET /api/products/123
├── Verify: 404 or deleted indicator
└── Expected: API respects soft delete filter
```

---

### Drill 2: Cascade Delete Tests (5 minutes)

Project has Tasks. Test cascade behavior:

**Model Solution:**
```
CASCADE DELETE TESTS

Setup:
├── Project ID: 1, name: "Project Alpha"
├── Task 101: belongs to Project 1
├── Task 102: belongs to Project 1
└── Task 103: belongs to Project 1

Scenario A: If CASCADE configured

TC-D-010: Delete Parent with Children
├── Action: Delete Project 1
├── Confirm: Yes
├── Verify Project: Project 1 no longer exists
├── Verify Tasks: Tasks 101, 102, 103 also deleted
├── Verify: No orphaned tasks in database
└── Oracle: CASCADE deletes children with parent

TC-D-011: Warning Before Cascade
├── Action: Click Delete on Project 1
├── Expected: Warning "This will delete 3 tasks"
├── Verify: User informed of impact
└── Oracle: User should know cascade effects

Scenario B: If RESTRICT configured

TC-D-020: Block Delete with Children
├── Action: Delete Project 1 (has tasks)
├── Expected: Error "Cannot delete project with tasks"
├── Verify: Project 1 still exists
├── Verify: All tasks still exist
└── Oracle: RESTRICT prevents delete

TC-D-021: Delete After Removing Children
├── Action: Delete Task 101, 102, 103
├── Action: Delete Project 1
├── Expected: Project deletes successfully
└── Oracle: Can delete parent after children removed

Scenario C: If SET NULL configured

TC-D-030: Orphan Tasks After Delete
├── Action: Delete Project 1
├── Verify Project: Project 1 deleted
├── Verify Tasks: Tasks still exist
├── Verify: Tasks.project_id = NULL
└── Oracle: Children orphaned, not deleted
```

---

### Drill 3: Delete Protection Tests (4 minutes)

Test delete safeguards:

**Model Solution:**
```
DELETE PROTECTION TESTS

TC-D-040: Confirmation Required
├── Action: Click Delete on item
├── Verify: Confirmation dialog appears
├── Verify: Dialog shows item name/details
├── Action: Click "Cancel"
├── Verify: Item still exists
└── Oracle: Must confirm to delete

TC-D-041: Confirmation Proceeding
├── Action: Click Delete, then Confirm
├── Verify: Item deleted
└── Oracle: Confirmation allows delete

TC-D-042: Permission Check (Unauthorized)
├── Login as: Regular user (no delete permission)
├── Action: Try to delete item
├── Expected: Error "Permission denied" or button hidden
├── Verify: Item not deleted
└── Oracle: Only authorized users can delete

TC-D-043: Business Rule - Active Items
├── Setup: Order with status "Processing"
├── Action: Try to delete order
├── Expected: Error "Cannot delete processing orders"
├── Verify: Order still exists
└── Oracle: Business rules prevent invalid deletes

TC-D-044: Business Rule - Referenced Items
├── Setup: Category used by 5 products
├── Action: Try to delete category
├── Expected: Error "Category in use by 5 products"
├── Verify: Category not deleted
└── Oracle: Referenced items protected
```

---

### Drill 4: Recovery/Restore Tests (4 minutes)

Test restoring soft-deleted items:

**Model Solution:**
```
RECOVERY AND RESTORE TESTS

Setup:
├── Product 123 soft-deleted
├── Product had image attachments
├── Product was in category "Electronics"
└── Deleted by user_a 3 days ago

TC-D-050: Restore Single Item
├── Action: Navigate to "Deleted Items" or Trash
├── Verify: Product 123 visible in deleted list
├── Action: Click "Restore" on product 123
├── Verify: Product appears in active catalog
└── Oracle: Soft-deleted items can be restored

TC-D-051: Restored Item Functionality
├── Action: View restored product 123
├── Verify: All fields present and correct
├── Verify: Images still attached
├── Verify: Category relationship intact
├── Verify: Can edit product normally
└── Oracle: Restored item fully functional

TC-D-052: Audit After Restore
├── Verify: deleted_at cleared or restore_at set
├── Verify: Restore action logged
├── Verify: "Restored by user_b on date"
└── Oracle: Audit trail shows recovery

TC-D-053: Re-delete After Restore
├── Action: Delete product 123 again
├── Verify: Same soft-delete process
├── Verify: Previous delete history preserved
└── Oracle: Delete/restore cycle works

TC-D-054: Permanent Delete Option
├── Action: From Trash, click "Permanently Delete"
├── Verify: Warning about no recovery
├── Confirm: Yes, permanently delete
├── Verify: Item no longer in Trash
├── Verify: Item removed from database (hard delete)
└── Oracle: Soft delete can become hard delete
```

---

## Deep Dive

### How Delete Operations Work

```
Delete Request Flow:
[Delete Request]
       │
       ↓
[Authorization Check] ← Can this user delete?
       │
       ↓
[Business Rule Check] ← Is delete allowed for this item?
       │
       ↓
[Cascade/Relationship Check] ← Children exist?
       │
       ├─── CASCADE → Delete children first
       ├─── RESTRICT → Abort if children
       └─── SET NULL → Update children
       │
       ↓
[Soft or Hard Delete] ← Based on configuration
       │
       ↓
[Audit Log] ← Record deletion
       │
       ↓
[Return Success/Confirmation]
```

### Mental Model: Recycling vs. Shredding

Think of delete types like **handling documents**:
- **Soft delete:** Put in recycle bin (can recover)
- **Hard delete:** Shred the document (gone forever)
- **Archive:** Put in storage (still accessible but not active)
- **Cascade:** Throw away the folder and all contents
- **Restrict:** Can't throw away folder if it has contents

### Common Delete Bugs

| Bug Type | Symptom | Impact |
|----------|---------|--------|
| Orphaned records | Children exist without parent | Data integrity |
| No cascade warning | Mass deletion without warning | Accidental data loss |
| Soft delete not filtered | Deleted items still appear | Confusing UX |
| No restore option | Can't recover deleted items | Data loss |
| Wrong user can delete | Unauthorized deletion | Security breach |
| Delete without confirm | Accidental deletion | Data loss |

### Delete and Foreign Keys

```
Database Constraint Options:
ON DELETE CASCADE: Child deleted with parent
ON DELETE RESTRICT: Error if children exist
ON DELETE SET NULL: Child FK set to NULL
ON DELETE NO ACTION: Default, may error

Testing Must Verify:
├── Application behavior matches DB constraint
├── Error messages are user-friendly
├── Data integrity maintained
└── Recovery possible if needed
```

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Database query | Check if record exists | After delete | Soft vs hard delete |
| Trash/deleted list | Check deleted items UI | Soft delete systems | Deleted items accessible |
| Direct URL access | Navigate to deleted item | Verify access blocked | 404 or filtered |
| Foreign key check | Query child tables | After parent delete | Orphaned records |
| Audit log | Review deletion log | Audit verification | Who deleted, when |
| API delete | DELETE via Postman | Bypass UI | API behavior |
| Database constraints | Check FK constraints | Schema analysis | Delete rules |
| Restore test | Attempt recovery | Soft delete systems | Recovery works |

---

## Bug Triage for Delete Operations

### Delete Bug Severity

| Bug | Severity | Reasoning |
|-----|----------|-----------|
| Hard delete when soft expected | Critical | Data loss |
| No delete confirmation | High | Accidental deletion risk |
| Cascade deletes without warning | High | Mass data loss risk |
| Orphaned foreign keys | High | Data integrity |
| Deleted items still visible | Medium | Confusing UX |
| Can't restore deleted items | Medium | Missing functionality |
| Unauthorized delete possible | Critical | Security breach |

### Delete Data Integrity Checks

```
After Delete Verify:
├── Item not in active lists
├── Item not accessible by direct URL/ID
├── Child items handled per design
├── Foreign key references updated/removed
├── Audit trail recorded
├── Storage/files cleaned up (if hard delete)
└── Caches invalidated
```

---

## Professional Habits

### Documentation Habit
- **Do:** Document soft vs hard delete behavior
- **Do:** Record cascade rules for each relationship
- **Do:** Note recovery procedures
- **Warning:** Don't assume delete is reversible

### Communication Habit
- **Do:** Clarify delete behavior with team
- **Do:** Report missing delete confirmations
- **Do:** Ask about data retention policies

### Time Management Habit
- **Do:** Test basic delete before cascade
- **Do:** Verify soft delete first (common pattern)
- **Warning:** Don't test hard delete on production data

### Warning Signs
- No "Trash" or "Deleted Items" view → May be hard delete
- No confirmation before delete → Risk of accidents
- Deleted items still in search → Soft delete filter bug
- Error messages unclear about delete failure → UX issue

---

## Modern Practice

### Delete in API Testing

```
API Delete Testing:
DELETE /api/products/123
├── Success: 204 No Content (or 200 with details)
├── Not found: 404
├── Unauthorized: 403
├── Has dependencies: 409 Conflict
└── Business rule: 422 Unprocessable

Soft Delete API:
├── DELETE → Sets is_deleted = true
├── GET (default) → Excludes deleted
├── GET ?include_deleted=true → Shows all
└── POST /restore/123 → Restores item
```

### GDPR and Data Deletion

Compliance requirements:
- Right to erasure (hard delete required)
- Soft delete may not be sufficient
- Audit trail must be maintained
- Must handle cascade to all related data

### Feature Flags and Delete

Delete behavior might be feature-flagged:
- New soft delete system behind flag
- Cascade rules changing
- Recovery period modifications

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│               DELETE TESTING QUICK REFERENCE                │
├─────────────────────────────────────────────────────────────┤
│  DELETE TYPES:                                              │
│  • Soft Delete: is_deleted=true, data kept                  │
│  • Hard Delete: Removed from database                       │
│  • Archive: Moved to separate storage                       │
│                                                             │
│  CASCADE BEHAVIORS:                                         │
│  • CASCADE: Delete children with parent                     │
│  • RESTRICT: Block if children exist                        │
│  • SET NULL: Clear child foreign keys                       │
│                                                             │
│  DELETE TESTS:                                              │
│  □ Item removed from lists after delete                     │
│  □ Item not accessible by direct URL/ID                     │
│  □ Confirmation required before delete                      │
│  □ Unauthorized users cannot delete                         │
│  □ Business rules enforced                                  │
│  □ Cascade/children handled correctly                       │
│                                                             │
│  SOFT DELETE VERIFICATION:                                  │
│  □ Database record exists with deleted flag                 │
│  □ Item filtered from normal queries                        │
│  □ Item visible in Trash/Deleted view                       │
│  □ Restore functionality works                              │
│                                                             │
│  RECOVERY TESTS:                                            │
│  □ Can restore soft-deleted items                           │
│  □ Restored item fully functional                           │
│  □ Related data reconnected                                 │
│  □ Audit trail shows delete and restore                     │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

Before moving to the next lesson, verify you can:
- [ ] Distinguish between soft delete and hard delete
- [ ] Explain cascade delete options and test them
- [ ] Test delete protection mechanisms
- [ ] Verify recovery from soft delete
- [ ] Identify orphaned record issues
- [ ] Test delete permissions and business rules

---

## Mini-Project: Complete Delete Test Suite (35 minutes)

### Scenario
Design a Delete test suite for a blogging platform.

### Entities
```
Blog Post:
- Can have many Comments
- Can have many Tags (many-to-many)
- Has an Author (user)
- Has Featured Image (file)

Delete Rules:
- Post soft delete: post.is_deleted = true
- Comments: CASCADE (delete with post)
- Tags: DETACH (remove relationship, keep tags)
- Image: DELETE file from storage
- Author: RESTRICT (can't delete user with posts)

Recovery:
- Posts can be restored within 30 days
- Restored posts get comments back
- Images should be restorable too
```

### Assignment

**Part 1: Basic Delete Tests (10 minutes)**
Design tests for soft deleting a blog post.

**Part 2: Cascade Tests (10 minutes)**
Design tests for comment cascade and tag detachment.

**Part 3: Protection Tests (10 minutes)**
Design tests for delete confirmation and business rules.

**Part 4: Recovery Tests (5 minutes)**
Design tests for restoring deleted posts.

### Evaluation Criteria
- [ ] Soft delete behavior fully tested
- [ ] Comment cascade deletion verified
- [ ] Tag relationship handling tested
- [ ] Delete protections verified
- [ ] Recovery/restore tests complete
- [ ] Edge cases considered (empty post, 30-day limit)

---

## Next Lesson Preview

In **Lesson 36: Exploratory Testing Fundamentals**, you'll learn a different approach to testing — discovering bugs through intelligent exploration rather than predefined test cases.
