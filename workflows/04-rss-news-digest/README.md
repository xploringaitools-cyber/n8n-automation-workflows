# 04 · RSS News Digest – Daily Top 3 Headlines

**Every morning, read several tech news feeds, pick the 3 newest headlines you haven't been sent before and email them as a clean digest. If nothing is new or a feed is down, you get a short alert instead.**

## What it does

```
Schedule (8 AM)  or  Test Manually
 ├─ RSS: TechCrunch
 ├─ RSS: BBC Technology
 └─ RSS: The Verge
        ↓ merge
Read "sent log" sheet → drop already-sent links + duplicates → newest first → top 3
        ↓
Any headlines?
 ├─ Yes → 📰 email digest → log the 3 links to the sheet
 └─ No  → ⚠️ alert email (nothing new, or which feeds failed)
```

## What you need
- **Google Sheets** and **Gmail** credentials (see the main README)
- No API keys: RSS feeds are free

## Setup

1. **Import** `workflow.json`.
2. **Create the sheet**: a Google Sheet, first tab named **Sheet1**, with these headers in row 1:
   ```
   date_sent | title | link | source | published_at
   ```
   Select it in **Get Sent Log** and **Log to Google Sheet**.
3. **Email**: replace `your-email@example.com` in **Send Headlines Email** and **Send Alert Email**.
4. **Timezone**: workflow **Settings → Timezone**.
5. **Test** with **Test Manually**. Run it twice: the second run should send different headlines or the "no new headlines" alert, which shows the duplicate check works.
6. **Publish.**

## Customise
- **Different feeds:** change the URL in any RSS node, then update the `FEEDS` list (name + a piece of the domain) at the top of **Clean, Dedupe & Sort** so sources are labelled correctly.
- **More or fewer headlines:** change *Max Items* in **Limit Top 3**.
- **Telegram:** **Format Message** already builds a `telegramText` field (HTML formatted). Add a Telegram node after **Any Headlines?** and use `{{ $json.telegramText }}` with *Parse Mode: HTML*.
