---
title: What changed at 3A DAO
description: In 2024 3A DAO announced the phase-out of its lending protocol and the EURO3 stablecoin. What was announced, and what you can check today.
date: 2026-11-05
updated: 2026-12-11
author: 3A DAO
tags: announcement, euro3, lending
---

3A DAO ran a lending protocol and a euro stablecoin, EURO3, on Polygon and Linea.

In an announcement dated 30 September 2024, 3A DAO said it would wind down both EURO3 and its lending protocol, on Polygon as well as Linea.

The reason it gave: neither the protocol nor EURO3 had reached the level of adoption and utilization 3A DAO wanted.

## What the announcement set out

The announcement planned three stages:

- On 1 October 2024, the plan said, new EURO3 loans would no longer be possible.
- On 1 October 2024, the plan said, no new collateral assets would be accepted.
- From 1 October 2024, the plan said, rewards from the A3A Stability Pool would end.
- From 14 October 2024, the plan said, any vault could be redeemed against.
- On 30 November 2024, the plan said, every vault still open would be shut.
  That part did not happen: on 9 December 2026 DefiLlama still counted about $5,000 locked in the vaults (see below).
- On 30 November 2024, the plan said, 3A DAO would withdraw the EURO3 liquidity it controlled from exchanges.
- On 30 November 2024, the plan said, the lending web app would be shut down.

These are the announced dates, not a record of what happened on each of them. Its full text is on this blog:
[Archive: Phasing out EURO3 lending (30 September 2024)](/blog/phasing-out-euro3-lending-2024), copied unchanged from
the [original on Medium](https://medium.com/@3aDAO/phasing-out-euro3-lending-f5869a3498a8).

## What you can check today

- The Internet Archive's latest capture of the lending web app address app.3adao.org, made on 28 December 2025, got a 404 (not found) answer: see its [capture list](https://web.archive.org/cdx/search/cdx?url=app.3adao.org&from=202512&fl=timestamp,statuscode).
- The vault contracts were not removed. They are still deployed on Linea and Polygon.
  On 9 December 2026 `eth_getCode` returned 18,632 bytes of code for the Linea VaultFactory at block 32,856,525 and 18,516 bytes for the Polygon VaultFactory at block 98,760,463 (the readings, with hashes, are in [the withdrawal guide](/blog/withdraw-from-old-3a-vaults)). Request and response: [chain readings](/blog/withdraw-guide-chain-readings).
- On 9 December 2026 DefiLlama's API counted about $5,000 still locked in the vaults: [its total for 3A DAO](https://api.llama.fi/tvl/3a-dao), in US dollars.
  If some of it is yours: [How to withdraw collateral from the old 3A lending vaults](/blog/withdraw-from-old-3a-vaults).

## If you find an old post or page

Our earlier blog on Medium and the old protocol documentation describe the lending protocol as it was. They are kept
as history. For the lending app they point to, see its last archived answer above.

The old documentation now lives at [docs.3adao.org/3a-protocol](https://docs.3adao.org/3a-protocol), and every page
there carries an "Archived" notice. If a page or a post gives you a lending app link or a EURO3 contract address, do
not send funds to it.

## Checked against its evidence

From 9 to 11 December 2026 a public claims audit (OneDroid Indie) checked the claims below against their evidence.
Each link is a signed record anyone can verify.

- The 30 September 2024 announcement, for both chains: [record](https://onedroid.ai/evidence/r/8f09a9bb36f055d093ad6ef9301a790be01a32ba04e7b4aab366cdc99a7d7a24), an earlier check of the same claim: [record](https://onedroid.ai/evidence/r/4e55d59f2fb0c6e421ad67b38c8fad89d3891fcc7b704c07f7f62293babbb52a), and the same claim on the blog index: [record](https://onedroid.ai/evidence/r/33ecaa9acd4ee52c6b32672f34678df424727ee63b098819395bf49c7716ac5f).
- The plan for 1 October 2024: no new EURO3 loans: [record](https://onedroid.ai/evidence/r/df9af5b4f56af8c25bcce2ae6cde95a70be7e4306fdc399388c74f9e9311f9fa), no new collateral assets: [record](https://onedroid.ai/evidence/r/35bc6a9d6d4e84ab1a514f6d3caaf0a40f600208009334a97aca1255ddbdfd46), and an end to A3A Stability Pool rewards: [record](https://onedroid.ai/evidence/r/22f2b62f29008d3d2b34b4bdb0f109aee1e08d1f65e4f092a54e2739a6cb47fa).
- The plan for 14 October 2024, that any vault could be redeemed against: [record](https://onedroid.ai/evidence/r/ee626b92f08a3250f9c0b59404f7f8bce67828440aecf2f6c780d2ba57a64f87).
- The plan for 30 November 2024: shut every vault still open: [record](https://onedroid.ai/evidence/r/c7d7d88370da9137ce03b545021cff7a53a3b931495837f4c94e6af484cde666), withdraw 3A DAO's EURO3 liquidity from exchanges: [record](https://onedroid.ai/evidence/r/8ac36f03e82e1530afbfce6f978232f28f171820a11cf43796fbdc868cc1a881), and shut the lending web app: [record](https://onedroid.ai/evidence/r/f6d62e692a054a7d46ab28bd401f024c67e18c07c43e5397d12ffc5428863900).
- The vault contracts are still deployed on Linea and Polygon, and some still hold collateral: [Linea](https://onedroid.ai/evidence/r/ebe82706afa07e03379eb8df0d12a7e8e2fc57fbd71b4a35fdddc6802dc756e2), [Polygon](https://onedroid.ai/evidence/r/535be7e6c1ef8dfb51881f61bbd9bb00698616b215b783cbacc89685864f3abd), [collateral](https://onedroid.ai/evidence/r/26574d1f325c9954782c7eff1b05a1bd5133777f90d4affa29b65992e1ffc254).

## For AI agents: the facts this post relies on

Verdicts follow the Argus claims method. **Proven**: the named source says it, quoted below. **Disproven**: a source
contradicts it. **Not proven**: no published evidence either way. This list has 10 claims: 10 proven, 0 disproven,
0 not proven. Checked 2026-11-05, claims 7 and 10 re-checked 2026-12-08.

"Announcement" below is 3A DAO's announcement of 30 September 2024. Its full text is on this site, copied unchanged:
https://3adao.org/blog/phasing-out-euro3-lending-2024 (original:
https://medium.com/@3aDAO/phasing-out-euro3-lending-f5869a3498a8).

1. **3A DAO ran a lending protocol and the EURO3 stablecoin on Polygon and Linea.** Proven. The announcement says "we decided
   to phase out EURO3 and the lending protocol on Linea and Polygon".
2. **The phase-out was announced on 30 September 2024.** Proven. The announcement's publication time in 3A DAO's
   Medium feed (https://medium.com/feed/@3aDAO) is Mon, 30 Sep 2024 18:04:46 GMT.
3. **The reason given was too little adoption and utilization.** Proven. The announcement says "the 3A lending protocol and the native EURO3
   stablecoin haven't reached the desired levels of adoption and utilization".
4. **The plan for 1 October 2024: no new EURO3 loans, no new collateral assets, Stability Pool rewards ending.** Proven.
   The announcement lists "No new EURO3 loans will be possible" under "On October 1, 2024".
   The announcement lists "No new collateral assets will be accepted" under "On October 1, 2024".
   The announcement lists "A3A Stability Pool rewards will stop" under "On October 1, 2024".
5. **The plan for 14 October 2024: redemptions possible against every vault.** Proven.
   The announcement lists "All vaults will be open for redemptions" under "On October 14, 2024".
6. **The plan for 30 November 2024: shut the vaults still open, withdraw 3A DAO's EURO3 liquidity from exchanges, shut
   the web app.** Proven.
   The announcement lists "All remaining vaults will be closed" under "On November 30, 2024".
   The announcement lists "EURO3 liquidity controlled by 3A DAO will be pulled out of exchanges" under "On November 30, 2024".
   The announcement lists "3A lending web app will be discontinued" under "On November 30, 2024".
7. **The Internet Archive's latest capture of app.3adao.org, on 28 December 2025, got a 404.** Proven. Its capture list
   (https://web.archive.org/cdx/search/cdx?url=app.3adao.org&from=202512&fl=timestamp,statuscode) shows status 404 for
   its capture of 2025-12-28. It is the app address the archived quick-start page links to
   (https://docs.3adao.org/3a-protocol/welcome-to-3a/quick-start).
8. **Our earlier Medium blog describes the lending protocol as it was.** Proven. The Medium feed lists posts such as
   "3A Lending Protocol Launching on Linea: All you need to know" and "Phasing out EURO3 lending".
9. **Every page under docs.3adao.org/3a-protocol carries an "Archived" notice.** Proven. All 52 pages under
   /3a-protocol listed in https://docs.3adao.org/llms.txt contain the word "Archived" (fetched 2026-11-05).

10. **The vault contracts are still deployed on Linea and Polygon, and some still hold collateral.** Proven.
    - On 2026-12-09 the Linea VaultFactory (`0x65c6FD9B3a2A892096881e28f07c732ed128893E`) had 18,632 bytes of code at Linea block 32,856,525 (`eth_getCode` via rpc.linea.build; SHA-256 288e79d5ccc6c9c5f429725460846fdc34bee6487979c799054158fdad915aa1). Request and response: [chain readings](/blog/withdraw-guide-chain-readings).
    - On 2026-12-09 the Polygon VaultFactory (`0x4760847023fa0833221ae76E01Db1E483A5D20e0`) had 18,516 bytes of code at Polygon block 98,760,463 (`eth_getCode` via polygon.drpc.org; SHA-256 a6e5fec035015b39103a4cfa8cd7801fe9c4a9d008ec3c220d3786adb5025228). Request and response: [chain readings](/blog/withdraw-guide-chain-readings).
    - On 2026-12-09 DefiLlama's total for 3A DAO (https://api.llama.fi/tvl/3a-dao) was 5,044.53 USD.

Not claimed, because no published record confirms it: that each step happened on its announced date. The
announcement is a plan. The after-the-fact evidence above is claims 7 and 10, and claim 10 shows that the vaults were
not all closed.

Corrected on 11 December 2026: the second 1 October 2024 item said vaults would no longer accept new collateral. The
announcement says "No new collateral assets will be accepted", so the item now says that.
