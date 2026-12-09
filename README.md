# unavi-cmc-pricing

What would you really get if you sold your crypto? UNAVI Exit Reality Check prices the actual sale with the CoinMarketCap API.

[![ci](https://github.com/ONLINE48HRS/unavi-cmc-pricing/actions/workflows/ci.yml/badge.svg)](https://github.com/ONLINE48HRS/unavi-cmc-pricing/actions/workflows/ci.yml)

## Build with CMC: API Hackathon, Round 2

**UNAVI Exit Reality Check.** Your crypto gain on screen vs. what you would actually keep if you sold: exit proceeds for any wallet token, priced from CoinMarketCap pools and checked against the chain, on your own purchase lots.

| | |
|---|---|
| Track | Markets and Trading Tools |
| DoraHacks BUIDL | https://dorahacks.io/build/53898 |
| Demo video | https://youtu.be/IhPnraPc8Zw |
| X post | https://x.com/channesimpson/status/2130786150537425135 |
| Live demo (no sign-up) | https://unavi.ai/reality-check (open "Check any token", press an example, or paste any Ethereum or Solana token address) |
| What is new for this event | The liquidity reality check engine (`src/assess.ts`, `check.ts`, `dex.ts`, `evm.ts`, `jupiter.ts`, `lots.ts`, `overhang.ts`, `pool-model.ts`, `security.ts`, `solana.ts`) and its tests. The pricing module and UNAVI's private ledger predate the event. |
| CMC endpoints | Listed in [CoinMarketCap endpoints used](#coinmarketcap-endpoints-used) |
| Evidence of real calls | [`docs/evidence/`](docs/evidence/): a real request and its full response, with the SHA-256 hash. Every engine run writes the same record to `evidence/`; sample runs below give block numbers and credit counts. |
| API feedback | [What the API made possible, and where it got in the way](#what-the-api-made-possible-and-where-it-got-in-the-way) |

**What it looks like** (live, 9 Dec 2026; [unavi.ai/reality-check](https://unavi.ai/reality-check))

![Reality check on the sample family: keep $1,849.90 of a $2,972.24 gain; GUMMY open with its 10/25/50% sales](docs/screenshots/reality-check-holdings.png)

![Check any token: 10,000,000 TOOKER on Solana, a $1,340.34 loss growing to $1,374.09 after selling](docs/screenshots/check-any-token.png)

**Where to look**

| To check | Open |
|---|---|
| The engine for one token, end to end | [`src/check.ts`](src/check.ts) (`checkToken`, `checkListedCoin`) |
| Pool model (Uniswap v2 / SushiSwap) and its router check | [`src/pool-model.ts`](src/pool-model.ts), [`scripts/validate-v2.ts`](scripts/validate-v2.ts) |
| Solana and Uniswap v3 route quotes | [`src/jupiter.ts`](src/jupiter.ts), [`src/evm.ts`](src/evm.ts) |
| CoinMarketCap calls, credits and response hashes | [`src/client.ts`](src/client.ts), [`src/dex.ts`](src/dex.ts), [`docs/evidence/`](docs/evidence/) |
| Gain on screen vs after exit, on FIFO lots | [`src/lots.ts`](src/lots.ts), [`src/assess.ts`](src/assess.ts) |
| Holder overhang, security, liquidity risk | [`src/overhang.ts`](src/overhang.ts), [`src/security.ts`](src/security.ts), [`src/assess.ts`](src/assess.ts) |
| Tests (offline, invented fixtures; 33 pass) | [`test/`](test/) |
| Runnable demos | [`demo/`](demo/) |

**Judge quickstart**

```
npm install
npm run demo                                                     # keyless
npx tsx demo/check-token.ts ethereum 0x6982508145454Ce325dDbE47a25d4ec3d2311933 5000000000 12000   # 5bn PEPE, deep market
npx tsx demo/check-token.ts solana 9EYScpiysGnEimnQPzazr7Jn9GVfxFYzgTEj85hV9L6U 10000000 2000   # 10m TOOKER, as in the video
npx tsx scripts/validate-v2.ts                                   # formula vs. each protocol's router, one block
npm test && npm run typecheck
```

No key needed: the demos use CoinMarketCap's keyless public API and public Ethereum and Solana RPCs. Optional: `CMC_API_KEY`, `JUPITER_API_KEY`, `ETH_RPC_URL`, `SOLANA_RPC_URL`.

---

Prices the long tail of a crypto portfolio with the [CoinMarketCap API](https://coinmarketcap.com/api/).

[UNAVI](https://unavi.ai) is a personal and family wealth terminal: bank accounts, brokers, exchanges and wallets in one reconciled ledger. Its crypto prices come from Binance spot markets, which cover the large coins well. A real wallet holds more than that: Solana memecoins, Cosmos tokens, small ERC-20s. Those used to show up as **unpriced**, which understates net worth.

This module fills those gaps with CoinMarketCap, and only those gaps:

1. **The primary source prices what it can** (Binance in UNAVI; any function you pass).
2. **Everything else is resolved to a CoinMarketCap ID by contract or mint address first**, because symbols are not unique: hundreds of tokens call themselves "PEPE". A symbol-only match takes the top-ranked active listing and says so.
3. **All the gaps are priced in one batched quote call**, so a wallet full of small tokens costs a few credits, not one per token.
4. **Every request and response is kept**, with a SHA-256 hash of the response, so each price can be traced to a real API call.

Prices stay exact: CoinMarketCap returns JSON numbers (tiny prices arrive as `1.23e-7`), and they are written out in full as decimal strings. Values are multiplied as exact decimals and never pass through floating point (decimal.js at its default 20 significant digits, so results hold to about 1e-16 relative).

## Liquidity reality check (built for Build with CMC, Round 2)

New for the hackathon: an engine that says what a holding is marked at, what selling it could realistically return, and what that does to the profit on the holder's own purchase lots. The pricing module above predates the event; everything in this section is new. It runs live at [unavi.ai/reality-check](https://unavi.ai/reality-check?sample=1) on a sample family's wallet, with a "Check any token" box for any Ethereum or Solana token or major coin.

```mermaid
flowchart LR
  L["Ledger: quantity and<br/>FIFO purchase lots"] --> E["Engine<br/>(this repo)"]
  C["CoinMarketCap: identity, mark,<br/>pools, security, holders, 24h volume"] --> E
  X["Chain reserves or<br/>Jupiter / Uniswap v3 quotes"] --> E
  E --> R["Report: mark → proceeds bridge,<br/>gain on screen vs after exit,<br/>liquidity risk, evidence"]
```

```
npx tsx demo/check-token.ts <ethereum|solana> <contract or mint> <quantity> [cost basis USD]
```

A real run (21 Nov 2026, Ethereum block 26461926, 5 billion PEPE with an illustrative $12,000 cost basis):

```
State: assessed (pool-model via uniswap-v2:0xa43fe16908251ee70ef74718545e4fe6c5ccec9f)
On screen: +$4,640.05 · After a realistic exit: +$4,579.47
Marked $16,640.05 · Estimated proceeds $16,579.47 (in the pool's quote token, not bank cash)
If the top holders sold first (75.9 trillion tokens, 10.3× DEX liquidity): proceeds $29.38
CoinMarketCap: 10 calls, 10 credits
```

- **Mark:** CMC listed quote, else CMC DEX price, each with its time. Older than 15 minutes is stale, and a stale or missing price is never shown as zero.
- **Exit, by where the token trades.**
  - On Ethereum, Uniswap v2 and SushiSwap pools found by CMC are priced with the constant-product formula from reserves read on-chain. A pool is used only when CMC's protocol name and factory agree, the pair's own `factory()` matches, and CMC's amounts are within 1% of the chain (they matched exactly on PEPE/WETH).
  - Uniswap v3 pools are quoted with QuoterV2.
  - On Solana, Jupiter's `/swap/v2/order` quotes the actual size.
  - Ethereum pools count only when paired with WETH, USDC, USDT, DAI or WBTC, so a thin quote token cannot inflate proceeds.
  - The seller uses the single venue that pays most; venues are never combined.
- **Bridge from mark to proceeds:**
  - Pool model: reference difference, transfer tax, fee and price impact.
  - Route quote: reference difference and one route cost, because a router cannot separate fees from impact.
  - The parts always add up to mark minus proceeds exactly.
- **Ledger:** marked gain and execution-adjusted gain on the same FIFO lots, for every sale size (10/25/50/100%).
- **Security** (`/v1/dex/security/detail`):
  - No record means "not checked", never safe: the exit is not assessed. A token whose 24-hour volume is known is still rated, and shown as indicative.
  - Only a reported honeypot sets proceeds to zero.
  - Other reported risks are shown alongside the proceeds.
- **Holder overhang** (`/v1/dex/holders/list`):
  - Counts the top 10 holders, excluding pools, burn, exchange and locker wallets, each with its reason.
  - Compares their tokens with DEX liquidity. For a pool it also prices the user's sale after they sell first, exactly. A route shows only the size against liquidity: two independent route quotes for sales far beyond the pool's depth swung by two orders of magnitude between runs, so no dollar figure is given.
- **Liquidity risk, for every holding** (`liquidityRisk`, also exported as `liquidityRating`): the holding's value as a share of the whole market's 24-hour volume (CMC `volume_24h`).
  - **Low risk:** under 0.5%.
  - **Medium risk:** under 2%.
  - **High risk:** 2% or more. A token with zero reported volume is High.

  At a 10% share of trading, 0.5% of a day's volume sells in about an hour.
- **Major native coins** (BTC, ETH, SOL, BNB, XRP and others): `checkListedCoin` matches them by CMC id from a fixed list, never by a typed symbol. There is no pool to model, so they get the rating and an indicative time to sell at 1%, 5%, 10% or 15% of 24-hour volume. This is shown as a warning, never as proceeds. On 21 Nov 2026, $1B of BTC was about 1.5% of its $66B daily volume: Medium.
- **Three states:** assessed, indicative or not assessed. Portfolio totals reconcile to the crypto mark. Two holdings selling into the same venue are moved out of the assessed total, not summed. Net worth is passed through unchanged.

Validation: `npx tsx scripts/validate-v2.ts` prices the same sales with the formula and with each protocol's own router at one block. On 22 Nov 2026 (block 26467904) it matched on 20 sales across 5 pools (Uniswap v2 PEPE, USDC, DAI and WBTC against WETH; SushiSwap USDC/WETH), from 0.01% to 10% of the reserve, within one raw unit (largest difference 1.35e-16; tolerance 0.1%). Tests use invented fixtures only; no recorded CoinMarketCap data is shipped here.

### In UNAVI

The files in `src/` run in UNAVI unchanged.
- **The copy:** UNAVI keeps them as an exact copy with a hash manifest naming this repo's commit, and its test suite fails if any file differs.
- **What UNAVI supplies:** quantities and FIFO purchase lots from its reconciled ledger. The engine supplies the market side. The ledger, accounts and screens stay private.
- **Cost:**
  - A cold rebuild of the six-holding sample costs 32 credits; an any-token check 8 to 10.
  - `cachedClient` then serves repeat requests within the freshness rules, so page views cost nothing until the data would go stale.
  - Reports are rebuilt at most hourly, and only when someone opens the page.
  - Live mode stops at 85% of the month's allowance. A dated recorded report is shown instead, labelled "not current prices".

## Run the demo

```
npm install
npm run demo                               # keyless public API
CMC_API_KEY=your-key npm run demo          # with a key: higher limits, full catalogue
npm run demo -- path/to/holdings.json      # your own holdings
```

A real run (keyless, 18 Nov 2026):

```
Token    Amount           Price (USD)        Value (USD)        Source
SOL      2.5              74.58              186.45             Binance
...
MNDE     900              0.0195447987866405 17.590318907976495 CoinMarketCap #13803 (symbol)
         Matched by symbol only (Marinade). Add the contract address to be sure.
NOTREAL  1                —                  —                  unpriced
         Not listed on CoinMarketCap

7 priced by Binance, 1 filled by CoinMarketCap, 1 unpriced. CoinMarketCap: 3 calls, 2 credits.
```

Each run saves its requests and responses to `evidence/`. The API key is sent only in the `X-CMC_PRO_API_KEY` header and is never logged or written.

## CoinMarketCap endpoints used

| Endpoint | Used for | Cost |
|---|---|---|
| `GET /v2/cryptocurrency/info?address=` | Resolve a contract or mint address to a CMC ID | 1 credit per 250 assets |
| `GET /v1/cryptocurrency/map?symbol=` | Fall back to a symbol when no address is known | no credit |
| `GET /v3/cryptocurrency/quotes/latest?id=` | Current price for every gap, batched 100 per call | 1 credit per 250 assets |
| `GET /v3/cryptocurrency/quotes/historical?interval=24h` | One close per UTC day (the quote nearest 23:59 UTC) | 1 credit per 100 points |
| `GET /v1/dex/token/price` | Mark for tokens without a listing; total DEX liquidity | 1 credit (measured) |
| `GET /v1/dex/token/pools` | Pool discovery: protocol, factory, both sides' amounts | 1 credit (measured) |
| `GET /v1/dex/security/detail` | Honeypot, sell tax, reported contract risks | 1 credit (measured) |
| `POST /v1/dex/holders/list` | Top 100 wallets, for holder overhang | 1 credit (measured) |

A full any-token check costs 8–10 credits. The DEX endpoints' credit costs are not documented; these were measured on the Basic plan.

Daily history is clamped to what the plan allows (Basic: one year), and the clamp is reported, never guessed. Without a key, the client uses CMC's keyless public API (`/public-api/...`). A `429` waits as long as `Retry-After` asks, then retries; pass `retries:0` to fail at once (UNAVI's interactive check does). Every CoinMarketCap and Jupiter call times out after 10 seconds.

## Use it

```ts
import {cmcClient,priceHoldings,dailyCloses} from 'unavi-cmc-pricing';

const client=cmcClient({apiKey:process.env.CMC_API_KEY});
const rows=await priceHoldings(client,holdings,asset=>myPrimaryPrice(asset));
const {closes}=await dailyCloses(client,29210,'2026-01-01','2026-11-17',{historyDays:365});
console.log(client.credits(),client.calls);   // what it cost, and the evidence
```

## Tests

```
npm test        # offline, invented fixtures
npm run typecheck
```

`test/check.test.ts` runs `checkToken` end to end on each chain with fake CoinMarketCap, RPC and Jupiter responses, and tests every freshness limit on both sides of its boundary. CI runs both commands on Node 22 for every push.

## What the API made possible, and where it got in the way

- **Made possible:** pricing tokens no centralised exchange lists, by address, in one batched call. The keyless public API meant the demo runs with no signup.
- **Got in the way:** v3 `quotes/latest` returns `quote` as an array, while v3 `quotes/historical` returns it as an object keyed by currency. `interval=daily` returns the first quote of the day, not the close, so you have to know to use `24h` from 23:59. Contract lookups go through the metadata endpoint (`info`); a dedicated address-to-ID lookup would be clearer.
- **Made possible (DEX API):** pool discovery with protocol and factory, contract security and holder lists for any token, all on the free plan. CMC's pool amounts matched on-chain reserves exactly, so CMC can find and label pools while the chain supplies the reserves.
- **Got in the way (DEX API):**
  - `security/detail` documents `sellTax` only as "Sell tax", with no unit. A non-zero value could be a fraction or a percentage, so it cannot be applied safely; such tokens stay not assessed unless a verified rate is supplied. The values of `honeypotStatus` are not documented either: we have seen "Yes", "No" and "Unknown". Any affirmative form ("yes", true, 1) blocks the sale; anything unrecognised, or a missing field, is listed as not checked.
  - The DEX endpoints' credit costs are not documented. `token-liquidity/query` returned "Parameter error" with the documented optional parameters.
  - Holder history and exchange depth (`holders/trend/list`, `market-pairs/latest`) are not on the free plan.

## Licence

MIT. CoinMarketCap data is subject to [CoinMarketCap's terms](https://coinmarketcap.com/api/).
