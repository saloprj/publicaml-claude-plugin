---
name: investigate-incident
description: Investigate a crypto hack, exploit, drainer or scam end to end with PublicAML — verify the reported loss on-chain, identify the attacker wallets, trace every leg through swaps and bridges, find what is still held and who can freeze it, and draft the freeze requests. Use for "investigate this hack", "a protocol was exploited", "this tweet says X was drained", "how much was stolen and where is it now", or when given a news link about an incident.
---

# Investigate an incident

This is a full investigation. For a single "where did my money go" question, the `trace-funds` skill is enough.

## 1. Collect the facts from the report

From the news item, tweet or post-mortem, write down the victim (protocol, wallet or exchange), the claimed amount, the time, and every address and tx hash it gives. Read the **full** report and the other public write-ups before you claim anything is new or missed.

## 2. Verify on-chain

- Open the theft transaction(s): `screen_transaction(tx_hash, chain)`. Confirm the asset, the amount and the receiver.
- **Recompute the loss yourself.** Press figures are often paper values: newly minted tokens, or tokens priced at a peak that nobody could sell into. Report what was realised (swapped into ETH, BTC or stablecoins) next to the claimed number.
- Identify the attacker: the receiver of the stolen funds, or for a multisig the `execTransaction` signer. Check `screen_address` on it; note any earlier incidents.
- A wallet that sent money to the attacker may be another victim swept by the same key. Don't call it an attacker wallet until you have checked that.

## 3. Build the timeline and the legs

List the attacker's transfers in time order (`list_transactions`). Group them into **legs**, for example: "swap to ETH on CoW → 12 × 160 ETH to fresh wallets → bridge to Hyperliquid" or "3,774 ETH to THORChain → BNB, BTC, SOL, TRX".

Trace each leg with the `trace-funds` method: follow value, check received = sent + balance, get through swaps and bridges, and stop at service deposit addresses, mixers or parked wallets. Link wallets by shared gas funders and timing, not by guesswork.

## 4. What is still held, and who can freeze it

Make a table of every address that **still holds** stolen value right now: chain, address, asset, amount, USD at the current price. Re-check the balances just before you report.

For each one, say who can act (see the endpoint table in `trace-funds`): exchange, Tether/Circle/Paxos, the XMR1 issuer, a bridge, or nobody.

## 5. Report

Structure:

1. **Headline with a number that can be checked**, e.g. "$3.3M of the $10.4M still sits as XMR1 on twelve Hyperliquid accounts".
2. What was reported vs what the chain shows.
3. One section per leg, with tx hashes.
4. Still-held table.
5. What this investigation does **not** show (mixer exits, unresolved legs, unidentified collectors).

Name services only for what they are (exchange, bridge, solver). Never call a service, a white hat or an MEV bot the attacker.

## 6. Freeze requests (draft only)

For each party that can act, draft a short email. Do not send it; show it to the person first.

- The facts in two or three sentences: what was stolen, when, from whom (with a public source).
- The exact addresses with amounts and the tx hashes that link them to the theft.
- **One specific request**, e.g. "please consider blocking redemption from these accounts" or "please freeze deposits from these addresses".
- A link to the public trace. No threats, no promises, no legal claims you can't back.

## 7. Keep watching

Parked funds move later, sometimes months later. Offer to re-check the still-held addresses on a schedule, for example `/loop 1d check the balances of <addresses>`, and to report only when something moves.
