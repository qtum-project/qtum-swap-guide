![Qtum Wallet swap risks guide](assets/qtum-wallet-core-staking-swap-download-article-banner.png)

# Qtum Wallet Swap Risks and Custody

Price moves, settlement custody, irreversible transfers and conditional refunds.

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


Run the official build only: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and verify its checksum before you swap.

A swap carries risks that a simple send does not. The price can move, the swapped amount sits with a routing service during settlement, blockchain transfers are irreversible and refunds are conditional. Read each one before you confirm a trade.

<!-- ARTICLE-BODY-BEGIN -->

## Price and stablecoin risk

The value of QTUM, Bitcoin and USDT can change quickly and by large amounts. A swap executes at the rate shown at the time, and the rate can differ by the time you check your balance. USDT is a stablecoin designed to track a reference value, and stablecoins can lose their peg. Treat USDT as a digital asset with its own risks.

Run the official build only: <a href="https://github.com/qtum-project/qtum-wallet/releases/latest">download the latest Qtum Wallet release</a> and verify its checksum.

## Custody during settlement

Qtum Wallet is self-custodial: your private keys and recovery phrase stay on your device. A swap differs for a short period. During settlement, custody of the swapped amount transfers temporarily to an automated routing service. You accept that the service holds the amount in that period; it does not hold ongoing balances and can send the destination asset only to your receiving address.

The four stages are laid out in <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap.md">how Qtum Wallet swaps work</a>.

## Irreversible transfers and network delays

Transactions on public blockchains are generally irreversible. Once a transfer is broadcast and confirmed, the wallet and the routing service cannot cancel it. If you send funds to the wrong address, the wrong network or the wrong asset, the funds may not be recoverable. Support reviews such cases but cannot promise that funds can be returned.

Networks can be slow or congested, fees can rise sharply and software can contain bugs, so keep the wallet updated and check the status of each swap before you act on it. The failure cases are listed in <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-failed.md">Qtum Wallet swap failed: causes and fixes</a>.

## Refunds are conditional

Refunds are conditional. A refund may be issued when the published conditions are met, and it is not guaranteed in every case. Sending funds on an unsupported network, to the wrong address or after the time limit reduces or removes the chance of a refund.

The conditions and the request route are in <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-refund.md">how Qtum Wallet swap refunds work</a>.

## FAQ

### Is the Qtum Wallet swap safe?

The wallet keeps your keys on your device, and the swap runs on published rules. Risks remain: price movement, the custody period during settlement, irreversible transfers, network delays and conditional refunds.

### Who holds my coins during settlement?

The automated routing service holds the swapped amount for the short settlement period, then sends the destination asset to your receiving address.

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
- [Qtum Wallet swap failed: causes and fixes](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-failed.md)
- [How Qtum Wallet swap refunds work](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-refund.md)
- [Qtum Wallet release v30.4](https://github.com/qtum-project/qtum-wallet/releases/latest)
