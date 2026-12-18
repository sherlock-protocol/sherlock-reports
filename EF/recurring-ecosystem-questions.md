# Ecosystem Questions on the PQ Transition

## 1. What constitutes a completed PQ migration?

Delegation, installing a PQ key, and retiring the old key are distinct steps and do not provide the same security guarantees. Clear terminology would help wallet teams explain what each step changes and which authorization paths remain outside its scope.

## 2. Which account types require a different migration path?

Stealth and one-time accounts ([EIP-7851 Security Considerations](https://github.com/ethereum/EIPs/blob/2a8d5a46622e01fe04eb602965c33fdd1cc6d57f/EIPS/eip-7851.md#security-considerations)), existing delegated accounts, and unmigrated accounts ([EIP-8425 seed recovery](https://github.com/ethereum/EIPs/blob/90057c79865445b7aaacd80698d5e67532aef6fd/EIPS/eip-8425.md#seed-recovery)) show that the standard EOA flow does not describe every account. Guidance by account class would help distinguish supported same-address migration from cases requiring asset transfers or an application-specific approach. Recovery eligibility is a related but separate question.

## 3. How should applications handle authorizations created before migration?

EIP-8151 discusses [ERC-2612 permits](https://github.com/ethereum/EIPs/blob/aa898f9d7fb96663cb153d90f97319749a0bffa0/EIPS/eip-8151.md#motivation) and contracts that perform [ECDSA recovery in application code](https://github.com/ethereum/EIPs/blob/aa898f9d7fb96663cb153d90f97319749a0bffa0/EIPS/eip-8151.md#application-level-ecdsa-verification). Developers need to determine whether existing authorizations remain valid, can be vouched for, or must be replaced, particularly when the consuming contract cannot be upgraded.

## 4. How should stateful signing work across backups, failover, and multiple signer instances?

For stateful schemes (e.g. XMSS), restoring a key without trustworthy signing state can be unsafe; leanSPHINCS itself is stateless, so for it the relevant state is the per-key signing-limit count. Shared requirements and test cases would give client and signer implementations a common baseline for these scenarios.

## 5. What assurance can implementers claim for leanSPHINCS today?

The published security analysis provides classical single-user and multi-user bounds for the specified model and parameter sets; no quantum-adversary bound is published (quantum proofs are open draft PRs #102, #103 and #113). That scope should be explicit so that formal verification of particular properties is not confused with a comprehensive implementation or quantum-security guarantee.
