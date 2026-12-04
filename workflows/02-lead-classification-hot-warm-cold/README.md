# 02 · Lead Classification (Hot / Warm / Cold)

**Send in leads from any form or app. The workflow cleans them, labels each one Hot, Warm or Cold using your budget rules plus AI, gives a 1–10 score, logs everything to Google Sheets with a live dashboard and emails you every Hot lead.**

## What it does

```
Webhook POST /lead-intake   (or "Test with Sample Leads" – 8 edge-case leads)
        ↓
Classification Rules  ← edit thresholds, urgent keywords, alert email here
        ↓
Normalize & Validate  (parses "₹45k", "2 lakh", "75,000"; checks email/phone)
        ↓
Has name + valid email?
 ├─ No  → Cold (invalid data)
 └─ Yes → AI reads the notes (intent + urgency) → Switch:
            🔥 Hot:  budget > 50,000  OR urgent keyword  OR AI high intent + high urgency
            🌤 Warm: budget 10,000–50,000
            🧊 Cold: budget < 10,000 or missing/invalid
        ↓
Score 1–10 (budget 4 · keywords 2 · AI intent 2 · data quality 2)
 ├─ Save to "Leads" tab → rebuild "Dashboard" tab (count, share %, avg score per category)
 └─ Hot? → Gmail alert
```

## What you need
- **Google Sheets**, **Gmail** and **OpenAI** credentials (see the main README)
- OpenAI usage is small: one short call per valid lead (model `gpt-5-mini`; change it in **OpenAI Chat Model**)

## Setup

1. **Import** `workflow.json`.
2. **Create the sheet**: one Google Sheet with two tabs named exactly **Leads** and **Dashboard**. Headers are written automatically.
3. Select that sheet in all four Google Sheets nodes: **Save Lead to Google Sheet**, **Read All Saved Leads**, **Clear Dashboard Tab**, **Write Dashboard Summary**.
4. Open **Classification Rules (Edit Here)** and set:
   - `rule_hotBudget` / `rule_warmBudget`: your thresholds
   - `rule_hotKeywords`: comma-separated words that make a lead Hot
   - `rule_alertEmail`: where Hot lead alerts go
5. Connect your **OpenAI** credential in **OpenAI Chat Model** and **Gmail** in **Email Hot Lead Alert**.
6. **Test:** click **Execute workflow** from **Test with Sample Leads**. You should see 8 rows in *Leads*, a summary in *Dashboard* and Hot-lead emails.
7. **Publish.** Your production URL is shown in the **Receive Lead (Webhook)** node.

## Sending leads

Accepts one lead, an array, or `{ "leads": [...] }`:

```bash
curl -X POST https://YOUR-N8N-DOMAIN/webhook/lead-intake \
  -H "Content-Type: application/json" \
  -d '{"name":"Asha Rao","email":"asha@example.com","phone":"+91 98000 00000","budget":"60k","notes":"Need this live ASAP"}'
```

Point Typeform, Tally, Google Forms (via Apps Script), Webflow or your CRM at this URL.

## Good to know
- If the AI call fails, the lead is still classified by budget and keywords (AI fields show `unknown`).
- The webhook is open to anyone with the URL. For production, add *Header Auth* in the Webhook node's **Authentication** setting.
