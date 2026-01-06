# Lesson 32: Create Testing: Validation, Defaults, Duplicates

## Module 3: CRUD Testing | Beginner Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Test Create operations thoroughly with all validation scenarios
- Verify default value application
- Test duplicate handling and unique constraint enforcement
- Apply boundary value analysis to Create inputs
- Ensure audit trail and metadata are properly created

---

## Pattern: The Create Testing Framework

```
Create Testing Pattern:
├── VALID CREATION
│   ├── All required fields provided
│   ├── Optional fields populated
│   ├── Minimum valid data
│   └── Maximum complexity data
├── VALIDATION TESTING
│   ├── Required field enforcement
│   ├── Format validation (email, phone, date)
│   ├── Length constraints (min/max)
│   ├── Type validation (numbers, strings)
│   └── Business rule validation
├── DEFAULT VALUES
│   ├── System defaults applied
│   ├── User-editable defaults
│   ├── Timestamp defaults (created_at)
│   └── Status defaults
├── DUPLICATE HANDLING
│   ├── Unique constraints enforced
│   ├── Clear error messaging
│   └── Duplicate detection accuracy
└── METADATA/AUDIT
    ├── Created timestamp
    ├── Created by user
    ├── Initial status set
    └── Audit log entry
```

---

## Core Concepts

### The Create Operation

Create is the **entry point** for all data in your system. If Create doesn't work correctly, you start with bad data that corrupts everything downstream.

> **Key Insight:** Create is where garbage in/garbage out starts. Thorough Create testing prevents data quality issues throughout the application.

### Validation Categories

| Category | Purpose | Examples |
|----------|---------|----------|
| **Presence** | Required fields exist | Name cannot be empty |
| **Format** | Data matches expected pattern | Valid email format |
| **Length** | Data within size limits | Password 8-128 chars |
| **Type** | Correct data type | Age must be number |
| **Range** | Value within bounds | Age must be 0-150 |
| **Business** | Domain-specific rules | End date > Start date |
| **Uniqueness** | No duplicates allowed | Email must be unique |

### Default Value Types

```
Default Value Categories:
├── System Defaults (auto-set, not editable)
│   ├── Created timestamp
│   ├── Created by (current user)
│   ├── Auto-generated ID
│   └── Initial status
├── Configurable Defaults (can be changed)
│   ├── Default country
│   ├── Default currency
│   ├── Default language
│   └── Default notification settings
└── Conditional Defaults (based on context)
    ├── Default assignee (based on department)
    ├── Default category (based on type)
    └── Default due date (based on priority)
```

---

## Analytical Thinking Framework

### Create Test Case Design

```
Create Test Matrix:
├── Happy Path
│   └── All valid data → Success
├── Required Field Tests
│   └── Each required field empty → Validation error
├── Format Tests
│   └── Invalid format for each field → Format error
├── Boundary Tests
│   └── At min/max boundaries → Appropriate behavior
├── Type Tests
│   └── Wrong data types → Type error
├── Unique Constraint Tests
│   └── Duplicate values → Duplicate error
└── Default Tests
    └── Optional fields empty → Defaults applied
```

### Oracle Selection for Create

| Test Type | Oracle | Verification |
|-----------|--------|--------------|
| Valid create | Specification | Data saved as submitted |
| Validation failure | Specification | Error message matches rules |
| Defaults | Specification | Expected defaults applied |
| Duplicates | Specification | Unique constraint enforced |

### Boundary Analysis for Create

```
For each input field, test:
├── Exactly at minimum (valid)
├── One below minimum (invalid)
├── Exactly at maximum (valid)
├── One above maximum (invalid)
├── Empty/null (depends on required)
└── Special characters (depends on field)
```

---

## Micro-Execution Drills

### Drill 1: Required Field Matrix (3 minutes)

A user registration form has: Name*, Email*, Password*, Phone (optional)

Create a test matrix for required field validation:

**Model Solution:**
| Test | Name | Email | Password | Phone | Expected |
|------|------|-------|----------|-------|----------|
| All valid | "John" | "j@x.com" | "Pass123!" | "555-1234" | Success |
| Missing name | empty | "j@x.com" | "Pass123!" | empty | Error: Name required |
| Missing email | "John" | empty | "Pass123!" | empty | Error: Email required |
| Missing password | "John" | "j@x.com" | empty | empty | Error: Password required |
| Optional empty | "John" | "j@x.com" | "Pass123!" | empty | Success |
| All empty | empty | empty | empty | empty | Multiple errors |

---

### Drill 2: Format Validation Tests (4 minutes)

Design validation tests for an email field:

**Model Solution:**
```
EMAIL FIELD VALIDATION TESTS

Valid Formats (should pass):
├── user@example.com (standard)
├── user.name@example.com (with dot)
├── user+tag@example.com (with plus)
├── user@subdomain.example.com (subdomain)
└── a@b.co (minimum valid)

Invalid Formats (should fail):
├── "user" (missing @domain)
├── "@example.com" (missing local part)
├── "user@" (missing domain)
├── "user@.com" (missing domain name)
├── "user@example" (missing TLD)
├── "user name@example.com" (space in local)
├── "user@@example.com" (double @)
├── empty string (if required)
└── "   " (whitespace only)

Edge Cases:
├── Very long email (255 chars) → Check max length
├── International domain → Check IDN support
└── Multiple dots: user..name@example.com → Invalid
```

---

### Drill 3: Duplicate Handling Test (4 minutes)

A product SKU must be unique. Design duplicate tests:

**Model Solution:**
```
SKU DUPLICATE TESTING

SETUP:
- Existing product with SKU: "PROD-001"

TEST CASES:

1. Exact Duplicate
   ├── Create product with SKU: "PROD-001"
   ├── Expected: Error "SKU already exists"
   └── Verify: Original unchanged, no new product

2. Case Sensitivity
   ├── Create product with SKU: "prod-001"
   ├── Expected: Depends on system design
   │   ├── If case-insensitive: Duplicate error
   │   └── If case-sensitive: May succeed
   └── Verify: Documented behavior matches

3. Leading/Trailing Spaces
   ├── Create with SKU: " PROD-001 " (with spaces)
   ├── Expected: Should trim and detect duplicate
   └── Verify: Proper handling

4. Unicode Duplicates
   ├── Create with visually similar chars (0 vs О)
   ├── Expected: Should detect or normalize
   └── Verify: Security consideration

5. After Delete
   ├── Delete product with SKU: "PROD-001"
   ├── Create new product with SKU: "PROD-001"
   ├── Expected: Depends on soft/hard delete
   └── Verify: Documented behavior matches

6. Error Recovery
   ├── Get duplicate error
   ├── Change SKU to unique value
   ├── Submit again
   ├── Expected: Success with new SKU
   └── Verify: Form preserves other data
```

---

### Drill 4: Default Value Verification (4 minutes)

A task creation has these defaults:
- Status: "To Do"
- Priority: "Medium"
- Created date: current timestamp
- Due date: 7 days from now

Write test cases to verify defaults:

**Model Solution:**
```
DEFAULT VALUE VERIFICATION TESTS

Test 1: All Defaults Applied
├── Action: Create task with only required fields (title)
├── Leave status, priority, dates blank
├── Verify:
│   ├── Status = "To Do" (not blank)
│   ├── Priority = "Medium" (not blank)
│   ├── Created date = current time (±1 minute)
│   └── Due date = 7 days from now (±1 minute)
└── Oracle: Specification (documented defaults)

Test 2: Override Defaults
├── Action: Create task with explicit values
├── Set Status = "In Progress", Priority = "High"
├── Verify:
│   ├── Status = "In Progress" (user value)
│   ├── Priority = "High" (user value)
│   └── Dates still defaulted
└── Oracle: User values should override defaults

Test 3: System Defaults Not Editable
├── Action: Try to create with past created date
├── Expected: System should use current time
├── Verify: Created date = current (not user input)
└── Oracle: Security (prevent audit manipulation)

Test 4: Conditional Defaults
├── Action: Create urgent task
├── Expected: Due date might default shorter
├── Verify: Due date matches urgent rules (if any)
└── Oracle: Business rules documented
```

---

## Deep Dive

### How Create Validation Works

```
Create Request Flow:
[User Input]
      │
      ↓
[Client-Side Validation] ← Quick feedback (optional)
      │
      ↓
[Server-Side Validation] ← Authoritative check
      │
      ↓
[Business Rule Check] ← Domain logic
      │
      ↓
[Database Constraints] ← Final enforcement
      │
      ↓
[Success/Error Response]
```

### Mental Model: Border Control

Think of Create validation like **border control**:
- Each validation is a checkpoint
- Invalid data is denied entry
- All checks must pass to enter (create)
- Some checks are quick (format), some require lookup (duplicates)
- Error messages should tell you what's wrong

### Common Create Bugs

| Bug Type | Symptom | Impact |
|----------|---------|--------|
| Missing validation | Invalid data saved | Data quality issues |
| Client-only validation | Bypass via API | Security vulnerability |
| Wrong default | Unexpected values | Confusion, wrong behavior |
| Duplicate allowed | Non-unique data | Data integrity violation |
| Truncation | Data cut off silently | Data loss |
| Timezone issues | Wrong timestamps | Audit inaccuracy |

### Create Testing Efficiency

```
Efficient Create Test Ordering:
1. Happy path (confirm basic create works)
2. Required fields (quick validation coverage)
3. Format validation (field-by-field)
4. Boundaries (min/max for critical fields)
5. Duplicates (if applicable)
6. Defaults (verify after basic create)
7. Edge cases (special scenarios)
```

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Direct API call | POST via Postman | Bypass client validation | Server-side only validation |
| Database inspection | Query after create | Verify persistence | Actual stored values |
| Network tab | Check request body | Data transformation | What's sent vs what you entered |
| Server logs | Review create operation | Validation details | Server-side errors |
| Inspect defaults | Query newly created record | Default verification | Actual default values |
| Unicode testing | Paste special characters | Security testing | Handling of unusual input |
| Large data | Generate max-size input | Boundary testing | Truncation, errors |
| Timestamp validation | Check times | Timezone issues | Created date accuracy |

---

## Bug Triage for Create Operations

### Create Bug Severity

| Bug | Severity | Reasoning |
|-----|----------|-----------|
| Required field not enforced | High | Data integrity at risk |
| Format validation missing | Medium-High | Invalid data enters system |
| Default not applied | Medium | Unexpected behavior |
| Duplicate allowed | High | Data integrity violation |
| Truncation without warning | High | Silent data loss |
| Client-only validation | High | Security vulnerability |
| Wrong error message | Low-Medium | User confusion |
| Slow create | Medium | User experience |

### Validation Gap Indicators

```
Red Flags for Create:
├── Can submit form with empty required fields
├── Invalid email format accepted
├── Duplicate data created without error
├── Data longer than DB field saved (truncated)
├── Negative numbers in quantity fields
├── Future dates for "created at" accepted
└── Scripts/HTML accepted in text fields (XSS)
```

---

## Professional Habits

### Documentation Habit
- **Do:** Document all validation rules tested
- **Do:** Note validation error messages exactly
- **Do:** Record default values observed
- **Warning:** Don't assume validation exists — verify it

### Communication Habit
- **Do:** Report missing validation as security issue
- **Do:** Clarify intended validation rules with team
- **Do:** Share duplicate detection test results

### Time Management Habit
- **Do:** Test required fields first (highest impact)
- **Do:** Use equivalence partitioning (not every invalid format)
- **Warning:** Don't test every possible invalid input

### Warning Signs
- Form submits with empty required fields → Missing validation
- No error message when validation fails → UX issue
- Error says "invalid" without explanation → Unhelpful message
- Different validation in UI vs API → Inconsistency

---

## Modern Practice

### Create in API Testing

```
API Create Testing:
POST /api/users
├── Valid payload → 201 Created + resource
├── Missing required → 400 Bad Request + error
├── Invalid format → 400 Bad Request + field errors
├── Duplicate → 409 Conflict
├── Unauthorized → 401/403
└── Rate limit → 429 Too Many Requests
```

### Validation in Contract Testing

OpenAPI/Swagger specs define validation:
```yaml
properties:
  email:
    type: string
    format: email
    maxLength: 255
  age:
    type: integer
    minimum: 0
    maximum: 150
required:
  - email
```

Contract testing verifies API enforces these rules.

### Create with Feature Flags

New Create validations might be behind flags:
- Test with flag ON (new validation active)
- Test with flag OFF (old behavior)
- Note flag state in bug reports

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│              CREATE TESTING QUICK REFERENCE                 │
├─────────────────────────────────────────────────────────────┤
│  VALIDATION TESTS:                                          │
│  □ Required fields → error when empty                       │
│  □ Format validation → error for invalid                    │
│  □ Length boundaries → error at limits                      │
│  □ Type validation → error for wrong type                   │
│  □ Business rules → error for violations                    │
│  □ Unique constraints → error for duplicates                │
│                                                             │
│  DEFAULT VALUE TESTS:                                       │
│  □ System defaults applied                                  │
│  □ Configurable defaults correct                            │
│  □ User values override defaults                            │
│  □ Timestamps accurate                                      │
│                                                             │
│  DUPLICATE TESTS:                                           │
│  □ Exact duplicate blocked                                  │
│  □ Case handling (sensitive or not?)                        │
│  □ Whitespace handling                                      │
│  □ Clear error message                                      │
│                                                             │
│  BOUNDARY VALUES:                                           │
│  Min: [test at] [test below]                                │
│  Max: [test at] [test above]                                │
│  Empty/null: [test based on required]                       │
│                                                             │
│  VERIFY AFTER CREATE:                                       │
│  □ Data saved matches input                                 │
│  □ Defaults applied correctly                               │
│  □ Timestamps accurate                                      │
│  □ Audit trail created                                      │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

Before moving to the next lesson, verify you can:
- [ ] Design validation tests for required fields
- [ ] Create format validation test cases
- [ ] Test boundary values for input fields
- [ ] Verify default value application
- [ ] Test duplicate detection and handling
- [ ] Identify common Create validation bugs

---

## Mini-Project: Complete Create Test Suite (35 minutes)

### Scenario
Design and document a complete Create test suite for a "Product" entity.

### Product Entity
```
Product:
- Name* (required, 3-100 chars)
- SKU* (required, unique, alphanumeric, 5-20 chars)
- Price* (required, positive number, max 99999.99)
- Description (optional, max 1000 chars)
- Category* (required, from predefined list)
- In Stock (default: true)
- Created Date (system default)
- Created By (system default)
```

### Assignment

**Part 1: Validation Test Cases (15 minutes)**
Design test cases for each field's validation.

**Part 2: Default Value Tests (10 minutes)**
Design tests to verify default values.

**Part 3: Duplicate Tests (10 minutes)**
Design tests for SKU uniqueness.

### Template

```
PRODUCT CREATE TEST SUITE

VALIDATION TESTS:
Name:
- [ ] Valid: ...
- [ ] Invalid: ...

SKU:
- [ ] Valid: ...
- [ ] Invalid: ...

[Continue for all fields]

DEFAULT VALUE TESTS:
- [ ] In Stock default: ...
- [ ] Timestamps: ...

DUPLICATE TESTS:
- [ ] Exact duplicate SKU: ...
- [ ] Case variations: ...
```

### Evaluation Criteria
- [ ] All required fields have validation tests
- [ ] Boundary values tested for length constraints
- [ ] Format validation tested for appropriate fields
- [ ] Default value verification complete
- [ ] Duplicate handling tested thoroughly

---

## Next Lesson Preview

In **Lesson 33: Read Testing: Retrieval, Filtering, Sorting, Pagination**, you'll learn how to test data retrieval operations — ensuring users can find and view the data they need.
