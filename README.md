# AlphaScope

AlphaScope is a Pine Script v6 strategy for TradingView that detects market regime shifts and trades only when trend strength, volatility, and volume align.

## Strategy Summary

`main.pine` implements an adaptive regime strategy that:

- Uses EMA spread momentum and a Z-score filter to detect directional strength.
- Requires elevated volatility (`ATR / price`) and elevated relative volume (`volume / volume SMA`) to validate trend conditions.
- Enters long on bullish trend regime and short on bearish trend regime.
- Applies ATR-based stop-loss and take-profit levels for each position.
- Supports an optional regular-session filter.

## How It Works

### Regime Detection

A bar is considered trending when all three conditions are true:

- `abs(momentum_z) > momentum_z_threshold`
- `normalized_atr > volatility_threshold`
- `relative_volume > volume_spike_multiplier`

Then direction is determined by momentum sign:

- `momentum_z > 0` -> bullish trend regime
- `momentum_z < 0` -> bearish trend regime

If the above conditions are not met, the script treats the market as ranging.

### Entries and Exits

- Long entry: bullish trend regime and not currently long.
- Short entry: bearish trend regime and not currently short.
- Exits are always maintained with `strategy.exit()`:
  - Long stop: `close - ATR * stop_multiplier`
  - Long take: `close + ATR * take_multiplier`
  - Short stop: `close + ATR * stop_multiplier`
  - Short take: `close - ATR * take_multiplier`

## Inputs

### Momentum

- `Fast Momentum Length` (default `10`)
- `Slow Momentum Length` (default `40`)
- `Momentum Z-Score Lookback` (default `100`)
- `Momentum Z Threshold` (default `0.68`)

### Volatility

- `ATR Length` (default `14`)
- `ATR/Price Vol Threshold` (default `0.004`)

### Volume

- `Volume SMA Length` (default `20`)
- `Volume Spike Multiplier` (default `1.4`)

### Risk Management

- `ATR Stop Multiplier` (default `2.0`)
- `ATR Take-Profit Multiplier` (default `3.0`)

### Session Filter

- `Use Regular Session Filter?` (default `false`)
- `Session` (default `0930-1600`)

## Visuals and Alerts

The strategy includes:

- Regime-colored chart background:
  - Bullish trend -> green tint
  - Bearish trend -> red tint
  - Range -> gray tint
- Fast and slow EMA overlays
- Hidden debug plots for momentum Z-score, normalized ATR, and relative volume
- Alert messages for bull and bear entry conditions

## File Structure

- `main.pine`: TradingView Pine Script strategy code.
- `README.md`: Project documentation.

## Usage (TradingView)

1. Open TradingView and go to Pine Editor.
2. Paste the contents of `main.pine`.
3. Click `Add to chart`.
4. Open strategy settings and tune inputs for your symbol/timeframe.
5. Use `Strategy Tester` to evaluate performance.
6. Create alerts if needed from script alert conditions.

## Notes

- This script is intended for research and backtesting.
- Performance depends heavily on market, timeframe, and parameter selection.
- Always validate with out-of-sample testing and risk controls before live use.

## License

The script header indicates Mozilla Public License 2.0 (MPL-2.0).
