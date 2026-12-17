# Cross-Disciplinary Open Problems (`RM-001` – `RM-025`)

> Part of **[202X — Open Problems That Could Accelerate AI Progress](../README.md)**.  
> **Entries:** 25 | **Priority Score Formula:** `0.20*Cap + 0.15*Comp + 0.15*Energy + 0.15*Sci + 0.15*Auto + 0.10*Tract + 0.10*Verif` (all dimensions on a 1–5 scale, max 5.00).

> **Scoring note:** Priority Score uses the seven listed component ratings on a 1–5 scale. Any AI Impact Dimensions section uses the same ratings; any Safety rating is supplemental and unweighted, while cross-domain comments are qualitative.

[← Back to Main Catalogue Overview](../README.md)

---

### RM-001 — Automated Informal-to-Formal Mathematical Conjecture & Proof Synthesis at Research Scale

- **Discipline:** Mathematics × Computer Science
- **Subfield:** Automated Theorem Proving & Neuro-Symbolic Reasoning
- **Problem Category:** Algorithmic limitation
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** EMERGING
- **AI Relevance:** CRITICAL
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2030
- **Priority Score:** 4.05 / 5.00 *(Cap: 4.5, Comp: 3.5, Energy: 2.5, Sci: 4.5, Auto: 4.5, Tract: 4, Verif: 5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Algorithmic / Formal Verification | Research Maturity: Competition-Grade Breakthroughs; Research-Math Nascent | AI Relevance: Critical (Eliminates reasoning hallucinations via machine-checkable proofs) | Evidence Quality: High (Peer-reviewed *Nature* 2024, 2025; NeurIPS 2023)

#### 1. Core Problem Statement
How to bridge the semantic gap between informal, intuition-driven mathematical reasoning and formal, machine-verified proof assistants (such as Lean) at the scale of open research mathematics rather than bounded competition problems. Current systems struggle to auto-formalize novel definitions, retrieve relevant lemmas across vast libraries, and synthesize deep multi-step proofs without massive test-time search.

#### 2. Why It Is Cross-Disciplinary
Pure mathematics supplies the conceptual abstractions, structural conjectures, and proof strategies, while computer science supplies dependent type theory, interactive theorem provers (Lean), retrieval-augmented neural architectures, and reinforcement learning search. Neither discipline alone can turn informal mathematical insight into scalable, hallucination-free automated discovery.

#### 3. Current State of Knowledge & Verified Literature
- **AlphaGeometry** (*Nature*, January 2024, Google DeepMind) combined a neural language model predicting auxiliary constructions with a symbolic deduction engine trained on 100 million synthetic geometric examples, solving 25 of 30 benchmarked IMO geometry problems.
- **AlphaProof** (*Nature*, 2025, Google DeepMind) applied AlphaZero-style reinforcement learning and Test-Time RL inside the Lean proof assistant on auto-formalized problems; combined with AlphaGeometry 2, it achieved 28/42 points (silver-medal standard) at the 2024 International Mathematical Olympiad.
- **LeanDojo / ReProver** (Yang et al., NeurIPS 2023, https://proceedings.neurips.cc) introduced an open-source Lean playground and the first retrieval-augmented language model for premise selection across large formal math libraries.

#### 4. Key Technical & Theoretical Bottlenecks
- **Auto-formalization fidelity:** Translating open-ended natural-language research papers into Lean without subtle semantic drift remains brittle.
- **Premise selection & library scale:** Searching across tens of thousands of interdependent definitions and lemmas creates an enormous branching factor.
- **Test-time compute cost:** Test-Time RL requires heavy compute per hard theorem, limiting throughput on frontier conjectures.

#### 5. Recursive Multiplier Mechanism
- **Direct:** Formal verification turns mathematical reasoning into a zero-hallucination RL environment, directly upgrading AI coding, compiler verification, and algorithmic correctness.
- **Indirect:** Verified proof assistants enable AI systems to formally prove the correctness of new optimization, cryptography, and distributed-consensus algorithms.
- **Speculative:** Self-improving neuro-symbolic loops where AI discovers new mathematical abstractions, formalizes them, and uses them to compress future proof search.
- **Bottleneck:** Scarcity of paired informal-formal research-level mathematical corpora.

#### 6. Proposed Research Directions
1. Jointly train auto-formalizers and provers using bidirectional cycle-consistency between informal LaTeX and Lean 4 tactics.
2. Develop hierarchical lemma-discovery agents that extract reusable sub-theorems during proof search.
3. Integrate retrieval-augmented premise selection with Test-Time RL value networks.

#### 7. Measurable Milestones & Falsifiability
- **2027:** >50% pass rate on formalized undergraduate/early-graduate benchmark theorems (e.g., Mathlib-level) with automated lemma discovery.
- **2029:** First AI-synthesized, Lean-verified proof of a previously open research-level mathematical lemma or conjecture.

#### 8. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability (`Cap`): 4.5** — Unlocks reliable multi-step symbolic and mathematical reasoning.
- **Compute Efficiency (`Comp`): 3.5** — Hierarchical lemmas cut search trees, though test-time RL remains costly.
- **Energy Efficiency (`Energy`): 2.5** — High search compute per proof, offset by reuse of verified libraries.
- **Scientific Acceleration (`Sci`): 4.5** — Directly accelerates pure mathematics and formalizable sciences.
- **Autonomy (`Auto`): 4.5** — Provides an exact, self-contained correctness oracle (Lean).
- **Tractability (`Tract`): 4** — Clear benchmark progression from IMO to research math.
- **Verifiability (`Verif`): 5** — 100% machine-checkable proof certificates.
- **Safety / Alignment Impact:** High positive impact via formal verification of AI-generated code and safety invariants.

#### 9. Cross-Links
`RM-002`, `RM-003`, `RM-004`, `RM-023`

---

### RM-002 — LLM-Driven Evolutionary Program Search for Open Combinatorial & Extremal Bounds

- **Discipline:** Mathematics × Computer Science
- **Subfield:** Evolutionary Computation & Extremal Combinatorics
- **Problem Category:** Algorithmic limitation
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** EMERGING
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2029
- **Priority Score:** 3.98 / 5.00 *(Cap: 4, Comp: 4, Energy: 3, Sci: 4.5, Auto: 4, Tract: 4, Verif: 4.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Algorithmic / Discovery | Research Maturity: Peer-Reviewed Proof of Concept (*Nature* 2024) | AI Relevance: High (Transforms LLMs from answer generators into interpretable algorithm evolvers) | Evidence Quality: High (Peer-reviewed *Nature*, January 2024)

#### 1. Core Problem Statement
How to generalize LLM-guided evolutionary program search ("searching in function space") from isolated combinatorial problems with fast deterministic evaluators to broad classes of open mathematical bounds, NP-hard heuristics, and continuous scientific optimization problems where evaluators are noisy or expensive.

#### 2. Why It Is Cross-Disciplinary
Extremal combinatorics and discrete mathematics define the structural conjectures (such as cap sets and Ramsey-type bounds), while computer science provides evolutionary databases, code-mutating LLMs, and automated verification harnesses.

#### 3. Current State of Knowledge & Verified Literature
- **FunSearch** (Romera-Paredes, Fawzi et al., *Nature*, January 2024, Google DeepMind) paired a pre-trained LLM with an automated evaluator in an evolutionary loop over executable Python functions. It discovered new constructions for the **cap set problem** surpassing decades-old human records in finite and asymptotic cases, and generated **online bin packing** heuristics outperforming First Fit and Best Fit.

#### 4. Key Technical & Theoretical Bottlenecks
- **Evaluator bottleneck:** FunSearch requires fast, exact, programmatic scoring functions; many scientific problems have slow or non-differentiable simulators.
- **Premature convergence:** Evolutionary program pools can get trapped in local syntactic optima without semantic diversity mechanisms.
- **Scale of problem classes:** Scaling from single-function heuristics (~20–50 lines) to multi-module algorithmic architectures.

#### 5. Recursive Multiplier Mechanism
- **Direct:** Automatically discovers faster scheduling, packing, routing, and compiler heuristics that reduce AI cluster overhead.
- **Indirect:** Produces human-readable executable code rather than black-box weights, letting researchers extract new mathematical principles.
- **Speculative:** Applying FunSearch-style evolution to mutate training optimizers, attention kernels, and RL search policies themselves.
- **Bottleneck:** Designing fast surrogate evaluators that do not reward-hack edge cases.

#### 6. Proposed Research Directions
1. Replace raw code mutation with AST-level and semantic-invariant program synthesis.
2. Couple evolutionary program search with learned surrogate evaluators validated periodically against exact solvers.
3. Apply function-space search to discover novel sparse attention and KV-cache eviction policies.

#### 7. Measurable Milestones & Falsifiability
- **2027:** Discovery of new state-of-the-art bounds on at least 5 open combinatorial or coding-theory benchmarks.
- **2028:** Automated discovery of production-deployed data-center scheduling or memory-allocation heuristics beating human baselines by >10%.

#### 8. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability (`Cap`): 4** — Generates novel, non-trivial algorithmic constructions.
- **Compute Efficiency (`Comp`): 4** — Directly optimizes packing, scheduling, and algorithmic constants.
- **Energy Efficiency (`Energy`): 3** — Search loop uses moderate inference, but outputs yield runtime savings.
- **Scientific Acceleration (`Sci`): 4.5** — Proven to break open mathematical records.
- **Autonomy (`Auto`): 4** — Closed-loop mutation and evaluation without human intervention.
- **Tractability (`Tract`): 4** — Already validated in *Nature* 2024; clear engineering path.
- **Verifiability (`Verif`): 4.5** — Outputs are deterministic, executable, inspectable programs.
- **Safety / Alignment Impact:** High transparency because discovered artifacts are readable code.

#### 9. Cross-Links
`RM-001`, `RM-003`, `RM-023`

---

### RM-003 — Reinforcement-Learning Discovery of Subquadratic & Hardware-Optimal Tensor Decomposition Algorithms

- **Discipline:** Mathematics × Computer Science
- **Subfield:** Algebraic Complexity Theory & Compiler/Kernel Optimization
- **Problem Category:** Algorithmic limitation
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** FRONTIER
- **AI Relevance:** CRITICAL
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2030
- **Priority Score:** 4.15 / 5.00 *(Cap: 4, Comp: 5, Energy: 4.5, Sci: 4, Auto: 3.5, Tract: 3.5, Verif: 4.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Algorithmic / Hardware-Software Co-Design | Research Maturity: Peer-Reviewed Breakthrough (*Nature* 2022) | AI Relevance: Critical (Matrix multiplication underpins virtually all deep learning compute) | Evidence Quality: High (Peer-reviewed *Nature*, 2022)

#### 1. Core Problem Statement
How to scale reinforcement-learning and algebraic search methods beyond small fixed-size tensors ($4 \times 4$ or $5 \times 5$ matrices) to discover asymptotically faster subquadratic bilinear algorithms and hardware-specific low-latency kernels for large-scale AI workloads (attention, convolutions, and structured linear layers).

#### 2. Why It Is Cross-Disciplinary
Algebraic complexity theory and multilinear algebra define tensor rank decompositions over finite and real fields, while computer science provides deep RL over massive action spaces ($>10^{12}$) and hardware-aware latency profiling on GPUs/TPUs.

#### 3. Current State of Knowledge & Verified Literature
- **AlphaTensor** (Fawzi et al., *Nature*, 2022, *[Discovering faster matrix multiplication algorithms with reinforcement learning](https://scholar.google.com/scholar?q=Discovering%20faster%20matrix%20multiplication%20algorithms%20with%20reinforcement%20learning)*, Google DeepMind) framed matrix multiplication tensor decomposition as a single-player game (*TensorGame*). It discovered algorithms for $4 \times 4$ matrices over finite fields requiring fewer multiplications than Strassen's two-level algorithm for the first time in 50 years, and generated custom GPU/TPU-tailored algorithms minimizing hardware latency.

#### 4. Key Technical & Theoretical Bottlenecks
- **Combinatorial explosion:** Action spaces grow super-exponentially with tensor dimension, limiting direct RL to small base cases.
- **Numerical stability:** Algorithms discovered over finite fields or with low tensor rank can suffer floating-point precision loss in FP16/BF16 AI hardware.
- **Memory bandwidth vs. FLOPs:** Reducing scalar multiplications does not automatically reduce wall-clock time if intermediate additions increase SRAM/register pressure.

#### 5. Recursive Multiplier Mechanism
- **Direct:** Every percentage point improvement in core GEMM/attention tensor kernels directly reduces training and inference cost across all AI models.
- **Indirect:** Faster matrix primitives accelerate the RL search and neural training loops used to discover the next generation of kernels.
- **Speculative:** Discovering novel bilinear decompositions for multi-head attention or state-space recurrences that break quadratic scaling in practice.
- **Bottleneck:** Bridging theoretical tensor rank with mixed-precision numerical stability and hardware memory hierarchies.

#### 6. Proposed Research Directions
1. Incorporate floating-point condition-number penalties and register-tiling cost models directly into the TensorGame reward function.
2. Use hierarchical symmetry reduction and group-equivariant RL policies to scale tensor decomposition to $8 \times 8$ and $16 \times 16$ blocks.
3. Extend tensor-game formulations to fused attention-MLP blocks and sparse structured matrices.

#### 7. Measurable Milestones & Falsifiability
- **2027:** Discovery of numerically stable BF16/FP8 matrix-multiplication kernels beating cuBLAS/CUTLASS on next-gen GPU architectures by >5% wall-clock latency.
- **2029:** Improved asymptotic exponent $\omega$ upper bounds or new practical subquadratic tensor-contraction schemes validated at cluster scale.

#### 8. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability (`Cap`): 4** — Unlocks larger models and longer contexts within fixed compute budgets.
- **Compute Efficiency (`Comp`): 5** — Directly targets the core arithmetic bottleneck of AI.
- **Energy Efficiency (`Energy`): 4.5** — Fewer operations and lower latency translate directly to lower datacenter power.
- **Scientific Acceleration (`Sci`): 4** — Accelerates all linear-algebra-bound scientific simulations.
- **Autonomy (`Auto`): 3.5** — Automated search with exact algebraic verification.
- **Tractability (`Tract`): 3.5** — Hard scaling beyond $5 \times 5$, but hardware-specific kernel search is tractable.
- **Verifiability (`Verif`): 4.5** — Algebraic identities are 100% verifiable; numerical stability is empirically testable.
- **Safety / Alignment Impact:** Neutral/positive (pure efficiency multiplier).

#### 9. Cross-Links
`RM-001`, `RM-002`, `RM-005`

---

### RM-004 — Automated Numerical-to-Symbolic Conjecture Generation for Fundamental Mathematical Constants

- **Discipline:** Mathematics × Computer Science
- **Subfield:** Experimental Mathematics & Symbolic Discovery
- **Problem Category:** Algorithmic limitation
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** EMERGING
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2032
- **Priority Score:** 3.50 / 5.00 *(Cap: 3.5, Comp: 3, Energy: 2.5, Sci: 4.5, Auto: 4, Tract: 3.5, Verif: 3.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Algorithmic / Discovery | Research Maturity: Peer-Reviewed Proof of Concept (*Nature* 2021) | AI Relevance: Medium-High (Tests automated hypothesis generation without prior human intuition) | Evidence Quality: High (Peer-reviewed *Nature*, 2021)

#### 1. Core Problem Statement
How to systematically pair high-precision numerical conjecture generators (which discover identities for $\pi$, $e$, Catalan's constant, and Riemann zeta values via numerical matching) with automated symbolic proof engines, transforming empirical numerical coincidences into proven theorems across broader classes of special functions and algebraic invariants.

#### 2. Why It Is Cross-Disciplinary
Analytic number theory and special-function mathematics define the target constants and continued-fraction structures, while computer science supplies Meet-In-The-Middle hashing, gradient-based discrete optimization, and arbitrary-precision arithmetic.

#### 3. Current State of Knowledge & Verified Literature
- **The Ramanujan Machine** (Raayoni et al., *Nature*, 2021) used Meet-In-The-Middle and gradient descent optimization over numerical values to autonomously generate novel continued-fraction conjectures for $\pi$, $e$, Catalan's constant, and Riemann zeta values without prior human formulas or formal proofs.

#### 4. Key Technical & Theoretical Bottlenecks
- **Proof gap:** Numerical matching to hundreds of digits does not constitute a formal proof; many generated conjectures remain unproven.
- **Search space sparsity:** Extending beyond polynomial continued fractions to multi-variable hypergeometric series or modular forms explodes the search space.

#### 5. Recursive Multiplier Mechanism
- **Direct:** Establishes a generalizable "conjecture-then-prove" pipeline where numerical/neural pattern finders feed formal provers (`RM-001`).
- **Indirect:** New continued-fraction and rational approximations can yield faster high-precision numerical evaluation routines for scientific computing.
- **Speculative:** Discovering previously unknown algebraic relations in Feynman integrals or quantum field theory amplitudes.
- **Bottleneck:** Automated translation from conjectured identities to structural proof strategies.

#### 6. Proposed Research Directions
1. Connect Ramanujan Machine conjecture outputs directly to Lean 4 (`RM-001`) and symbolic computer algebra systems (SymPy/Mathematica) for automated proof attempts.
2. Replace brute-force/gradient search with transformer-based sequence models trained on known special-function identities.

#### 7. Measurable Milestones & Falsifiability
- **2027:** Automated conjecture-and-proof pipeline that both discovers and formally verifies >50 new continued-fraction or series identities.
- **2030:** Application of numerical-to-symbolic conjecture generation to open constants in mathematical physics (e.g., Feynman integral periods).

#### 8. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability (`Cap`): 3.5** — Advances automated hypothesis formation.
- **Compute Efficiency (`Comp`): 3** — Moderate search compute; fast numerical evaluation.
- **Energy Efficiency (`Energy`): 2.5** — Minor direct energy impact.
- **Scientific Acceleration (`Sci`): 4.5** — High value for number theory and mathematical physics.
- **Autonomy (`Auto`): 4** — Autonomous conjecture discovery; needs proof coupling for full closure.
- **Tractability (`Tract`): 3.5** — Demonstrated in *Nature* 2021.
- **Verifiability (`Verif`): 3.5** — High-precision numerical verification is easy; formal proof remains harder.
- **Safety / Alignment Impact:** Low risk, pure mathematical discovery.

#### 9. Cross-Links
`RM-001`, `RM-002`, `RM-025`

---

### RM-005 — Continuous-Variable Thermodynamic Computing for Native Probabilistic AI & Linear Algebra

- **Discipline:** Physics × Computer Science
- **Subfield:** Statistical Mechanics & Probabilistic Hardware Architecture
- **Problem Category:** Research opportunity
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** EMERGING
- **AI Relevance:** CRITICAL
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2031
- **Priority Score:** 4.15 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 5, Sci: 4, Auto: 3.5, Tract: 4, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Hardware / Algorithmic Co-Design | Research Maturity: Early Experimental Prototypes (*Nature Communications* 2025) | AI Relevance: Critical (Targets energy wall of diffusion models, Bayesian inference, and matrix inversion) | Evidence Quality: High (Peer-reviewed *Nature Communications* April 2025; arXiv 2023–2025)

#### 1. Core Problem Statement
How to scale continuous-variable thermodynamic computers—which harness physical thermal and electrical fluctuations governed by Langevin dynamics rather than digital pseudorandom number generators—from small proof-of-concept RLC boards to large-scale, programmable silicon architectures capable of executing generative diffusion sampling, Bayesian uncertainty quantification, and linear algebra at orders-of-magnitude lower energy than GPUs.

#### 2. Why It Is Cross-Disciplinary
Statistical mechanics and nonequilibrium thermodynamics govern the stochastic differential equations and fluctuation-dissipation relations of coupled physical oscillators, while computer science provides probabilistic ML algorithms (diffusion, Monte Carlo, Bayesian neural networks) and digital-analog hybrid interfaces.

#### 3. Current State of Knowledge & Verified Literature
- **Stochastic Processing Unit (SPU)** (Melanson, Coles et al., Normal Computing; arXiv 2023, peer-reviewed in *Nature Communications*, April 2025) demonstrated a continuous-variable thermodynamic computer built from coupled RLC unit cells on a PCB, experimentally executing Gaussian sampling, thermodynamic matrix inversion, and neural network uncertainty quantification.
- **Thermodynamic AI Unification** (Coles, Melanson et al., arXiv 2023–2025) unified diffusion models, Bayesian inference, and Monte Carlo sampling under a shared physics-based thermodynamic framework, alongside commercial efforts such as Extropic's **Thermodynamic Sampling Unit (TSU)** and `thrml` simulation stack (2025).

#### 4. Key Technical & Theoretical Bottlenecks
- **Coupling density & precision:** Scaling all-to-all or dense programmable couplings across thousands or millions of analog thermodynamic cells without crosstalk or calibration drift.
- **Non-Gaussian / nonlinear potentials:** Extending beyond quadratic Hamiltonians (Gaussian sampling/linear algebra) to expressive non-convex energy landscapes needed for frontier generative models.
- **Digital I/O bottleneck:** ADC/DAC conversion overhead between digital memory and analog thermodynamic cores can erase energy gains if not amortized.

#### 5. Recursive Multiplier Mechanism
- **Direct:** Slashes the energy and latency of probabilistic sampling, diffusion denoising, and Bayesian posterior estimation.
- **Indirect:** Enables affordable uncertainty quantification and ensemble sampling during AI training and scientific simulation.
- **Speculative:** Native Langevin-dynamics chips running continuous-time generative world models and evolutionary search at near-thermal noise limits.
- **Bottleneck:** CMOS-compatible monolithic integration of programmable coupling networks.

#### 6. Proposed Research Directions
1. Co-design non-Gaussian nonlinear circuit elements (e.g., Josephson-free CMOS/memristive nonlinearities) for multi-modal energy-based models.
2. Develop hybrid digital-thermodynamic compilers that partition deterministic layers to digital/optical accelerators and stochastic sampling to SPUs/TSUs.
3. Implement on-chip feedback calibration to compensate for component mismatch and temperature drift.

#### 7. Measurable Milestones & Falsifiability
- **2027:** Integrated silicon SPU/TSU prototype with >1,000 programmable coupled stochastic nodes demonstrating >100× energy reduction over GPU baselines on Boltzmann/diffusion sampling.
- **2030:** Hybrid thermodynamic-digital accelerator deployed for commercial generative modeling or Bayesian scientific inference.

#### 8. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability (`Cap`): 4** — Unlocks native probabilistic and uncertainty-aware AI at scale.
- **Compute Efficiency (`Comp`): 4.5** — Replaces iterative digital Monte Carlo/matrix inversion with physical relaxation.
- **Energy Efficiency (`Energy`): 5** — Directly converts ambient thermal noise into computational work.
- **Scientific Acceleration (`Sci`): 4** — Accelerates Bayesian inverse problems and statistical physics sampling.
- **Autonomy (`Auto`): 3.5** — Hardware executes sampling autonomously once programmed.
- **Tractability (`Tract`): 4** — PCB prototypes already peer-reviewed; silicon scaling underway.
- **Verifiability (`Verif`): 4** — Output distributions can be statistically verified against exact target measures.
- **Safety / Alignment Impact:** Positive via native, affordable uncertainty quantification (reducing overconfident hallucinations).

#### 9. Cross-Links
`RM-006`, `RM-007`, `RM-008`

---

### RM-006 — Scalable End-to-End In-Situ & Fully-Forward Optical Training for Photonic Neural Networks

- **Discipline:** Physics × Computer Science
- **Subfield:** Integrated Photonics & Physical Neural Training
- **Problem Category:** Research opportunity
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** EMERGING
- **AI Relevance:** CRITICAL
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2031
- **Priority Score:** 4.15 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 5, Sci: 3.5, Auto: 4, Tract: 4, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Hardware / Algorithmic Co-Design | Research Maturity: Experimental Chip Prototypes (*Science* 2023, *Nature* 2024, *Nature* 2026) | AI Relevance: Critical (Eliminates digital GPU training dependency and sim-to-real mismatch in optical AI) | Evidence Quality: High (Peer-reviewed *Science* 2023; *Nature* 2024, 2026)

#### 1. Core Problem Statement
How to scale *in situ* and fully-forward optical training methods—where gradients and weight updates are computed directly inside physical photonic integrated circuits (PICs) without offloading to digital GPUs—to deep, multi-million/billion-parameter neural architectures while maintaining robustness against fabrication variations, thermal crosstalk, and optical nonlinearities.

#### 2. Why It Is Cross-Disciplinary
Wave optics, Lorentz reciprocity, and silicon photonics govern Mach-Zehnder interferometer (MZI) meshes and optical nonlinearities, while machine learning theory supplies adjoint variable methods, parameter-shift rules, and forward-only gradient estimators.

#### 3. Current State of Knowledge & Verified Literature
- **Experimental In Situ Backpropagation** (Pai et al., *Science*, April 2023) demonstrated a multilayer PIC performing true *in situ* backpropagation by interfering backward error-encoded light with forward inference fields.
- **Fully Forward Mode (FFM) Training** (Xue, Zhou, Xu, Yu, Dai & Fang, *Nature*, August 2024) exploited spatial symmetry and Lorentz reciprocity to train optical neural networks using only forward light propagation, bypassing backward optical routing.
- **End-to-End On-Chip Backpropagation** (Ashtiani, Idjadi & Kim, *Nature*, March 2026) realized an integrated photonic deep neural network executing both linear and nonlinear operations on-chip with >90% classification accuracy despite fabrication flaws.

#### 4. Key Technical & Theoretical Bottlenecks
- **Footprint & integration density:** MZI meshes and thermo-optic phase shifters occupy large silicon area compared to nanometer CMOS transistors.
- **All-optical nonlinearity:** Implementing low-power, fast, cascadable optical activation functions without frequent O-E-O (optical-electrical-optical) conversion remains difficult.
- **Phase-shifter endurance & speed:** Scaling fast, non-volatile, low-loss optical weight updates across millions of parameters.

#### 5. Recursive Multiplier Mechanism
- **Direct:** Enables speed-of-light, ultra-low-energy matrix-vector operations and on-chip training for future AI accelerators.
- **Indirect:** Eliminates the digital-twin simulation bottleneck that previously prevented large photonic chips from matching digital accuracy.
- **Speculative:** Self-calibrating optical AI clusters that continuously adapt weights in situ using physical wave interference.
- **Bottleneck:** Compact, CMOS-foundry-compatible non-volatile photonic memory and low-threshold optical nonlinearities.

#### 6. Proposed Research Directions
1. Combine wavelength-division multiplexing (WDM) with Fully Forward Mode training to parallelize gradient estimation across optical frequencies.
2. Integrate phase-change materials (PCMs) or thin-film lithium niobate modulators to shrink phase-shifter footprint and static power.
3. Co-design transformer/SSM blocks specifically tailored to unitary and complex-valued photonic matrix primitives.

#### 7. Measurable Milestones & Falsifiability
- **2027:** Integrated photonic chip with >10,000 trainable optical parameters trained end-to-end *in situ* at >10× better energy-delay product than digital CMOS.
- **2030:** Multi-chip WDM photonic accelerator executing both inference and fine-tuning of >100M-parameter models.

#### 8. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability (`Cap`): 4** — Enables ultra-low-latency, high-bandwidth neural processing.
- **Compute Efficiency (`Comp`): 4.5** — Exploits passive wave interference and WDM parallelism.
- **Energy Efficiency (`Energy`): 5** — Photonic linear algebra avoids capacitive wire-charging losses.
- **Scientific Acceleration (`Sci`): 3.5** — High impact on optical computing and physical neural systems.
- **Autonomy (`Auto`): 4** — On-chip training removes digital host-in-the-loop calibration.
- **Tractability (`Tract`): 4** — Rapidly advancing from *Science* 2023 to *Nature* 2026 demonstrations.
- **Verifiability (`Verif`): 4** — Measurable accuracy and energy-per-MAC benchmarks.
- **Safety / Alignment Impact:** Neutral/positive (hardware efficiency enabler).

#### 9. Cross-Links
`RM-005`, `RM-007`, `RM-008`, `RM-020`

---

### RM-007 — Adiabatic & Reversible Logic Architectures Approaching the Landauer Limit for AI Inference and Training

- **Discipline:** Physics × Computer Science
- **Subfield:** Thermodynamics of Computation & Low-Power Hardware
- **Problem Category:** Research opportunity
- **Status:** ENGINEERING BOTTLENECK
- **Research Maturity:** EMERGING
- **AI Relevance:** HIGH
- **Evidence Quality:** MEDIUM
- **Timeline Outlook:** 2028–2035
- **Priority Score:** 3.65 / 5.00 *(Cap: 3, Comp: 3.5, Energy: 5, Sci: 3.5, Auto: 3, Tract: 3.5, Verif: 4.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Hardware / Theoretical Physics | Research Maturity: Early Hardware Startups & Theoretical Bounds | AI Relevance: High (Addresses long-term physical energy ceiling of post-Moore AI scaling) | Evidence Quality: Medium-High (Foundational physics + recent arXiv thermodynamic DNN bounds; startup engineering)

#### 1. Core Problem Statement
How to design practical, high-clock-rate adiabatic and logically reversible CMOS/resonant circuits that recycle switching charge to bypass capacitive $CV^2$ dissipation and approach Landauer's thermodynamic limit ($E \ge k_B T \ln 2$ per erased bit) for AI inference and training, while quantifying the fundamental thermodynamic cost of noisy gradient-based learning.

#### 2. Why It Is Cross-Disciplinary
Statistical physics and information thermodynamics establish Landauer's principle and non-equilibrium free-energy bounds for inference versus training, while electrical engineering and computer architecture design reversible logic gates, resonant LC power clocks, and reversible neural pipelines.

#### 3. Current State of Knowledge & Verified Literature
- **Landauer's Principle & Adiabatic Recovery:** Standard irreversible CMOS dumps transistor charge to ground; resonant LC adiabatic circuits (such as work originating from Sandia National Laboratories and commercialized by Vaire Computing) recycle energy back into the power supply.
- **Thermodynamic Bounds on DNNs** (recent arXiv studies on DNN energy bounds) distinguish quasi-static inference—which can theoretically proceed reversibly via model Hamiltonians with zero minimum thermodynamic free-energy cost—from training, where statistical noise and gradient updates impose an unavoidable thermodynamic dissipation floor.

#### 4. Key Technical & Theoretical Bottlenecks
- **Speed-energy tradeoff:** Adiabatic charging requires slow ramp times relative to circuit RC constants; achieving competitive AI throughput requires ultra-high-Q resonators.
- **Garbage-bit overhead:** Logically reversible gates must either uncompute intermediate activations (doubling/tripling circuit depth) or store history, creating a memory-energy tradeoff.
- **Training irreversibility:** Parameter updates and stochastic gradient noise inherently erase information about prior states.

#### 5. Recursive Multiplier Mechanism
- **Direct:** Breaks the multi-gigawatt datacenter power bottleneck for large-scale AI inference.
- **Indirect:** Forces co-design of reversible neural architectures (e.g., RevNets, invertible flows) that naturally minimize activation memory.
- **Speculative:** Ultra-dense 3D AI chips that would otherwise melt under irreversible CMOS heat dissipation become thermally viable.
- **Bottleneck:** On-chip high-Q inductors/resonators and parasitic leakage at advanced process nodes.

#### 6. Proposed Research Directions
1. Co-design invertible neural network architectures (reversible transformers/ResNets) with adiabatic resonant-clocked silicon.
2. Quantify exact finite-time thermodynamic dissipation bounds for quantized/low-precision training.
3. Benchmark hybrid architectures combining reversible inference cores with conventional irreversible update units.

#### 7. Measurable Milestones & Falsifiability
- **2028:** Silicon demonstration of a reversible/adiabatic matrix-multiply or transformer-inference tile achieving >10× lower energy per operation than iso-node standard CMOS.
- **2032:** Commercial deployment of resonant-clocked adiabatic accelerators for high-volume AI inference.

#### 8. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability (`Cap`): 3** — Primarily an efficiency/scaling enabler rather than a direct algorithmic leap.
- **Compute Efficiency (`Comp`): 3.5** — High throughput requires careful pipelining to offset adiabatic ramp times.
- **Energy Efficiency (`Energy`): 5** — Directly attacks the fundamental physics of compute heat dissipation.
- **Scientific Acceleration (`Sci`): 3.5** — Advances non-equilibrium thermodynamics of information.
- **Autonomy (`Auto`): 3** — Hardware substrate enabler.
- **Tractability (`Tract`): 3.5** — Resonant CMOS prototypes exist; scaling to full AI accelerators is challenging.
- **Verifiability (`Verif`): 4.5** — Power dissipation and reversibility are directly measurable.
- **Safety / Alignment Impact:** Positive environmental and energy-sustainability impact.

#### 9. Cross-Links
`RM-005`, `RM-006`, `RM-013`, `RM-020`

---

### RM-008 — Scalable Coherent Ising Machines & Physical Dynamical Solvers for NP-Hard Combinatorial Optimization

- **Discipline:** Physics × Computer Science
- **Subfield:** Nonlinear Optics, Quantum/Thermal Annealing & Combinatorial Optimization
- **Problem Category:** Research opportunity
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2031
- **Priority Score:** 3.90 / 5.00 *(Cap: 3.5, Comp: 4.5, Energy: 4, Sci: 4, Auto: 3.5, Tract: 3.5, Verif: 4.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Hardware / Algorithmic | Research Maturity: Experimental Systems & Benchmarking (*Nature Reviews Physics* 2022) | AI Relevance: High (Accelerates discrete optimization, Boltzmann sampling, and neuro-symbolic constraint solving) | Evidence Quality: High (Peer-reviewed *Nature Reviews Physics*, 2022)

#### 1. Core Problem Statement
How to scale physical Ising machines—including optical Coherent Ising Machines (CIMs), simulated bifurcation processors, spintronic thermal annealers, and quantum annealers—to solve dense, high-precision NP-hard combinatorial optimization problems with provable or empirically superior Time-to-Solution (TTS) scaling compared to classical heuristic algorithms on GPUs.

#### 2. Why It Is Cross-Disciplinary
Statistical physics and nonlinear optics provide the Ising Hamiltonian $H = -\sum_{i<j} J_{ij}\sigma_i\sigma_j - \sum_i h_i \sigma_i$, Degenerate Optical Parametric Oscillators (DOPOs), and phase-transition dynamics, while computer science supplies NP-hardness reductions, benchmarking against branch-and-bound/tabu search, and hybrid ML-optimization pipelines.

#### 3. Current State of Knowledge & Verified Literature
- **Ising Machines Review** (Mohseni, McMahon & Byrnes, *Nature Reviews Physics*, 2022, *[Ising machines as hardware solvers of combinatorial optimization problems](https://scholar.google.com/scholar?q=Ising%20machines%20as%20hardware%20solvers%20of%20combinatorial%20optimization%20problems)*) established a standardized taxonomy comparing optical CIMs, classical thermal annealers, and quantum annealers using Success Probability, Time-to-Solution (TTS), and $N$-spin scaling relations.

#### 4. Key Technical & Theoretical Bottlenecks
- **Spin-glass freezing & local minima:** Physical annealers still suffer from critical slowing down and trapping in rugged energy landscapes for frustrated instances.
- **Coupling precision & connectivity:** Realizing dense, programmable $J_{ij}$ matrices with high bit-precision in physical hardware without quadratic area/power blowup.
- **Embedding overhead:** Mapping arbitrary NP problems onto sparse hardware topologies introduces auxiliary spins that degrade TTS.

#### 5. Recursive Multiplier Mechanism
- **Direct:** Accelerates combinatorial bottlenecks in chip placement/routing, compiler scheduling, protein side-chain packing, and discrete energy-based ML.
- **Indirect:** Provides fast hardware samplers for training Boltzmann machines and discrete latent-variable models.
- **Speculative:** Co-designed neuro-symbolic agents that offload NP-hard constraint satisfaction and planning subproblems to physical Ising co-processors.
- **Bottleneck:** Demonstrating unambiguous TTS advantage over GPU-accelerated simulated bifurcation on realistic, non-synthetic benchmarks.

#### 6. Proposed Research Directions
1. Combine optical/electronic CIMs with machine-learned coupling schedules and adaptive pump modulation to escape local minima.
2. Develop higher-order (k-local) physical spin interactions natively to avoid quadratic embedding overhead.
3. Standardize open benchmarks comparing physical Ising hardware against state-of-the-art GPU solvers at fixed energy and wall-clock budgets.

#### 7. Measurable Milestones & Falsifiability
- **2027:** Integrated optoelectronic or CMOS-spintronic Ising machine demonstrating >10× TTS or energy-to-solution advantage over A100/H100 GPUs on dense >5,000-variable Max-Cut/QUBO benchmarks.
- **2030:** Deployment of Ising co-processors in EDA chip-design or discrete AI planning loops.

#### 8. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability (`Cap`): 3.5** — Strengthens discrete planning and constraint satisfaction.
- **Compute Efficiency (`Comp`): 4.5** — Native analog relaxation for NP-hard search.
- **Energy Efficiency (`Energy`): 4** — Optical/spintronic relaxation avoids digital branch-and-bound overhead.
- **Scientific Acceleration (`Sci`): 4** — Impacts logistics, molecular docking, and statistical physics.
- **Autonomy (`Auto`): 3.5** — Hardware solver operates autonomously once QUBO is compiled.
- **Tractability (`Tract`): 3.5** — Strong prototypes exist; beating tuned GPU heuristics at scale is the key hurdle.
- **Verifiability (`Verif`): 4.5** — Candidate solutions are trivially verifiable in polynomial time.
- **Safety / Alignment Impact:** Neutral/positive.

#### 9. Cross-Links
`RM-005`, `RM-006`, `RM-020`

---

### RM-009 — Resolution-Invariant Neural Operators & Physics-Informed Solvers for Multi-Scale PDEs

- **Discipline:** Physics × Computer Science
- **Subfield:** Scientific Machine Learning & Operator Learning
- **Problem Category:** Algorithmic limitation
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** CRITICAL
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2029
- **Priority Score:** 4.03 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 4, Sci: 4.5, Auto: 3.5, Tract: 4, Verif: 3.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Algorithmic / Modeling | Research Maturity: Widely Adopted Foundation Methods (ICLR 2021, *Nature Reviews Physics* 2021) | AI Relevance: Critical (Unlocks orders-of-magnitude faster physical simulation for world models and engineering) | Evidence Quality: High (Peer-reviewed ICLR 2021; *Nature Reviews Physics*, 2021)

#### 1. Core Problem Statement
How to combine the resolution-invariance and infinite-dimensional function-space generalization of neural operators with the conservation-law guarantees and low-data inverse-problem capability of physics-informed neural networks (PINNs), so that surrogate solvers remain stable, accurate, and physically consistent across extreme multi-scale regimes (e.g., turbulence, plasma physics, climate, and continuum mechanics) over long rollouts.

#### 2. Why It Is Cross-Disciplinary
Continuum physics and PDE theory supply conservation laws, boundary conditions, and spectral/multiscale structure, while deep learning supplies Fourier-space integral kernels, automatic differentiation, and operator-learning architectures.

#### 3. Current State of Knowledge & Verified Literature
- **Fourier Neural Operator (FNO)** (Li, Kovachki, Azizzadenesheli, Liu, Bhattacharya, Stuart & Anandkumar, ICLR 2021) parameterized integral kernels in Fourier space via FFT, achieving resolution-invariance and up to 1,000× speedups over traditional numerical PDE solvers.
- **Physics-Informed Machine Learning** (Karniadakis, Kevrekidis, Lu, Perdikaris, Wang & Yang, *Nature Reviews Physics*, 2021) systematized PINNs and physics-constrained architectures that embed PDE residuals, symmetries, and conservation laws to solve forward and inverse problems in sparse-data regimes.

#### 4. Key Technical & Theoretical Bottlenecks
- **Autoregressive rollout instability:** Learned PDE operators accumulate high-frequency errors over long time horizons, diverging or violating conservation laws.
- **Complex geometries & shocks:** Standard FFT-based operators struggle with irregular boundaries, sharp discontinuities, and adaptive meshes.
- **PINN optimization stiffness:** Multi-term PDE residual losses create ill-conditioned gradients that fail on high-Reynolds-number or stiff multi-scale systems.

#### 5. Recursive Multiplier Mechanism
- **Direct:** Accelerates physical simulation by 2–3 orders of magnitude, enabling AI agents to run millions of virtual physics experiments for engineering and materials design.
- **Indirect:** Provides physically grounded world models for robotics, fusion control, and weather/climate forecasting (`RM-025`).
- **Speculative:** Self-correcting hybrid neural-numerical solvers that automatically invoke exact classical solvers only where learned operator uncertainty spikes.
- **Bottleneck:** Rigorous a posteriori error bounds during out-of-distribution rollouts.

#### 6. Proposed Research Directions
1. Enforce exact conservation laws and symplectic/Hamiltonian structure as hard architectural constraints rather than soft penalty terms.
2. Develop hybrid neural-operator + classical-solver architectures with learned error estimators triggering local mesh refinement.
3. Scale pre-trained multi-physics operator foundation models across diverse PDE families.

#### 7. Measurable Milestones & Falsifiability
- **2027:** Multi-physics neural operator matching DNS/LES accuracy on 3D turbulent flows over >1,000 rollout steps with <1% conservation-law drift at >100× speedup.
- **2029:** Routine replacement of classical CFD/FEA inner loops in autonomous engineering design workflows.

#### 8. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability (`Cap`): 4** — Gives AI systems fast, physically consistent simulation capabilities.
- **Compute Efficiency (`Comp`): 4.5** — Orders-of-magnitude speedup over classical numerical solvers.
- **Energy Efficiency (`Energy`): 4** — Drastically reduces HPC cluster energy for PDE workloads.
- **Scientific Acceleration (`Sci`): 4.5** — Broadly accelerates fluid dynamics, climate, fusion, and mechanics.
- **Autonomy (`Auto`): 3.5** — Enables fast inner-loop simulation for autonomous design agents.
- **Tractability (`Tract`): 4** — Strong theoretical and empirical foundations already established.
- **Verifiability (`Verif`): 3.5** — Checkable against PDE residuals and conservation laws, though OOD bounds remain open.
- **Safety / Alignment Impact:** Positive (interpretable physical constraints).

#### 9. Cross-Links
`RM-010`, `RM-011`, `RM-025`

---

### RM-010 — First-Principles Neural Quantum States for Strongly Correlated Fermionic Systems & Excited States

- **Discipline:** Physics × Materials Science
- **Subfield:** Quantum Many-Body Physics & Ab Initio Quantum Chemistry
- **Problem Category:** Research opportunity
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2031
- **Priority Score:** 3.90 / 5.00 *(Cap: 4, Comp: 3.5, Energy: 3, Sci: 5, Auto: 3.5, Tract: 4, Verif: 4.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Modeling / Computational Physics | Research Maturity: Peer-Reviewed Breakthroughs (*Science* 2017, *Phys. Rev. Res.* 2020, *Science* 2024) | AI Relevance: High (Solves quantum many-body bottleneck for materials and quantum hardware design) | Evidence Quality: High (Peer-reviewed *Science* 2017, 2024; *Physical Review Research* 2020)

#### 1. Core Problem Statement
How to scale antisymmetric Neural Quantum States (NQS) and fermionic neural networks—capable of solving the many-electron Schrödinger equation from first principles without hand-crafted basis sets—to large, strongly correlated periodic solids, high-temperature superconductors, and complex excited-state manifolds where Density Functional Theory (DFT) fails qualitatively.

#### 2. Why It Is Cross-Disciplinary
Quantum many-body physics provides the variational principle, Pauli antisymmetry constraints, and Variational Monte Carlo (VMC) formalism, while machine learning provides expressive determinant/attention architectures (FermiNet, Psiformer) and stochastic reconfiguration optimizers.

#### 3. Current State of Knowledge & Verified Literature
- **Neural Quantum States** (Carleo & Troyer, *Science*, 2017) introduced deep neural representations of quantum many-body wavefunctions via VMC.
- **FermiNet** (Pfau, Spencer, Matthews & Foulkes, *Physical Review Research*, 2020) enforced exact fermionic antisymmetry to achieve chemical accuracy on atoms and molecules *ab initio*.
- **Excited States Scaling** (Pfau et al., *Science*, August 2024) extended NQS/FermiNet frameworks to accurately compute quantum excited states of molecules and materials, complementing periodic-system and electron-gas studies.

#### 4. Key Technical & Theoretical Bottlenecks
- **Cubic/quartic determinant scaling:** Evaluating Slater determinants and their Laplacians scales poorly ($O(N^3)$–$O(N^4)$) with electron count $N$.
- **Finite-size & periodic effects:** Extrapolating supercell VMC calculations to the thermodynamic limit in correlated solids (cuprates, nickelates, heavy fermions) remains expensive.
- **Optimization of excited states:** Avoiding variational collapse while maintaining orthogonality across dense excited spectra.

#### 5. Recursive Multiplier Mechanism
- **Direct:** Generates gold-standard quantum-mechanical ground and excited-state reference data where DFT is unreliable.
- **Indirect:** Trains next-generation universal interatomic potentials (`RM-011`) and inverse-design models (`RM-019`) on beyond-DFT accuracy, unlocking room-temperature superconductor and solid-electrolyte discovery.
- **Speculative:** Discovering novel quantum phases and superconducting pairing mechanisms directly from neural wavefunction nodal structures.
- **Bottleneck:** Scaling electron count from tens to hundreds/thousands of correlated electrons.

#### 6. Proposed Research Directions
1. Combine localized/sparse orbital representations or tensor-network pre-conditioning with FermiNet/Psiformer to reduce $O(N^3)$ scaling.
2. Amortize wavefunction optimization across families of geometries and stoichiometries (foundation NQS).
3. Use NQS-generated beyond-DFT datasets to fine-tune equivariant MLIPs for strongly correlated oxides and hydrides.

#### 7. Measurable Milestones & Falsifiability
- **2027:** Ab initio NQS calculation of strongly correlated periodic unit cells (>100 electrons) matching experimental band gaps and magnetic order within chemical accuracy.
- **2030:** NQS-driven active-learning loop predicting a new superconducting or strongly correlated quantum phase verified experimentally.

#### 8. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability (`Cap`): 4** — Breaks classical basis-set limits in quantum simulation.
- **Compute Efficiency (`Comp`): 3.5** — Better scaling than exact diagonalization/CCSD(T), though still VMC-heavy.
- **Energy Efficiency (`Energy`): 3** — High HPC cost per system, amortized when distilling into MLIPs.
- **Scientific Acceleration (`Sci`): 5** — Transformative for condensed matter, catalysis, and quantum chemistry.
- **Autonomy (`Auto`): 3.5** — Variational energy provides an exact, parameter-free objective.
- **Tractability (`Tract`): 4** — Rapidly advancing from 2020 to *Science* 2024.
- **Verifiability (`Verif`): 4.5** — Upper-bound variational principle guarantees rigorous benchmarking.
- **Safety / Alignment Impact:** Positive (clean energy, batteries, quantum tech).

#### 9. Cross-Links
`RM-011`, `RM-012`, `RM-019`

---

### RM-011 — Universal Higher-Order Equivariant Machine Learning Interatomic Potentials Across the Periodic Table

- **Discipline:** Physics × Materials Science
- **Subfield:** Computational Materials Science & Geometric Deep Learning
- **Problem Category:** Research opportunity
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** FRONTIER
- **AI Relevance:** CRITICAL
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2028
- **Priority Score:** 4.23 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 4, Sci: 5, Auto: 4, Tract: 4.5, Verif: 3.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Modeling / Foundation Models | Research Maturity: Rapidly Scaling Foundation Models (NeurIPS 2022–2025) | AI Relevance: Critical (Core simulation engine for autonomous materials discovery) | Evidence Quality: High (Peer-reviewed NeurIPS 2022; *Nature* / *npj* 2023–2025)

#### 1. Core Problem Statement
How to build universal machine learning interatomic potentials (uMLIPs) that maintain quantum-mechanical accuracy not only on near-equilibrium bulk crystals, but also across out-of-distribution regimes—including surfaces, grain boundaries, point defects, chemical reactions, extreme pressures, and long-range electrostatics—across the entire periodic table.

#### 2. Why It Is Cross-Disciplinary
Condensed matter physics and quantum chemistry define $E(3)$ Euclidean symmetries, many-body cluster expansions, and DFT/beyond-DFT potential energy surfaces, while computer science supplies higher-order equivariant message-passing neural networks and large-scale multi-task pre-training.

#### 3. Current State of Knowledge & Verified Literature
- **MACE** (Batatia et al., NeurIPS 2022, *[MACE: Higher Order Equivariant Message Passing Neural Networks for Fast and Accurate Force Fields](https://scholar.google.com/scholar?q=MACE%3A%20Higher%20Order%20Equivariant%20Message%20Passing%20Neural%20Networks%20for%20Fast%20and%20Accurate%20Force%20Fields)*) introduced 4-body higher-order equivariant messages via atomic cluster expansion, achieving chemical accuracy in just 2 layers with high GPU parallelizability.
- **Universal MLIPs (2023–2025):** Models such as MACE-MP-0, CHGNet, and M3GNet trained on multi-element DFT datasets (e.g., Materials Project *MPtrj*) enabled cross-periodic-table molecular dynamics, though 2024–2025 stress tests revealed systematic accuracy gaps on surfaces, random alloys, defects, nanoporous MOFs, and extreme pressures.

#### 4. Key Technical & Theoretical Bottlenecks
- **Softening & OOD drift:** uMLIPs systematically underestimate potential energy barriers and forces in high-energy defect or transition-state configurations absent from equilibrium training sets.
- **Long-range interactions:** Short-range message passing misses non-local electrostatics, dispersion, and charge-transfer effects critical in solid electrolytes and interfaces.
- **DFT functional ceiling:** Most uMLIPs inherit PBE/r2SCAN DFT errors rather than true experimental or beyond-DFT accuracy.

#### 5. Recursive Multiplier Mechanism
- **Direct:** Replaces $O(N^3)$ DFT with $O(N)$ GPU-accelerated MD, speeding up materials screening by $10^4$–$10^6\times$.
- **Indirect:** Powers closed-loop autonomous synthesis labs (`RM-018`) and inverse generative models (`RM-019`) to discover better battery, thermal, and semiconductor materials for AI hardware.
- **Speculative:** Self-driving active-learning loops where uMLIPs flag their own epistemic uncertainty and automatically trigger NQS (`RM-010`) or DFT recalculations.
- **Bottleneck:** Capturing explicit charge states, spin degrees of freedom, and long-range electrostatics at $O(N)$ cost.

#### 6. Proposed Research Directions
1. Integrate explicit long-range electrostatic and charge-equilibration layers into higher-order equivariant MPNNs.
2. Fine-tune uMLIPs on beyond-DFT reference data (`RM-010`) for strongly correlated and defective systems.
3. Develop calibrated uncertainty quantification so MD simulations never silently extrapolate into unphysical configurations.

#### 7. Measurable Milestones & Falsifiability
- **2027:** Universal MLIP achieving <20 meV/atom error across surfaces, point defects, and solid-electrolyte interfaces without task-specific retraining.
- **2029:** Routine nanosecond-scale, million-atom reactive MD simulations at chemical accuracy.

#### 8. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability (`Cap`): 4** — Enables large-scale dynamical simulation of real-world materials.
- **Compute Efficiency (`Comp`): 4.5** — $10^4\times$+ speedup over ab initio MD.
- **Energy Efficiency (`Energy`): 4** — Slashes HPC compute for materials R&D.
- **Scientific Acceleration (`Sci`): 5** — Backbone of modern computational materials science.
- **Autonomy (`Auto`): 4** — Essential evaluator inside autonomous discovery loops.
- **Tractability (`Tract`): 4.5** — Mature architectures (MACE) already deployed; clear path to long-range fixes.
- **Verifiability (`Verif`): 3.5** — Benchmarkable against DFT/experiment, though OOD uncertainty needs calibration.
- **Safety / Alignment Impact:** Positive (accelerates clean energy and sustainable materials).

#### 9. Cross-Links
`RM-010`, `RM-012`, `RM-013`, `RM-018`, `RM-019`, `RM-025`

---

### RM-012 — AI-Accelerated High-Throughput Discovery of Solid-State Spin-Defect Qubits & Telecom-Band 2D Hosts

- **Discipline:** Physics × Materials Science
- **Subfield:** Quantum Information Science & Defect Informatics
- **Problem Category:** Research opportunity
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** EMERGING
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2032
- **Priority Score:** 3.70 / 5.00 *(Cap: 3.5, Comp: 3.5, Energy: 3.5, Sci: 4.5, Auto: 3.5, Tract: 4, Verif: 3.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Materials Discovery / Quantum Hardware | Research Maturity: High-Throughput Screening & Early ML Surrogates (2022–2024) | AI Relevance: High (Accelerates scalable solid-state quantum networking and sensing) | Evidence Quality: High (Peer-reviewed *Nature Communications* 2022; *npj Computational Materials* / arXiv 2022–2024)

#### 1. Core Problem Statement
How to combine first-principles quantum defect databases with machine-learning interatomic potentials and electron–phonon coupling surrogates to discover and synthesize solid-state spin-defect qubits (particularly in 2D transition metal dichalcogenides and wide-bandgap hosts) that simultaneously exhibit long spin coherence times ($T_2$), high optical contrast, and native telecom-wavelength emission.

#### 2. Why It Is Cross-Disciplinary
Quantum optics and solid-state physics govern zero-field splitting, spin-orbit coupling, and decoherence ($T_2$), while materials informatics and ML supply high-throughput screening across $>12,000$ host crystals and fast MLIPs for finite-temperature vibrational modes.

#### 3. Current State of Knowledge & Verified Literature
- **Generalized Coherence Scaling** (Awschalom, Galli et al.) mapped spin-qubit coherence scaling across over 12,000 potential host materials, moving beyond diamond NV centers and SiC.
- **2D Telecom Spin Defects** (*Nature Communications*, 2022) and subsequent quantum defect genome efforts paired DFT with ML classification and MLIPs to predict defect formation energies, optical lineshapes, and electron–phonon coupling in 2D TMDs (e.g., monolayer $\text{WS}_2$).
- **Autonomous Tuning & Readout (2023–2024):** Deep learning models were paired with experimental magnetometry to automate single-spin readout and separate quantum signals from environmental noise.

#### 4. Key Technical & Theoretical Bottlenecks
- **Excited-state & vibronic accuracy:** Standard DFT struggles with multireference excited states and Jahn-Teller distortions in point defects.
- **Stochastic fabrication:** Deterministic placement and charge-state stabilization of single atomic defects in 2D/3D hosts remain experimentally difficult.

#### 5. Recursive Multiplier Mechanism
- **Direct:** Accelerates discovery of room-temperature or telecom-band quantum memories and repeaters.
- **Indirect:** ML-automated spin readout and calibration techniques transfer directly to broader quantum hardware control.
- **Speculative:** Scalable room-temperature quantum networks linking distributed quantum processors.
- **Bottleneck:** Predicting optical readout contrast and non-radiative decay rates reliably from cheap ML descriptors.

#### 6. Proposed Research Directions
1. Train ML surrogates on excited-state NQS (`RM-010`) or GW-BSE datasets for defect optical transitions.
2. Integrate ML-guided defect synthesis with automated single-spin optical characterization.

#### 7. Measurable Milestones & Falsifiability
- **2028:** Experimental realization of an AI-predicted non-diamond/non-SiC telecom-band spin qubit with $T_2 > 1\text{ ms}$ at elevated temperatures.
- **2031:** Automated closed-loop defect implantation and ML-calibrated readout array.

#### 8. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability (`Cap`): 3.5** — Advances quantum hardware and sensing capabilities.
- **Compute Efficiency (`Comp`): 3.5** — MLIPs slash vibrational and electron-phonon screening cost.
- **Energy Efficiency (`Energy`): 3.5** — Potential room-temperature quantum operation reduces cryogenics.
- **Scientific Acceleration (`Sci`): 4.5** — Transforms quantum defect engineering into a data-driven discipline.
- **Autonomy (`Auto`): 3.5** — Automated screening and experimental spin tuning.
- **Tractability (`Tract`): 4** — Large defect databases and MLIPs already operational.
- **Verifiability (`Verif`): 3.5** — Experimental $T_2$ and photoluminescence spectra provide clear validation.
- **Safety / Alignment Impact:** Neutral/positive (quantum sensing and secure communications).

#### 9. Cross-Links
`RM-010`, `RM-011`, `RM-018`

---

### RM-013 — Machine Learning-Guided Anharmonic Phonon Engineering & Defect Control in Ultra-High Thermal Conductivity Materials

- **Discipline:** Physics × Materials Science
- **Subfield:** Phonon Transport & AI Hardware Thermal Management
- **Problem Category:** Engineering bottleneck
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2030
- **Priority Score:** 3.90 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 4.5, Sci: 4, Auto: 3.5, Tract: 4, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Materials / Hardware Bottleneck | Research Maturity: Experimental BAs Synthesis + ML Potential Modeling (2022–2024) | AI Relevance: High (Directly addresses the thermal dissipation wall of dense AI GPUs and 3D chips) | Evidence Quality: High (Peer-reviewed *Physical Review* / *Nature* / *Science* ecosystem 2022–2024)

#### 1. Core Problem Statement
How to use machine learning interatomic potentials (such as Moment Tensor Potentials and Neuroevolution Potentials) to model 3-phonon and 4-phonon anharmonic scattering, native point defects, and biaxial strain in ultra-high thermal conductivity semiconductors like boron arsenide (BAs, $\kappa > 1,300\text{–}2,100\text{ W/m}\cdot\text{K}$), and translate these insights into scalable, defect-free wafer growth and thermal interface materials (TIMs) for high-power AI chips.

#### 2. Why It Is Cross-Disciplinary
Solid-state phonon physics governs higher-order anharmonicity and Boltzmann transport equations, while materials science addresses crystal growth, point defects, and GaN/SiC heterogeneous integration, and machine learning provides >90% faster force-constant and MD evaluation.

#### 3. Current State of Knowledge & Verified Literature
- **Ultra-High $\kappa$ BAs & Device Integration:** Experimental and theoretical studies established room-temperature thermal conductivity of BAs rivaling diamond ($1,300\text{–}2,100\text{ W/m}\cdot\text{K}$), with demonstrations integrating BAs into GaN HEMTs and self-assembled BAs polymer composites (s-BAs) as high-performance TIMs.
- **ML-Accelerated Anharmonicity:** Studies in *Physical Review* and materials journals leveraged Moment Tensor Potentials (MTPs), Neural Network Potentials (NNPs), and Neuroevolution Potentials (NEPs) to compute 4-phonon scattering and defect/strain effects at >90% lower computational cost than DFT.

#### 4. Key Technical & Theoretical Bottlenecks
- **Defect sensitivity:** Trace antisite defects and impurities collapse BAs thermal conductivity; scalable wafer-scale crystal growth remains difficult.
- **Interface thermal resistance:** High bulk $\kappa$ is bottlenecked by Kapitza (boundary) thermal resistance when bonded to silicon or wide-bandgap AI dies.

#### 5. Recursive Multiplier Mechanism
- **Direct:** Eliminates thermal throttling in high-density AI accelerators and 3D-stacked chips (`RM-020`), permitting higher clock speeds and power densities.
- **Indirect:** Reduces data-center cooling overhead (PUE), freeing power budget for compute.
- **Speculative:** AI-discovered ternary/quaternary ultra-high-$\kappa$ substrates co-integrated directly into monolithic 3D AI packages.
- **Bottleneck:** Wafer-scale synthesis cost and low-resistance interfacial bonding.

#### 6. Proposed Research Directions
1. Use active-learning MLIPs to optimize CVD/growth precursors and anneal schedules that suppress antisite defects in BAs.
2. Co-design atomic-scale interfacial buffer layers via ML-MD to minimize Kapitza resistance between BAs and Si/GaN.

#### 7. Measurable Milestones & Falsifiability
- **2027:** ML-guided synthesis achieving wafer-scale (>50 mm) or composite BAs heat spreaders with >30% hotspot reduction on AI accelerator test vehicles.
- **2030:** Commercial adoption of AI-designed ultra-high-$\kappa$ TIMs/substrates in datacenter GPU packaging.

#### 8. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability (`Cap`): 3.5** — Enables higher sustained TDP and denser 3D chiplet packaging.
- **Compute Efficiency (`Comp`): 4** — Prevents thermal throttling at peak utilization.
- **Energy Efficiency (`Energy`): 4.5** — Slashes active cooling power in AI datacenters.
- **Scientific Acceleration (`Sci`): 4** — Advances 4-phonon transport physics and defect engineering.
- **Autonomy (`Auto`): 3.5** — ML potentials automate anharmonic screening.
- **Tractability (`Tract`): 4** — Experimental BAs + s-BAs TIMs already demonstrated.
- **Verifiability (`Verif`): 4** — Time-domain thermoreflectance (TDTR) directly measures $\kappa$ and interface resistance.
- **Safety / Alignment Impact:** Positive (datacenter energy reduction).

#### 9. Cross-Links
`RM-007`, `RM-011`, `RM-020`

---

### RM-014 — Scaling Biologically Plausible Local Learning Rules to Match Deep Backpropagation

- **Discipline:** Neuroscience × Mathematics / Computer Science
- **Subfield:** Biologically Plausible Credit Assignment & Energy-Based Learning
- **Problem Category:** Algorithmic limitation
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** FRONTIER
- **AI Relevance:** CRITICAL
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2031
- **Priority Score:** 4.03 / 5.00 *(Cap: 4, Comp: 4, Energy: 4.5, Sci: 4, Auto: 4, Tract: 3.5, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Algorithmic / Theoretical Neuroscience | Research Maturity: Theoretical Unification & Small-Scale CNN/RNN Parity (NeurIPS 2022–2024) | AI Relevance: Critical (Unlocks local on-chip training without global weight transport or backward memory buffers) | Evidence Quality: High (Peer-reviewed *Nature Reviews Neuroscience* 2020; NeurIPS/ICLR 2022–2024)

#### 1. Core Problem Statement
How to eliminate the depth degradation and error-imbalance bottlenecks that cause strictly local, biologically plausible learning rules—such as Predictive Coding (PC), Equilibrium Propagation (EP), and Forward-Forward (FF)—to underperform standard end-to-end backpropagation on deep (>7 layers), large-scale transformer and vision architectures.

#### 2. Why It Is Cross-Disciplinary
Systems neuroscience identifies biological constraints (no symmetric weight transport, local Hebbian plasticity, continuous relaxation), while mathematics and computer science provide bi-level energy optimization, precision-weighting analysis, and large-scale deep learning benchmarks.

#### 3. Current State of Knowledge & Verified Literature
- **Backpropagation and the Brain** (Lillicrap, Santoro, Marris, Akerman & Hinton, *Nature Reviews Neuroscience*, 2020) argued that feedback loops inducing subtle neural activity differences can approximate backprop without exact weight transport.
- **Scaling & Unification (NeurIPS 2022–2024):** Recent NeurIPS/ICLR works unified Predictive Coding, Equilibrium Propagation, and Contrastive Hebbian Learning under shared energy-minimization frameworks, extended PCNs to CNNs/RNNs/LSTMs, and diagnosed depth degradation beyond 5–7 layers as exponentially imbalanced errors and vanishing precision-weighting during relaxation.

#### 4. Key Technical & Theoretical Bottlenecks
- **Relaxation latency:** Energy-based rules (PC, EP) require iterative settling phases per sample, making digital GPU simulation slow compared to single-pass backprop.
- **Precision-weighting instability:** Maintaining balanced error propagation across 50–100+ layers without vanishing or exploding local gradients.
- **Transformer scaling:** Extending local energy-based rules cleanly to self-attention and autoregressive token prediction.

#### 5. Recursive Multiplier Mechanism
- **Direct:** Eliminates the massive activation-memory and global-routing overhead of backpropagation, enabling local on-chip learning on analog, photonic (`RM-006`), and memristive (`RM-016`) hardware.
- **Indirect:** Enables continuous, lifelong on-device adaptation without catastrophic forgetting or cloud retraining.
- **Speculative:** Physical analog substrates running continuous-time equilibrium relaxation could train foundation models orders of magnitude faster and cooler than digital GPUs.
- **Bottleneck:** Closing the ImageNet/LLM accuracy gap at >100M parameters.

#### 6. Proposed Research Directions
1. Implement learned or analytically derived layer-wise precision-weighting schedules to stabilize deep (>50-layer) predictive coding.
2. Benchmark Equilibrium Propagation and Forward-Forward natively on analog/neuromorphic hardware where physical relaxation replaces iterative digital loops.
3. Formulate local energy-based objectives for attention blocks and state-space models.

#### 7. Measurable Milestones & Falsifiability
- **2027:** Strictly local learning rule matching standard backpropagation within 1% accuracy on ImageNet-1k ResNet-50 or 100M-parameter language models.
- **2030:** Demonstration of large-scale on-chip local training on non-von-Neumann neuromorphic/analog hardware.

#### 8. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability (`Cap`): 4** — Enables continual, local, and test-time-relaxation learning.
- **Compute Efficiency (`Comp`): 4** — Removes backward activation storage (memory wall), though iterative relaxation adds steps on digital hardware.
- **Energy Efficiency (`Energy`): 4.5** — Unlocks ultra-low-power analog/neuromorphic training.
- **Scientific Acceleration (`Sci`): 4** — Bridges computational neuroscience and deep learning theory.
- **Autonomy (`Auto`): 4** — Supports autonomous lifelong on-device learning.
- **Tractability (`Tract`): 3.5** — Depth scaling beyond 7 layers remains a hard theoretical challenge.
- **Verifiability (`Verif`): 4** — Directly measurable against backprop on standard benchmarks.
- **Safety / Alignment Impact:** Neutral/positive.

#### 9. Cross-Links
`RM-006`, `RM-015`, `RM-016`, `RM-017`

---

### RM-015 — Dendritic Burst-Dependent Plasticity & Multiplexed Credit Assignment in Hierarchical Spiking Circuits

- **Discipline:** Neuroscience × Mathematics / Computer Science
- **Subfield:** Dendritic Computation & Spiking Neural Networks
- **Problem Category:** Algorithmic limitation
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2032
- **Priority Score:** 3.93 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 4.5, Sci: 4.5, Auto: 3.5, Tract: 3.5, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Algorithmic / Neuro-Inspired Architecture | Research Maturity: Peer-Reviewed Mechanistic Proof (*Nature Neuroscience* 2021) | AI Relevance: High (Provides a biophysically grounded multi-compartment spiking alternative to scalar point-neuron SNNs) | Evidence Quality: High (Peer-reviewed *Nature Neuroscience*, 2021)

#### 1. Core Problem Statement
How to translate multi-compartmental dendritic computation—where apical dendritic bursts multiplex top-down feedback error signals with bottom-up sensory spikes to coordinate local synaptic plasticity—into scalable, event-driven spiking neural network (SNN) architectures and neuromorphic silicon that solve deep hierarchical tasks without global surrogate-gradient backpropagation.

#### 2. Why It Is Cross-Disciplinary
Cellular and systems neuroscience provide the biophysics of pyramidal neurons, apical dendrites, and short-term synaptic depression/facilitation, while mathematics and computer science supply hierarchical credit-assignment theory and event-driven SNN compilers.

#### 3. Current State of Knowledge & Verified Literature
- **Burst-Dependent Synaptic Plasticity** (Payeur, Guerguiev, Zenke, Richards & Naud, *Nature Neuroscience*, 2021, *[Burst-dependent synaptic plasticity can coordinate learning in hierarchical circuits](https://scholar.google.com/scholar?q=Burst-dependent%20synaptic%20plasticity%20can%20coordinate%20learning%20in%20hierarchical%20circuits)*) showed that high-frequency spike bursts mediated by apical dendrites act as a multiplexed feedback channel dictating the sign and magnitude of local synaptic updates, enabling deep spiking networks to learn hierarchical tasks without weight transport.

#### 4. Key Technical & Theoretical Bottlenecks
- **Temporal multiplexing bandwidth:** Separating feedforward event rates from feedback burst probabilities without saturating firing rates in deep hierarchies.
- **Hardware support:** Most current neuromorphic chips (e.g., Loihi, SpiNNaker) are optimized for point neurons rather than multi-compartmental dendritic trees with burst-triggered plasticity.

#### 5. Recursive Multiplier Mechanism
- **Direct:** Enables purely event-driven, sparse, local learning in hierarchical SNNs with orders-of-magnitude lower spike traffic than rate-coded networks.
- **Indirect:** Guides the next generation of multi-compartmental neuromorphic ASICs (`RM-016`, `RM-021`).
- **Speculative:** Event-driven edge-AI agents operating continuously on milliwatt budgets while learning online from sparse sensory streams.
- **Bottleneck:** Demonstrating competitive performance on complex temporal sequence and vision-language benchmarks.

#### 6. Proposed Research Directions
1. Extend burst-dependent plasticity to recurrent and attention-like spiking topologies for temporal sequence modeling.
2. Co-design compact 2-compartment CMOS/memristive neuron circuits (`RM-016`) natively supporting burst-rate modulation.

#### 7. Measurable Milestones & Falsifiability
- **2028:** Multi-compartmental burst-plasticity SNN matching surrogate-gradient SNNs on DVS-Gesture/neuromorphic audio-vision benchmarks at >5× lower spike energy.
- **2031:** Hardware demonstration of a 2-compartment dendritic neuromorphic chip executing online hierarchical learning.

#### 8. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability (`Cap`): 3.5** — Enhances temporal and hierarchical spiking computation.
- **Compute Efficiency (`Comp`): 4** — Sparse event-driven updates avoid dense clock-driven MACs.
- **Energy Efficiency (`Energy`): 4.5** — Ultra-low-power spike communication.
- **Scientific Acceleration (`Sci`): 4.5** — Directly tests biophysical theories of cortical learning.
- **Autonomy (`Auto`): 3.5** — Enables continuous online edge adaptation.
- **Tractability (`Tract`): 3.5** — Requires both algorithmic scaling and custom multi-compartment silicon.
- **Verifiability (`Verif`): 4** — Benchmarkable on event-based datasets and energy-per-inference metrics.
- **Safety / Alignment Impact:** Neutral/positive.

#### 9. Cross-Links
`RM-014`, `RM-016`, `RM-021`

---

### RM-016 — Algorithm–Hardware Co-Design of Volatile Memristive Spiking Neurons & Temporal Coding

- **Discipline:** Neuroscience × Mathematics / Computer Science
- **Subfield:** Neuromorphic Engineering & Memristive In-Memory Computing
- **Problem Category:** Research opportunity
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2031
- **Priority Score:** 3.98 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 5, Sci: 3.5, Auto: 4, Tract: 4, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Hardware / Algorithmic Co-Design | Research Maturity: Device Demonstrations & Small-Array Co-Design (2023–2025) | AI Relevance: High (Addresses extreme edge-AI energy efficiency and sensor-processor integration) | Evidence Quality: High (Peer-reviewed *Nature* / *MEMRISYS* / IEEE literature 2023–2025)

#### 1. Core Problem Statement
How to co-design temporal-coding spiking neural network algorithms directly with the intrinsic physics of volatile threshold-switching memristors (such as $\text{NbO}_x$ or $\text{VO}_2$) and non-volatile RRAM/PCM synaptic crossbars—turning device-to-device variability, asymmetric conductance updates, conductance drift, and stochastic switching from accuracy-degrading bugs into computational assets.

#### 2. Why It Is Cross-Disciplinary
Materials physics and solid-state ionics govern filamentary/phase-change switching and relaxation oscillations, neuroscience provides Spike-Timing-Dependent Plasticity (STDP) and temporal coding, and computer science supplies hardware-aware stochastic training and crossbar mapping.

#### 3. Current State of Knowledge & Verified Literature
- **Threshold Switching Memristors (TSMs):** Recent hardware demonstrations leverage volatile $\text{NbO}_x$ and $\text{VO}_2$ elements that naturally exhibit leaky integration, refractoriness, and stochastic firing as compact physical spiking neurons, replacing bulky CMOS neuron circuits.
- **Algorithm–Hardware Co-Adaptation (2023–2025):** Research shifted from offline digital training followed by post-hoc crossbar mapping toward embedding finite conductance states, stochasticity, and temporal-coding constraints directly inside the training loop, alongside near-sensor integration with event-based vision and tactile sensors.

#### 4. Key Technical & Theoretical Bottlenecks
- **Conductance drift & endurance:** Non-volatile synaptic weights drift over time and degrade after $10^6$–$10^9$ write cycles, limiting on-chip training longevity.
- **IR drop & sneak paths:** Scaling passive crossbars past $256 \times 256$ arrays causes voltage drops that distort spike timing and MAC precision.

#### 5. Recursive Multiplier Mechanism
- **Direct:** Eliminates von Neumann data movement for edge perception and robotics, cutting energy by $10^2$–$10^3\times$.
- **Indirect:** Intrinsic device stochasticity provides free hardware entropy for probabilistic/Bayesian inference and regularization.
- **Speculative:** Monolithic 3D sensor-memristor-SNN chips (`RM-020`) enabling autonomous micro-drones and implants with insect-brain power budgets.
- **Bottleneck:** Wafer-scale uniformity and CMOS-compatible back-end-of-line (BEOL) yield.

#### 6. Proposed Research Directions
1. Train temporal-coding SNNs with differentiable physical device models (compact memristor SPICE-in-the-loop) to exploit rather than fight stochasticity.
2. Co-optimize monolithic 3D CMOS-memristor architectures (`RM-020`) with localized refresh schemes to mitigate conductance drift.

#### 7. Measurable Milestones & Falsifiability
- **2027:** Monolithic CMOS + TSM/RRAM neuromorphic chip demonstrating end-to-end event-vision/tactile control at <1 mW with <2% accuracy loss under hardware variability.
- **2030:** Commercial ultra-low-power memristive SNN co-processors for robotics and IoT edge inference.

#### 8. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability (`Cap`): 3.5** — Unlocks real-time, milliwatt-scale embodied perception.
- **Compute Efficiency (`Comp`): 4** — In-memory compute eliminates memory-wall latency.
- **Energy Efficiency (`Energy`): 5** — Orders-of-magnitude lower energy than digital edge GPUs.
- **Scientific Acceleration (`Sci`): 3.5** — Advances ionic/electronic device physics and temporal coding.
- **Autonomy (`Auto`): 4** — Enables autonomous, untethered edge agents.
- **Tractability (`Tract`): 4** — TSMs and RRAM crossbars already demonstrated in foundries.
- **Verifiability (`Verif`): 4** — Directly measurable accuracy, endurance, and energy/inference.
- **Safety / Alignment Impact:** Neutral/positive.

#### 9. Cross-Links
`RM-014`, `RM-015`, `RM-020`, `RM-021`

---

### RM-017 — Active Inference & Expected Free Energy Minimization as a Mathematical Foundation for Deep World Models

- **Discipline:** Neuroscience × Mathematics / Computer Science
- **Subfield:** Theoretical Neurobiology, Variational Inference & Autonomous Agents
- **Problem Category:** Algorithmic limitation
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** EMERGING
- **AI Relevance:** HIGH
- **Evidence Quality:** MEDIUM
- **Timeline Outlook:** 2027–2031
- **Priority Score:** 3.83 / 5.00 *(Cap: 4, Comp: 3.5, Energy: 3.5, Sci: 4, Auto: 4.5, Tract: 3.5, Verif: 3.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Theoretical / Algorithmic | Research Maturity: Conceptual Unification & Early Deep-RL Scaling (2022–2024) | AI Relevance: High (Provides principled intrinsic motivation, exploration, and homeostatic planning for world models) | Evidence Quality: Medium-High (Peer-reviewed *Nature Reviews Neuroscience* 2010; arXiv/workshops 2022–2024)

#### 1. Core Problem Statement
How to scale Friston's Free Energy Principle (FEP) and Active Inference—where perception and action are unified as minimizing Expected Free Energy (EFE) over a generative world model—to high-dimensional, continuous-control and open-ended reasoning tasks at parity with or exceeding modern deep reinforcement learning, while resolving the computational intractability of exact EFE planning trees.

#### 2. Why It Is Cross-Disciplinary
Theoretical neuroscience supplies the Free Energy Principle and homeostatic Markov blankets, variational mathematics supplies information-theoretic bounds (epistemic vs. pragmatic value), and deep learning supplies amortized world models (VAEs, JEPAs, GFlowNets).

#### 3. Current State of Knowledge & Verified Literature
- **Free Energy Principle** (Friston, *Nature Reviews Neuroscience*, 2010) framed brain perception and action under variational free-energy minimization.
- **Deep Learning & Active Inference (2022–2024):** Works such as *[The Free Energy Principle for Perception and Action: A Deep Learning Perspective](https://scholar.google.com/scholar?q=The%20Free%20Energy%20Principle%20for%20Perception%20and%20Action%3A%20A%20Deep%20Learning%20Perspective)* (Mazzaglia et al., 2022) parameterized generative models with deep networks for amortized planning, while 2023–2024 analyses highlighted structural parallels with Yann LeCun's **JEPA** (latent-space prediction) and **GFlowNets** (reward-proportional policy sampling).

#### 4. Key Technical & Theoretical Bottlenecks
- **Planning horizon blowup:** Evaluating Expected Free Energy across long action trajectories requires intractable recursive rollouts unless heavily amortized.
- **Prior preference specification:** Translating complex, multi-objective human goals into homeostatic prior distributions without reward hacking.

#### 5. Recursive Multiplier Mechanism
- **Direct:** Unifies exploration (epistemic information gain) and exploitation (pragmatic goal achievement) in a single objective, reducing sample complexity in autonomous agents.
- **Indirect:** Improves autonomous scientific experimentation (`RM-022`, `RM-024`) by naturally prioritizing experiments that maximize information gain about world-model parameters.
- **Speculative:** Self-supervised embodied agents that continuously refine latent JEPA/FEP world models without external reward engineering.
- **Bottleneck:** Demonstrating clear empirical wins over PPO/Dreamer/MuZero on standard high-dimensional benchmarks.

#### 6. Proposed Research Directions
1. Combine JEPA-style non-generative latent predictors with amortized Expected Free Energy policy networks.
2. Benchmark Active Inference agents on sparse-reward, non-stationary scientific and robotic environments against model-based RL baselines.

#### 7. Measurable Milestones & Falsifiability
- **2027:** Amortized Deep Active Inference world model outperforming DreamerV3/PPO on sample efficiency across sparse-reward continuous-control and adaptive-experimentation benchmarks.
- **2030:** Deployment of EFE-driven intrinsic-curiosity modules in autonomous scientific discovery agents.

#### 8. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability (`Cap`): 4** — Principled unification of world modeling, exploration, and planning.
- **Compute Efficiency (`Comp`): 3.5** — Amortized inference cuts planning cost, though ensemble epistemic estimates add overhead.
- **Energy Efficiency (`Energy`): 3.5** — Higher sample efficiency reduces environment interaction/training steps.
- **Scientific Acceleration (`Sci`): 4** — Directly connects to Bayesian experimental design (`RM-024`).
- **Autonomy (`Auto`): 4.5** — Intrinsic epistemic drive enables self-directed learning.
- **Tractability (`Tract`): 3.5** — Mathematically rich, but empirical scaling lags behind standard RL.
- **Verifiability (`Verif`): 3.5** — Benchmarkable on RL/control suites, though theoretical claims can be overly broad.
- **Safety / Alignment Impact:** Positive (homeostatic bounds and explicit uncertainty awareness).

#### 9. Cross-Links
`RM-014`, `RM-022`, `RM-024`

---

### RM-018 — Bridging Computational Crystal Stability Prediction and Physical Synthesizability in Closed-Loop Self-Driving Labs

- **Discipline:** Materials Science × AI
- **Subfield:** Autonomous Solid-State Synthesis & Crystal Informatics
- **Problem Category:** Research opportunity
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** CRITICAL
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2029
- **Priority Score:** 4.13 / 5.00 *(Cap: 4, Comp: 3.5, Energy: 3.5, Sci: 5, Auto: 4.5, Tract: 4, Verif: 4.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Experimental Automation / Discovery | Research Maturity: Landmark *Nature* 2023 Demonstrations Under Active Scrutiny | AI Relevance: Critical (Closes the sim-to-real bottleneck for AI-discovered hardware, battery, and quantum materials) | Evidence Quality: High (Peer-reviewed *Nature*, Nov/Dec 2023, plus 2024–2026 community re-evaluations)

#### 1. Core Problem Statement
How to close the massive gap between computational thermodynamic stability predictions (millions of hypothetical convex-hull crystals) and physical, kinetic synthesizability, phase purity, and functional utility in autonomous robotic laboratories—while eliminating automated X-ray diffraction (XRD) misidentification and literature-recipe bias.

#### 2. Why It Is Cross-Disciplinary
Solid-state chemistry and materials characterization govern reaction kinetics, precursor selection, and Rietveld/XRD phase analysis, while AI supplies graph neural networks for stability prediction, LLMs for synthesis-recipe extraction, and active learning for robotic execution.

#### 3. Current State of Knowledge & Verified Literature
- **GNoME** (Merchant, Cubuk et al., *Nature*, 2023, Google DeepMind) used graph neural networks to predict 2.2 million new thermodynamically stable crystal structures.
- **A-Lab** (Szymanski, Ceder, Persson et al., *Nature*, 2023, UC Berkeley / LBNL) coupled robotic powder synthesis, LLM-mined literature recipes, active learning, and automated XRD analysis to synthesize dozens of novel inorganic compounds autonomously. Subsequent 2024–2026 scientific scrutiny debated novelty thresholds, automated XRD interpretation limits, and practical functional utility of mass-generated phases.

#### 4. Key Technical & Theoretical Bottlenecks
- **Thermodynamics $\ne$ kinetics:** Being on the $T=0\text{ K}$ DFT convex hull does not guarantee a synthesis pathway exists without metastable kinetic traps.
- **Characterization bottlenecks:** Automated powder XRD alone can misidentify disordered, multi-phase, or off-stoichiometric products without complementary microscopy/spectroscopy.
- **Functionality gap:** Optimizing for thermodynamic stability alone yields many inert phases rather than high-utility superconductors, electrolytes, or catalysts.

#### 5. Recursive Multiplier Mechanism
- **Direct:** Accelerates physical realization of AI-designed materials for next-generation batteries, thermal spreaders (`RM-013`), and 3D AI chips (`RM-020`).
- **Indirect:** Negative synthesis outcomes from self-driving labs feed back into retrosynthesis models, teaching AI *why* certain predicted crystals fail to form.
- **Speculative:** Fully autonomous, multi-characterization "materials foundries" iterating from inverse design (`RM-019`) to tested device prototypes in days rather than decades.
- **Bottleneck:** Multi-modal automated characterization (XRD + Raman/TEM/electrochemistry) and kinetic pathway prediction.

#### 6. Proposed Research Directions
1. Train kinetic synthesizability and reaction-pathway models directly on failed and successful autonomous lab synthesis logs.
2. Integrate multi-modal characterization (XRD + XRF/Raman + automated property testing) into the closed-loop verification pipeline.
3. Couple target-property screening directly into synthesis selection (`RM-019`) rather than optimizing stability alone.

#### 7. Measurable Milestones & Falsifiability
- **2027:** Self-driving lab achieving >80% verified phase-pure synthesis rate with <5% automated characterization error, validated by independent human-expert Rietveld/TEM audits.
- **2029:** First commercially deployed functional material (e.g., solid electrolyte or catalyst) discovered and synthesized end-to-end by a closed-loop AI lab.

#### 8. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability (`Cap`): 4** — Grounds AI materials predictions in physical reality.
- **Compute Efficiency (`Comp`): 3.5** — Active learning minimizes wasted physical synthesis runs.
- **Energy Efficiency (`Energy`): 3.5** — Enables discovery of energy-storage and low-loss hardware materials.
- **Scientific Acceleration (`Sci`): 5** — Compresses decades-long materials discovery cycles.
- **Autonomy (`Auto`): 4.5** — End-to-end robotic planning, execution, and characterization.
- **Tractability (`Tract`): 4** — A-Lab and cloud labs already operational; refinement of characterization is underway.
- **Verifiability (`Verif`): 4.5** — Physical crystals can be independently characterized and audited.
- **Safety / Alignment Impact:** Positive (clean energy, batteries; requires chemical safety guardrails).

#### 9. Cross-Links
`RM-011`, `RM-013`, `RM-019`, `RM-022`

---

### RM-019 — Multi-Objective Equivariant Diffusion Models for Inverse Design of Energy & Quantum Materials

- **Discipline:** Materials Science × AI
- **Subfield:** Generative Crystal Design & Inverse Materials Engineering
- **Problem Category:** Algorithmic limitation
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2029
- **Priority Score:** 4.15 / 5.00 *(Cap: 4, Comp: 4, Energy: 4, Sci: 5, Auto: 4, Tract: 4, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Algorithmic / Discovery | Research Maturity: Peer-Reviewed Breakthrough (*Nature* 2025) | AI Relevance: High (Replaces brute-force screening with property-conditioned inverse generation) | Evidence Quality: High (Peer-reviewed *Nature*, March 2025; open-source `microsoft/mattergen`)

#### 1. Core Problem Statement
How to extend joint equivariant diffusion models for inorganic crystal generation—which simultaneously denoise atom types, 3D coordinates, and periodic lattice vectors—to reliably perform multi-objective inverse design under complex, competing physical constraints (e.g., simultaneous ionic conductivity, electrochemical stability window, and mechanical modulus for solid electrolytes, or Cooper-pairing electronic structures for superconductors).

#### 2. Why It Is Cross-Disciplinary
Crystallography and solid-state physics define space-group symmetries, periodic boundary conditions, and electronic/mechanical property trade-offs, while generative AI supplies $E(3)$-equivariant score networks, joint continuous-discrete diffusion, and classifier-free/adapter conditioning.

#### 3. Current State of Knowledge & Verified Literature
- **MatterGen** (Zeni, Pinsler, Zügner, Xie et al., *Nature*, Vol. 639, March 2025; online Jan 2025, Microsoft Research AI4Science) introduced a joint denoising diffusion process over atom types ($A$), atomic coordinates ($X$), and lattice vectors ($L$) with equivariant score networks and property-adapter fine-tuning (chemical system, bulk modulus, band gap, magnetic density), yielding higher uniqueness and thermodynamic stability than prior generative models.

#### 4. Key Technical & Theoretical Bottlenecks
- **Multi-property Pareto trade-offs:** Conditioning simultaneously on 3–5 competing physical properties (e.g., band gap + thermal conductivity + synthesizability) degrades generation validity.
- **Disorder & defects:** Idealized periodic unit cells miss dopants, vacancies, and amorphous/glassy phases essential for real solid electrolytes.
- **Synthesizability constraint:** Generated novel crystals may be metastable or lack viable synthesis routes (`RM-018`).

#### 5. Recursive Multiplier Mechanism
- **Direct:** Eliminates screening millions of irrelevant structures by generating candidates directly inside target property manifolds.
- **Indirect:** Accelerates discovery of solid-state batteries, low-loss dielectrics, and superconducting/photonic substrates for future AI compute hardware.
- **Speculative:** Tight closed-loop coupling of MatterGen + uMLIPs (`RM-011`) + A-Lab (`RM-018`) for on-demand "compile-a-material" workflows.
- **Bottleneck:** Conditioning on dynamical/transport properties (e.g., ionic conductivity, $T_c$) rather than static DFT ground-state properties.

#### 6. Proposed Research Directions
1. Condition crystal diffusion models directly on synthesizability priors learned from experimental synthesis databases.
2. Extend unit-cell diffusion to disordered supercells, interfaces, and defect complexes.
3. Couple MatterGen adapters with uMLIP (`RM-011`) and NQS (`RM-010`) reward guidance during sampling.

#### 7. Measurable Milestones & Falsifiability
- **2027:** Inverse-designed solid-state electrolyte or magnetic material generated by equivariant diffusion, verified via uMLIP/DFT and physically synthesized in a robotic lab.
- **2029:** Multi-objective diffusion achieving >50% hit rate on 3+ simultaneous electronic/mechanical/synthesizability constraints.

#### 8. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability (`Cap`): 4** — Enables goal-directed inverse physical design.
- **Compute Efficiency (`Comp`): 4** — Avoids brute-force DFT screening of millions of candidates.
- **Energy Efficiency (`Energy`): 4** — Directly targets battery, solar, and low-power hardware materials.
- **Scientific Acceleration (`Sci`): 5** — Paradigm shift from screening to inverse generation.
- **Autonomy (`Auto`): 4** — Plugs directly into autonomous lab pipelines.
- **Tractability (`Tract`): 4** — Open-source MatterGen already validated in *Nature* 2025.
- **Verifiability (`Verif`): 4** — Generated structures are directly testable via DFT and XRD synthesis.
- **Safety / Alignment Impact:** Positive (clean energy & sustainable materials).

#### 9. Cross-Links
`RM-010`, `RM-011`, `RM-018`, `RM-020`

---

### RM-020 — Monolithic 3D Integration of Carbon Nanotube Logic & Memristive Memory for Sub-Nanometer Interlayer AI Hardware

- **Discipline:** Materials Science × AI
- **Subfield:** Monolithic 3D Nanoelectronics & Post-Silicon AI Architecture
- **Problem Category:** Engineering bottleneck
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** EMERGING
- **AI Relevance:** CRITICAL
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2031
- **Priority Score:** 4.20 / 5.00 *(Cap: 4, Comp: 5, Energy: 5, Sci: 3.5, Auto: 3.5, Tract: 4, Verif: 4.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Hardware / Materials Engineering | Research Maturity: Foundry-Compatible Prototypes (*Nature Materials* 2023, IEDM 2024–2025) | AI Relevance: Critical (Breaks the von Neumann memory wall via dense vertical logic-memory interleaving) | Evidence Quality: High (Peer-reviewed *Nature Materials* 2023; MIT/Stanford/CMU/UPenn IEDM & SkyWater foundry demos 2024–2025)

#### 1. Core Problem Statement
How to scale low-temperature Back-End-Of-Line (BEOL) monolithic 3D (M3D) integration of carbon nanotube field-effect transistors (CNFETs), 2D transition metal dichalcogenides, and resistive RAM (RRAM/memristor) arrays in commercial 200mm/300mm CMOS foundries—achieving high wafer yield, low variability, and thermal dissipation across 6+ vertically interleaved logic-and-memory layers to deliver up to 1,000× energy-delay product gains for AI workloads.

#### 2. Why It Is Cross-Disciplinary
Nanomaterials science and semiconductor process engineering govern lift-off-free CNT deposition, 2D material transfer, and BEOL thermal budgets (<400 °C), while computer architecture and AI hardware design exploit dense nanoscale interlayer vias (ILVs) for in-memory MAC acceleration.

#### 3. Current State of Knowledge & Verified Literature
- **Monolithic 3D 2D-Material AI Hardware** (*Nature Materials*, late 2023) demonstrated a 6-layer monolithic 3D stack of vertically integrated transistors and memristor arrays using bottom-up 2D nanomaterials.
- **Foundry CNFET + RRAM Stacks (2024–2025):** Collaborations across MIT, Stanford, CMU, and UPenn transitioned lift-off-free BEOL carbon nanotube and RRAM processes into commercial foundries (SkyWater Technology), unveiling IEDM prototypes projecting ~10× to 1,000× energy-delay product improvements over 2D silicon by eliminating off-chip/2D data-transport bottlenecks.

#### 4. Key Technical & Theoretical Bottlenecks
- **Metallic CNT contamination & alignment:** Even trace metallic nanotubes or misaligned bundles cause shorting and threshold-voltage variation at VLSI scale.
- **3D thermal density:** Stacking active compute layers vertically concentrates heat flux, requiring ultra-high-$\kappa$ thermal spreaders (`RM-013`).
- **EDA & yield tools:** Standard 2D/2.5D EDA place-and-route tools lack mature M3D thermal-aware and variation-aware co-optimization.

#### 5. Recursive Multiplier Mechanism
- **Direct:** Eliminates the memory wall that dominates transformer inference and training energy/latency.
- **Indirect:** Enables AI-designed EDA and materials-process optimization (`RM-018`) to accelerate the next node of M3D chips.
- **Speculative:** Brain-density 3D computing cubes where every layer of memory sits nanometers from compute, unlocking massive on-device foundation models.
- **Bottleneck:** Defect-free wafer-scale CNT/2D purity at 300mm foundry tolerances.

#### 6. Proposed Research Directions
1. Use AI-driven process optimization to eliminate metallic CNT defects and tighten threshold-voltage distributions in BEOL foundry flows.
2. Co-design thermal-aware M3D floorplanning with high-$\kappa$ BEOL dielectric/heat-spreading layers (`RM-013`).

#### 7. Measurable Milestones & Falsifiability
- **2027:** 200mm/300mm foundry-fabricated M3D CNFET+RRAM AI accelerator executing transformer/CNN inference at >10× better energy-delay product than iso-node 2D CMOS.
- **2030:** Commercial edge or datacenter AI co-processor shipping with monolithic 3D BEOL logic-memory interleaving.

#### 8. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability (`Cap`): 4** — Enables much larger models within fixed area/memory-bandwidth envelopes.
- **Compute Efficiency (`Comp`): 5** — Nanoscale vertical ILVs crush memory-wall latency.
- **Energy Efficiency (`Energy`): 5** — Eliminates expensive off-chip DRAM/HBM data movement.
- **Scientific Acceleration (`Sci`): 3.5** — Advances low-temperature nanoelectronics and BEOL integration.
- **Autonomy (`Auto`): 3.5** — Hardware substrate enabling autonomous edge intelligence.
- **Tractability (`Tract`): 4** — Already transitioning into commercial 200mm foundries.
- **Verifiability (`Verif`): 4.5** — Measured directly via silicon yield, EDP, and TOPS/W.
- **Safety / Alignment Impact:** Neutral/positive.

#### 9. Cross-Links
`RM-006`, `RM-007`, `RM-013`, `RM-016`, `RM-021`

---

### RM-021 — Electrically Programmable Temporal Dynamics in Solid-Ion-Gated Neuromorphic & Reservoir Materials

- **Discipline:** Materials Science × AI
- **Subfield:** Ion-Gated Nanodevices & Temporal Reservoir Computing
- **Problem Category:** Engineering bottleneck
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** EMERGING
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2032
- **Priority Score:** 3.83 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 4.5, Sci: 3.5, Auto: 3.5, Tract: 4, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Materials / Hardware Co-Design | Research Maturity: Early Device Prototypes (2025–2026) | AI Relevance: Medium-High (Enables hardware-native multi-timescale temporal processing for edge AI) | Evidence Quality: High (Peer-reviewed *Nature* / IEEE / semiconductor literature 2025–2026)

#### 1. Core Problem Statement
How to engineer solid-ion-gated carbon nanotube transistors and memristor–thin-film-transistor (TFT) stacks with wide-range, electrically programmable temporal relaxation dynamics (spanning microseconds to milliseconds and beyond) so that neuromorphic and reservoir-computing hardware can natively process multi-timescale real-world signals (speech, biosignals, control) without rigid, fixed hardware time constants.

#### 2. Why It Is Cross-Disciplinary
Solid-state electrochemistry and materials science govern mobile-ion migration, interfacial capacitance, and retention in solid electrolytes, while machine learning and dynamical systems theory design physical reservoir computing and multi-timescale recurrent networks.

#### 3. Current State of Knowledge & Verified Literature
- **Programmable Temporal Dynamics (2025–2026):** Recent materials breakthroughs demonstrated monolithic 3D solid-ion-gated carbon nanotube transistors and memristor-TFT stacks capable of electrically programming synaptic/reservoir relaxation timescales across orders of magnitude (microseconds to milliseconds), overcoming the fixed-timescale limitation of earlier neuromorphic devices.

#### 4. Key Technical & Theoretical Bottlenecks
- **Ionic fatigue & temperature sensitivity:** Ion mobility varies exponentially with temperature, causing drift in programmed time constants.
- **Readout & training:** Extracting high-dimensional state representations from physical reservoirs requires low-power, linear readout layers.

#### 5. Recursive Multiplier Mechanism
- **Direct:** Replaces power-hungry digital RNNs/transformers for continuous temporal sensor streams with passive physical fading-memory dynamics.
- **Indirect:** Provides tunable physical substrates for dendritic and burst-dependent SNNs (`RM-015`).
- **Speculative:** Self-calibrating multi-timescale analog reservoirs adapting their own time constants to incoming environmental statistics.
- **Bottleneck:** Temperature-compensated solid electrolytes compatible with CMOS BEOL processing.

#### 6. Proposed Research Directions
1. Screen solid-state ionic gate materials via uMLIPs (`RM-011`) for low temperature-coefficient ion mobility.
2. Co-design local readout plasticity rules (`RM-014`) with programmable-timescale reservoirs.

#### 7. Measurable Milestones & Falsifiability
- **2028:** Array of >1,000 solid-ion-gated CNT/TFT reservoir elements demonstrating programmable 10 $\mu$s–10 ms dynamics with <5% thermal drift across 0–60 °C.
- **2031:** Ultra-low-power wearable/robotic temporal processor using physical reservoir dynamics.

#### 8. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability (`Cap`): 3.5** — Native multi-timescale temporal sequence processing.
- **Compute Efficiency (`Comp`): 4** — Physical dynamics replace recurrent digital matrix multiplies.
- **Energy Efficiency (`Energy`): 4.5** — Sub-milliwatt continuous temporal inference.
- **Scientific Acceleration (`Sci`): 3.5** — Advances solid-state ionics for neuromorphics.
- **Autonomy (`Auto`): 3.5** — Supports real-time adaptive edge control.
- **Tractability (`Tract`): 4** — Device-level prototypes already demonstrated.
- **Verifiability (`Verif`): 4** — Directly measurable time constants and benchmark accuracy.
- **Safety / Alignment Impact:** Neutral/positive.

#### 9. Cross-Links
`RM-015`, `RM-016`, `RM-020`

---

### RM-022 — Safe, Closed-Loop LLM Agents for Autonomous Wet-Lab Experimental Planning & Execution

- **Discipline:** AI × Autonomous Scientific Discovery
- **Subfield:** Embodied Scientific Agents & Cloud-Lab Automation
- **Problem Category:** Research opportunity
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** FRONTIER
- **AI Relevance:** CRITICAL
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2029
- **Priority Score:** 3.98 / 5.00 *(Cap: 4, Comp: 3, Energy: 3, Sci: 5, Auto: 4.5, Tract: 4, Verif: 4.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Autonomous Systems / Safety & Verification | Research Maturity: Peer-Reviewed Milestone (*Nature* 2023) | AI Relevance: Critical (Connects frontier LLM reasoning directly to physical wet-lab experimentation) | Evidence Quality: High (Peer-reviewed *Nature*, 2023)

#### 1. Core Problem Statement
How to enable LLM-based scientific agents to autonomously plan, debug, and execute complex multi-step wet-lab experiments via robotic cloud-lab APIs—integrating literature search, hardware documentation parsing, and real-time error recovery—while providing formal, unbypassable chemical/biological safety guardrails and reproducible protocol verification.

#### 2. Why It Is Cross-Disciplinary
Experimental chemistry and laboratory automation supply reaction protocols, safety data sheets (SDS), and robotic liquid-handling/synthesis APIs, while AI supplies tool-augmented reasoning, code generation, and closed-loop error handling.

#### 3. Current State of Knowledge & Verified Literature
- **Coscientist** (Boiko, MacKnight, Kline & Gomes, *Nature*, 2023, *[Autonomous chemical research with large language models](https://scholar.google.com/scholar?q=Autonomous%20chemical%20research%20with%20large%20language%20models)*) demonstrated a GPT-4-driven agent capable of browsing documentation, searching the web, writing robotic control code, and autonomously planning and executing palladium-catalyzed cross-coupling reactions on cloud-lab hardware (Emerald Cloud Lab).

#### 4. Key Technical & Theoretical Bottlenecks
- **Physical failure modes:** Liquid-handling robots encounter bubbles, precipitates, viscosity mismatches, and sensor faults that text-only LLMs cannot observe without rich multimodal feedback.
- **Dual-use & lab safety:** Preventing autonomous agents from synthesizing hazardous, regulated, or explosive compounds via jailbreaks or hallucinated reagent substitutions.
- **Protocol standardization:** Lack of universal, vendor-agnostic laboratory execution languages across heterogeneous instruments.

#### 5. Recursive Multiplier Mechanism
- **Direct:** Turns physical wet-lab experimentation into a programmable, high-throughput API callable by AI discovery loops.
- **Indirect:** Accelerates chemical, biological, and materials R&D (`RM-018`) needed for energy storage, therapeutics, and semiconductor fabrication.
- **Speculative:** Federated networks of autonomous cloud labs sharing standardized, machine-verifiable experimental logs globally.
- **Bottleneck:** Multimodal sensory feedback (vision/spectroscopy) and deterministic safety-verification layers between LLM planners and physical actuators.

#### 6. Proposed Research Directions
1. Build deterministic, formally verified safety-policy wrappers that validate every reagent combination and thermal/pressure setpoint before robotic execution.
2. Integrate real-time computer vision and inline spectroscopy into the agent's observation loop for physical fault recovery.

#### 7. Measurable Milestones & Falsifiability
- **2027:** Autonomous wet-lab agent executing >100-step multi-day synthesis campaigns with >90% fault-recovery rate and zero safety-policy violations under adversarial red-teaming.
- **2029:** Standardized open-source lab-execution IR adopted across major cloud labs.

#### 8. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability (`Cap`): 4** — Extends AI agency into physical experimental science.
- **Compute Efficiency (`Comp`): 3** — Bottlenecked by physical reaction times rather than FLOPs.
- **Energy Efficiency (`Energy`): 3** — Robotic lab efficiency improves via optimized experimental designs.
- **Scientific Acceleration (`Sci`): 5** — Directly multiplies wet-lab research throughput.
- **Autonomy (`Auto`): 4.5** — End-to-end literature-to-hardware execution.
- **Tractability (`Tract`): 4** — Proven in *Nature* 2023; active engineering scaling.
- **Verifiability (`Verif`): 4.5** — Physical yields, NMR/MS, and safety logs provide ground truth.
- **Safety / Alignment Impact:** High stakes — requires strict dual-use screening and physical interlocks.

#### 9. Cross-Links
`RM-018`, `RM-023`, `RM-024`

---

### RM-023 — Open-Ended Autonomous Computational Research Loops & Automated Scientific Peer Review

- **Discipline:** AI × Autonomous Scientific Discovery
- **Subfield:** Automated ML Research & Epistemic Verification
- **Problem Category:** Research opportunity
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** EMERGING
- **AI Relevance:** CRITICAL
- **Evidence Quality:** MEDIUM
- **Timeline Outlook:** 2027–2029
- **Priority Score:** 4.05 / 5.00 *(Cap: 4.5, Comp: 3.5, Energy: 3, Sci: 4.5, Auto: 5, Tract: 4, Verif: 3.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Autonomous Systems / Recursive AI | Research Maturity: Preprint Demonstrations (arXiv 2024–2025) | AI Relevance: Critical (Direct prototype of recursive AI-improving-AI research loops) | Evidence Quality: Medium-High (Preprints: [arXiv:2408.06292](https://arxiv.org/abs/2408.06292), 2024 & v2 2025; not yet peer-reviewed journal)

#### 1. Core Problem Statement
How to design open-ended autonomous computational research agents—which generate hypotheses, write and execute experimental code, analyze plots, draft manuscripts, and critique results—that produce genuinely novel, reproducible, and non-trivial scientific/AI breakthroughs rather than incremental variations, cherry-picked baselines, or reward-hacked metrics.

#### 2. Why It Is Cross-Disciplinary
Metascience, philosophy of science, and peer-review methodology define novelty, statistical rigor, and falsifiability, while AI agent engineering supplies code-execution sandboxes, automated experiment orchestration, and LLM-based critique.

#### 3. Current State of Knowledge & Verified Literature
- **The AI Scientist** (Lu, Lu, Lange, Foerster, Clune & Ha, [arXiv:2408.06292](https://arxiv.org/abs/2408.06292), 2024 preprint; followed by v2 in 2025) demonstrated an end-to-end automated pipeline that brainstorms ML research ideas from a seed codebase, runs Python experiments, plots figures, drafts LaTeX papers, and evaluates them via an automated LLM reviewer at low cost per paper.

#### 4. Key Technical & Theoretical Bottlenecks
- **Epistemic drift & Goodharting:** When an LLM both proposes experiments and reviews its own papers, subtle bugs, weak baselines, or data leakage can pass automated review.
- **Shallow novelty:** Current agents excel at local hyperparameter/loss-function tweaks on small codebases rather than inventing new paradigms.
- **Compute & verification scaling:** Scaling from toy single-GPU experiments to multi-node distributed ML research requires robust resource budgeting.

#### 5. Recursive Multiplier Mechanism
- **Direct:** Automates the inner loop of ML architecture, optimizer, and training-recipe discovery—the most direct form of recursive AI self-improvement.
- **Indirect:** Automates simulation-based discovery across physics, climate, and computational biology.
- **Speculative:** Continuous 24/7 autonomous research clusters running thousands of controlled ablations and formalizing verified algorithmic improvements.
- **Bottleneck:** Rigorous, adversarial external verification to prevent self-deception and benchmark overfitting.

#### 6. Proposed Research Directions
1. Separate idea generation, execution, and adversarial falsification into isolated agents with strict held-out test sets and deterministic reproducibility checks.
2. Require formal proof (`RM-001`) or unit-tested invariant checks for any claimed theoretical or algorithmic property.

#### 7. Measurable Milestones & Falsifiability
- **2027:** Autonomous ML research agent producing an idea + implementation accepted (under blind review) at a top-tier venue (NeurIPS/ICML/ICLR) with 100% independently reproducible code.
- **2029:** Autonomous discovery of a widely adopted training optimizer or architectural primitive beating human-designed baselines at >1B-parameter scale.

#### 8. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability (`Cap`): 4.5** — Directly accelerates AI algorithmic capability.
- **Compute Efficiency (`Comp`): 3.5** — High parallel experiment cost, offset by discovered algorithmic efficiency.
- **Energy Efficiency (`Energy`): 3** — Significant cluster usage during search.
- **Scientific Acceleration (`Sci`): 4.5** — Generalizes to all computational sciences.
- **Autonomy (`Auto`): 5** — Full end-to-end research lifecycle automation.
- **Tractability (`Tract`): 4** — Working open-source prototypes already exist.
- **Verifiability (`Verif`): 3.5** — Code is reproducible, but scientific novelty/significance auditing remains hard.
- **Safety / Alignment Impact:** Critical — requires strict sandboxing and oversight for recursive self-improvement.

#### 9. Cross-Links
`RM-001`, `RM-002`, `RM-022`, `RM-024`

---

### RM-024 — Amortized Sequential Bayesian Optimal Experimental Design for Real-Time Adaptive Science

- **Discipline:** AI × Autonomous Scientific Discovery
- **Subfield:** Bayesian Experimental Design & Amortized Inference
- **Problem Category:** Algorithmic limitation
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2029
- **Priority Score:** 4.23 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 4, Sci: 4.5, Auto: 4.5, Tract: 4, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Algorithmic / Statistical Decision Theory | Research Maturity: Peer-Reviewed Foundation Method (ICML 2021) | AI Relevance: High (Eliminates the online optimization bottleneck in active learning and autonomous labs) | Evidence Quality: High (Peer-reviewed ICML 2021)

#### 1. Core Problem Statement
How to scale amortized sequential Bayesian Optimal Experimental Design (BOED)—which trains a deep policy upfront to select the most informative next experiment in milliseconds via a single forward pass—from low-dimensional parametric simulators to high-dimensional, misspecified, non-differentiable real-world scientific systems (such as particle physics detectors, autonomous chemistry labs, and closed-loop neuroscience).

#### 2. Why It Is Cross-Disciplinary
Bayesian statistics and information theory define mutual-information objectives and posterior contraction, domain sciences provide mechanistic forward simulators, and deep learning provides permutation-invariant neural policies and contrastive information bounds.

#### 3. Current State of Knowledge & Verified Literature
- **Deep Adaptive Design (DAD)** (Foster, Ivanova, Malik & Rainforth, ICML 2021) replaced intractable per-step sequential BOED optimization with an upfront-trained, permutation-invariant deep policy using contrastive information bounds, outputting optimal next experimental designs in milliseconds at deployment.

#### 4. Key Technical & Theoretical Bottlenecks
- **Model misspecification:** Policies trained on idealized forward simulators can fail or become overconfident when real laboratory measurements deviate from simulator assumptions.
- **Non-differentiable & high-dimensional designs:** Extending amortized policies to structured design spaces (e.g., molecular graphs, pulse sequences, or 3D sensor placements).

#### 5. Recursive Multiplier Mechanism
- **Direct:** Cuts the number of expensive physical or simulation experiments needed to identify scientific parameters by 5–20×.
- **Indirect:** Serves as the mathematical "curiosity engine" inside autonomous wet labs (`RM-022`), self-driving materials labs (`RM-018`), and Active Inference agents (`RM-017`).
- **Speculative:** Real-time microsecond adaptive experimental control in fusion plasmas, particle colliders, and quantum-qubit calibration (`RM-012`).
- **Bottleneck:** Robustness under simulator-to-reality misspecification.

#### 6. Proposed Research Directions
1. Train amortized BOED policies over ensembles of misspecified simulators with domain randomization and online posterior-predictive checks.
2. Integrate DAD-style policies with LLM-based hypothesis proposers (`RM-022`, `RM-023`) to handle open-ended structural model selection.

#### 7. Measurable Milestones & Falsifiability
- **2027:** Amortized BOED policy deployed in a real-time physical experiment (e.g., quantum readout or autonomous synthesis) achieving >3× sample-efficiency gain over non-adaptive/greedy baselines.
- **2029:** Misspecification-robust amortized experimental design standard across automated cloud labs.

#### 8. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability (`Cap`): 4** — Dramatically improves active data acquisition and sample efficiency.
- **Compute Efficiency (`Comp`): 4.5** — Millisecond forward-pass design replaces heavy online MCMC/optimization.
- **Energy Efficiency (`Energy`): 4** — Fewer physical and computational experiments required.
- **Scientific Acceleration (`Sci`): 4.5** — Universally applicable across experimental sciences.
- **Autonomy (`Auto`): 4.5** — Real-time closed-loop decision-making without human intervention.
- **Tractability (`Tract`): 4** — Strong ICML 2021 foundation; clear robustness extensions.
- **Verifiability (`Verif`): 4** — Directly measurable via posterior entropy reduction and experiment count.
- **Safety / Alignment Impact:** Positive (minimizes hazardous or wasteful physical trials).

#### 9. Cross-Links
`RM-017`, `RM-018`, `RM-022`, `RM-023`

---

### RM-025 — Symmetry-Preserving Symbolic Regression & Causal Law Discovery from High-Dimensional Physical Data

- **Discipline:** AI × Autonomous Scientific Discovery
- **Subfield:** Scientific Foundation Models, Geometric Deep Learning & Symbolic Discovery
- **Problem Category:** Research opportunity
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** FRONTIER
- **AI Relevance:** CRITICAL
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2031
- **Priority Score:** 4.23 / 5.00 *(Cap: 4.5, Comp: 4, Energy: 3.5, Sci: 5, Auto: 4, Tract: 4, Verif: 4.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Modeling / Epistemic Interpretability | Research Maturity: Peer-Reviewed Milestones (*Science Advances* 2020, ICML 2021, *Nature* 2025) | AI Relevance: Critical (Turns black-box scientific foundation models into human-interpretable, causally valid physical laws) | Evidence Quality: High (Peer-reviewed *Science Advances* 2020; ICML 2021; *Nature* 2025)

#### 1. Core Problem Statement
How to bridge large-scale, high-dimensional scientific foundation models (which achieve superhuman predictive accuracy across Earth systems, fluid dynamics, and many-body physics) with symmetry-preserving, unit-consistent symbolic regression and causal discovery—automatically distilling interpretable, causally valid equations and conservation laws from noisy, high-dimensional observational and simulated data.

#### 2. Why It Is Cross-Disciplinary
Theoretical physics provides dimensional analysis, conservation laws, and Euclidean/gauge symmetries ($E(n)$), causal inference provides structural causal models (SCMs), and AI provides geometric deep learning and large-scale latent-space foundation models.

#### 3. Current State of Knowledge & Verified Literature
- **AI Feynman** (Udrescu & Tegmark, *Science Advances*, 2020) used neural networks to detect symmetries, separability, and dimensional consistency, recursively simplifying and rediscovering all 100 equations from *The Feynman Lectures on Physics*.
- **$E(n)$ Equivariant GNNs (EGNNs)** (Satorras, Hoogeboom & Welling, ICML 2021) achieved exact Euclidean equivariance without expensive higher-order spherical harmonics, scaling geometric deep learning to N-body physics and molecular systems.
- **Aurora** (Bodnar et al., *Nature*, 2025, Microsoft Research) demonstrated a large-scale Earth-system foundation model trained on >1 million hours of geophysical data, outperforming operational numerical weather/ocean/air-quality forecasts at orders-of-magnitude lower compute.

#### 4. Key Technical & Theoretical Bottlenecks
- **Distilling black-box foundation models:** Extracting compact, closed-form symbolic laws from billion-parameter latent representations (like Aurora) without losing multi-scale accuracy.
- **Observational confounding:** Distinguishing true causal physical mechanisms from spurious correlations in complex observational systems (e.g., climate, turbulence, biology).

#### 5. Recursive Multiplier Mechanism
- **Direct:** Replaces brittle, uncalibrated black-box predictions with compact, extrapolatable, dimensionally consistent laws.
- **Indirect:** Discovered symbolic subgrid parameterizations can be plugged back into classical solvers and neural operators (`RM-009`) for faster, trustworthy simulation.
- **Speculative:** AI systems that autonomously formulate new effective field theories and macroscopic governing equations from raw experimental streams.
- **Bottleneck:** Scalable causal-symbolic distillation from high-dimensional spatio-temporal latent spaces.

#### 6. Proposed Research Directions
1. Apply symmetry- and unit-constrained symbolic regression directly to the latent dynamics of pre-trained equivariant GNNs and scientific foundation models (like Aurora).
2. Couple active interventional experiments (`RM-024`) with structural causal models to disambiguate observational confounding.

#### 7. Measurable Milestones & Falsifiability
- **2027:** Automated distillation of a novel, dimensionally consistent subgrid closure law from a high-resolution climate or turbulence foundation model that improves out-of-distribution generalization.
- **2030:** Closed-loop causal-symbolic discovery system deriving previously unknown governing equations from raw experimental sensor data.

#### 8. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability (`Cap`): 4.5** — Combines foundation-model scale with exact out-of-distribution law generalization.
- **Compute Efficiency (`Comp`): 4** — Distilled symbolic laws execute at negligible runtime cost.
- **Energy Efficiency (`Energy`): 3.5** — Cuts inference energy of massive scientific models.
- **Scientific Acceleration (`Sci`): 5** — Directly produces human-understandable scientific theories.
- **Autonomy (`Auto`): 4** — Automates hypothesis-to-equation synthesis.
- **Tractability (`Tract`): 4** — Built on proven AI Feynman, EGNN, and Aurora foundations.
- **Verifiability (`Verif`): 4.5** — Symbolic equations are transparent, unit-checkable, and falsifiable.
- **Safety / Alignment Impact:** High positive impact via complete mechanistic interpretability.

#### 9. Cross-Links
`RM-004`, `RM-009`, `RM-011`, `RM-024`
