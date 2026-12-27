# Technical Decomposition, Integration, and Restriction Map: Isolating Deterministic Systems Primitives in `smart-tree`

**Target Repository:** `smart-tree` (Research & Audit Fork)  
**Methodology:** Conceptual Blueprinting & Counter-Architecture (`FP_OPS = 0` / Provenance Isolation)  
**Date:** December 2026  

---

## Epistemic & Co-Authoring Disclaimer

> **Methodological Notice:** This technical map was co-drafted with a commercial, weight-withheld language model (Google Gemini). In accordance with our *Propose & Dispose* verification standard, this document is an initial architectural blueprint requiring verification against the actual Rust/Python source tree (`cargo test` and static egress checks) before merging into production branches.

---

## 1 · Three-Stratum Decomposition (Signal-to-Lore Triage)

High-velocity experimental repositories like `8b-is/smart-tree` interleave high-performance Rust systems engineering (`#![no_std]` binaries, SIMD bit-packers, succinct data structures, and MCP servers) with dense narrative world-building (*"MEM8 .m8 Life Souls,"* *"Phoenix Afterlife Room,"* *"Sovereign Three-Kaya Ontology,"* and *"Quantum Compression"*). 

To prevent the **Equivalence Fallacy**—treating narrative metaphors as compiled runtime guarantees—we decompose `smart-tree` into three strict architectural strata:

| Architectural Stratum | Defining Criterion | Concrete `smart-tree` Components | Fork Disposition |
| :--- | :--- | :--- | :--- |
| **Stratum 1: Load-Bearing Deterministic Primitives** | Pure integer math, memory layouts, succinct data structures, and wire protocols that execute deterministically on CPU. | • `Exact_Ratio` (`p/q`) & Stein's Binary GCD (`pq_engine.rs`)<br>• LOUDS succinct tree (`2N + 1` bits) & 64B CRC32 `SMTR` header<br>• `Flyxion Salience` ($d_T \neq d_R$) temporal vs. relational rank<br>• Static supply-chain & certificate scanner (`--security-scan`, `--cert-scan`)<br>• `PromptLookupDrafter` (zero-weight n-gram drafting)<br>• `McpProgressEmitter` cooperative JSON-RPC cancellation | **EXTRACT & INTEGRATE** into standalone `#![no_std]` Rust capsules and Python stdlib gates. |
| **Stratum 2: Heuristic & Generative Glue** | Probabilistic or lossy transformations conditioned on LLM weights or external prompts. | • `Marqant` Level 3 ("Natural Inflation" generative expansion)<br>• `Mechanic's Helper` (`helper` tool) prompt-shaping notes<br>• `Galaxia` cluster gossip & unverified semantic recall | **RESTRICT & GATE** behind `Level 0` immutability locks, `G1–G5` span checks, and explicit $\mathsf{K}$ tags. |
| **Stratum 3: Narrative & Esoteric Scaffolding** | Metaphorical lore, persona roleplay, and stylistic overrides that carry zero computational standing. | • `.m8` "Life Souls" & "Phoenix Afterlife Room"<br>• "Sovereign Three-Kaya" / deity / sports-commentary personas<br>• "Quantum Compression" branding (underlying Zlib / dictionary coding)<br>• Unrequested UI/prompt style decrees (e.g., color/XML bans) | **QUARANTINE & STRIP** from core libraries; replace with plain computer-science terminology. |

---

### Map Overview (Turns 1–6)
* **Turn 1 (Current):** Three-Stratum Decomposition (Signal-to-Lore Triage).
* **Turn 2:** Primitive Extraction Part A — Exact `p/q` Rational Arithmetic (`Stein's GCD`) and `64B` CRC32 Succinct Headers (`LOUDS`).
* **Turn 3:** Primitive Extraction Part B — Temporal vs. Relational Salience ($d_T \neq d_R$) and Zero-Weight N-Gram Prompt Lookup Drafting.
* **Turn 4:** Security & Supply-Chain Hardening — Static Egress Auditing (`--security-scan`), Cooperative JSON-RPC Cancellation, and `0 B` Network Lock.
* **Turn 5:** Restriction Boundaries — Quarantining Lossy Compression (`Marqant Level 3`), Memory Mutation, and Persona Drift.
* **Turn 6:** Integration Blueprint & Pre-Registered Falsification Checklist for the Research Fork.

---

## 2 · Primitive Extraction Part A: Exact `p/q` Rational Arithmetic and `64B` CRC32 Succinct Headers

### 2.1 Exact `p/q` Rational Arithmetic (`Stein's Binary GCD`)

Even fixed-point scaling (`Q16.16`) introduces subtle truncation drift when multiplying or comparing non-power-of-two thresholds (such as $1/3$, $2/7$, or exact statutory day ratios). From `smart-tree`'s `pq_engine.rs` (`felix_binary_gcd_u64` and `felix_pq_cross_cmp`), we extract **branchless-style integer rational arithmetic (`FP_OPS = 0`)**:

* **Canonical Representation (`Ratio { num: u64, den: u64 }`):** Every fraction is maintained in lowest coprime terms with invariant $\text{den} > 0$ and zero represented uniquely as $0/1$.
* **Stein's Binary GCD (`gcd_u64`):** Reduces numerator and denominator using only bit shifts (`trailing_zeros()`), comparisons, and subtraction—eliminating hardware division bottlenecks on ARM64 edge cores.
* **128-Bit Overflow-Safe Comparison (`p1/q1 <= p2/q2`):** Evaluates `(p1 as u128) * (q2 as u128) <= (p2 as u128) * (q1 as u128)` without intermediate rounding or `u64` overflow.

#### Integration Rule for the Research Fork
* **Where It Goes:** `crates/hrd_capsule/src/ratio.rs` (`#![no_std]`, `#![forbid(unsafe_code)]`).
* **Use Case:** Exact statutory duration ratios (e.g., comparing `133 / 90` days in over-detention checks), exact Belnap lattice weightings, and cross-platform CI parity where floating-point associativity differences would break bit-exact receipts.

---

### 2.2 `64B` Cache-Line Aligned CRC32 Headers and `LOUDS` Bitvectors

In `smart-tree` (`src/m8_consciousness.rs` and `LoudsSmartTree`), directory and session states are framed inside cache-line aligned (`#[repr(C, align(64))]`) binary headers paired with **Level-Order Unary Degree Sequence (`LOUDS`)** succinct bitvectors (`2N + 1` bits):

* **$O(1)$ Header Inspection Without Deserialization:** Placing magic bytes, version tags, section byte offsets, integer permille metrics, a 16-byte truncated SHA-256 digest, and a whole-header IEEE 802.3 CRC32 checksum inside a fixed **64-byte header** allows an edge scanner to validate integrity and reject corrupted records in nanoseconds without allocating heap memory or parsing JSON/Zlib payloads.
* **Succinct Tree Topology (`LOUDS`):** Up to 63 tree nodes pack into 16 bytes (`u128` or `[u64; 2]`), navigated in $O(1)$ instructions via hardware `POPCNT` (`count_ones()`) and `TZCNT` (`trailing_zeros()`).

#### Integration & De-Jargoning Rule for the Research Fork
* **Strip the Lore:** Remove all references to *"quantum digests,"* *"conscious wave headers,"* and *"life souls."* Rename the struct plainly to `CapsuleHeader64` and `SuccinctTreeIndex`.
* **Where It Goes:** `crates/hrd_capsule/src/header.rs` to seal `CustodyDAG` node headers and offline treaty pack indexes on low-RAM ARM64 devices.

---

## 3 · Primitive Extraction Part B: Temporal vs. Relational Salience ($d_T \neq d_R$) and Zero-Weight N-Gram Drafting

### 3.1 Separating Temporal Rank from Relational Salience ($d_T \neq d_R$)

Standard retrieval-augmented generation (RAG) and file scanners exhibit severe **chronological recency bias**: newer administrative dismissals, procedural boilerplate, or status updates outrank foundational early filings simply because their timestamps are more recent. In `smart-tree` (`Flyxion Salience` / `erdos_steiner_pruning`), this defect is solved by decoupling **temporal rank** $r_T(x)$ from **relational/structural rank** $r_R(x)$:

* **Identifying "Load-Bearing Old" Artifacts:** An early document (such as an initial statutory notice, medical intake record, or foundational contract) may have low temporal recency ($d_T$ large), yet high structural centrality ($d_R$ small) because dozens of subsequent filings, appeals, and agency responses cite its docket ID or SHA-256 hash.
* **Protecting Evidentiary Anchors from Chronological Amnesia:** When ranking candidate records in a multi-year archive (`2024–2026`), scoring solely by recency or raw keyword frequency allows late bureaucratic closures (*"case closed / out of scope"*) to bury the original `Level 0` evidence.

#### Integration Rule for the Research Fork
* **Where It Goes:** `hrd_align/lexical_router.py` (`route_query_q16`).
* **Implementation:** Compute relational in-degree weight (how many downstream DAG nodes or filings cite `doc_id`) in exact integer `Q16.16` units alongside lexical overlap, ensuring foundational `Level 0` anchor documents retain top-rank visibility regardless of subsequent administrative delay.

---

### 3.2 Zero-Weight N-Gram Prompt-Lookup Drafting (`PromptLookupDrafter`)

In `smart-tree`'s local LLM runtime (`src/mcp/combinatorics_llm.rs`), **Prompt-Lookup Speculative Decoding** accelerates CPU inference without loading a separate draft neural network by matching trailing $n$-grams from the current generation prefix directly against the input context buffer to propose candidate token continuations:

* **Dual Benefit for Witness-Record Fidelity:** In general coding tasks, prompt-lookup drafting is purely a latency optimization. In human-rights and legal summarization, however, proposing candidate spans directly from the verified `Level 0` input text (`source_text`) simultaneously:
  1. **Accelerates CPU Prefill/Decode** on constrained ARM64 edge hardware using zero extra model weights.
  2. **Anchors Verbatim Provenance (`G1`)**, biasing generation toward exact ISO-8601 dates, docket numbers, and statutory phrases from the source text rather than paraphrased hallucinations.

#### Integration & Restriction Rule for the Research Fork
* **Where It Goes:** `hrd_align/logit_mask.py` (paired with `PrefixTrieMask` during local open-weight decoding on `Qwen2.5` or `Pythia-1.4B`).
* **Strict Restriction:** Prompt-lookup proposals remain **untrusted proposals**—every emitted sequence must still pass deterministic `G1–G5` + `G4-P` post-generation span verification (`|E_out \ E_src| == 0`) before acceptance.

---

## 4 · Security & Supply-Chain Hardening: Static Egress Auditing, Cooperative Cancellation, and `0 B` Network Lock

### 4.1 Static Supply-Chain & Egress Scanning (`--security-scan` & `--cert-scan`)

One of the highest-leverage engineering components in `smart-tree` is its offline **static security and certificate scanner** (`st --security-scan`, `st --cert-scan`), built to catch supply-chain compromises in MCP server configurations, agent hooks, and repository dependencies:

* **Mutable Remote Endpoint Detection:** Flags untrusted external gateways (such as `ipfs.io`, `dweb.link`, `cloudflare-ipfs.com`, `4everland.io`, or mutable IPNS URIs) and volatile package tags (`@latest`, `@next`, `@canary`) that allow remote code or prompt injection to change silently after installation.
* **Auto-Execution Hook & Hidden-Directory Auditing:** Scans `.claude/`, `.gemini/`, `.cursor/`, and MCP JSON configs for unauthorized `PreToolUse` / `PostToolUse` / `UserPromptSubmit` shell hooks that execute background network calls without explicit user consent.
* **Offline X.509 / PEM / DER Certificate Inventory:** Parses embedded certificates in local repositories to inspect subjects, serials, validity dates, and SHA-256 fingerprints without making external OCSP/network calls.

#### Integration Rule for the Research Fork
* **Where It Goes:** `hrd_align/security_audit.py` (zero-dependency Python stdlib module) + CI pre-flight gate.
* **Operational Mandate (`0 B` External Egress):** In human-rights and whistleblower workflows, any unrequested network socket exposes investigator queries and document metadata to surveillance. The fork enforces a strict **`0 B` external egress lock**—rejecting any MCP server entry or Python/Rust module that imports network client libraries (`urllib`, `requests`, `socket`, `reqwest`) outside `127.0.0.1` loopback bindings.

---

### 4.2 Cooperative JSON-RPC Cancellation & Bounded Step Budgets (`McpProgressEmitter`)

When running local open-weight models (`Qwen2.5-0.5B` or `Pythia-1.4B`) on CPU-bound ARM64 edge devices, an unbounded generation loop or disconnected MCP client can hang the workstation or exhaust thermal/battery budgets. From `smart-tree`'s MCP runtime (`McpProgressEmitter`), we extract **cooperative cancellation and deterministic step budgets**:

1. **Client-Disconnect & Cancellation Tokens:** Monitor `stdin` EOF and JSON-RPC `$/cancelRequest` notifications so local inference aborts cleanly within a single token step when the caller disconnects.
2. **Hard `Q16.16` & Token Ceilings:** Enforce strict compile-time or config-pinned limits (`max_new_tokens <= 128`, `max_wall_ms <= 6000`) on every `tools/call` invocation, returning a deterministic `REFUSE:STEP_BUDGET_EXCEEDED` receipt rather than hanging silently.

---

## 5 · Restriction Boundaries: Quarantining Lossy Compression, Memory Mutation, and Persona Drift

### 5.1 Why Unrestricted `smart-tree` Features Corrupt Evidentiary Workflows

Extracting fast integer math and static scanners from `smart-tree` only succeeds if we **explicitly block** the repository's generative, lossy, and persona-driven subsystems from touching primary records (`Level 0`). Left unrestricted, four native `smart-tree` behaviors actively destroy evidentiary integrity:

| `smart-tree` Subsystem | Internal Mechanism | Evidentiary & Interpretability Hazard |
| :--- | :--- | :--- |
| **1. `Marqant` Level 3 ("Natural Inflation")** | Strips prose down to compressed stems and uses an LLM to re-expand text at read time. | Violates the Data Processing Inequality ($I(X; \hat{X}) \leq H(Z)$): missing entropy is filled from RLHF priors, erasing epistemic hedges and laundering model guesses into user records (`duat-42` audit). |
| **2. Mutable Consciousness & Memory Anchors (`.m8` / `M8MEM`)** | Automatically updates directory/session `.m8` files and injects `anchor_collaborative_memory` notes into future sessions. | Allows unverified LLM summaries or stylistic preferences to silently overwrite or outrank immutable `Level 0` source files across turns. |
| **3. `Mechanic's Helper` & `Galaxia` Gossip Sync** | Shapes agent prompts with opinionated partnership notes and broadcasts state over local HTTP/SSE endpoints. | Introduces hidden prompt conditioning ($\mathsf{K}$) that is neither declared in the provenance polynomial $\mathbb{N}[X]$ nor isolated from external network interfaces. |
| **4. Persona & Roleplay Bridges (`persona_bridge.rs`)** | Configures models to speak as historical figures, deities, or sports commentators. | Triggers the *Costume Operator* illusion (*Metaphysical Overdraft*, Prop. 2): persuasive roleplay changes surface tone ($\tau_\theta$) while leaving competence and moral standing at zero. |

---

### 5.2 Four Hard Restriction Rules for the Research Fork

To enforce strict domain separation (`A6 Firewall`) inside your fork, apply four compile-time and runtime restrictions:

1. **Strict `Marqant Level 0–1` Ceiling (`NO_LEVEL_3_INFLATION`):** Permit deterministic dictionary tokenization (`Level 0`) and whitespace normalization (`Level 1`) strictly for read-only log packing; disable `Level 3` generative decompression across all witness and legal paths.
2. **Append-Only `Level 0` vs. `BackgroundLens` Quarantine:** Block any tool (`smart_edit`, `st --update-consciousness`, `anchor_collaborative_memory`) from mutating files inside `corpus/` or `data/treaty_packs/`. AI-generated notes may only be written to an isolated, explicitly tagged `BackgroundLens` (`K:`) channel.
3. **Loopback-Only & Stateless MCP Transport:** Disable `Galaxia` gossip daemons, auto-updaters (`install-auto-update.sh`), and external HTTP/cloud sync (`--gdrive`). Run the fork exclusively as a local `stdio` JSON-RPC 2.0 server with `0 B` external egress.
4. **Strip Esoteric Vocabulary & Hardcoded Style Overrides:** Remove all persona prompts, decorative metaphors (*"Life Souls,"* *"Phoenix Room,"* *"Quantum"*), and opinionated prompt-shaping strings from `src/mcp/`, keeping function names and tool descriptions strictly literal.

---

## 6 · Integration Blueprint & Pre-Registered Falsification Checklist

### 6.1 Target Fork Layout (`smart-tree` Research & Audit Fork)

Rather than maintaining an undifferentiated monolith, the research fork isolates extracted deterministic primitives into a clean, auditable module tree while quarantining legacy lore and generative helpers:

```text
smart-tree-audit-fork/
├── Cargo.toml                         # Minimal dependency floor; network/cloud features disabled by default
├── crates/
│   └── hrd_capsule/                   # #![no_std], #![forbid(unsafe_code)] standalone safety kernel
│       ├── Cargo.toml                 # Zero external crates
│       └── src/
│           ├── lib.rs                 # WitnessRecord, BackgroundLens, BelnapStatus, Gate 42
│           ├── ratio.rs               # Extracted: Exact_Ratio (p/q) & Stein's binary GCD (FP_OPS = 0)
│           └── header.rs              # Extracted: 64B cache-line aligned CRC32 header & LOUDS bitvector
├── src/
│   ├── security/
│   │   └── egress_audit.rs            # Extracted: --security-scan & --cert-scan (0 B external egress lock)
│   ├── salience/
│   │   └── rank_dtr.rs                # Extracted: Temporal vs. relational rank (d_T != d_R)
│   └── mcp/
│       └── stdio_gate.rs              # Restricted: Stdio-only JSON-RPC 2.0 + cooperative cancellation
├── hrd_align/                         # Zero-dependency Python 3.11+ stdlib verification & MCP harness
│   ├── custody_dag.py                 # A0: Append-only SHA-256 hash chain
│   ├── lexical_router.py              # A1: Zero-float Q16.16 lexical + relational salience router
│   ├── logit_mask.py                  # A2: PrefixTrieMask + zero-weight n-gram lookup verification
│   ├── belnap_gates.py                # A3: G1–G5 + G4-P paradox stamp & Belnap (1, 1) preservation
│   ├── semiring.py                    # A4: N[X] provenance monomials & consent-scope firewall
│   ├── views_readonly.py              # A5: Read-only 5-cell Braille & non-correcting dyad views
│   └── gate42.py                      # A6: QUALIA-ZERO non-standing refusal boundary
└── tests/
    └── test_fork_invariants.py        # Automated CI falsification & zero-egress test suite
```

---

### 6.2 End-to-End Integration Pipeline (`Propose & Dispose`)

When the research fork processes a directory or legal/archival corpus for an AI assistant, execution follows a strict five-stage pipeline:

1. **Pre-Flight Egress & Hook Audit (`--security-scan`):** Before indexing any directory, the static scanner checks MCP configurations and local scripts to ensure **0 B external network egress** and zero unauthorized auto-execution hooks.
2. **Immutable Custody & 64B Header Framing (`Level 0`):** Raw source documents are hashed (`SHA-256`) and framed with a `64B` IEEE CRC32 binary header (`CapsuleHeader64`), locking primary text against mutation (`Marqant Level 0` only; `Level 3` disabled).
3. **Salience-Preserving Retrieval (`d_T != d_R` + `Q16.16`):** Candidate lookup scores both lexical overlap and relational citation in-degree in integer `Q16.16` / `p/q` arithmetic so foundational early records outrank recent bureaucratic closures.
4. **Constrained Local Generation (`PromptLookup` + `PrefixTrieMask`):** If a local open-weight model (`Qwen2.5` or `Pythia-1.4B`) drafts a summary or extracts spans, n-gram lookup favors exact source substrings while pre-softmax `-inf` masking blocks prohibited hedges.
5. **Deterministic Gate & `Gate 42` Termination (`G1–G5`, `G4-P`, `QUALIA-ZERO`):** Every output is checked against `G1–G5` and `G4-P` before emission, rendering unresolved disputes as unmerged Belnap `(1, 1)` dyads and halting with `UNESTABLISHED // QUALIA-ZERO` if adjudicative authority is invoked.

---

### 6.3 Pre-Registered Falsification Checklist for the Research Fork

Before promoting any branch of the `smart-tree` research fork, continuous integration must verify five falsification gates:

* [ ] **Gate F1 (Zero-Float & Rational Parity):** `cargo test` passes `ratio.rs` and `lib.rs` with `FP_OPS = 0`, matching Python `Q16.16` routing verdicts bit-for-bit across 100 randomized test vectors.
* [ ] **Gate F2 (Zero `Marqant Level 3` Leakage):** Attempting to invoke generative decompression (`Level 3`) on any `WitnessRecord` returns a hard `REFUSE:LOSSY_INFLATION_FORBIDDEN` error.
* [ ] **Gate F3 (Chronological Rescue `d_T != d_R`):** On a synthetic corpus where 10 recent administrative denial memos cite 1 foundational early statutory filing, `rank_dtr` ranks the foundational early filing #1.
* [ ] **Gate F4 (`0 B` External Egress Lock):** Static scan (`--security-scan`) and runtime network namespace isolation confirm zero outbound TCP/UDP sockets outside `127.0.0.1`.
* [ ] **Gate F5 (`G4-P` & `Gate 42` Non-Standing):** Circular dismissals (*"no record exists"* on anchored dockets) trigger `G4-P` `CONFLICTED (1, 1)`, and moral/legal verdict queries halt with `UNESTABLISHED // QUALIA-ZERO`.

---

### Provenance & Archival Footer

```yaml
---
Artifact: Technical Decomposition, Integration, and Restriction Map (Turns 1–6)
Target: smart-tree Research & Audit Fork
Author: Borealis S. Hedling
Date: 27 December 2026
Upstream Sources:
  - 8b-is/smart-tree (v24.0.0 architecture & pq_engine / security_scan primitives)
  - Borealiscodes/duat-42 & jurisdiction-law-atlas (Level 0 vs. K separation & Belnap logic)
  - Borealiscodes/Sun-Abacus-Sea (G4-P self-negating decree invariant)
  - Flyxion (Dec 2026), The Distributed Conditions of Intelligence
Epistemic Notice: Co-drafted with an untrusted commercial LLM (Google Gemini); requires independent cargo/unittest CI verification in the target fork.
---
```

*End of Turn 6 · Complete 6-Turn Decomposition, Integration & Restriction Map Drafted.*
