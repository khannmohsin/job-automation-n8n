# Supabase Storage Smoke Test

This workflow verifies that n8n can:
- read the newest job row from Supabase,
- upload a small text object to Supabase Storage, and
- patch the job row's `files` and `notes` fields.

It does not use LaTeX or any LLM.

## Required environment variables
Set these in your local `.env`:
- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`
- `SUPABASE_BUCKET`
- `JOBS_TABLE`

## Import and run
1. Open n8n at `http://localhost:5678`.
2. Go to **Workflows**.
3. Choose **Import from File**.
4. Select `docs/workflows/storage_smoketest.json`.
5. Open the workflow and click **Execute Workflow** (Manual Trigger).

## Where the object is stored
The workflow uploads to:

- `user/<user_id>/jobs/<job_id>/smoketest.txt`

Specifically:

- `{{ $env.SUPABASE_BUCKET }}/user/<user_id>/jobs/<job_id>/smoketest.txt`

## What gets written to the job row
The workflow patches two fields on the newest row:

1. `files.smoketest`

```json
{
  "bucket": "<SUPABASE_BUCKET>",
  "path": "user/<user_id>/jobs/<job_id>/smoketest.txt",
  "generated_at": "<ISO timestamp>"
}
```

2. `notes`

A line like this is appended:

```text
[n8n storage smoke test] uploaded user/<user_id>/jobs/<job_id>/smoketest.txt at <ISO timestamp>
```

## Upload method (POST vs PUT)
This workflow uses `POST` to:

- `/storage/v1/object/{bucket}/{path}`

with header:

- `x-upsert: true`

If your Supabase version requires `PUT` instead, change the **Upload to Storage** node method from `POST` to `PUT` and keep the same URL and headers.

## Troubleshooting
- 403 Forbidden: service role key is wrong, or bucket policies block the action.
- 404 Not Found: bucket does not exist, or the base URL is incorrect.
- 415 Unsupported Media Type: ensure `Content-Type: text/plain` is set.
