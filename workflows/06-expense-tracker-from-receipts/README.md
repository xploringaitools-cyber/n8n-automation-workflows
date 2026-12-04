# 06 · Expense Tracker from Receipts

**Snap a photo of any bill or receipt on your phone. The workflow reads it (OCR), pulls out the amount, date, shop and category, and logs it as a new row in Google Sheets. No typing.**

## What it does

```
Upload Receipt (n8n Form: photo + "Paid with" + note)
        ↓
Prepare Receipt        checks it's an image, applies your settings
        ↓
OCR Receipt            OpenAI vision transcribes every line of the receipt
        ↓
Is it a Receipt? ──no──→ "That doesn't look like a receipt" page (nothing saved)
        ↓ yes
Parse Amount & Category   AI extracts merchant, date, total, tax, currency,
                          category, payment method, items
        ↓
Validate & Clean       fixes number formats, forces a valid category,
                       flags rows that need a second look
        ↓
Save to Expenses Sheet → one new row
        ↓
"✅ Expense saved: INR 450 at Cafe X on 2026-12-03, filed under Food & Dining"
```

### Example row

| logged_at | receipt_date | month | merchant | category | amount | currency | tax | payment_method | items | note | needs_review | file_name |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 2026-12-04 13:10 | 2026-12-04 | 2026-12 | Third Wave Coffee | Food & Dining | 486 | INR | 23.14 | UPI | 2 cappuccino, 1 croissant | client meeting | no | IMG_2041.jpg |

## What you need
- An **OpenAI** API key (see the main README). Each receipt costs a fraction of a rupee with `gpt-5-mini`.
- A **Google Sheets** credential.

## Setup

1. **Import** `workflow.json`.
2. **Create the sheet**: a Google Sheet named **Expenses** with these headers in row 1 of **Sheet1**:
   ```
   logged_at | receipt_date | month | merchant | category | amount | currency | tax | payment_method | items | note | needs_review | file_name
   ```
3. **Connect OpenAI**: open **OCR Receipt** and **OpenAI Chat Model** and pick your OpenAI credential in both.
4. **Connect the sheet**: open **Save to Expenses Sheet** → pick your Google Sheets credential → *Document → From list* → choose **Expenses**.
5. **Set your timezone**: **⋯** → **Settings** → **Timezone** (e.g. `Asia/Kolkata`) so `logged_at` shows your local time.
6. **Test**: click **Execute workflow**. A test form opens. Upload a receipt photo and check the new row.
7. **Publish**, then copy the **Production URL** from **Upload Receipt** (ends in `/form/receipt`). Save it to your phone's home screen: tap it, take the photo, done.

## Customise

**Categories and default currency:** open **Prepare Receipt** and edit the `SETTINGS` block at the top:
```js
const SETTINGS = {
  defaultCurrency: 'INR',
  categories: ['Food & Dining', 'Groceries', 'Transport', 'Fuel', 'Shopping',
               'Bills & Utilities', 'Health', 'Entertainment', 'Travel',
               'Education', 'Office & Business', 'Other'],
  maxFileMB: 20,
};
```
The AI is told to choose only from this list, and anything else it returns is saved as `Other`.

**Payment options:** edit the *Paid With* dropdown in **Upload Receipt**. If the user picks one it is used; otherwise the method printed on the receipt is used.

**Model:** both OpenAI nodes use `gpt-5-mini`. Any vision-capable model works for **OCR Receipt** (e.g. `gpt-4.1-mini`, `gpt-4o`).

## The `needs_review` column
Instead of silently guessing, the workflow saves the row and tells you what to check:
- `amount not found`: amount saved as 0
- `date not found, used upload date`: no readable date (or a future date) on the receipt
- `merchant not found`

Filter the sheet on `needs_review ≠ no` once a week to tidy up. The confirmation page also shows the warning right after upload.

## Monthly totals
The `month` column (`2026-12`) makes summaries easy. In a second tab:
```
=QUERY(Sheet1!A:M, "select C, E, sum(F) where C is not null group by C, E label sum(F) 'Total'", 1)
```
Or insert a **Pivot table** with *Rows: month, category* and *Values: SUM of amount*.

## Good to know
- **Photos only**: JPG, PNG or WEBP, up to 20 MB. For a PDF invoice, take a screenshot. iPhone photos are converted to JPEG automatically when uploaded through the browser.
- **Better photos, better results**: flat, well-lit, whole receipt in frame. Faded thermal receipts still work but are more likely to be flagged for review.
- **Indian dates**: the parser reads `05/03/2026` as 5 March (DD/MM/YYYY).
- **Privacy**: the photo is sent to OpenAI for reading and is not stored by this workflow. To keep a copy, add a **Google Drive → Upload file** node after **Prepare Receipt** (binary field `receipt`) and save its link in an extra column.
- Want to log receipts from **Telegram or WhatsApp** instead of a form? Swap **Upload Receipt** for a Telegram Trigger + *Get File* node and keep the rest; just make sure the photo ends up in a binary field before **Prepare Receipt**.
