![Qtum Wallet swap coins guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# Which Coins Can You Swap in Qtum Wallet?

The supported swap assets, the three USDT networks and what each pair needs.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Swaps run in the current release: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it before you open the swap screen.

Qtum Wallet swaps QTUM, BTC and USDT. USDT trades on three networks, and each network has its own deposit format and fee coin. Pick the pair and the network that match the asset you hold, and keep a small amount of the native coin for the network fee.

<!-- ARTICLE-BODY-BEGIN -->

## Assets the swap supports

Qtum Wallet swaps QTUM, BTC and USDT. QTUM is the native coin of the Qtum network, BTC is Bitcoin and USDT is the dollar-linked stablecoin. The wallet shows the supported pairs when you open the swap screen.

Swaps run in the current release: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it.

## USDT on three networks

USDT trades on the network where it sits: Ethereum (ERC-20), TRON (TRC-20) or Qtum (QRC-20). The wallet shows the correct deposit format for each network you select. USDT on BEP-20, Solana or Polygon is not supported, and sending it to a swap deposit address can lose the funds.

The full list of supported USDT networks and their fee coins is in <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-networks.md">USDT networks supported by Qtum Wallet swaps</a>.

## What you need in the source wallet

You need enough of the source asset to cover the swap and a small amount of the network's native coin for the fee. For QTUM that is QTUM for both. For Bitcoin or USDT you need that asset plus the native coin of its network. The confirmation screen shows which coin pays the fee.

The cost breakdown for a swap appears in <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-fees.md">Qtum Wallet swap fees explained</a>.

## Step-by-step for a QTUM to USDT swap

Open the swap screen, choose QTUM as the source and USDT as the destination, enter the amount and pick the USDT network you want. Check the quote, confirm and send the deposit from your wallet.

The walkthrough on <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-btc-usdt.md">swapping QTUM for BTC or USDT</a> shows every screen in the wallet.

## FAQ

### Can I swap a QRC20 token other than USDT?

The swap supports QTUM, BTC and USDT. Other QRC20 tokens can be held and sent in the wallet but are not swap assets.

### Which USDT network should I pick?

Pick the network that matches where your USDT sits today: ERC-20 for Ethereum, TRC-20 for TRON and QRC-20 for Qtum.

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
- [How to swap QTUM for BTC or USDT](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-btc-usdt.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
