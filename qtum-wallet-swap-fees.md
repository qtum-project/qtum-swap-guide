![Qtum Wallet swap fees guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# Qtum Wallet Swap Fees Explained

See the network fee, the service fee and the slippage behind every quote.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


The swap runs in the current release: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it before you swap.

A swap quote carries three costs: a network fee paid to the blockchain validators, a flat service fee built into the rate and the market movement between quote and settlement. The confirmation screen lists each one before you sign.

<!-- ARTICLE-BODY-BEGIN -->

## Three costs on every quote

A swap quote carries three costs: the network fee paid to the blockchain validators, a flat service fee built into the rate, and the market movement between quote and settlement. The confirmation screen shows each one before you sign.

The swap runs in the current release: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it.

## Network fee by chain

The network fee goes to the validators of the blockchain you use, not to the wallet. On Qtum the fee is calculated per kilobyte of transaction data; at the time of writing it is about 0.004 QTUM per kilobyte, and the wallet shows the exact amount. On Bitcoin the fee depends on transaction size and the current fee rate. On Ethereum it depends on gas used and gas price. You may need a small amount of the network's native coin to pay the fee, even when you swap another asset.

Which network you are on matters for more than cost; <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-networks.md">USDT networks supported by Qtum Wallet swaps</a> lists the supported chains.

## Service fee and slippage

The swap carries a flat service fee of 0.5%, built into the quoted rate rather than shown as a separate line. The quote is locked for 30 seconds, and the wallet applies a default slippage tolerance of 1.0%. If the market moves by more than that before the transaction confirms, the swap pauses or is refunded rather than executing at an unfavourable rate.

How the quote becomes a payout is covered in <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap.md">how Qtum Wallet swaps work</a>.

Speed depends on confirmations; <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-time.md">how long a Qtum Wallet swap takes</a> gives the typical range.

## Read the confirmation screen

The screen lists the amount you will send, the amount you will receive, the network fee, the service fee included in the rate and the slippage tolerance. Compare the amount you receive with another service rather than comparing headline percentages.

## FAQ

### What are the Qtum Wallet swap fees?

A network fee set by the blockchain, a 0.5% service fee built into the rate and a 1.0% default slippage tolerance. The confirmation screen shows each figure.

### Does the service fee show as a separate line?

No. The 0.5% service fee is included in the quoted rate, so the amount you receive already reflects it.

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
- [How long a Qtum Wallet swap takes](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-time.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
