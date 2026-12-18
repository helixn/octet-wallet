# Vice City (VC)

Testnet coin with a shielded-pool roadmap: OctetHash PoW consensus, ML-DSA-65
(post-quantum) transaction signatures, transparent and shielded transfers.

This repository publishes ready-to-run wallet installers only.

## Downloads

| Platform | File |
|---|---|
| Windows x86_64 | `wallet/ViceCity-0.1.0-windows-x86_64.exe` |
| Linux x86_64 | `wallet/ViceCity-0.1.0-linux-x86_64.tar.gz` |
| macOS arm64 | `wallet/ViceCity-0.1.0-macos-arm64.zip` |

Exact names, sizes and SHA-256 digests: [`wallet/manifest.json`](wallet/manifest.json).
Verify a download before running it:

```
sha256sum ViceCity-0.1.0-windows-x86_64.exe   # must match manifest.json
```

Wallet data (keys, seeds) is stored only on your machine:
`%APPDATA%\ViceCity` (Windows), `~/.config/ViceCity` (Linux/macOS). Never share it.

## Source code

The node and wallet source are not published in this repository; request
access from the project owner. Exchange rate service: `http://82.202.159.139:9400`.

## License

MIT — see [LICENSE](LICENSE).
