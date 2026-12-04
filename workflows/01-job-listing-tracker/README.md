# 01 · Job Listing Tracker

**Every morning, find new job listings for your roles and cities across many job boards, skip anything you've already seen, save them to Google Sheets and get one email digest.**

## What it does

```
Schedule (8 AM)
 ├─ JSearch (Google for Jobs: LinkedIn, Indeed, Naukri, Bayt, Glassdoor…) — one search per role + city
 └─ Remotive (remote jobs) — filtered to automation / BA titles
        ↓
Merge → remove same-day duplicates (same title + company on several boards)
      → skip jobs found on earlier days
        ↓
 ├─ Append new jobs to Google Sheet
 └─ Email one HTML table of new jobs (no new jobs = no email)
```

**Sheet columns (created automatically):** Date Found · Job Title · Company · Location · Source · Posted · Apply Link · Search · Job Key

## What you need
- **Google Sheets** and **Gmail** credentials (see the main README)
- A free **RapidAPI** account subscribed to the **JSearch** API (free plan; check RapidAPI for the current monthly limit)
- Remotive needs no key

## Setup

1. **Import** `workflow.json` (see the main README).
2. **Get your JSearch key**
   1. Sign in at [rapidapi.com](https://rapidapi.com), search **JSearch**, open **Pricing** and subscribe to the free **Basic** plan.
   2. Open the **Playground** tab and copy the value of `X-RapidAPI-Key` from the code sample on the right.
3. **Add the key in n8n**: open **Search Job Boards (JSearch)** → *Credential* → **Create new credential** (*Header Auth*):
   - **Name:** `X-RapidAPI-Key`
   - **Value:** your key
4. **Create the sheet**: a blank Google Sheet with a tab named **Jobs**. Select it in **Add New Jobs to Sheet**. Headers are written on the first run.
5. **Email**: replace `your-email@example.com` in **Email Daily Job Digest**.
6. **Your searches**: open **Job Searches** and edit the list. Each entry has a `query` and a two-letter `country` code:
   ```js
   { "query": "data analyst jobs in Bengaluru, India", "country": "in" },
   { "query": "marketing manager jobs in Dubai, UAE", "country": "ae" }
   ```
7. **Timezone**: workflow **Settings → Timezone**.
8. **Test**, then **Publish**.

## Customise
- **Time window:** `date_posted` in the JSearch node (`today`, `3days`, `week`, `month`).
- **Remote job filter:** edit the keyword pattern in **Keep Relevant Remote Jobs**.
- **Remote search term:** change `search=n8n` in **Search Remotive**.
- **API usage:** each search entry = 1 JSearch call per day. 5 searches ≈ 150 calls/month. Keep within your plan.

## Good to know
- "Already seen" jobs are remembered by n8n's Remove Duplicates node (title + company). The same job reposted with a different title will show up again.
- JSearch occasionally renames endpoints. If you get a `404`, check the current endpoint on RapidAPI and update the node URL.
