# DEFAI-01 Pinned Official Sources

All references below are published official Solana documentation and interface specifications, read on **2026-12-27**. Crust is an independent research project with no affiliation, sponsorship, or endorsement from Solana Labs, Anza, or the Solana Foundation.

| Source | Official URL | Pinned Scope / Facts Used | Verified Date |
|---|---|---|---|
| Solana Stake Accounts Reference | https://solana.com/developers/docs/references/staking/stake-accounts | Native Stake Program ID (`Stake11111111111111111111111111111111111111`), account states (`Uninitialized`, `Initialized`, `Stake`, `RewardsPool`), `Meta` (`rent_exempt_reserve`, `Authorized`, `Lockup`), `Delegation` (`voter`, `stake`, `activation_epoch`, `deactivation_epoch`, `warmup_cooldown_rate`) | 2026-12-27 |
| Solana Staking Overview & Epochs | https://solana.com/docs/references/staking | Warm-up / cool-down epoch transitions, `u64::MAX` sentinel for active delegations without scheduled deactivation, staker vs withdrawer authority separation, custodian lockup enforcement | 2026-12-27 |
| SIMD-0093 (9% Warmup/Cooldown Rate) | https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0093-new-rate-activation.md | New cluster stake warmup/cooldown rate of `0.09` (9% per epoch) replacing legacy `0.25` (25% per epoch) | 2026-12-27 |
| Solana JSON-RPC API (`getAccountInfo` / `jsonParsed`) | https://solana.com/developers/docs/rpc/http/getaccountinfo | Read-only parsed stake account representation (`lamports`, `owner`, `state_type`, `meta`, `stake`) | 2026-12-27 |
| Solana Stake Interface (Anza / `solana-stake-interface`) | https://github.com/solana-program/stake | Canonical Rust `StakeStateV2`, `Authorized`, `Lockup`, `Delegation`, and `StakeHistory` effective/activating/deactivating calculation semantics | 2026-12-27 |
