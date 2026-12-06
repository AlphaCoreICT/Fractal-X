# FRACTAL X

A TradingView indicator (Pine Script v6) for ICT/SMC traders. It projects higher-timeframe (HTF) candles beside your chart and marks the C1 → C2 → C3 → C4 model as it forms: liquidity sweeps, CISD, protected swings, entry zones and SMT divergence.

> For educational use only. Not financial advice.

## Features

- **HTF candle projection** with a live countdown timer, plus up to three extra side-by-side timeframes (HTF 2, 3, 4)
- **Liquidity sweeps**: C2 sweeping the C1 high or low, with confirmation on close
- **CISD**: change in state of delivery, drawn from the opposing candle run
- **IC-CISD (protected swings)**: new swing marks after the reversal CISD, greyed out once taken
- **T-Spot entry zones** for C3 and C4, with invalidation labels (`xC2`, `xC4`)
- **Formation liquidity** lines that stop when mitigated
- **Previous EQ** levels on the chart and on the HTF projection
- **SMT divergence** against correlated symbols, with leader labels
- **Standard deviation projections** (optional, off by default)
- **Quarterly Theory fractals**: 22.5m micro cycle, 90m cycle and 6H sessions
- **Alerts** for Candle 2, Candle 4, early CISD, SMT and protected swings

## Installation

1. Open TradingView and open the **Pine Editor** at the bottom of the chart.
2. Create a new indicator and paste in the contents of the script file.
3. Click **Save**, then **Add to chart**.

## Usage

Open the indicator settings and pick a **Fractal** mode. The default, `Automatic`, maps your chart timeframe to an HTF:

| Chart | HTF |
|-------|-----|
| 1m | 15m |
| 3m | 30m |
| 5m | 1H |
| 15m / 30m | 4H |
| 1H | 1D |
| 90m | 6H |
| 2H | 1D |
| 4H | 1W |
| 1D | 1M |
| 1W | 3M |
| 1M | 12M |

Other modes: `Quarterly`, `Custom`, or a fixed pair such as `5m-1H` or `15m-4H`.

If the chart timeframe has no mapping in the selected mode, nothing is drawn. Switch to `Custom` and choose your own HTF.

### Key settings

| Setting | What it does |
|---------|--------------|
| Fractal | Chooses the chart and HTF pairing |
| Bias | Show both directions, only bullish or only bearish setups |
| History | How many older setups stay on the chart |
| Show Sweeps / Show CISD / Entry Zone | Toggle each model layer |
| SMT | Divergence check against correlated symbols |
| Calculate on Bar Close | Runs live detection only when a bar closes (faster) |
| Calculation Lookback | Limits heavy tracking to recent bars for quicker loading |

### SMT symbols

In `Automatic` mode the script picks comparison symbols based on your chart:

- Indices: ES, NQ, YM, RTY and their micros
- Forex: EURUSD, GBPUSD, AUDUSD, USDJPY with correlated pairs and USDX
- Gold: silver, XAUEUR, USDX
- Crypto: BTC, ETH, SOL, total market cap
- Oil: WTI/Brent complex and USDCAD

Use `Manual` mode to set your own symbols.

### Alerts

1. Right-click the indicator name (or use the three dots) and choose **Add alert**.
2. Set the condition to **Any alert() function call**.
3. Click **Create**.

Alerts keep the settings they were created with. After changing settings, create the alert again.

## Performance tips

- Turn **SMT** off if the chart loads slowly. It requests extra symbol data.
- Keep **HTF 2/3/4**, **Projections** and a high **History** value off unless you need them.
- Keep **Calculate on Bar Close** on.

## Troubleshooting

- **Indicator is on but nothing is drawn:** the chart timeframe does not fit the selected Fractal mode. Choose another mode or use `Custom`.
- **Setups missing on a high HTF:** raise **Calculation Lookback**, since a single HTF candle can span many bars.
- **Old settings stuck after an update:** remove the indicator and add it again.
