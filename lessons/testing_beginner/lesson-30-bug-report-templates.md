# Lesson 30: Bug Report Templates: JIRA, GitHub, Linear

## Module 2: Bug Reporting Mastery | Beginner Level

---

## Learning Objectives

By the end of this lesson, you will be able to:
- Adapt bug reports to different tracking systems
- Use tool-specific features effectively (labels, fields, mentions)
- Create consistent reports regardless of tool
- Configure and use bug templates
- Integrate reports with development workflows

---

## Pattern: The Universal Bug Report Structure

```
Universal Bug Report Pattern:
├── IDENTIFICATION
│   ├── Title (clear, searchable)
│   ├── Type (bug, defect, issue)
│   └── Labels/Tags (component, severity)
├── CLASSIFICATION
│   ├── Severity (impact level)
│   ├── Priority (urgency)
│   └── Component/Area
├── CONTEXT
│   ├── Environment
│   ├── Version/Build
│   └── User account/type
├── REPRODUCTION
│   ├── Prerequisites
│   ├── Steps to Reproduce
│   ├── Expected Result
│   └── Actual Result
├── EVIDENCE
│   ├── Screenshots/Videos
│   ├── Logs/Console output
│   └── Trace IDs/Links
└── METADATA
    ├── Reporter
    ├── Assignee
    ├── Related issues
    └── Due date (if applicable)
```

---

## Core Concepts

### Tool Comparison Overview

| Feature | JIRA | GitHub Issues | Linear |
|---------|------|---------------|--------|
| **Structure** | Custom fields | Markdown | Custom fields |
| **Organization** | Projects, Components | Labels, Milestones | Teams, Projects, Cycles |
| **Priority** | Priority field | Labels | Priority field |
| **Templates** | Issue templates | Issue templates | Templates |
| **Automation** | Automation rules | Actions | Auto-workflows |
| **Integrations** | Extensive | Git-native | Modern tools |

### Core Fields Across Tools

Regardless of tool, always include:

| Field | Why Essential |
|-------|---------------|
| Title | First thing everyone reads |
| Steps to Reproduce | Enables reproduction |
| Expected vs Actual | Clarifies the issue |
| Environment | Enables accurate testing |
| Evidence | Proves the issue exists |
| Severity/Priority | Guides prioritization |

---

## JIRA Bug Reports

### JIRA Field Mapping

```
JIRA Standard Fields:
├── Summary → Bug title
├── Description → Full bug details
├── Issue Type → Bug
├── Priority → P1-P4
├── Severity → Critical/High/Medium/Low (custom field)
├── Component → Product area
├── Affects Version → Software version
├── Environment → Test environment details
├── Labels → Additional categorization
├── Assignee → Developer (or unassigned)
├── Reporter → You
└── Attachments → Evidence files
```

### JIRA Bug Template

```markdown
*Steps to Reproduce:*
# [Precondition/Setup]
# [Action 1]
# [Action 2]
# [Action 3]

*Expected Result:*
[What should happen]

*Actual Result:*
[What actually happens]

*Environment:*
* OS: [Operating System]
* Browser: [Browser + Version]
* URL: [Test URL]
* Build: [Version/Build number]
* User: [Account type]

*Evidence:*
[Attach screenshots, videos, logs]

*Additional Notes:*
[Workaround, related issues, oracle used]
```

### JIRA Best Practices

| Practice | Implementation |
|----------|----------------|
| Use Components | Helps auto-routing to correct team |
| Set Fix Version | Links to releases |
| Use Affects Version | Shows when bug introduced |
| Link related issues | "blocks", "is blocked by", "relates to" |
| Use @ mentions | Notify specific people |
| Add watchers | Keep stakeholders informed |

---

## GitHub Issues Bug Reports

### GitHub Issue Structure

```
GitHub Issues Approach:
├── Title → Bug title
├── Body → Markdown description
├── Labels → Severity, priority, type, component
├── Assignees → Developers
├── Milestone → Release/Sprint
├── Projects → Kanban boards
└── Comments → Discussion thread
```

### GitHub Bug Template

```markdown
## Bug Description
[Brief description of the issue]

## Steps to Reproduce
1. [Precondition/Setup]
2. [Action 1]
3. [Action 2]
4. [Action 3]

## Expected Behavior
[What should happen]

## Actual Behavior
[What actually happens]

## Environment
- **OS:** [e.g., Windows 11, macOS Sonoma]
- **Browser:** [e.g., Chrome 121, Firefox 122]
- **Version:** [e.g., v2.3.1]
- **URL:** [Test URL]

## Evidence
<!-- Paste screenshots, drag-and-drop images/videos -->

## Additional Context
- **Oracle:** [How you determined this is a bug]
- **Workaround:** [If any]
- **Related Issues:** #123, #456
```

### GitHub Label System

```
Recommended Labels:
├── Type:
│   ├── bug 🐛
│   ├── enhancement ✨
│   └── documentation 📝
├── Severity:
│   ├── severity: critical 🔴
│   ├── severity: high 🟠
│   ├── severity: medium 🟡
│   └── severity: low 🟢
├── Priority:
│   ├── priority: P1
│   ├── priority: P2
│   ├── priority: P3
│   └── priority: P4
├── Status:
│   ├── needs triage
│   ├── confirmed
│   └── cannot reproduce
└── Component:
    ├── component: auth
    ├── component: checkout
    └── component: search
```

### GitHub Best Practices

| Practice | Implementation |
|----------|----------------|
| Use task lists | `- [ ]` for verification steps |
| Reference commits | `abc1234` auto-links |
| Reference PRs | `#123` auto-links |
| Use code blocks | Triple backticks for logs |
| Drag-drop media | Easy image/video upload |
| Use templates | `.github/ISSUE_TEMPLATE/` |

---

## Linear Bug Reports

### Linear Structure

```
Linear Fields:
├── Title → Bug title
├── Description → Rich markdown
├── Priority → Urgent/High/Medium/Low/No Priority
├── Status → Backlog/Todo/In Progress/Done
├── Assignee → Developer
├── Labels → Type, component
├── Project → Product area
├── Cycle → Sprint/iteration
└── Estimate → Story points (optional)
```

### Linear Bug Template

```markdown
### Summary
[One-line description of the issue]

### Steps to Reproduce
1. [Setup/Precondition]
2. [Action]
3. [Observe]

### Expected Result
[What should happen]

### Actual Result
[What actually happens]

### Environment
| Field | Value |
|-------|-------|
| OS | [value] |
| Browser | [value] |
| Version | [value] |
| URL | [value] |

### Evidence
[Upload images/videos]

### Additional Information
- **Oracle:** [Specification/Consistency/User Expectation]
- **Regression:** [Yes/No - if known]
- **Workaround:** [Description if available]
```

### Linear Best Practices

| Practice | Implementation |
|----------|----------------|
| Use projects | Organize by product area |
| Use cycles | Track per-sprint |
| Set estimates | Enable planning |
| Use sub-issues | Break down complex bugs |
| Link to docs | Notion, Confluence links |
| Use @mentions | Alert team members |

---

## Analytical Thinking Framework

### Choosing the Right Detail Level

```
Bug Detail by Audience:
├── Large Open Source (GitHub)
│   ├── More context (external contributors)
│   ├── Detailed environment (diverse users)
│   └── Template compliance critical
├── Internal Product (JIRA)
│   ├── Team knows context
│   ├── Custom fields for metrics
│   └── Integration with sprint planning
└── Startup/Modern (Linear)
    ├── Concise is valued
    ├── Speed of report matters
    └── Async-friendly detail
```

### Cross-Tool Consistency

Always include regardless of tool:

| Element | Never Skip |
|---------|------------|
| Clear title | First thing everyone reads |
| STR | Must be reproducible |
| Expected/Actual | Clear what's wrong |
| Environment | Enables reproduction |
| Evidence | Proves issue exists |

---

## Micro-Execution Drills

### Drill 1: Convert Bug to JIRA Format (5 minutes)

Convert this informal report to JIRA format:

**Informal:** "The login is broken when I use my phone in landscape mode. Shows error 500."

**Model Solution:**
```
Summary: Login - Error 500 on mobile landscape orientation

Issue Type: Bug
Priority: High
Severity: High
Component: Authentication
Environment: Mobile

*Steps to Reproduce:*
# Open application on mobile device in landscape orientation
# Navigate to login page
# Enter valid credentials
# Tap Login button

*Expected Result:*
User is logged in and redirected to dashboard

*Actual Result:*
Error 500 displayed, user remains on login page

*Environment:*
* Device: iPhone 14 Pro
* OS: iOS 17.3
* Browser: Safari Mobile
* Orientation: Landscape
* URL: https://staging.app.com/login
* Build: v2.3.1

*Evidence:*
[Screenshot of error 500 page attached]

*Additional Notes:*
Works correctly in portrait orientation. Issue appears specific to landscape.
```

---

### Drill 2: Convert Bug to GitHub Format (5 minutes)

Convert the same bug to GitHub issue format with appropriate labels:

**Model Solution:**
```markdown
## Bug Description
Login fails with Error 500 when using mobile device in landscape orientation.

## Steps to Reproduce
1. Open application on mobile device
2. Rotate device to landscape orientation
3. Navigate to login page
4. Enter valid credentials
5. Tap Login button

## Expected Behavior
User is logged in and redirected to dashboard

## Actual Behavior
Error 500 displayed, user remains on login page

## Environment
- **Device:** iPhone 14 Pro
- **OS:** iOS 17.3
- **Browser:** Safari Mobile
- **Orientation:** Landscape
- **Version:** v2.3.1

## Evidence
[Screenshot attached]

## Additional Context
- **Works in:** Portrait orientation
- **Fails in:** Landscape orientation
- **Oracle:** Consistency (works in one orientation, not other)

---
Labels: `bug`, `severity: high`, `priority: P2`, `component: auth`, `mobile`
```

---

### Drill 3: Convert Bug to Linear Format (4 minutes)

Convert the same bug to Linear format:

**Model Solution:**
```markdown
### Summary
Login fails with Error 500 on mobile landscape orientation

### Steps to Reproduce
1. Open on mobile in landscape
2. Navigate to login
3. Enter valid credentials
4. Tap Login

### Expected Result
Successful login → Dashboard

### Actual Result
Error 500, login fails

### Environment
| Field | Value |
|-------|-------|
| Device | iPhone 14 Pro |
| OS | iOS 17.3 |
| Browser | Safari Mobile |
| Orientation | Landscape |
| Version | v2.3.1 |

### Evidence
[Screenshot]

### Notes
Works in portrait, fails in landscape only.
```

**Priority:** High
**Labels:** bug, auth, mobile

---

### Drill 4: Template Configuration (4 minutes)

Design a GitHub issue template for your team's bugs:

**Model Solution:**
```yaml
# .github/ISSUE_TEMPLATE/bug_report.yml
name: Bug Report
description: File a bug report
title: "[Bug]: "
labels: ["bug", "needs triage"]
body:
  - type: textarea
    id: description
    attributes:
      label: Bug Description
      description: A clear description of the bug
    validations:
      required: true
  - type: textarea
    id: steps
    attributes:
      label: Steps to Reproduce
      description: Steps to reproduce the behavior
      value: |
        1. 
        2. 
        3. 
    validations:
      required: true
  - type: textarea
    id: expected
    attributes:
      label: Expected Behavior
    validations:
      required: true
  - type: textarea
    id: actual
    attributes:
      label: Actual Behavior
    validations:
      required: true
  - type: dropdown
    id: severity
    attributes:
      label: Severity
      options:
        - Critical
        - High
        - Medium
        - Low
    validations:
      required: true
  - type: textarea
    id: environment
    attributes:
      label: Environment
      description: OS, Browser, Version, etc.
    validations:
      required: true
```

---

## Deep Dive

### How Different Tools Process Bugs

```
JIRA Workflow:
[Created] → [Open] → [In Progress] → [In Review] → [Done]
     ↓                    ↓
[Rejected]          [Reopened]

GitHub Workflow:
[Open] ↔ [Closed]
   ↓        ↓
Labels change to show progress

Linear Workflow:
[Backlog] → [Todo] → [In Progress] → [In Review] → [Done]
                         ↓
                    [Cancelled]
```

### Mental Model: Cover Letter vs. Form

Think of bug reports like job applications:
- **GitHub Issues** = Cover letter (free-form markdown)
- **JIRA** = Job application form (structured fields)
- **Linear** = Modern application (balance of both)

Each has advantages; key is completeness regardless of format.

### Integration Points

| Tool | Key Integrations |
|------|-----------------|
| JIRA | Confluence, Bitbucket, Slack, CI/CD |
| GitHub | Actions, PRs, Discussions, Projects |
| Linear | Figma, Notion, Slack, GitHub/GitLab |

---

## Investigation Toolkit

| Technique | Tool Application |
|-----------|------------------|
| Issue search | Find duplicates before filing |
| Label filtering | Find related bugs |
| Issue linking | Connect related issues |
| @mentions | Alert right people |
| Templates | Ensure consistency |
| Automation | Auto-label, auto-assign |
| Milestones/Cycles | Track release targets |
| Projects/Boards | Visualize workflow |

---

## Bug Triage for Different Tools

### Tool-Specific Severity Mapping

| Your Assessment | JIRA | GitHub Label | Linear Priority |
|-----------------|------|--------------|-----------------|
| System down | Blocker | severity: critical | Urgent |
| Major feature broken | Critical | severity: high | High |
| Feature impaired | Major | severity: medium | Medium |
| Minor issue | Minor | severity: low | Low |
| Trivial | Trivial | severity: low | No Priority |

### When to Use Each Tool's Features

| Situation | JIRA Feature | GitHub Feature | Linear Feature |
|-----------|--------------|----------------|----------------|
| Link to fix | Fix Version | Link to PR | Link to PR |
| Track in sprint | Sprint | Milestone | Cycle |
| Categorize | Component | Label | Label + Project |
| Notify team | Watchers | @mention | @mention |
| Block release | Blocks link | Project blocking | Blocking |

---

## Professional Habits

### Documentation Habit
- **Do:** Use templates consistently
- **Do:** Fill all required fields before saving
- **Do:** Include evidence as attachments, not just links
- **Warning:** Don't create your own structure if templates exist

### Communication Habit
- **Do:** @mention relevant people
- **Do:** Update bugs when status changes
- **Do:** Cross-reference related issues

### Time Management Habit
- **Do:** Search before creating (avoid duplicates)
- **Do:** Use templates for speed
- **Warning:** Don't spend more time formatting than investigating

### Warning Signs
- Bug reports missing required fields → Template not enforced
- Lots of "needs more info" status → Reports need more detail
- Duplicate bugs → Search before filing
- Bugs never closed → Missing status updates

---

## Modern Practice

### API Integration for Bug Reports

Modern QA tools can auto-create issues:
```
Automation Example:
├── Automated test fails
├── Captures screenshot, logs
├── Creates GitHub issue via API
├── Attaches evidence
├── Applies labels automatically
└── Links to test run
```

### Observability → Bug Report Flow

```
Modern Investigation to Report:
[Error in Sentry] → [Click "Create Issue"]
      ↓
[Pre-populated with]:
├── Stack trace
├── Environment
├── Affected users
├── Frequency
└── First/last seen
```

### Cross-Tool Standards

Teams may use multiple tools:
- **GitHub** for code issues
- **JIRA** for product backlog
- **Linear** for design team

Maintain consistent information regardless of destination.

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│          BUG REPORT TOOLS QUICK REFERENCE                   │
├─────────────────────────────────────────────────────────────┤
│  UNIVERSAL REQUIREMENTS (ALL TOOLS):                        │
│  • Clear title                                              │
│  • Steps to Reproduce                                       │
│  • Expected vs Actual                                       │
│  • Environment                                              │
│  • Evidence (screenshots, logs)                             │
│  • Severity/Priority                                        │
│                                                             │
│  JIRA-SPECIFIC:                                             │
│  • Use Components for routing                               │
│  • Set Affects/Fix Version                                  │
│  • Link related issues                                      │
│  • Use wiki markup or markdown                              │
│                                                             │
│  GITHUB-SPECIFIC:                                           │
│  • Use Labels liberally                                     │
│  • Drag-drop images                                         │
│  • Reference with #issue, @user                             │
│  • Use issue templates                                      │
│                                                             │
│  LINEAR-SPECIFIC:                                           │
│  • Use Projects for organization                            │
│  • Assign to Cycles for sprints                             │
│  • Keep descriptions concise                                │
│  • Set estimates if tracked                                 │
│                                                             │
│  BEFORE SUBMITTING:                                         │
│  □ Searched for duplicates?                                 │
│  □ All required fields filled?                              │
│  □ Evidence attached?                                       │
│  □ Correct severity/priority?                               │
└─────────────────────────────────────────────────────────────┘
```

---

## Self-Assessment Checklist

Before moving to the next lesson, verify you can:
- [ ] Create bug reports in JIRA format
- [ ] Create bug reports in GitHub Issues format
- [ ] Create bug reports in Linear format
- [ ] Use tool-specific features (labels, components, linking)
- [ ] Configure issue templates
- [ ] Map severity levels across different tools

---

## Mini-Project: Multi-Tool Bug Reporting (30 minutes)

### Scenario
Practice creating the same bug report across different tools.

### The Bug
You discovered this issue during testing:

**Observation:**
The shopping cart "Proceed to Checkout" button is disabled even when items are in the cart. Console shows "Cart validation failed: total is NaN". The issue appears when adding items with decimal quantities (e.g., 2.5 kg of produce).

### Assignment

**Part 1: JIRA Format (10 minutes)**
Create a complete JIRA bug report with all fields.

**Part 2: GitHub Format (10 minutes)**
Create a complete GitHub issue with:
- Full markdown body
- Suggested labels
- Mentions and references

**Part 3: Linear Format (10 minutes)**
Create a concise Linear issue with:
- Key details
- Priority setting
- Project/cycle assignment

### Evaluation Criteria
- [ ] All three reports contain same core information
- [ ] Tool-specific features used appropriately
- [ ] Reports are properly formatted for each tool
- [ ] Severity/priority properly translated
- [ ] Evidence references included

---

## Next Lesson Preview

In **Lesson 31: CRUD Pattern Fundamentals**, you'll learn the systematic approach to testing Create, Read, Update, and Delete operations — the foundation of testing any data-driven application.
