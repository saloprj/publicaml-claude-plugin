---
name: trace-funds
description: Trace where crypto went or came from with PublicAML — follow stolen or suspicious funds forward through swaps, bridges, deposit services and mixers to the endpoints that can still freeze them, or walk a wallet's funding backwards. Use for "where did the money go", "trace these funds", "I was hacked / scammed", "where did this wallet get its money", "source of funds".
---

# Trace funds

Tools come from the `publicaml` MCP server (bitcoin, ethereum, bsc, tron, solana). All are read-only.

## Pick the direction

| Question | Tool |
|---|---|
| "Where did the money go?" | `trace_funds(address, chain, max_hops?)`. Start at 3 hops; raise it only if the trail stops at an unlabelled wallet |
| "Where did this wallet's money come from?" | `trace_source_of_funds(address, chain, max_hops?)` |
| A hop is a DEX or aggregator swap (ethereum / bsc) | `follow_swap(tx_hash, chain)`. It shows who the swap was really for; continue from that address in the new asset |
| Who does the wallet deal with? | `list_counterparties(address, chain, with_risk: true)`, filter with `category` (`cex`, `mixer`, `bridge`, `gambling`) |
| One transfer, step by step | `list_transactions(address, chain, since, until)` around the time of the event |

## 1. Start at the right address

- The thief is the **receiver of the theft transaction**, not the victim.
- If a multisig (Safe) was drained, the attacker is the wallet that **signed and sent `execTransaction`**, not the Safe itself.
- A wallet that was emptied *into* the attacker may be **another victim swept by the same key**, not an accomplice. Check whether it ever received money back from the attacker before calling it attacker-controlled.
- Note the exact time of the theft. Everything that matters usually happens in the first minutes to hours.

## 2. Follow value, not addresses

- Follow the **big amounts**. A few dollars that reached a wallet three hops later are noise, not a lead. As a rule of thumb ignore under ~$30 at 1 hop, ~$300 at 2 hops, ~$1,000 at 3+ hops.
- **Check the arithmetic at every wallet:** received = sent + current balance. If it does not add up, a leg is missing (a token you did not look at, a bridge, an internal transfer). Explorer "total received" on Bitcoin includes the wallet's own change and can be many times the real inflow; use net flows.
- **Split-and-swap is normal:** one wallet sends equal round amounts (e.g. 12 × 160 ETH) to fresh wallets. Treat them as one group, check each the same way and sum them.
- **Gas links wallets.** A fresh wallet whose first gas came from the same funder as the attacker's other wallets is almost certainly the same operator. Gas from an instant exchange (FixedFloat, ChangeNOW…) or from Tornado Cash is a sign of deliberate preparation.

## 3. Get through swaps, bridges and services

| What you see | What it is | How to continue |
|---|---|---|
| DEX / CoW / 1inch / 0x swap | same owner, new asset | `follow_swap`, then follow the new asset from the beneficiary |
| THORChain / MAYAChain vault deposit (memo `=:BTC.BTC:…`) | cross-chain swap | the destination address is in the memo; look up the action by tx hash in the public Midgard API (`/v2/actions?txid=`). Refunds come back to the sender and are often re-sent |
| Across, Relay, LI.FI, LayerSwap, deBridge, Chainflip, NEAR Intents, CCTP | bridge / intent solver | find the fill on the destination chain by amount and time (minutes); the recipient is the attacker's next wallet |
| A fresh wallet that forwards everything to a large hot wallet within minutes | **deposit address of a service** (instant exchange or CEX) | this is the endpoint, not a "parked" wallet. Name the service from the hot wallet's label |
| Tornado Cash, Railgun | mixer | the public trail ends. Say so; do not guess which withdrawal is theirs |
| Wasabi / Whirlpool CoinJoin (BTC) | mixer | the big input's **change** often continues as a unique output each round; follow it only when the arithmetic is unambiguous |
| Deposit to Hyperliquid (Arbitrum bridge) | perp/spot DEX | check the account in the public Hyperliquid API (`spotClearinghouseState`). Stolen funds are often parked there as XMR1 (wrapped Monero) before redemption |

Chains our tools do not cover (Arbitrum, Base, Solana transfers, Hyperliquid, THORChain): use the public explorer or API of that chain, and say which source you used.

## 4. Find who can still act

Report endpoints in this order. These are the ones that matter to a victim:

| Endpoint | Who can freeze | Note |
|---|---|---|
| Exchange deposit address (CEX or instant exchange) | the exchange | the deposit address identifies the customer. Give the exchange the tx hashes |
| USDT / USDC still sitting in a wallet | Tether / Circle | usually on a law-enforcement request |
| USDG, PYUSD | Paxos | same |
| XMR1 on Hyperliquid, not yet redeemed | the XMR1 issuer (Wagyu) | ask them to block redemption for those accounts |
| Funds held by a bridge or solver mid-transfer | that bridge | some refuse fills to flagged wallets |
| ETH, BTC, DAI on a self-custody wallet | nobody | watch it; the money is "parked" and may move later |
| Mixer | nobody | trail ends |

For every endpoint give: label, hop, amount and asset, date (UTC), tx hash, and the `publicaml_url`.

## Output

Show the path as a short chain:

`victim → 0xthief… (1 hop) → CoW swap → 12 wallets × 160 ETH → LI.FI → Hyperliquid, 6,700 XMR1 still held`

Then the endpoint table, then **what is still held now** (re-check balances; do not report a balance from yesterday as today's), then what the trace does **not** show (legs you could not follow, mixers).

## Rules

- Never name an exchange, bridge, solver, relayer or MEV bot as the attacker. They are pass-through services. A white-hat or recovery wallet that receives funds is not a launderer.
- Amounts come from on-chain data only, never from press reports. Press numbers are often paper values (tokens minted or priced at peak); report what was actually realised into ETH, BTC or stablecoins.
- `cluster_id` or "same entity" hints from one heuristic are not proof of ownership. Prefer direct evidence: shared gas funder, same key on several chains, money going back and forth.
- Recovery is never guaranteed. Do not promise it, and warn about "recovery services" that ask for upfront fees: they are a common second scam.
- Tell a victim to file a police report: exchanges and issuers act on official requests. Give them the address and tx hash list to attach.
