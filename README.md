# Portfolio honesty report

A reporting tool for Indian retail investors — reads stock and mutual fund data together, and surfaces what the numbers mean. Not what you'd like them to mean.

**Live demo:** https://muzz909.github.io/portfolio-honesty/

## What this is

Most retail investment apps show you returns without context. You can't honestly answer "how's your investing going?" because:

- Individual trades show green, but the overall portfolio stays red
- Fees and hidden costs are scattered across menus
- Behavioral patterns (disposition effect, averaging down, SIP pausing) are invisible
- There's no benchmark to tell you whether your return is good, bad, or average

This tool does the opposite. One report, five sections, honest readings.

## What it shows

1. **Unified portfolio XIRR** — one true annualised return across stocks and mutual funds, computed from actual cashflow dates. Compared to Nifty 50 and FD rates.
2. **Stocks breakdown** — banked vs paper, winner/loser ROI, averaging-down detection.
3. **Mutual funds breakdown** — per-fund table, Direct vs Regular plan detection with rupee drag, SIP pause detection.
4. **Behavioral patterns** — disposition effect, averaging down, SIP discipline — named and measured.
5. **Hidden costs** — trading charges + MF expense ratios + estimated tax + avoidable costs, totalled in one honest number.

## Demo personas

Three simulated investor portfolios, each telling a different story:

- **Priya** — overtrader with Regular-plan mutual funds (hidden cost drag ~₹1,100/yr)
- **Rohan** — conviction investor concentrated in two losers, picked good funds but paused SIPs during market dip
- **Ananya** — disciplined compounder, Direct plans, SIPs never paused — the only profitable persona

## Stack

- Vanilla HTML / CSS / JavaScript (no framework)
- [Chart.js](https://www.chartjs.org/) for the behavioral chart
- [PapaParse](https://www.papaparse.com/) for CSV parsing
- Typography: IBM Plex Sans + IBM Plex Mono

## File structure

```
├── index.html     # Landing page with the story
├── report.html    # The actual tool (persona picker + report)
└── README.md
```

Open `index.html` locally to see the landing page. Click "Open the report" to try the tool.

## Why this exists

I started building this as a personal tool when my friends kept asking "how's your investing going?" and I couldn't honestly answer. Rebuilt it as a sample showcase to demonstrate product thinking around honesty-first wealth reporting — specifically what a wealth app looks like when it's designed to serve the user, not the broker.

## Author

**Muzaina Tauqeer** — [github.com/Muzz909](https://github.com/Muzz909)

Interested in product roles in fintech and AI.

## License

MIT. Demo data is simulated for illustration — not real portfolio data.
