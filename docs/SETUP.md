# Setup

## Prerequisites
- Docker
- Docker Compose (v2, via `docker compose`)

## 1) Configure environment
Create a local `.env` file from the example and set values:

```bash
cp .env.example .env
```

At minimum, set:
- `N8N_BASIC_AUTH_USER`
- `N8N_BASIC_AUTH_PASSWORD`

### Required env vars for Supabase workflows
Add these before running Supabase-connected workflows:
- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`
- `SUPABASE_BUCKET`
- `JOBS_TABLE`

## 2) Start the stack

```bash
docker compose up -d
```

## 3) Stop the stack

```bash
docker compose down
```

## 4) Verify the n8n UI
Open:

```text
http://localhost:5678
```

You should be prompted for basic auth credentials.

## Smoke Test (Docker + LaTeX)
Copy and paste the following commands:

```bash
# 1) Start containers
docker compose up -d

# 2) Verify containers are running
docker ps

# 3) Check n8n is reachable
curl -I http://localhost:5678

# 4) Create a minimal LaTeX file
cat > workspace/tmp/test.tex <<'TEX'
\documentclass{article}
\begin{document}
Smoke test from the LaTeX sidecar.
\end{document}
TEX

# 5) Compile inside the latex container
docker exec -it latex pdflatex -interaction=nonstopmode -output-directory /workspace/tmp /workspace/tmp/test.tex

# 6) Confirm the PDF exists
ls -l workspace/tmp
```

You should see `workspace/tmp/test.pdf`.

## Supabase Smoke Test (DB Only)
This smoke test validates Supabase connectivity from n8n using Supabase REST (PostgREST).

### Import the workflow
1. Open n8n at `http://localhost:5678`.
2. Go to **Workflows**.
3. Choose **Import from File**.
4. Select `docs/workflows/supabase_smoketest.json`.

### Run it
1. Open the imported workflow.
2. Click **Execute Workflow** (Manual Trigger).

### What to expect
- The workflow fetches the 5 most recent rows from `{{ $env.JOBS_TABLE }}`.
- It picks the newest row and appends a marker to `notes`.

## Supabase Storage Smoke Test
This smoke test validates Storage upload and row patching.

### Import the workflow
1. In n8n, choose **Import from File**.
2. Select `docs/workflows/storage_smoketest.json`.

### Run it
1. Open the imported workflow.
2. Click **Execute Workflow** (Manual Trigger).

### What to expect
- A file is written to `/workspace/tmp/smoketest.txt`.
- It is uploaded to:
  - `{{ $env.SUPABASE_BUCKET }}/user/<user_id>/jobs/<job_id>/smoketest.txt`
- The newest job row is patched:
  - `files.smoketest` is set
  - `notes` is appended

See `docs/STORAGE_SMOKETEST.md` for details and troubleshooting.

## Job Docs MVP Workflow (CV + Cover Letter)
This workflow generates CV and cover letter PDFs using local LaTeX templates, uploads them to Supabase Storage, and patches the job row.

### Import the workflow
1. In n8n, choose **Import from File**.
2. Select `docs/workflows/job_docs_mvp.json`.
3. Save the workflow.

### Run it
1. Ensure the Supabase env vars are set in `.env`.
2. Activate the workflow (Cron runs every 2 hours), or run it manually once via the editor.

### Check generated PDFs locally
Generated files are stored at:

- `workspace/jobs/<job_id>/cv.pdf`
- `workspace/jobs/<job_id>/cover_letter.pdf`

### Check Supabase Storage
Objects are uploaded to:

- `user/<user_id>/jobs/<job_id>/cv.pdf`
- `user/<user_id>/jobs/<job_id>/cover_letter.pdf`

### Check Supabase row updates
The workflow patches:
- `files.cv`
- `files.cover_letter`
- `keywords`
- `notes`
- `updated_at`

See `docs/JOB_DOCS_MVP.md` for the exact filter, node behavior, and troubleshooting notes.
