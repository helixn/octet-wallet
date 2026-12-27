# Octet — desktop wallet

The official wallet of the **Octet** network (protocol ticker `VC`,
`vc1…` addresses): transparent balances, a closed pool, mining, your own
node, a non-custodial exchange and P2P swap — in one app. Keys and the seed
phrase never leave your machine.

![Wallet intro film](assets/intro.jpg)

The network currently runs as a **testnet**: the coin carries no price and no
obligations, and testnet parameters may be reset during development.

## What's inside

### Wallet
Balance, `vc1…` address, send and receive. Incoming payments can be credited
to your public commit — a payment code you are free to share. The 24-word
seed (BIP-39, optional 25th passphrase word) is generated and stored only on
your computer.

![Wallet](assets/wallet.jpg)

### Mining
Setup guide and one-click launch of `gpu_miner`, solo or against a pool,
with job stats.

![Mining](assets/mining.jpg)

### Node
Launch and supervise a local full node (RPC on `127.0.0.1:9332`): height,
peers, mempool and chain parameters. The wallet can start the node for you.

![Node](assets/node.jpg)

### Pool
Built-in mining pool: miners connect to the pool address, the pool serves
node jobs, fees are tracked by commit.

![Pool](assets/pool.jpg)

### Exchange
Non-custodial `Octet/USDT` order book from [octethq.store](https://octethq.store):
place limit orders straight from the wallet — funds stay in your hands until
the trade matches.

![Exchange](assets/exchange.jpg)

### Swap (P2P)
A bulletin board between wallets — no exchange, no middleman. An offer
(amount, price, Telegram contact) is signed by your ML-DSA-65 key and lives
for 15 minutes; discovery runs over your local network and any explicitly
typed `IPv4:19473` peers. Settlement happens between the two people directly.

**Honestly:** it is only a bulletin board. The wallet never holds funds,
never guarantees a deal and cannot see how the trade ends — check amount,
price and the counterparty yourself.

![P2P swap](assets/swap.jpg)

### Appearance
A dozen themes (Vice City, NFS, Minecraft, Far Cry, CS:GO, Aurora, Noir…)
and a cinematic intro film, skippable with Esc.

![Themes](assets/theme.jpg)

### About the coin
Network parameters, links and version on one screen.

![About](assets/about.jpg)

## Network

| Parameter | Value |
|---|---|
| Network | testnet |
| Consensus | OctetHash (Proof of Work) |
| Transaction signatures | ML-DSA-65 (post-quantum) |
| Addresses | `vc1…` (Bech32, checksummed) |
| Ticker | Octet (`VC`) |
| Unit | DEC6: 1 Octet = 1,000,000 units |
| Block time | ~60 seconds |
| Block subsidy | 32 Octet, halving each epoch |
| Emission epochs | 6 × 2,000,000 blocks, then zero forever |
| Hard supply cap | 126,000,000 Octet |
| Genesis | `f69e764387a3bf1b232bc5014a326ec9bf4fd8ce3da38aa4e629f526b1d7111f` |
| Bootnode | `octethq.store:443` |

## How the network defends itself

- **Post-quantum signatures.** Every transaction is signed with ML-DSA-65
  (FIPS 204) — the NIST-standardised lattice scheme designed to stay secure
  even against future quantum computers. Coins cannot be spent or moved
  without the secret key; forged or mutated transactions are rejected at
  consensus level.
- **Genesis-bound signatures.** Transaction and P2P-offer signatures include
  the chain's genesis hash, so nothing signed on one network can be replayed
  on another.
- **Work-based consensus.** OctetHash PoW with retargeting every 10 blocks
  and a strict 1 MiB block cap: rewriting history would require redoing the
  proof-of-work of every block after it.
- **Unchangeable supply rules.** 60-second blocks, 32 Octet per block,
  halving every 2,000,000 blocks, hard cap 126,000,000 Octet, mining ends
  after six epochs — enforced by consensus code, not by trust.
  Integer DEC6 arithmetic leaves no room for rounding exploits.
- **Non-custodial by design.** Keys are generated locally and never
  transmitted. Exchange orders and P2P offers cannot move funds by
  themselves; every value transfer needs your fresh signature.
- **Checksummed addresses.** A mistyped `vc1…` address fails its Bech32
  checksum instead of silently burning funds.

No software is unbreakable, and this is a live testnet under continuous
audit and testing — but every layer above is enforced by protocol rules,
not by promises.

## Fourteen reasons to like it

1. Post-quantum (ML-DSA-65) transaction security today, not "later".
2. Its own audited-by-design PoW algorithm — OctetHash.
3. Fast ~60-second blocks.
4. Predictable, halving-based supply.
5. Your own full node runs from inside the wallet.
6. Built-in mining pool — spin yours up in minutes.
7. GPU mining wired in: solo or pool, straight from the UI.
8. Non-custodial exchange integration — orders without depositing coins.
9. P2P swap board with cryptographically signed offers.
10. A closed (shielded) pool is already testing in the wallet.
11. Full key custody with you: 24-word BIP-39 + optional passphrase.
12. Interface in 10 languages.
13. Native app for Windows, Linux and Apple Silicon — no Electron, no
    browser bundled, no background server.
14. Every release is built by CI and checked by 1,000+ automated tests.

## Install

Fresh installers live in the [`wallet/`](wallet) directory; exact names,
sizes and SHA-256 digests are in
[`wallet/manifest.json`](wallet/manifest.json).

| Platform | File |
|---|---|
| Windows x86_64 | `wallet/Octet-0.3.0-windows-x86_64.exe` |
| Linux x86_64 | `wallet/Octet-0.3.0-linux-x86_64.tar.gz` |
| macOS arm64 | `wallet/Octet-0.3.0-macos-arm64.zip` |

Verify before running:

```bash
sha256sum Octet-0.3.0-windows-x86_64.exe   # must match manifest.json
```

Direct downloads (work with any downloader, no git needed):

```
https://media.githubusercontent.com/media/helixn/octet-wallet/main/wallet/Octet-0.3.0-windows-x86_64.exe
https://media.githubusercontent.com/media/helixn/octet-wallet/main/wallet/Octet-0.3.0-linux-x86_64.tar.gz
https://media.githubusercontent.com/media/helixn/octet-wallet/main/wallet/Octet-0.3.0-macos-arm64.zip
```

If you clone the whole repository, installers are stored in Git LFS
(`>100 MB` each), so `git-lfs` must be installed.

## Where wallet data lives

- Windows: `%APPDATA%\Octet`
- Linux, macOS: `~/Octet`

Never share your 24 words with anyone. Whoever learns them takes your funds;
there is no support desk that can restore anything.

## Emission — what gets mined, and for how long

Supply is fixed by consensus code, from genesis, with no exceptions:

| Epoch | Height range | Block reward | Epoch supply | Epoch length* |
|---|---|---|---|---|
| 1 | 0 – 1,999,999 | 32 Octet | 64,000,000 | ≈ 3.8 years |
| 2 | 2,000,000 – 3,999,999 | 16 Octet | 32,000,000 | ≈ 3.8 years |
| 3 | 4,000,000 – 5,999,999 | 8 Octet | 16,000,000 | ≈ 3.8 years |
| 4 | 6,000,000 – 7,999,999 | 4 Octet | 8,000,000 | ≈ 3.8 years |
| 5 | 8,000,000 – 9,999,999 | 2 Octet | 4,000,000 | ≈ 3.8 years |
| 6 | 10,000,000 – 11,999,999 | 1 Octet | 2,000,000 | ≈ 3.8 years |
| — | 12,000,000+ | **0 forever** | 0 | — |

\* one block ≈ 60 s, so an epoch of 2,000,000 blocks ≈ 3.8 years.

- At the current rate the network mints **≈ 16.82 million Octet per year**
  (32 Octet × 525,600 blocks/year).
- The reward halves every 2,000,000 blocks.
- **Hard cap: 126,000,000 Octet — ever.**
- Emission completes in **≈ 22.8 years**; after that no new Octet can ever
  be created by mining. Fees only.

## Roadmap

- shielded (private) pool — currently testing;
- P2P offer relay beyond the local network;
- mainnet.
