# Inventory-Calculator

Calculator for Muscalino/PICS contracts. A phone-friendly web app that shows each contract's goals and helps teams manage live events.

## What it does

- **LOI Calculator:** pick 0, 1 or 2 lunches still to come; each adds 30 minutes to the completion time and projected LOI (not the count time remaining). Start times can be typed as military time (`2100`) or with AM/PM (`9:00 PM`). Time left = (estimated total − current total) ÷ (CPH × people on the clock). Shows the estimated completion time (without lunch) next to it and, with a start time, the projected LOI against the scheduled LOI and the CPH needed to finish on schedule.
- **NCP:** NCP = time on the clock not counting ÷ total time on the clock. Counts 10-minute breaks for everyone, supervisor non-count time (LOI − supervisor counting time), startup/meeting time (clock-in to count start, for everyone), wrap-up time after the count and any other downtime, then shows the current NCP and the wiggle room left for the team and per counter.
- **Contracts:** reads the contract list from the Google Sheet. Picking "Today's contract" fills in the LOI, CPH and NCP goal on both calculators.

CPH is items counted per man-hour (total items ÷ man-hours used).

## The Google Sheet

The app reads the sheet set in `config.js`. The sheet must be shared as **Anyone with the link can view**.

| Column | Used for |
|---|---|
| Contract Name | Required |
| Customer Number | Shown on the contract card |
| Cycle Length | Scheduled LOI, in hours (`6`, `5.5` or `5:30`) |
| NCP Goal | Goal NCP as a percent (`15` = 15%) |
| CPH Goal | Starting CPH for the time-left calculator |
| CPH Base Number | Used when CPH Goal is blank (a value of 0 counts as blank) |
| Standard Start Time | *Optional.* Usual start time in military time (`0600`, `2100`). Team members can change it in the calculator. Format this column as **Plain text** so values like `0600` keep their leading zero |
| Wrap-Up Default | *Optional.* Planned wrap-up time in hours (`1`, `0.5` or `0:30`); converted to minutes for the NCP calculator's wrap-up field |
| Procedures | *Optional.* A link (starting with `https://`) to the account's procedures |
| Notes | *Optional.* Shown on the contract card |

Columns are matched by header name, so their order doesn't matter. Edit the sheet, then tap **Refresh** on the Contracts tab.

To point the app at a different sheet or tab, edit `config.js`. The app doesn't show the sheet link to users, but anyone who opens the site's source can still find it in `config.js`, so keep only the columns the app needs in the shared sheet.

## Hosting with GitHub Pages

1. In this repo, go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
3. After a minute the app is live at `https://safariblaze-ops.github.io/Inventory-Calculator/`.

## Installing on a phone

Open the link, then:
- **Android (Chrome):** menu → **Add to Home screen** / **Install app**.
- **iPhone (Safari):** Share → **Add to Home Screen**.

The app keeps working offline with the last contract list it loaded. Calculator inputs are saved on each phone.

## Files

- `index.html`: the whole app
- `config.js`: Google Sheet link and tab name
- `manifest.webmanifest`, `sw.js`, `icons/`: install-to-home-screen and offline support

After changing app files, bump `CACHE` in `sw.js` (for example `v1` → `v2`) so phones pick up the new version.
