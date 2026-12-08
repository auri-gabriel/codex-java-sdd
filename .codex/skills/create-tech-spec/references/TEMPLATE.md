# Technical specification

## Summary

[Summarize the architecture and implementation strategy.]

## System architecture

[List new or modified components, responsibilities, relationships, and data flow.]

## Implementation design

### Interfaces

```text
ServiceName
  method(input) -> output
```

### Data models

#### [Type] — [short description]

| Field | Type | Required | Description |
|---|---|---|---|
| [field] | [type] | yes/no | [description] |

```json
{ "field": "realistic value" }
```

### API endpoints

| Method | Route | Description |
|---|---|---|
| GET/POST | /api/... | [description] |

[Document parameters, success, empty, validation, upstream, and partial-failure responses for every endpoint.]

## Integration points

[Document external services, authentication, timeouts, retries, and error handling, if applicable.]

## Test approach

| ID | Test case | Acceptance criteria | Expected result |
|---|---|---|---|
| TU-01 | [unit case] | CA-01 | [result] |
| TI-01 | [integration case] | CA-01 | [result] |
| E2E-01 | [E2E case] | CA-01 | [result] |

## Development sequencing

[List implementation order and technical dependencies.]

## Compliance

[Confirm `AGENTS.md`, applicable rules, and applicable skills were read. Record justified deviations.]

