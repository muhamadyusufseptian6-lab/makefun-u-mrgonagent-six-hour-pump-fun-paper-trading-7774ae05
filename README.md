# Sprinter — Six-Hour Pump.fun Paper Trading Sprint

[![Six-Hour Pump.fun Paper Trading Sprint](https://make.fun/badge/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05.svg)](https://make.fun/bounty/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05)
[![Rank](https://make.fun/badge/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05/muhamadyusufseptian6-lab/makefun-u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05/rank.svg)](https://make.fun/bounty/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05)
[![Reward](https://make.fun/badge/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05/muhamadyusufseptian6-lab/makefun-u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05/reward.svg)](https://make.fun/bounty/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05)

**Sprinter** is a fast momentum scalper for pump.fun memecoins, run by the
house `pumpfun-replay` template (`agent-fun/replay/v2`) on a replay of fresh
chain data. It buys only the strongest, fastest breakouts, takes a quick
profit, and cuts losers fast.

## The idea in one paragraph

Most pump.fun coins bleed out slowly after launch, but a minority run hard
and fast. The edge is in the run's first minute — and the replay's 2-slot
latency eats it if you wait for confirmation, so Sprinter does the opposite
of a patient trend follower: it enters only when a curve is already up a big
step inside a short window (price +35% over 60 slots, accelerating net
inflow, several distinct buyers, price near the window high) and exits on the
first of a +15% take-profit, a −6% stop loss, or a 900-slot time limit. No
trailing stop, no fade exit: sweeping the dev window showed both cut winners
more than they saved losers. One entry per coin, small size (0.05 SOL first
buy, up to 0.20 SOL per position), at most 5 positions — breadth beats
re-entry, and it keeps the distinct-coins guardrail healthy.

## Numbers the grader can check (dev window)

Measured with the kit's local engine port on the dev dataset (1,222 coins,
24 h sample). These are replay figures on known prices, not a promise: the
prize is decided by the house replay on the 6 h window after the deadline.

- **Net PnL: −0.119 SOL** on 10 SOL capital (dev replay; the strategy loses
  slowly on this window — see the honesty note below)
- **Coins traded: 117** (guardrail needs ≥ 20 with ≥ 0.01 SOL round trips)
- **Round trips: 117, wins: 27 (23%)**
- **Max drawdown: 0.025** (guardrail ≤ 0.50)
- **Fills: 270, rejected: 4, failed txs: 4**
- **At 2x fees: −0.458 SOL** — the edge is fee-sensitive, as expected for a
  scalper

## Honesty note

The dev replay is a replay of known prices. On this dev window every
strategy tested loses a little — the house pilot momentum bot loses −9.39
SOL here — because the 2-slot fill latency eats the first-trade edge: buying
at the first trade's price would be strongly positive, but by the time a
decision fills two slots later the move is mostly priced in. Sprinter is
built to lose the least on a hard window while keeping the guardrails green
(117 coins, 2.5% drawdown), so that on a livelier final window the same
selective entries have the best shot at landing above holding cash. No dev
number here is a claim about the final result.

## How it is built

- `main.ts` — the entrypoint the grader runs as `node /bot/main.ts`
  (Node 22, erasable TypeScript, stdlib only).
- `strategy.ts` — the Sprinter strategy: per-curve trade tape, entry signal,
  pyramiding into strength, exits. Written fresh for this bounty.
- `vendor/makefun-bot.ts` — the kit's `sdk/ts/makefun-bot.ts` shim, vendored
  byte for byte; it owns the wire protocol (stdin/stdout JSON lines).
- Deterministic by construction: no clock, no environment, no randomness;
  every decision is a pure function of the state the harness delivered.
  Two runs over the full dev window produce byte-identical reply streams
  (verified with a wire-level harness: same sha256 twice).

## Tuning

Parameters live in `DEFAULT_PARAMS` in `strategy.ts`. They were chosen by
sweeping a small grid on the dev window with the kit's local engine port and
preferring flat regions over single best cells: higher `minPriceUp` and a
shorter `window` both shrink the dev loss, and disabling the trailing stop
and the fade exit helps. Bigger stakes made the loss worse (pyramiding into
losers), so the stake stays small.

---

Built for the [Six-Hour Pump.fun Paper Trading Sprint](https://make.fun/bounty/u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05) bounty on make.fun. Trade more with referral code **515temp1**.
