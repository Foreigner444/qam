# Lesson: Test Execution Basics: Setup, Run, Verify
(Основы выполнения тестов: подготовка, выполнение, проверка)

---

## Lesson Metadata

| Field | Value |
|-------|-------|
| **Lesson Number** | 16 of 110 (Beginner Module 1, Lesson 1) |
| **Level** | Beginner |
| **Estimated Time** | 55-70 minutes |
| **Complexity** | Minimal |
| **Prerequisites** | Lessons 1-15 (Foundations: Testing Fundamentals) |
| **Core Patterns** | 5 new patterns + 3 recycled |
| **Key Pattern-Chunk** | Test Execution Log: Setup → Execute → Verify → Document |
| **Analytical Focus** | Test execution decomposition and systematic verification |
| **Tools Used** | Bug tracker (Jira/Linear), Browser, Test management tool |
| **Testing Era** | 2024+ Modern Practices |

---

## Why This Lesson Works: The Science Behind Testing Chunking

When you're executing tests under deadline pressure—sprint ending tomorrow, release candidate waiting—you don't have time to invent your workflow from scratch. Expert testers execute tests using pre-built sequences: verify preconditions, execute steps, observe results, document outcomes. These sequences become automatic through practice, freeing cognitive resources for what matters: finding bugs.

This lesson builds your test execution muscle memory while teaching you WHY systematic execution catches bugs that chaotic clicking misses. When you understand that bugs hide in state transitions and overlooked preconditions, you'll know when to slow down and when to speed up.

---

## 0. Warm-Up Quiz (3 minutes)

Test your recall of Foundations patterns:

1. **Write the pattern:** "What's the standard test case ID format?"
   - Answer: `TC-[MODULE]-[NUMBER]`

2. **Fill the gap:** A bug report title should follow: [Component] - [_____] when [Action]
   - Answer: `Behavior`

3. **Fix the structure:** 
   ```
   Test Case: Login works
   Steps: Enter credentials and click login
   ```
   - Answer: Missing ID, preconditions, expected result. Should include `TC-AUTH-001`, preconditions like "User account exists," numbered steps, and explicit expected result.

4. **Which pattern?** Situation: You need to test age input accepts 18-65 → What testing technique?
   - Answer: `Boundary Value Analysis (test 17, 18, 65, 66)`

5. **What's wrong?** 
   ```
   Bug: Login broken
   Severity: High
   ```
   - Answer: Missing environment, steps to reproduce, expected/actual results, and the title doesn't follow [Component] - [Behavior] when [Action] format.

*[Recycled from Lessons 6, 11, 13]*

---

## Real-World Scenario

You're a QA engineer on an e-commerce team. The sprint ends today, and the team just deployed a new checkout flow to the staging environment. You have 40 test cases to execute before the 5pm sign-off meeting. Your test lead needs a clear status report: which tests passed, which failed, and what's blocking the release. Every bug you find needs reproduction steps that developers can act on immediately—there's no time for "clarification meetings."

---

## Testing Context

Systematic test execution separates professional QA from random clicking. Junior testers often execute tests in whatever order feels natural, skip documenting results until later, and forget what state they left the system in. Production-ready execution means: verify preconditions before every test, execute steps exactly as written, capture evidence immediately, and document results before moving to the next test. This discipline catches bugs that "test later" approaches miss.

---

## 1. The Intent Map (Goal → Pattern Bridge)

| What You Want (Testing Goal) | Pattern/Technique (The Approach) | Defensive Version | Pattern Note |
|------------------------------|----------------------------------|-------------------|--------------|
| Execute a test case correctly | Setup → Execute → Verify → Document sequence | Check preconditions failed? Document as Blocked, not Failed | **Pattern-chunk: Test Execution Sequence** |
| Know if a test passed | Compare actual result to expected result exactly | Screenshot actual result before marking Pass | Document even successful tests |
| Handle a failing test | Capture evidence → Reproduce → Document → Move on | Don't debug—that's developer work. Document and continue | [Style: Tester finds, developer fixes] |
| Track execution progress | Test execution log with status timestamps | Mark blocked tests separately from failed | **Pattern-chunk: Test Execution Log** |
| Prepare the system for testing | Verify all preconditions before first step | Reset to known state between tests | Precondition failure = Blocked status |
| Resume testing after interruption | Note last completed test + system state | Take screenshot of current state before break | Never rely on memory |
| Report execution status | Passed/Failed/Blocked counts + blockers list | Include evidence links for every Failed status | *[Recycled from Lesson 11]* |

---

## 1.5. Analytical Thinking (Problem Decomposition)

**The Feature:** You're testing the checkout flow—adding items to cart, entering shipping info, selecting payment, and completing purchase.

**Decomposition Exercise:**
Break this feature into testable areas:

1. **Cart State** → Test focus: Items display correctly, quantities accurate, prices calculated
2. **Shipping Form** → Test focus: Required fields validated, address formats accepted, shipping options load
3. **Payment Selection** → Test focus: Payment methods available, selection persists, validation works
4. **Order Completion** → Test focus: Order submits successfully, confirmation displays, email sends
5. **State Transitions** → Test focus: Data persists between steps, back button works, timeout handling

**Input/Output Analysis:**

| Aspect | Details |
|--------|---------|
| **Input sources** | UI forms (shipping, payment), Cart state (items, quantities), User session (logged in/guest) |
| **Input types** | Text (name, address), Numbers (card numbers, CVV), Selections (shipping method, payment type) |
| **Validation points** | Required fields, format validation (email, phone, card), business rules (minimum order) |
| **Expected outputs** | Order confirmation page, confirmation email, order in database, payment processed |
| **Success indicators** | Confirmation number displayed, "Order Placed" message, redirect to confirmation page |
| **Failure modes** | Validation errors, payment decline, timeout, session expiry, inventory conflict |

**Risk Checklist:**

| Risk | Likelihood | Impact | Test Approach |
|------|------------|--------|---------------|
| Payment fails silently (no error shown) | M | H | Test with invalid card, verify error message displays |
| Cart empties on session timeout | M | H | Test with extended idle time, verify cart state |
| Shipping form loses data on back button | H | M | Navigate back/forward, verify data persistence |
| Order submits twice on double-click | M | H | Double-click submit, verify single order created |
| Guest checkout loses cart on login | L | H | Start as guest, log in mid-checkout, verify cart |
| Confirmation email never sends | M | M | Complete order, verify email within 5 minutes |

**Decision Tree:**
```
Is this the first execution of the test suite?
├── Yes: Execute in priority order (P1 → P2 → P3)
└── No: Is this a retest after fixes?
    ├── Yes: Execute failed tests first, then smoke tests
    └── No: Is this regression?
        ├── Yes: Risk-based selection + smoke tests
        └── No: Execute as assigned
```

---

## 2. The Variable Frame (Fixed vs. Slot)

**Frame 1: Test Execution Status**
- Fixed: `TC-[MODULE]-[NUMBER]: [STATUS] | [TIMESTAMP] | [NOTES]`
- Examples:
  - `TC-CHECKOUT-001: Pass | 2024-03-15 14:32 | Order confirmed, email received` (module: CHECKOUT, status: Pass)
  - `TC-CHECKOUT-002: Fail | 2024-03-15 14:45 | BUG-1234: Payment error not displayed` (module: CHECKOUT, status: Fail with bug link)
  - `TC-CHECKOUT-003: Blocked | 2024-03-15 14:50 | Staging payment gateway down` (module: CHECKOUT, status: Blocked with reason)
- Slot Category: STATUS accepts only Pass/Fail/Blocked; NOTES must include evidence or blocker

**Frame 2: Precondition Verification** (Pattern-chunk)
- Fixed: `Before TC-[ID]: Verify [PRECONDITION] → [CHECK METHOD] → [RESULT]`
- Examples:
  - `Before TC-CHECKOUT-001: Verify user logged in → Check header shows username → ✓ Ready`
  - `Before TC-CHECKOUT-002: Verify cart has items → Check cart icon shows count > 0 → ✓ Ready`
  - `Before TC-CHECKOUT-003: Verify payment gateway up → Ping gateway endpoint → ✗ Blocked`
- Slot Category: PRECONDITION from test case requirements; CHECK METHOD is observable verification; RESULT is Ready or Blocked

**Documentation Guidance:** Always include exact environment: "Chrome 121.0 on macOS 14.3" not just "Chrome on Mac"

**Depth Scale for Test Execution:**
```
├── Smoke: Execute critical path only (5 tests, 15 min)
│   └── Login → Add to cart → Checkout → Verify order
├── Sanity: Core flows + key variations (15 tests, 45 min)
│   └── Smoke + payment types + guest checkout
├── Standard: Full feature coverage (40 tests, 2 hours)
│   └── Sanity + edge cases + error handling
├── Thorough: Edge cases + integration (80 tests, 4 hours)
│   └── Standard + browser variations + data extremes
└── Comprehensive: Full regression + exploration (150+ tests, 1 day)
    └── Thorough + exploratory sessions + cross-feature
```

**Practice Drill:** Apply each frame to 3 different features before moving on.

---

## 2.5. Micro-Execution Drills (Testing Step-by-Step)

**Micro-Execution Toolkit:**

| Category | Steps |
|----------|-------|
| Test Execution | "Verify preconditions" → "Execute step 1" → "Observe result" → "Compare to expected" → "Document outcome" → "Move to next step or test" |
| Bug Investigation | "Reproduce issue" → "Isolate trigger" → "Simplify steps" → "Capture evidence" → "Document bug" → "Continue testing" |
| Blocked Handling | "Identify blocker" → "Document blocker" → "Mark test Blocked" → "Notify team" → "Move to unblocked tests" |
| End-of-Session | "Save all results" → "Count Pass/Fail/Blocked" → "List open bugs" → "Note incomplete tests" → "Update status" |

**Drill A (Test Execution):**
- Prompt: Execute TC-LOGIN-001: "Valid user can log in with correct credentials"
- Model answer:
  1. Verify precondition: User "testuser@example.com" exists in system → Checked in admin panel → ✓ Ready
  2. Navigate to login page → Page loads with email/password fields → ✓ Expected
  3. Enter email "testuser@example.com" → Email appears in field → ✓ Expected
  4. Enter password "Test123!" → Password masked in field → ✓ Expected
  5. Click "Sign In" button → Page redirects to dashboard, "Welcome testuser" displays → ✓ Expected
  6. Document: `TC-LOGIN-001: Pass | 2024-03-15 14:32 | Dashboard loaded in 1.2s`

**Drill B (Bug Investigation):**
- Prompt: Login button does nothing when clicked
- Model answer:
  1. Reproduce: Navigate to login, enter valid credentials, click Sign In → Button has no response
  2. Isolate: Check console (F12) → See JavaScript error: "Uncaught TypeError"
  3. Simplify: Same issue with empty fields? → Yes, button never responds
  4. Capture: Screenshot of page + console error, note URL and browser version
  5. Document: `Login - Submit button unresponsive when clicked | Chrome 121.0 | Console shows TypeError`
  6. Continue: Mark TC-LOGIN-001 as Blocked, move to TC-LOGIN-002

**Drill C (Blocked Handling):**
- Prompt: TC-PAYMENT-001 requires Stripe test mode, but staging uses live mode
- Model answer:
  1. Identify: Test requires Stripe test API keys, environment has live keys
  2. Document: "Cannot execute payment tests—staging configured with live Stripe keys"
  3. Mark: `TC-PAYMENT-001: Blocked | 2024-03-15 15:00 | Environment config issue`
  4. Notify: Slack message to DevOps: "Payment tests blocked—staging needs Stripe test keys"
  5. Move: Skip all TC-PAYMENT-* tests, continue with TC-SHIPPING-001

**Drill D (End-of-Session):**
- Prompt: It's 4:45pm, sign-off meeting at 5pm
- Model answer:
  1. Save: Export test results to test management tool
  2. Count: 32 Pass, 5 Fail, 3 Blocked = 40 total executed
  3. Bugs: BUG-1234 (Critical), BUG-1235 (High), BUG-1236 (Medium) - all linked in tracker
  4. Incomplete: TC-PAYMENT-004 through TC-PAYMENT-008 not executed (blocked)
  5. Status: "Checkout testing 80% complete. 3 blockers, 5 failures. Recommend: Fix BUG-1234 before release."

---

## 2.7. Deep Dive (Optional)

⚡ **Skip this section if you just need working patterns fast. Return when you want to understand WHY.**

**How It Actually Works:**

Systematic test execution works because software bugs cluster around state transitions and assumption violations. When you verify preconditions, you're catching bugs where developers assumed a certain state existed. When you execute steps in exact order, you're testing the actual user path rather than a developer's mental model. When you document immediately, you capture the exact system state that produced the bug—information that evaporates within minutes.

The "Setup → Execute → Verify → Document" sequence mirrors how the most effective testers work under observation. Studies of expert testers show they spend 20% of time on setup verification, 40% on execution, 20% on result verification, and 20% on documentation. Junior testers often invert this: rushing through setup (5%), rapid clicking (70%), glancing at results (15%), and minimal documentation (10%). The expert ratio catches 3x more bugs per hour.

**Mental Model:**

Think of test execution like being a laboratory scientist running an experiment. Scientists don't just mix chemicals and see what happens—they verify their equipment is calibrated (preconditions), follow the protocol exactly (steps), measure results against expected values (verification), and record everything in their lab notebook (documentation). Skipping any step invalidates the experiment. Your test execution is an experiment testing the hypothesis "this feature works correctly."

**When This Pattern Fails:**

- **Exploratory testing:** When you're discovering rather than verifying, rigid step execution limits your bug-finding. Use session-based testing instead.
- **Performance testing:** Systematic execution measures functionality, not speed. Add timing instrumentation or use performance tools.
- **Highly stateful applications:** When test independence is impossible, you need careful test sequencing and data management rather than isolated execution.

**In Other Contexts:**

- **Automation testing:** The same sequence becomes `beforeEach()` → `test steps` → `assertions` → `afterEach()`. Understanding manual execution makes automation intuitive.
- **CI/CD pipelines:** Build → Deploy → Test → Report follows the same pattern at infrastructure scale.
- **General principle:** "Controlled execution with observation" applies to any empirical investigation.

**Efficiency Corner:**

- **Time to execute:** 2-5 minutes per test case average for functional tests
- **Bug-finding probability:** Systematic execution finds 40% more bugs than unstructured testing in studies
- **Best ROI scenario:** Regression testing, where consistency between runs matters for comparison
- **When to skip:** Pure exploratory sessions, where documentation overhead exceeds discovery value

---

## 3. Testing Collocations & Fixed Patterns

**A. Documentation Pairs**

| Document Type | Must Include | Example | Common Omission |
|---------------|--------------|---------|-----------------|
| Test execution log | Test ID, Status, Timestamp, Evidence link | `TC-001: Fail \| 14:32 \| BUG-1234` | ❌ Missing bug link |
| Blocked test | Blocker description, Who to contact | `Blocked: Staging DB down, notify DevOps` | ❌ No escalation path |
| Passed test | Confirmation of expected behavior | `Pass: Order confirmed, email received` | ❌ Just "Pass" with no detail |
| Failed test | Bug ticket link, Brief description | `Fail: BUG-1234 - Payment error not shown` | ❌ No bug ticket created |
| Execution summary | Pass/Fail/Blocked counts, Blockers, Risks | `32/5/3 - Payment gateway down` | ❌ Missing blocker details |

**B. Testing Approach + Technique Patterns**

| Situation | Technique | Example |
|-----------|-----------|---------|
| New build deployed | Smoke test first | Execute 5 critical path tests before full suite |
| Test case fails | Reproduce before reporting | Run failed test 3x to confirm consistent failure |
| Time running out | Priority-based triage | Execute remaining P1 tests, skip P3 tests |

**C. Tool + Action Combinations**

| Tool | Action | Example | Note |
|------|--------|---------|------|
| Bug tracker | Link test to bug | TC-001 → BUG-1234 in Jira | Enables traceability |
| Browser DevTools | Capture console errors | F12 → Console → Screenshot red errors | Evidence for bug report |
| Test management | Update execution status | Mark TC-001 as Failed in TestRail | Real-time visibility |

**Self-Diagnosis:** Which pattern feels least automatic? Write it down. Practice this one 5 extra times.

---

## 4. Boilerplate Patterns (The "Scaffolding" Section)

| Boilerplate Pattern | Purpose | When to Use | Warning |
|---------------------|---------|-------------|---------|
| Test Execution Log | Track all test results | Every test run | Don't skip entries—gaps cause confusion |
| Precondition Checklist | Verify system ready | Before test suite | Skipping causes false failures |
| Status Summary Template | Report progress | End of session, blockers found | Update in real-time, not from memory |
| Bug Quick-Capture | Document issues fast | During execution | Expand to full report immediately after |
| End-of-Day Report | Communicate status | Daily, before sign-off | Include blockers and risks |
| Environment Verification | Confirm test setup | Start of every session | Wrong environment = invalid results |

**Standard Test Execution Log:**
```
Test Execution Log
==================
Date: [YYYY-MM-DD]
Tester: [Name]
Environment: [Browser, OS, App Version, URL]
Build: [Build number/commit]

| TC ID | Title | Status | Time | Notes/Bug |
|-------|-------|--------|------|-----------|
| TC-001 | [Title] | Pass/Fail/Blocked | HH:MM | [Notes] |

Summary:
- Passed: [X]
- Failed: [Y] (Bugs: [list])
- Blocked: [Z] (Blockers: [list])
- Not Executed: [W]

Blockers:
1. [Description] - [Who to contact]

Recommendation: [Go/No-Go/Needs attention]
```

**Rule of thumb:** Use templates for all repeatable activities. Customize only when the template doesn't fit the situation.

---

## 4.5. Investigation Toolkit (Systematic Diagnosis)

| Investigation Technique | How to Use | When to Use | What to Look For |
|------------------------|------------|-------------|------------------|
| Console errors | F12 → Console tab | JavaScript issues, page errors | Red error messages, stack traces |
| Network requests | F12 → Network tab | API failures, slow loading | Failed requests (red), 4xx/5xx status codes |
| Application storage | F12 → Application tab | Auth issues, state problems | Missing tokens, expired sessions |
| Reproduce isolation | Change one variable at a time | Inconsistent bugs | The exact trigger condition |
| Environment comparison | Test same action in different env | "Works for me" situations | Environment-specific factors |

**Warning:** Document your investigation steps—they become part of the bug report.

**Mini-Drill:** Investigate why this test failed:
```
TC-CHECKOUT-005: Add item to cart should update cart count
Status: Fail
Observation: Cart count stays at 0 after adding item

Your investigation steps:
1. Check Console: Any JavaScript errors? → [Look for red messages]
2. Check Network: Did the "add to cart" API call succeed? → [Look for POST request, check status code]
3. Check Application: Is cart stored in localStorage? → [Look for cart data]
4. Reproduce: Does it fail consistently? Different browsers? → [Document pattern]
5. Isolate: Does it fail for all items or specific ones? → [Try multiple items]
```

---

## 5.5. Bug Triage Toolkit (Classification & Routing)

| Situation | Classification | Action | Note |
|-----------|---------------|--------|------|
| Test fails, feature completely broken | High Severity / P1 | Report immediately, notify dev lead | Include reproduction steps |
| Test fails, minor visual issue | Low Severity / P3 | Report in tracker, standard process | May defer to next sprint |
| Test blocked by environment | Blocked (not Failed) | Document blocker, notify DevOps | Don't mark as Failed |
| Inconsistent failure | Medium Severity / P2 | Report with frequency (3/10 attempts) | Note all conditions tried |
| Pass but slow response | Medium Severity / P3 | Report as performance issue | Include timing data |
| Unexpected behavior, not in test case | Depends on impact | Create new bug, may need new test case | Don't ignore unexpected observations |

**Severity vs Priority Matrix:**
```
Severity = Impact (How bad is it?)
Priority = Urgency (How soon to fix?)

Common combinations during test execution:
- Blocker found in critical path: Critical Severity + P1 Priority → Stop testing this area, escalate
- Feature works but slowly: Low Severity + P2 Priority → Report, continue testing
- Edge case failure: Medium Severity + P3 Priority → Report, document workaround
- Cosmetic issue: Low Severity + P4 Priority → Report, likely deferred
```

**Mini-Drill:** Classify these test execution observations:
1. "Add to Cart button works but page takes 8 seconds to respond" → Severity: Medium, Priority: P2 (performance impacts UX)
2. "Checkout fails for guest users but works for logged-in users" → Severity: High, Priority: P1 (core flow broken for user segment)
3. "Order confirmation shows wrong font on Firefox" → Severity: Low, Priority: P4 (cosmetic, browser-specific)

---

## 6. Professional Testing Habits

**A. Documentation Habits**

| Amateur | Professional | Why It Matters |
|---------|--------------|----------------|
| Document at end of session | Document immediately after each test | Memory fades; evidence is fresher |
| "Test passed" with no detail | "Pass: Expected confirmation displayed, email received in 2 min" | Enables debugging if issues found later |
| Take screenshots sometimes | Screenshot every failure + evidence | Developers need proof, not descriptions |
| No timestamps | Timestamp every entry | Correlates with logs, helps debugging |

**B. Communication Habits**

| Pattern | Example | Note |
|---------|---------|------|
| Status updates | "15:30: 25/40 tests complete. 3 failures found, bugs filed. On track for 17:00." | Proactive, time-stamped, actionable |
| Blocker escalation | "🚨 Staging payment gateway down. Cannot execute payment tests (8 remaining). Need DevOps." | Clear problem, impact, who can help |
| End-of-day summary | "Execution complete: 35 Pass, 4 Fail (BUG-1234, 1235, 1236, 1237), 1 Blocked. Recommend fix BUG-1234 before release." | Numbers, specifics, recommendation |

**C. Time Management Patterns**

| Pattern | Example | When to Use |
|---------|---------|-------------|
| Time boxing | "I'll spend 30 min on this test area, then move on" | Large test suites, limited time |
| Priority execution | "Execute all P1 tests first, then P2 if time permits" | Tight deadlines |
| Blocked test handling | "Mark blocked, notify team, continue with unblocked tests" | Environment issues |

**D. When NOT to Over-Document**
- Don't write paragraph-long notes for passing tests—brief confirmation is enough
- Don't screenshot every passing test—only failures and evidence
- Don't create separate documents for each test—use the execution log
- Don't investigate bugs for hours—document, report, move on

**Mini-Drill:** Convert this amateur execution log to professional format:
```
Amateur:
"Did some tests today. Most passed. Found a bug in checkout. Payment didn't work."

Professional:
Test Execution Log | 2024-03-15 | Tester: [Name]
Environment: Chrome 121.0, macOS 14.3, staging.example.com, Build 4521

| TC ID | Status | Time | Notes |
|-------|--------|------|-------|
| TC-CHECKOUT-001 | Pass | 14:32 | Order completed, confirmation email received |
| TC-CHECKOUT-002 | Pass | 14:38 | Guest checkout successful |
| TC-CHECKOUT-003 | Fail | 14:45 | BUG-1234: Payment error not displayed for declined card |
| TC-CHECKOUT-004 | Pass | 14:52 | Multiple items checkout successful |

Summary: 3 Pass, 1 Fail | Bug filed: BUG-1234 (High) | Recommend: Fix before release
```

---

## 7. The "Common Mistakes" Clinic

**Category A: Documentation Errors (These get bugs rejected)**

| ❌ Problematic | ✓ Professional | The Rule |
|----------------|-----------------|----------|
| "Test failed" | "TC-CHECKOUT-003: Fail \| 14:45 \| BUG-1234 - Payment error not displayed" | Link every failure to a bug ticket |
| No environment info | "Chrome 121.0.6167.85 on macOS 14.3.1, staging.example.com" | Exact versions enable reproduction |
| "Tested checkout" | "TC-CHECKOUT-001 through TC-CHECKOUT-010 executed" | Specific test IDs enable tracking |

**Category B: Testing Errors (Tests pass but miss bugs)**

| ❌ Problem | ✓ Solution | Why |
|------------|-----------|-----|
| Skipping precondition verification | Always verify system state before first step | Bugs hide in assumed states |
| Marking test "Pass" when unexpected behavior observed | Report unexpected behavior even if primary check passed | Side effects are bugs too |

**Category C: Process Violations (Works but unprofessional)**

| ❌ Amateur | ✓ Professional | Impact |
|------------|-----------------|--------|
| Execute tests in random order | Execute in priority order (P1 → P2 → P3) | Critical bugs found first |
| Stop testing when blocked | Mark blocked, continue with unblocked tests | Maximum coverage in available time |
| Wait until end to report status | Update status in real-time | Team can react to issues early |

**Category D: Efficiency Mistakes (Wastes time)**

| ❌ Wasteful | ✓ Efficient | Why |
|------------|-------------|-----|
| Debugging why test failed | Document failure, file bug, move on | Debugging is developer work |
| Re-running passed tests "to be sure" | Trust documented passes, focus on new tests | Time better spent on coverage |

---

## 7.5. Mini-Project (Putting It Together)

**Scenario:** Execute the checkout test suite (8 test cases) for the new checkout flow deployment.

**Environment:** Chrome 121.0, macOS 14.3, staging.example.com, Build 4521

**Test Suite:**

| TC ID | Title | Priority |
|-------|-------|----------|
| TC-CHECKOUT-001 | Add single item to cart | P1 |
| TC-CHECKOUT-002 | Complete checkout with valid payment | P1 |
| TC-CHECKOUT-003 | Checkout shows error for declined card | P1 |
| TC-CHECKOUT-004 | Guest checkout without login | P2 |
| TC-CHECKOUT-005 | Apply discount code | P2 |
| TC-CHECKOUT-006 | Change shipping address during checkout | P2 |
| TC-CHECKOUT-007 | Remove item from cart during checkout | P3 |
| TC-CHECKOUT-008 | Checkout with empty cart shows error | P3 |

**Your Execution (Apply Patterns):**

**1. Pre-Execution Verification** ← Test Execution Sequence pattern
```
Before TC-CHECKOUT-001: Verify staging environment up → Load homepage → ✓ Ready
Before TC-CHECKOUT-001: Verify test user exists → Check admin panel → ✓ Ready
Environment: Chrome 121.0.6167.85, macOS 14.3.1, staging.example.com, Build 4521
```

**2. Execute P1 Tests First** ← Priority Execution pattern
```
TC-CHECKOUT-001: Add single item to cart
- Precondition: Cart empty → Verified ✓
- Step 1: Navigate to product page → Product displayed ✓
- Step 2: Click "Add to Cart" → Cart icon shows "1" ✓
- Result: Pass | 14:32 | Cart updated correctly
```

**3. Document Failure with Bug Link** ← Failed Test Documentation pattern
```
TC-CHECKOUT-003: Checkout shows error for declined card
- Precondition: Item in cart → Verified ✓
- Step 1: Proceed to payment → Payment form displayed ✓
- Step 2: Enter test declined card (4000000000000002) → Card accepted ✓
- Step 3: Click "Pay Now" → Expected: "Card declined" error | Actual: Generic "Error occurred" message
- Result: Fail | 14:45 | BUG-1234 - Payment error message not specific ← Bug Report pattern [Recycled]
```

**4. Bug Report for Failure** ← Bug Report STR Format [Recycled from Lesson 13]
```
Title: Checkout - Generic error message when card is declined

Severity: Medium | Priority: P2
Environment: Chrome 121.0, macOS 14.3, staging.example.com, Build 4521

Steps to Reproduce:
1. Add any item to cart
2. Proceed to checkout, enter shipping info
3. Enter declined test card: 4000000000000002
4. Click "Pay Now"

Expected: Specific error "Your card was declined. Please try another card."
Actual: Generic error "An error occurred. Please try again."

Attachments: screenshot_checkout_error.png
Reproducibility: Always
```

**5. Handle Blocked Test** ← Blocked Handling pattern
```
TC-CHECKOUT-005: Apply discount code
- Precondition: Valid discount code exists → Checked promo system → ✗ Promo service returning 503
- Result: Blocked | 15:10 | Promo service down, notified backend team
```

**6. Execution Summary** ← Status Summary pattern
```
Test Execution Log | 2024-03-15 | Tester: [Name]
Build: 4521 | Environment: Chrome 121.0, macOS 14.3, staging.example.com

| TC ID | Title | Status | Time | Notes |
|-------|-------|--------|------|-------|
| TC-CHECKOUT-001 | Add single item | Pass | 14:32 | Cart updated correctly |
| TC-CHECKOUT-002 | Complete checkout | Pass | 14:38 | Order confirmed, email received |
| TC-CHECKOUT-003 | Declined card error | Fail | 14:45 | BUG-1234: Generic error message |
| TC-CHECKOUT-004 | Guest checkout | Pass | 14:55 | Works without login |
| TC-CHECKOUT-005 | Discount code | Blocked | 15:10 | Promo service down |
| TC-CHECKOUT-006 | Change address | Pass | 15:18 | Address updates correctly |
| TC-CHECKOUT-007 | Remove from cart | Pass | 15:25 | Item removed, total recalculated |
| TC-CHECKOUT-008 | Empty cart error | Pass | 15:30 | "Cart is empty" message shown |

Summary: 6 Pass | 1 Fail | 1 Blocked
Bugs Filed: BUG-1234 (Medium/P2)
Blockers: Promo service down (backend notified)
Recommendation: Release OK for core checkout. Fix BUG-1234 in next sprint. Retest TC-CHECKOUT-005 when promo service restored.
```

**7. Defensive Test Included** ← Defensive Testing pattern
```
TC-CHECKOUT-008 tested negative scenario: empty cart behavior
TC-CHECKOUT-003 tested error handling: declined payment
```

**Variation Box:**

- **If you have more time:** Add exploratory session around payment edge cases (multiple payment methods, switching methods mid-checkout)
- **If testing an API:** Execute via Postman: POST /cart/add, POST /checkout, verify response codes and bodies
- **If this is a hotfix:** Execute only P1 tests (001, 002, 003), skip P2/P3, 15-minute turnaround

---

## 8. The Implementation Exercise

**Phase 1: Execute (Don't Look at Answers!)**

**Difficulty Scale:** ★ = Easy → ★★★ = Advanced

Complete these 5 test execution tasks:

1. ★ **Basic Execution:** Execute this test case and document the result:
   ```
   TC-LOGIN-001: Valid user can log in
   Preconditions: User account "test@example.com" exists
   Steps: 1. Navigate to login 2. Enter email 3. Enter password "Test123!" 4. Click Sign In
   Expected: Dashboard displays with welcome message
   ```

2. ★★ **Document a Failure:** The test below failed. Write the execution log entry and bug report:
   ```
   TC-SEARCH-001: Search returns relevant results
   Observation: Search for "laptop" returns 0 results, but laptops exist in catalog
   ```

3. ★★ **Handle Blocked Test:** You can't execute TC-PAYMENT-001 because the payment gateway is in maintenance mode. Document this correctly.

4. ★★ **Defensive Testing:** TC-FORM-001 tests that the contact form submits successfully. Write a defensive version that tests what happens with empty required fields. *[Uses Boundary/Negative testing from Lesson 8]*

5. ★★★ **Execution Summary:** After executing 20 tests with results (15 Pass, 3 Fail, 2 Blocked), write the end-of-session summary including recommendations.

**Phase 2: Self-Check (After You've Completed Your Tasks)**

1. ```
   TC-LOGIN-001: Pass | [timestamp] | Dashboard displayed, "Welcome test@example.com" shown
   Environment: [Browser version, OS, URL]
   ```
   *Note: Uses Test Execution Log pattern. Alternative: Include screenshot of dashboard.*

2. ```
   Execution Log Entry:
   TC-SEARCH-001: Fail | [timestamp] | BUG-1235 - Search returns empty for valid query
   
   Bug Report:
   Title: Search - Returns 0 results when searching for existing products
   Severity: High | Priority: P1
   Environment: [Browser, OS, URL, Build]
   Steps: 1. Navigate to search 2. Enter "laptop" 3. Click Search
   Expected: Results show laptop products (confirmed 15 laptops in catalog)
   Actual: "No results found" message displayed
   Attachments: search_results_screenshot.png
   ```
   *Note: Uses Bug Report STR pattern. Alternative: Include database query showing products exist.*

3. ```
   TC-PAYMENT-001: Blocked | [timestamp] | Payment gateway in maintenance (scheduled until 18:00)
   Action: Notified DevOps, will retest after maintenance window
   ```
   *Note: Uses Blocked Handling pattern. Key: Don't mark as Failed—it's not a bug.*

4. ```
   TC-FORM-001-NEG: Submit contact form with empty required fields
   Preconditions: Form loaded, fields empty
   Steps: 1. Leave Name field empty 2. Leave Email field empty 3. Click Submit
   Expected: Validation errors for Name and Email displayed, form not submitted
   ```
   *Note: Uses Defensive Testing pattern. Alternative: Test each required field individually.*

5. ```
   Execution Summary | [Date] | Tester: [Name]
   
   Results: 15 Pass (75%) | 3 Fail (15%) | 2 Blocked (10%)
   
   Failures:
   - BUG-1235 (High/P1): Search returns empty for valid queries
   - BUG-1236 (Medium/P2): Profile image upload fails > 5MB
   - BUG-1237 (Low/P3): Footer alignment off on mobile
   
   Blockers:
   - Payment gateway maintenance (2 tests) - ETA 18:00
   
   Recommendation: Do not release until BUG-1235 fixed (core functionality). BUG-1236 acceptable for release with known issue note. BUG-1237 can defer. Retest payment tests after 18:00.
   ```
   *Note: Uses Status Summary pattern. Key: Include specific bugs and actionable recommendation.*

---

## 9. Quick Reference Card

| When You Need To... | Use This Pattern |
|---------------------|------------------|
| Execute a test case | Setup → Execute → Verify → Document sequence |
| Record test result | `TC-[ID]: [Status] \| [Time] \| [Notes/Bug]` |
| Mark a failed test | Link to bug ticket: `Fail \| BUG-1234` |
| Handle blocked test | Document blocker + who to contact, mark Blocked (not Failed) |
| Verify preconditions | Check each precondition before Step 1, mark Ready or Blocked |
| Capture failure evidence | Screenshot + console errors + network requests |
| Report session status | X Pass / Y Fail / Z Blocked + bug list + blockers |
| Prioritize execution | P1 tests first → P2 if time → P3 if extra time |
| Investigate a failure | Reproduce → Isolate → Simplify → Capture → Document |
| Write bug from failure | `[Component] - [Behavior] when [Action]` + STR |
| Manage limited time | Time box: "30 min on this area, then move on" |
| Communicate blockers | "🚨 [Problem]. Cannot execute [impact]. Need [who]." |
| Document environment | `[Browser exact version] on [OS version], [URL], Build [number]` |
| Decide release readiness | No Critical/High bugs open, blockers resolved, P1 tests pass |
| Apply risk-based execution | Critical flows first, high-change areas, then stable areas |

---

## 10. Checkpoint: What You Now Understand

**Conceptual Check:** (Answer mentally or write down)
1. Why does verifying preconditions before executing test steps catch bugs that skipping this step misses?
2. When should you NOT use the systematic execution pattern and instead use exploratory testing?
3. What's the difference between a Failed test and a Blocked test, and why does the distinction matter?

**Transfer Check:**
- "If you were automating these tests, what would the `beforeEach()` block contain?"
  - Answer: Precondition verification—setting up user state, clearing data, navigating to starting point
- "What's the general principle the execution sequence implements?"
  - Answer: Controlled experiment with observation—isolate variables, document state, measure against expected outcomes

**Modern Practice Check:**
- "How does systematic execution support shift-left testing?"
  - Answer: Finding bugs early in the sprint through structured testing before code reaches production
- "How would you adapt this for continuous testing in CI/CD?"
  - Answer: Automated test execution with the same sequence (setup → execute → assert → report), triggered on every build

**You're ready for the next lesson when:**
- [ ] You can execute a test case following Setup → Execute → Verify → Document without looking at notes
- [ ] You can explain WHY precondition verification catches bugs (not just HOW to do it)
- [ ] You know at least 2 situations where systematic execution doesn't apply (exploratory, performance)
- [ ] You can decompose a feature into testable areas before executing tests
- [ ] You're documenting results immediately, not at end of session

---

*Reply 'next' for Lesson 17: Smoke Testing: Quick Health Checks*
