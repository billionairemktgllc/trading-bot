[README.md](https://github.com/user-attachments/files/26422956/README.md)
# AI Trading Bot (Alpaca + Tradier + OpenAI)

This project gives you:
- Alpaca for stock data and stock order execution
- Tradier for options chain lookup and options order execution
- OpenAI for structured trade filtering and ranking
- A mobile-friendly FastAPI dashboard you can open from your phone
- A cron-friendly worker for automatic scans during market hours

## Safety defaults
- `PAPER_TRADING=true`
- `AUTO_TRADING=false`

That means the bot starts in review mode. It will generate AI trade ideas, but it will not send live orders until you explicitly switch the settings.

## Strategy in plain English
1. Pull minute bars for a liquid watchlist.
2. Score each symbol using momentum, intraday move, volume ratio, RSI, and trend alignment.
3. Send the best candidates to OpenAI with a strict JSON schema.
4. Let the model either skip the trade or approve an equity or option trade.
5. Enforce your limits:
   - $200 per trade
   - 3 trades per day
   - 2 open positions max
   - minimum AI confidence threshold
6. If auto trading is enabled, route the order:
   - Equities -> Alpaca
   - Options -> Tradier

## 1) Create your API keys
### Alpaca
Create API keys in your Alpaca dashboard.

### Tradier
Create a sandbox or production token in Tradier, and get your account id from the profile endpoint.

### OpenAI
Create an API key and keep it server-side only.

## 2) Configure environment variables
Copy `.env.example` to `.env` and fill in your real values.

## 3) Local run
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --host 0.0.0.0 --port 8080
```

Dashboard:
```text
http://localhost:8080
```

Manual run:
```bash
python -m app.worker
```

## 4) Phone control
Deploy the repo to Railway as a web service. After Railway gives you a public domain, open that URL in Safari or Chrome on your phone.

Protected routes require the `X-Bot-Token` header:
- `POST /toggle`
- `POST /run-now`

You can call them from:
- the Shortcuts app on iPhone
- Postman mobile
- any REST client

### iPhone Shortcut example
1. Open **Shortcuts**.
2. Add **Get Contents of URL**.
3. URL = `https://YOUR-APP.up.railway.app/run-now`
4. Method = `POST`
5. Headers = `X-Bot-Token: YOUR_BOT_ADMIN_TOKEN`
6. Save it as **Run Trading Bot**.

Add a second shortcut for `POST /toggle` with the same header.

## 5) Railway deployment
### Web service
Create a Railway project from this repo.
Set environment variables from your `.env`.
Use the default Docker deploy from the included `Dockerfile`.

### Cron service
Create a second service from the same repo, using this start command:
```bash
python -m app.worker
```

Then set a cron schedule in Railway, for example:
```text
*/5 13-20 * * 1-5
```
That checks every 5 minutes during regular US market hours in UTC.

## 6) Going from paper to live
Only after you are comfortable with logs and fills:
- set `PAPER_TRADING=false`
- set `AUTO_TRADING=true`
- confirm your Alpaca live keys and Tradier production token

## Endpoints
- `GET /` -> mobile dashboard
- `GET /health` -> health check
- `GET /api/status` -> JSON status
- `POST /toggle` -> enable/disable execution
- `POST /run-now` -> run a scan immediately

## Important notes
- This bot does not guarantee profits.
- Options can move fast and gap through stops.
- Tradier and Alpaca can reject orders based on account permissions, buying power, or symbol restrictions.
- Review all broker permissions before switching to live trading.
