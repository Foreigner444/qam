# Lesson 9: Decision Tables: Complex Logic Testing

## Module F2: Test Case Design | Foundations Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Recognize when decision tables are the right technique
- Construct decision tables from complex requirements
- Map conditions and actions to test cases
- Optimize decision tables by eliminating redundant rules

---

## Pattern: Decision Table Framework

```
Decision Table Structure:
├── CONDITIONS: Input factors that affect outcome
│   └── Rows at top showing each condition
│
├── CONDITION VALUES: True(T), False(F), or Don't Care(-)
│   └── Columns showing combinations
│
├── ACTIONS: Outcomes based on condition combinations
│   └── Rows at bottom showing each action
│
├── ACTION VALUES: Yes(X), No(blank), or specific value
│   └── Mark which actions apply to each rule
│
└── RULES: Each column = one unique combination to test
```

---

## Core Concepts

### When to Use Decision Tables

Decision tables are ideal when:
- Multiple conditions affect the outcome
- Business logic involves IF-THEN rules
- You need to verify all combinations
- Requirements describe complex eligibility/pricing

```
Decision Table Indicators:
├── "If customer is premium AND order > $100..."
├── "When payment fails AND retry count < 3..."
├── "User gets discount if member OR order > $50..."
└── Multiple conditions with different outcomes
```

### Basic Decision Table Structure

**Example:** Free shipping eligibility

Requirements:
- Premium member: Free shipping
- Order over $50: Free shipping
- Otherwise: Shipping $9.99

```
┌────────────────────┬──────┬──────┬──────┬──────┐
│ CONDITIONS         │ R1   │ R2   │ R3   │ R4   │
├────────────────────┼──────┼──────┼──────┼──────┤
│ Premium Member?    │ T    │ T    │ F    │ F    │
│ Order > $50?       │ T    │ F    │ T    │ F    │
├────────────────────┼──────┼──────┼──────┼──────┤
│ ACTIONS            │      │      │      │      │
├────────────────────┼──────┼──────┼──────┼──────┤
│ Free Shipping      │ X    │ X    │ X    │      │
│ Charge $9.99       │      │      │      │ X    │
└────────────────────┴──────┴──────┴──────┴──────┘
```

**Number of Rules:** 2^n where n = number of boolean conditions
- 2 conditions → 4 rules
- 3 conditions → 8 rules
- 4 conditions → 16 rules

### From Decision Table to Test Cases

Each rule becomes a test case:

```
Rule R1 → Test Case TC-SHIP-001:
├── Precondition: User is premium member
├── Test Data: Order total = $75 (> $50)
├── Expected: Free shipping applied

Rule R4 → Test Case TC-SHIP-004:
├── Precondition: User is NOT premium member
├── Test Data: Order total = $35 (< $50)
├── Expected: Shipping charge $9.99
```

---

## Analytical Thinking Framework

### Building a Decision Table

```
Decision Table Construction:
├── 1. IDENTIFY CONDITIONS
│   └── List all factors that affect outcome
│
├── 2. IDENTIFY ACTIONS
│   └── List all possible outcomes
│
├── 3. CREATE ALL COMBINATIONS
│   └── 2^n columns for n boolean conditions
│
├── 4. MARK ACTIONS FOR EACH RULE
│   └── Which actions apply to each combination?
│
└── 5. VALIDATE WITH ORACLE
    └── Does each rule match requirements?
```

### Oracle Integration

For each rule, verify against oracle:

| Rule | Conditions | Action | Oracle Verification |
|------|------------|--------|---------------------|
| R1 | Premium=T, Amount>$50=T | Free | Spec 3.1: Premium always free |
| R2 | Premium=T, Amount>$50=F | Free | Spec 3.1: Premium always free |
| R3 | Premium=F, Amount>$50=T | Free | Spec 3.2: >$50 qualifies |
| R4 | Premium=F, Amount>$50=F | $9.99 | Spec 3.3: Standard rate |

### Identifying Conditions and Actions

```
Condition Indicators in Requirements:
├── "If...", "When...", "Where..."
├── "Provided that...", "Given that..."
├── "In case of...", "Assuming..."
└── Boolean attributes: active, verified, valid

Action Indicators in Requirements:
├── "Then...", "System shall..."
├── "Display...", "Calculate..."
├── "Grant...", "Deny..."
└── Outcome descriptions
```

---

## Micro-Execution Drills

### Drill 1: Identify Conditions and Actions (3 minutes)

From this requirement, list conditions and actions:

> "A loan is approved if the credit score is above 700 AND income is above $50,000. If only credit score is above 700, request additional documentation. If neither condition is met, reject the application."

**Model Solution:**
```
Conditions:
├── C1: Credit score > 700
└── C2: Income > $50,000

Actions:
├── A1: Approve loan
├── A2: Request additional documentation
└── A3: Reject application
```

### Drill 2: Build the Decision Table (4 minutes)

Using the conditions and actions from Drill 1, build the decision table:

**Model Solution:**
```
┌────────────────────┬──────┬──────┬──────┬──────┐
│ CONDITIONS         │ R1   │ R2   │ R3   │ R4   │
├────────────────────┼──────┼──────┼──────┼──────┤
│ Credit > 700?      │ T    │ T    │ F    │ F    │
│ Income > $50K?     │ T    │ F    │ T    │ F    │
├────────────────────┼──────┼──────┼──────┼──────┤
│ ACTIONS            │      │      │      │      │
├────────────────────┼──────┼──────┼──────┼──────┤
│ Approve Loan       │ X    │      │      │      │
│ Request Docs       │      │ X    │      │      │
│ Reject             │      │      │ X    │ X    │
└────────────────────┴──────┴──────┴──────┴──────┘
```

### Drill 3: Three Conditions (5 minutes)

Build a decision table for insurance discount:

> "Discount applies if: (1) No claims in past year, (2) Over 25 years old, (3) Multiple policies. Any combination of 2+ conditions = 10% discount. All 3 = 20% discount. Less than 2 = no discount."

**Model Solution:**
```
┌────────────────────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┐
│ CONDITIONS         │ R1   │ R2   │ R3   │ R4   │ R5   │ R6   │ R7   │ R8   │
├────────────────────┼──────┼──────┼──────┼──────┼──────┼──────┼──────┼──────┤
│ No claims?         │ T    │ T    │ T    │ T    │ F    │ F    │ F    │ F    │
│ Over 25?           │ T    │ T    │ F    │ F    │ T    │ T    │ F    │ F    │
│ Multiple policies? │ T    │ F    │ T    │ F    │ T    │ F    │ T    │ F    │
├────────────────────┼──────┼──────┼──────┼──────┼──────┼──────┼──────┼──────┤
│ ACTIONS            │      │      │      │      │      │      │      │      │
├────────────────────┼──────┼──────┼──────┼──────┼──────┼──────┼──────┼──────┤
│ 20% Discount       │ X    │      │      │      │      │      │      │      │
│ 10% Discount       │      │ X    │ X    │      │ X    │      │      │      │
│ No Discount        │      │      │      │ X    │      │ X    │ X    │ X    │
└────────────────────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┘

Count: R1=3 true (20%), R2/R3/R5=2 true (10%), R4/R6/R7/R8=0-1 true (0%)
```

### Drill 4: Convert to Test Cases (3 minutes)

Write test cases for Rules R1 and R8 from Drill 3:

**Model Solution:**
```
TC-INS-001 (Rule R1 - All conditions true):
├── Preconditions:
│   ├── Customer has no claims in past year
│   ├── Customer is over 25 years old
│   └── Customer has multiple policies
├── Action: Calculate discount
├── Expected Result: 20% discount applied
└── Oracle: Spec 4.1 - "All 3 conditions = 20%"

TC-INS-008 (Rule R8 - No conditions true):
├── Preconditions:
│   ├── Customer has claims in past year
│   ├── Customer is 25 or under
│   └── Customer has single policy
├── Action: Calculate discount
├── Expected Result: No discount applied
└── Oracle: Spec 4.3 - "Less than 2 = no discount"
```

---

## Deep Dive: Optimizing Decision Tables

### Collapsing Rules with "Don't Care" (-)

When a condition doesn't affect the action, use "-":

```
Original (4 rules):                 Collapsed (3 rules):
┌─────────────┬────┬────┬────┬────┐ ┌─────────────┬────┬────┬────┐
│ Premium?    │ T  │ T  │ F  │ F  │ │ Premium?    │ T  │ F  │ F  │
│ Order >$50? │ T  │ F  │ T  │ F  │ │ Order >$50? │ -  │ T  │ F  │
├─────────────┼────┼────┼────┼────┤ ├─────────────┼────┼────┼────┤
│ Free Ship   │ X  │ X  │ X  │    │ │ Free Ship   │ X  │ X  │    │
│ Charge $9.99│    │    │    │ X  │ │ Charge $9.99│    │    │ X  │
└─────────────┴────┴────┴────┴────┘ └─────────────┴────┴────┴────┘

R1 and R2 collapsed: Premium=T → Free shipping regardless of order amount
```

### Identifying Collapse Opportunities

```
Collapse Check:
├── Look for adjacent rules with same action
├── Check if one condition differs, other same
├── If action is same regardless of one condition,
│   that condition can become "-"
└── Each "-" halves the number of rules
```

### Mental Model: Coverage vs. Completeness

```
Full Decision Table:
├── Guarantees all combinations tested
├── May have redundant tests
└── Maximum: 2^n test cases

Collapsed Decision Table:
├── Fewer test cases
├── Still covers all unique outcomes
└── May miss interaction bugs
```

**Recommendation:** Start with full table for critical logic, collapse for less critical.

### Extended Entry Decision Tables

For non-boolean conditions:

```
Extended Entry Example (Age ranges):
┌────────────────────┬──────┬──────┬──────┐
│ CONDITIONS         │ R1   │ R2   │ R3   │
├────────────────────┼──────┼──────┼──────┤
│ Age                │ <18  │18-65 │ >65  │
├────────────────────┼──────┼──────┼──────┤
│ ACTIONS            │      │      │      │
├────────────────────┼──────┼──────┼──────┤
│ Parental consent   │ X    │      │      │
│ Standard process   │      │ X    │      │
│ Senior discount    │      │      │ X    │
└────────────────────┴──────┴──────┴──────┘
```

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Requirement parsing | Extract IF-THEN statements | Before building | Conditions and actions |
| Completeness check | Verify 2^n rules exist | After building | Missing combinations |
| Conflict check | Look for same conditions, different actions | Review | Contradictory rules |
| Developer review | Validate logic with dev | Uncertain rules | Implementation alignment |
| Edge case check | Test rule boundaries | During testing | Boundary between rules |

---

## Bug Triage: Decision Table Bugs

### Common Decision Table Bugs

| Bug Type | Symptom | Likely Cause |
|----------|---------|--------------|
| Missing rule | Some combination not handled | Incomplete logic |
| Wrong action | Action doesn't match conditions | Logic error |
| Conflicting rules | Inconsistent behavior | Overlapping conditions |
| Default fallthrough | Unexpected action | Missing explicit rule |

### Decision Table Bug Report

```
Title: [Feature] returns wrong action for condition combination

Decision Table Rule: R5 (Condition1=F, Condition2=T, Condition3=T)

Conditions Tested:
├── No claims: False (has claims)
├── Over 25: True (age 30)
├── Multiple policies: True (has 2 policies)

Expected Action (per spec): 10% discount (2 of 3 conditions true)
Actual Action: No discount applied

Oracle: Spec 4.2 - "Any 2+ conditions = 10% discount"
Related Rules: R2, R3 work correctly (also 2 conditions true)

Hypothesis: System may be requiring "no claims" for any discount
```

---

## Professional Habits

### Documentation
- Save decision tables in test documentation
- Link each rule to its test case
- Version control when requirements change

### Communication
- Present decision tables in Three Amigos sessions
- Use tables to clarify complex requirements
- Share with developers to verify implementation logic

### Time Management
- Invest time in table construction for complex logic
- Don't over-engineer simple IF-THEN rules
- Automate decision table tests for regression

### Warning: Combinatorial Explosion
With 5+ conditions, tables become unwieldy (32+ rules). Consider:
- Pairwise testing (covered in later lessons)
- Risk-based prioritization
- Collapsing "don't care" conditions

---

## Modern Practice: Decision Tables in BDD

```
BDD Scenario Outlines (Gherkin):
Feature: Shipping Calculator

Scenario Outline: Calculate shipping cost
  Given user membership is "<membership>"
  And order total is "<amount>"
  When shipping is calculated
  Then shipping cost should be "<shipping>"

  Examples:
    | membership | amount | shipping |
    | premium    | $75    | $0.00    |
    | premium    | $35    | $0.00    |
    | standard   | $75    | $0.00    |
    | standard   | $35    | $9.99    |
```

This is effectively a decision table in BDD format!

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│  DECISION TABLES QUICK REFERENCE                            │
├─────────────────────────────────────────────────────────────┤
│  WHEN TO USE                                                │
│  • Multiple conditions affect outcome                       │
│  • Complex IF-THEN business logic                           │
│  • Need to test all combinations                            │
├─────────────────────────────────────────────────────────────┤
│  STRUCTURE                                                  │
│  • CONDITIONS: Factors (T/F/-)                              │
│  • ACTIONS: Outcomes (X or blank)                           │
│  • RULES: Each column = one test case                       │
├─────────────────────────────────────────────────────────────┤
│  RULE COUNT                                                 │
│  • 2 conditions = 4 rules (2²)                              │
│  • 3 conditions = 8 rules (2³)                              │
│  • 4 conditions = 16 rules (2⁴)                             │
├─────────────────────────────────────────────────────────────┤
│  OPTIMIZATION                                               │
│  • Use "-" (don't care) to collapse redundant rules         │
│  • Each "-" halves the rule count                           │
├─────────────────────────────────────────────────────────────┤
│  CONSTRUCTION STEPS                                         │
│  1. Identify conditions                                     │
│  2. Identify actions                                        │
│  3. Create all 2^n combinations                             │
│  4. Mark actions for each rule                              │
│  5. Validate against oracle                                 │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

**You're ready for the next lesson when:**
- [ ] You can recognize when decision tables are appropriate
- [ ] You can construct a decision table from requirements
- [ ] You can calculate the number of rules (2^n)
- [ ] You can convert rules to test cases
- [ ] You can optimize tables using "don't care" values
- [ ] You can verify tables against specification oracle

---

## Mini-Project: Decision Table Construction

**Scenario:** Build a decision table for airline upgrade eligibility:

Requirements:
- Elite status members always get upgrade (if available)
- Non-elite with full-fare ticket get upgrade
- Non-elite with discounted ticket get upgrade if:
  - Flight is not full AND they have airline credit card
- Otherwise, no upgrade

**Task:**
1. Identify all conditions
2. Identify all actions
3. Build the full decision table
4. Collapse any redundant rules
5. Write test cases for 4 key rules

**Deliverable:** Decision table document with test cases

**Time:** 30 minutes

---

## Next Lesson Preview

**Lesson 10: State Transition Testing: Workflow Validation**

You'll learn to test state-based systems:
- State diagrams and transitions
- Testing valid and invalid transitions
- State coverage vs. transition coverage
- Testing sequences of states

---

*Module F2: Test Case Design | Lesson 9 of 5 | Foundations Level*
