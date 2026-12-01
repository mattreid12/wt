# Plan: Google Health → tracker sync

Status (1 Dec 2026): **sync job built** in the separate private repo `mattreid12/health-sync`. It writes the raw API data to a growing `history.json` plus a rolling 14-day `health.json`, so the format differs from the simplified one below. **Tracker side built:** cardio fitness (Uth + HUNT), training load / acute:chronic ratio and sleep cards on the Charts page; Google values as form placeholders; settings in Settings → Google health data (browser-only). The rest of this document is the original plan, kept for reference.

## Goal

Pull resting pulse, steps and sleep (bedtime, wake time, duration, score) from Google into the tracker automatically every day:

- **Without** the sync ever writing to `data.json`.
- With anything typed by hand in the tracker always winning over the Google value.

## Design in one picture

```
Google Health API ──(daily, Cloud Scheduler)──▶ Cloud Run job ──(GitHub API)──▶ wt-health/health.json
                                                                                       │ read-only
tracker.html ◀── data.json (your entries, read/write) ─────────────────────────────────┘
             merges the two by date at display time; manual value wins
```

- **Separate repo.** `health.json` lives in its own private repo, `wt-health`. The job's GitHub token can write only that repo, so a bug or a leaked token can't touch `data.json`.
- **Job owns `health.json` entirely.** It is safe to delete and rebuild (backfill) at any time.
- **Read-only on the page.** The page reads `health.json` but never writes it, and never copies Google values into `data.json`.

---

## Step 0: Check the Google side first (go / no-go)

Do this before building anything. The answers decide whether the plan works as written.

1. **Which API has the data now?** Google has been retiring the Google Fit APIs and moving Fitbit data to a newer Google Health API. Check which one serves this account's data today.
   - Also confirm which device or app records it (Fitbit / Pixel Watch / other).
2. **Which fields does it expose?** Confirm all six:
   - daily resting heart rate
   - daily step total
   - sleep session start and end times
   - sleep duration
   - sleep score
   - which date each value is assigned to
3. **What OAuth scopes are needed, and how sensitive are they?**
   - Testing mode: an app left in "Testing" has its refresh tokens expire after **7 days**. A once-a-day job would then need a manual re-login every week.
   - Production mode: can a personal-use app be moved to "In production" without full verification for these scopes? Sensitive scopes show an "unverified app" warning but work. Restricted scopes may need a security assessment.
4. **Decide:**
   - Refresh tokens last: carry on.
   - 7-day expiry is unavoidable: decide whether a weekly re-login is acceptable. A small "Reconnect Google" page could make it a 10-second job. Otherwise stop here.

Output of step 0: API name, base URL, endpoints, scopes, and the token-lifetime answer. Note them in this file.

---

## Step 1: Google Cloud setup (you, in the console; about 20 min)

1. Create or choose a GCP project, e.g. `wt-health-sync`.
2. Enable the health API from step 0, plus:
   - Cloud Run
   - Cloud Scheduler
   - Secret Manager
   - Cloud Build
   - Artifact Registry
3. OAuth consent screen:
   - User type External, app name "wt health sync".
   - Add the scopes from step 0.
   - Add yourself as a test user (or publish, per step 0).
4. Create an OAuth client ID of type **Desktop app**, used for the one-time local sign-in.
5. Run the one-time auth script (`health-sync/auth.mjs`, written in step 3). It opens a browser, you approve, and it prints a **refresh token**.
   - Run it on your own computer: it needs your browser.
6. Secret Manager, create:
   - `google-oauth-client` (client ID + secret, JSON)
   - `google-refresh-token`
   - `github-health-token` (from step 2)
7. Create a service account `wt-health-sync@…` with:
   - `roles/secretmanager.secretAccessor` on the three secrets.
   - `roles/secretmanager.secretVersionAdder` on `google-refresh-token`, only if Google rotates refresh tokens. The job then saves the new one.

## Step 2: GitHub setup (you; about 5 min)

1. Create a private repo `mattreid12/wt-health` containing `health.json`:
   ```json
   { "version": 1, "source": "google-health", "updated": null, "days": {} }
   ```
2. Fine-grained token **for the job**:
   - Repository access: only `wt-health`.
   - Permissions: Contents read & write.
   - Expiry: 1 year, with a calendar reminder.
   - Store it in Secret Manager as `github-health-token`.
3. Token **for the page**: edit the existing tracker token to add `wt-health`.
   - This gives the page write access to `wt-health` too. That's acceptable because the page never writes it.
   - Optional, stricter: a separate read-only token for `wt-health`. This needs a second token field in Settings.

### `health.json` format

```json
{
  "version": 1,
  "source": "google-health",
  "updated": "2026-12-01T09:31:12Z",
  "days": {
    "2026-11-30": {
      "rp": 54,
      "steps": 8.53,
      "sleepStart": "2026-11-29T23:12",
      "sleepEnd": "2026-11-30T06:48",
      "sleepMin": 456,
      "sleepScore": 82
    }
  }
}
```

- **Keyed by date (`YYYY-MM-DD`, local time)**, the same as `data.json`.
- **Sleep belongs to the date you wake up.** The night of 29→30 Nov sits under 30 Nov, next to that morning's weight and resting pulse.
- **Steps are in thousands**, to match the tracker (8,530 steps → `8.53`).
- **Times are local, with no zone**, the same convention as fast start/end.
- **Missing values are left out**, never stored as 0.
- **Size:** about 365 small records a year; one file is fine for years.

## Step 3: The sync job (code in this repo, `health-sync/`)

Node 22, no framework. Files:

```
health-sync/
  package.json
  sync.mjs        # the Cloud Run job
  auth.mjs        # one-time local sign-in that prints a refresh token
  google.mjs      # health API calls (filled in from step 0)
  github.mjs      # GET/PUT health.json with sha handling
  Dockerfile      # or rely on `gcloud run jobs deploy --source`
  README.md       # setup + redeploy commands
```

What `sync.mjs` does on each run:

1. Read the secrets (they're mounted as env vars by Cloud Run).
2. Exchange the refresh token for an access token.
   - If Google returns a new refresh token, add it as a new secret version.
3. Fetch the **last N days**, default N = 4, set by the `DAYS` env var or an argument.
   - Steps and sleep scores can arrive late if the watch syncs late, so re-fetching a few days fixes them without extra logic.
4. Build day records in the format above, converting units and dropping empty fields.
5. GET `health.json` and its sha, replace those N days, then PUT.
   - Skip the PUT if nothing changed, to avoid empty commits.
   - Commit message: `health-sync: 2026-11-27..2026-11-30`.
   - On a 409/422 conflict: re-GET and retry, up to 3 times.
6. Log a one-line summary. Exit non-zero on any failure, so Cloud Run marks the run failed.

**Backfill:** run once with `DAYS=90` to fill history.

## Step 4: Deploy and schedule

From `health-sync/`, roughly:

```bash
gcloud run jobs deploy wt-health-sync --source . --region europe-west2 \
  --service-account wt-health-sync@PROJECT.iam.gserviceaccount.com \
  --set-secrets GOOGLE_OAUTH=google-oauth-client:latest,GOOGLE_REFRESH=google-refresh-token:latest,GITHUB_TOKEN=github-health-token:latest \
  --set-env-vars GITHUB_REPO=mattreid12/wt-health,TZ=Europe/London,DAYS=4 \
  --max-retries 1 --task-timeout 120s
```

```bash
gcloud run jobs execute wt-health-sync --region europe-west2 --update-env-vars DAYS=90
```

```bash
gcloud scheduler jobs create http wt-health-sync-daily --location europe-west2 \
  --schedule "37 9 * * *" --time-zone Europe/London \
  --uri "https://run.googleapis.com/v2/projects/PROJECT/locations/europe-west2/jobs/wt-health-sync:run" \
  --http-method POST --oauth-service-account-email wt-health-sync@PROJECT.iam.gserviceaccount.com
```

- **Schedule:** 09:37 daily, after a typical morning watch sync. Consider a second run at about 21:37 so the day's steps update during the evening.
- **Permission:** the scheduler's service account needs `roles/run.invoker` on the job.
- **Alerting:** a Cloud Monitoring alert on failed job executions that emails you. The page's staleness warning (step 5) is a second safety net.
- **Cost:** expected £0. A couple of short runs a day is well inside the free tiers.

## Step 5: Tracker page changes (`tracker.html`)

1. **Settings.** Add an optional "Google health data" section with repo (default `wt-health`), branch (default `main`) and file (default `health.json`).
   - Empty repo = feature off, so the page keeps working for anyone without it.
2. **Loading.**
   - `loadHealthAsync()`: `ghGet` on the health repo, cached in localStorage under `wt26_health` like the entries cache.
   - A 404 or error leaves the cache as it is, logs a warning and never blocks the page.
   - `ghUrl`/`ghGet` currently assume the main repo, so they need an optional repo parameter.
3. **Merging.** Add a `mergeHealth(entries, health)` step before `enrich()`:
   - Covers every date in either source, so days with only Google data still appear.
   - Manual `rp`/`steps` win over Google. Mark where each value came from, e.g. `e.src = { rp: 'manual' | 'google', steps: … }`.
   - Sleep fields come straight from Google.
   - Also fix `isEntryEmpty` and the history delete logic: a Google-only day must not show a Delete button that does nothing.
4. **Entry form.**
   - Do **not** put Google values into the inputs. Otherwise auto-save would copy them into `data.json` and freeze them.
   - Instead show them as the placeholder, e.g. `54 · Google`. Typing a value overrides it; clearing the input goes back to Google.
   - Show last night's sleep as a read-only line beside the fast display, e.g. `😴 23:12 → 06:48 · 7h36 · score 82`.
5. **Display.**
   - **Stats strip:** resting pulse uses the merged value. Add "Sleep (7d avg)".
   - **New Sleep card:** bars for hours slept per night, a sleep-score line, and a tooltip with bed and wake times. Use the existing `renderChart`.
   - **Resting pulse:** add a chart if one isn't already worth having. Check what the current stats show first.
   - **History table and cards:** add Sleep and Score columns. Show Google-sourced values in muted text or with a small "G" marker.
   - **Weekly summary:** add average sleep and average resting pulse.
   - **CSV export:** add `sleepStart`, `sleepEnd`, `sleepMin` and `sleepScore` columns, plus `rpSource` and `stepsSource`.
6. **Staleness.** If `health.updated` is more than 36 hours old, show a small warning in the sync status, e.g. "Google data last updated 2 days ago". This catches an expired token or a broken job.

## Step 6: Verify

- **Job:** run `node sync.mjs` locally against a scratch repo. Check the output format, units, which date sleep lands on, and that a re-run without changes makes no commit.
- **Conflict handling:** force a sha mismatch and confirm the retry path works.
- **Cloud run:**
  - Run the job manually and check the commit in `wt-health`.
  - Do the 90-day backfill.
  - Spot-check about 5 days against the Google/Fitbit app.
- **Page:** test in a browser (Playwright, phone width):
  - placeholders show and typing overrides
  - Google-only days show up
  - charts and table render
  - CSV export has the new columns
  - the staleness warning appears when `updated` is old
  - with the feature off, nothing changes
- **First week:** check daily that the scheduled run succeeded. After day 8, confirm the refresh token hasn't expired (the step 0 risk).

## Decisions to confirm tomorrow

- [ ] **Device and app:** which one records the data (Fitbit / Pixel Watch / other)?
- [ ] **Refresh-token lifetime:** is a weekly re-login acceptable if it can't be avoided?
- [ ] **Run times:** run once (morning) or twice (morning + evening for steps)?
- [ ] **Page token:** reuse the tracker token (simplest) or use a separate read-only token?
- [ ] **Precedence:** keep "manual beats Google" for steps as well as pulse? Once synced, you could stop typing steps entirely.
- [ ] **Region:** `europe-west2` (London) and time zone `Europe/London`. Correct?

## Split of work

| Who | What |
|---|---|
| You | Step 0 answers (with me), step 1 console setup, running `auth.mjs` locally, step 2 repo + tokens, running the `gcloud` deploy commands (or attaching a machine with `gcloud` logged in) |
| Claude | `health-sync/` code, `auth.mjs`, README with exact commands, all `tracker.html` changes, local tests, this plan updated with step 0 findings |
