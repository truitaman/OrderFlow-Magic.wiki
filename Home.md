# 🌊 OrderFlow - Magic
**Entries driven by real market pressure. Not candles. Not RSI. The actual order book.**
_Read what institutions are doing. Trade alongside them._

> 📘 This wiki covers **OrderFlow Magic 1.2.20** (Wick Magic Spot v2.9.v33).

---
## 🆕 What's New in OrderFlow Magic 1.2.20
**💰 New in 1.2.20**
- **[Compound Profits grows with your capital](#-7-compound-profits)** — the Trade Size now grows in proportion to the profit made versus your Total Capital, on every buy, instead of adding the full offset to every order.
- **Less log noise** — a change of S/R zone is logged and applied once per change, instead of on every tick until the next re-buy.

**Also in 1.2.19**
**🔬 Tape everywhere**
- **Own tape feed on 12 exchanges** — Wick Magic reads the public trade tape directly on Hyperliquid, AsterDex, Binance, Bybit, Bitget, Kraken, MEXC, Crypto.com, HTX, Coinbase, KuCoin and OKX. The tape source is chosen automatically.
- **Binance tape without API-key issues** — if Gunbot's core returns an API-key error for public trades, the tape is read from Binance's public feed instead.
- **Signal Exchange** — read the Signal Pair from a different exchange than the one you trade on.

**🎯 Smarter entries**
- **[Chop Guard](#-chop-guard)** — fresh OrderFlow buys are held back while the market moves sideways.
- **Protections tab** — ATR Strength, ROC Momentum and Chop Guard are grouped in one editor tab.
- **Cleaner calibration** — flat, no-trade candles are no longer used to train the GA, and the live entry gate reads exactly the same signal the GA trains on.
- **Trap guard direction fix** — the spike direction used by the trap guard is now always read correctly.

**📤 Smarter exits**
- **[Stuck Gate Fallback](#-stuck-gate-fallback)** — a partial sell whose target has been reached for a few candles fires even if the order book never turns bearish enough.
- **[TA Exit Mode](#-ta-exit-mode)** — keep OrderFlow entries, use the classic TA logic for partial sells.
- **Dump Protection floor** now defaults to **0.45%**.

**🛡️ Protection**
- **[Kill Position](#-kill-position-hard-stop)** — an optional hard stop for the full bag, in USD or in % below your average entry.
- **[Order safety](#%EF%B8%8F-order-safety)** — no buy is sent when your free quote balance cannot pay for it, and repeated identical order failures pause orders on that pair instead of looping.

**📈 Compound, sidebar & chart**
- **Compound Profits** — seeded only while you hold a bag, and switching it off clears the cycle trackers, so turning it back on mid-cycle starts clean.
- **Readable sidebar** — prices with the order book's decimals, coin amounts with the exchange's lot size, percentages with two decimals.
- **Smart Capital tile** shows `ENABLED`, `DISABLED` or `FIRED`.
- **[Chart lines](#-chart-lines)** — the Futures line layout, with the next OrderFlow rebuy trigger drawn on the chart.
- **Fear & Greed tab** — Alternative.me, CoinMarketCap and Mimix in one tab. Mimix uses CoinMarketCap's own sentiment bands when CMC is the source.

---
## 🔹 1. What is OrderFlow Trading?
Most trading strategies read **candles** — they look at where the price has been and try to predict where it goes next. That's called **technical analysis**.
OrderFlow is different. Instead of looking at the past, it looks at **what is happening right now** in the live market.
There are two live data sources:
### 📖 The Order Book
The order book is a real-time list of all pending buy and sell orders on the exchange. Think of it like a two-sided auction:
- The **bid side** = buyers waiting to buy (their price and amount)
- The **ask side** = sellers waiting to sell (their price and amount)
When there are significantly more buyers than sellers by volume, the market has **bullish pressure**. When sellers dominate, it puts bearish pressure on the market.
Wick Magic calculates this as an **imbalance score** from -1 (pure selling pressure) to +1 (pure buying pressure). This is the core signal.
### 🔬 Public Trade History (PTH)
The order book shows *pending* orders. The PTH shows orders that have *already executed* — real trades that happened in the last 90 seconds.
By looking at whether real market participants are initiating buys or sells (the **tape**), Wick Magic gets a second layer of confirmation:
- If the order book looks bullish **and** recent trades confirm buyers are aggressive → strong entry signal
- If the order book looks bullish but real trades show sellers are dominant → conflicting signal, skip
This is the same information professional traders on trading floors have used for decades. Wick Magic brings it to your automated bot.
### Where the Tape Comes From
Wick Magic reads the public trade tape **directly from the exchange** on **Hyperliquid, AsterDex, Binance, Bybit, Bitget, Kraken, MEXC, Crypto.com, HTX, Coinbase, KuCoin and OKX**, through its own live connections. On every other exchange it uses the trade history provided by Gunbot. There is nothing to configure: the source is always chosen automatically.

On Binance, if Gunbot's core answers the public trade request with an API-key error, the tape is read from Binance's public feed instead, so tape confirmation keeps working.

### What Happens When PTH Is Not Available?
If an exchange provides no trade history at all, **OrderFlow Mode still works with full accuracy.**
The order book is the **primary signal source**. PTH is an optional second layer of confirmation that adds extra precision when available, but the system is designed to operate without it. Here's what happens on exchanges without PTH:
- **Tape Confirmation** — automatically skipped. The entry proceeds based on the order book signal alone, without requiring PTH delta confirmation.
- **Institutional Absorption** — automatically skipped. The bot cannot detect absorption patterns without trade history, so it neither confirms nor blocks on this basis.
- **Trap Detection** — automatically skipped. Bull/bear trap detection requires comparing OB spikes against real trade flow, so without PTH it simply reports "no trap detected" and doesn't block.
- **GA Calibration** — trains on **pure order book imbalance** instead of the combined OB+PTH blend. The GA still calibrates thresholds correctly — it just uses one data source instead of two.
In practice, the order book imbalance is the core signal that drives everything. PTH adds a refinement layer — it's the difference between a good signal and a slightly better-confirmed signal. Pairs running without PTH still enter and exit based on real market pressure from the live order book.
**You'll know PTH is unavailable** when the sidebar shows `🔬 PTH trades 0 (n/a)`. The bot logs `⚠️ PTH not available` once at startup and then runs normally.

---
## 🔹 2. The Machine Learning Engine
One of the most powerful parts of the OrderFlow Magic is that it **calibrates itself autoMagically** using a custom Genetic Algorithm (GA).
### What is a Genetic Algorithm?
A genetic algorithm borrows the idea of natural selection. Instead of hard-coding "buy when imbalance > 0.35", the strategy:
1. Proposes many **candidate buy/sell thresholds**
2. Tests them against **this pair's own recent market history**
3. Keeps the candidates that would have traded best and **evolves** new ones from them
4. Repeats until a clear winner emerges, which becomes the live trading threshold
This means on USDT-ETH the GA might settle on `buyTh: 0.52` while on USDT-BTC it settles on `buyTh: 0.38` — because the two markets behave differently. No manual tuning needed.
### Continuous Adaptation
The GA recalibrates every 4 hours by default. If market volatility changes significantly (ATR regime change), it recalibrates immediately. Your thresholds are always tracking current market conditions.
The GA trains on a **rolling window** of recent samples, so each recalibration sees several days of this pair's behavior, not just the last 4 hours. Samples are **never wiped** on recalibration: they keep accumulating, and the oldest ones simply roll off. Flat candles where nothing traded are skipped, so quiet periods cannot dilute the training data.
**What you see in the sidebar:**
- `🧬 GA samples` — how many candles have been collected for training (needs 180 minimum)
- `🟢 Buy threshold` — the GA's current calibrated buy level
- `🔴 Sell threshold` — the GA's current calibrated sell level
- Turns green when the live imbalance is crossing the threshold
### Warmup Sampling
When you add a **brand new pair** that Gunbot has never traded before, the GA starts with zero samples — there's no historical data to calibrate against. By default, **Warmup Sampling** is enabled — this blocks new orderflow entries until enough calibration samples have been collected (default 180 samples, which takes roughly 15 hours on 5m candles or 45 hours on 15m candles).
This ensures the very first trade fires with properly calibrated thresholds tuned to current market conditions, instead of relying on static fallback values that may not match this pair's behavior.
**Restarting the bot does not reset samples.** All collected samples, calibrated thresholds, and calibration timers are saved with the pair and persist to disk. A restart simply reloads the existing data and picks up where it left off — no recalibration or re-warmup needed.
Re-buys are **never blocked** by warmup — only fresh entries without an existing bag. If you prefer to start trading immediately on new pairs using fallback thresholds, you can disable this in the GUI.
You'll see the warmup progress in the sidebar: `🧬 GA samples 45 / 180 ⛔` means entries are blocked until the counter reaches 180. Once the minimum is reached, the ⛔ disappears and the GA runs its first calibration.
### Combined Signal
The GA trains on a **combined signal** built from:
- The live order book imbalance (what is sitting there right now)
- The tape (what trades actually executed in the last 90 seconds)
This makes the training data richer than pure order-book snapshots, as it captures the difference between passive liquidity and active aggression. The live entry gate reads **exactly the same combined signal** the GA trains on, so the calibrated thresholds always match what the bot trades on.

---
## 🔹 3. Support & Resistance Confluence
Even with a perfect orderflow signal, buying in the middle of nowhere is risky. Wick Magic adds a **multi-timeframe S/R gate** that ensures entries only happen near meaningful price levels.
Wick Magic automatically identifies key price levels across three timeframes (short, medium, and daily) and looks for areas where multiple timeframes agree on the same zone. These are **confluence zones** — price areas where the market has historically respected boundaries from multiple angles.
When S/R confluence is enabled, orderflow entries are only allowed when the price is **near one of these confirmed zones**. This prevents buying randomly in the middle of nowhere and instead anchors every entry to a level the market actually cares about.
**Practical example:**
> ETH is falling toward 2233. That level has been respected multiple times on both the 4h and daily timeframe. Price reaches 2240 — within 1% of the zone. The orderflow signal turns bullish → **entry at a real support level, not random noise**.
Two settings control how strict this filter is:
- **S/R Proximity (%)** — how close to the level price needs to be
- **S/R Confluence Zone (%)** — how tightly levels from different timeframes must agree to count as one zone
### What Confluence Means
A level becomes a **confluence zone** when pivots from two or more timeframes agree within the S/R Confluence Zone distance. A 5m pivot at 2260 and a 4h pivot at 2263 with a 1% confluence zone = one strong zone at 2261.5.
### The Proximity Gate
When S/R Confluence is enabled, Wick Magic only allows entries when the price is within the S/R Proximity of a confirmed zone. This prevents buying in no-man's-land between levels.
**Practical example:**
> ETH is at 2242. There is a 4h support zone at 2233 and a daily support at 2230, creating a confluence zone at ~2231. Price is 0.5% above the zone. With S/R Proximity at 1%, the bot is ready to enter. The OF signal fires bullish → **entry executed at a real support level, not random**.
This is what separates a meaningful entry from a noise trade.
### S/R Zone Exhaustion
Even with the S/R gate ensuring entries happen at real support levels, there's a risk: when price **oscillates around the same support zone**, the orderflow signal can fire multiple re-buys at essentially the same price. You end up stacking buys without any real downward progression — just noise around the same level.
**Max Re-Buys per S/R Level** solves this by capping how many re-buys are allowed at the **same S/R confluence level**. Once exhausted, new re-buys are blocked until price reaches the **next lower support zone**. This is pure orderflow logic — the bot uses the existing S/R confluence system to determine whether price has genuinely moved to a different level, not just a fixed percentage drop.
**How it determines "same level":**
Every time a re-buy fills, the bot remembers which S/R zone the price was in. On the next re-buy attempt it checks whether price is still in that same zone (using your **S/R Confluence Zone (%)** as the tolerance, and the nearest level when several overlap). Same zone → the counter goes up. A genuinely different support → the counter resets and buying is allowed.
**Practical example:**
> `OF_MAX_REBUY_TRADES` is set to 3. ETH is near the $2,200 support zone.
>
> ✅ Re-buy #1 at $2,205 — near the $2,200 support → allowed (1/3)
> ✅ Re-buy #2 at $2,198 — still inside the same zone → allowed (2/3)
> ✅ Re-buy #3 at $2,202 — still the same zone → allowed (3/3)
> ⛔ Re-buy #4 at $2,199 — same zone, **blocked** (zone exhausted)
>
> Price drops further to the next support at $2,150. The bot detects a different S/R level → **zone resets, buying resumes** from 0/3.
**Partial sells reset the zone counter.** When a partial sell executes, the counter goes back to 0 and the level reference is cleared. This makes sense: you've realized some profit, reduced your position, and the market dynamics may have changed — the bot should be free to re-evaluate from scratch.
**Full sells auto-clean everything** — the zone tracking variables are not preserved across bag cycles.
You'll see the current state in the sidebar: `🏗️ S/R zone 2/3` (green) or `🏗️ S/R zone 3/3` (red = exhausted). Set to 0 to disable (unlimited re-buys per level). Requires S/R Confluence enabled.

---
## 🔹 4. Bull & Bear Trap Detection
Markets sometimes fake a move to shake out traders before reversing. A bull trap is a sharp push upward that quickly reverses. A bear trap is a sudden drop that quickly bounces back. Wick Magic cross-checks the order book shape against the actual trade tape to detect when a price move looks suspicious — when what the book shows and what’s actually trading don’t match. If a bull trap is detected, both the entry and the rebuy are blocked, so it never buys into a fake push. You’ll see 🪤 Trap guard: CLEAR, 🐂 Bull trap or 🐻 Bear trap live in the sidebar. This protection is on by default. In 1.2.19 the direction of the order book spike is always read correctly, so a bull trap can no longer be reported as a bear trap or the other way round.

---
## 🔹 5. Institutional Absorption
When large players (institutions, market makers) are defending a price level, they absorb incoming sell pressure without allowing the price to drop. This shows up as:
- High sell volume on tape
- Price barely moving
- Strong bid side holding in the order book
Wick Magic detects this pattern and uses it as **extra confirmation** for entries. When Institutional Absorption is enabled, a bearish tape signal is not enough to block entry if the data shows institutional buyers are absorbing the selling.
Best used on major pairs (BTC, ETH, SOL) where institutional participation is real.

---
## 🔹 6. Institution Hours
Crypto trades 24/7, but institutional volume isn't evenly distributed. The bulk of real order flow — hedge funds, market makers, prop desks — concentrates during the **London session** (7–8 AM UTC) through the **New York close** (9 PM UTC). Outside those hours, order books are thinner, spoofing is more common, and absorption signals become less reliable.
Institution Hours lets you adapt your bot's behavior based on when institutional players are actually active.
### How It Works
You define an **active session window** using a start and end hour in UTC. During the window, everything runs at full power with normal thresholds. Outside the window (the **dead zone**), the bot adjusts its behavior based on the mode you choose.
**Important:** Sells, partial exits, and trailing are **never affected** by Institution Hours. You keep exiting 24/7 regardless of session. Only new entries and re-buys are gated.
### Two Dead Zone Modes
**Scout mode** (default) — entries are still possible during dead hours, but the conviction bar is raised:
- The orderflow buy threshold is multiplied by a configurable factor (default 1.4× = 40% stricter)
- The PTH delta floor is raised (default 0.62 vs normal 0.54) — requires stronger buy pressure in the tape
- Institutional absorption detection is forced on, even if disabled globally
- Optionally requires above-average volume before allowing an entry
This means only the cleanest, highest-conviction signals get through during off-hours. Low-quality noise is filtered out.
**Block mode** — no orderflow entries at all until the session window reopens. Simple and safe. Use this if you want zero exposure to thin-book hours.
### Weekend Mode
Crypto markets run on weekends, but institutional participation drops significantly. **Weekend Mode** lets you control how the bot behaves on Saturday and Sunday, independently of the weekday dead zone mode.
Three options:
- **Full** (default in the `orderflow_institutional` preset) — ignore the weekend entirely. The bot follows the normal session window just like a weekday (full power during active hours, dead zone mode outside).
- **Scout** — treat the **entire weekend** as dead zone, regardless of the session window. Even during what would normally be full-power hours, the elevated scout thresholds apply. This means only high-conviction signals get through on weekends.
- **Block** — no orderflow entries at all on Saturday and Sunday. The safest option if you want zero weekend exposure.
Weekend Mode only affects entries and re-buys. Sells, partial exits, and trailing continue 24/7 as always.
### Practical Example
> You set Session Start = 7, Session End = 21, Dead Zone Mode = Scout. At 3 AM UTC, the order book shows a bullish imbalance of 0.42 — normally above the GA threshold of 0.38. But in scout mode, the threshold is raised to 0.38 × 1.4 = 0.53. The signal doesn't clear → **entry blocked**. At 10 AM UTC (London open), the same signal at 0.42 clears the normal 0.38 threshold → **entry executed** with full institutional liquidity backing it.
**What you see in the sidebar:**
The `🏦 Inst. Hours` tile shows the current state:
- `🏦 FULL POWER (UTC 14h)` — you're inside the active session
- `🔍 SCOUT (UTC 3h)` — dead zone, elevated thresholds
- `🚫 BLOCKED (UTC 3h)` — dead zone, entries disabled
The tile's tooltip also shows the active Weekend Mode (Scout / Block / Full). On weekends, a 🌴 indicator appears as a reminder.

---
## 🔹 7. Compound Profits
Compound Profits automatically adjusts your Trade Size based on cumulative realized profit or loss across completed trading cycles.
### How It Works
Every time a full sell closes a position, the bot calculates the cycle's PnL (total sell revenue minus total buy cost) and adds it to a running offset: the total profit or loss of your completed cycles.

**Since 1.2.20 the Trade Size grows in proportion to that profit versus your Total Capital.** If your completed cycles made +5% of your Total Capital, every buy of the next cycle (entries and re-buys) is 5% bigger. If they lost 5%, every buy is 5% smaller.
- **After winning cycles:** your next buys are slightly larger, in line with your real return
- **After losing cycles:** your next buys are slightly smaller
- **Safety floor:** your Trade Size can never drop below 25% of the base value, no matter how negative the offset becomes
- **Why it changed:** before, the full offset was added to every buy of the cycle, re-buys included, so a few winning cycles plus several re-buys could use far more capital than the profit actually made. Existing offsets keep working with the new rule. If Total Capital is not set, the offset is added as a fixed amount, as before.

The offset is saved to your config file and survives restarts. (The Classic/TA branch has its own **Compound Profits (Classic/TA)** switch.)

**Cycle tracking (1.2.19).** If you switch Compound on in the middle of a cycle, the current cycle's cost is rebuilt from your order history, oldest to newest, and only while you actually hold a bag, never right after a close. Switching Compound off clears the cycle trackers, so turning it back on later starts clean.
**Practical example:**
> Your Total Capital is 1,000 USDC and your Trade Size is 50 USDC. After three profitable cycles, the cumulative offset is +30 USDC (+3% of your capital). Your next buys use 51.50 USDC each. After a losing cycle that costs -15, the offset drops to +15 (+1.5%), so buys become 50.75 USDC.
The offset rounds to 2 decimals for stablecoin pairs (USDT, USDC, etc.) and 8 decimals for BTC/ETH base pairs.
**What you see in the sidebar:**
The `💰 Compound` tile shows the offset and the effective Trade Size, colored green when positive and red when negative.

---
## 🔹 8. ATR Strength Classifier & ROC Acceleration Filter
Three optional entry filters that read momentum, volatility intensity and trend strength to keep the bot out of weak setups — independent of the GA threshold itself. All are off by default, stack with everything else (Institution Hours scout multiplier, etc.), and live together in the **Protections** tab of the editor.
### 📊 ATR Strength Classifier
**Why it matters:** a single calibrated buy threshold doesn't fit every volatility regime equally well. A market that's gone completely quiet and a market that's gone completely unhinged both tend to produce noisier, less reliable orderflow signals than one trading at its normal pace.
**What it does:** continuously compares the current ATR against its own recent rolling average and classifies the market into one of five intensity tiers, from very quiet to extremely volatile. Quiet and extreme tiers raise the bar for new entries — the imbalance needs to clear a stricter threshold. Normal and healthy-trend conditions are left at the GA's calibrated level, untouched. The adjustment only ever applies to fresh buy entries — it never affects sells, partial exits, or rebuys.
**How to activate:** enable **ATR Strength Classifier** and set **ATR SMA Period** (default 50 candles — how far back the rolling volatility baseline looks; lower = more reactive, higher = more stable). The classifier needs a short warmup period after enabling before it starts applying adjustments; until then it reports `warming` and has no effect.
### 📉 ROC Acceleration Filter
**Why it matters:** an orderflow imbalance can be technically bullish enough to trigger a buy while the underlying price momentum behind it is already running out of steam — the bot would be chasing a move that's about to stall.
**What it does:** tracks short-term price momentum across the last few candles and blocks fresh entries when that momentum is consistently fading, even if the orderflow signal would otherwise qualify. Tiny, noise-level wiggles are ignored, so flat chop doesn't get mistaken for a genuine fade. It only ever applies to fresh entries with no open bag — rebuys are never blocked by this filter.
**How to activate:** enable **ROC Momentum Filter** and tune **ROC Candle Span**, **ROC Lookback Bars**, and **ROC Min Magnitude %** to taste. The defaults work well out of the box on most pairs; tighten the lookback or raise the magnitude floor on choppier pairs if you find it too trigger-happy or too lenient.
**What you see in the sidebar:**
- `📊 ATR Strength` — current intensity level and live entry-threshold multiplier. Only visible when the classifier is enabled.
- `📉 ROC Filter` — confirms the filter is active along with your configured span/bars/magnitude. Only visible when the filter is enabled.
### 🌀 Chop Guard
**Why it matters:** in a flat, ranging market the order book flickers constantly. Imbalance readings cross the threshold again and again, buys fire, and price goes nowhere.
**What it does:** Chop Guard is a **hard block**. It reads the **ADX** (trend strength) for the pair on its own **Candle Period**. While ADX stays below your floor, the market has no real trend and **fresh OrderFlow buys are held back**. As soon as ADX rises back above the floor, buys are allowed again. Re-buys into an open bag and all sells are never affected. If there is no ADX reading yet, the guard does not block.
**How to activate:** enable **Chop Guard** (requires Orderflow Mode) and set the **ADX Floor** (default `18`, range 5–35). Higher = more conservative, more entries blocked.
**What you see in the sidebar:**
- `🌀 Chop Guard ✅ OK · ADX 27.4 / 18` — trend strong enough
- `🌀 Chop Guard ⛔ BLOCKING · ADX 14.2 / 18` — sideways, fresh buys held back
- Hover the tile to see when it last blocked and how many blocks it has made.

---
## 🔹 9. Dump Protection
During a sharp price drop, the bot's first partial sell fires normally — a chunk of the bag is sold at a profit relative to the lowest buy lots. But after that first partial, the remaining lots in the bag often have higher buy prices. The normal **Minimum Profit (%)** requirement may be too high for these lots to qualify, which means the bot stops selling chunks and just sits there while the price keeps falling.
Dump Protection solves this by **temporarily lowering the profit floor** when the orderflow confirms bearish pressure (a dump).
### How It Works
When all of these conditions are true at the same time:
1. **Dump Protection is enabled** (on by default)
2. The **orderflow exit gate confirms bearish** — the order book shows selling pressure above the GA-calibrated sell threshold
3. The current **Minimum Profit (%)** is higher than the **Dump Protection Floor (%)**
…then the profit requirement for partial sells is temporarily lowered to the floor value (default 0.45%). This allows the bot to keep firing consecutive partial sells as price drops, instead of getting stuck after the first one.
The default floor of 0.45% is set to cover typical maker/taker fees plus slippage with a safety margin — low enough to keep selling during a dump, high enough to not sell at an actual loss after slippage.
### When It Deactivates
Dump Protection is **not a permanent state**. It only applies on candles where the orderflow exit gate is actively bearish. The moment the order book pressure shifts back to neutral or bullish, the normal Minimum Profit requirement is restored. There is no manual reset needed — it's fully automatic and reactive.
### Practical Example
> Your Minimum Profit is 0.9%. The bot just did a partial sell on the cheapest lots. The remaining lots were bought at higher prices and need a 0.9% margin to qualify — but price is now below that. Without dump protection, the bot would wait.
>
> The orderflow exit gate reads bearish (imbalance -0.55, below the sell threshold of -0.35). Dump Protection activates: the profit floor drops to 0.45%. More lots now qualify → **another partial sell fires**. Price keeps dropping, OF stays bearish → **another chunk sold**. Each partial sell reduces your exposure during the dump.
>
> Price stabilizes, the order book flips neutral → dump protection deactivates, Minimum Profit returns to 0.9%.
### Configuration
Two settings control this feature:
- **Partial Sell: Dump Protection** (on/off) — master switch, enabled by default
- **Dump Protection Floor (%)** — the temporary profit floor during confirmed dumps (default 0.45%, range 0.05–1%)
Both are available in the GUI under the OrderFlow section. Lower floor = more aggressive selling during dumps, higher floor = more conservative.
### 🧷 Stuck Gate Fallback
Sometimes price sits above the partial sell target for a while, but the order book never turns bearish enough for the OrderFlow exit gate to confirm. Without help, the sidebar would show a reachable target forever.
With **Partial Sell: Stuck Gate Fallback** on (default), once price has stayed above the partial sell target for **Stuck Gate Fallback Candles** (default `2`, range 1–10) without the gate confirming, the strategy relaxes to the classic TA exit and fires the partial sell anyway. Lower values react faster; higher values give the order flow more time. It works alongside Dump Protection.
### 📐 TA Exit Mode
Prefer OrderFlow for entries but the classic exit behavior for partial sells? Turn on **Partial Sell: TA Exit Mode**. With Orderflow Mode active, partial sells then use the classic TA logic instead of the order book imbalance. Same Quote Ratio, Keep Quote and every partial sell guard still apply. It has no effect when Orderflow Mode is off.

---
## 🔹 10. Same Quote Ratio for Sells
When enabled, partial sells keep the same quote ratio used on entries instead of recalculating size only from the current bag value. This helps align partial exits with your per-trade risk profile and FGI Mimix scaling, so capital usage stays consistent across the whole position lifecycle.
Without this setting, partial sell sizes are computed from the current bag — which can drift from the original entry sizing when FGI scaling or other dynamic factors change between entry and exit.

---
## 🔪 Kill Position (Hard Stop)
*An optional safety net for the full bag, independent of the normal exit logic.*

**Kill Position** is off by default. When enabled, it closes the **whole position at market** once the loss you allow is reached. It does not replace trailing, partial sells or the normal exits — it only acts when everything else did not.

| Stop Loss Mode | Fires when |
|---|---|
| `USD` (default) | The unrealized loss of the bag reaches **Kill Position Loss ($)** (default `50`) |
| `PERCENT` | Price drops **Kill Position Loss (%)** (default `5`) below your average entry |

After a kill, the strategy waits a short moment before it can fire again, so stale bag data from the exchange right after the close can never trigger a second kill. A notification appears in the GUI with the reason.

> **Tip:** use it as a disaster stop, not a tight stop. On spot your bag cannot be liquidated, so a wide stop that only catches real crashes is usually the right choice.

### 🛡️ Order Safety
- **No buy without funds.** If your free quote balance (USDT, USDC...) cannot pay for the order, the buy is skipped and logged instead of being sent and rejected by the exchange.
- **Failure circuit breaker.** If the same order keeps failing on the exchange, orders of that side are paused for a while on that pair instead of retrying in a loop. A failing buy no longer pauses your sells.
- **Order ids** are read correctly on Bybit and Coinbase, and a Coinbase market order with an unclear result is treated as filled, so it is never sent twice.
- **Settings isolation.** If Gunbot's core hands a pair the settings of a neighbour pair, the strategy rebuilds the right settings from `config.js` before trading.
- **Fees** come from a single source: your exchange configuration in Gunbot.

---
## 🔹 11. Signal to Pair (Cross-Pair OrderFlow)
Some exchanges restrict which base currencies you can trade with. For example, under MiCA regulations in the EU, exchanges may limit your stablecoin options — your capital might sit in USDC while USDT pairs have far deeper liquidity. The result: you're forced to trade on USDC-BTC, but the order book is thin, spoofing is easier, and the GA calibrates against noisy, low-volume data.
**Signal to Pair** decouples where you **read signals** from where you **execute trades**. You configure a secondary pair (the signal pair) that the bot uses exclusively for orderflow analysis — order book imbalance, PTH tape, GA calibration — while all actual buy and sell orders execute on your trading pair.
### How It Works
When a Signal Pair is configured, the bot transparently redirects all orderflow data sources to the liquid pair:
- **Order book imbalance** is calculated from the signal pair's book (e.g., USDT-BTC), where depth is real and spoofing is harder to sustain
- **PTH tape** reads executed trades from the signal pair, giving the delta and absorption checks a reliable data stream
- **GA calibration** trains its thresholds against the signal pair's order book history, producing thresholds tuned to the liquid market rather than the thin one
- **Entries and exits** execute on your trading pair (e.g., USDC-BTC) at that pair's actual bid/ask prices
### Signal Exchange (Cross-Exchange)
The signal pair can also live on a **different exchange**. Set **Signal Exchange** to the exchange that holds the liquid pair, for example trade on Hyperliquid while reading the order book and tape from a deeper market elsewhere. Leave it empty to use the same exchange as your trading pair. The signal pair must be cycling on that exchange in Gunbot.

The signal pair must be **actively cycling in Gunbot** — it needs to be added as a pair so the platform fetches its orderbook and trade data. It does not need to be trading — you can disable buy and sell on the signal pair so it only acts as a data source.
### How to Configure It
**Step 1 — Add the signal pair to Gunbot.**
Go to **Top Menu → Trading Settings → Add Pair**. Add the liquid equivalent of your trading pair — for example, if you trade `USDC-BTC`, add `USDT-BTC` on the same exchange. This pair needs to be cycling so Gunbot fetches its order book and trade data.
**Step 2 — Disable trading on the signal pair.**
On the signal pair (`USDT-BTC`), set **Buy Enabled = false** and **Sell Enabled = false**. You don't want the bot to trade on this pair — it's only there as a data source.
**Step 3 — Configure Signal Pair on your trading pair.**
Open your trading pair (`USDC-BTC`), go to the **Orderflow Mode** tab, and type the signal pair name in the **Signal Pair (cross-pair OF)** field — for example, `USDT-BTC`. Make sure the format matches exactly how Gunbot displays the pair name.

<img width="1280" height="796" alt="How to configure the signal Pair" src="https://github.com/user-attachments/assets/9db04b4a-7dab-419d-8bf4-11738f1cbcf0" />

**Step 4 — Verify in the Overview Panel.**
Once configured, the **Overview Panel** for your trading pair will show a `📡 Signal Pair` tile with the linked pair name (e.g., `USDT-BTC`) in green. The tooltip confirms that OB and PTH signals are being read from the signal pair instead of the trading pair. If the signal pair is not cycling or the name doesn't match, you'll see a warning in the logs.
### Practical Example
> You're in the EU and your exchange only lets you hold USDC due to MiCA rules. You want to trade BTC.
>
> The `USDC-BTC` order book has ~$200K total depth. The `USDT-BTC` book has ~$15M. A single $50K wall on USDC-BTC looks like a whale; on USDT-BTC it's noise. Your GA calibrating on the thin USDC book would produce thresholds based on low-volume noise.
>
> With Signal to Pair: the bot reads the deep USDT-BTC book for all orderflow analysis. It sees real institutional flow, real absorption patterns, real trade tape. When the signal is bullish, it executes the buy on USDC-BTC at that pair's actual price. You get institutional-grade signals with execution on the pair your capital actually lives on.
**What you see in the sidebar:**
- `📡 Signal Pair: USDT-BTC ✅` — signal pair linked and receiving data
- The imbalance, thresholds, PTH trades, and absorption readings all come from the signal pair
- The price, break-even, ROE, and all execution data come from your trading pair

---
## 🔹 12. OrderFlow Presets
Two pre-tuned profiles for the OrderFlow branch:
### `orderflow_scalp`
Fast entries. 5m candles. Designed for 24/7 operation on liquid pairs.
- Buy Cooldown: 2 candles (10 min between rebuys on 5m)
- Tight trailing, tight targets
- No Institution Hours gating (runs around the clock)
- Absorption detection off (speed over precision)
- Dump Protection enabled — keeps partial sells flowing during sharp drops
- Re-Buy Above: Only After Partial Sell enabled — won't stack above cost until it's proven it can take a partial profit
- Warmup Sampling enabled — waits for GA calibration before first entry
### `orderflow_institutional`
Slower, higher-conviction entries. 15m candles. Designed for quality setups during active hours.
- Buy Cooldown: 3 candles (45 min between rebuys on 15m)
- **Institution Hours active** (7 AM – 9 PM UTC, scout mode) — entries still possible during off-hours but thresholds are raised 1.5×, PTH delta floor raised to 0.65, absorption and volume checks enforced, volume multiplier raised to 1.4×
- **Weekend Mode: Full** — weekends follow the normal session window, no special restrictions
- Absorption detection on
- Wider trailing range, higher profit targets
- Smart Capital enabled at 90% threshold
- Dump Protection enabled — keeps partial sells flowing during sharp drops
- Re-Buy Above: Only After Partial Sell enabled
- Warmup Sampling enabled, with a faster warmup suited to 15m candles

---
## 🔹 13. OrderFlow Settings Reference
Settings are listed with the **GUI labels** you see in the Gunbot editor. Classic TA, trailing, DCA and Fear & Greed settings are shared with Wick Magic and documented in the [Wick Magic wiki](https://github.com/truitaman/wickmagic/wiki).
### 🌊 Core OrderFlow
| Setting | Description | Default |
|---------|-------------|--------:|
| Enable Orderflow Mode | Master switch. All entries and rebuys driven by live OB imbalance and tape. Classic entries and the classic DCA are disabled while it is on. | false |
| Signal Pair (cross-pair OF) | Read OB and PTH signals from a different, more liquid pair while executing trades on this one. The signal pair must be actively cycling in Gunbot. Leave empty to use the trading pair's own data. See [Signal to Pair](#-11-signal-to-pair-cross-pair-orderflow). | _(empty)_ |
| Signal Exchange | Exchange the Signal Pair is read from, when it lives on a different exchange. Leave empty to use the trading pair's exchange. | _(empty)_ |
| PTH Tape Confirmation | Checks delta ratio, net delta and price drift from the last 90 seconds of real trades | true |
| Institutional Absorption | Detect large players defending levels by absorbing sell pressure | true |
| Iceberg Confirmation | Require hidden large bid orders near best bid for entry | false |
| Exit: Ignore Side | Allow OF-driven partial sells without needing a bearish OB signal | false |
| Partial Sell: Orderflow Gate | Force OF-signal partial exits even on classic-entry pairs (Orderflow Mode off) | false |
| Partial Sell: TA Exit Mode | With Orderflow Mode on, use the classic TA logic for partial sells instead of the order book imbalance. See [TA Exit Mode](#-ta-exit-mode). | false |
| Partial Sell: Dump Protection | During confirmed dumps, lower the profit floor so consecutive partial sells keep firing. Only activates when the orderbook confirms bearish pressure. | true |
| Dump Protection Floor (%) | Minimum profit per partial sell chunk when dump protection is active. Lower = more aggressive, higher = more conservative. Range 0.05–1. | 0.45 |
| Partial Sell: Stuck Gate Fallback | When price stays above the partial sell target for N candles without the OF gate confirming, fire the partial sell with the TA exit. See [Stuck Gate Fallback](#-stuck-gate-fallback). | true |
| Stuck Gate Fallback Candles | Candles above the target before the fallback fires. Range 1–10. | 2 |
| Same Quote Ratio for Sells | Partial sells keep the same quote ratio used on entries instead of recalculating from bag value | false |
### 🛡️ Protections
| Setting | Description | Default |
|---------|-------------|--------:|
| ATR Strength Classifier | Master switch. Classifies current volatility intensity (vs its own recent history) into tiers and adjusts the entry threshold accordingly — quieter or more extreme conditions raise the bar. See [ATR Strength Classifier & ROC Acceleration Filter](#-8-atr-strength-classifier--roc-acceleration-filter). | false |
| ATR SMA Period | Number of candle ATR samples used to build the rolling average baseline. Higher = more stable, slower-adapting. Minimum 10. | 50 |
| ROC Momentum Filter | Master switch. Blocks fresh entries when recent price momentum is fading bar over bar, even if the orderflow signal would otherwise qualify. Only affects entries with no open bag. | false |
| ROC Candle Span | Number of candles between each ROC measurement. 1 = compare each close to the immediately previous close. | 1 |
| ROC Lookback Bars | How many consecutive ROC readings must all be decreasing to trigger the block. Range 2–6. | 3 |
| ROC Min Magnitude % | Minimum peak ROC magnitude required to activate the deceleration check. Filters out micro-movements. | 0.2 |
| Chop Guard | Holds back fresh OrderFlow buys while the market moves sideways. Requires Orderflow Mode. See [Chop Guard](#-chop-guard). | false |
| ADX Floor | Fresh buys are blocked while ADX is below this value, read on the pair's own Candle Period. Range 5–35. | 18 |
### 💰 Capital, Compound & Warmup
| Setting | Description | Default |
|---------|-------------|--------:|
| Strategy Preset | `orderflow_scalp` and `orderflow_institutional` are the OrderFlow presets (see Section 12). The other presets (`default`, `wick_scalp`, `fast_momentum`, `trend_sniper`, `swing_hunter`, `position_flow`) are classic Wick Magic profiles. `customized` = full manual control. | default |
| Total Capital | Total capital used to calculate exposure. Preserved across presets. | 1000 |
| Trade Size Per Entry | Amount used for each individual buy. Preserved across presets. | 30 |
| Min Position Value to Sell | Minimum order value the exchange accepts. Preserved across presets. | 5 |
| Compound Profits (OrderFlow) | Adjust Trade Size by cumulative realized PnL after each completed cycle. Safety floor at 25% of base Trade Size. | false |
| Compound Profits (Classic/TA) | Same, for the classic entry branch. | false |
| Warmup Sampling | Block new entries until enough GA calibration samples are collected. Rebuys are never blocked. | true |

> **Calibration is automatic.** The GA has no settings to tune in the editor: it calibrates, recalibrates and adapts its training window on its own (see Section 2).
### 🔄 Rebuy Settings
| Setting | Description | Default |
|---------|-------------|--------:|
| Allow Orderflow Re-Buy | Allow additional buys when holding a bag, if signal is bullish | true |
| Re-Buy Below Last Buy (%) | Min % below last buy price before a rebuy is allowed. Ignored when Auto Spread Down is enabled. | 0.5 |
| Re-Buy Down: Auto Spread | Compute downward spread automatically from ATR instead of the fixed % | false |
| Re-Buy Down: Auto Spread Timeframe | Which timeframe ATR to use for automatic downward spacing: `period`, `long`, or `daily` | period |
| Re-Buy Above Last Buy (%) | Allow rebuy when price is this % above last buy (0 = disabled). Ignored when Auto Spread Up is enabled. | 0.5 |
| Re-Buy Up: Auto Spread | Compute upward spread automatically from ATR instead of the fixed % | false |
| Re-Buy Up: Auto Spread Timeframe | Which timeframe ATR to use for automatic upward spacing: `period`, `long`, or `daily` | period |
| Re-Buy Above: Only After Partial Sell | Block upward rebuys until the position has taken at least one partial profit | true |
| Re-Buy: Ignore Side | Allow rebuy without requiring bullish OB signal (price level only) | false |
| Max Re-Buys per S/R Level | Max re-buys allowed at the same S/R support level. When exhausted, blocked until price reaches the next lower support. 0 = unlimited. Requires S/R Confluence enabled. | 0 |
### 🏗️ Support & Resistance
| Setting | Description | Default |
|---------|-------------|--------:|
| S/R Confluence | Enable multi-timeframe pivot detection and confluence scoring | true |
| S/R Proximity (%) | Max distance from a S/R zone to allow entry | 1 |
| S/R Confluence Zone (%) | Max gap between timeframe pivots to merge into one zone | 1.0 |
### 🏦 Institution Hours
| Setting | Description | Default |
|---------|-------------|--------:|
| Enable Institution Hours | Master switch for session gating. Sells and partial exits are never affected. | false |
| Dead Zone Mode | What happens outside the active session. `scout` = entries harder to trigger. `block` = entries disabled. | scout |
| Weekend Mode | Controls behavior on Saturday and Sunday. `scout` = treat full weekend as dead zone (no FULL POWER regardless of session window). `block` = no entries on weekends. `full` = ignore weekend, follow session window normally. | scout |
| Session Start (UTC hour) | UTC hour when full-power trading begins | 7 |
| Session End (UTC hour) | UTC hour when full-power trading ends | 21 |
| Scout: OF Threshold Multiplier | In scout mode, buy threshold is multiplied by this value. 1.4 = 40% stricter. | 1.4 |
| Scout: PTH Delta Floor | In scout mode, minimum delta ratio for PTH tape confirmation is raised to this value | 0.62 |
| Scout: Require Absorption | In scout mode, force absorption detection on even if disabled globally | true |
| Scout: Require Volume | In scout mode, require current candle volume above average × multiplier | true |
| Scout: Volume Multiplier | Volume must be at least this × average to allow entries in dead zone | 1.3 |
### 🔪 Kill Position
| Setting | Description | Default |
|---------|-------------|--------:|
| Enable Kill Position | Emergency hard stop for the full bag, on top of the normal exits. See [Kill Position](#-kill-position-hard-stop). | false |
| Stop Loss Mode | `USD` = close when the unrealized loss reaches Kill Position Loss ($). `PERCENT` = close when price drops Kill Position Loss (%) below your average entry. | USD |
| Kill Position Loss ($) | Loss in USD that closes the bag (USD mode). | 50 |
| Kill Position Loss (%) | Drop below the average entry that closes the bag (PERCENT mode). | 5 |

---
## 🔹 14. The OrderFlow Sidebar
When you enable Orderflow Mode, the sidebar replaces classic TA metrics with live OrderFlow diagnostics. Prices are shown with the order book's own decimals, coin amounts with the exchange's lot size, and percentages with two decimals.
| Label | What it shows |
|-------|---------------|
| 🌊 Signal | Current OB direction: BULLISH / BEARISH / NEUTRAL |
| ⚖️ Imbalance | Normalized imbalance score [-1..+1] in real time |
| 🟢 Buy threshold | GA-calibrated entry threshold (green = imbalance above it) |
| 🔴 Sell threshold | GA-calibrated exit threshold |
| 🧬 GA samples | Collected training candles vs minimum needed. Shows ⛔ when Warmup Sampling is blocking entries. |
| 🧊 Iceberg bid | Detected iceberg orders near best bid |
| 🧊 Iceberg ask | Detected iceberg orders near best ask |
| 🪤 Trap guard | CLEAR / 🐂 Bull trap / 🐻 Bear trap |
| 🔬 PTH trades | Number of real trades captured and their age |
| 📡 Signal Pair | When configured: shows the linked signal pair name in green (e.g., `USDT-BTC ✅`). Tooltip confirms that OB and PTH signals are read from this pair instead of the trading pair. Only visible when Signal Pair is set. |
| 🔄 Rebuy enabled | Whether rebuys are active |
| 🔒 Above guard | WAITING PARTIAL / PARTIAL OK / OFF |
| 📉 Entry if drops | Target price for the next downward re-buy. Shows `target ~price`, `🎯 READY TO FIRE` when price is in zone and all gates clear, or `⏳ IN ZONE · waiting` when in zone but a gate is blocking. Tooltip lists which gates are blocking. |
| 📈 Entry if rises | Target price for the next upward re-buy, or `OFF` when upward re-buys are disabled. Same zone status indicators as Entry if drops. |
| 🏗️ S/R gate | ON with proximity % / OFF |
| 🏗️ S/R zone | Current re-buy count vs max at the active S/R level (e.g. `2/3`). Green = available, red = exhausted. Shows OFF when disabled. |
| 🐋 Absorption | Whether institutional absorption detection is active |
| 💰 Compound | Cumulative PnL offset → effective Trade Size (only when Compound Profits is ON) |
| 🏦 Inst. Hours | FULL POWER / SCOUT / BLOCKED with current UTC hour. Tooltip shows Weekend Mode (Scout / Block / Full) and 🌴 indicator on weekends. Only visible when Institution Hours is ON. |
| 📊 ATR Strength | Current volatility intensity level and live entry-threshold multiplier, e.g. `💀 DEAD ×1.x`. Shows `warming` briefly after enabling, until the baseline is established. Only visible when ATR Strength Classifier is ON. |
| 📉 ROC Filter | `✅ Active \| p1 b3 ≥0.2%` showing configured candle span, lookback bars, and magnitude floor. Only visible when ROC Momentum Filter is ON. |
| 🌀 Chop Guard | `✅ OK · ADX 27.4 / 18` or `⛔ BLOCKING · ADX 14.2 / 18`. Only visible when Chop Guard is ON. |
| 🌊 Partial SELL | Partial sell state for the current bag |
| 🤖 Smart Capital | `ENABLED` / `DISABLED` from your config, or `FIRED` once the hard reduction has triggered |
### 📈 Chart Lines
The chart uses the same line layout as Wick Magic Futures: the trailing, partial and profit lines are pinned to the right of the price scale, S/R levels are drawn across the full chart, and the original colors are kept. In OrderFlow mode the **next OrderFlow re-buy trigger** is also drawn on the chart, so you can see where the next re-entry would fire.

---
## 🔹 15. Real Trade Example – USDT-ETH OrderFlow Mode
The screenshot below shows Wick Magic running the OrderFlow branch on `USDT-ETH` at Binance, 5m candles.
![orderflow-USDT-ETH](https://github.com/user-attachments/assets/41ae9a87-d779-4e15-9c03-709fbab17ccc)
### What happened:
- ✅ S/R confluence zone detected at ~2199 (5m + 4h support cluster, 19 touches)
- 🌊 Imbalance climbed to `0.61` — above the GA-calibrated `buyTh: 0.58`
- 🔬 PTH confirmed: buy delta ratio 0.63, net positive
- 🏗️ Price within 0.8% of the zone (S/R Proximity 1%) → gate passed
- 🟢 Entry executed at 2242
**On the way up:**
- 🌊 OF exit gate fired when `imbNorm: -0.52` crossed below `sellTh: -0.50`
- 🐋 Absorption: tape was selling but price was stable → institutional defense confirmed
- Partial sell executed. Break-even dropped.
**What the sidebar showed at entry time:**
```text
🌊 Signal       BULLISH
⚖️ Imbalance    0.6134
🟢 Buy threshold  0.5801 ✓  (imbalance above threshold)
🧬 GA samples   1031 / 180 ✓
🪤 Trap guard   CLEAR
🔬 PTH trades   1000 (3s ago)
🏗️ S/R gate     ON (±1.0%)
```

---
## 🔹 16. OrderFlow vs Classic Branch
| Feature | Classic (TA) | OrderFlow |
|---------|:------------:|:---------:|
| Entry signal | Heikin Ashi, RSI, WRI, breakouts | Live OB imbalance + PTH tape (optional) |
| DCA | Configurable drop % ladder | Rebuy via OF signal near S/R |
| Self-adapting | No (fixed thresholds) | Yes (GA recalibrates every 4h) |
| Rebuy spacing | Fixed % drop between levels | ATR-derived per timeframe (period, long, daily) or fixed % |
| S/R zone limits | None | Max re-buys per support level |
| Partial sell | HA-candle or grouped legacy | OF exit gate (bearish signal) |
| Dump protection | None | Lowers profit floor during confirmed dumps |
| Trap protection | None | Bull/bear trap detection |
| Institutional detection | None | Absorption pattern recognition |
| S/R gating | None | Multi-timeframe confluence scoring |
| Session gating | None | Institution Hours (scout or block + weekend mode) |
| Cross-pair signals | None | Signal to Pair (read OB/PTH from liquid pair) |
| Auto-compounding | Compound Profits (WM_COMPOUND) | Compound Profits (OF_COMPOUND) |
| Warmup protection | None | Warmup Sampling (blocks entries until GA calibrated) |
| Volatility-aware entries | None | ATR Strength Classifier (5-level intensity multiplier) |
| Momentum-fade protection | None | ROC Acceleration Filter (blocks decelerating entries) |
| Sideways protection | None | Chop Guard (blocks fresh buys while ADX is low) |
| Stuck partial sells | None | Stuck Gate Fallback (TA exit after N candles above target) |
| Hard stop | Kill Position (USD or %) | Kill Position (USD or %) |
| Best for | Trending markets, all pairs | Liquid pairs, BTC/ETH/SOL |
You can also run **both at once**: set Orderflow Mode off with Partial Sell: Orderflow Gate on to use classic TA entries but OF-driven partial exits. This lets you test the exit engine independently before committing to full OrderFlow mode.

---
## 🔹 17. Tips & Best Practices
- **Start with `orderflow_scalp`** on BTC or ETH. These pairs have deep order books and high PTH trade counts (1000+ samples every minute), giving the GA the best training data.
- **Let the GA work on its own.** Calibration has no settings to tune: give a new pair its warmup and let it recalibrate.
- **S/R Proximity at 1%** is the sweet spot for most pairs on 5m. Go to 0.75% for tighter entries on BTC/ETH. Go to 1.5% for lower-liquidity pairs.
- **Watch `🧬 GA samples`** — when you add a new pair for the first time, the GA is in warmup mode using fallback thresholds (0.35 by default). With Warmup Sampling enabled (recommended), entries are blocked entirely until enough samples are collected. Give it time — the first calibrated trade will be much better than a fallback trade. Restarting the bot does not reset progress — samples persist across restarts.
- **Exit: Ignore Side enabled** is recommended for partial sell mode. The OF exit doesn't need a fully bearish orderbook — it just needs the market to not be extreme-bullish. Much more responsive for taking partials on rallies.
- **ATR Strength Classifier and ROC Acceleration Filter are off by default** — turn them on if you find the GA's calibrated threshold alone lets through too many low-conviction entries. ATR Strength is best on pairs that swing between dead-quiet chop and sudden spikes (most altcoins). ROC Acceleration is best on fast-moving pairs where a "bullish enough" imbalance can still be riding a fading candle. Both stack on top of the GA threshold without needing to retune it.
- **Dump Protection stays on** unless you have a specific reason to disable it. It only activates when the orderbook confirms a real dump, so it won't interfere with normal trading. If you find it too aggressive on a specific pair, raise the Dump Protection Floor above the default 0.45% instead of disabling it entirely.
- **Trap guard on by default** — it will occasionally block entries that would have been fine. That's the trade-off. On very liquid pairs like BTC the false positive rate is low.
- **Re-Buy Above: Only After Partial Sell enabled** in both presets — this prevents the bot from raising its average cost before it has demonstrated the position can produce a partial profit. Highly recommended.
- **Auto Spread Timeframe** — on 5m candles, the period ATR is very tight and can produce rapid-fire re-buys close together. Switch to `long` (4h) or `daily` for wider, more structural spacing that respects the pair's real volatility range. Each direction (up/down) can use a different TF — for example, `daily` for downward re-buys (wider safety net) and `long` for upward momentum stacking (tighter to capture moves). The ATR Multiplier applies to both directions and lets you fine-tune from there.
- **Max Re-Buys per S/R Level** — set to 2–3 for most pairs. This prevents the bot from stacking buys at the same support when price is just oscillating. It only kicks in when S/R Confluence is enabled. Partial sells reset the counter, so the bot isn't permanently locked out — just forced to wait for either a genuine move to the next support or a successful partial exit before buying again at the same level.
- **Institution Hours** — if you trade BTC or ETH, try the `orderflow_institutional` preset with scout mode. You'll see fewer trades but higher quality entries anchored to sessions when real volume is on the book. For altcoins with lower liquidity, scout mode with a high threshold multiplier (1.5–1.8) gives you a middle ground. Switch to block mode if you want zero off-hours exposure. **Weekend Mode** defaults to `full` in the institutional preset (weekends follow normal session rules), but you can set it to `scout` (entire weekend uses elevated thresholds) or `block` (no entries on weekends) if you prefer reduced weekend exposure.
- **Compound Profits** — great for long-term compounding on stable pairs like BTC. Start with a conservative Trade Size and let the offset grow over time. Remember that the offset persists across restarts, so if you change your Trade Size significantly, consider resetting the offset to 0 in your config overrides.
- **Same Quote Ratio for Sells** — enable this when using FGI Mimix Scaling. It ensures your partial exits match the sizing logic used on entries, keeping capital allocation consistent even when sentiment-based multipliers shift between entry and exit.
- **Signal to Pair** — if your exchange forces you onto an illiquid base (e.g., USDC-BTC due to MiCA), always set a Signal Pair pointing to the equivalent liquid pair (e.g., USDT-BTC). The difference in order book depth is often 50–100×, which directly impacts the quality of every signal the bot reads. Make sure the signal pair is cycling in Gunbot (added as a pair, buy/sell disabled).
- **Tape on your exchange.** Hyperliquid, AsterDex, Binance, Bybit, Bitget, Kraken, MEXC, Crypto.com, HTX, Coinbase, KuCoin and OKX have their own live tape feed, everything else uses Gunbot's trade history. If an exchange has no tape at all, OrderFlow Mode still works: you'll see `🔬 PTH trades 0 (n/a)` and the GA calibrates on order book data alone.
- **Chop Guard for whipsaw pairs.** If a pair keeps buying in sideways ranges and going nowhere, turn on Chop Guard with the default floor of 18.
- **Kill Position is a disaster stop.** On spot your bag cannot be liquidated; set the loss wide enough that it only catches real crashes.
- **Keep Stuck Gate Fallback on.** It stops a reachable partial sell target from waiting forever for a bearish order book.

---
## 🛍️ Get the Strategy
> 🛒 [Purchase the strategy](https://www.gunbot.com/devcommunity/wickmagic)  
> 🛠 *To run this strategy, you need a valid Gunbot Defi license.* > Upgrade to Defi from Standard License – $190 → 🛒 [Purchase here](https://checkout.gunbot.com/crazymop/promoStandardToDefi)  
> Upgrade to Defi from Pro License – $100 → 🛒 [Purchase here](https://checkout.gunbot.com/crazymop/promoProToDefi)  
> 🔑 Grab Gunbot Defi at [gunbot.com](https://checkout.gunbot.com/crazymop/ultimate)