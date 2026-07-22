# WBGT Log

A phone-first tool for logging wet bulb globe temperature at outdoor practice, getting the required UIL activity modifications back immediately, and writing every reading into a shared Google Sheet.

Built for the **2026–2027 UIL Heat Stress & Athletic Participation required plan**, effective August 1, 2026, which covers outdoor marching band activities alongside athletics.

## What it does

- Enter a WBGT reading → zone, go/no-go, break requirements, practice time cap, cooling zone status
- Counts down to the next required reading (30 minutes during practice)
- Warns when the pre-practice reading is older than the 15-minute window
- Tracks the practice clock against the 2-hour and 1-hour caps
- Syncs readings and the practice clock across every connected phone
- Saves locally first, so a dead signal on the field never loses a reading

## Zone thresholds

Class 2 and Class 3 are geographic — check the UIL WBGT map for your campus. Most of East and coastal Texas is Class 3.

| | Class 2 | Class 3 | Requirement |
|---|---|---|---|
| Green | < 79.7°F | < 82.0°F | Normal. 3 breaks/hr, 3 min each |
| Yellow | 79.7–84.6 | 82.0–86.9 | Discretion on intense work. 3 breaks/hr, 4 min each |
| Orange | 84.7–87.6 | 87.0–90.0 | 2 hr max. 4 breaks/hr, 4 min each |
| Red | 87.7–89.7 | 90.1–92.0 | 1 hr max. No equipment, no conditioning, 20 min rest |
| Black | ≥ 89.8 | ≥ 92.1 | No outdoor activity |

Rapid cooling zone with cold-water immersion is required from yellow up.

## Files

- `index.html` — the whole app. No build step, no dependencies.
- `Code.gs` — Apps Script that lives in your master sheet.

## Setup

**1. Publish the page**

New repo → upload `index.html` and `README.md` → Settings → Pages → Deploy from a branch, `main` / `root`. Live at `https://<username>.github.io/<repo>/`. On your phone, open it and Add to Home Screen.

**2. Wire up the sheet**

In your master spreadsheet: Extensions → Apps Script. Paste `Code.gs` over the default `Code.gs`, change `TEAM_CODE` to anything you like, save.

Deploy → New deployment → Web app:
- Execute as: **Me**
- Who has access: **Anyone** (not "Anyone with a Google Account" — that blocks the app)

Authorize when prompted. Copy the URL ending in `/exec`.

**3. Connect each phone**

Open the app → Shared sheet → paste the `/exec` URL and the same team code → Save and sync. A tab named **WBGT Log** appears in your master sheet on the first sync. Repeat on any phone that logs readings.

Changing `Code.gs` later requires Deploy → Manage deployments → edit → Version: **New version**. Saving alone doesn't republish.

## How syncing behaves

Every reading is written to the phone first and queued for the sheet. The pill next to "Reading log" shows the state: **Synced**, **N waiting**, or **Offline**. Queued readings upload on the next save, every 45 seconds, or when the phone comes back online.

Readings carry a unique ID, so a retry never duplicates a row. Once a reading is in the sheet it can't be deleted from the app — correct it in the sheet, which is the record of last resort.

The practice clock syncs too, so starting practice on one phone starts it on all of them. Last change wins.

## Notes

- Readings are entered by hand. Use a WBGT instrument set up 30 minutes before practice, or an approved internet-based source, read within 15 minutes of the start.
- The `/exec` URL is stored per device rather than committed to this repo, so a public repo doesn't expose write access to your sheet.
- Confirm every call against the [official UIL plan](https://www.uiltexas.org/health/info/2026-2027-heat-stress-athletic-participation-required-plan) and your district's emergency action plan.
