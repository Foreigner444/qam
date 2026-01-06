# Lesson 13: Comparable Product & Historical Oracles

## Module F3: Test Oracles | Foundations Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Apply the comparable product oracle using similar software
- Apply the historical oracle using previous versions
- Identify when these oracles are your best option
- Recognize pitfalls and apply best practices

---

## Pattern: Comparable Product Oracle

```
Comparable Product Oracle:
├── DEFINITION: Compare behavior to similar products
│
├── SOURCE: Competitor apps, industry standards, similar features
│
├── USAGE: "Every other app does it this way"
│
├── STRENGTH: User expectations, industry best practices
│
└── LIMITATION: Other products might also be wrong
```

---

## Core Concepts

### Comparable Product Oracle Deep Dive

**When to use:** No specification exists, testing usability, validating industry patterns

```
Comparable Sources:
├── DIRECT COMPETITORS
│   └── "Competitor X shows confirmation before delete"
│
├── INDUSTRY LEADERS
│   └── "Google, Amazon, Apple all do X"
│
├── SIMILAR FEATURES
│   └── "Our search should work like standard search"
│
├── DESIGN SYSTEMS
│   └── "Material Design says buttons should..."
│
└── BEST PRACTICE GUIDES
    └── "Nielsen Norman Group recommends..."
```

**Bug report using comparable product oracle:**
> "Most e-commerce sites (Amazon, Target, Walmart) display 'Added to cart' confirmation with option to continue shopping or view cart. Our site adds to cart silently with no feedback, which is unexpected based on industry standard patterns."

### Historical Oracle Deep Dive

**When to use:** Regression testing, upgrade verification, behavioral consistency

```
Historical Oracle:
├── DEFINITION: Compare to previous version behavior
│
├── SOURCE: Previous releases, production behavior
│
├── USAGE: "This worked in v2.0 but doesn't in v2.1"
│
├── STRENGTH: Catches regressions, maintains backward compatibility
│
└── LIMITATION: Previous version might have been wrong
```

**Historical oracle scenarios:**

| Scenario | Baseline |
|----------|----------|
| Major version upgrade | Previous major version |
| Patch deployment | Previous patch |
| Infrastructure change | Pre-change behavior |
| Dependency update | Pre-update behavior |
| Configuration change | Pre-change behavior |

---

## Analytical Thinking Framework

### Choosing When to Use These Oracles

```
Comparable Product Oracle Decision:
├── No specification for this behavior?
├── Testing usability or user experience?
├── Wondering if behavior is "normal"?
├── Defining new feature without clear requirements?
└── YES to any → Consider comparable product oracle

Historical Oracle Decision:
├── Testing after a change (code, config, dependency)?
├── Verifying upgrade didn't break anything?
├── Need to ensure backward compatibility?
├── Investigating "it used to work"?
└── YES to any → Consider historical oracle
```

### Combining with Other Oracles

```
Oracle Combination Examples:

Example 1: Testing new search feature
├── Primary: Specification (search requirements)
├── Secondary: Comparable (Google/Amazon search behavior)
└── Why: Spec defines logic, comparable validates UX

Example 2: Testing after refactoring
├── Primary: Historical (previous version)
├── Secondary: Specification (verify still meets spec)
└── Why: Ensure refactoring didn't break anything

Example 3: Testing feature with vague requirements
├── Primary: Comparable (industry standards)
├── Secondary: User expectation (next lesson)
└── Why: Fill gaps in vague specification
```

---

## Micro-Execution Drills

### Drill 1: Identify Comparable Sources (3 minutes)

For each feature, identify 3 comparable products to reference:

| Feature | Comparable Products |
|---------|---------------------|
| Password reset flow | ? |
| Shopping cart | ? |
| User profile page | ? |

**Model Solution:**
| Feature | Comparable Products |
|---------|---------------------|
| Password reset flow | Gmail, Microsoft, Amazon |
| Shopping cart | Amazon, Target, Shopify stores |
| User profile page | LinkedIn, Facebook, Twitter |

### Drill 2: Write Comparable Product Oracle Statement (3 minutes)

**Feature:** File upload with drag-and-drop
**Observation:** Uploaded files show no progress indicator

Write an oracle statement:

**Model Solution:**
```
Oracle Type: Comparable Product
Oracle Source: Dropbox, Google Drive, WeTransfer file upload UX

Oracle Statement: 
Industry standard file upload interfaces (Dropbox, Google Drive, WeTransfer) 
display:
├── Upload progress percentage
├── File name being uploaded
├── Estimated time remaining
└── Cancel option during upload

Comparison:
├── Expected (per comparable): Progress indicator visible during upload
└── Actual: No visual feedback during upload

Bug Justification: Missing feedback violates established user expectations
for file upload interfaces, potentially causing users to re-upload or
close the page prematurely.
```

### Drill 3: Historical Oracle Application (3 minutes)

**Scenario:** After upgrading database from MySQL 5.7 to 8.0, users report search is "different."

Create a historical oracle test approach:

**Model Solution:**
```
Historical Oracle Test Plan:
├── BASELINE: Capture search results from MySQL 5.7 environment
│   └── 20 representative queries with expected results
│
├── COMPARISON: Run same queries on MySQL 8.0 environment
│   └── Compare result sets, order, count
│
├── DIFFERENCES TO INVESTIGATE:
│   ├── Result count differences
│   ├── Result order differences
│   ├── Missing or extra results
│   └── Performance differences
│
├── ORACLE STATEMENT:
│   └── "Search queries should return identical results (count, content)
│        after database upgrade. Order may differ if not explicitly sorted."
│
└── EXCEPTION: Collation-sensitive queries may legitimately differ
    └── Document as known change, not bug
```

### Drill 4: Oracle Pitfall Identification (3 minutes)

What's wrong with these oracle applications?

| Oracle Application | Problem? |
|--------------------|----------|
| "Facebook does dark mode this way, so we should too" | ? |
| "Search worked in v1.0, so v2.0 should be the same" | ? |
| "Every bank asks security questions" | ? |

**Model Solution:**
| Oracle Application | Problem |
|--------------------|---------|
| "Facebook does dark mode this way" | Our product may have different design requirements; blindly copying may not fit our UX |
| "Search worked in v1.0" | Search may have intentionally changed (new algorithm, better results); need to check if change is intentional |
| "Every bank asks security questions" | Security questions are actually outdated security practice; "everyone does it" ≠ correct |

---

## Deep Dive: Comparable Product Oracle Best Practices

### Selecting Good Comparables

```
Good Comparable Selection:
├── SIMILAR DOMAIN: Same industry or use case
├── SIMILAR USERS: Target similar audience
├── ESTABLISHED: Well-known, widely used
├── MULTIPLE: Compare to 3+ products, not just one
└── RECENT: Current versions, not outdated
```

### Documenting Comparable Analysis

```
Comparable Analysis Template:
├── Feature Being Tested: [e.g., Checkout flow]
│
├── Comparable Products Analyzed:
│   ├── Product A: [Name, version, date tested]
│   ├── Product B: [Name, version, date tested]
│   └── Product C: [Name, version, date tested]
│
├── Common Patterns Found:
│   ├── Pattern 1: [e.g., "All show order summary before payment"]
│   ├── Pattern 2: [e.g., "All offer guest checkout option"]
│   └── Pattern 3: [e.g., "All show shipping cost before final step"]
│
├── Our Product Comparison:
│   ├── Matches: [Which patterns we follow]
│   └── Differs: [Which patterns we don't follow]
│
└── Recommendations:
    └── [Whether differences are intentional or bugs]
```

### When Comparable Fails

```
Comparable Oracle Limitations:
├── DIFFERENT REQUIREMENTS: Our users may have different needs
├── COMPETITIVE DIFFERENTIATION: Intentionally different by design
├── DOMAIN DIFFERENCES: B2B vs B2C, enterprise vs consumer
├── OUTDATED PATTERNS: Industry moving away from this approach
└── CONTEXT: Feature makes sense for them, not for us
```

---

## Deep Dive: Historical Oracle Best Practices

### Creating Reliable Baselines

```
Baseline Quality Checklist:
├── [ ] Captured from stable, verified version
├── [ ] Representative of normal behavior
├── [ ] Well-documented (date, version, environment)
├── [ ] Includes expected results, not just inputs
└── [ ] Covers critical paths and edge cases
```

### Handling Intentional Changes

```
Change Classification:
├── REGRESSION: Unintended change → Bug
├── INTENTIONAL: Planned change → Not a bug
├── IMPROVEMENT: Better behavior → Not a bug
└── UNCERTAIN: Needs investigation → Clarify with team

Process for Historical Differences:
1. Document the difference
2. Check release notes for intentional changes
3. Consult with developers
4. Classify as regression or intentional
5. Update baseline if intentional
```

### Version Comparison Strategy

```
Multi-Version Comparison:
├── Compare: Current (being tested)
├── To: Previous stable release (baseline)
├── Also check: Previous LTS version (if applicable)
│
├── Comparison Points:
│   ├── Functional behavior
│   ├── Data handling
│   ├── Error messages
│   ├── Performance characteristics
│   └── API responses
```

---

## Investigation Toolkit

| Technique | How to Use | When to Use | What to Look For |
|-----------|------------|-------------|------------------|
| Competitive analysis | Test competitor products | UX validation | Common patterns |
| Industry research | Read UX studies, guidelines | Best practices | Established patterns |
| Version diffing | Compare test results | Regression | Behavioral changes |
| Release notes review | Check what changed | Before regression testing | Intentional changes |
| A/B analysis | Compare two versions | Upgrade testing | Unexpected differences |

---

## Bug Triage: Oracle Context

### Comparable Product Bug Priority

| Finding | Priority | Reasoning |
|---------|----------|-----------|
| Critical UX gap vs all competitors | High | Clear user expectation violation |
| Minor difference from one competitor | Low | May be intentional differentiation |
| Industry standard missing | Medium | Users likely expect it |
| Better than competitors | Not a bug | Positive differentiation |

### Historical Oracle Bug Classification

| Change Type | Classification | Action |
|-------------|----------------|--------|
| Broke existing functionality | Regression Bug | Fix immediately |
| Different but still works | Investigate | Determine if intentional |
| Better than before | Not a bug | Verify intentional |
| Matches updated requirements | Not a bug | Update baseline |

---

## Professional Habits

### Documentation
- Maintain comparable product analysis documents
- Version your baselines alongside releases
- Document intentional deviations from comparables

### Communication
- Share comparable analysis in design reviews
- Flag historical differences with context
- Distinguish between "different" and "wrong"

### Time Management
- Do comparable research before testing, not during
- Automate historical comparisons where possible
- Update baselines as part of release process

### Warning: Blindly Following Others
Just because competitors do something doesn't mean it's right:
- They might have different requirements
- They might be wrong too
- User expectations for YOUR product may differ

Always apply critical thinking.

---

## Modern Practice: Automated Historical Testing

```
Automated Historical Oracle:
├── VISUAL REGRESSION:
│   └── Screenshot comparison between versions
│
├── API RESPONSE DIFFING:
│   └── Compare JSON responses between versions
│
├── DATABASE SNAPSHOT COMPARISON:
│   └── Compare data state before/after
│
└── BEHAVIOR RECORDING:
    └── Replay recorded sessions against new version

Tools: Percy, Chromatic, Diffy, json-diff
```

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│  COMPARABLE & HISTORICAL ORACLES REFERENCE                  │
├─────────────────────────────────────────────────────────────┤
│  COMPARABLE PRODUCT ORACLE                                  │
│  • Use: No spec, UX validation, industry patterns           │
│  • Source: Competitors, industry leaders, design systems    │
│  • Statement: "Industry standard is X, we do Y"            │
│  • Pitfall: Others may be wrong; may not fit our context   │
├─────────────────────────────────────────────────────────────┤
│  HISTORICAL ORACLE                                          │
│  • Use: Regression, upgrade testing, backward compatibility │
│  • Source: Previous versions, pre-change behavior          │
│  • Statement: "This worked in vX, doesn't work in vY"      │
│  • Pitfall: Previous version may have been wrong           │
├─────────────────────────────────────────────────────────────┤
│  BEST PRACTICES                                             │
│  • Compare to 3+ comparable products, not just one         │
│  • Verify baseline correctness before using as oracle      │
│  • Distinguish regression from intentional change          │
│  • Document your comparable analysis                        │
├─────────────────────────────────────────────────────────────┤
│  WARNING                                                    │
│  "Everyone does it" ≠ "It's correct"                       │
│  "It worked before" ≠ "It was correct before"              │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

**You're ready for the next lesson when:**
- [ ] You can identify when comparable product oracle is appropriate
- [ ] You can select good comparable products for analysis
- [ ] You can apply historical oracle for regression testing
- [ ] You can distinguish between regression and intentional change
- [ ] You understand limitations of both oracle types
- [ ] You can document oracle analysis professionally

---

## Mini-Project: Oracle Research

**Scenario:** You're testing a new "User Settings" page with these features:
- Profile picture upload
- Email notification preferences
- Password change
- Two-factor authentication setup
- Account deletion

**Task:**
1. Conduct comparable product analysis (3 products)
2. Document common patterns you find
3. Create historical oracle baseline checklist
4. Write test cases using comparable oracle (3 cases)
5. Write test cases using historical oracle (2 cases)
6. Identify where our product might intentionally differ

**Deliverable:** Oracle research and test documentation

**Time:** 35 minutes

---

## Next Lesson Preview

**Lesson 14: Heuristic & User Expectation Oracles**

You'll learn the most flexible oracle types:
- Heuristic oracle: Testing principles and rules of thumb
- User expectation oracle: What reasonable users expect
- When explicit oracles don't exist
- Balancing subjectivity with rigor

---

*Module F3: Test Oracles | Lesson 13 of 5 | Foundations Level*
