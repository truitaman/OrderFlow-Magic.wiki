---
id: orderflow
sidebar_label: OrderFlow Magic
title: Wick Magic – OrderFlow Branch
---

# 🌊 Wick Magic – OrderFlow Branch
**Entries driven by real market pressure. Not candles. Not RSI. The actual order book.**
_Read what institutions are doing. Trade alongside them._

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

---

## 🔹 2. The Machine Learning Engine

One of the most powerful parts of the OrderFlow Magic is that it **calibrates itself autoMagically** using a custom Genetic Algorithm (GA).

### What is a Genetic Algorithm?
A genetic algorithm mimics evolution. Instead of hard-coding "buy when imbalance > 0.35", the algorithm:

1. Creates a **population of candidate thresholds** (e.g., 60 random buy/sell threshold pairs)
2. Tests each candidate against the last 200–2000 real candle samples for this specific pair
3. **Scores each candidate** — did it correctly predict the next candle direction?
4. **Selects the best performers**, breeds them (crossover + mutation), and runs again
5. After 220 generations, the best-performing threshold pair becomes the live trading threshold

This means on USDT-ETH the GA might settle on `buyTh: 0.52` while on USDT-BTC it settles on `buyTh: 0.38` — because the two markets behave differently. No manual tuning needed.

### Continuous Adaptation
The GA recalibrates every 4 hours by default. If market volatility changes significantly (ATR regime change), it recalibrates immediately. Your thresholds are always tracking current market conditions.

**What you see in the sidebar:**
- `🧬 GA samples` — how many candles have been collected for training (needs 200 minimum)
- `🟢 Buy threshold` — the GA's current calibrated buy level
- `🔴 Sell threshold` — the GA's current calibrated sell level
- Turns green when the live imbalance is crossing the threshold

### Combined Imbalance
The GA trains on **combined imbalance** — a weighted blend of:
- The live order book imbalance (what is sitting there right now)
- The PTH delta (what trades actually executed in the last 90 seconds)

This makes the GA's training data richer than pure order-book snapshots, as it captures the distinction between passive liquidity and active aggression.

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
A level becomes a **confluence zone** when pivots from two or more timeframes agree within the `S/R Confluence Zone (%)` distance. A 5m pivot at 2260 and a 4h pivot at 2263 with a 1% confluence zone = one strong zone at 2261.5.

### The Proximity Gate
When `S/R Confluence` is enabled, Wick Magic only allows entries when the price is within `S/R Proximity (%)` of a confirmed zone. This prevents buying in no-man 's-land between levels.

**Practical example:**
> ETH is at 2242. There is a 4h support zone at 2233 and a daily support at 2230, creating a confluence zone at ~2231. Price is 0.5% above the zone. With `SR_PROXIMITY_PCT: 1%`, the bot is ready to enter. The OF signal fires bullish → **entry executed at a real support level, not random**.

This is what separates a meaningful entry from a noise trade.

---

## 🔹 4. Bull & Bear Trap Detection

Markets sometimes fake a move to shake out traders before reversing. A **bull trap** is a sharp push upward that quickly reverses. A **bear trap** is a sudden drop that quickly bounces back.

Wick Magic cross-checks the order book shape against the actual trade tape to detect when a price move looks suspicious — when what the book shows and what's actually trading don't match. If a bull trap is detected, the entry is blocked. If a bear trap is detected, the rebuy is blocked.

You'll see `🪤 Trap guard: CLEAR` or `🐻 Bear trap` live in the sidebar. This protection is on by default.

This runs automatically when `ORDERFLOW_TRAP_GUARD` is active (default: on). You'll see `🪤 Trap guard: CLEAR` or `🐻 Bear trap` in the sidebar in real time.

---

## 🔹 5. Institutional Absorption

When large players (institutions, market makers) are defending a price level, they absorb incoming sell pressure without allowing the price to drop. This shows up as:
- High sell volume on tape
- Price barely moving
- Strong bid side holding in the order book

Wick Magic detects this pattern and uses it as **extra confirmation** for entries. When `INST_ABSOR` is enabled, a bearish tape signal is not enough to block entry if the data shows institutional buyers are absorbing the selling.

Best used on major pairs (BTC, ETH, SOL) where institutional participation is real.

---

## 🔹 6. OrderFlow Presets

Two pre-tuned profiles for the OrderFlow branch:

### `orderflow_scalp`
Fast entries. 5m candles. Designed for 24/7 operation on liquid pairs.
- `BUY_COOLDOWN: 2` (10 min between rebuys on 5m)
- Tight trailing, tight targets
- No institution hours gating (runs around the clock)
- Absorption detection off (speed over precision)
- `REBUY_ABOVE_AFTER_PARTIAL: true` — won't stack above cost until it's proven it can take a partial profit

### `orderflow_institutional`
Slower, higher-conviction entries. 15m candles. Designed for quality setups during active hours.
- `BUY_COOLDOWN: 3` (45 min between rebuys on 15m)
- Institution hours gating active (7am–9pm UTC)
- Absorption detection on
- Wider trailing range, higher profit targets
- `REBUY_ABOVE_AFTER_PARTIAL: true`

---

## 🔹 7. OrderFlow Settings Reference

### 🌊 Core OrderFlow

| Setting | Description | Default |
|---------|-------------|--------:|
| Enable Orderflow Mode | Master switch. All entries and rebuys driven by live OB imbalance and tape. Legacy DCA disabled. | false |
| PTH Tape Confirmation | Checks delta ratio, net delta and price drift from the last 90 seconds of real trades | true |
| Institutional Absorption | Detect large players defending levels by absorbing sell pressure | false |
| Trap Guard | Block entries on bull traps and rebuys on bear traps | true |
| Exit: Ignore Side | Allow OF-driven partial sells without needing a bearish OB signal | false |
| OF Partial Sell Only | Force OF-signal partial exits even on classic-entry pairs (`USE_ORDERFLOW: false`) | false |

### 🧬 Calibration (Genetic Algorithm)

| Setting | Description | Default |
|---------|-------------|--------:|
| Enable Calibration | Let the GA auto-tune buy/sell thresholds to this pair | true |
| Recalibrate Every (hours) | Hours between full recalibrations | 4 |
| Min Training Samples | Candles needed before the GA runs for the first time | 200 |
| Max Training Samples | Maximum candle history the GA uses (older data dropped) | 1000 |
| ATR Regime Delta (%) | If ATR shifts this much from baseline, force immediate recalibration | 0.5 |
| GA Population | Candidate threshold pairs per generation | 60 |
| GA Generations | Breeding cycles per calibration run | 220 |
| Buy Threshold Fallback | Threshold used before the GA has enough data | 0.35 |
| Sell Threshold Fallback | Sell threshold fallback | -0.35 |
| Buy Threshold Max | Hard cap on how high the GA can push the buy threshold | 0.65 |
| Sell Threshold Min | Hard floor on how low the GA can push the sell threshold | -0.65 |

### 🔄 Rebuy Settings

| Setting | Description | Default |
|---------|-------------|--------:|
| Allow Orderflow Re-Buy | Allow additional buys when holding a bag, if signal is bullish | true |
| Re-Buy Below Last Buy (%) | Min % below last buy price before a rebuy is allowed | 0.35 |
| Re-Buy Down: ATR Auto Spread | Compute downward spread from ATR instead of fixed % | false |
| Re-Buy Above Last Buy (%) | Allow rebuy above last buy for momentum stacking (0 = disabled) | 0 |
| Re-Buy Up: ATR Auto Spread | Compute upward spread from ATR | false |
| Re-Buy Above: Only After Partial | Block upward rebuys until the position has taken at least one partial profit | false |
| Re-Buy: Ignore Side | Allow rebuy without requiring bullish OB signal (price level only) | false |

### 🏗️ Support & Resistance

| Setting | Description | Default |
|---------|-------------|--------:|
| S/R Confluence | Enable multi-timeframe pivot detection and confluence scoring | true |
| S/R Proximity (%) | Max distance from a S/R zone to allow entry | 1.0 |
| S/R Confluence Zone (%) | Max gap between timeframe pivots to merge into one zone | 1.0 |

### 🧊 Iceberg Detection

| Setting | Description | Default |
|---------|-------------|--------:|
| Iceberg Confirmation | Require hidden large bid orders near best bid for entry | false |
| Iceberg Volume Threshold (%) | Top percentile of OB volume that qualifies as iceberg | 0.005 |
| Iceberg Min Levels | Minimum number of iceberg levels required | 1 |
| Iceberg Near Best Bid (%) | How close to best bid an iceberg must be to count | 0.15 |

---

## 🔹 8. The OrderFlow Sidebar

When `USE_ORDERFLOW: true`, the sidebar replaces classic TA metrics with live OrderFlow diagnostics:

| Label | What it shows |
|-------|---------------|
| 🌊 Signal | Current OB direction: BULLISH / BEARISH / NEUTRAL |
| ⚖️ Imbalance | Normalized imbalance score [-1..+1] in real time |
| 🟢 Buy threshold | GA-calibrated entry threshold (green = imbalance above it) |
| 🔴 Sell threshold | GA-calibrated exit threshold |
| 🧬 GA samples | Collected training candles vs minimum needed |
| 🧊 Iceberg bid | Detected iceberg orders near best bid |
| 🧊 Iceberg ask | Detected iceberg orders near best ask |
| 🪤 Trap guard | CLEAR / 🐂 Bull trap / 🐻 Bear trap |
| 🔬 PTH trades | Number of real trades captured and their age |
| 🔄 Rebuy enabled | Whether rebuys are active |
| 🔒 Above guard | WAITING PARTIAL / PARTIAL OK / OFF |
| 📐 Rebuy spread | `🤖 AUTO x.xxx%` or `📐 MANUAL ↓x% ↑x%` |
| 🏗️ S/R gate | ON with proximity % / OFF |
| 🐋 Absorption | Whether institutional absorption detection is active |

---

## 🔹 9. Real Trade Example – USDT-ETH OrderFlow Mode

The screenshot below shows Wick Magic running the OrderFlow branch on `USDT-ETH` at Binance, 5m candles.

![orderflow-USDT-ETH](https://github.com/user-attachments/assets/41ae9a87-d779-4e15-9c03-709fbab17ccc)

### What happened:
- ✅ S/R confluence zone detected at ~2199 (5m + 4h support cluster, 19 touches)
- 🌊 Imbalance climbed to `0.61` — above the GA-calibrated `buyTh: 0.58`
- 🔬 PTH confirmed: buy delta ratio 0.63, net positive
- 🏗️ Price within 0.8% of the zone (SR_PROXIMITY 1%) → gate passed
- 🟢 Entry executed at 2242

**On the way up:**
- 🌊 OF exit gate fired when `imbNorm: -0.52` crossed below `sellTh: -0.50`
- 🐋 Absorption: tape was selling but price was stable → institutional defense confirmed
- Partial sell executed. Break-even dropped.

**What the sidebar showed at entry time:**
```
🌊 Signal       BULLISH
⚖️ Imbalance    0.6134
🟢 Buy threshold  0.5801 ✓  (imbalance above threshold)
🧬 GA samples   1031 / 200 ✓
🪤 Trap guard   CLEAR
🔬 PTH trades   1000 (3s ago)
🏗️ S/R gate     ON (±1.0%)
```

---

## 🔹 10. OrderFlow vs Classic Branch

| Feature | Classic (TA) | OrderFlow |
|---------|:------------:|:---------:|
| Entry signal | Heikin Ashi, RSI, WRI, breakouts | Live OB imbalance + PTH tape |
| DCA | Configurable drop % ladder | Rebuy via OF signal near S/R |
| Self-adapting | No (fixed thresholds) | Yes (GA recalibrates every 4h) |
| Partial sell | HA-candle or grouped legacy | OF exit gate (bearish signal) |
| Trap protection | None | Bull/bear trap detection |
| Institutional detection | None | Absorption pattern recognition |
| S/R gating | None | Multi-timeframe confluence scoring |
| Best for | Trending markets, all pairs | Liquid pairs, BTC/ETH/SOL |

You can also run **both at once**: set `USE_ORDERFLOW: false` with `PARTIAL_SELL_OF_ONLY: true` to use classic TA entries but OF-driven partial exits. This lets you test the exit engine independently before committing to full OrderFlow mode.

---

## 🔹 11. Tips & Best Practices

- **Start with `orderflow_scalp`** on BTC or ETH. These pairs have deep order books and high PTH trade counts (1000+ samples every minute), giving the GA the best training data.
- **Don't touch the GA params** until you understand why. The defaults (pop 60, gens 220, 200 min samples) are tuned to balance speed vs accuracy. Increasing gens improves calibration but takes longer.
- **S/R proximity at 1%** is the sweet spot for most pairs on 5m. Go to 0.75% for tighter entries on BTC/ETH. Go to 1.5% for lower-liquidity pairs.
- **Watch `🧬 GA samples`** — for the first few hours after deployment, the GA is in warmup mode using fallback thresholds (0.35 by default). Give it time to collect 200+ candles before judging signal quality.
- **`ORDERFLOW_EXIT_IGNORE_SIDE: true`** is recommended for partial sell mode. The OF exit doesn't need a fully bearish orderbook — it just needs the market to not be extreme-bullish. Much more responsive for taking partials on rallies.
- **Trap guard on by default** — it will occasionally block entries that would have been fine. That's the trade-off. On very liquid pairs like BTC the false positive rate is low.
- **`REBUY_ABOVE_AFTER_PARTIAL: true`** in both presets — this prevents the bot from raising its average cost before it has demonstrated the position can produce a partial profit. Highly recommended.

---

## 🛍️ Get the Strategy

> 🛒 [Purchase the strategy](https://www.gunbot.com/devcommunity/wickmagic)  
> 🛠 *To run this strategy, you need a valid Gunbot Defi license.*  
> Upgrade to Defi from Standard License – $190 → 🛒 [Purchase here](https://checkout.gunbot.com/crazymop/promoStandardToDefi)  
> Upgrade to Defi from Pro License – $100 → 🛒 [Purchase here](https://checkout.gunbot.com/crazymop/promoProToDefi)  
> 🔑 Grab Gunbot Defi at [gunbot.com](https://checkout.gunbot.com/crazymop/ultimate)

