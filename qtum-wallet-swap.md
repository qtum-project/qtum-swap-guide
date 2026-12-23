![Qtum Wallet swap guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# How Qtum Wallet Swaps Work

Follow a swap from quote to payout and see where custody sits.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Swaps run in the current release: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it before you start.

A swap in Qtum Wallet has four stages: you request a quote, you confirm and broadcast a deposit, the routing service settles the trade and the payout arrives at your receiving address. The wallet shows the status of each swap in its history.

<!-- ARTICLE-BODY-BEGIN -->

## The four stages of a swap

A swap in Qtum Wallet has four stages: you request a quote; you confirm and broadcast a deposit; the routing service settles the trade; the payout arrives at your receiving address. Each stage has its own status in the wallet's swap history.

Swaps run in the current release: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it.

Stage one is the quote. You choose the pair and the amount, and the wallet shows the amount you will receive, the fees and the network you will use. The quote is locked for a limited time shown on screen; if it expires before you confirm, request a new one.

Stage two is the deposit. When you confirm, the wallet builds the transaction and signs it with your private key on your device. It sends the source asset to a one-time settlement deposit address created for that order. The key never leaves the device, and the routing service never sees your recovery phrase.

Stage three is settlement. Once your deposit reaches the required number of confirmations on its chain, the routing service converts and sends the destination asset to your receiving address. Settlement typically takes between 2 and 15 minutes, depending on network conditions.

## Where custody sits during settlement

During settlement the swapped amount is held by the automated routing service. This is a short period: the service does not hold ongoing user balances and can send the destination asset only to the receiving address set for your order.

The full risk picture for a swap is in <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-risks.md">Qtum Wallet swap risks and custody</a>.

## What the costs and checks look like

Before you confirm, the screen lists the network fee, the service fee inside the rate and the slippage tolerance. <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-fees.md">Qtum Wallet swap fees explained</a> breaks down each figure.

USDT needs the right network. <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-networks.md">USDT networks supported by Qtum Wallet swaps</a> lists the three that work and the ones that do not.

If something goes wrong, <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-failed.md">Qtum Wallet swap failed: causes and fixes</a> describes the next step.

## Before you request a quote

Check that the wallet is fully synced and up to date, that you hold the source asset plus the coin needed for the network fee, and that the destination address and network are what you intend. Read the confirmation screen before you sign.

## FAQ

### How does a Qtum Wallet swap work?

You request a quote, confirm and send the source asset to a one-time deposit address, the routing service settles the trade, and the destination asset arrives at your receiving address.

### Does the wallet hold my keys during a swap?

Your private key stays on your device. During settlement the swapped amount is held by the routing service, then paid to your receiving address.

<!-- ARTICLE-BODY-END -->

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


## Related guides

- [Qtum Wallet swap fees explained](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-fees.md)
- [USDT networks for Qtum Wallet swaps](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-networks.md)
- [Qtum Wallet swap failed: causes and fixes](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-failed.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
