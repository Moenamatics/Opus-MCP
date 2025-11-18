# Job Audit Log

**GET** /job/{jobExecutionId}/audit

Opus allows you to retrieve a detailed, timestamped log of all system actions taken during the job's execution.

## Parameters

**jobExecutionId** *required* `string`

- ID of the job to executed

---

## Responses

**Code:** `200`

**Media Type:** `application/json` *Controls Accept header

### Example Response

```json
{
  "jobExecutionId": "2514",
  "auditTrail": [
    {
      "timestamp": "2025-10-27T12:32:00Z",
      "actor": "SYSTEM",
      "action": "Job initiated"
    },
    {
      "timestamp": "2025-10-27T12:33:15Z",
      "actor": "SYSTEM",
      "action": "File validated and processed"
    },
    {
      "timestamp": "2025-10-27T12:34:10Z",
      "actor": "SYSTEM",
      "action": "Job completed successfully"
    }
  ]
}
```

### Schema:

```json
{
  "jobExecutionId": "string",
  "auditTrail": [
    {
      "timestamp": "string",
      "actor": "string",
      "action": "string"
    }
  ]
}
```
