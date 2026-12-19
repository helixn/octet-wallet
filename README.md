# Octet (VC)

Testnet coin with a shielded-pool roadmap: OctetHash PoW consensus, ML-DSA-65
(post-quantum) transaction signatures, transparent and shielded transfers.

The coin is named Octet. The ticker `VC` and the address prefix `vc1…` are
protocol identifiers and stay unchanged.

This repository publishes ready-to-run wallet installers only.

## Downloads

| Platform | File |
|---|---|
| Windows x86_64 | `wallet/Octet-0.2.0-windows-x86_64.exe` |
| Linux x86_64 | `wallet/Octet-0.2.0-linux-x86_64.tar.gz` |
| macOS arm64 | `wallet/Octet-0.2.0-macos-arm64.zip` |

Exact names, sizes and SHA-256 digests: [`wallet/manifest.json`](wallet/manifest.json).
Verify a download before running it:

```
sha256sum Octet-0.2.0-windows-x86_64.exe   # must match manifest.json
```

Wallet data (keys, seeds) is stored only on your machine:
`%APPDATA%\Octet` (Windows), `~/Octet` (Linux, macOS). Never share it.
On first start the wallet copies the data of an earlier `ViceCity` release
into the new location; the old directory is left untouched.

## Source code

The node and wallet source are not published in this repository; request
access from the project owner. Exchange: `https://octethq.store`.

## License

MIT — see [LICENSE](LICENSE).
