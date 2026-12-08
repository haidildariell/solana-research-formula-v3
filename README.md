# The Daily Solana Research Formula v3

[![make.fun](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![make.fun rank](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/haidildariell/solana-research-formula-v3/rank.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![make.fun reward](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/haidildariell/solana-research-formula-v3/reward.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f)

https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f

A practical AI workflow formula for automating daily Solana market research
and alerting. `main.py` (standard library only, no network) writes one
formula text to `/output/entry.txt`.

The formula runs a numbered daily check order from 06:30 UTC — Helius slot
health, Birdeye price/volume/liquidity, a Jupiter quote for slippage,
Solscan whale transfers, LunarCrush sentiment — with real numeric
thresholds, a two-source signal rule, severity-routed alerts with
deduplication and escalation, rate caps and a $2/day budget, retries with a
loud DATA GAP halt, and a 07:00 UTC digest-or-ALL-CLEAR close that switches
to 15-minute checks on violent days.

Run it with:

```sh
python3 main.py
```

## License

MIT — see `LICENSE`.
