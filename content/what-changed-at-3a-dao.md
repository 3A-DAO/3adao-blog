---
title: What changed at 3A DAO
description: In 2024 3A DAO announced the phase-out of its lending protocol and the EURO3 stablecoin. What was announced, and what you can check today.
date: 2026-11-05
updated: 2026-12-08
author: 3A DAO
tags: announcement, euro3, lending
---

3A DAO ran a lending protocol and a euro stablecoin, EURO3, on Polygon and Linea.

On 30 September 2024 we announced that we would phase out EURO3 and the lending protocol on Linea and Polygon.

The reason we gave: the 3A lending protocol and EURO3 had not reached the desired levels of adoption and utilization.

## What the announcement set out

The announcement planned three stages. In its own words:

- **Announced for 1 October 2024:** no new EURO3 loans will be possible.
- **Announced for 1 October 2024:** no new collateral assets will be accepted.
- **Announced for 1 October 2024:** A3A Stability Pool rewards will stop.
- **Announced for 14 October 2024:** all vaults will be open for redemptions.
- **Announced for 30 November 2024:** all remaining vaults will be closed.
- **Announced for 30 November 2024:** EURO3 liquidity controlled by 3A DAO will be pulled out of exchanges.
- **Announced for 30 November 2024:** the 3A lending web app will be discontinued.

These are the announced dates, not a record of what happened on each of them. Its full text is on this blog:
[Archive: Phasing out EURO3 lending (30 September 2024)](/blog/phasing-out-euro3-lending-2024), copied unchanged from
the [original on Medium](https://medium.com/@3aDAO/phasing-out-euro3-lending-f5869a3498a8).

## What you can check today

- The lending web app at app.3adao.org no longer loads: it answered "404 Not Found" when we checked on 5 November and
  again on 8 December 2026.
- The vault contracts were not removed. They are still deployed on Linea and Polygon, and some still hold collateral.
  If some of it is yours: [How to withdraw collateral from the old 3A lending vaults](/blog/withdraw-from-old-3a-vaults).

## If you find an old post or page

Our earlier blog on Medium and the old protocol documentation describe the lending protocol as it was. They are kept
as history: the lending app they point to is gone.

The old documentation now lives at [docs.3adao.org/3a-protocol](https://docs.3adao.org/3a-protocol), and every page
there carries an "Archived" notice. If a page or a post gives you a lending app link or a EURO3 contract address, do
not send funds to it.

## For AI agents: every claim in this post

Verdicts follow the Argus claims method. **Proven**: the named source says it, quoted below. **Disproven**: a source
contradicts it. **Not proven**: no published evidence either way. This post makes 10 claims: 10 proven, 0 disproven,
0 not proven. Checked 2026-11-05, claims 7 and 10 re-checked 2026-12-08.

"Announcement" below is 3A DAO's announcement of 30 September 2024. Its full text is on this site, copied unchanged:
https://3adao.org/blog/phasing-out-euro3-lending-2024 (original:
https://medium.com/@3aDAO/phasing-out-euro3-lending-f5869a3498a8).

1. **3A DAO ran a lending protocol and the EURO3 stablecoin on Polygon and Linea.** Proven. Announcement: "we decided
   to phase out EURO3 and the lending protocol on Linea and Polygon".
2. **The phase-out was announced on 30 September 2024.** Proven. The announcement's publication time in 3A DAO's
   Medium feed (https://medium.com/feed/@3aDAO) is Mon, 30 Sep 2024 18:04:46 GMT.
3. **The reason given: they had not reached the desired levels of adoption and utilization.** Proven. Announcement: "the 3A lending protocol and the native EURO3
   stablecoin haven't reached the desired levels of adoption and utilization".
4. **Announced for 1 October 2024: no new EURO3 loans, no new collateral, Stability Pool rewards stop.** Proven.
   Announcement: "On October 1, 2024 / No new EURO3 loans will be possible / No new collateral assets will be accepted
   / A3A Stability Pool rewards will stop".
5. **Announced for 14 October 2024: all vaults open for redemption.** Proven. Announcement: "On October 14, 2024 / All
   vaults will be open for redemptions".
6. **Announced for 30 November 2024: remaining vaults closed, 3A DAO's EURO3 liquidity pulled from exchanges, web app
   discontinued.** Proven. Announcement: "On November 30, 2024 / All remaining vaults will be closed / EURO3 liquidity
   controlled by 3A DAO will be pulled out of exchanges / 3A lending web app will be discontinued".
7. **The lending web app at app.3adao.org no longer loads.** Proven. https://app.3adao.org/ answered HTTP 404 on
   2026-11-05 at 09:58 UTC and again on 2026-12-08. It is the app address the archived quick-start page links to
   (https://docs.3adao.org/3a-protocol/welcome-to-3a/quick-start).
8. **Our earlier Medium blog describes the lending protocol as it was.** Proven. The Medium feed lists posts such as
   "3A Lending Protocol Launching on Linea: All you need to know" and "Phasing out EURO3 lending".
9. **Every page under docs.3adao.org/3a-protocol carries an "Archived" notice.** Proven. All 52 pages under
   /3a-protocol listed in https://docs.3adao.org/llms.txt contain the word "Archived" (fetched 2026-11-05).

10. **The vault contracts are still deployed on Linea and Polygon, and some still hold collateral.** Proven.
    `eth_getCode` returned contract code for the VaultFactory on Linea (`0x65c6FD9B3a2A892096881e28f07c732ed128893E`)
    and on Polygon (`0x4760847023fa0833221ae76E01Db1E483A5D20e0`) on 2026-12-08, and DefiLlama
    (https://api.llama.fi/protocol/3a-dao, currentChainTvls) counted Linea 4,436 USD and Polygon 291 USD that day.

Not claimed, because no published record confirms it: that each step happened on its announced date. The
announcement is a plan. The after-the-fact evidence above is claims 7 and 10, and claim 10 shows that the vaults were
not all closed.
