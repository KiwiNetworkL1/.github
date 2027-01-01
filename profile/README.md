# Kiwi Network

[Website](https://kiwinetwork.org/) · [Devnet guide](https://docs.kiwinetwork.org/?lang=en#/devnet) · [KiwiScan](https://scan.kiwinetwork.org/?network=devnet&lang=en) · [Wallet](https://wallet.kiwinetwork.org/?lang=en) · [Postman collection](https://www.postman.com/kaimakliotis59-2787242/kiwi-network-layer-1-blockchain-devnet-api/collection/52800099-52109a3e-000f-4790-9b92-acb9b45e2011)

Kiwi Network is a **Layer 1 blockchain for programmable payments**. On the public Devnet, developers can split an invoice between two payers, follow each payment and check exactly how much is still due.

**Network status** · `kiwi-devnet-1` is a development network. Its test units have no monetary value. Mainnet has not launched.

## Pay between blocks with PoQC 5/7

Suppose Alice sends Bob 10 test KIWI. Can Bob pay Chloe 6 and keep 4 in change before the next block?

In the Proof of Quorum Coverage pilot, Alice first locks funds in a note on-chain. Five of seven guardians must sign each payment. Bob can then spend the certified output before the next block. A withdrawal credits his available balance once it settles in a block.

[Inspect the 6 KIWI payment in KiwiScan](https://scan.kiwinetwork.org/?network=devnet&lang=en#/fast57/b362cbd75ff66aaf7f03a4076c046a46855b4a59ff66afd28be459186b618a44) · [Read the note guide](https://docs.kiwinetwork.org/?lang=en#/fast)

The guardian service must be reachable. A single operator currently manages all seven guardian keys on Devnet. Block validation uses a separate quorum of six out of eight validators.

## Verify a transfer without a wallet

1. Open [block 154](https://scan.kiwinetwork.org/api/devnet/blocks/154) and find `event.id`.
2. Match the identifier to the [transaction with balance changes](https://scan.kiwinetwork.org/api/devnet/tx/e1f3740bd329f830d0cd992a33d3b54c69337d81e6a2bb8000f97b25f0f67ce1?impact=1).
3. Compare `beforeWEE` and `afterWEE` in the `impact` array. WEE is the smallest unit on Kiwi.

| What changed | Amount in WEE |
| --- | ---: |
| Sender’s balance decreased by | 100,000,091 |
| Recipient’s balance increased by | 100,000,000 |
| Difference recorded in `event.paidWEE` | **91** |

The [public API](https://scan.kiwinetwork.org/api/devnet/head) lets you run these read-only checks without an API key.
