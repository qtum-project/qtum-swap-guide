![Qtum Wallet swap networks guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# USDT Networks Supported by Qtum Wallet Swaps

Use ERC-20, TRC-20 or QRC-20, and check the network before you confirm.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Swaps run in the current release: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it before you swap USDT.

USDT exists on many blockchains, and the swap supports three of them: Ethereum (ERC-20), TRON (TRC-20) and Qtum (QRC-20). Sending USDT on the wrong network is the most common cause of loss in a swap, so check the network label on the quote and on the confirmation screen every time.

<!-- ARTICLE-BODY-BEGIN -->

## The three USDT networks

The swap supports USDT on three networks: Ethereum (ERC-20), the most widely used version; TRON (TRC-20), often used for lower-cost transfers; and Qtum (QRC-20), the version held on the Qtum blockchain. Each network has its own deposit address format, fee token and confirmation time, and the wallet shows the right details for the one you select.

Swaps run in the current release: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and install it.

## Networks the swap does not support

The swap does not support USDT on BEP-20 (BNB Smart Chain), Solana or Polygon. Sending USDT on any of those networks to a swap deposit address, or choosing one as the destination, can result in permanent loss. The wallet cannot recover such transfers. Do not assume a network is supported because another wallet or exchange lists it.

If a transfer goes wrong anyway, <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-failed.md">Qtum Wallet swap failed: causes and fixes</a> explains what support can review.

## Check the network before you confirm

Look at the network label on the quote and on the confirmation screen and make sure it matches one of the three networks above. Then check that the deposit address belongs to that network. If you send USDT from an exchange, the withdrawal network must match the one the swap expects.

Reading the quote in full is covered in <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-coins.md">which coins you can swap in Qtum Wallet</a>.

## Common network mistakes and the risks

Sending USDT on the wrong network is the most common cause of loss. Other mistakes include sending from an exchange that does not support the chosen network, copying an address from an old record and selecting a destination that differs from what you meant. The wider risk list is in <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-risks.md">Qtum Wallet swap risks and custody</a>.

## FAQ

### Which USDT networks does Qtum Wallet support for swaps?

Ethereum (ERC-20), TRON (TRC-20) and Qtum (QRC-20).

### What happens if I send USDT on an unsupported network?

The transfer can become permanently lost, and the wallet cannot recover it. Check the network on both sides before you send.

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

- [Which coins can you swap in Qtum Wallet?](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-coins.md)
- [Qtum Wallet swap failed: causes and fixes](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-failed.md)
- [Qtum Wallet swap risks and custody](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-risks.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
