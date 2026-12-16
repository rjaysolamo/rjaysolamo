# RUST SYSTEMS ENGINEER

**Web3 · Blockchain Infrastructure · Open Source**

I build practical software with **Rust**, from cross-platform applications and developer tools to blockchain infrastructure. My focus is on clear architecture, secure behavior, reliable execution, and maintainable code.

## Engineering focus

- Rust systems programming and backend engineering
- Solana and EVM development
- Zero-knowledge proof systems and cryptographic infrastructure
- Distributed systems and execution correctness
- Cross-platform applications and Rust-native interfaces
- Security-focused code review, testing, and CI

## Featured projects

### [KATANG](https://github.com/rjaysolamo/Katang)

https://github.com/user-attachments/assets/24cd9a15-86c7-4ed7-97ce-59949f9eaf19


A Rust-native toolkit for styling, animation, 2D/3D transforms, motion, and visual effects. Built as a modular Rust workspace, with an emphasis on reusable primitives and integration with Rust application interfaces.

### [PATINGOG](https://github.com/rjaysolamo/patingog)

https://github.com/user-attachments/assets/20514d7e-c2ff-4bf7-b6a0-c8d76e51171c

A cross-platform mechanical keyboard sound engine built with Rust. It combines low-latency audio playback with configurable sound profiles, device handling, and a desktop interface.

## Engineering Profile

```json
{
  "languages": ["rust", "solidity", "typescript", "javascript"],
  "frontend": ["dioxus", "rust-native-ui"],
  "backend": [
    "rust",
    "async-systems",
    "rest-apis",
    "axum",
    "tokio",
    "tower",
    "hyper",
    "reqwest",
    "serde",
    "middleware",
    "api-design"
  ],
  "error_handling": [
    "rust-result",
    "anyhow",
    "error-propagation",
    "error-context",
    "error-recovery",
    "fail-closed-validation",
    "input-validation"
  ],
  "database": [
    "sqlx",
    "postgresql",
    "mariadb",
    "database-migrations",
    "connection-pooling",
    "transactions"
  ],
  "observability": [
    "tracing",
    "structured-logging",
    "metrics",
    "diagnostics",
    "health-checks"
  ],
  "blockchain": [
    "solana",
    "anchor",
    "evm",
    "foundry",
    "hardhat",
    "smart-contracts"
  ],
  "storage": ["ipfs", "cloudflare-r2"],
  "systems": [
    "systems-programming",
    "cross-platform-audio",
    "application-updates",
    "memory-safety",
    "concurrency"
  ],
  "infrastructure": [
    "docker",
    "github-actions",
    "continuous-integration",
    "deployment",
    "environment-configuration"
  ],
  "engineering": [
    "security-review",
    "testing",
    "unit-testing",
    "integration-testing",
    "ci-cd",
    "open-source",
    "code-review"
  ]
}
```

## Open-source contributions

### [OP Succinct](https://github.com/succinctlabs/op-succinct)

<p align="center">
  <a href="https://github.com/succinctlabs/op-succinct">
    <img src="https://avatars.githubusercontent.com/u/112135134?v=4" width="120" alt="Succinct Labs logo">
  </a>
</p>

**OP Succinct** brings zero-knowledge validity proofs to OP Stack rollups using Succinct's **SP1 zkVM**. It combines Rust-based proving infrastructure with the Optimism ecosystem to let rollups prove that their state transitions were executed correctly.

- **Contribution:** Improved AltDA commitment caching by checking the preimage key-value store before requesting a commitment from the DA server, avoiding redundant requests for already-resolved hints.
- **Original PR:** [#1074 — Cache resolved commitments before fetching](https://github.com/succinctlabs/op-succinct/pull/1074)
- **Merged upstream:** The maintainer cherry-picked both commits from #1074 into [#1075](https://github.com/succinctlabs/op-succinct/pull/1075), which was merged. The original PR was closed as superseded by #1075.

### [Rust Anything](https://github.com/erkamyaman/rust-anything)

[![Rust Anything: Contributor](https://raw.githubusercontent.com/erkamyaman/rust-anything/contributors/rjaysolamo/badge.svg)](https://github.com/erkamyaman/rust-anything/commits?author=rjaysolamo)

<p align="center">
  <a href="https://github.com/erkamyaman/rust-anything/tree/contributors/rjaysolamo">
    <img src="https://raw.githubusercontent.com/erkamyaman/rust-anything/contributors/rjaysolamo/card-dark.png" width="600" alt="Rust Anything contributor card — RJay Solamo">
  </a>
</p>

Contributor to **Rust Anything**, an open-source project for incrementally porting software to Rust while checking behavioral equivalence against the original implementation.

**Merged pull requests**
- [#2057 — Preserve language-aware numeric identity in case minimization](https://github.com/erkamyaman/rust-anything/pull/2057)
- [#2055 — Recognize Python numeric wire markers](https://github.com/erkamyaman/rust-anything/pull/2055)
- [#2054 — Fail closed when known-failures baseline is missing](https://github.com/erkamyaman/rust-anything/pull/2054)
- [#2051 — Honor options for lifted crate checks](https://github.com/erkamyaman/rust-anything/pull/2051)
- [#2050 — Detect standard-library named imports in copy analysis](https://github.com/erkamyaman/rust-anything/pull/2050)
- [#2047 — Reject held-out seeds skipped by known failures](https://github.com/erkamyaman/rust-anything/pull/2047)

[More of my Rust Anything contributions](https://github.com/erkamyaman/rust-anything/commits?author=rjaysolamo)

### [RUSH](https://github.com/mirrorworld-universe/rush)

<p align="center">
  <img src="https://553765333-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FAc3OVVu2Uawc7Gv5AhPR%2Fuploads%2FdQwvR3fxjE05tW1IS1AS%2Frush%20way.png?alt=media&token=3271bca9-5dd6-41b9-86d0-143487e1f984" width="320" alt="Peepo — featured in the official Rush documentation">
  <br>
  <em>Peepo loves the Rush way.</em>
</p>

**Rush** is a Rust framework for building **Fully Onchain Games** and **Autonomous Worlds** on the Sonic SVM ecosystem, using an entity-component-system (ECS) model.

- **Co-author:** [PR #7 — Typescript Rush SDK](https://github.com/mirrorworld-universe/rush/pull/7)
- [Official Rush documentation](https://docs.sonicsvm.org/architecture/rush-ecs-framework/introduction)

## Technology

<p align="left">
  <img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/Solana-9945FF?style=for-the-badge&logo=solana&logoColor=white" alt="Solana">
  <img src="https://img.shields.io/badge/EVM-3C3C3D?style=for-the-badge&logo=ethereum&logoColor=white" alt="Ethereum Virtual Machine">
  <img src="https://img.shields.io/badge/Solidity-363636?style=for-the-badge&logo=solidity&logoColor=white" alt="Solidity">
  <img src="https://img.shields.io/badge/Ethereum-627EEA?style=for-the-badge&logo=ethereum&logoColor=white" alt="Ethereum">
</p>

<p align="left">
  <img src="https://img.shields.io/badge/Anchor-1A1A1A?style=for-the-badge&logo=anchor&logoColor=white" alt="Anchor">
  <img src="https://img.shields.io/badge/Foundry-1C1C1C?style=for-the-badge&logo=foundry&logoColor=white" alt="Foundry">
  <img src="https://img.shields.io/badge/Hardhat-FFF100?style=for-the-badge&logo=hardhat&logoColor=black" alt="Hardhat">
  <img src="https://img.shields.io/badge/IPFS-65C2CB?style=for-the-badge&logo=ipfs&logoColor=white" alt="IPFS">
</p>

<p align="left">
  <img src="https://img.shields.io/badge/Cargo-000000?style=for-the-badge&logo=rust&logoColor=white" alt="Cargo">
  <a href="https://dioxuslabs.com/"><img src="https://raw.githubusercontent.com/DioxusLabs/brand/main/logos/dioxus_color.svg" height="28" alt="Dioxus official logo"></a> <strong>Dioxus</strong>
  <img src="https://img.shields.io/badge/CPAL-Audio-2D6A4F?style=for-the-badge" alt="CPAL audio">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare">
</p>

## Find me

- GitHub: [@rjaysolamo](https://github.com/rjaysolamo)
- Linkedin [@Racker Joy Jugalbot](https://www.linkedin.com/in/rjaysolamo/)
---

*Building useful software, one Rust project at a time.*
