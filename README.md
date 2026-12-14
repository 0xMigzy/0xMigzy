# Hi, I'm Maxwell 👋

Web3 front end engineer in London. I build trading and DeFi products with **React, TypeScript, viem and Next.js**, and I also work in **Solidity and Go**.

## Work

### Pudgy Terminal · Pudgy Penguins
*Front End Engineer (contract) · Oct 2026 – present · React, TypeScript, Vitest · private repo*

Pudgy Terminal is Pudgy Penguins' crypto trading platform: spot tokens, perpetual futures and a social layer for following traders. I've been assigned **74 tickets** and in two months shipped **60** of them to staging or production.

**Trading**
- Rebuilt the token and perps order tickets: risk updates live as you choose size and leverage, followed by a clear order review and result
- Built open perps position management and a per-token trade history with entry, PnL and exits
- Added risk-based position sizing, Pro trading screens for tokens and perps, and EVM token pages to the same standard
- One-tap price alerts from any asset page; signed-out visitors can browse token and perp pages

**Discover homepage (15-part rebuild)**
- Put a moving-price ticker, morning brief, scouted tokens, new listings, crowd data, alerts, watchlist and the AI agent dock into one layout
- Finished it for phones, keyboard users and live data states

**Social**
- Universal feed, follow controls and counts, leaderboard rank cards and profile editing
- Jump from a followed trader's trade straight into the same trade, attach chart snapshots, and report, block or mute users

**App-wide UI overhaul**
- Redesigned Live Markets, the Alerts tab, global search, the account and wallet menu, and token pages
- Built a shared financial glossary and notification preferences, and removed technical copy across the app

**Back end**
- Assigned back-end work on the trading engine and API: extending the automated Exit Manager to EVM trades, fixing perps protection alerts that stored the position sequence in too small a data type, aligning the AI agent's daily guardrail counts with the user's local day, and removing old API reads

**How I work**
- Every ticket: investigate → write down decisions → get the plan approved → write tests first in Vitest → screenshot proof of the UI → peer review on GitHub
- I fix what I find along the way, like flickering rows, font fallbacks, raw addresses shown instead of token symbols, and an AI chat check that only read the first 100 positions

## Projects

| Project | What it does | Stack | Links |
| --- | --- | --- | --- |
| [**PerpGuard**](https://github.com/0xMigzy/PerpGuard) | Liquidation analytics and prevention bot on Monad. 66% of liquidations were preventable | Next.js, viem, Envio, PostgreSQL | [Live](https://perpguard.app) |
| [**Oracle Lab**](https://github.com/0xMigzy/oracle-lab) | Go job queue that writes prices to a Solidity contract on Sepolia | Go, Solidity, Foundry, Redis, Next.js | [Live](https://oracle-lab-demo.vercel.app) · [Contract](https://sepolia.etherscan.io/address/0x5178A4Ed5A008feE6153c85815445C1d7d76c4d7) |
| [**AutoStack**](https://github.com/0xMigzy/autostackbot) | Recurring crypto buys from a Tangem wallet, approved with a card tap | Node.js, Tangem MCP, React | [Demo](https://youtube.com/shorts/AcDrbXn_oiw) |
| [**Aave V3 flash loan**](https://github.com/0xMigzy/aave-flash-loan) · [**Uniswap V3 fork test**](https://github.com/0xMigzy/v3-fork-test) | Mainnet fork tests of DeFi protocols | Solidity, Foundry | |

## Contact
[LinkedIn](https://linkedin.com/in/maxwell-igbokwe) · Maxwell.igbokwe@live.com
