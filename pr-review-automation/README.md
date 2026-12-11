# PR Review Automation

> Business Process Automation with Microsoft Teams and Power Automate.

## Project Overview

Automation prototype designed to identify Pull Request
review requests through Microsoft Teams group chats.

This project is based on a real professional use case.

## Business Problem

Pull Request review requests are communicated through
group chats, requiring manual monitoring and follow-up.

## Objective

Automate the identification and retrieval of Pull Request
review requests to reduce repetitive manual tasks.

## Technologies

- Microsoft Power Automate
- Microsoft Teams
- Microsoft Teams Connector
- Conditional Logic
- Low-Code Automation

## My Role

Senior Technical Business Analyst

- Business process analysis.
- Workflow design and configuration.
- Definition of trigger conditions.
- Message filtering.
- Functional testing.
- Execution monitoring.
- Troubleshooting and error analysis.

## Workflow Architecture

```mermaid
flowchart TD
    A[Microsoft Teams Group Chat] --> B[New Message Trigger]
    B --> C{Contains PR Review Command?}
    C -->|No| D[Ignore Message]
    C -->|Yes| E[Get Message Details]
    E --> F[Process Review Request]
    F --> G[Monitor Execution]

    style A fill:#2563eb,color:#fff
    style B fill:#2563eb,color:#fff
    style C fill:#d97706,color:#fff
    style D fill:#64748b,color:#fff
    style E fill:#7c3aed,color:#fff
    style F fill:#15803d,color:#fff
    style G fill:#2563eb,color:#fff
```

## Workflow Components

| Component | Responsibility |
|---|---|
| Teams Group Chat | Input source |
| Message Trigger | Detect new messages |
| Condition | Identify review requests |
| Get Message Details | Retrieve message information |
| Execution History | Monitor workflow execution |

## Practical Example

### Input

A user sends the following command in Microsoft Teams:

`/pr-review`

### Expected Behavior

1. Detect the new message.
2. Evaluate the configured condition.
3. Retrieve the message details.
4. Process the review request.

Messages without the specified command are ignored.

## Troubleshooting

During prototype testing, the following issues
were identified:

- Invalid connector connections.
- Skipped workflow actions.
- Trigger execution issues.

Troubleshooting involved reviewing connection settings,
trigger conditions and execution history.

## Expected Benefits

- Reduced manual monitoring.
- Improved process standardization.
- Better visibility of review requests.
- Reduced repetitive administrative tasks.

## Skills Demonstrated

- Business Process Automation
- Low-Code Development
- Functional Analysis
- Workflow Design
- Integration Analysis
- Conditional Logic
- Functional Testing
- Troubleshooting

## Project Status

Proof of Concept (POC).

Workflow design, configuration and troubleshooting.

End-to-end production execution is not confirmed.

## Confidentiality

This portfolio case study uses a generalized workflow.

No internal messages, credentials, private repositories
or confidential company information are included.

## Author

**Yulieth Gutierrez Ruiz**

Senior Technical Business Analyst

[Beyond Business Analysis Portfolio](https://juli1986r.github.io/beyond-business-analysis/)
