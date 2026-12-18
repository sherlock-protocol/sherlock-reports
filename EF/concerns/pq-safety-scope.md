# “Post-quantum safe” needs a clearly defined scope

**Review Date:** 16 December 2026

## Concern

The [EF Specs Team’s 4 December post](https://github.com/ethereum/protocol-specs-website/blob/07f161bb99a83914e6b1b0a7a314995f3cdf5bf0/docs/blog/posts/2026-12-03_specs-hegota-pqai-stance.md#eip-8151-account-code-restricted-ecrecover--eip-keep-) states: “neither transactions nor permits signed with the old key can move its funds” and “migrate and you are safe.” The permits claim exceeds EIP-8151’s stated precompile boundary, while EIP-8141 documents a separate residual path through canonical paymasters.

## Potential risk

A user relying on the unqualified safety statement could leave assets exposed through three residual paths:

1. **Frame wallet authorization:** an ordinary old-key ECDSA signature supplied through `SECP256K1_VERIFIER` can still authorize spending if the wallet retains a branch accepting it.
2. **Canonical paymasters:** an old-key signature can authorize gas sponsorship after migration, allowing an attacker to consume the paymaster’s balance.
3. **Independent ECDSA recovery:** an application that performs recovery without precompile `0x01` can continue accepting old-key signatures. If that signature alone authorizes a transfer or withdrawal, the associated assets remain exposed.

## Source review

1. **EIP-7851 — protocol-level retirement.** Its [specification](https://github.com/ethereum/EIPs/blob/7620737a0a26514306408f51e55d6f00160a5d4a/EIPS/eip-7851.md#specification) disables old-key ECDSA transactions and EIP-7702 delegation changes.

2. **EIP-8141 — canonical paymasters.** Its [security considerations](https://github.com/ethereum/EIPs/blob/2a8d5a46622e01fe04eb602965c33fdd1cc6d57f/EIPS/eip-8141.md#accounts-after-set-delegate) document this residual path: `HASCLAIM` does not inspect account code, so a canonical paymaster checking the old secp256k1 key continues accepting it after migration. The EIP explicitly advises withdrawing before migration. The same `HASCLAIM` behavior leaves an old-key Frame signature usable where wallet code retains an ECDSA-accepting branch.

3. **EIP-8151 — precompile boundary.** Its [application-level ECDSA discussion](https://github.com/ethereum/EIPs/blob/aa898f9d7fb96663cb153d90f97319749a0bffa0/EIPS/eip-8151.md#application-level-ecdsa-verification) states that recovery implemented in application code, including pure-Solidity implementations, bypasses the modified precompile restriction. Ordinary applications calling `ecrecover` use precompile `0x01` and are covered.

These EIPs are Drafts at the cited revisions. The paymaster case applies where EIP-8141 is active.

## Recommended action

Scope the blog’s guarantee to the protocol-level paths disabled by migration. Briefly note that canonical paymasters and independent application-level ECDSA verification may retain old-key authorization, and direct users to the relevant application or wallet guidance for those cases.
