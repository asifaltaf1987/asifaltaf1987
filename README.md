# HS Mittweida Research Intelligence Dashboard

Automated, free, self-updating research output dashboard for Hochschule
Mittweida, built on the OpenAlex API (no subscription, no API key) and
hosted on GitHub Pages.

- Data source: [OpenAlex](https://openalex.org) — institution ID `I116397343`
- Update mechanism: GitHub Actions (scheduled weekly, or run manually)
- Hosting: GitHub Pages (free for public repos)
- Cost: €0
- Live site: `https://<your-username>.github.io/hsm-research-dashboard/`

## Repository structure

```
hsm-research-dashboard/
├── .github/workflows/update.yml   # scheduled + manual data refresh
├── scripts/fetch_openalex.py      # fetch + dedupe + aggregate
├── assets/
│   ├── dashboard.js               # all front-end logic, filtering, charts
│   └── hsm-logo.png               # HS Mittweida logo (currently disabled in index.html)
├── data/                          # publications.json, summary.json (generated, not hand-edited)
├── index.html                     # the dashboard page itself
└── README.md
```

## What the dashboard shows

- Total publications, total citations, institution h-index
- Open Access share and breakdown (gold / green / hybrid / bronze / closed)
- Publications per year and citations per year, as click-to-filter charts
- Document type distribution (click a bar to filter)
- International collaboration by country (click a country to filter)
- A searchable, sortable, paginated table of every publication, with
  filters for document type, Open Access status, and country, plus a
  free-text search across titles and author names
- Clicking chart elements and country entries cross-filters the whole
  page (KPIs, other charts, and the table all update together), the
  same interaction pattern as the PowerBI/Scopus dashboards this project
  was modeled after

## Step-by-step: go live (first-time setup)

### 1. Create the repository
On GitHub, create a new **public** repository, e.g. `hsm-research-dashboard`.
It must stay public for GitHub Pages to work on the free plan — see the
"On repository visibility" note below for the trade-offs if you want to
restrict access.

### 2. Upload the files
Push the full folder structure exactly as laid out above, including the
hidden `.github` folder. Either via `git`:

```bash
git init
git remote add origin https://github.com/<your-username>/hsm-research-dashboard.git
git add .
git commit -m "Initial commit"
git branch -M main
git push -u origin main
```

or via the GitHub web UI ("Add file → Upload files"). If using the web UI,
double-check `.github/workflows/update.yml` actually appears in the repo
afterward — the web uploader sometimes silently skips dot-folders. If it's
missing, create it manually via "Add file → Create new file" and type the
full path into the filename box.

### 3. Set your contact email
Open `scripts/fetch_openalex.py` and replace:
```python
CONTACT_EMAIL = "your-email@hs-mittweida.de"
```
with a real address. This only puts you in OpenAlex's free "polite pool"
for faster, more reliable responses.

### 4. Allow the workflow to write to your repo
**Settings → Actions → General → Workflow permissions** → select
**"Read and write permissions"** → Save.

### 5. Run the workflow once, manually
**Actions → Update publications data → Run workflow**. When it finishes,
`data/publications.json` and `data/summary.json` should appear in the repo.

### 6. Enable GitHub Pages
**Settings → Pages** → Source: **Deploy from a branch** → Branch:
**main**, folder: **/ (root)** → Save.

### 7. Confirm auto-updates
The workflow runs every **Monday at 03:00 UTC** by default. Change the
`cron:` line in `.github/workflows/update.yml` for a different schedule,
or trigger it manually anytime from the Actions tab.

## Updating the dashboard going forward

You don't need to do anything for routine data refreshes, the Monday
cron job handles that automatically. You only need to touch the repo
when you want to:

- **Pull fresh data immediately** (e.g. after correcting something in
  OpenAlex): Actions → Update publications data → Run workflow.
- **Change the look, add filters, or edit copy**: edit `index.html`
  and/or `assets/dashboard.js` directly on the Code tab, or locally
  and push. These are the only two files that control appearance and
  interactivity — `data/*.json` is regenerated automatically and
  should never be hand-edited.
- **Change what data is collected or how it's aggregated**: edit
  `scripts/fetch_openalex.py`, then run the workflow manually once to
  regenerate the JSON with the new logic.

## On repository visibility and access restriction

GitHub Pages on the **free plan only works with public repositories**.
Making this repo private on the free plan takes the live dashboard
offline entirely, it does not make it "visible only to you," it stops
serving. Private-repo Pages hosting requires GitHub Pro (~$4/month) or
higher, and even then the *published site* is still reachable by
anyone with the URL; GitHub does not add a login wall on any plan
below Enterprise Cloud.

As a lightweight, free alternative, the dashboard currently ships with
a simple password prompt (see `#lock-screen` in `index.html` and
`initLockScreen()` in `assets/dashboard.js`). This is **not real
security**: the page's HTML, JavaScript, and JSON are still fully
downloadable by anyone who opens browser developer tools, only the
password's SHA-256 hash is stored in the code, never the plaintext,
so it stops casual visitors and search engines from seeing the
content, nothing more. If genuine access control is ever needed
(e.g. before a public launch, or for sensitive drafts), that requires
moving to a hosting provider with real authentication rather than
GitHub Pages.

To change the password:
```bash
python3 -c "import hashlib; print(hashlib.sha256('your-new-password'.encode()).hexdigest())"
```
Paste the resulting hash into `LOCK_PASSWORD_HASH` in `assets/dashboard.js`.

## Protecting the main branch

GitHub shows a banner reading *"Your main branch isn't protected"* on
repos where anyone with write access could force-push over history or
delete `main` outright. This is unrelated to who can *view* the
repo or site, it only controls who can *change* it, and how carefully.

For a one-person repo like this, the main risk it guards against is
accidental self-inflicted damage (a bad force-push, an accidental
branch deletion), not outside interference. It's still worth
switching on:

1. **Settings → Branches** (left sidebar, under "Code and automation").
2. Under "Branch protection rules," click **Add branch ruleset** (or
   **Add rule**, depending on your GitHub UI version).
3. Set **Branch name pattern** to `main`.
4. Turn on at minimum:
   - **Require a pull request before merging** — off is fine for a
     solo repo if you don't want the extra step for every small edit;
     turn it on if you want a safety pause before changes land.
   - **Block force pushes** — recommended regardless, this is the
     one that actually prevents history from being overwritten.
   - **Restrict deletions** — prevents `main` from being deleted
     entirely.
5. Click **Create** (or **Save changes**).

Note that the GitHub Actions bot (`github-actions[bot]`, visible in
your contributors list, this is the automated commit that pushes
`data/publications.json` and `data/summary.json`) pushes directly to
`main` on every scheduled run. If you turn on **"Require a pull
request before merging,"** those automated data updates will stop
landing directly and will need a PR merged manually each time, which
defeats the point of automatic weekly updates. If you want to keep
weekly updates fully automatic, leave "Require a pull request" off
and rely on "Block force pushes" and "Restrict deletions" instead,
those two don't interfere with the workflow's normal commits.

## Notes on data quality

OpenAlex aggregates Crossref, PubMed, institutional repositories, and
publisher metadata, it is not identical to Scopus or Web of Science,
but covers the same core bibliographic and citation data for the vast
majority of indexed research, entirely free. Deduplication is
DOI-based: records sharing a normalized DOI are merged, and records
without a DOI are kept as-is since OpenAlex work IDs are already
unique per record.

Occasional metadata artifacts exist upstream (e.g. a publication
mis-tagged with an implausible year like 1822) — these come from
OpenAlex's source data, not from this pipeline, and are worth a
manual spot-check if noticed on the charts.

If you later get institutional access to Scopus or Web of Science
APIs, the same processing pattern (fetch → normalize → dedupe →
aggregate → write JSON) extends directly, add a second fetch function
per source and merge on DOI.

## Extending this further

- **Institutional repository (Monami)**: add an OAI-PMH harvester
  script alongside `fetch_openalex.py` and merge its output by
  DOI/title.
- **Department-level breakdowns**: OpenAlex doesn't expose
  department-level affiliation, this would need a small curated JSON
  mapping authors to schools, maintained by hand, similar to how
  commercial CRIS dashboards handle "school-wise productivity."
- **SDG mapping**: OpenAlex work objects include a `concepts` field
  that can be mapped to SDGs with a curated keyword table.
- **Logo**: currently commented out in `index.html` (search for
  "Logo temporarily disabled"). Remove the `<!-- -->` markers around
  the `.logo-badge` block to re-enable it; the logo file itself is
  already in the repo at `assets/hsm-logo.png`.
