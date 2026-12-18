# Guidance and Resources

## Reference migration example

A reference wallet profile with shared migration vectors would help independent implementations verify PQ-key installation and user-intent handling. This would complement, rather than standardize, existing wallet account architectures.

Proposed Example 1c in [EIPs PR #12853](https://github.com/ethereum/EIPs/pull/12853) provides a starting point.

## Receipt interpretation

After an atomic batch rolls back, an earlier frame's receipt may retain `status = 1` even though its state changes (e.g. token approvals) were reverted. Wallets, explorers, and automation systems should evaluate the complete batch rather than interpret an isolated frame status as a committed effect.

A rolled-back token-approval example and a receipt-consumer test would make this distinction clear. [EIP-8141 receipt encoding](https://github.com/ethereum/EIPs/blob/2a8d5a46622e01fe04eb602965c33fdd1cc6d57f/EIPS/eip-8141.md#receipt-encoding)

## Account-state recognition vectors

Publish reusable consumer test vectors for wallets, indexers, explorers, and relayers covering empty code, ordinary contract code, `0xef0100` and `0xef0101` delegations, and malformed or near-miss indicators. Include the expected `EXTCODESIZE`, `EXTCODEHASH`, and `EXTCODECOPY` results, plus negative and boundary cases.

This would catch integrations that recognize only EIP-7702 delegations and misclassify migrated accounts.
