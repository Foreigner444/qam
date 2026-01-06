# Lesson 7: Equivalence Partitioning: Grouping Inputs

## Module F2: Test Case Design | Foundations Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Explain the concept of equivalence partitioning
- Identify valid and invalid equivalence partitions
- Apply partitioning to reduce test cases while maintaining coverage
- Recognize when partitioning is effective and when it isn't

---

## Pattern: Equivalence Partitioning Framework

```
Equivalence Partitioning:
├── PRINCIPLE: If one value in a partition passes/fails,
│              all values in that partition likely pass/fail
│
├── GOAL: Reduce test cases while maintaining coverage
│
├── PARTITION TYPES:
│   ├── VALID: Values the system should accept
│   └── INVALID: Values the system should reject
│
└── PROCESS:
    1. Identify input conditions
    2. Divide into partitions
    3. Select one representative from each partition
    4. Create test cases
```

---

## Core Concepts

### What is Equivalence Partitioning?

**Definition:** A test design technique that divides input data into groups (partitions) where all values in a partition are expected to behave the same way.

```
Example: Age field accepts 18-65

Without Partitioning:
├── Test: 18 → Pass
├── Test: 19 → Pass
├── Test: 20 → Pass
├── ... (47 more tests)
└── Test: 65 → Pass
Total: 48 tests (inefficient!)

With Partitioning:
├── Partition 1: Age < 18 (invalid) → Test: 10
├── Partition 2: Age 18-65 (valid) → Test: 30
├── Partition 3: Age > 65 (invalid) → Test: 70
Total: 3 tests (efficient!)
```

### The Core Assumption

> **If the system handles one value in a partition correctly, it will handle all values in that partition correctly.**

This assumption holds when the system processes all values in the partition with the same code path.

### Identifying Partitions

```
Partition Identification Process:
├── 1. IDENTIFY the input condition
│   └── "Age must be between 18 and 65"
│
├── 2. DETERMINE the data type
│   └── Integer
│
├── 3. FIND valid partitions
│   └── 18 ≤ age ≤ 65
│
├── 4. FIND invalid partitions
│   ├── age < 18 (too young)
│   ├── age > 65 (too old)
│   ├── age = negative (invalid)
│   ├── age = non-numeric (invalid type)
│   └── age = empty (missing)
│
└── 5. SELECT representatives
    └── One value from each partition
```

---

## Analytical Thinking Framework

### Partition Categories

| Category | Description | Examples |
|----------|-------------|----------|
| **Range** | Numeric boundaries | 1-100, 18-65 |
| **Set** | Discrete valid values | {Red, Green, Blue} |
| **Boolean** | True/False | Checkbox on/off |
| **Format** | Pattern matching | Email, phone, date |
| **Size** | Length constraints | 1-50 characters |

### Oracle Integration

For each partition, identify the oracle:

| Partition Type | Expected Behavior | Oracle |
|----------------|-------------------|--------|
| Valid | System accepts input | Specification |
| Invalid (too low) | System rejects with error | Specification |
| Invalid (too high) | System rejects with error | Specification |
| Invalid (wrong type) | System shows validation error | User Expectation |

### Common Partition Patterns

```
Numeric Range Input:
├── Below minimum (invalid)
├── At minimum (valid boundary)
├── Between min and max (valid)
├── At maximum (valid boundary)
├── Above maximum (invalid)
├── Zero (often edge case)
├── Negative (often invalid)
└── Non-numeric (invalid type)

Text Input:
├── Empty string (invalid?)
├── Minimum length (valid boundary)
├── Valid length (valid)
├── Maximum length (valid boundary)
├── Above max length (invalid)
├── Special characters (depends)
└── Unicode characters (depends)

Selection Input (dropdown, radio):
├── Each valid option
├── No selection (invalid?)
└── Invalid value (if manually submitted)
```

---

## Micro-Execution Drills

### Drill 1: Identify Partitions (3 minutes)

For a "Quantity" field that accepts 1-99, identify all partitions:

| Partition | Range | Type | Representative |
|-----------|-------|------|----------------|
| ? | ? | ? | ? |

**Model Solution:**
| Partition | Range | Type | Representative |
|-----------|-------|------|----------------|
| P1 | qty < 1 | Invalid | 0 |
| P2 | 1 ≤ qty ≤ 99 | Valid | 50 |
| P3 | qty > 99 | Invalid | 100 |
| P4 | negative | Invalid | -5 |
| P5 | non-integer | Invalid | 2.5 |
| P6 | non-numeric | Invalid | "abc" |
| P7 | empty | Invalid | "" |

### Drill 2: Email Partitions (3 minutes)

Identify equivalence partitions for an email field:

**Model Solution:**
```
Email Partitions:
├── VALID:
│   ├── Standard format: user@domain.com
│   ├── Subdomain: user@sub.domain.com
│   ├── With plus: user+tag@domain.com
│   └── Various TLDs: user@domain.io, user@domain.co.uk
│
├── INVALID:
│   ├── Missing @: userdomain.com
│   ├── Missing domain: user@
│   ├── Missing username: @domain.com
│   ├── Missing TLD: user@domain
│   ├── Double @: user@@domain.com
│   ├── Spaces: user name@domain.com
│   ├── Invalid chars: user<>@domain.com
│   └── Empty: ""
```

### Drill 3: Partition to Test Cases (3 minutes)

Convert these partitions into test cases:

**Input:** Password (8-20 chars, at least 1 uppercase, 1 number)

```
Partitions:
├── P1: Valid password
├── P2: Too short (< 8)
├── P3: Too long (> 20)
├── P4: No uppercase
├── P5: No number
├── P6: Empty
```

**Model Solution:**
| TC | Partition | Test Data | Expected Result |
|----|-----------|-----------|-----------------|
| TC1 | P1 (Valid) | Test@123! | Accepted |
| TC2 | P2 (Short) | Test@1 | Error: "Min 8 characters" |
| TC3 | P3 (Long) | Test@123456789012345678 | Error: "Max 20 characters" |
| TC4 | P4 (No upper) | test@123! | Error: "Needs uppercase" |
| TC5 | P5 (No number) | Test@test! | Error: "Needs number" |
| TC6 | P6 (Empty) | "" | Error: "Required" |

### Drill 4: Multiple Input Partitions (4 minutes)

For a shipping calculator with:
- Weight: 1-50 lbs
- Destination: US, Canada, International

How many partitions? How many test cases minimum?

**Model Solution:**
```
Weight Partitions: 5
├── P1: weight < 1 (invalid)
├── P2: 1 ≤ weight ≤ 50 (valid)
├── P3: weight > 50 (invalid)
├── P4: non-numeric (invalid)
└── P5: empty (invalid)

Destination Partitions: 4
├── P1: US (valid)
├── P2: Canada (valid)
├── P3: International (valid)
└── P4: None selected (invalid)

Minimum Test Cases:
├── For weight alone: 5 tests
├── For destination alone: 4 tests
├── Combined (if independent): 5 + 4 = 9 tests
└── Combined (if interacting): up to 5 × 4 = 20 tests
```

---

## Deep Dive: When Partitioning Works and Fails

### When Partitioning is Effective

```
Effective When:
├── System uses same code for all values in partition
├── Input processing is straightforward
├── Requirements clearly define valid/invalid
└── You can identify meaningful boundaries
```

### When Partitioning Fails

```
Ineffective When:
├── Values in "same" partition are processed differently
│   └── Example: Tax calculation differs at $1000 threshold
│
├── Interactions between inputs matter
│   └── Example: Discount depends on both quantity AND customer type
│
├── Edge cases have special handling
│   └── Example: Zero handled specially, empty handled specially
│
└── Business rules are complex
    └── Example: Eligibility depends on age AND income AND location
```

### Mental Model: The Assumption Test

Before using a representative from a partition, ask:

> "If this test passes, am I confident ALL values in this partition will pass?"

If the answer is "no" or "maybe," you may need to split the partition.

### The Hidden Partition Problem

Sometimes partitions aren't obvious:

```
Example: Discount field (0-100%)
├── Obvious partitions: <0, 0-100, >100
├── HIDDEN partitions:
│   ├── 0% (no discount - special case?)
│   ├── 100% (free - special case?)
│   ├── >50% (needs manager approval?)
│   └── Decimal values (33.33%?)
```

Always ask: "Are there any business rules that create hidden boundaries?"

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Requirements analysis | Read specs for boundaries | Before test design | Explicit ranges, valid values |
| Developer interview | Ask about code paths | During test design | Hidden thresholds, special cases |
| Exploratory testing | Try values in each partition | After initial testing | Unexpected behavior |
| Code review | Look at conditionals | If available | Hidden boundaries in code |
| Error message analysis | Note different errors | During testing | Different handling = different partition |

---

## Bug Triage: Partition-Based Analysis

### Bugs Often Found at Partition Boundaries

| Bug Type | Partition Issue | Example |
|----------|-----------------|---------|
| Off-by-one | Boundary mishandled | Age 18 rejected when should accept |
| Missing validation | Invalid partition not checked | Negative age accepted |
| Wrong error | Same error for different invalids | "Invalid" for everything |
| Type coercion | Non-numeric not rejected | "12abc" accepted as 12 |

### Defect Report with Partition Context

```
Title: Age field accepts values above maximum

Partition Affected: P3 (age > 65)
Representative Tested: 70
Expected: Error message "Age must be 65 or below"
Actual: Age 70 accepted, form submits

Oracle: Specification - Registration requirements doc
Additional Partition Tests:
├── Age 66: Also accepted (BUG)
├── Age 100: Also accepted (BUG)
└── Age 999: Also accepted (BUG)

Conclusion: Upper boundary validation missing
```

---

## Professional Habits

### Documentation
- Document your partition analysis before writing test cases
- Note why you chose each representative value
- Record any hidden partitions discovered during testing

### Communication
- Explain partitioning to stakeholders: "I can reduce 50 tests to 8 by testing representative values"
- Share partition analysis in test planning
- Flag when partitioning assumptions fail

### Time Management
- Invest time in partition analysis upfront
- Don't test every value—trust the partitioning
- Return to expand testing if bugs suggest hidden partitions

### Warning: Blind Trust in Partitioning
Partitioning is efficient but not foolproof. If you find a bug, test more values in that partition—your assumption may have been wrong.

---

## Modern Practice: Partitioning in Test Automation

```
Automated Partition Testing:
├── PARAMETERIZED TESTS:
│   └── One test, multiple representative inputs
│
├── DATA-DRIVEN TESTS:
│   └── Test data includes all partition representatives
│
└── BOUNDARY TEST GENERATION:
    └── Tools auto-generate boundary values

Example (Jest):
test.each([
  [0, 'invalid'],      // Below min
  [1, 'valid'],        // At min
  [50, 'valid'],       // Middle
  [99, 'valid'],       // At max
  [100, 'invalid'],    // Above max
])('quantity %i should be %s', (qty, expected) => {
  expect(validate(qty)).toBe(expected);
});
```

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│  EQUIVALENCE PARTITIONING QUICK REFERENCE                   │
├─────────────────────────────────────────────────────────────┤
│  PRINCIPLE                                                  │
│  If one value passes/fails, all values in partition do too  │
├─────────────────────────────────────────────────────────────┤
│  PARTITION TYPES                                            │
│  • Valid: System should accept                              │
│  • Invalid: System should reject                            │
├─────────────────────────────────────────────────────────────┤
│  COMMON PARTITIONS (Numeric Range 1-100)                    │
│  • P1: value < 1 (invalid - too low)                        │
│  • P2: 1 ≤ value ≤ 100 (valid)                              │
│  • P3: value > 100 (invalid - too high)                     │
│  • P4: negative (invalid)                                   │
│  • P5: non-numeric (invalid type)                           │
│  • P6: empty (invalid - missing)                            │
├─────────────────────────────────────────────────────────────┤
│  PROCESS                                                    │
│  1. Identify input conditions                               │
│  2. Divide into partitions                                  │
│  3. Select one representative per partition                 │
│  4. Create test cases                                       │
├─────────────────────────────────────────────────────────────┤
│  WARNING                                                    │
│  Ask: "Are there hidden business rules creating partitions?"│
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

**You're ready for the next lesson when:**
- [ ] You can explain why partitioning reduces test cases
- [ ] You can identify valid and invalid partitions for any input
- [ ] You can select appropriate representative values
- [ ] You understand when partitioning assumptions might fail
- [ ] You can recognize hidden partitions from business rules
- [ ] You can document partition analysis professionally

---

## Mini-Project: Partition Analysis

**Scenario:** A job application form has these fields:
- Age: 16-70
- Years of Experience: 0-50
- Salary Expectation: $20,000 - $500,000
- Education: High School, Bachelor's, Master's, PhD
- Availability: Immediate, 2 weeks, 1 month, 3 months

**Task:**
1. Identify all partitions for each field
2. Calculate total partitions
3. Select representative values for each partition
4. Create a partition matrix showing all partitions
5. Write 10 test cases covering the most important partitions

**Deliverable:** Partition analysis document with test cases

**Time:** 30 minutes

---

## Next Lesson Preview

**Lesson 8: Boundary Value Analysis: Testing Edges**

You'll learn to test the most bug-prone areas:
- Why bugs cluster at boundaries
- How to identify boundary values
- Two-value vs. three-value boundary testing
- Combining boundaries with partitions

---

*Module F2: Test Case Design | Lesson 7 of 5 | Foundations Level*
