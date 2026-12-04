# 05 · Contact Form to Google Sheet

**A hosted contact form (no website or form builder needed) that saves every submission as a new row in Google Sheets, with a timestamp.**

## What it does

```
Contact Form (n8n Form Trigger)
  Name* · Email* · Phone · Subject* (dropdown) · Message*
        ↓  on submit
Append to Google Sheet  →  one new row per submission
        ↓
Visitor sees a "Thanks, we'll reply soon" message
```

n8n hosts the form for you and gives it a public link, so you can share it in your Instagram bio, a Linktree, an email signature or embed it on a website. Name and email are trimmed, and email is lower-cased before saving.

## What you need
- A **Google Sheets** credential (see the main README)
- Nothing else: no API keys, no external form tool

## Setup

1. **Import** `workflow.json`.
2. **Create the sheet**: a Google Sheet named **Contact Form Submissions** with these headers in row 1 of **Sheet1**:
   ```
   submitted_at | name | email | phone | subject | message
   ```
3. **Connect it**: open **Append to Google Sheet** → pick your Google Sheets credential → *Document → From list* → choose the sheet.
4. **Customise the form** (optional): open **Contact Form** to change the title, description, dropdown options or the thank-you message.
5. **Test**: click **Execute workflow**. A test version of the form opens in a new tab. Submit it and check the new row in your sheet.
6. **Publish**, then copy the **Production URL** from the **Contact Form** node. It ends in `/form/contact`. That's the link you share.

## Adding or renaming fields
The sheet node reads each answer by its field label (`$json.Name`, `$json.Email`, …). If you add a field, for example *Company*:
1. Add it in **Contact Form** with the label `Company`.
2. Add a `company` header to your sheet.
3. In **Append to Google Sheet**, click the refresh icon on the column list and map `company` to `{{ $json.Company }}`.

## Good to know
- The test URL (`/form-test/...`) works only while you're clicking *Execute workflow*. Share the **production** URL.
- Required fields and email format are checked in the browser, so blank or malformed submissions never reach the sheet.
- Want an email alert for each new message? Add a **Gmail** node after **Append to Google Sheet**.
- To change the link, edit *Options → Path* in **Contact Form** (default `contact`). Paths must be unique across your n8n instance.
