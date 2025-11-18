# Opus MCP Server - Usage Examples

## Quick Start

### 1. Setup
```bash
# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Edit .env and add your OPUS_SERVICE_KEY
# Get your key from: Opus Platform > My Organization > Settings > API Keys
```

### 2. Configure Claude Desktop

Edit your Claude Desktop config:
- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "opus": {
      "command": "node",
      "args": ["/Users/mr/Documents/Ai apps/function1 hackathon/build/index.js"],
      "env": {
        "OPUS_SERVICE_KEY": "your_actual_service_key_here"
      }
    }
  }
}
```

### 3. Restart Claude Desktop

After editing the config, restart Claude Desktop to load the MCP server.

## Example Workflows

### Example 1: Simple Job Execution

```
You: I want to run the workflow B9uGJfZ3CFwOdMKH. 
     Can you help me understand what inputs it needs?

Claude: [Uses get_workflow_details tool]
        Here are the required inputs for this workflow...

You: Great! Please initiate a job titled "Monthly Report" 
     with description "Generate monthly sales report"

Claude: [Uses initiate_job tool]
        Job initiated successfully. Job Execution ID: 2514

You: Now execute it with these inputs:
     - TextInput: "Sales Q4 2025"
     - NumberInput: 95000

Claude: [Uses execute_job tool]
        Job execution started successfully.

You: What's the status?

Claude: [Uses get_job_status tool]
        Status: IN PROGRESS

You: [Wait a bit] Check status again

Claude: [Uses get_job_status tool]
        Status: COMPLETED

You: Show me the results

Claude: [Uses get_job_results tool]
        Here are your results...
```

### Example 2: Job with File Upload

```
You: I need to run workflow XYZ123 with a PDF file

Claude: Let me get the workflow details first.
        [Uses get_workflow_details tool]
        This workflow requires a PDF file input. Let me generate an upload URL.
        [Uses generate_file_upload_url with fileExtension: ".pdf"]

Claude: I've generated the upload URL. Please upload your PDF using:
        PUT request to: https://appliedai-opus-x1.s3...presignedUrl
        
        Once uploaded, use this fileUrl in the job:
        https://files.opus.com/media/private/uploaded/media_xxx.pdf

You: File uploaded. Now initiate and execute the job with:
     - Title: "Invoice Processing"
     - PDFInput: [use the fileUrl]

Claude: [Uses initiate_job, then execute_job]
        Job is running. Job Execution ID: 2515
```

### Example 3: Monitoring and Audit

```
You: Check the audit log for job 2514

Claude: [Uses get_job_audit_log tool]
        Here's the complete audit trail:
        - 2025-10-27T12:32:00Z - SYSTEM - Job initiated
        - 2025-10-27T12:33:15Z - SYSTEM - File validated
        - 2025-10-27T12:34:10Z - SYSTEM - Job completed
```

## Tool Reference

### get_workflow_details
```
Input: { "workflowId": "B9uGJfZ3CFwOdMKH" }
Output: Full workflow schema with jobPayloadSchema
```

### initiate_job
```
Input: {
  "workflowId": "B9uGJfZ3CFwOdMKH",
  "title": "My Job",
  "description": "Job description"
}
Output: { "jobExecutionId": "2514" }
```

### generate_file_upload_url
```
Input: {
  "fileExtension": ".pdf",
  "accessScope": "organization"
}
Output: {
  "presignedUrl": "https://...for-uploading",
  "fileUrl": "https://files.opus.com/...for-job-payload"
}
```

### execute_job
```
Input: {
  "jobExecutionId": "2514",
  "jobPayloadSchemaInstance": {
    "workflow_input_we4tej0ly": {
      "value": "Text value",
      "type": "str"
    },
    "workflow_input_a0hk6ujuo": {
      "value": 42.5,
      "type": "float"
    }
  }
}
```

### get_job_status
```
Input: { "jobExecutionId": "2514" }
Output: { "status": "COMPLETED" }
```

### get_job_results
```
Input: { "jobExecutionId": "2514" }
Output: Job results with outputs and files
```

### get_job_audit_log
```
Input: { "jobExecutionId": "2514" }
Output: Timestamped audit trail
```

## Tips

1. **Always get workflow details first** to understand required inputs
2. **Save the jobExecutionId** from initiate_job for all subsequent operations
3. **For file uploads**: Generate URL → Upload file → Use fileUrl in execution
4. **Poll status** periodically until job completes
5. **Check audit logs** for debugging failed jobs

## Supported Input Types

- `str` - Text strings
- `float` - Decimal numbers
- `bool` - True/False values
- `date` - Date values (format: YYYY-MM-DD)
- `array` - Lists of values
- `object` - JSON objects
- `file` - Single file URL (use fileUrl from upload)
- `array_files` - Array of file URLs

## Troubleshooting

**"OPUS_SERVICE_KEY environment variable is required"**
- Ensure you've set the key in Claude Desktop config or .env file

**"Workflow not found"**
- Verify your workflowId is correct
- Check the URL in Opus: app.opus.com/app/workflow/{workflowId}

**"Job execution failed"**
- Check audit log for details: `get_job_audit_log`
- Verify all required inputs are provided correctly
- Ensure file URLs are valid (if using file inputs)

**File upload issues**
- Use PUT request (not POST) to presignedUrl
- Don't include authentication headers when uploading to presignedUrl
- Verify file extension matches actual file type
