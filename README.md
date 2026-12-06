# AI Market Intelligence Tools

Independent builder projects for tracking how US AI stocks transmit sentiment into crypto AI tokens — with every claim verified against primary sources before publishing. No buy/sell advice, no price targets, no leverage.

## Projects

### US-AI → Crypto-AI Sentiment Transmission Tracker
Monitors NVDA (lead) and AMD against crypto AI tokens (TAO, RENDER, FET, VIRTUAL, NEAR; second tier VVV, AKT, KITE) every two hours.

- **Catch-up window**: NVDA/leader +3% in a day (or +5% over two days) while the crypto first tier averages less than half the US gain.
- **Lagging stampede**: NVDA/leader −3% in a day while crypto falls far less or stays elevated.
- Signal-only: silent when nothing triggers. CoinGecko's 24h rolling window doesn't align with the US trading day, so the two numbers are never subtracted directly to reach a conclusion.

Recent calls: flagged the AMD-driven catch-up window over the Thanksgiving weekend (AMD +4.56% Friday, crypto first tier −3.36%), its close and reopening before the Monday open, the Dec 1 AMD +8.40% Waymo-driven session with crypto still lagging, and the Dec 2 flip to a bearish lagging-stampede signal (NVDA −3.16%, crypto only −1.16%).

### NVDA Earnings Quick-Read Skill
An agent skill that compresses an NVDA earnings report into a fixed five-line summary: revenue vs. expectations, EPS vs. expectations, next-quarter guidance vs. expectations, gross-margin change, and open reservations (investigations, export controls, tariffs). Built for Xiaohongshu's RED Skill format. See `nvda-earnings-quickread/SKILL.md`.

### Airdrop Verification Dashboards
Dashboards that verify crypto airdrop claims against official project sites before presenting anything as farmable — claim windows, eligibility, cost (free vs. paid), and scam warnings, with aggregator-reported fields labelled unverified.

## Principles
- Verify on the official source; KOL enthusiasm is not evidence.
- State uncertainty; never present a date as verified unless the official source states it.
- Free and paid routes are always split; paid participation is never dressed up as a free opportunity.
- Tracking and commentary only — not investment advice.
