# PYSS Fund – Pending Dues app

A phone-installable web app (PWA) showing each member's pending dues. The
base figures are the list as on 25 Oct 2026. Payments made after that are read
from the treasurer's Google Sheet, so recording a payment means adding a row to
the sheet.

## One-time setup

### 1. Create the Google Sheet

1. Go to <https://sheets.new> and name the sheet **PYSS Payments**.
2. **File → Import → Upload** `sheet-template/Payments.csv` and choose
   **Replace current sheet**. Rename the tab at the bottom to exactly
   **Payments**.
3. Optional, as a lookup list: **File → Import** `sheet-template/Members.csv`
   with **Insert new sheet(s)**. It lists every member's S/N.
4. Click **Share**. Under *General access*, choose **Anyone with the link** →
   **Viewer**. (People can view, but only you and those you add as editors can
   change it.)
5. Copy the sheet ID from the address bar. It is the long part between
   `/d/` and `/edit`:
   `https://docs.google.com/spreadsheets/d/`**`1AbC…xyz`**`/edit`

### 2. Connect the app to the sheet

In `index.html`, find this line near the top of the script and paste the ID
between the quotes:

```js
const SHEET_ID='__SHEET_ID__';
```

### 3. Turn on GitHub Pages

Repo **Settings → Pages → Build and deployment**: Source **Deploy from a
branch**, Branch **main**, folder **/ (root)**, then **Save**. After a minute
the app is at <https://jijesh817.github.io/PYSS-Dues/>.

## Recording a payment

Add one row to the **Payments** tab:

| Date       | S/N | Name          | Amount | Note    |
|------------|-----|---------------|--------|---------|
| 2026-11-07 | 88  | MANEESH BALAN | 2000   | Yr 2026 |

- **S/N** is what the app uses to find the member (see the Members tab). Name
  is only for your reference. ID 107 is shared by two members, which is why
  S/N is used.
- **Amount** is a whole number. **Note** is optional.
- To correct a mistake, edit or delete the row.

The app picks up changes when it is opened, brought back to the screen, or
when **Refresh** is tapped. Google can take a minute or two to serve a change.
If a row's S/N or amount is not recognised, the app names that sheet row so it
can be fixed.

## Changing a member's block

The app also reads the **Members** tab of the same sheet (import
`sheet-template/Members.csv` to start it). It needs an **S/N** column and a
**Block** column; other columns are ignored. Type the new block in that
member's row and the app shows it on the next refresh. A blank Block cell
keeps the block from the 25 Oct list. If there is no Members tab, the app
uses the 25 Oct blocks.

## Adding a new member

Add a row to the **Members** tab with the next **S/N** (the app's list has
1–109) and a **Name**; also fill **Member ID**, **Block** and **Country**.
The app adds anyone whose S/N it doesn't already have, on the next refresh,
in both this app and PYSS-Draw. Their dues follow the usual rule (2,400 for each
of their first two years, then 2,000 a year) from the year in a **Dues from**
column, else a **Joined** column, else the current year. A number in the **Due as on 25 Oct**
column is used instead when filled in. Payments for the new S/N on the
Payments tab are then recognised.

## Link to one member's dues

Adding `#m=` and the S/N to the app link (e.g. `…/PYSS-Dues/#m=34`) shows only
that member's card (no list, totals or other members). Opening the plain
link shows the full app as usual. The
PYSS-Draw WhatsApp reminder uses this as `{duelink}`.

## Admin-only: categories and WhatsApp follow-up

Member categories (e.g. `Admin`, `Former admin 2024–2026`) and WhatsApp
numbers are **admin-only**. They are kept in the **private** "PYSS
Contacts" sheet (Role and WhatsApp columns) used by the PYSS-Draw sheet
script, and are sent to the app only after an owner/admin PIN. Don't put
them in the public PYSS sheet.

Tap **Admin sign in** to see category tags, the **Category** tab (with Copy
list for follow-up) and a **WhatsApp follow-up** button on members with
dues. The follow-up message can be edited from the signed-in bar
(`{name}`, `{due}`, `{link}` are filled in). **Sign out** hides it all.

## Viewer PINs

A PIN listed in `VIEWER_PINS` (see the PYSS-Draw README) can see the
admin-only parts here (categories, WhatsApp follow-up) but gets no
**+ Record payment** button; the script also refuses payments from it.

## Recording payments from the app (owner and admins)

Switched **off** by default. To turn it on, set `RECORD_PAYMENTS` to `true`
near the top of the script in `index.html`. It uses the PYSS sheet script
from the Draw app (`APPS_SCRIPT_URL`), which must have the latest
`Code.gs` deployed with `OWNER_PIN` / `ADMIN_PINS` set (see the PYSS-Draw
README).

When on, each member's details get **+ Record payment** (amount, date,
note). The PIN is checked by the script; the row goes to the Payments tab
with the admin's name in a **By** column. Members only view.

## Installing on a phone

- **Android (Chrome):** open the link and tap **Install app** on the page, or
  **⋮ → Install app / Add to Home screen**.
- **iPhone (Safari):** open the link, tap **Share → Add to Home Screen**.

The app works offline with the payments it last loaded.

## Files

- `index.html` – the app, including the 25 Oct base figures
- `manifest.webmanifest`, `sw.js`, `icons/` – what makes it installable and
  work offline
- `sheet-template/` – CSV files to start the Google Sheet
