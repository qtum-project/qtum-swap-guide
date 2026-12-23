![Qtum Wallet swap QTUM for BTC or USDT guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# How to Swap QTUM for BTC or USDT in Qtum Wallet

Run the screen sequence for a QTUM swap, from quote to payout.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Install the current build first: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it before you open the swap screen.

A QTUM swap uses the same four stages whatever the destination asset: quote, deposit, settlement and payout. The steps below cover QTUM to USDT and QTUM to BTC, with the checks that prevent the common losses.

<!-- ARTICLE-BODY-BEGIN -->

## Before you start a swap

You need the Qtum Wallet installed and set up, enough of the source asset to cover the swap and a small amount of the network's native coin for the fee. For QTUM that is QTUM for both. For USDT or Bitcoin, you need that asset plus the coin its network uses for fees.

Install the current build first: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it.

## Swap QTUM for USDT step by step

1. Choose QTUM as the source and USDT as the destination.
2. Enter the amount and pick the USDT network you want: ERC-20, TRC-20 or QRC-20.
3. Read the quote: the amount you will receive, the fees and the network.
4. Confirm, then check the one-time deposit address shown and broadcast the deposit from your wallet.
5. Watch the swap history until the payout is broadcast to your receiving address.

The supported networks and the ones to avoid are in <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-networks.md">USDT networks supported by Qtum Wallet swaps</a>.

## Swap QTUM for BTC step by step

Choose BTC as the destination, enter the amount and read the quote. Check the destination address carefully, confirm and send the deposit from the wallet. Bitcoin confirmation times vary with network traffic, so allow more time on a busy day.

Each figure on the confirmation screen is explained in <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-fees.md">Qtum Wallet swap fees explained</a>.

Typical settlement times from quote to payout are in <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-time.md">how long a Qtum Wallet swap takes</a>.

## After the payout arrives

When the payout transaction is broadcast to your receiving address the swap is complete and the funds are back in your sole custody. Check the transaction on a public block explorer with the transaction ID shown in the wallet, and confirm the amount matches the quote.

## FAQ

### How do I swap QTUM for USDT?

Choose QTUM and USDT on the swap screen, pick the USDT network, check the quote, confirm and send the deposit. The payout arrives at your receiving address after settlement.

### How do I swap QTUM for BTC?

Choose BTC as the destination, check the quote and the address, confirm and send the deposit. Settlement typically takes a few minutes after the deposit confirms.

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
- [Qtum Wallet swap fees explained](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-fees.md)
- [How long a Qtum Wallet swap takes](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-time.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
