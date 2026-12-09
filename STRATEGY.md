# Strategy: Regime-Gated Momentum Keeper

The score is **final BTC × (1 − worst drawdown)**, and the bot starts with the very asset it is
scored in: BTC. Every position is therefore a loan taken against the score itself — it only pays
if the asset beats BTC by more than the 0.6% round-trip fee and the drawdown it drags along. The
final window is three unseen days, so the bot is built to keep BTC in the regimes where alts
bleed against it, and to be invested only while a trend is actually paying.

## Rules the bot follows

1. **Regime gate (z-test).** An asset is tradable only while its trailing return over the last
   n = min(96, bars seen) bars beats **0.25 × σ₁ × √n**, where σ₁ is the sample standard
   deviation of its own bar returns — the threshold clamped to [+0.25%, +1.5%], and n at least
   32. At the practice window's volatility this reproduces v1's fixed gate (+0.5% over 24 h);
   what changes is the generalisation: a quiet, steady trend can qualify from bar 32 instead of
   waiting out a full day (v1's first practice fill was at step 120 for exactly this reason),
   and a wild asset must prove proportionally more. A falling asset never passes at any
   volatility, because the trailing return itself must be positive and large. Below the gate,
   the answer is always hold: BTC is kept, no fee is paid, and the equity curve stays flat
   instead of following an alt down.
2. **Momentum entry (8 h).** Inside the regime, buy **100% of total holdings** of an asset whose
   trailing 32-bar return exceeds **+1.5%** — far enough past the 0.6% round-trip fee that a
   signal must be a real move, not noise. One position at a time: full concentration, chosen
   for the prize structure (see "Why these numbers").
3. **Hysteresis.** After any exit, the same asset cannot re-enter for **4 bars**, and the exit
   threshold (−1.5% momentum) mirrors the entry threshold (+1.5%), so sideways chop
   cannot churn the account through the fee.
4. **Defence.** A held position is sold in full when its 32-bar momentum falls under **−1.5%**,
   or when its close drops **2.5%** under the highest close since entry (trailing stop),
   whichever comes first. Stops are read off closes: the feed's high/low are the widest the
   BTC ratio could have been inside the candle, not traded prices.
5. **Endgame.** No new buys in the last **8 steps**. A position still in its trend is held to
   the end on purpose: the forced closing sale charges the same 0.3% as any sell, so flattening
   early would only surrender the trend.
6. **Insurance trade.** One filled trade of the bot's own is the bar for any prize. If nothing
   has filled by **step 280**, the bot buys 20% of holdings of the strongest asset and sells it
   as soon as the fill is confirmed, resending the sell while it has not filled — a minimum-size
   round trip that guarantees eligibility at a cost of about 0.12% of equity in the worst flat
   case. It is taken as late as the fill mechanics allow, so a genuine trade anywhere earlier
   in the window makes it unnecessary, and a rejected sell cannot strand the position into the
   forced closing sale.

## Why these numbers

The parameters were chosen on plateaus, not peaks: the same configuration family was scored on
the practice window, on the practice window reversed in time (a synthetic downtrend), and on
hundreds of block-bootstrapped 3-day windows with up, flat and down drifts, always as paired
comparisons on identical windows. The regime gate is what moves the down-regime result (median
score ≈ 0.97 in a −6%-per-day drift, vs ≈ 0.94 ungated). The z-form of the gate was adopted in
v2 after a paired ablation (200 windows per regime): against v1's fixed 96-bar gate it gained
+0.05 of median score in +6%-per-day windows and +0.02 in +3% windows — the early-trend capture
the fixed warmup was surrendering — while costing only ≈0.003 of median in flat and down
windows, inside the noise floor. The gate coefficient 0.25 sits on a measured plateau
(0.25–0.50 gave near-identical regime medians). The +1.5% entry keeps the flat-regime fee bleed
near zero (median ≈ 0.99 in driftless chop). Concentration was re-decided for v4 on the statistic
the prize structure actually rewards. Only the top 3 of ~5,100 entries are paid, so the payoff is
a step function of rank and the score distribution's upper tail — not its median — is what earns.
An earlier version of this note rejected the single 100% position on median cost in flat/down
regimes; three independent model reviews of that reasoning all flagged the same error (in flat
and down windows every variant of this design finishes below the ≈0.998 passive cluster, so
median differences there are worth exactly $0), and re-measurement on tail statistics confirmed
them: against two 50% positions, the single 100% position wins every upper-tail statistic in
rising regimes (up +6%/day, 200 paired windows: median 1.238 vs 1.161, p90 1.312 vs 1.281,
p99 1.390 vs 1.359, P(score > 1.30) 14% vs 8%; up +3%/day likewise), at a cost of −0.014 flat /
−0.023 down median in regimes that pay nothing. A 40% variant (higher floor, thinner tail) and
a staged-entry variant (25% + confirmation add) were also built and measured; the staged entry's
up-tail collapsed (p90 1.225, P(>1.30) 0%), and the 40% variant's floor gains sit in the same
pay-nothing region. v4 therefore ships the tail-maximal endpoint of the measured frontier.
v5 changes exactly one number on top of v4: the momentum exit, from −0.4% to −1.5%. The
asymmetry was the design's whipsaw engine — the trailing stop already caps any single
episode's give-back at 2.5%, so the tight signal exit's reliable effect was turnover (fees
plus re-entry lag). The change was proposed in an external design review and accepted only
after a pre-registered paired measurement at ten times the earlier sample (2,000 windows
per regime, including up→down and down→up transition windows): flat-regime median 0.985 →
1.012 (paired win rate 66.5%), +3%/day median 1.102 → 1.124, and the +6%/day tail — the
regime the prize is won in — unchanged (median 1.233 → 1.234, p99 1.399 → 1.401,
P(> 1.30) 16.6% → 16.7%), with mean filled trades in flat windows falling from 9.1 to 4.1.
Two sibling proposals from the same reviews (a volatility-scaled trailing stop and a
gate-close liquidation trigger) were measured in the same run and rejected: neither moved
the tail, and the liquidation trigger raised turnover everywhere.

## The mirror

Percentages in this game are of *total holdings at the moment of the decision*, and fills land
one candle later at that candle's open. The bot therefore mirrors the replay's ledger in exact
integers (pBTC): BTC balance, quantities, pending orders and fill prices, with a fill confirmed
when the asset's next line arrives exactly one step after the decision. Every answer is a pure
function of the lines read so far — no clock, no randomness — so the two grading runs agree
line for line.
