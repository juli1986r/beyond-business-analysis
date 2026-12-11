# AI Functional Documentation - Practical Example

## 1. Business Scenario

A financial platform requires documentation of its
daily transfer limit functionality.

This is a fictional scenario for demonstration purposes.

## 2. Input - Jira Requirements

### DEMO-001

Status: Done

Users can configure a daily transfer limit.

### DEMO-002

Status: Done

The system must reject transfers that exceed
the configured daily limit.

### DEMO-003

Status: Cancelled

Users can temporarily disable their transfer limit.

## 3. AI Role

Functional Manual Assistant.

## 4. Execution Prompt

Generate functional documentation using the provided
Jira requirements.

Consider only completed requirements.
Exclude cancelled issues.
Do not invent business rules.
Maintain source traceability.

## 5. Expected AI Output

### Functional Overview

The platform allows users to configure daily
transfer limits.

### Business Rules

| ID | Business Rule | Source |
|---|---|---|
| BR-01 | Users can configure a daily transfer limit. | DEMO-001 |
| BR-02 | Transfers exceeding the configured daily limit must be rejected. | DEMO-002 |

### Functional Flow

1. The user configures a daily transfer limit.
2. The user requests a transfer.
3. The system validates the configured limit.
4. Transfers exceeding the limit are rejected.

### Missing Information

- Minimum and maximum configurable amounts.
- Daily limit reset time.
- Error message displayed to the user.
- Authorization requirements.

### Excluded Requirements

DEMO-003 was excluded because its status is Cancelled.

## 6. Human Validation Checklist

- [ ] Verify source traceability.
- [ ] Validate documented business rules.
- [ ] Confirm cancelled requirements were excluded.
- [ ] Verify that no unsupported rules were added.
- [ ] Review missing information.
- [ ] Approve documentation before publication.

## 7. Skills Demonstrated

- AI Role Design
- Prompt Engineering
- Functional Analysis
- Requirements Traceability
- AI Governance
- Human-in-the-Loop
- Knowledge Management

## 8. Demonstration Status

Illustrative input and expected output.

This example does not represent an executed
production workflow or measured results.

## Author

Yulieth Gutierrez Ruiz
Senior Technical Business Analyst
