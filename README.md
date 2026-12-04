# n8n Automation Workflows

Ready-to-import [n8n](https://n8n.io) workflows for everyday automation: job hunting, lead qualification, weather alerts, news digests, contact forms and expense tracking. Each workflow comes as a single JSON file you can import in under a minute, plus a short guide to connect your own accounts.

No API keys, emails or spreadsheet IDs are included. You plug in your own.

## Workflows

| # | Workflow | What it does | Runs | You need |
|---|----------|--------------|------|----------|
| 01 | [Job Listing Tracker](workflows/01-job-listing-tracker) | Searches LinkedIn, Indeed, Naukri, Bayt and more for your roles and cities, removes duplicates, saves new jobs to Google Sheets and emails you a daily digest | Daily, 8 AM | Google Sheets, Gmail, free RapidAPI (JSearch) key |
| 02 | [Lead Classification (Hot / Warm / Cold)](workflows/02-lead-classification-hot-warm-cold) | Receives leads via webhook, validates them, uses rules + AI to label Hot / Warm / Cold with a 1–10 score, logs to Sheets with a dashboard and emails Hot leads | On every new lead | Google Sheets, Gmail, OpenAI |
| 03 | [Daily Rain Alert](workflows/03-daily-rain-alert) | Checks the next 24 h forecast for your cities and emails you only when rain is expected; logs every check | Daily, 7 AM | Google Sheets, Gmail, free OpenWeatherMap key |
| 04 | [RSS News Digest](workflows/04-rss-news-digest) | Pulls TechCrunch, BBC Tech and The Verge, picks the 3 newest headlines you haven't seen and emails them | Daily, 8 AM | Google Sheets, Gmail |
| 05 | [Contact Form to Google Sheet](workflows/05-contact-form-to-sheet) | Hosts a ready-made contact form (name, email, phone, subject, message) and saves every submission as a timestamped row in Google Sheets | On every submission | Google Sheets |
| 06 | [Expense Tracker from Receipts](workflows/06-expense-tracker-from-receipts) | Upload a receipt photo from your phone; AI reads it (OCR), extracts amount, date, shop, tax and category, and logs a row in Google Sheets, flagging anything it isn't sure about | On every upload | Google Sheets, OpenAI |

Each folder has a `workflow.json` (the file you import) and a `README.md` with setup steps specific to that workflow.

---

## How to use a workflow

### 1. Get the file
Open the workflow folder, click `workflow.json`, then click **Download raw file** (the download icon at the top right of the file view). Or clone the whole repo:

```bash
git clone https://github.com/xploringaitools-cyber/n8n-automation-workflows.git
```

### 2. Import it into n8n
Works on n8n Cloud and self-hosted n8n.

1. In n8n, click **Create workflow** (or **+** → **Workflow**).
2. Click the **⋯** menu at the top right → **Import from File…** and choose the `workflow.json` you downloaded.
   *Shortcut:* open the JSON file, copy everything, click on the empty canvas and press **Ctrl + V** (**Cmd + V** on Mac).
3. Click **Save**.

### 3. Connect your accounts (credentials)
Nodes that need an account show a ⚠️ warning after import. Open each one and choose **Create new credential** in the *Credential* dropdown:

| Service | How to connect |
|---------|----------------|
| **Google Sheets** | Credential type *Google Sheets OAuth2* → **Sign in with Google**. On self-hosted n8n you first need a Google Cloud OAuth client ([n8n guide](https://docs.n8n.io/integrations/builtin/credentials/google/)). |
| **Gmail** | Credential type *Gmail OAuth2* → **Sign in with Google**. |
| **OpenAI** | Paste your API key from [platform.openai.com](https://platform.openai.com/api-keys). |
| **API keys** (RapidAPI, OpenWeatherMap) | See the workflow's own README. Always store keys in a credential, never in node fields, so they stay encrypted and out of exports. |

Once a credential exists, n8n remembers it, so the next workflow that uses Gmail or Google Sheets only needs you to pick it from the dropdown.

### 4. Fill in your details
Every workflow has a yellow **Setup** sticky note on the canvas. The usual edits are:
- **Your email address**: replace `your-email@example.com` in the email nodes.
- **Your Google Sheet**: create the sheet described in the workflow README, then select it in each Google Sheets node (*Document → From list*).
- **Your timezone**: **⋯** menu → **Settings** → **Timezone** (for example `Asia/Kolkata`). Schedules use this, so a "7 AM" trigger fires at 7 AM *your* time.

### 5. Test it
Click **Execute workflow** (or **Test workflow** on older versions). Green ticks on every node mean it worked. Click any node to see the data it produced. If a node turns red, open it to read the error (see Troubleshooting below).

### 6. Switch it on
Click **Publish** at the top right (older n8n versions: flip the **Inactive → Active** toggle). Scheduled workflows now run on their own, and webhook workflows start listening on their production URL.

---

## Troubleshooting

| Problem | Likely cause / fix |
|---------|-------------------|
| `401 Unauthorized` | API key wrong, not yet active (new OpenWeatherMap keys take up to 2 hours) or not saved in the credential. |
| `403 Forbidden` on RapidAPI | You haven't subscribed to the API's free plan yet. |
| `404 Not Found` on an API | The provider changed its endpoint. Check their docs and update the node URL. |
| Google Sheets "Could not find sheet" | Pick the document again from the list and check the tab name matches the one in the workflow README. |
| Workflow runs at the wrong hour | Set the timezone in workflow **Settings**. |
| Works in test, not on schedule | The workflow isn't published/active. |

---

## Contributing / requests
Found a bug or want a new automation? Open an issue. Pull requests are welcome.

## About
Built by **Brand Vault**. Follow for more AI and automation breakdowns:
- Instagram: [@brand.vault9](https://instagram.com/brand.vault9)
- YouTube: [@BrandVaultOfficial](https://youtube.com/@BrandVaultOfficial)
