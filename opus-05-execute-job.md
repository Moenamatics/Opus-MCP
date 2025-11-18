# Execute Job

**POST** /job/execute

## Parameters

**jobExecutionId** *required* `string`

- ID of the job to executed

**jobPayloadSchemaInstance** *required* `object`

- `jobPayloadSchema` from the Initiate Job response with value for each input populated.

### Example Request:

```json
{
    "jobExecutionId": "2514",
    "jobPayloadSchemaInstance": {
        "workflow_input_we4tej0ly": {
            "value": "API Test Project",
            "type": "str"
        },
        "workflow_input_a0hk6ujuo": {
            "value": 45.8,
            "type": "float"
        },
        "workflow_input_h69vx5i4a": {
            "value": "https://files.opus.com/media/private/uploaded/media_file_001.pdf",
            "type": "file"
        },
        "workflow_input_m2z6rkzgj": {
            "value": true,
            "type": "bool"
        },
        "workflow_input_2kbsjrx1y": {
            "value": [
                "User1",
                "User2",
                "User3"
            ],
            "type": "array"
        },
        "workflow_input_bzti690ga": {
            "value": {
                "client_id": "C-456",
                "is_priority": true
            },
            "type": "object"
        },
        "workflow_input_k3ayfjyh7": {
            "value": "2025-11-09",
            "type": "date"
        },
        "workflow_input_auqgnzk8d": {
            "value": [
                "https://files.opus.com/media/private/uploaded/media_report.docx",
                "https://files.opus.com/media/private/uploaded/media_image.png"
            ],
            "type": "array_files"
        }
    }
}
```

### Schema:

```json
{
  "jobExecutionId": "string", // The ID of the job execution
  "jobPayloadSchemaInstance": {
    // description: Job payload schema instantiated by the client
  }
}
```

---

## Responses

**Code:** `201`

**Media Type:** `application/json` *Controls Accept header

### Example Value

```json
{
  "success": true,
  "message": "Job execution has been started",
  "jobExecutionId": "2514",
  "jobPayloadSchemaInstance": {
    "workflow_input_we4tej0ly": "API Test Project",
    "workflow_input_a0hk6ujuo": 45.8,
    "workflow_input_h69vx5i4a": "https://files.opus.com/media/private/uploaded/media_file_001.pdf",
    "workflow_input_m2z6rkzgj": true,
    "workflow_input_2kbsjrx1y": [
      "User1",
      "User2",
      "User3"
    ],
    "workflow_input_bzti690ga": {
      "client_id": "C-456",
      "is_priority": true
    },
    "workflow_input_k3ayfjyh7": "2025-11-09",
    "workflow_input_auqgnzk8d": [
      "https://files.opus.com/media/private/uploaded/media_report.docx",
      "https://files.opus.com/media/private/uploaded/media_image.png"
    ]
  }
}
```

### Schema:

```json
{
  "success": "boolean", // Success status
  "message": "string", // Message
  "jobExecutionId": "string", // Job execution ID
  "jobPayloadSchemaInstance": {}
}
```
