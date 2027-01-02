# Kiwi Network

**A Layer 1 blockchain you can improve.**

[Website](https://kiwinetwork.org/) · [Kiwi Compute](https://docs.kiwinetwork.org/?lang=en#/compute) · [Devnet guide](https://docs.kiwinetwork.org/?lang=en#/devnet) · [KiwiScan](https://scan.kiwinetwork.org/?network=devnet&lang=en) · [Wallet](https://wallet.kiwinetwork.org/?lang=en)

Kiwi Network is a Layer 1 blockchain for payments and digital assets. With Kiwi Compute, developers can lower fees and share in the savings. They do it by finding a cheaper way to calculate the same result. Once the network adopts the improvement, existing apps benefit automatically.

## One calculation, two receipts

[Kiwi Flow](https://docs.kiwinetwork.org/?lang=en#/flow) calculates how to split a payment between two people. On the public Devnet, two versions of Flow received the same inputs and returned the same shares. The caller paid **31.6% less** with the second version.

| Devnet receipt | Execution | Author reward | Total paid by the caller |
| --- | ---: | ---: | ---: |
| [Block 6 · Flow v1](https://scan.kiwinetwork.org/?network=devnet&lang=en#/compute/6) | 152 WEE | 0 WEE | 152 WEE |
| [Block 118 · Flow v2](https://scan.kiwinetwork.org/?network=devnet&lang=en#/compute/118) | 88 WEE | 16 WEE | **104 WEE** |

Of the 64 WEE saved on execution, the caller kept 48 and the developer earned 16. WEE is the smallest unit on Kiwi.

To check the result, compare `event.args` and `event.output` in the raw blocks [#6](https://scan.kiwinetwork.org/api/devnet/blocks/6) and [#118](https://scan.kiwinetwork.org/api/devnet/blocks/118). You can also check the fees in `event.paidWEE` and the author’s share in `event.bonusWEE`. No wallet or API key is required.

## How a proposal becomes part of the protocol

1. **Propose an improvement.** Developers can submit a lower-cost program for one of [16 eligible functions](https://scan.kiwinetwork.org/?network=devnet&lang=en#/compute), from splitting payments to updating balances.
2. **Verify the result.** The node checks that the program matches the reference calculation for every valid input. Signatures, permissions and consensus remain under the node’s control.
3. **Select the winner.** At the end of a [season](https://docs.kiwinetwork.org/?lang=en#/seasons), the lowest-cost verified improvement wins. It runs from the next block. If no proposal qualifies, the current program stays in place.
4. **Share the savings.** For the five functions apps can call directly, the author earns a share for up to 10,000 calls or until replacement. The 11 internal functions qualify only for sponsor-funded rewards.

## Explore the public Devnet

Dimitri Kaimakliotis is the developer responsible for operating Kiwi Network’s public Devnet.

- [Trace a signed transfer in Postman](https://www.postman.com/kaimakliotis59-2787242/kiwi-network-layer-1-blockchain-devnet-api/collection/52800099-52109a3e-000f-4790-9b92-acb9b45e2011) and check the fee against the balance changes.
- [Inspect a PoQC 5/7 payment](https://scan.kiwinetwork.org/?network=devnet&lang=en#/fast57/b362cbd75ff66aaf7f03a4076c046a46855b4a59ff66afd28be459186b618a44) to see how a recipient spends 6 of 10 test KIWI before the next block. One operator currently manages the seven guardian keys on Devnet.
- [Explore native payments](https://docs.kiwinetwork.org/?lang=en#/payments), shared invoices and scheduled transfers.

**Network status** · `kiwi-devnet-1` is a development network. Test units have no monetary value. Mainnet has not launched.
