# pipeline-dashboards

Custom recruiter pipeline dashboards for Rippling ATS requisitions.

Each dashboard is a single self-contained HTML file — open it in any browser to view. No build step, no dependencies.

## Dashboards

- [`pipeline-8010-staff-security-engineer-detection-response.html`](pipeline-8010-staff-security-engineer-detection-response.html) — Req 8010 · Staff Security Engineer - Detection and Response

## How to edit a dashboard

1. Open the dashboard HTML file in your browser
2. Click **Enable edit mode** to drag candidates between stages, edit statuses, add notes, or manage status types
3. Click **Export data block** to copy the updated `INITIAL_STATUS_OPTIONS`, `INITIAL_STAGE_COUNTS`, and `INITIAL_CANDIDATES` JavaScript block
4. In GitHub, open the HTML file, click the pencil icon, paste the block over the existing one, and commit

Edit-mode changes live in the browser only until you export and commit them to this repo.
