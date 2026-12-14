# Jira to Google Sheets status sync

A small Google Apps Script that keeps a status column in a Google Sheet in step with Jira. It's for teams that plan their work in a sheet but track it in Jira, and are tired of updating both.

Every 5 minutes it reads the Jira card links in your sheet, looks up each card's status and flag, and updates one column. It changes nothing else in the planning tab.

| In Jira | In the sheet |
|---|---|
| Flagged (and not Done or Cancelled) | Flagged |
| Planning, Ready, In Progress, Internal Review, Acceptance, Done | The same value |
| Cancelled | Removed |

Statuses that aren't in the table are skipped, and cells already marked **Removed** are left alone.

## What your sheet needs

The script expects this layout. Change the values in `CONFIG` at the top of `Code.gs` if yours is different.

| Setting | Default | Meaning |
|---|---|---|
| `FIRST_ROW` | 3 | First row with a card |
| `CARD_COL` | 7 (column G) | Jira card links |
| `STATUS_COL` | 9 (column I) | The status to update |
| `RED_LINE_TEXT` | `PLEASE DO NOT EDIT ABOVE THIS LINE` | A marker row. The script ignores it and everything below it |
| `FLAG_FIELD` | `customfield_10138` | Jira's "Flagged" field. **The number is different on every Jira site**, so look yours up |

If your Jira uses other status names, edit `STATUS_MAP` too.

## Set up

1. Create a [Jira API token](https://id.atlassian.com/manage-profile/security/api-tokens).
2. At [script.google.com](https://script.google.com), signed in with the Google account that can open the sheet, create a project and paste in `Code.gs`.
3. In Project Settings → Script Properties, add:

   | Property | Value |
   |---|---|
   | `SPREADSHEET_ID` | The long ID in your sheet's address |
   | `SHEET_NAME` | The name of your tab |
   | `JIRA_BASE` | `https://your-site.atlassian.net` |
   | `JIRA_EMAIL` | Your Atlassian email |
   | `JIRA_TOKEN` | Your API token |

4. Run `setup()` once and approve the permissions. It syncs straight away, then every 5 minutes.

Run `stopSync()` to turn it off. Errors show under **Executions** in the script editor.

Keep your token in Script Properties. Never put it in the code or commit it.

## Optional: copy Jira screenshots to Drive

If the spreadsheet has a tab called **WLD Queue**, the script also works through it (WLD is short for "work log dossier"). For each `Pending` row it downloads a Jira attachment, saves it to a Drive folder, adds the Drive link to column F of a row in your work log sheet, and marks the row `Done` or `Error: ...`.

The columns are: Card, Jira attachment ID, File name, Screenshots folder ID, Work log spreadsheet ID, Work log tab, Work log row, Status, Drive link, Updated.

Don't need it? Leave that tab out and nothing happens. `processScreenshotQueue()` runs it on demand.

## Licence

[MIT](LICENSE). Made by [Timak](https://github.com/ti-mak).
