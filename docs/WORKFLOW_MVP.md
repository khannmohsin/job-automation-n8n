# Workflow MVP: Job Documents

This MVP n8n workflow polls Supabase for job rows that are missing CV and/or cover letter files, fetches the job posting text, renders LaTeX documents from local templates, compiles them to PDFs via the LaTeX sidecar container, uploads the PDFs to Supabase Storage, and patches the originating Supabase row.

It is intentionally minimal and deterministic. There is no real LLM call yet. LinkedIn research is explicitly deferred and recorded as a limitation.

## Architecture (Node Flow)
1. Cron trigger every 2 hours.
2. Env guard: if required Supabase env vars are missing, stop early.
3. Supabase REST query via HTTP Request.
4. Split In Batches (1 job at a time).
5. Fetch job posting HTML from `posting_url`.
6. Extract plain text from HTML.
7. If extraction is too short, patch row notes and skip generation.
8. Deterministic AI stub (placeholders only).
9. Create per-job workspace directory.
10. Render CV and cover letter LaTeX files from templates.
11. Compile PDFs using `docker exec latex pdflatex ...`.
12. If compilation fails, patch row notes and skip upload.
13. Read PDFs as binary.
14. Upload PDFs to Supabase Storage.
15. Patch Supabase row with file references + notes + updated timestamp.
16. Loop to next batch item.
17. Final no-op node.

## Supabase Query Filter (Exact)
The workflow queries Supabase REST with the following filter:

```text
GET {{ $env.SUPABASE_URL }}/rest/v1/{{ $env.JOBS_TABLE }}
  ?select=*
  &posting_url=not.is.null
  &applied=eq.false
  &or=(files.is.null,files->>cv.is.null,files->>cover_letter.is.null)
```

### Meaning
- `posting_url=not.is.null`: only rows with a job posting URL.
- `applied=eq.false`: only jobs not yet applied to.
- `or=(...)`: rows with missing `files`, or missing `files.cv`, or missing `files.cover_letter`.

## Notes Behavior
The workflow always includes the limitation string:

- `Manual LinkedIn research required`

This appears in the patched `notes` field both on success and on failure.

## Required Environment Variables
These must be defined in `.env` for the workflow to run meaningfully:
- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`
- `SUPABASE_BUCKET`
- `JOBS_TABLE`

If these are empty, the workflow exits early via the Env guard node and does not call Supabase.
