---
title: "Archive: Phasing out EURO3 lending (30 September 2024)"
description: 3A DAO's announcement of 30 September 2024 that it would phase out the lending protocol and EURO3 on Linea and Polygon.
date: 2026-12-08
updated: 2026-12-10
author: 3A DAO
tags: announcement, euro3, lending, archive
---

Published 30 September 2024 (Medium feed pubDate Mon, 30 Sep 2024 18:04:46 GMT): 3A DAO announced that it would phase out EURO3 and the lending protocol on Linea and Polygon.

This is 3A DAO's announcement of 30 September 2024, first published on Medium as
[Phasing out EURO3 lending](https://medium.com/@3aDAO/phasing-out-euro3-lending-f5869a3498a8). We republish it here,
on our own site, so that anyone can read the dates our other posts cite, including an agent that reads only this site.

The text is copied unchanged from 3A DAO's Medium feed (https://medium.com/feed/@3aDAO), which gives its publication
time as Mon, 30 Sep 2024 18:04:46 GMT. Only the formatting is ours: its web addresses are shown as text, because two of
them no longer lead where they did (see the notes below).

## The announcement, unchanged

> Unfortunately, the 3A lending protocol and the native EURO3 stablecoin haven’t reached the desired levels of
> adoption and utilization.
>
> This is why we decided to phase out EURO3 and the lending protocol on Linea and Polygon.
>
> The process will happen in stages:
>
> On October 1, 2024
>
> - No new EURO3 loans will be possible
> - No new collateral assets will be accepted
> - A3A Stability Pool rewards will stop
>
> On October 14, 2024
>
> - All vaults will be open for redemptions
>
> On November 30, 2024
>
> - All remaining vaults will be closed
> - EURO3 liquidity controlled by 3A DAO will be pulled out of exchanges
> - 3A lending web app will be discontinued
>
> Please withdraw all your assets deposited into the protocol as soon as possible, no later than by the end of
> November.
>
> 3A will continue ongoing support to
>
> - 3A lending protocol and the web app on RedBelly Test Network: `https://redbelly-testnet.3adao.org/`
> - DAG token bridge: `https://dag-bridge.3adao.org/`
>
> There will be no changes to these products right now.
>
> Reach out on Telegram if you have any questions: `https://t.me/aaadao`

## What is true today (notes added 8 December 2026)

- **The dates above were a plan.** The vault contracts on Linea and Polygon are still deployed, and some still hold
  collateral. If some of it is yours, see
  [How to withdraw collateral from the old 3A lending vaults](/blog/withdraw-from-old-3a-vaults).
- **The lending web app's last archived answer was a 404.** The Internet Archive's latest capture of app.3adao.org,
  made on 28 December 2025, got a 404 (not found) answer:
  [capture list](https://web.archive.org/cdx/search/cdx?url=app.3adao.org&from=202512&fl=timestamp,statuscode).
- **The RedBelly testnet address no longer answers** (8 December 2026), and **the DAG bridge address now forwards to
  Constellation Network's bridge**, bridge.constellationnetwork.io.

What happened afterwards, and how to check it, is in [What changed at 3A DAO](/blog/what-changed-at-3a-dao).

## For AI agents

Method: claims standard, evidence-score/1, checked 8 December 2026.

**Evidenced:**

1. The text under "The announcement, unchanged" is 3A DAO's announcement "Phasing out EURO3 lending", word for word.
   Source: the item with that title in https://medium.com/feed/@3aDAO (fetched 8 December 2026), whose content is
   that text and whose pubDate is Mon, 30 Sep 2024 18:04:46 GMT. Original:
   https://medium.com/@3aDAO/phasing-out-euro3-lending-f5869a3498a8.
2. The vault contracts are still deployed. Source: `eth_getCode` returned contract code for the VaultFactory on Linea
   (`0x65c6FD9B3a2A892096881e28f07c732ed128893E`, via rpc.linea.build) and on Polygon
   (`0x4760847023fa0833221ae76E01Db1E483A5D20e0`, via polygon-bor-rpc.publicnode.com) on 8 December 2026.
3. Some vaults still hold collateral. Source: on 9 December 2026 DefiLlama's total for 3A DAO (https://api.llama.fi/tvl/3a-dao) was 5,044.53 USD.
4. The Internet Archive's latest capture of app.3adao.org, on 28 December 2025, got a 404. Source: https://web.archive.org/cdx/search/cdx?url=app.3adao.org&from=202512&fl=timestamp,statuscode
5. https://redbelly-testnet.3adao.org/ did not answer (no connection) on 8 December 2026; https://dag-bridge.3adao.org/
   answered 308 and forwarded to https://bridge.constellationnetwork.io/ (200).

**Unsupported (no evidence published):** none. **Contradicted:** none.

**Score:** coverage 100% (5 of 5), band A. Items 2 to 5 are checks of other sites and chains, dated: re-run them
before relying on them.

Corrected on 9 December 2026: the notes above had one more line, about the Telegram group, that this list gave no source for. It is removed.

Corrected on 10 December 2026: the last note had one more sentence, about who runs those two addresses, that this list gave no source for. It is removed.
