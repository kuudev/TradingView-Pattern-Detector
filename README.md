# TradingView Chart Pattern Detector

A Pine Script indicator that automatically detects chart patterns and calculates target prices.

## Features

### Currently Supported Patterns (Phase 1)
| Pattern | Type | Target Calculation |
|---------|------|-------------------|
| Double Top | Bearish | Neckline - Pattern Height |
| Double Bottom | Bullish | Neckline + Pattern Height |
| Head & Shoulders | Bearish | Neckline - (Head Height * 79%) |
| Inverse Head & Shoulders | Bullish | Neckline + (Head Depth * 79%) |
| Symmetric Triangle | Neutral | Base Width * 75% from breakout |

### Output
- Top 2 most likely patterns with confidence scores
- Target price for each pattern
- Visual pattern lines and necklines on chart

## Installation

1. Open TradingView and go to any chart
2. Click "Pine Editor" at the bottom
3. Delete any existing code
4. Copy and paste the contents of `PatternDetector.pine`
5. Click "Add to Chart"

## Settings

### Pivot Settings
- **Pivot Left Bars**: Number of bars to look left for pivot detection (default: 5)
- **Pivot Right Bars**: Number of bars to look right for pivot confirmation (default: 5)

### Pattern Settings
- **Pattern Tolerance %**: How much variance allowed in pattern symmetry (default: 3%)
- **Min Pattern Bars**: Minimum bars for valid pattern (default: 10)
- **Max Pattern Bars**: Maximum bars for valid pattern (default: 100)

### Display Options
- Toggle individual pattern types
- Show/hide target prices
- Show/hide pivot points for debugging

## How It Works

```
1. Pivot Detection
   - Uses ta.pivothigh() and ta.pivotlow() to find swing points
   - Stores recent pivots in arrays for pattern matching

2. Pattern Matching
   - Analyzes pivot relationships (heights, distances, symmetry)
   - Calculates confidence score based on:
     - Pattern symmetry
     - Price proximity to breakout levels
     - Valid bar span

3. Target Calculation
   - Based on classical technical analysis rules
   - Uses Fibonacci ratios (62-79%, 127-162%)
```

## Confidence Score

| Score | Meaning |
|-------|---------|
| 30-50% | Pattern forming, early stage |
| 50-70% | Pattern likely, approaching confirmation |
| 70-90% | High confidence, near breakout |
| 90%+ | Pattern confirmed |

## Roadmap

### Phase 2 (Planned)
- [ ] Ascending Triangle
- [ ] Descending Triangle
- [ ] Rising Wedge
- [ ] Falling Wedge
- [ ] Cup & Handle

### Phase 3 (Planned)
- [ ] Gartley Pattern
- [ ] Butterfly Pattern
- [ ] AB=CD Pattern
- [ ] Flags & Pennants
- [ ] Rectangle Channel

## Alerts

The indicator includes pre-built alert conditions:
- Double Top Detected (>70% confidence)
- Double Bottom Detected (>70% confidence)
- Head & Shoulders Detected (>70% confidence)
- Inverse H&S Detected (>70% confidence)
- Triangle Detected (>70% confidence)

To set up alerts:
1. Right-click on chart > "Add Alert"
2. Condition: Select "Chart Pattern Detector"
3. Choose the pattern alert you want
4. Configure notification method

## Limitations

- Pattern detection runs on bar close (not real-time within bar)
- Limited to patterns visible within chart timeframe
- Pine Script limitations on complex calculations
- Best used with higher timeframes (1H, 4H, Daily)

## Tips for Best Results

1. **Timeframe**: Use 1H or higher for more reliable patterns
2. **Adjust Tolerance**: Increase tolerance % for volatile assets
3. **Pivot Bars**: Increase for longer-term patterns, decrease for shorter-term
4. **Confirmation**: Wait for breakout + volume confirmation before trading

## License

MIT License - Free to use and modify
