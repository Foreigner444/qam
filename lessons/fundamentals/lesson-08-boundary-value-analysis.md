# Lesson 8: Boundary Value Analysis: Testing Edges

## Module F2: Test Case Design | Foundations Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Explain why bugs cluster at boundaries
- Identify boundary values for any range
- Apply two-value and three-value boundary techniques
- Combine boundary analysis with equivalence partitioning

---

## Pattern: Boundary Value Analysis Framework

```
Boundary Value Analysis (BVA):
├── PRINCIPLE: Bugs are more likely at boundary edges
│              than in the middle of partitions
│
├── BOUNDARY POINTS:
│   ├── Minimum value
│   ├── Just below minimum (min - 1)
│   ├── Just above minimum (min + 1)
│   ├── Maximum value
│   ├── Just below maximum (max - 1)
│   └── Just above maximum (max + 1)
│
└── GOAL: Find off-by-one errors and boundary mishandling
```

---

## Core Concepts

### Why Boundaries Are Bug-Prone

```
Common Boundary Bugs:
├── OFF-BY-ONE: Using > instead of >=
│   └── if (age > 18) // Should be >= 18
│
├── WRONG OPERATOR: Using < instead of <=
│   └── if (qty < 100) // Should be <= 100
│
├── MISSING BOUNDARY: Not testing exact boundary
│   └── Tested 17 and 19, but not 18
│
└── INCLUSIVE/EXCLUSIVE: Misunderstanding boundary type
    └── "Up to 100" — does it include 100?
```

### Two-Value Boundary Testing

**Minimum approach:** Test at boundary and just outside.

```
For range 1-100:
├── At lower boundary: 1 (valid)
├── Below lower boundary: 0 (invalid)
├── At upper boundary: 100 (valid)
└── Above upper boundary: 101 (invalid)

Total: 4 boundary tests
```

### Three-Value Boundary Testing

**Robust approach:** Test at boundary, just inside, and just outside.

```
For range 1-100:
├── Below lower boundary: 0 (invalid)
├── At lower boundary: 1 (valid)
├── Just above lower: 2 (valid)
├── Just below upper: 99 (valid)
├── At upper boundary: 100 (valid)
└── Above upper boundary: 101 (invalid)

Total: 6 boundary tests
```

### When to Use Which Approach

| Approach | When to Use | Test Count |
|----------|-------------|------------|
| Two-value | Low-risk, simple validation | 4 per range |
| Three-value | High-risk, complex logic | 6 per range |
| Extended | Critical boundaries | 7+ per range |

---

## Analytical Thinking Framework

### Boundary Identification Process

```
Boundary Identification:
├── 1. IDENTIFY the range
│   └── "Age must be 18-65"
│
├── 2. DETERMINE boundary type
│   ├── Inclusive: 18 and 65 are valid
│   └── Exclusive: 18 and 65 are invalid
│
├── 3. CALCULATE boundary values
│   ├── Lower boundary: 18
│   ├── Below lower: 17
│   ├── Above lower: 19
│   ├── Below upper: 64
│   ├── Upper boundary: 65
│   └── Above upper: 66
│
└── 4. VERIFY boundary type with oracle
    └── Check specification for inclusive/exclusive
```

### Boundary Value Table

For inclusive range [MIN, MAX]:

| Value | Description | Expected |
|-------|-------------|----------|
| MIN - 1 | Below minimum | Invalid |
| MIN | At minimum | Valid |
| MIN + 1 | Above minimum | Valid |
| Nominal | Middle of range | Valid |
| MAX - 1 | Below maximum | Valid |
| MAX | At maximum | Valid |
| MAX + 1 | Above maximum | Invalid |

### Oracle for Boundaries

| Boundary Type | Oracle Question |
|---------------|-----------------|
| Inclusive | "Does the spec say 'up to AND including'?" |
| Exclusive | "Does the spec say 'up to but not including'?" |
| Ambiguous | "What does the user expect?" |

---

## Micro-Execution Drills

### Drill 1: Identify Boundaries (2 minutes)

For a discount field accepting 0-50%, list all boundary values:

**Model Solution:**
| Value | Description | Expected |
|-------|-------------|----------|
| -1 | Below minimum | Invalid |
| 0 | At minimum | Valid |
| 1 | Above minimum | Valid |
| 25 | Nominal | Valid |
| 49 | Below maximum | Valid |
| 50 | At maximum | Valid |
| 51 | Above maximum | Invalid |

### Drill 2: Text Length Boundaries (3 minutes)

For a "Username" field with length 3-20 characters, identify boundaries:

**Model Solution:**
| Test Case | Value | Length | Expected |
|-----------|-------|--------|----------|
| TC1 | "ab" | 2 | Invalid - too short |
| TC2 | "abc" | 3 | Valid - at minimum |
| TC3 | "abcd" | 4 | Valid - above minimum |
| TC4 | "abcdefghij" | 10 | Valid - nominal |
| TC5 | "abcdefghijklmnopqrs" | 19 | Valid - below maximum |
| TC6 | "abcdefghijklmnopqrst" | 20 | Valid - at maximum |
| TC7 | "abcdefghijklmnopqrstu" | 21 | Invalid - too long |

### Drill 3: Date Boundaries (3 minutes)

For a birth date field accepting dates from 1900-01-01 to today (2024-01-15), identify boundaries:

**Model Solution:**
| Boundary | Value | Expected |
|----------|-------|----------|
| Before minimum | 1899-12-31 | Invalid |
| At minimum | 1900-01-01 | Valid |
| After minimum | 1900-01-02 | Valid |
| Before maximum | 2024-01-14 | Valid |
| At maximum | 2024-01-15 | Valid |
| After maximum | 2024-01-16 | Invalid |
| Future date | 2025-01-01 | Invalid |

### Drill 4: Combine with Partitioning (4 minutes)

For a "Number of Items" field (1-999), create combined EP + BVA test cases:

**Model Solution:**
```
Partitions + Boundaries:
├── INVALID LOW PARTITION:
│   ├── -1 (negative - invalid)
│   └── 0 (boundary - invalid)
│
├── VALID PARTITION with boundaries:
│   ├── 1 (lower boundary - valid)
│   ├── 2 (above lower - valid)
│   ├── 500 (nominal - valid)
│   ├── 998 (below upper - valid)
│   └── 999 (upper boundary - valid)
│
├── INVALID HIGH PARTITION:
│   └── 1000 (above upper - invalid)
│
└── INVALID TYPE PARTITION:
    ├── 1.5 (decimal - invalid)
    └── "abc" (non-numeric - invalid)

Total: 10 test cases
```

---

## Deep Dive: Complex Boundary Scenarios

### Multiple Range Boundaries

When multiple inputs have ranges, test boundaries for each:

```
Shipping Calculator:
├── Weight: 0.1 - 50 lbs
├── Length: 1 - 60 inches
└── Width: 1 - 40 inches

Boundary Test Strategy:
├── Test each dimension's boundaries independently
│   └── 4-6 tests per dimension = 12-18 tests
│
├── Test boundary combinations (if interacting)
│   └── Weight at boundary + Length at boundary
│
└── Prioritize based on risk
```

### Date Boundaries

Dates have special boundary considerations:

```
Date Boundaries:
├── Calendar boundaries:
│   ├── Month end: Jan 31, Feb 28/29, etc.
│   ├── Year end: Dec 31
│   └── Leap year: Feb 29
│
├── Business boundaries:
│   ├── Fiscal year end
│   ├── Quarter boundaries
│   └── Holiday dates
│
└── System boundaries:
    ├── Unix epoch: 1970-01-01
    ├── Y2K: 2000-01-01
    └── 32-bit limit: 2038-01-19
```

### Mental Model: The Fence Post Problem

```
Classic boundary bug visualization:

If you have 10 fence posts, how many sections?
├── Wrong answer: 10 sections
└── Right answer: 9 sections (n-1)

||   ||   ||   ||   ||   ||   ||   ||   ||   ||
1    2    3    4    5    6    7    8    9    10 (posts)
  1    2    3    4    5    6    7    8    9    (sections)

This is why boundaries are bug-prone!
```

### When BVA Doesn't Apply

- **Discrete values:** Color selection (Red, Blue, Green) - no boundaries
- **Boolean:** True/False - no boundaries
- **Unordered sets:** Categories with no sequence
- **Extremely large ranges:** Boundaries may not be meaningful

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Spec analysis | Find min/max values | Before testing | Explicit boundaries |
| UI inspection | Check field attributes | During testing | HTML max/min attributes |
| Error messages | Note different errors at boundaries | During testing | Boundary-specific errors |
| Database check | Verify stored values | After testing | Truncation, rounding |
| Code review | Look for comparison operators | If available | < vs <=, > vs >= |

---

## Bug Triage: Boundary Bugs

### Common Boundary Bug Patterns

| Bug Pattern | Symptom | Likely Cause |
|-------------|---------|--------------|
| Off-by-one low | Min value rejected | Used > instead of >= |
| Off-by-one high | Max value rejected | Used < instead of <= |
| Truncation | Value cut off | Field size limit |
| Overflow | Unexpected behavior | Value too large |
| Rounding | Slight differences | Float precision |

### Boundary Bug Report Template

```
Title: [Field] rejects valid value at [boundary type] boundary

Boundary Tested: [minimum/maximum]
Test Value: [exact value]
Expected Behavior: [based on spec]
Actual Behavior: [what happened]

Related Tests:
├── Value at boundary - 1: [result]
├── Value at boundary: [result] ← BUG
├── Value at boundary + 1: [result]

Oracle: [Specification says...]

Root Cause Hypothesis: [> used instead of >=]
```

---

## Professional Habits

### Documentation
- Always document boundary values tested
- Note whether boundaries are inclusive or exclusive
- Record any ambiguous boundary decisions

### Communication
- Clarify ambiguous boundaries with developers/PMs before testing
- Report boundary bugs with clear context
- Suggest boundary test cases during story grooming

### Time Management
- Prioritize boundaries over middle-of-range testing
- Use boundary + partition representative (not all values)
- Automate boundary tests for regression

### Warning: Boundary Obsession
Not every field needs exhaustive boundary testing. Focus on:
- User-input fields
- Business-critical calculations
- Security-related constraints

---

## Modern Practice: Boundary Testing Automation

```
Automated Boundary Testing:
├── PROPERTY-BASED TESTING:
│   └── Generate random values including boundaries
│
├── MUTATION TESTING:
│   └── Verify tests catch boundary operator changes
│
└── BOUNDARY GENERATORS:
    └── Tools that auto-generate boundary values

Example (Jest):
describe('age validation', () => {
  const boundaries = [
    { value: 17, valid: false, desc: 'below min' },
    { value: 18, valid: true, desc: 'at min' },
    { value: 65, valid: true, desc: 'at max' },
    { value: 66, valid: false, desc: 'above max' },
  ];
  
  boundaries.forEach(({ value, valid, desc }) => {
    test(`age ${value} (${desc}) should be ${valid}`, () => {
      expect(isValidAge(value)).toBe(valid);
    });
  });
});
```

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│  BOUNDARY VALUE ANALYSIS QUICK REFERENCE                    │
├─────────────────────────────────────────────────────────────┤
│  PRINCIPLE                                                  │
│  Bugs cluster at boundaries more than middle of ranges      │
├─────────────────────────────────────────────────────────────┤
│  TWO-VALUE (4 tests for range [MIN, MAX])                   │
│  • MIN - 1 (invalid)                                        │
│  • MIN (valid)                                              │
│  • MAX (valid)                                              │
│  • MAX + 1 (invalid)                                        │
├─────────────────────────────────────────────────────────────┤
│  THREE-VALUE (6 tests for range [MIN, MAX])                 │
│  • MIN - 1 (invalid)                                        │
│  • MIN (valid)                                              │
│  • MIN + 1 (valid)                                          │
│  • MAX - 1 (valid)                                          │
│  • MAX (valid)                                              │
│  • MAX + 1 (invalid)                                        │
├─────────────────────────────────────────────────────────────┤
│  COMMON BUG TYPES                                           │
│  • Off-by-one: > instead of >=                              │
│  • Wrong operator: < instead of <=                          │
│  • Inclusive/Exclusive confusion                            │
├─────────────────────────────────────────────────────────────┤
│  ORACLE QUESTION                                            │
│  "Is this boundary inclusive or exclusive?"                 │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

**You're ready for the next lesson when:**
- [ ] You can explain why bugs cluster at boundaries
- [ ] You can identify all boundary values for a given range
- [ ] You can apply two-value and three-value boundary testing
- [ ] You can combine BVA with equivalence partitioning
- [ ] You can identify off-by-one bug patterns
- [ ] You know when BVA is not applicable

---

## Mini-Project: Boundary Analysis

**Scenario:** An e-commerce checkout has these fields:
- Quantity: 1-99 items
- Coupon code: 4-12 characters
- Shipping ZIP: 5 digits (10000-99999)
- Tip percentage: 0-30%
- Delivery date: Tomorrow to 30 days from today

**Task:**
1. Identify all boundaries for each field
2. Create a boundary value test matrix
3. Write 15 test cases using three-value BVA
4. Identify any date-specific boundary considerations
5. Note which boundaries have highest bug risk

**Deliverable:** Boundary analysis document with test cases

**Time:** 30 minutes

---

## Next Lesson Preview

**Lesson 9: Decision Tables: Complex Logic Testing**

You'll learn to test complex business rules:
- When decision tables are useful
- How to construct decision tables
- Combining conditions and actions
- Reducing decision tables for efficiency

---

*Module F2: Test Case Design | Lesson 8 of 5 | Foundations Level*
