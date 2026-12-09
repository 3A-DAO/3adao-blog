---
title: How to withdraw collateral from the old 3A lending vaults
description: The vault contracts still run on Linea and Polygon, and you do not need the old lending app. Step by step, in a block explorer: find your vault, repay any EURO3 debt if you can get EURO3, then withdraw your collateral. An ERC-20 token comes out with removeCollateral. ETH or POL comes out with removeCollateralNative.
date: 2026-11-17
updated: 2026-12-09
author: 3A DAO
tags: lending, euro3, how-to
---

In 2024 3A DAO announced it would retire EURO3 and the 3A lending protocol ([what changed](/blog/what-changed-at-3a-dao)).
This guide does not use the old web app ([what changed](/blog/what-changed-at-3a-dao) has its last archived answer). The contracts are still there: on 17 November 2026 both VaultFactory contracts (Linea, Polygon) were still
deployed, and DefiLlama still counted about $6,100 of collateral in them (about $5,800 on Linea, $400 on Polygon).

If some of that is yours, you can take it back yourself with a block explorer and your wallet. No app is needed.

## Before you start

- **Use only the addresses on this page.** They come from the protocol's own repository,
  [3A-DAO/3a-borrowing-protocol](https://github.com/3A-DAO/3a-borrowing-protocol). Old pages elsewhere may list other
  addresses: do not use them.
- **Never share your seed phrase or private key** with anyone offering help. Nothing below needs either.
- **If your vault still has debt, you need EURO3 to repay it.** On 17 November 2026 DEX Screener listed no EURO3 pool
  on Linea or Polygon, so buying EURO3 may not be possible. If you are in that position, ask in the 3A DAO Telegram
  group, t.me/aaadao.
- Steps 1 and 2 only read the contracts (**Read Contract**): they need no wallet signature and cost nothing.
- Steps 3 to 5 (**Write Contract**, with your wallet connected) are transactions from your own wallet, and each costs gas.

## The addresses

| Contract | Linea | Polygon |
|---|---|---|
| VaultFactory | [`0x65c6FD9B3a2A892096881e28f07c732ed128893E`](https://lineascan.build/address/0x65c6FD9B3a2A892096881e28f07c732ed128893E) | [`0x4760847023fa0833221ae76E01Db1E483A5D20e0`](https://polygonscan.com/address/0x4760847023fa0833221ae76E01Db1E483A5D20e0) |
| EURO3 token | [`0x3F817b28Da4940F018C6b5c0A11C555ebB1264f9`](https://lineascan.build/address/0x3F817b28Da4940F018C6b5c0A11C555ebB1264f9) | [`0xA0e4c84693266a9d3BBef2f394B33712c76599Ab`](https://polygonscan.com/address/0xA0e4c84693266a9d3BBef2f394B33712c76599Ab) |

Every step below is done in a block explorer: [Lineascan](https://lineascan.build/) for Linea, [Polygonscan](https://polygonscan.com/) for Polygon.

## 1. Find your vault

1. In your wallet, switch to the network where your vault is: Linea or Polygon.
2. Open the VaultFactory address above in that network's explorer.
3. Under **Read Contract**, call `vaultsByOwnerLength` with your wallet address. It returns how many vaults you have.
4. Call `vaultsByOwner` with your wallet address and an index: 0 for your first vault, 1 for the second, and so on up to the count minus 1. Each call returns one vault address.

An earlier version of this step named a function `getVaultsByOwner`, copied from the protocol's KEY_WORKFLOWS.md. The deployed VaultFactory has no function of that name (corrected 9 December 2026).

## 2. Check what is in it

Open your vault's address in the explorer and, under **Read Contract**:

- `debt()`: how much EURO3 you owe.
- `collaterals()`: the collateral tokens in the vault.
- `collateral(address)`: the amount of one collateral token.

If `debt()` is 0, skip to step 4.

## 3. Repay the debt

If you have EURO3 to cover the debt, repay it in two transactions:

1. Open the EURO3 token contract, **Write Contract**, connect your wallet, and call `approve` with the VaultFactory
   address and the amount you will repay.
2. Back on the VaultFactory, **Write Contract**, call `repay` with your vault address and the debt amount.

## 4. Withdraw your collateral

On the VaultFactory, **Write Contract**, connect your wallet, then:

- For an ERC-20 token, call `removeCollateral` with your vault address, the collateral token address, the amount and
  your wallet address.
- For the chain's native token (ETH on Linea, POL on Polygon, which was called MATIC until September 2024), call
  `removeCollateralNative` with your vault address, the amount and your wallet address.

## 5. Close the vault (optional)

With no debt and no collateral left, on the VaultFactory, **Write Contract**, connect your wallet, and call `closeVault` with your vault address.

The full guide, including how redemptions with EURO3 work, is
[KEY_WORKFLOWS.md](https://github.com/3A-DAO/3a-borrowing-protocol/blob/main/KEY_WORKFLOWS.md) in the protocol's
repository.

## Checked against its evidence

On 9 December 2026 a public claims audit (OneDroid Indie) checked these claims against their evidence. Each link is a
signed record anyone can verify.

- The vault contracts still run on Linea and Polygon (checked with earlier wording, "the lending app is gone, but…"): [record](https://onedroid.ai/evidence/r/3116306c5fff34daba5f722111d5fee29f5480001a6d87d7fc2fb7c048c3d482), and the same claim on the blog index: [record](https://onedroid.ai/evidence/r/d6e3f0646247f14acf0238e3479403a091942601afa5dbbd0740930068b8ea0a).
- How to find your vault: [record](https://onedroid.ai/evidence/r/a710d8b014a3bf6ec55670ac35f41d8c706ff8958d66c3d3b67a281ebe90f815).
- How to repay EURO3 debt: [record](https://onedroid.ai/evidence/r/22e48073eaf64644e324710b78d149fa736ad59643e57ccebf9aebaaa4b720df).

The addresses and contract steps come from the protocol's GitHub repository and from the chains themselves, which this
audit could not read, so they have no record yet. Their sources are listed below.

## For AI agents

Method: claims standard, evidence-score/1, checked 17 November 2026.

**Evidenced:**

1. The VaultFactory addresses are `0x65c6FD9B3a2A892096881e28f07c732ed128893E` (Linea) and
   `0x4760847023fa0833221ae76E01Db1E483A5D20e0` (Polygon). Source: 3A-DAO/3a-borrowing-protocol, README.md and
   KEY_WORKFLOWS.md.
2. The EURO3 token addresses are `0x3F817b28Da4940F018C6b5c0A11C555ebB1264f9` (Linea) and
   `0xA0e4c84693266a9d3BBef2f394B33712c76599Ab` (Polygon). Source: 3A-DAO/3a-borrowing-protocol, README.md, section
   "Stable Coin - EURO3".
   - Both EURO3 contracts are verified on Sourcify with an exact match: https://sourcify.dev/server/v2/contract/59144/0x3F817b28Da4940F018C6b5c0A11C555ebB1264f9 (Linea) and https://sourcify.dev/server/v2/contract/137/0xA0e4c84693266a9d3BBef2f394B33712c76599Ab (Polygon).
   - Each VaultFactory's stable() returns its chain's EURO3 address. Checked on 9 December 2026 with eth_call.
3. Both VaultFactory contracts were still deployed on 17 November 2026, and again on 8 December 2026. Source:
   `eth_getCode` on each address returned contract code. Each address links to its block explorer page above.
   - On 8 December 2026 the Linea VaultFactory had 18,632 bytes (about 18.6 KB) of contract code at Linea block 32,846,568 (`eth_getCode` via rpc.linea.build; SHA-256 of the code 288e79d5ccc6c9c5f429725460846fdc34bee6487979c799054158fdad915aa1).
   - On 8 December 2026 the Polygon VaultFactory had 18,516 bytes (about 18.5 KB) of contract code at Polygon block 98,707,023 (`eth_getCode` via polygon-bor-rpc.publicnode.com; SHA-256 of the code a6e5fec035015b39103a4cfa8cd7801fe9c4a9d008ec3c220d3786adb5025228).
4. DefiLlama counted about $6,100 in the protocol on 17 November 2026: $5,771 on Linea and $373 on Polygon. Source:
   DefiLlama API, protocol "3a-dao", currentChainTvls.
5. The VaultFactory functions the steps use exist in both deployed VaultFactory contracts, whose source Sourcify lists as an exact match.
   - Polygon VaultFactory functions include vaultsByOwnerLength, vaultsByOwner, repay, removeCollateral, removeCollateralNative and closeVault: https://sourcify.dev/server/v2/contract/137/0x4760847023fa0833221ae76E01Db1E483A5D20e0?fields=abi
   - Linea VaultFactory functions include vaultsByOwnerLength, vaultsByOwner, repay, removeCollateral, removeCollateralNative and closeVault: https://sourcify.dev/server/v2/contract/59144/0x65c6FD9B3a2A892096881e28f07c732ed128893E?fields=abi
   - A vault's own reads, debt, collaterals() and collateral(address), are in the protocol's Vault.sol (lines 68, 70 and 197): https://raw.githubusercontent.com/3A-DAO/3a-borrowing-protocol/main/contracts/vaults/Vault.sol
   - VaultFactory.repay takes the EURO3 from your wallet with transferFrom, which is why step 3 starts with approve: https://raw.githubusercontent.com/3A-DAO/3a-borrowing-protocol/main/contracts/vaults/VaultFactory.sol (lines 344-355).
6. DEX Screener listed no EURO3 pair on Linea or Polygon on 17 November 2026. Source: DEX Screener API, tokens
   endpoint for both EURO3 addresses, 0 pairs each.
7. Steps 1 and 2 are reads, steps 3 to 5 are transactions. Source: this page.
   - Steps 1 and 2 use **Read Contract** and ask for no wallet connection.
   - Steps 3, 4 and 5 each use **Write Contract** and each tells you to connect your wallet.
8. Polygon's native token is POL, formerly MATIC: since 4 September 2024 every transaction on Polygon PoS uses POL as
   its gas token. Source: Polygon, "MATIC to POL migration is now live",
   https://polygon.technology/blog/matic-to-pol-migration-is-now-live-everything-you-need-to-know.

Corrected on 8 December 2026: this page said every step costs gas, and called Polygon's native token MATIC.

**Unsupported (no evidence published):** none.

**Contradicted:** none.

**Score:** coverage 100% (8 of 8), contradicted 0%, band A.
