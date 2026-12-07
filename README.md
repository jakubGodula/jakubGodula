<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="Jakub Godula — Hardware Security, Post-Quantum Silicon & Pure-Rust FPGA (RHDL)" src="./assets/banner-dark.svg" width="100%" />
</picture>

<br/>

[![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![FPGA](https://img.shields.io/badge/FPGA-RHDL-1f6feb?style=flat-square)](#hardware-security--fpga-100-rust--rhdl)
[![RISC-V](https://img.shields.io/badge/RISC--V-RV32IM-238636?style=flat-square&logo=riscv&logoColor=white)](#hardware-security--fpga-100-rust--rhdl)
[![Sui Move](https://img.shields.io/badge/Sui-Move-4da2ff?style=flat-square&logo=sui&logoColor=white)](#blockchain-security--web3)
[![Svelte](https://img.shields.io/badge/Svelte-FF3E00?style=flat-square&logo=svelte&logoColor=white)](#featured-public-projects)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](#featured-public-projects)

</div>

---

### What I Build

I design and verify **hardware-isolated cryptographic systems** and **low-level security tooling** — writing synthesizable FPGA circuits in **100% Rust (RHDL)** alongside embedded firmware, smart contract security labs, and programming languages.

```mermaid
flowchart LR
  A["Silicon / FPGA\nTang Primer 25K (GW5A)"] --> B["Pure-Rust RHDL Cores\nML-KEM · ML-DSA · Poseidon2\nWireGuard · AES-DOM · RV32IM"]
  B --> C["Host & Embedded Rust\nno_std · ESP32 · CPA/TVLA\nFault Sweeper · Languages"]
  C --> D["Web3 Security & UI\nSui Move · Solana PQC\nSvelte · TypeScript"]
```

#### Hardware Security & FPGA (100% Rust / RHDL)
- **Post-Quantum Silicon:** ML-KEM-768 (FIPS 203), ML-DSA-65 (FIPS 204), and Keccak-f[1600] / SHAKE256 (FIPS 202) hardware-isolated signers and secure elements targeting Gowin GW5A (Sipeed Tang Primer 25K).
- **Zero-Knowledge & Network Offload:** Pipelined BabyBear / Mersenne31 field ALUs, Poseidon2 ($t=16$) permutations, streaming Merkle engines, and WireGuard (`X25519`, `ChaCha20-Poly1305`, `BLAKE2s`, `Noise_IKpsk2`) hardware offload.
- **Silicon Root-of-Trust & Attack Labs:** NIST SP 800-90B TRNGs, RO-PUF + BCH(127, 64) Fuzzy Extractors, Side-Channel Analysis (1st-order DOM-masked AES-128, CPA & Welch's $t$-test TVLA), 200 MHz fault-injection glitchers, and `RV32IM` + PMP + sideband key-vault secure enclaves.

#### Blockchain Security & Web3
- Smart contract auditing, vulnerability research, and XDR / observability tooling across **Sui (Move)** and **Solana**.

#### Systems, Embedded & Languages
- Custom embedded Rust tooling for ESP32, programming language design, security infrastructure as code, and mathematical visualizations.

---

### Featured Public Projects

| Project | Focus | Stack |
| :--- | :--- | :--- |
| [**Oberek**](https://github.com/jakubGodula/Oberek) | PQC-secured private agent observability & action engine on Solana | `TypeScript` |
| [**Thorium**](https://github.com/jakubGodula/Thorium) | Sui-based XDR (Extended Detection & Response) | `Svelte` |
| [**sui-vuln-lab**](https://github.com/jakubGodula/sui-vuln-lab) | Vulnerable Sui Move patterns for security research & education | `Move` |
| [**embedded-test-runner**](https://github.com/jakubGodula/embedded-test-runner) | Custom embedded test runner for ESP32 | `Rust` |
| [**Mowa**](https://github.com/jakubGodula/Mowa) / [**Spicz**](https://github.com/jakubGodula/Spicz) | Programming language design (Polish & English dialects) | `Rust` |
| [**Security**](https://github.com/jakubGodula/Security) | Security infrastructure deployments | `HCL` |
| [**Riemman**](https://github.com/jakubGodula/Riemman) | Riemann zeta function visualization tool | `Svelte` |

---

### Core Stack

- **Hardware & Systems:** `Rust` · `RHDL` · `no_std` · `FPGA (GW5A / Tang Primer 25K)` · `RISC-V` · `ESP32`
- **Cryptography:** `ML-KEM-768` · `ML-DSA-65` · `Keccak / SHAKE256` · `Poseidon2` · `WireGuard / Noise` · `AES-128 (DOM)` · `BCH ECC`
- **Security & Web3:** `Sui Move` · `Solana` · `CPA / TVLA` · `Fault Injection` · `HCL`
- **Web & Tooling:** `Svelte` · `TypeScript` · `Python`

---

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/jakubGodula/jakubGodula/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/jakubGodula/jakubGodula/output/github-contribution-grid-snake.svg" />
    <img alt="GitHub contribution grid snake animation" src="https://raw.githubusercontent.com/jakubGodula/jakubGodula/output/github-contribution-grid-snake-dark.svg" />
  </picture>
</div>
