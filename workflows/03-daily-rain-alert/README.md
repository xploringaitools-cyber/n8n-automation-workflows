# 03 · Daily Rain Alert

**Every morning, check the next 24 hours of weather for your cities and get an email only when rain, drizzle or thunderstorms are expected, with timing, temperature, humidity, wind and UV. Every check is logged to Google Sheets.**

## What it does

```
Schedule (7 AM) → City List (Pune, Mumbai, Bengaluru – edit freely)
        ↓  one run per city
OpenWeatherMap 24 h forecast
 ├─ OK    → UV index (Open-Meteo, free) → parse → Rain expected?
 │            ├─ Yes → ☔ email with rain windows + conditions
 │            └─ No  → nothing (no spam on dry days)
 │          + log row to Google Sheet
 └─ Error → ⚠️ error email + log row (other cities still run)
```

## What you need
- **Google Sheets** and **Gmail** credentials (see the main README)
- A free **OpenWeatherMap** API key: sign up at [openweathermap.org](https://home.openweathermap.org/users/sign_up) → *API keys*. New keys can take up to 2 hours to activate.
- Open-Meteo needs no key

## Setup

1. **Import** `workflow.json`.
2. **OpenWeatherMap**: open **Get 24h Forecast (OpenWeatherMap)** → *Credential* → **Create new** (*OpenWeatherMap API*) → paste your key.
3. **Create the sheet**: a Google Sheet with these headers in row 1 of **Sheet1**:
   ```
   checked_at | city | status | will_rain | condition | rain_condition | temp_now_c | temp_min_c | temp_max_c | humidity_pct | wind_kmh | uv_index | rain_chance_pct | error
   ```
   Select it in **Log Weather Check**.
4. **Email**: replace `your-email@example.com` in **Send Rain Alert** and **Send API Error Alert**.
5. **Cities**: edit the list in **City List** using `City,CountryCode` (for example `'London,GB'`, `'Dubai,AE'`).
6. **Timezone**: workflow **Settings → Timezone**. Times inside the email are formatted for India (`Asia/Kolkata`); change that in the **Parse Weather Data** code if you're elsewhere.
7. **Test**, then **Publish**.

## Good to know
- "Rain" means any 3-hour forecast slot in the next 24 h mentions rain, drizzle, shower or thunderstorm.
- Uses the free OpenWeatherMap 5-day/3-hour forecast endpoint: 1 call per city per day.
