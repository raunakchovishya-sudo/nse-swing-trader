# NSE Swing Trader — Phone-first starter build

This is a standalone, installable Progressive Web App (PWA) starter for Android phones.

## Included in this build
- Mobile-first dark trading dashboard
- Scanner with Qualified / Wait / Avoid categories
- Breakout and pullback rule engine
- Stock detail screen with entry, stop, target, score and explanation
- Watchlist saved on the device
- Position sizing / risk calculator
- CSV import for daily OHLCV data
- Offline cache after first visit (when hosted over HTTPS)

## Important limitations
1. The initial stock list and candle series are synthetic demo data. The app clearly labels them as DEMO. They are not market prices and must not be traded.
2. FYERS is not connected yet. Live market data requires the user's own API application and a secure backend. Do not put API secrets, access tokens, or broker passwords in this front-end app.
3. This first build is a PWA, not a signed APK. Android Chrome can install it as an app after it is hosted over HTTPS. A native APK wrapper and signing are a separate build step.
4. Imported CSV data is processed locally in the browser and stored only in memory for this session. The watchlist is stored locally on the device.

## CSV format
Required columns, case-insensitive:
`Symbol,Date,Open,High,Low,Close,Volume`

- Dates: YYYY-MM-DD
- One row per symbol per trading day
- Use at least 210 daily candles per symbol for EMA200 context
- Numeric OHLCV values; no currency symbols or thousands separators

## Install on Android
The PWA must be served from an HTTPS website for install/offline support. Upload this folder to a static HTTPS host you control (for example, a private GitHub Pages site or another static host). Open the HTTPS URL in Chrome on Android, then use Chrome menu → Install app / Add to Home screen.

## Next engineering milestones
1. Validate indicator calculations against a trusted charting platform.
2. Add full NSE cash-market instrument master and eligibility filters.
3. Add secure server-side FYERS OAuth/token handling, historical candles, quotes and data freshness checks.
4. Add corporate-action adjustments, liquidity filters, backtests with costs/slippage, and out-of-sample validation.
5. Wrap as a native Android APK, sign it, and test on the target device.
