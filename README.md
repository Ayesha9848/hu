# InfoHub — Next.js (Full-Stack)

Single-page style app with three utilities:

- Weather Information
- Currency Conversion (INR → USD/EUR)
- Motivational Quote Generator

## Run locally

```bash
npm install
cp .env.example .env    # optional: add API keys
npm run dev
```

Visit http://localhost:3000

## Deploy (Vercel)

1. Push this folder to a new GitHub repo.
2. On Vercel: **Add New → Project** → import the repo.
3. Add environment variables from `.env.example` (optional; app works in mock mode without keys).
4. Deploy.

## API Keys (Optional)

- `OPENWEATHER_API_KEY`: https://openweathermap.org/api
- `EXCHANGE_API_KEY`: https://www.exchangerate-api.com/ (or any free INR→USD/EUR provider)

> If keys are missing, endpoints transparently fall back to **mock** responses so the app still demos end‑to‑end.

## Demo Script (2–3 min)

1. Show tabs switching without page reload.
2. Enter a city (e.g., Hyderabad) → Weather loads + error case (nonsense city) shows neat message.
3. Enter amount in INR → convert to USD/EUR (with or without live rates).
4. Tap **New Quote** a few times.
5. Call out loading spinners and graceful errors.
6. Mention folder structure and simple APIs in `/app/api/*`.
