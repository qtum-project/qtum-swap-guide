![Qtum Wallet swap time guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# How Long Does a Qtum Wallet Swap Take?

The typical settlement window and the reasons a swap can run late.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Swap in the current release: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it before you start.

A swap moves through a quote, a deposit, settlement and a payout. Settlement typically takes between 2 and 15 minutes, depending on network conditions, after your deposit reaches the required number of confirmations on its blockchain. The wallet shows the status of each stage in the swap history.

<!-- ARTICLE-BODY-BEGIN -->

## The typical timeline of a swap

A swap moves through a quote, a deposit, settlement and a payout. Settlement typically takes between 2 and 15 minutes, depending on network conditions, after your deposit reaches the required number of confirmations on its blockchain. The wallet shows the status of each stage in the swap history.

Swap in the current release: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it.

## Why times differ between networks

Confirmation times differ between blockchains, so the same swap takes longer on a busy network. A busy network can also raise fees sharply during the wait. The quote is locked for 30 seconds; if the swap has not settled within that window the quote can change or the order can fail under the published conditions.

The four stages are described in detail in <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap.md">how Qtum Wallet swaps work</a>.

The network choices for stablecoins and their fee coins are in <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-networks.md">USDT networks supported by Qtum Wallet swaps</a>.

## When a delay becomes a failure

A deposit that does not arrive within the time limit can fail the swap, and a delayed swap beyond the quote window can be refunded under the conditions. Read the status in the wallet rather than guessing, and do not resend funds while an order is in progress.

What happens next, and how to ask for it, is covered in <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-refund.md">how Qtum Wallet swap refunds work</a>.

## How to check your order

Open the swap history, read the status of the order and, when the payout has been broadcast, look up the payout transaction ID on a public block explorer. Keep the swap ID and the deposit transaction ID if you need to contact support.

## FAQ

### How long does a Qtum Wallet swap take?

Settlement typically takes between 2 and 15 minutes after the deposit confirms, depending on how busy the networks are.

### Why is my swap still pending?

The source network may still be confirming your deposit. Check the confirmation count on the blockchain; a deposit that arrives after the time limit fails or is refunded under the conditions.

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

- [How Qtum Wallet swaps work](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap.md)
- [USDT networks for Qtum Wallet swaps](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-networks.md)
- [How Qtum Wallet swap refunds work](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-refund.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
