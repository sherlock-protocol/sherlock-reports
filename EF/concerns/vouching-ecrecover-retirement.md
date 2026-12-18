# Vouch-based compatibility ends when `ecRecover` is retired

**Review Date:** 16 December 2026

## Concern

EIP-8151 allows migrated accounts to vouch for legacy signatures so contracts using `ecRecover`, including fixed-owner multisigs, can continue operating. Draft EIP-8425 would remove `ecRecover` entirely, ending vouch-based authorization. A compatibility assessment based only on EIP-8151 therefore omits the later retirement dependency.

## Potential risk

Assets could become inaccessible if a contract depends solely on vouched `ecRecover` and no replacement authorization path or asset exit is completed before EIP-8425 activation. Independent authorization paths are unaffected. This is a future dependency on a Draft EIP, not current breakage.

## Source review

1. [EIP-8151’s vouching specification](https://github.com/ethereum/EIPs/blob/aa898f9d7fb96663cb153d90f97319749a0bffa0/EIPS/eip-8151.md#vouched-signatures) permits temporary approval of legacy signatures. Its [motivation](https://github.com/ethereum/EIPs/blob/aa898f9d7fb96663cb153d90f97319749a0bffa0/EIPS/eip-8151.md#motivation) names fixed-owner multisigs as a use case.

2. [EIP-8425’s retirement rules](https://github.com/ethereum/EIPs/blob/90057c79865445b7aaacd80698d5e67532aef6fd/EIPS/eip-8425.md#retirement-rules) state that `ecRecover` will be removed entirely. Its security considerations warn that contracts whose only withdrawal path relies on `ecRecover` may prevent users from accessing assets.

## Recommended action

Issue a protocol-facing notice that vouching ends if draft EIP-8425 removes `ecRecover`. Require affected protocols to publish an asset-migration or replacement-authorization plan before retirement, with the applicable deadline once activation is scheduled.
