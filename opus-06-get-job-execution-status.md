# Get Job Execution Status

**GET** /job/{jobExecutionId}/status

After executing the job, you can use the `jobExecutionId` to check its status (e.g., `IN PROGRESS`, `COMPLETED`, `FAILED`).

---

## Parameters

**jobExecutionId** *required* `string`

- ID of the job whose execution status you want to check

**Headers:**

- x-service-key: `<your_service_key>`

---

## Responses

**Code:** `200`

**Media Type:** `application/json` *Controls Accept header

### Example Response:

```json
{
  "status": "IN PROGRESS"
}
```

### Schema:

```json
{
  "status": "string" // Status message of the job
}
```
