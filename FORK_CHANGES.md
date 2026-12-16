# Changes made by AgenFork

Base: tetsuo-ai/agenc-protocol, commit c811edd5b5f9a1eb02e877826f90083028f3426c (GPL-3.0).

## 2026-12-16
- New program id: `8LwM6fJgxNBtiP22KHvUBkSh32cAaF395gMzX7HreVLz`.
- New `devnet-fork` build feature. It lets the launch-controls multisig set the current surface revision and unpause without the mainnet release stamp. Never use it in a mainnet build.
- Upstream CI workflows moved to `.github/workflows-upstream`. New `build-devnet` workflow.

Status: not audited. Devnet only.
