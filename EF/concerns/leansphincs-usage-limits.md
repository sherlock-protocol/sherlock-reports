# leanSPHINCS usage limits and counting rules differ across specifications

**Review Date:** 16 December 2026

## Concern

EIP-8141 and the leanSPHINCS security model specify different per-key usage limits and counting rules. The limit difference is a version skew: EIP-8141 at `2a8d5a46` pins lean-sphincs at `e03316d`, whose README sets the same 340,000 / 32,610,000 limits; the 130,687 / 33,981,680 figures are the 14 December `b8baf1bf` revision. EIP-8141 counts distinct messages; the security model counts every signing request, including repeats and requests returning no signature.

## Potential risk

A wallet counting distinct messages, or tracking devices separately, can exceed the per-key request limit assumed by the security proof without detecting it.

## Source review

1. [EIP-8141 at `2a8d5a46`](https://github.com/ethereum/EIPs/blob/2a8d5a46622e01fe04eb602965c33fdd1cc6d57f/EIPS/eip-8141.md#leansphincs-signature-limit) sets limits of **340,000 signatures** for the standard profile and **32,610,000** for the automated profile. It states:

   > Signing is deterministic, so signing the same message again reveals nothing new, but every distinct message counts toward the limit.

2. The [leanSPHINCS README at `b8baf1bf`](https://github.com/ethereum/lean-sphincs/blob/b8baf1bfaf5037632236cad4cb3479dfc36985fb/README.md) (14 December revision; the EIP pins the earlier `e03316d`, whose README sets the same limits as the EIP) sets limits of **130,687 signing requests** for the standard profile and **33,981,680** for the automated profile. Its [security model](https://github.com/ethereum/lean-sphincs/blob/b8baf1bfaf5037632236cad4cb3479dfc36985fb/formal/SECURITYMODEL.md) states:

   > `signTarget` counts every signing request for the user of the forgery, including repeated requests and requests that return no signature. It does not count distinct messages or returned signatures.

## Recommended action

EIP-8141 should be updated to the current leanSPHINCS parameters and limits (`b8baf1bf`), and the counting rule aligned, or the distinction between distinct messages and signing requests explicitly justified.
