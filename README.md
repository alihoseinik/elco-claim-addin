# Customer Snapshot – Outlook add-in

An Outlook task pane that shows, next to a customer email, an AI-prepared snapshot of the case: proposed category, urgency, technician need, customer, equipment, contract status, invoiced confirmations, earlier emails and a reply draft.

The pane is only a front end. It calls HTTP-triggered Power Automate flows configured by the user. This repository contains no customer data, no company data, no flow URLs and no secrets.

## Files

| File | Purpose |
| --- | --- |
| `manifest.xml` | Outlook add-in manifest (button *Customer Snapshot*) |
| `taskpane.html` | Small loader that always opens the newest `app.html` (avoids stale caches) |
| `app.html` | The pane: UI in English, German, French and Italian, polling, rendering, feedback |
| `commands.html` | Ribbon command host required by Outlook |
| `assets/` | Icons |

## Setup

1. Install the manifest: Outlook on the web → https://aka.ms/olksideload → **My add-ins** → **Add a custom add-in** → **Add from File…** → `manifest.xml`.
2. Open an email, click **Customer Snapshot**, open **Settings** and fill in:
   - Lookup flow URL and Feedback flow URL
   - the mailbox(es) where the pane may run (anywhere else it stays idle)
   - the category list, one per line, starting with the two-digit code the flow returns
3. Alternatively paste a setup text (JSON) under **Settings → Paste setup text**:

```json
{
  "flowUrl": "https://…/invoke?…",
  "feedbackUrl": "https://…/invoke?…",
  "mailboxes": ["team@example.com"],
  "categories": ["01 Example category", "02 Another category"]
}
```

Settings are stored per user in Outlook roaming settings, never in this repository.

## Updating the pane

Edit `app.html`, set `PANE_VERSION`, push to `main`. GitHub Pages publishes within a minute or two; the loader makes Outlook pick up the new version on the next open. The version is shown under **Diagnostics**.
