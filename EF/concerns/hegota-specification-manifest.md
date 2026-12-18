# Hegotá activation requires a dependency-complete, version-pinned specification manifest

**Review Date:** 16 December 2026

## Concern

EIP-8141 lists EIP-7851 as a requirement, but the EF status pages list EIP-8141 as scheduled for Hegotá and EIP-7851 as declined.

The `hegota-devnet-0` test network includes both EIPs, but the sources do not explain how Hegotá will meet this requirement.

## Potential risk

Activating EIP-8141 without EIP-7851 would leave a required dependency missing. Safety claims must identify the exact specification and test versions used.

## Source review

1. **EIP-8141 declares EIP-7851 as a requirement.** The `requires` field in [EIP-8141 at `2a8d5a46`](https://github.com/ethereum/EIPs/blob/2a8d5a46622e01fe04eb602965c33fdd1cc6d57f/EIPS/eip-8141.md) includes EIP-7851.

2. **The EF pages show different upgrade statuses.** The [EIP-8141 brief](https://pq.ethereum.org/briefs/eip8141/) says “Scheduled for Hegotá,” while the [EIP-7851 brief](https://pq.ethereum.org/briefs/eip7851/) says “Included in hegota-devnet-0 scope. Declined for Hegotá.” Both snapshots were dated 15 December.

3. **The test-network release does not resolve the Hegotá status conflict.** [`tests-hegota-devnet@v0.1.0`](https://github.com/ethereum/execution-specs/releases/tag/tests-hegota-devnet%40v0.1.0) identifies exact specification revisions for EIP-8141, EIP-7851, EIP-8151, and EIP-8483. This test configuration does not establish which EIPs will activate together on Ethereum's main network.

## Recommended action

Clarify how Hegotá will satisfy EIP-8141's requirement for EIP-7851, and make the final activation list consistent with that requirement.
