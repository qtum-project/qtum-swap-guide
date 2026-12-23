![Qtum Wallet swap failed guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# Qtum Wallet Swap Failed: Causes and Fixes

Find the reason code, avoid a second deposit and check the refund route.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


For any retry, use the current release: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it.

Most swaps complete without problems, but some fail. A swap can fail because the price moved beyond your tolerance, because the deposit was not received in time, because funds were sent on an unsupported network, or for other reasons. Each case has its own outcome in the swap history, and some cases qualify for a refund.

<!-- ARTICLE-BODY-BEGIN -->

## Why swaps fail

Most swaps complete without problems, but some fail. A swap can fail because the price moved beyond your tolerance, because the deposit was not received in time, because funds were sent on an unsupported network, or for other reasons. Each case has its own outcome in the swap history.

For any retry, use the current release: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it.

## What to do straight after a failure

Open the swap history in the wallet and note the status and the reason code shown for the order. Do not send a second deposit to the same address; each deposit address is created for one order only and is used for that swap alone.

If the failure came from a wrong network, the transfer may not be recoverable. The supported list and the unsupported networks are in <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-networks.md">USDT networks supported by Qtum Wallet swaps</a>.

## Check the refund conditions

A refund may be issued when the published conditions are met. Refunds are conditional and not guaranteed in every case, so read the failed swaps conditions before you contact support and keep the details of the order.

The full process, from the conditions to the request route, is described in <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-refund.md">how Qtum Wallet swap refunds work</a>.

## Raise a dispute with swap support

Disputes are handled by swap support, not by the wallet itself. Support reviews the transaction records, the quote and the status history and decides against the published conditions. Raise the request through the in-wallet ticket form or the swap support address listed on the security page.

Have these details ready: the swap ID, the transaction ID of your deposit, the amount and asset you sent, the network, the time you sent it and a screenshot of the status shown in the wallet. The expected first response is within 24 to 48 hours.

If the order is still inside its window, check <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-time.md">how long a Qtum Wallet swap takes</a>.

## FAQ

### Why did my swap fail after I sent the deposit?

Common causes are a price move beyond the slippage tolerance, a deposit that arrived after the time limit and a transfer on an unsupported network. The status shown in the wallet names the reason for the order.

### Why is my Qtum Wallet swap stuck?

A swap can sit for a while if the source network is busy. Check the confirmations on the deposit transaction; if the order passes its time limit, it fails or is refunded under the published conditions.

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

- [USDT networks for Qtum Wallet swaps](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-networks.md)
- [How Qtum Wallet swap refunds work](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-refund.md)
- [How long a Qtum Wallet swap takes](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-time.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
