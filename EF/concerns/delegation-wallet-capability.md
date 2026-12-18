# Migration guidance should distinguish existing delegations by wallet capability

**Review Date:** 16 December 2026

## Concern

EIP-8141's default-code set-delegate example applies to an account without deployed code or an EIP-7702 delegation indicator. It therefore cannot be applied unchanged to an existing delegated account.

An existing delegation does not itself establish a migration gap. If its wallet already supports PQ authorization, EIP-7851's `SETSELFDELEGATE` can disable old-key authority while retaining or changing the delegate. The relevant distinction is the wallet's authorization capability, not merely the presence of a delegation.

**Open question:** Is there a reference flow for migrating an existing EIP-7702 account whose delegate cannot initialize or authorize the intended PQ key? The first-delegation example does not establish that flow.

## Potential risk

Migration tooling that treats every existing delegation as equivalent could either apply the first-delegation example outside its stated scope or unnecessarily redelegate an account whose wallet already supports the required PQ authorization.

## Source review

1. [EIP-8141 at `2a8d5a46`, Default code](https://github.com/ethereum/EIPs/blob/2a8d5a46622e01fe04eb602965c33fdd1cc6d57f/EIPS/eip-8141.md#default-code) limits default code to accounts with neither deployed code nor an EIP-7702 delegation indicator.

2. Example 1c, added in merged [EIPs PR #12853](https://github.com/ethereum/EIPs/pull/12853), uses set-delegate to give a codeless account its first ECDSA-disabled delegation, followed by an atomic wallet-initialization frame.

3. [EIP-7851 at `2a8d5a46`](https://github.com/ethereum/EIPs/blob/2a8d5a46622e01fe04eb602965c33fdd1cc6d57f/EIPS/eip-7851.md#specification) allows `SETSELFDELEGATE` from an existing EIP-7702 delegation, writes the ECDSA-disabled `0xef0101 || delegate_address` indicator, and permits a new delegate address. Its rationale also states that wallet code can update the delegate while ECDSA remains disabled.

