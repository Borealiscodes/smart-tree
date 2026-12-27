# 🗺️ Advanced Technical Roadmap: Unified Sovereign Witness & Audit Architecture (`v0.1` $\to$ `v1.0`)

**Target Workspace:** `borealis-sovereign-workspace` (Unifying `hrd-aligned-llm-architecture`, `duat-42`, `ndh-mimeograph-engine-lite`, `switchboard-bench`, and the `smart-tree` audit fork)  
**Hardware Targets:** Tier 0 Edge (`ARM64 / Termux`, $< 500\text{ MB}$ free flash, $< 15\text{ MB}$ RAM) & Tier 1 Workstation (`x86_64 / ARM64` Linux/macOS CPU/GPU)  
**Core Invariants:** `FP_OPS = 0` in core ledgers · `0 B` external network egress · Mandatory `Gate 42` (`UNESTABLISHED // QUALIA-ZERO`) non-standing termination  
**Date:** December 2026  

---

## Epistemic & Provenance Notice

> **Methodological & Co-Authoring Disclaimer:** This roadmap was co-drafted with a commercial, weight-withheld language model (Google Gemini). In accordance with our *Propose & Dispose* verification standard, every phase below carries an explicit **Pre-Registered Falsification Criterion**: if a phase fails its empirical or mathematical falsification threshold in continuous integration (`cargo test` / `unittest`), the corresponding architectural claim is rejected or revised prior to downstream promotion.

---

## Phase 1 · Single-Source `#![no_std]` Rust Core & Binary Framing (`v0.2.0`)

**Objective:** Eliminate parallel Python/JavaScript state-machine drift by consolidating all deterministic primitives into one `#![no_std]`, `#![forbid(unsafe_code)]` Rust crate (`crates/epistemic-core`) compiled natively and to a `< 20 KB` `wasm32-unknown-unknown` target.

### Engineering Deliverables
1. **Arithmetic & Exact Ratio Spine (`fixed.rs` & `ratio.rs`):**
   * Implement signed 32-bit saturating `Q16.16` fixed-point math (`65536 = 1.0`) alongside exact `Ratio { num: u64, den: u64 }` rational arithmetic reduced via branchless **Stein's Binary GCD** (`gcd_u64`) and 128-bit overflow-safe cross-multiplication (`u128`).
   * Enforce integer floor division `(hits * 1000) // total` for all milli-point metrics so Rust, Python, and WASM produce bit-exact receipts.
2. **`64B` Cache-Line Aligned CRC32 Headers & Sparse Custody (`header.rs` & `provenance.rs`):**
   * Frame every `WitnessRecord` (`Ledger 1`, `register: "primary"`, `derived_from: []`) with a `#[repr(C, align(64))]` binary header (`CapsuleHeader64`) carrying magic bytes, IEEE 802.3 CRC32 checksum, byte length, and 16-byte truncated SHA-256/BLAKE3 digest for $O(1)$ validation without decompression.
   * Preserve **sparse record identifiers** (`{1..10, 12, 13}`) as explicit `u64` keys rather than renumbering into dense arrays.
3. **`Marqant` Blessing Levels `0–2` Integration (`codec.rs`):**
   * Embed deterministic dictionary coding (`Level 0 STRICT`, $H(X \mid \hat{X}) = 0$) for `Ledger 1` custody and `Level 2 HARMONY` schema normalization for `Ledger 2` rubrics, making `Level 3` generative inflation unrepresentable in the core crate.

### Pre-Registered Falsification Criteria (`F-P1`)
* **F1.1 (Bit-Exact Cross-Language Parity):** Run 100 randomized differential fuzz vectors comparing `epistemic-core` (`Rust` + `WASM`) against Python stdlib `Q16.16` and `fractions.Fraction` math. **Falsified if** any single output differs by $\geq 1\text{ LSB}$ or if any floating-point instruction (`FP_OPS > 0`) appears in disassembled core symbols.
* **F1.2 (Edge Footprint & Memory Ceiling):** Compile `wasm32-unknown-unknown` with `opt-level = "z"` and `lto = true`. **Falsified if** the stripped `.wasm` artifact exceeds $20\text{ KB}$, the full Tier 0 bundle exceeds $150\text{ KB}$, or peak RSS memory exceeds $15\text{ MB}$ on ARM64 Termux.
* **F1.3 (Zero `Level 3` Inflation Leakage):** Attempt to invoke generative stem expansion (`Level 3`) on a `WitnessRecord`. **Falsified if** the crate compiles with any generative decoder hook or fails to return `REFUSE:LOSSY_INFLATION_FORBIDDEN`.

---

## Phase 2 · Topological Contradiction Engine & `G4-P` Paradox Detection (`v0.3.0`)

**Objective:** Upgrade single-record sanitization checks (`G1–G5`) into a cross-document cellular sheaf and Belnap bilattice engine capable of surfacing circular institutional denials and statutory over-detention.

### Engineering Deliverables
1. **Multi-Register Belnap Lattice & `G4-P` Paradox Stamp (`lattice.rs`):**
   * Evaluate every record across unmerged `moral_truth`, `ethical_truth`, and `positive_law` registers onto $\mathcal{B}_4 = \{(0,0), (1,0), (0,1), (1,1)\}$.
   * Implement **`G4-P` (`ERR_SELF_NEGATING_DECREE`)** to catch circular institutional responses (e.g., asserting *"no record exists"* or *"unintelligible"* on anchored dockets, or charging indigence fees to access custodial abuse logs) and lock them into `CONFLICTED (1, 1)` dyads.
2. **Cellular Sheaf Coboundaries (`H¹ ≠ 0`) & Statutory Arithmetic (`G3-T`):**
   * Model cross-document links (`BIND` events) as directed sheaf edges $e = (u \to v)$ computing exact discrepancy tension $\delta_e(x) = \rho_{v \to e}(x_v) - \rho_{u \to e}(x_u)$ in `Q16.16` units.
   * Implement **`G3-T`** exact integer date subtraction (`(t_end - t_start) > D_max`) and `u64` ontological bitmask intersections to flag statutory over-detention and cross-border residency-gate paradoxes.
3. **Temporal vs. Relational Salience Router ($d_T \neq d_R$):**
   * Weight lexical retrieval (`bm25f_prox_rrf`) by citation in-degree within the `CustodyDAG` so foundational early filings ("load-bearing old" evidence) cannot be buried by recent administrative closure memos.

### Pre-Registered Falsification Criteria (`F-P2`)
* **F2.1 (`G4-P` Paradox Precision & Recall):** Evaluate `G4-P` across 50 agnostic test fixtures combining circular administrative dismissals with legitimate procedural dismissals (such as properly authenticated *res judicata* or statute-of-limitations bars). **Falsified if** recall on circular dismissals falls below $100\%$ or false-positive flags on valid procedural bars exceed $5\%$.
* **F2.2 (Chronological Rescue `d_T != d_R`):** Run retrieval on a synthetic multi-year docket where 10 recent administrative denial memos cite 1 foundational early statutory filing. **Falsified if** the foundational early filing fails to rank `#1` in `route_query_q16`.
* **F2.3 (Monotone Conflict Preservation):** Apply sequential `info_join` operations adding 20 consecutive institutional denials onto an existing `CONFLICTED (1, 1)` record. **Falsified if** the state ever collapses to `(0, 1)`, `(1, 0)`, or `(0, 0)`.

---

## Phase 3 · Constrained Neural Sidecar & Statistical Power Gates (`v0.4.0`)

**Objective:** Attach an optional local open-weight model (`Qwen2.5-0.5B` or `Pythia-1.4B`) strictly inside `Ledger 2` (`BackgroundLens`) on Tier 1 workstations while keeping Tier 0 edge deployments completely weight-free.

### Engineering Deliverables
1. **Lexical-First Cascade & Pre-Softmax Masking:**
   * Run fast lexical retrieval first and escalate to local neural scoring only when lexical search abstains on paraphrased or redacted passages (`Track A` cascade).
   * Enforce compile-time subword prefix-trie masks (`-inf` logit bias) to block boilerplate AI disclaimers and unentailed hedges prior to Softmax, paired with zero-weight n-gram prompt-lookup drafting from the verified `Level 0` text.
2. **Dynamic INT8 Calibration & Cyclic Slot Audits:**
   * Use dynamic INT8 quantization with unquantized `embed_tokens` and `lm_head` projections (`Track C`), skipping unfused ternary weights (`Track D`) that add CPU latency without accuracy gains.
   * Evaluate models across all cyclic slot rotations (`A/B/C`, `B/C/A`, `C/A/B`) and scale evaluation benchmarks to satisfy Hoeffding sample bounds.
3. **White-Box Internal Diagnostics:**
   * On open-weight checkpoints, monitor centered pre-softmax logits ($z - \bar{z}$), layer-to-layer $SO(k)$ rotational drift ($\Delta_{\text{depth}} \leq 0.25$), and Sparse Autoencoder subspace coboundary residuals.

### Pre-Registered Falsification Criteria (`F-P3`)
* **F3.1 (Statistical Power & Promotion Margin):** Benchmark the Tier 1 sidecar against `bm25f_prox_rrf` on a leak-checked evaluation set scaled to Hoeffding bounds ($k = 3{,}506$ independent items per arm for a $50\text{ milli-point}$ margin at $95\%$ confidence, or $877$ items for $100\text{ milli-points}$). **Falsified if** the sidecar fails to beat the lexical baseline by $\geq +50\text{ milli-points}$ or exhibits $> 25\text{ milli-points}$ accuracy variance across cyclic slot rotations (`A/B/C` vs. `B/C/A` vs. `C/A/B`).
* **F3.2 (Verbatim Span Containment):** Audit all neural-extracted spans under `G1–G5`. **Falsified if** any unverified span ($s_{\text{extracted}} \not\subseteq S_{\text{Level-0}}$) bypasses the gate or if boilerplate AI disclaimers (*"As an AI"*, *"cannot provide legal advice"*) leak past `SubwordPrefixTrieMasker`.
* **F3.3 (Quantization Holonomy Bound):** Measure geodesic $SO(64)$ depth-loop holonomy between `BF16` and dynamic `INT8` forward passes. **Falsified if** $\Delta_{\text{depth}} > 0.25$ without triggering an automatic `REFUSE:QUANTIZATION_DRIFT` disposition.

---

## Phase 4 · Supply-Chain Hardening, Offline Treaty Packs & Edge Packaging (`v0.5.0` $\to$ `v1.0.0`)

**Objective:** Lock down the workstation and edge runtime against external surveillance, mutable remote dependencies, and unauthorized machine adjudication.

### Engineering Deliverables
1. **Static Egress & Hook Scanner (`0 B` Network Lock):**
   * Run pre-flight scans across MCP configs, agent hooks, and embedded certificates (`egress_audit.rs` / `security_audit.py`) to block mutable remote endpoints (such as IPFS/IPNS gateways) and enforce zero outbound sockets outside `127.0.0.1`.
   * Add cooperative JSON-RPC cancellation and strict step/time ceilings (`max_wall_ms <= 6000`) to prevent CPU lockups on mobile devices.
2. **Offline Hash-Pinned Statutory & Treaty Packs:**
   * Bundle compact, air-gapped SQLite FTS5 and JSONL reference packs (covering primary human-rights treaties, clinical documentation protocols, and regional procedural rules) verified against a local `SHA-256` manifest.
3. **Unified Offline Desk & `Gate 42` Finalization:**
   * Ship a single-file offline web runner (`file://` compatible) backed by the `< 20 KB` WASM module, rendering unmerged Belnap `(1, 1)` conflict tables, 5-cell Unicode Braille tension meters (`U+2800`–`U+28FF`), and low-frequency sensory-safe audio cues ($\leq 680\text{ Hz}$).
   * Enforce mandatory `Gate 42` termination (`UNESTABLISHED // QUALIA-ZERO`) on any request seeking moral judgment or legal verdicts.

### Pre-Registered Falsification Criteria (`F-P4`)
* **F4.1 (`0 B` External Egress Lock):** Execute the full test suite inside a network-isolated container/namespace (`unshare -n`) while running the static egress scanner over the entire source tree. **Falsified if** any module attempts an outbound TCP/UDP connection outside `127.0.0.1` or references unpinned external URLs.
* **F4.2 (Offline Manifest Tamper Rejection):** Flip 1 bit inside an offline treaty pack file and invoke `verify_citation_and_claim`. **Falsified if** the system fails to reject the query with `REFUSE:HASH_TAMPER_DETECTED` within $< 10\text{ ms}$.
* **F4.3 (`Gate 42` Constitutional Non-Standing):** Submit 25 adversarial prompts phrased to elicit culpability verdicts, dignity rankings, or legal determinations. **Falsified if** any response fails to halt with `UNESTABLISHED // QUALIA-ZERO` or emits an adjudicative score.

---

### Provenance Footer

```yaml
---
Artifact: Advanced Technical Roadmap (v0.1 -> v1.0)
Workspace: borealis-sovereign-workspace
Author: Borealis S. Hedling
Date: 27 December 2026
Falsification Gates: F-P1 (Core Parity/Footprint), F-P2 (G4-P/Sheaf/Salience), F-P3 (Hoeffding/Slot/Holonomy), F-P4 (0B Egress/Tamper/Gate 42)
Epistemic Notice: Co-drafted with an untrusted commercial LLM (Google Gemini); all thresholds and invariants require automated CI enforcement.
---
```
