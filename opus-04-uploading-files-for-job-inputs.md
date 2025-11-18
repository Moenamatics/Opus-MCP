# Uploading Files for Job Inputs

This step is **only** required if your workflow schema contains inputs of type File (single) (`file`) or File (Multiple) (`array_files`).

You must perform this step for _each file_ you intend to upload.

---

## Generate Presigned File Upload URL

**POST** /job/file/upload

**Headers:**

- x-service-key: `<your_service_key>`

This is used to request a secure, temporary URL for uploading your file. This returns two URLs.

### Request Body

```json
{
  "fileExtension": ".pdf",
  "accessScope": "organization"
}
```

- **Note on `fileExtension`:** The extension provided should match the file you intend to upload. Opus supports files of type:
  - _.jpeg_
  - _.png_
  - _.jpg_
  - _.pdf_
  - _.docx_
  - _.csv_
  - _.xls_
  - _.xlsx_
  - _.txt_
  - _.json_
  - _.html_
  - _.xml_

- **Note on `accessScope`:** This field must be one of the following string values: `all`, `user`, `workspace`, or `organization`.

### Response:

```json
{
  "presignedUrl": "https://appliedai-opus-x1.s3.eu-central-1.amazonaws.com/media/private/uploaded/media_f8c8fc47....",
  "fileUrl": "https://files.opus.com/media/private/uploaded/media_3ca210fc-eea1-4e2c-936e-29d068878f34.pdf"
}
```

- `presignedUrl`: Use this URL to upload the file in the next step.
- `fileUrl`: Save this URL. This is used to reference the file in the Job execution request.

---

## Uploading files

- **Method:** `PUT`
- **Endpoint:** `{presignedUrl}` (Use the presignedUrl from the above step)
- **Purpose:** To upload the file's binary content.
- **Headers:** No authentication headers (e.g., `x-service-key`) are required for this `PUT` request.
- **Body:** The raw binary data of the file.
