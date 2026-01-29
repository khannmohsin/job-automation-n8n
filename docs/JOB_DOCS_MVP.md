# Job Docs MVP Workflow

This MVP n8n workflow:
- polls Supabase for jobs missing CV and/or cover letter files,
- fetches the posting HTML,
- extracts plain text,
- builds a deterministic document plan (no LLM),
- renders LaTeX using local templates in `/workspace/templates`,
- compiles PDFs using the `latex` sidecar container,
- uploads PDFs to Supabase Storage, and
- patches the Supabase row with `files`, `notes`, `keywords`, and `updated_at`.

It processes one job at a time and attempts to fail safely by writing error details into `notes` and continuing to the next job.

Manual LinkedIn research is explicitly required and noted.

## Required environment variables
Set these in `.env` before activating the workflow:
- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`
- `SUPABASE_BUCKET`
- `JOBS_TABLE`

## Supabase query filter (exact)
The workflow queries Supabase REST with:

```text
GET {{ $env.SUPABASE_URL }}/rest/v1/{{ $env.JOBS_TABLE }}
  ?select=id,user_id,company,title,location,department,posting_url,files,notes,keywords,created_at
  &applied=eq.false
  &posting_url=not.is.null
  &or=(files.is.null,files->>cv.is.null,files->>cover_letter.is.null)
  &order=created_at.desc
  &limit=10
```

## Storage paths used
The workflow uploads with `PUT` and `x-upsert: true`.

- CV PDF:
  - `user/<user_id>/jobs/<job_id>/cv.pdf`
- Cover letter PDF:
  - `user/<user_id>/jobs/<job_id>/cover_letter.pdf`

Full URL shape:

- `{{ $env.SUPABASE_URL }}/storage/v1/object/{{ $env.SUPABASE_BUCKET }}/<path>`

## Supabase updates written
On success, the workflow patches:

- `files.cv = { bucket, path, generated_at }`
- `files.cover_letter = { bucket, path, generated_at }`
- `keywords = plan.keywords` (existing keywords are kept if present)
- `notes` is appended with a line like:
  - `[n8n] Generated CV+CL PDFs. Limitations: Manual LinkedIn research required.`
- `updated_at = <ISO timestamp>`

On failure (fetch, extraction, compile, upload), the workflow appends a failure note and updates `updated_at`.

## Import and run
1. Open n8n at `http://localhost:5678`.
2. Go to **Workflows**.
3. Choose **Import from File**.
4. Select `docs/workflows/job_docs_mvp.json`.
5. Save the workflow.
6. Ensure the required env vars are set in `.env`.
7. Activate the workflow.

## Troubleshooting
- No jobs processed:
  - Confirm the env vars are set and valid.
  - Confirm there are jobs matching the filter (missing `files.cv` or `files.cover_letter`).
- Posting fetch fails:
  - Some sites block bots or require scripts; the workflow will append a fetch failure note.
- Extraction fails (< 800 chars):
  - The workflow will skip generation and append an extraction failure note.
- LaTeX compilation fails:
  - The workflow appends the last ~40 log lines into `notes`.
  - Confirm the `latex` container is running and templates compile.
- Upload fails:
  - Confirm the bucket exists and the service role key has permission.
  - If your Supabase version expects `POST` rather than `PUT`, update the upload nodes accordingly.
