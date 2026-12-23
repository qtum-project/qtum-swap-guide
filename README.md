![Qtum Wallet swap guides and how-tos](assets/qtum-wallet-core-staking-swap-download-hub-banner.png)

# Qtum Swap Guide: QTUM, BTC and USDT in Qtum Wallet

10 guides on how swaps work, fees, coins, USDT networks, failed swaps and refunds.

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


> Quote, deposit, settlement, payout. These guides cover each stage and each failure.

## What the Qtum swap guides cover

Qtum Wallet has a built-in swap for QTUM, BTC and USDT. A swap runs in four stages: you request a quote, you confirm and send the source asset to a one-time deposit address, a routing service settles the trade, and the payout arrives at your receiving address. Settlement usually takes between 2 and 15 minutes, depending on network conditions.

This repository explains the whole journey. The first group covers the stages and the supported assets. The second group breaks down the fees, the three USDT networks and the time a swap takes. The third group handles problems: a failed swap, the refund process and the region checks. The last guide sets out the risks, including the short custody period during settlement and the conditional refunds. Each guide is a single task, and each one starts from the current release.

## Swap basics

- [How Qtum Wallet swaps work](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap.md) walks through the four stages and where custody sits during settlement.
- [Which coins can you swap in Qtum Wallet](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-coins.md) lists the supported assets and the three USDT networks.
- [How to swap QTUM for BTC or USDT](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-btc-usdt.md) runs through the screen sequence from quote to payout.

## Fees, networks and timing

- [Qtum Wallet swap fees explained](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-fees.md) breaks down the network fee, the service fee and slippage.
- [USDT networks supported by Qtum Wallet swaps](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-networks.md) explains ERC-20, TRC-20 and QRC-20 and the networks to avoid.
- [How long does a Qtum Wallet swap take](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-time.md) gives the typical settlement window and the reasons for delays.

## When a swap fails

- [Qtum Wallet swap failed: causes and fixes](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-failed.md) explains the common causes and the details support needs.
- [How Qtum Wallet swap refunds work](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-refund.md) explains the conditions and the request route for a refund.

## Availability and risk

- [Qtum Wallet swap availability by country](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-availability.md) explains the region check and what still works in a restricted region.
- [Qtum Wallet swap risks and custody](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-risks.md) covers price moves, settlement custody, irreversible transfers and conditional refunds.

## How the swap fits together

A swap connects two wallets that never talk to each other directly. Your wallet signs a deposit to a one-time address; the routing service waits for the confirmations that the network requires, converts the asset and sends the payout to the address you set for the order. The wallet screen shows the status of each stage, and the swap history keeps the record. If a stage does not finish, the status names the reason, and the failure guide turns that reason into the next step. Read the fees guide before you confirm a trade, so the amount you receive matches what you expected. The availability guide explains the region check, and the risk guide lists the terms to read before you start.

## Questions people ask

### Which USDT networks does the swap accept?

Ethereum (ERC-20), TRON (TRC-20) and Qtum (QRC-20). USDT on other networks is not supported, and the networks guide explains the risk of sending it.

### Who holds the coins during settlement?

Your private key stays on your own device. During settlement the swapped amount is held by the automated routing service, which sends the destination asset to your receiving address.

### Is a refund guaranteed when a swap fails?

No. Refunds are conditional and apply when the published conditions are met. The refund guide explains the cases and the details to send with a request.

### How long does a swap take?

Settlement usually takes between 2 and 15 minutes after the deposit confirms on its network. The timing guide explains why a busy network takes longer.

### Why does the swap screen say the feature is not offered here?

The swap checks your region by IP address and screens wallet addresses against sanctions lists. The availability guide explains the check and what still works.

## How to install Qtum Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe">Qtum-core-wallet-v30.4-win-setup.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `b091d53fc58ca068aa64ef01049272c0032e9c5d1d38c78614a16843d50fc1b6`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg">Qtum-core-wallet-v30.4-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `4c3fca43b54e53c2c54d6da160bffa74b25db37e1e75a5e93e83a697f9cb0fc5`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip && unzip -o app.zip && chmod +x qtum-qt && ./qtum-qt
```

Manual install:
1. Download <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip">Qtum-core-wallet-v30.4-linux.zip</a>.
2. Extract the archive.
3. Run `qtum-qt`.

Check the download: run the command below and compare the result with `c829fc912f44b5fcbed773c273f776046687086ce42dc06c65ec481f9e41636e`.

```bash
sha256sum app.zip
```


## About this guide repository and license

This repository holds the 10 swap guides for Qtum Core Wallet. The application is published in [qtum-wallet](https://github.com/qtum-project/qtum-wallet) under the MIT license. More guides live in [qtum-wallet-guide](https://github.com/qtum-project/qtum-wallet-guide) and [qtum-staking-guide](https://github.com/qtum-project/qtum-staking-guide).
