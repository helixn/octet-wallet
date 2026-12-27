# Octet Wallet

**English** · [Русский](README.ru.md) &nbsp; | &nbsp; [Downloads and SHA-256 checksums](wallet/manifest.json)

Octet is a desktop wallet for the Octet network. It signs payments on your computer with **ML-DSA-65**, a post-quantum digital signature scheme. You can verify payments with your own node, manage transparent and shielded balances, and find other users’ exchange offers directly.

**Download Octet 0.3.0** &nbsp; [Windows x64](https://media.githubusercontent.com/media/helixn/octet-wallet/main/wallet/Octet-0.3.0-windows-x86_64.exe) &nbsp; · &nbsp; [macOS for Apple Silicon](https://media.githubusercontent.com/media/helixn/octet-wallet/main/wallet/Octet-0.3.0-macos-arm64.zip) &nbsp; · &nbsp; [Linux x64](https://media.githubusercontent.com/media/helixn/octet-wallet/main/wallet/Octet-0.3.0-linux-x86_64.tar.gz)

> **Testnet.** Balances and network parameters may reset. Test coins have no guaranteed value or right of redemption. Use test funds only.

## Why post-quantum signatures matter now

When you send Octet, your wallet signs the payment details. Each node checks the signature against the transfer. Change the destination or amount after signing and the check fails.

A sufficiently powerful quantum computer could one day let an attacker forge some widely used digital signatures. In a cryptocurrency network that relies on those signatures, nodes could accept a transfer the owner never approved.

Nobody knows when such a machine will exist. **Changing how a network authorizes payments takes time.** Wallets must be able to create the new signatures, nodes must agree on how to verify them, and holders may need to move funds to new addresses. [NIST recommends starting the transition now](https://csrc.nist.gov/projects/post-quantum-cryptography).

Octet already uses **ML-DSA-65** for transaction signatures on its testnet. You can create a wallet, send a payment and have a node verify it under that standard today. [NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) defines the signature scheme. It does not certify the wallet or protect a device whose keys have been stolen.

![Octet Wallet showing transparent, shielded and total balances alongside receiving addresses](assets/wallet.jpg)

## Payments and recovery

**Check the address before sending.** A transparent payment uses a `vc1…` address or its equivalent payment code. The amount is public. For a shielded payment, use the recipient’s `vcp1…` address. The wallet recognizes the address type and shows the transfer mode before you send. Shielded transfers are experimental.

**Encryption for the recipient.** For shielded payments, Octet uses ML-KEM-768 to help establish the key that encrypts the payment details for the recipient. [NIST FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) describes ML-KEM.

**Back up your keys before switching wallets.** If you create a wallet with a 24-word recovery phrase, record the words offline in order. Keep the optional passphrase separately if you set one. Creating or restoring a wallet can replace the active keys, so back up an existing wallet first.

> **Using a shielded address?** The 24 words alone cannot recreate the original key needed to receive shielded payments. After the shielded address appears, keep an encrypted offline backup of `wallet.json`. This file contains private keys. Never share it, your words or your passphrase.

Wallet data is stored in `%APPDATA%\Octet` on Windows and `~/Octet` on macOS and Linux.

## Exchange and P2P offers

| | Swap · direct P2P | Exchange · Octet/USDT |
|---|---|---|
| Find a price | Search signed offers by direction and amount, best price first. | Compare bids and asks in the order book. |
| Place an offer | Publish a signed listing for 15 minutes. No exchange login is required. | Set a limit price in steps of 0.001 USDT per Octet. You can cancel open orders. |
| Settle | You and the other participant arrange payment directly. There is no escrow or automatic transfer. | The operator holds deposits and settles trades against your exchange balance. |

In **Swap**, leave the peers field empty to search your local network. To reach a known participant on another network, enter a reachable IPv4 address and port, for example `192.0.2.10:19473`. Both wallets must be online.

Publishing makes your offer terms, public key and Telegram handle public. The signature lets another wallet check that the terms came from the signing key and have not changed. It cannot verify the person behind the handle, their balance or their willingness to pay.

![Finding and publishing direct Octet and USDT offers in Swap](assets/swap.jpg)

[View the exchange order book](assets/exchange.jpg)

## Verify the network and mine

- **[Run a full node](assets/node.jpg)** to check blocks and transactions on your own computer. Monitor the current height, connected peers and pending transactions to see whether your node is catching up.
- **[Mine with a GPU](assets/mining.jpg)** solo or join a pool. The wallet shows job statistics so you can check that your hardware is working.
- **[Run a mining pool](assets/pool.jpg)** to share work from your node with other miners and track pool fees.

Running a node or mining requires the corresponding software and compatible hardware. Some components require a separate installation.

## Supply and block rewards

Octet uses OctetHash proof of work. The target block interval is **60 seconds**. The current schedule limits issuance to **126 million Octet**. Rewards change at fixed block heights, so the dates depend on actual block times.

| Block heights | New Octet per block | Octet issued in the period |
|---|---:|---:|
| 0–1,999,999 | 32 | 64,000,000 |
| 2,000,000–3,999,999 | 16 | 32,000,000 |
| 4,000,000–5,999,999 | 8 | 16,000,000 |
| 6,000,000–7,999,999 | 4 | 8,000,000 |
| 8,000,000–9,999,999 | 2 | 4,000,000 |
| 10,000,000–11,999,999 | 1 | 2,000,000 |
| 12,000,000 onward | 0 | 0 |

One Octet equals 1,000,000 base units. The protocol ticker is `VC`. [View network information in the wallet](assets/about.jpg).

## Downloads and appearance

Download the package for your operating system above. Before opening it, compare its SHA-256 checksum with the matching filename in the [release manifest](wallet/manifest.json). If they differ, discard the download. The [wallet directory](wallet/) contains the current packages.

The interface supports **10 languages** and [six visual themes](assets/theme.jpg). Each theme has its own colors, cover and [five-second opening film](assets/intro.jpg). Press **Esc** to skip it or turn it off in **Appearance**.
