---
title: How to withdraw collateral from the old 3A lending vaults
description: The vault contracts still run on Linea and Polygon. vaultsByOwner finds a vault, repay pays down its EURO3 debt, removeCollateral sends an ERC-20 collateral token to an address you choose, and removeCollateralNative unwraps the chain's wrapped native token and sends the coin. A vault with debt can release collateral only down to a health factor of 1. The guide sets out the calls in five numbered steps.
date: 2026-11-17
updated: 2026-12-10
author: 3A DAO
tags: lending, euro3, how-to
---

In 2024 3A DAO announced it would retire EURO3 and the 3A lending protocol ([what changed](/blog/what-changed-at-3a-dao)).
This guide does not use the old web app ([what changed](/blog/what-changed-at-3a-dao) has its last archived answer). The contracts are still there: on 9 December 2026 both VaultFactory contracts (Linea, Polygon) still had their code.
On 9 December 2026 DefiLlama's API counted about $5,000 still locked in the protocol ([its total for 3A DAO](https://api.llama.fi/tvl/3a-dao), in US dollars).

If some of that is yours, and your vault has no debt or you can repay it, you can take all of it back yourself with a block explorer and your wallet. No app is needed.
While a vault still has debt, the contract lets you withdraw only as much as keeps its health factor at 1 or more (`health-factor-below-1`, Vault.sol line 246).

## Before you start

- **Use only the addresses on this page.** They come from the protocol's own repository,
  [3A-DAO/3a-borrowing-protocol](https://github.com/3A-DAO/3a-borrowing-protocol). Old pages elsewhere may list other
  addresses: do not use them.
- **None of the steps below asks for your seed phrase or private key.** Do not give either to anyone offering help.
- **If your vault still has debt, you need EURO3 to repay it.**
  On 9 December 2026 DEX Screener's API returned no trading pair for either EURO3 address ([the query](https://api.dexscreener.com/latest/dex/tokens/0x3F817b28Da4940F018C6b5c0A11C555ebB1264f9,0xA0e4c84693266a9d3BBef2f394B33712c76599Ab)), so buying EURO3 may not be possible.
  If you are in that position, ask in the 3A DAO Telegram group, t.me/aaadao.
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

On Polygon, `removeCollateralNative` pays out the POL with Solidity's `transfer`, which gives the receiving address
only 2,300 gas. If the address you pass is a smart contract that needs more than 2,300 gas to accept POL, the payment
fails and the whole call reverts. In that case call `removeCollateral` with the WMATIC address
(`0x0d500B1d8E8eF31E21C99d1Db9A6444d3ADf1270`) instead, and you receive WMATIC rather than POL.

If the vault still has debt, the contract refuses any amount that would take its health factor below 1, with the error `health-factor-below-1`. Repay first (step 3), or withdraw less.

## 5. Close the vault (optional)

With no debt and no collateral left, on the VaultFactory, **Write Contract**, connect your wallet, and call `closeVault` with your vault address.

The full guide, including how redemptions with EURO3 work, is
[KEY_WORKFLOWS.md](https://github.com/3A-DAO/3a-borrowing-protocol/blob/main/KEY_WORKFLOWS.md) in the protocol's
repository.

## Checked against its evidence

On 9 and 10 December 2026 a public claims audit (OneDroid Indie) checked these claims against their evidence. Each
link is a signed record anyone can verify.

- The vault contracts still run on Linea and Polygon (checked with earlier wording, "the lending app is gone, but…"): [record](https://onedroid.ai/evidence/r/3116306c5fff34daba5f722111d5fee29f5480001a6d87d7fc2fb7c048c3d482), and the same claim on the blog index: [record](https://onedroid.ai/evidence/r/d6e3f0646247f14acf0238e3479403a091942601afa5dbbd0740930068b8ea0a), again on 10 December 2026 for [Linea](https://onedroid.ai/evidence/r/90e846344f29f3ebd3f2f3380c89b22cdbb2dd28e319823db0f8a92cda016c24) and [Polygon](https://onedroid.ai/evidence/r/7f003857346635afd714ad824e9726baa2e40c584a4ab535cd969b764a7d39e8).
- How to find your vault: [record](https://onedroid.ai/evidence/r/a710d8b014a3bf6ec55670ac35f41d8c706ff8958d66c3d3b67a281ebe90f815).
- How to repay EURO3 debt: [record](https://onedroid.ai/evidence/r/22e48073eaf64644e324710b78d149fa736ad59643e57ccebf9aebaaa4b720df).
- removeCollateral sends an ERC-20 collateral token to an address you choose: [record](https://onedroid.ai/evidence/r/3491d9d4a4d0847647eed08263706387a845d75f45c7b543991dcf75684c1cb8).
- removeCollateralNative unwraps the chain's wrapped native token: [record](https://onedroid.ai/evidence/r/d493b72dec4a7f3efa1e9cdf72e50b0cf946115d07d7e9ddb89a4f46d608733f), and sends the coin: [record](https://onedroid.ai/evidence/r/0b178f83d482b31a03d7c9a5892bf4c3443bb8a7bb34b107f4c45ee897f4c4e7).
- A vault with debt can release collateral only down to a health factor of 1: [record](https://onedroid.ai/evidence/r/0ecc95beb4b83acf6d3359fcfdb83fbaad9fccaff5d702c422a592e6e3b5ee57).
- On Polygon, calling removeCollateral with the WMATIC address pays out WMATIC instead of POL: [record](https://onedroid.ai/evidence/r/66611381c55434820fd60ea697e49e9bd2c6cc6268a6f496c97135f140208b9a).
- The Linea VaultFactory's stable() returned the Linea EURO3 address: [record](https://onedroid.ai/evidence/r/12685da704bfb83c333ba0366de99d8f3c32a79fc04776596eb3e0b073d4c5f0).
- The Linea VaultFactory's nativeWrapped() returned WETH9: [record](https://onedroid.ai/evidence/r/53a76b1e25f2ef777eef87f9b3199ed6ca6852a68f7255e6eeeae9116966b140).
- On the [chain readings](/blog/withdraw-guide-chain-readings) page, each VaultFactory's stable() returns that chain's EURO3 address: [record](https://onedroid.ai/evidence/r/30cf5858dc8b564a686acc515e3892e0771a744804ba9bd91ef5fb7eb9eda44a).

The other addresses and contract steps have no record yet. Their sources are listed below.

## For AI agents

Method: claims standard, evidence-score/1. First checked 17 November 2026, updated 8 and 9 December 2026.

**Evidenced:**

1. The VaultFactory addresses are `0x65c6FD9B3a2A892096881e28f07c732ed128893E` (Linea) and
   `0x4760847023fa0833221ae76E01Db1E483A5D20e0` (Polygon). Source: 3A-DAO/3a-borrowing-protocol, README.md and
   KEY_WORKFLOWS.md.
2. The EURO3 token addresses are `0x3F817b28Da4940F018C6b5c0A11C555ebB1264f9` (Linea) and
   `0xA0e4c84693266a9d3BBef2f394B33712c76599Ab` (Polygon). Source: 3A-DAO/3a-borrowing-protocol, README.md, section
   "Stable Coin - EURO3".
   - Both EURO3 contracts are verified on Sourcify with an exact match: https://sourcify.dev/server/v2/contract/59144/0x3F817b28Da4940F018C6b5c0A11C555ebB1264f9 (Linea) and https://sourcify.dev/server/v2/contract/137/0xA0e4c84693266a9d3BBef2f394B33712c76599Ab (Polygon).
   - On 9 December 2026 the Linea VaultFactory's stable() returned 0x3f817b28da4940f018c6b5c0a11c555ebb1264f9 at Linea block 32,856,525 (`eth_call`, data 0x22be3de1, via rpc.linea.build). Request and response: [chain readings](/blog/withdraw-guide-chain-readings).
   - On 9 December 2026 the Polygon VaultFactory's stable() returned 0xa0e4c84693266a9d3bbef2f394b33712c76599ab at Polygon block 98,760,463 (`eth_call`, data 0x22be3de1, via polygon.drpc.org). Request and response: [chain readings](/blog/withdraw-guide-chain-readings).
3. Both VaultFactory contracts were still deployed on 9 December 2026. Source:
   `eth_getCode` on each address returned contract code. Each address links to its block explorer page above.
   - On 9 December 2026 the Linea VaultFactory had 18,632 bytes of contract code at Linea block 32,856,525 (`eth_getCode` via rpc.linea.build; SHA-256 of the code 288e79d5ccc6c9c5f429725460846fdc34bee6487979c799054158fdad915aa1). Request and response: [chain readings](/blog/withdraw-guide-chain-readings).
   - On 9 December 2026 the Polygon VaultFactory had 18,516 bytes of contract code at Polygon block 98,760,463 (`eth_getCode` via polygon.drpc.org; SHA-256 of the code a6e5fec035015b39103a4cfa8cd7801fe9c4a9d008ec3c220d3786adb5025228). Request and response: [chain readings](/blog/withdraw-guide-chain-readings).
4. On 9 December 2026 DefiLlama's total for 3A DAO was 5,044.53 USD. Source: https://api.llama.fi/tvl/3a-dao.
5. The VaultFactory functions the steps use exist in both deployed VaultFactory contracts, whose source Sourcify lists as an exact match.
   - Polygon VaultFactory functions include vaultsByOwnerLength, vaultsByOwner, repay, removeCollateral, removeCollateralNative and closeVault: https://sourcify.dev/server/v2/contract/137/0x4760847023fa0833221ae76E01Db1E483A5D20e0?fields=abi
   - Linea VaultFactory functions include vaultsByOwnerLength, vaultsByOwner, repay, removeCollateral, removeCollateralNative and closeVault: https://sourcify.dev/server/v2/contract/59144/0x65c6FD9B3a2A892096881e28f07c732ed128893E?fields=abi
   - Both ABIs give the same inputs, in this order: `removeCollateral(address _vault, address _collateral, uint256 _amount, address _to)`, `removeCollateralNative(address _vault, uint256 _amount, address _to)` and `repay(address _vault, uint256 _amount)`. Step 4's argument order follows them.
   - A vault's own reads, debt, collaterals() and collateral(address), are in the protocol's Vault.sol (lines 68, 70 and 197): https://raw.githubusercontent.com/3A-DAO/3a-borrowing-protocol/main/contracts/vaults/Vault.sol
   - VaultFactory.repay takes the EURO3 from your wallet with transferFrom, which is why step 3 starts with approve: https://raw.githubusercontent.com/3A-DAO/3a-borrowing-protocol/main/contracts/vaults/VaultFactory.sol (lines 344-355).
   - Vault.removeCollateral refuses a withdrawal that would leave the health factor below 1 (`require(_healthFactor >= DECIMAL_PRECISION, 'health-factor-below-1')`, Vault.sol line 246, same link as above).
   - The native-token path uses each VaultFactory's nativeWrapped() token. On 9 December 2026 the Linea VaultFactory's nativeWrapped() returned 0xe5d7c2a44ffddf6b295a15c148167daaaf5cf34f at Linea block 32,856,525 (data 0x8abca673), which Sourcify names WETH9: https://sourcify.dev/server/v2/contract/59144/0xe5D7C2a44FfDDf6b295A15c148167daaAf5Cf34f?fields=compilation Request and response: [chain readings](/blog/withdraw-guide-chain-readings).
   - On 9 December 2026 the Polygon VaultFactory's nativeWrapped() returned 0x0d500b1d8e8ef31e21c99d1db9a6444d3adf1270 at Polygon block 98,760,463 (data 0x8abca673), which Sourcify names WMATIC: https://sourcify.dev/server/v2/contract/137/0x0d500B1d8E8eF31E21C99d1Db9A6444d3ADf1270?fields=compilation Request and response: [chain readings](/blog/withdraw-guide-chain-readings).
   - removeCollateralNative and removeCollateral refuse a token the factory no longer supports (`collateral-not-supported`, VaultFactory.sol lines 223 and 279). On 9 December 2026 each factory's isCollateralSupported() still returned true for its wrapped native token: WETH9 at Linea block 32,856,525, WMATIC at Polygon block 98,760,463 (data 0xfa6bd2ee). Request and response: [chain readings](/blog/withdraw-guide-chain-readings), readings 7 and 8.
   - The Polygon VaultFactory's deployed source pays out the native coin, POL (Polygon's native gas token since 4 September 2024: https://polygon.technology/blog/matic-to-pol-migration-is-now-live-everything-you-need-to-know), with `payable(_to).transfer(_amount)`: line 136 of contracts/VaultFactory.sol in Sourcify's record, https://sourcify.dev/server/v2/contract/137/0x4760847023fa0833221ae76E01Db1E483A5D20e0?fields=sources. The Linea record (line 226) and the repository's main branch (line 232) use `call{value: _amount}` there instead. Solidity's `transfer` forwards a fixed 2,300 gas and reverts on failure: https://docs.soliditylang.org/en/latest/units-and-global-variables.html#members-of-address-types
   - removeCollateral pays out the token itself: in the Polygon VaultFactory's Sourcify record, Vault.removeCollateral ends with `IERC20(_collateral).safeTransfer(_to, _amount)` (contracts/Vault.sol line 149, https://repo.sourcify.dev/137/0x4760847023fa0833221ae76E01Db1E483A5D20e0), so called with the WMATIC address it sends WMATIC to `_to`, not POL.
   - Apart from formatting, the deployed VaultFactory's removeCollateral, repay, closeVault and isCollateralSupported, and Vault's removeCollateral and repay, match the repository's main branch on both chains (Sourcify `?fields=sources` records above, compared on 9 December 2026).
6. On 9 December 2026 DEX Screener's API returned no pair for either EURO3 address (`{"schemaVersion":"1.0.0","pairs":null}`). Source: https://api.dexscreener.com/latest/dex/tokens/0x3F817b28Da4940F018C6b5c0A11C555ebB1264f9,0xA0e4c84693266a9d3BBef2f394B33712c76599Ab
7. Steps 1 and 2 are reads, steps 3 to 5 are transactions. Source: this page.
   - Steps 1 and 2 use **Read Contract** and ask for no wallet connection.
   - Steps 3, 4 and 5 each use **Write Contract** and each tells you to connect your wallet.
8. Polygon's native token is POL, formerly MATIC: since 4 September 2024 every transaction on Polygon PoS uses POL as
   its gas token. Source: Polygon, "MATIC to POL migration is now live",
   https://polygon.technology/blog/matic-to-pol-migration-is-now-live-everything-you-need-to-know.

Corrected on 8 December 2026: this page said every step costs gas, and called Polygon's native token MATIC.
Corrected on 9 December 2026: step 1 named a function the contract does not have, and this page did not say that a vault with debt limits how much you can withdraw. Its summary line now says what each contract function does, that condition included.
Corrected on 10 December 2026: the summary line dropped a general sentence about the VaultFactory's functions that could not be checked as written, and the code readings now rest on 9 December only, the day whose requests and responses are published.
