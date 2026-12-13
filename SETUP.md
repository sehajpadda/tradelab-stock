# TradeLab — Firebase & Finnhub Setup

TradeLab is a static paper-trading site (GitHub Pages, repo `sehajpadda/tradelab-stock`,
custom domain `tradelab-stock.duckdns.org`). It uses Firebase Authentication +
Realtime Database and the Finnhub API from the browser. There is no custom backend.

**Do not merge to `main` until steps 1–4 below are done.** Until the Firebase web
config is pasted in, the auth screen shows a setup notice and login/registration are
disabled (market browsing still works). Authentication must never be claimed to work
with placeholder config.

Firebase project: `tradelab-88611`
Realtime Database: `https://tradelab-88611-default-rtdb.firebaseio.com`

---

## 1. Enable Email/Password sign-in

1. Open the [Firebase Console](https://console.firebase.google.com/) and select project **tradelab-88611**.
2. Go to **Build → Authentication → Sign-in method**.
3. Enable the **Email/Password** provider (the first toggle; email-link sign-in is not needed).
4. Save.

Registration sends a real Firebase email-verification link. Unverified users are
blocked from the app until they click it. There is no six-digit code — a static site
cannot securely email its own codes.

## 2. Add authorized domains

In **Authentication → Settings → Authorized domains**, make sure these are listed
(add any that are missing):

- `tradelab-stock.duckdns.org`
- `sehajpadda.github.io`
- `localhost` (for local testing)

Without this, verification/password-reset links and sign-in from the live domain fail.

## 3. Paste the Firebase web config into `index.html`

1. In the Firebase Console go to **Project Settings (gear icon) → General**.
2. Under **Your apps**, select the Web app (or click **Add app → Web** and register one, e.g. "TradeLab Web"). You do **not** need Firebase Hosting for this — the site stays on GitHub Pages.
3. Copy the `firebaseConfig` values shown.
4. In `index.html`, find `FIREBASE_CONFIG` near the top of the module script and replace:
   - `PASTE_FIREBASE_API_KEY` with the config's `apiKey`
   - `PASTE_FIREBASE_APP_ID` with the config's `appId`
   - Confirm `authDomain` is `tradelab-88611.firebaseapp.com`, `projectId` is `tradelab-88611`, and `databaseURL` is `https://tradelab-88611-default-rtdb.firebaseio.com`.

The Firebase web `apiKey`/`appId` are public frontend identifiers, not admin
credentials — they are meant to ship in browser code, and access is controlled by
Authentication plus the database rules below.

**Never** put any of these in the repo or the page: Firebase service-account JSON,
Admin SDK private keys, or other backend-only credentials.

## 4. Publish the Realtime Database rules

The rules in `database.rules.json` (next to this file) enforce:

- `accounts/{uid}` — readable/writable only by that same user, and only with a verified email.
- `leaderboard` — readable by verified users; each user can write only their own `leaderboard/{uid}` row (username, equity, P&L — no email).
- Everything else is denied by default, with basic type/range validation.

Publish them one of two ways:

**Console:** Firebase Console → **Build → Realtime Database → Rules** tab → paste the
entire contents of `database.rules.json` → **Publish**.

**Firebase CLI:** from a folder containing `database.rules.json` and a `firebase.json`
pointing at it (`"database": { "rules": "database.rules.json" }`), run:

```bash
firebase deploy --only database --project tradelab-88611
```

Do not leave the database in open "test mode" rules — that would let anyone read or
overwrite every account.

## 5. Finnhub API key

`index.html` has a `FINNHUB_API_KEY` constant next to `FIREBASE_CONFIG`, already set
to the site's existing Finnhub key (the same one the previous version shipped).

Any key in a static frontend is visible to anyone who views page source. That is
unavoidable without a backend proxy, so:

- Watch the Finnhub dashboard for abuse/quota spikes.
- Rotate the key if it is abused, and update the constant.
- The app throttles quote polling (~30s, watchlist/selected/holdings only, with
  429 backoff) and caches the symbol directories for 24h to respect rate limits.

### TSX data limitation (important)

Finnhub's standard quote endpoint covers US real-time quotes. Real-time Canadian
(TSX) data generally requires a higher/Enterprise plan. The app therefore:

- Labels US quotes **LIVE** only after a fresh quote actually succeeds.
- Labels any TSX quote **DELAYED / UNVERIFIED**.
- Shows **UNAVAILABLE** and blocks trading when Finnhub returns no valid TSX quote.

It never invents fallback prices. If TSX trading matters, check the Finnhub plan's
international-data entitlement or add a Canadian data provider.

## 6. Currency handling

Accounts are denominated in **USD** ($100,000 starting virtual cash). TSX prices are
in CAD and are converted with the Frankfurter USD→CAD rate
(`https://api.frankfurter.app/latest?from=USD&to=CAD`, cached 12h, rate + date shown
in the Markets header). If the FX rate cannot be loaded, TSX trades are paused
instead of mixing CAD and USD.

## 7. Leaderboard trust limitation

Standings are computed in each player's browser and written to `leaderboard/{uid}`.
Rules stop users from editing *other* people's rows, but cannot prove a player's own
claimed equity is honest. Treat the leaderboard as an educational, unverified
competition. A cheat-proof leaderboard would need server-side validation (e.g. a
Cloud Function) — out of scope for the static site.

## 8. Deployment checklist (GitHub)

1. Work on a development branch; do not commit straight to `main`.
2. Replace `index.html` with the new build; add `database.rules.json` and this `SETUP.md` if desired.
3. **Keep the existing `CNAME` file untouched** (custom domain `tradelab-stock.duckdns.org`).
4. Fill in the Firebase config (step 3). The Finnhub key is already in place (step 5).
5. Publish database rules (step 4) and finish Console steps 1–2.
6. Open a pull request, review, run the test checklist below on the branch/preview, then merge.

## 9. Manual test checklist

- [ ] Register with username + email + password → verification email arrives; app shows the verify screen and blocks trading.
- [ ] Click the verification link → "I've verified — refresh" enters the app with $100,000 cash.
- [ ] Log out / log back in; refresh the page → session restores.
- [ ] Wrong password, duplicate email, weak password, and invalid email each show a friendly error.
- [ ] Forgot password sends a reset email and the reset works.
- [ ] Markets: watchlist loads; search finds US and TSX symbols by ticker and company name; market filter works; "showing X of Y" + Load more work.
- [ ] US quote shows LIVE after loading; TSX quote is labeled delayed/unverified or unavailable (never a made-up price); trading is blocked with no valid quote.
- [ ] Buy shares → cash, holdings, avg cost, trade history update; reload → account restored from Firebase; second device/browser sees the same account.
- [ ] Sell shares → realized P&L updates; selling more than owned is rejected.
- [ ] Limits enforced: 0 shares, >100,000 shares, order costing more than cash, 26th open position.
- [ ] Portfolio equity = cash + holdings value; unrealized/realized P&L look right; TSX position shows USD conversion (or a clear FX warning if the rate is down).
- [ ] Leaderboard shows your username/equity (no email) and updates after a trade.
- [ ] Mobile layout: bottom navigation works; tables scroll horizontally.
- [ ] In the Firebase Console, confirm data lands under `accounts/{uid}` and `leaderboard/{uid}` only, and that rules are the published ones (not test mode).
