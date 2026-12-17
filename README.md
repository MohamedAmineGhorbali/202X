# 202X — Open Problems That Could Accelerate AI Progress

> **An extensive research catalogue of foundational open problems in computer science, mathematics, physics, materials science, and neuroscience whose solutions could accelerate artificial intelligence, computational efficiency, energy efficiency, and autonomous scientific discovery.**

---

## Table of Contents

1. [Project Title and Introduction](#1-project-title-and-introduction)
2. [Vision and Central Hypothesis](#2-vision-and-central-hypothesis)
3. [Executive Summary](#3-executive-summary)
4. [How to Use the Catalogue](#4-how-to-use-the-catalogue)
5. [Research Methodology](#5-research-methodology)
6. [Scientific Classification System](#6-scientific-classification-system)
7. [Prioritization Methodology](#7-prioritization-methodology)
8. [Computer Science Open Problems (`CS-001` – `CS-045`)](#8-computer-science-open-problems-cs-001--cs-045)
9. [Mathematics Open Problems (`MATH-001` – `MATH-045`)](#9-mathematics-open-problems-math-001--math-045)
10. [Physics Open Problems (`PHY-001` – `PHY-035`)](#10-physics-open-problems-phy-001--phy-035)
11. [Materials Science Open Problems (`MAT-001` – `MAT-035`)](#11-materials-science-open-problems-mat-001--mat-035)
12. [Neuroscience Open Problems (`NEURO-001` – `NEURO-035`)](#12-neuroscience-open-problems-neuro-001--neuro-035)
13. [Cross-Disciplinary Open Problems (`RM-001` – `RM-025`)](#13-cross-disciplinary-open-problems-rm-001--rm-025)
14. [Top 25 AI Capability Problems](#14-top-25-ai-capability-problems)
15. [Top 25 Computational Efficiency Problems](#15-top-25-computational-efficiency-problems)
16. [Top 25 Energy Efficiency Problems](#16-top-25-energy-efficiency-problems)
17. [Top 25 Autonomy Problems](#17-top-25-autonomy-problems)
18. [Top 25 Scientific Discovery Problems](#18-top-25-scientific-discovery-problems)
19. [Top 25 Recursive Multipliers](#19-top-25-recursive-multipliers)
20. [Recursive Multiplier Feedback Loops](#20-recursive-multiplier-feedback-loops)
21. [Scientific Dependencies and Research Bottlenecks](#21-scientific-dependencies-and-research-bottlenecks)
22. [Research Timeline and Emerging Opportunities Through 2027](#22-research-timeline-and-emerging-opportunities-through-2027)
23. [Research Limitations and Uncertainty](#23-research-limitations-and-uncertainty)
24. [Complete References and Further Reading](#24-complete-references-and-further-reading)
25. [Conclusion](#25-conclusion)

---

## 1. Project Title and Introduction

**202X — Open Problems That Could Accelerate AI Progress** is a multidisciplinary, literature-verified research catalogue of **220** unresolved foundational problems spanning **Computer Science** (45), **Mathematics** (45), **Physics** (35), **Materials Science** (35), **Neuroscience** (35), and **Cross-Disciplinary Interfaces** (25).

Contemporary artificial intelligence progress has relied heavily on scaling empirical recipes—larger transformer architectures, larger pretraining corpora, and larger clusters of silicon accelerators. As frontier systems confront physical, energetic, algorithmic, and epistemic bottlenecks (such as the compute-to-memory-bandwidth wall, data-center power limits, quadratic or $\mathsf{TC}^0$ architectural ceilings, hallucination in unverified reasoning, and catastrophic forgetting), further leaps increasingly depend on **resolving foundational open problems outside standard ML engineering**.

This catalogue maps those foundational problems rigorously, distinguishes genuine mathematical and scientific open questions from engineering bottlenecks and speculative ideas, and evaluates how solving each problem could directly or indirectly accelerate AI capability, efficiency, autonomy, and scientific discovery.

---

## 2. Vision and Central Hypothesis

### The Recursive Multiplier Hypothesis

This project investigates the hypothesis that **solving specific foundational scientific and engineering problems acts as a recursive multiplier for AI progress**—meaning a breakthrough in one discipline improves a foundational capability (e.g., algorithmic complexity, energy per operation, hardware density, or formal verification) in a way that accelerates subsequent breakthroughs across other disciplines.

### Critical Evaluation of the Hypothesis

We do **not** treat the recursive multiplier hypothesis as automatically true. Throughout this catalogue, every claimed multiplier is subjected to critical scrutiny:

1. **Asymptotic vs. Practical Separation:** A theoretical breakthrough (such as lowering the matrix multiplication exponent $\omega$ from $2.371339$ to $2.30$) may carry enormous galactic constant factors and yield zero speedup on real AI hardware.
2. **Biological Analogy vs. Computational Mechanism:** A neurobiological mechanism (such as spike-timing-dependent plasticity or sleep replay) may be an adaptation to wetware metabolic constraints rather than a computationally superior algorithm on silicon.
3. **Lab Demonstration vs. Foundry Yield:** A materials breakthrough (such as centimeter-scale 2D $\text{MoS}_2$ or a novel memristor) may fail CMOS thermal-budget, variability, or defect-density requirements at 300 mm wafer scale.
4. **Verification Bottleneck:** Even if AI generates hypotheses rapidly (e.g., millions of candidate crystal structures via GNoME), physical synthesis and characterization (e.g., A-Lab) remain rate-limiting unless closed-loop experimental bottlenecks are solved concurrently.

Accordingly, each entry separates **direct**, **indirect**, and **speculative** mechanisms of AI acceleration.

---

## 3. Executive Summary

| Discipline | ID Range | Count | Mean Priority Score (/ 5.00) | Top-Ranked Entry |
|---|---|---:|---:|---|
| **Computer Science** | `CS-001` – `CS-045` | 45 | 3.58 | `CS-031` (4.60) — Test-Time Compute Scaling Laws |
| **Mathematics** | `MATH-001` – `MATH-045` | 45 | 3.50 | `MATH-041` (4.00) — Autoformalization in Dependent Type Theory |
| **Physics** | `PHY-001` – `PHY-035` | 35 | 3.71 | `PHY-001` (4.12) — Real-Time Fault-Tolerant qLDPC Decoding |
| **Materials Science** | `MAT-001` – `MAT-035` | 35 | 3.96 | `MAT-007` (4.35) — Sub-10nm BEOL Interconnect Resistivity Collapse |
| **Neuroscience** | `NEURO-001` – `NEURO-035` | 35 | 3.77 | `NEURO-017` (4.08) — Metabolic 35:1 Communication-vs-Compute Budget |
| **Cross-Disciplinary** | `RM-001` – `RM-025` | 25 | 3.99 | `RM-024` / `RM-025` (4.22) — Amortized OED & Causal Law Discovery |
| **Total Catalogue** | `CS-001` – `RM-025` | **220** | **3.72** | **`CS-031` (4.60 / 5.00)** |

### Key Takeaways

1. **The Memory & Interconnect Wall Dominates Near-Term Hardware:** Across `CS-021`, `CS-033`, `MAT-007`, `MAT-009`, `MAT-012`, `MAT-013`, and `RM-020`, moving data—not arithmetic FLOPs—is the primary bottleneck in both silicon compute and biological brains (`NEURO-017`).
2. **Test-Time Compute & Subquadratic State-Tracking Define the Algorithmic Frontier:** Overcoming the $\mathsf{TC}^0$ expressivity ceiling of fixed-depth transformers (`CS-008`, `MATH-003`) via adaptive test-time compute (`CS-031`, `CS-032`) and formal verification (`CS-026`, `MATH-041`, `RM-001`) offers the highest near-term capability leverage.
3. **Closed-Loop Autonomous Science Requires Solving Physical Synthesis:** Computational discovery has outpaced physical validation (`MAT-034`, `MAT-035`, `RM-018`). Solving amortized experimental design (`RM-024`), universal interatomic potentials (`RM-011`), and automated characterization is required to close the loop.

---

## 4. How to Use the Catalogue

- **Researchers & Principal Investigators:** Use the discipline sections (Sections 8–13) to identify specific, under-explored open problems with verified literature anchors and concrete milestone criteria.
- **AI Engineers & Architects:** Use Sections 14–16 (Top 25 Capability, Compute, Energy) to trace which hardware, materials, and algorithmic bottlenecks constrain current scaling laws.
- **Research Funders & Labs:** Use Sections 19–22 (Recursive Multipliers, Feedback Loops, Dependencies, and 2027+ Timeline) to identify high-leverage cross-disciplinary bottlenecks where coordinated funding unlocks downstream fields.
- **Navigation:** Every problem has a unique ID (`CS-001`–`RM-025`). All Top 25 tables in Sections 14–19 link directly to the corresponding problem entry.

---

## 5. Research Methodology

This catalogue was compiled by a coordinated multidisciplinary research workflow:

1. **Independent Discipline Investigation:** Six specialized research tracks (Computer Science, Mathematics, Physics, Materials Science, Neuroscience, Cross-Disciplinary) systematically surveyed primary literature across arXiv, Nature, Science, Physical Review, IEEE/ACM, NeurIPS, ICML, ICLR, COLT, STOC, FOCS, SODA, and official problem collections.
2. **Literature Verification:** Every problem's current status, best known bounds, and citations were actively verified against current publications (through 2026), distinguishing peer-reviewed results from preprints.
3. **Scientific Audit & Deduplication:** An independent verification pass checked for duplicate entries, outdated bounds (e.g., updating $\omega$ to the SODA 2025 / 2026 bounds), exaggerated AI impact claims, and strict adherence to category distinctions.
4. **Standardized Scoring Normalization:** All 220 entries were normalized onto a unified `1.00–5.00` Priority Score scale and verified mathematically against their seven component dimensions.

---

## 6. Scientific Classification System

Every problem is classified along four axes, strictly separating **scientific status** from **research activity** and **problem category**:

- **Problem Category:** *Mathematical open problem* (formal proof/bound missing), *Scientific open problem* (natural phenomenon or physical theory unresolved), *Engineering bottleneck* (principles known, practical implementation hard), *Algorithmic limitation* (complexity/optimization barrier), *Research opportunity*, or *Speculative opportunity*.
- **Scientific Status:** `OPEN`, `PARTIALLY SOLVED`, `SPECIAL CASES SOLVED`, `ACTIVE RESEARCH`, `ENGINEERING BOTTLENECK`, `SPECULATIVE`, or `RESOLVED` (none included as open).
- **Research Maturity:** `FOUNDATIONAL`, `ESTABLISHED`, `EMERGING`, `FRONTIER`.
- **AI Relevance & Evidence Quality:** Editorial assessments (`CRITICAL`, `VERY HIGH`, `HIGH`, `MODERATE`, `INDIRECT`, `UNCERTAIN`) and evidence strength (`HIGH`, `MEDIUM`, `LOW`).

---

## 7. Prioritization Methodology

To rank problems transparently across disciplines, we use an editorial weighted scoring model (each criterion scored **1 to 5**, maximum total **5.00**):

| Criterion | Weight | Description |
|---|---:|---|
| **AI Capability (`Cap`)** | 20% | Direct potential to improve reasoning, learning, memory, or generalization |
| **Computational Efficiency (`Comp`)** | 15% | Reduction in FLOPs, memory bandwidth, or asymptotic complexity |
| **Energy Efficiency (`Energy`)** | 15% | Improvement in intelligence per joule or data-center power footprint |
| **Scientific Leverage (`Sci`)** | 15% | Ability to unlock downstream breakthroughs in other scientific disciplines |
| **Autonomy (`Auto`)** | 15% | Contribution to reliable, verifiable, long-horizon autonomous operation |
| **Tractability (`Tract`)** | 10% | Feasibility of meaningful progress within 2027–2035 given current tools |
| **Verifiability (`Verif`)** | 10% | Clarity of benchmarks, proofs, or experimental falsifiability |

$$\text{Priority Score} = 0.20\,\text{Cap} + 0.15\,\text{Comp} + 0.15\,\text{Energy} + 0.15\,\text{Sci} + 0.15\,\text{Auto} + 0.10\,\text{Tract} + 0.10\,\text{Verif}$$

> **Disclaimer:** This Priority Score is an *editorial prioritization tool* designed to surface high-leverage problems, not a scientifically validated prediction model.

---

## 8. Computer Science Open Problems (`CS-001` – `CS-045`)

### CS-001 — P vs NP and the Limits of Efficient Search and Verification

**Discipline:** Computer Science  
**Subfield:** Computational Complexity  
**Problem Category:** Mathematical open problem  
**Status:** OPEN  
**Research Maturity:** FOUNDATIONAL  
**AI Relevance:** HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Fundamental unknown  
**Priority Score:** 3.00 / 5.00 *(Cap: 5, Comp: 3, Energy: 2, Sci: 4, Auto: 3, Tract: 1, Verif: 1)*

**1. Fundamental question**
Does $\mathsf{P} = \mathsf{NP}$—that is, can every decision problem whose solution can be verified in deterministic polynomial time also be solved in deterministic polynomial time?

**2. Current state of knowledge**
$\mathsf{P} \neq \mathsf{NP}$ is widely conjectured and underpins modern cryptography and complexity theory, yet remains unproved. Three major formal barriers—relativization (Baker–Gill–Solovay, 1975), natural proofs (Razborov–Rudich, 1997), and algebrization (Aaronson–Wigderson, 2009)—rule out almost all classical proof techniques. Geometric Complexity Theory (GCT) and Ryan Williams's algorithmic method ($\mathsf{NEXP} \not\subseteq \mathsf{ACC}^0$) represent the main active non-relativizing, non-naturalizing avenues, though neither is close to separating $\mathsf{P}$ from $\mathsf{NP}$.

**3. Why is it unsolved?**
Separating $\mathsf{P}$ from $\mathsf{NP}$ requires proving superpolynomial lower bounds against arbitrary polynomial-size Boolean circuits or Turing machines, which demands mathematical tools capable of distinguishing structured computation from random functions without triggering the Natural Proofs barrier.

**4. Why does it matter for AI?**
Combinatorial search, program synthesis, formal theorem proving, exact Bayesian inference, and optimal planning are $\mathsf{NP}$-hard or worse in the worst case. Whether AI systems face an unbreakable worst-case exponential wall—or must instead exploit average-case structure, heuristics, and learned priors—depends on the true boundary between search and verification.

**5. Potential breakthrough**
Even a partial resolution—such as tight average-case hardness results or new non-algebrizing lower-bound techniques—would clarify which AI reasoning tasks admit polytime exact algorithms versus requiring approximate or heuristic search. Conversely, unexpected algorithmic breakthroughs on structured $\mathsf{NP}$ instances could dramatically accelerate SAT/SMT-backed neuro-symbolic AI.

**6. Potential AI impact**
- **Intelligence:** Clarifies fundamental limits of reasoning, planning, and formal synthesis.
- **Compute:** Determines whether worst-case combinatorial bottlenecks can ever be eliminated by better algorithms.
- **Energy:** Algorithmic collapses would drastically cut search energy, though $\mathsf{P} \neq \mathsf{NP}$ implies irreducible energy floors for hard search.
- **Memory:** Links time-space trade-offs in exact inference and search.
- **Autonomy:** Bounds optimal multi-step planning and constraint satisfaction in open environments.
- **Hardware:** Guides whether specialized combinatorial/SAT hardware can ever replace exponential search.
- **Science:** Directly governs automated theorem proving and molecular/protein combinatorial optimization.
- **Scalability:** Sets asymptotic limits on scaling exact reasoning with problem size.

**7. Research directions**
Geometric Complexity Theory (representation-theoretic obstructions), meta-complexity reductions (MCSP/MINKT), and algorithmic-to-lower-bound connections (Williams's program).

**8. Key references**
- S. A. Cook, "The P versus NP Problem," *Clay Mathematics Institute Millennium Prize Problems*, 2000. https://www.claymath.org/wp-content/uploads/2022/06/pvsnp.pdf
- S. Aaronson and A. Wigderson, "Algebrization: A New Barrier in Complexity Theory," *ACM Transactions on Computation Theory (TOCT)*, 2009. https://dl.acm.org/doi/10.1145/1490270.1490272

**9. Confidence and limitations**
High confidence in problem status and barriers; low tractability in the 2027–2040 horizon makes direct near-term AI impact indirect.

---

---

### CS-002 — Matrix Multiplication Exponent ($\omega$) Convergence Toward 2

**Discipline:** Computer Science  
**Subfield:** Computational Complexity & Algebraic Algorithms  
**Problem Category:** Mathematical open problem  
**Status:** PARTIALLY SOLVED  
**Research Maturity:** FOUNDATIONAL  
**AI Relevance:** VERY HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Long-term (2033–2040)  
**Priority Score:** 3.30 / 5.00 *(Cap: 3, Comp: 5, Energy: 4, Sci: 3, Auto: 2, Tract: 3, Verif: 3)*

**1. Fundamental question**
What is the exact value of the matrix multiplication exponent $\omega$—specifically, can two $n \times n$ matrices be multiplied in $O(n^{2+\epsilon})$ arithmetic operations for every $\epsilon > 0$ ($\omega = 2$)?

**2. Current state of knowledge**
Strassen (1969) showed $\omega < 2.81$. Using refined asymmetric variants of the laser method on Coppersmith–Winograd tensors, Alman, Duan, Williams, Xu, and Zhou (SODA 2025; arXiv:2404.16349) proved $\omega < 2.371339$. Subsequent numerical/ML-assisted optimizations building on their certificate (e.g., Dupont et al., 2026) further nudged the bound to $\omega < 2.371177$, while formal verification projects in Lean 4 have targeted the Alman et al. bound. However, Ambainis, Filmus, and Le Gall (STOC 2015) proved that the laser method applied to Coppersmith–Winograd tensors faces an inherent barrier above $2.3078$.

**3. Why is it unsolved?**
Existing tensor-rank and laser-method analyses hit structural barriers (such as the Ambainis–Filmus–Le Gall barrier) far above $\omega = 2$, and practical matrix multiplication algorithms with small hidden constants remain elusive even for modest $n$ (though AI search like AlphaTensor and AlphaEvolve found improved $4 \times 4$ complex schemes).

**4. Why does it matter for AI?**
Dense and batched matrix multiplication (GEMM) accounts for the overwhelming majority of FLOPs in Transformer training and inference. Even if asymptotic galactic algorithms do not immediately beat cuBLAS at $n \sim 4096$, discovering practically fast sub-cubic schemes or proving $\omega = 2$ via new algebraic structures could transform large-scale linear algebra.

**5. Potential breakthrough**
Discovering a practical, cache-friendly algorithm with $\omega < 2.5$ and small constant overhead, or breaking the Coppersmith–Winograd laser-method barrier via new tensor families or AI-guided algebraic search.

**6. Potential AI impact**
- **Intelligence:** Enables larger models and context windows per fixed compute budget.
- **Compute:** Directly reduces asymptotic FLOP complexity of linear layers and attention projections.
- **Energy:** Lower arithmetic operation counts reduce energy per training/inference step if memory movement does not dominate.
- **Memory:** Sub-cubic schemes often trade extra workspace memory for fewer multiplications, requiring careful memory-hierarchy co-design.
- **Autonomy:** Indirect; speeds up world-model rollouts and policy networks.
- **Hardware:** Could shift systolic-array/tensor-core designs toward recursive or bilinear algebraic primitives.
- **Science:** Accelerates scientific linear algebra, PDE solvers, and quantum chemistry simulations.
- **Scalability:** Directly improves scaling with model hidden dimension $d$.

**7. Research directions**
Group-theoretic approaches (Cohn–Umans), automated tensor-rank discovery (AlphaEvolve/RL), and Lean 4 formalization of asymptotic tensor certificates.

**8. Key references**
- J. Alman, R. Duan, V. Vassilevska Williams, Y. Xu, Z. Xu, and R. Zhou, "More Asymmetry Yields Faster Matrix Multiplication," *SODA 2025* / *arXiv preprint*, 2024. https://arxiv.org/abs/2404.16349
- A. Novikov et al., "AlphaEvolve: A coding agent for scientific and algorithmic discovery," *arXiv preprint*, 2025. https://arxiv.org/abs/2506.13131

**9. Confidence and limitations**
High confidence in current bounds ($\omega < 2.371339$ peer-reviewed SODA 2025; $< 2.371177$ 2026 preprint). Practical impact on GPU-scale $n$ remains constrained by constant factors and memory bandwidth.

---

---

### CS-003 — Fine-Grained Complexity (SETH) and Subquadratic Attention Limits

**Discipline:** Computer Science  
**Subfield:** Computational Complexity & Fine-Grained Complexity  
**Problem Category:** Algorithmic limitation  
**Status:** OPEN  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** CRITICAL  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 4.20 / 5.00 *(Cap: 5, Comp: 5, Energy: 4, Sci: 3, Auto: 4, Tract: 4, Verif: 4)*

**1. Fundamental question**
Under the Strong Exponential Time Hypothesis (SETH), under what exact structural, spectral, or bounded-entry conditions can Transformer softmax attention be approximated in truly subquadratic time $O(n^{2-\epsilon})$ without sacrificing worst-case or average-case expressiveness?

**2. Current state of knowledge**
Alman and Song (NeurIPS 2023; arXiv:2305.13048) proved a sharp phase transition: if query/key entries are bounded by $B = o(\sqrt{\log n})$ (high temperature), attention can be approximated in $n^{1+o(1)}$ time via polynomial/kernel methods; if $B = \Theta(\sqrt{\log n})$ with $d = \Theta(\log n)$, truly subquadratic approximation is impossible assuming SETH. Subsequent fine-grained results map out arbitrary-temperature regimes and low-rank / constant-dimension ($d = O(1)$) special cases.

**3. Why is it unsolved?**
SETH itself is an unproved conjecture, and practical LLMs operate on structured, non-worst-case token distributions where empirical sparse/linear/block-sparse approximations succeed despite worst-case SETH lower bounds. Characterizing the exact average-case or data-dependent condition that separates tractable from SETH-hard attention remains open.

**4. Why does it matter for AI?**
Quadratic $O(n^2)$ attention cost is the defining computational bottleneck for million-token contexts, agentic memory, video understanding, and genomic foundation models.

**5. Potential breakthrough**
Identifying a structural property satisfied by real-world token embeddings (e.g., bounded effective rank, locality, or dynamic sparsity) that provably circumvents the SETH worst-case barrier in $O(n \operatorname{polylog} n)$ time with tight approximation guarantees.

**6. Potential AI impact**
- **Intelligence:** Unlocks ultra-long-horizon reasoning over entire codebases, books, and lifelong interaction logs.
- **Compute:** Drops long-context prefill and training cost from $O(n^2)$ toward $O(n \log n)$.
- **Energy:** Massive energy savings for long-context inference and training.
- **Memory:** Eliminates quadratic attention-matrix materialization and reduces KV pressure.
- **Autonomy:** Enables agents with persistent, lossless episodic context across thousands of steps.
- **Hardware:** Guides hardware support for sparse/kernelized attention primitives.
- **Science:** Enables full-genome, whole-protein-complex, and long-trajectory physical simulations.
- **Scalability:** Directly removes the primary sequence-length scaling wall.

**7. Research directions**
Average-case fine-grained complexity of attention, data-dependent kernel/multipole approximations, and hardware-aware exact-sparse hybrid attention.

**8. Key references**
- J. Alman and Z. Song, "Fast Attention Requires Bounded Entries," *NeurIPS*, 2023. https://arxiv.org/abs/2305.13048
- R. Impagliazzo and R. Paturi, "On the Complexity of k-SAT," *Journal of Computer and System Sciences*, 2001. https://www.sciencedirect.com/science/article/pii/S0022000000917276

**9. Confidence and limitations**
High confidence in the SETH conditional barrier; practical relevance depends on how real-world LLM activations compare to worst-case constructions.

---

---

### CS-004 — Strong Circuit Lower Bounds Beyond $\text{ACC}^0$ (Bypassing Natural Proofs)

**Discipline:** Computer Science  
**Subfield:** Computational Complexity (Circuit Complexity)  
**Problem Category:** Mathematical open problem  
**Status:** OPEN  
**Research Maturity:** FOUNDATIONAL  
**AI Relevance:** MODERATE  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Fundamental unknown  
**Priority Score:** 2.75 / 5.00 *(Cap: 3, Comp: 3, Energy: 2, Sci: 4, Auto: 2, Tract: 2, Verif: 3)*

**1. Fundamental question**
Can we prove superpolynomial circuit lower bounds for explicit functions in $\mathsf{NP}$ or $\mathsf{EXP}$ against threshold circuits ($\mathsf{TC}^0$), $\mathsf{NC}^1$, or general Boolean circuits?

**2. Current state of knowledge**
Razborov and Rudich (1997) proved that "Natural Proofs" cannot establish superpolynomial lower bounds for $\mathsf{TC}^0$ or general circuits if strong pseudorandom generators exist. Ryan Williams (2011/2014) bypassed this barrier via the algorithmic method (showing faster-than-brute-force Circuit-SAT implies lower bounds), proving $\mathsf{NEXP} \not\subseteq \mathsf{ACC}^0$, later extended to $\mathsf{ACC}^0 \circ \mathsf{THR}$ (Williams, 2018) and $\mathsf{NQP}$ (Murray–Williams, 2018). Yet $\mathsf{NP} \not\subseteq \mathsf{TC}^0$ and $\mathsf{EXP} \not\subseteq \mathsf{NC}^1$ remain open.

**3. Why is it unsolved?**
Proving $\mathsf{TC}^0$ lower bounds requires designing non-trivial SAT algorithms for threshold circuits (which capture neural-network-like majority gates) or finding entirely new non-naturalizing algebraic/meta-complexity techniques.

**4. Why does it matter for AI?**
Constant-depth threshold circuits ($\mathsf{TC}^0$) are the exact formal complexity class characterizing fixed-depth Transformers and linear state-space models (Merrill–Sabharwal). Lower bounds against $\mathsf{TC}^0$ and $\mathsf{NC}^1$ directly quantify what functions shallow parallel neural architectures can and cannot compute.

**5. Potential breakthrough**
Proving $\mathsf{NP} \not\subseteq \mathsf{TC}^0$ or developing faster-than-brute-force $\mathsf{TC}^0$-SAT solvers, which would simultaneously advance formal neural network verification and clarify architectural expressiveness limits.

**6. Potential AI impact**
- **Intelligence:** Establishes exact mathematical boundaries on single-pass neural reasoning depth.
- **Compute:** SAT solvers for threshold circuits directly accelerate exact verification of quantized/binary neural nets.
- **Energy:** Indirect; informs minimal circuit depth/size for target tasks.
- **Memory:** Clarifies space-depth trade-offs in neural computation.
- **Autonomy:** Bounds what planning/verification primitives can run in constant-depth forward passes.
- **Hardware:** Informs optimal gate primitives for low-depth AI ASICs.
- **Science:** Advances foundational theoretical computer science.
- **Scalability:** Quantifies asymptotic expressiveness as width/depth scale.

**7. Research directions**
Algorithmic-method SAT solvers for $\mathsf{TC}^0$, meta-complexity lower bounds, and connections between neural circuit depth and uniform $\mathsf{TC}^0$.

**8. Key references**
- R. Williams, "Nonuniform ACC Circuit Lower Bounds," *Journal of the ACM (JACM)*, 2014. https://dl.acm.org/doi/10.1145/2559903
- A. A. Razborov and S. Rudich, "Natural Proofs," *Journal of Computer and System Sciences*, 1997. https://www.sciencedirect.com/science/article/pii/S002200009791494X

**9. Confidence and limitations**
High confidence in mathematical status; breakthroughs in $\mathsf{TC}^0$ lower bounds are notoriously difficult.

---

---

### CS-005 — Impagliazzo's Five Worlds, Meta-Complexity (MCSP), and Average-Case Hardness

**Discipline:** Computer Science  
**Subfield:** Computational Complexity & Cryptography  
**Problem Category:** Mathematical open problem  
**Status:** OPEN  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Long-term (2033–2040)  
**Priority Score:** 3.20 / 5.00 *(Cap: 4, Comp: 3, Energy: 2, Sci: 4, Auto: 3, Tract: 2, Verif: 4)*

**1. Fundamental question**
Can we unconditionally rule out intermediate worlds in Impagliazzo's taxonomy—specifically *Heuristica* (worst-case hard $\mathsf{NP}$, easy on average) and *Pessiland* (average-case hard $\mathsf{NP}$, no one-way functions)—via the complexity of meta-complexity problems such as MCSP and time-bounded Kolmogorov complexity ($\mathsf{MINKT}$)?

**2. Current state of knowledge**
Recent breakthroughs by Shuichi Hirahara (FOCS 2018, CCC 2022) and Rahul Ilango et al. established deep equivalences between the average-case hardness of $\mathsf{PH}$/$\mathsf{NP}$, the worst-case complexity of conditional time-bounded Kolmogorov complexity ($\mathsf{MINKT}$), and the existence of one-way functions (Liu–Pass, FOCS 2020 showed average-case hardness of $\mathsf{K}^t$ is equivalent to OWFs). Ruling out *Heuristica* or *Pessiland* unconditionally remains open.

**3. Why is it unsolved?**
Worst-to-average-case reductions for general $\mathsf{NP}$-complete problems face black-box impossibility results (Bogdanov–Trevisan), requiring non-black-box self-referential techniques that meta-complexity is only beginning to unlock.

**4. Why does it matter for AI?**
AI systems operate on *average-case* natural distributions, not adversarial worst-case inputs, and rely on compression/MDL principles (closely tied to Kolmogorov complexity). Understanding when average-case hardness implies cryptographic hardness—and when learning/compression is inherently intractable—underpins both AI generalization theory and cryptographic AI provenance/watermarking.

**5. Potential breakthrough**
A non-black-box worst-to-average-case reduction for $\mathsf{NP}$ or a meta-complexity characterization of learning vs. cryptography, clarifying when data distributions are learnable versus cryptographically pseudorandom.

**6. Potential AI impact**
- **Intelligence:** Connects Occam/MDL learning directly to computational complexity.
- **Compute:** Identifies fundamental limits of average-case heuristic solvers.
- **Energy:** Indirect.
- **Memory:** Links Kolmogorov-compressed representations to minimum circuit size.
- **Autonomy:** Informs cryptographic verification and adversarial robustness of agents.
- **Hardware:** Indirect.
- **Science:** Unifies learning theory, cryptography, and complexity theory.
- **Scalability:** Clarifies whether average-case AI scaling hits cryptographic walls.

**7. Research directions**
Meta-complexity (MCSP, $\mathsf{MK}^t\mathsf{P}$), average-case-to-OWF equivalences, and PAC-learning vs. cryptographic pseudorandomness.

**8. Key references**
- S. Hirahara, "Symmetry of Information from Meta-Complexity," *CCC*, 2022. https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.CCC.2022.26
- Y. Liu and R. Pass, "On One-way Functions and Kolmogorov Complexity," *FOCS*, 2020. https://ieeexplore.ieee.org/document/9317912

**9. Confidence and limitations**
High confidence in recent meta-complexity advances; full resolution of Impagliazzo's worlds remains long-term.

---

---

### CS-006 — The Log-Rank Conjecture in Deterministic Communication Complexity

**Discipline:** Computer Science  
**Subfield:** Communication Complexity  
**Problem Category:** Mathematical open problem  
**Status:** OPEN  
**Research Maturity:** FOUNDATIONAL  
**AI Relevance:** INDIRECT  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Long-term (2033–2040)  
**Priority Score:** 2.40 / 5.00 *(Cap: 2, Comp: 3, Energy: 3, Sci: 3, Auto: 1, Tract: 3, Verif: 2)*

**1. Fundamental question**
For every Boolean function $f: \{0,1\}^n \times \{0,1\}^n \to \{0,1\}$, is the deterministic two-party communication complexity $D(f)$ bounded by $(\log \operatorname{rank}(M_f))^{O(1)}$?

**2. Current state of knowledge**
Proposed by Lovász and Saks (1988). While Chattopadhyay, Mande, and Sherif (STOC 2019 / JACM) famously refuted the *randomized* Log-Approximate-Rank Conjecture, the *deterministic* Log-Rank Conjecture remains open. Lovett (2016) proved $D(f) = O(\sqrt{\operatorname{rank}(M_f)} \log \operatorname{rank}(M_f))$, later improved by Sudakov and Tomon (2024) to $O(\sqrt{\operatorname{rank}(M_f)})$ (removing the log factor, or linear/sublinear improvements in specific regimes).

**3. Why is it unsolved?**
Constructing either a low-rank matrix with super-polylogarithmic communication complexity or a general protocol-extraction theorem from low-rank matrices requires deep additive combinatorics and discrepancy bounds that remain elusive.

**4. Why does it matter for AI?**
Communication complexity governs lower bounds for distributed ML synchronization, streaming sketches, and data-parallel tensor partitioning across accelerators. Resolving whether low algebraic rank guarantees low deterministic communication informs theoretical limits of low-rank distributed compression.

**5. Potential breakthrough**
Proving or disproving the conjecture would yield new structural decompositions of low-rank matrices applicable to distributed gradient/activation compression.

**6. Potential AI impact**
- **Intelligence:** Minimal direct impact.
- **Compute:** Informs distributed communication lower bounds.
- **Energy:** Communication dominates cluster energy; lower bounds guide compression limits.
- **Memory:** Links matrix rank to distributed state partitioning.
- **Autonomy:** Minimal.
- **Hardware:** Informs interconnect requirements for low-rank tensor parallelism.
- **Science:** Advances discrete mathematics and theoretical CS.
- **Scalability:** Clarifies fundamental limits of distributed low-rank protocols.

**7. Research directions**
Additive combinatorics on Boolean matrices, monochromatic rectangle decompositions, and XOR-function variants.

**8. Key references**
- S. Lovett, "Communication is Bounded by Root of Rank," *Journal of the ACM (JACM)*, 2016. https://dl.acm.org/doi/10.1145/2724704
- A. Chattopadhyay, N. S. Mande, and S. Sherif, "The Log-Approximate-Rank Conjecture is False," *Journal of the ACM (JACM)*, 2020. https://dl.acm.org/doi/10.1145/3396695

**9. Confidence and limitations**
High confidence in mathematical status; indirect relevance to practical AI systems.

---

---

### CS-007 — The Unique Games Conjecture (UGC) and Tight Inapproximability

**Discipline:** Computer Science  
**Subfield:** Computational Complexity & Approximation Algorithms  
**Problem Category:** Mathematical open problem  
**Status:** PARTIALLY SOLVED  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** MODERATE  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Long-term (2033–2040)  
**Priority Score:** 2.70 / 5.00 *(Cap: 3, Comp: 3, Energy: 2, Sci: 3, Auto: 2, Tract: 2, Verif: 4)*

**1. Fundamental question**
Is it $\mathsf{NP}$-hard to distinguish whether a Unique Game instance has an assignment satisfying at least $1-\epsilon$ of its constraints versus at most $\delta$ of its constraints, for every $\epsilon, \delta > 0$?

**2. Current state of knowledge**
Proposed by Khot (2002), UGC implies tight hardness of approximation for Max-Cut, Vertex Cover, and general CSPs (often matching semidefinite programming / SOS relaxations). In a landmark 2018 breakthrough, Dinur, Khot, Kindler, Minzer, and Safra (alongside Barak, Kothari, Steurer) proved the **2-to-2 Games Conjecture** (with imperfect completeness) via Grassmann graph expansion, yielding tight $\sqrt{2}-\epsilon$ hardness for Vertex Cover. Full 1-to-1 UGC remains open.

**3. Why is it unsolved?**
Extending 2-to-2 soundness to 1-to-1 (Unique Games) requires overcoming imperfect completeness and designing agreement tests without losing the 1-to-1 property—a major barrier in PCP constructions.

**4. Why does it matter for AI?**
Combinatorial optimization, graphical model MAP inference, constraint satisfaction, and scheduling in autonomous agents rely on SDP/LP relaxations and neural combinatorial solvers. UGC determines whether SDP relaxations are information-theoretically optimal in polynomial time.

**5. Potential breakthrough**
Resolving UGC would settle whether neural combinatorial optimization can ever beat SDP-based approximation ratios on worst-case instances, or if SDP hierarchies represent a hard ceiling.

**6. Potential AI impact**
- **Intelligence:** Clarifies limits of approximate combinatorial reasoning.
- **Compute:** Bounds the power of polynomial-time optimization heuristics.
- **Energy:** Indirect.
- **Memory:** Links SOS/SDP hierarchy degree to memory-time trade-offs.
- **Autonomy:** Bounds optimal multi-agent constraint satisfaction and routing.
- **Hardware:** Indirect.
- **Science:** Advances PCP theory and high-dimensional expanders.
- **Scalability:** Defines approximation-ratio ceilings as problem size grows.

**7. Research directions**
High-dimensional expanders (HDXs), agreement testing on Grassmann/Johnson graphs, and subexponential-time algorithms for Unique Games.

**8. Key references**
- S. Khot, D. Minzer, and M. Safra, "Pseudorandom Sets in Grassmann Graph Have Near-Perfect Expansion," *FOCS*, 2018. https://ieeexplore.ieee.org/document/8555119
- I. Dinur, S. Khot, G. Kindler, D. Minzer, and M. Safra, "On Non-Optimally Expanding Sets in Grassmann Graphs," *STOC*, 2018. https://dl.acm.org/doi/10.1145/3188745.3188806

**9. Confidence and limitations**
High confidence; 2-to-2 games are proved, full UGC remains open.

---

---

### CS-008 — Subquadratic Sequence Modeling Expressiveness vs. State-Tracking ($\mathsf{TC}^0$ Ceiling)

**Discipline:** Computer Science  
**Subfield:** Algorithms, Formal Languages & Neural Architectures  
**Problem Category:** Algorithmic limitation  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** EMERGING  
**AI Relevance:** CRITICAL  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 4.50 / 5.00 *(Cap: 5, Comp: 5, Energy: 4, Sci: 4, Auto: 5, Tract: 4, Verif: 4)*

**1. Fundamental question**
Can a subquadratic-time, hardware-parallelizable sequence architecture break the $\mathsf{TC}^0$ expressiveness ceiling to perform exact arbitrary-length state tracking (e.g., $S_5$ permutation composition, exact code execution) without reverting to $O(n)$ sequential recurrence bottlenecks?

**2. Current state of knowledge**
Merrill, Petty, and Sabharwal (ICML 2024; arXiv:2404.08819) proved that standard linear/diagonal State-Space Models (S4, Mamba) and fixed-depth Transformers both lie inside uniform $\mathsf{TC}^0$, rendering them mathematically incapable of solving non-solvable group state-tracking tasks (like $S_5$ word problems) in a single pass. While input-dependent non-diagonal transition matrices (e.g., IDS4) or hybrid recurrent-attention architectures escape $\mathsf{TC}^0$, they either incur higher per-step matrix-multiplication costs or lose parallel scan efficiency.

**3. Why is it unsolved?**
There is a fundamental tension between *parallelizable associative scans* (which favor diagonal/commutative recurrences in $\mathsf{TC}^0$) and *non-abelian state transitions* (which require non-commutative matrix products or sequential depth).

**4. Why does it matter for AI?**
State tracking is essential for multi-step code execution, board-game/world-state simulation, formal reasoning, and long-horizon agentic tool use. Models trapped in $\mathsf{TC}^0$ must offload state tracking to expensive chain-of-thought token generation.

**5. Potential breakthrough**
Designing an architecture with $O(n \log n)$ parallel training complexity and $O(1)$ per-token inference memory that provably computes $\mathsf{NC}^1$-complete state tracking (e.g., via structured block-diagonal or low-rank non-commutative transitions).

**6. Potential AI impact**
- **Intelligence:** Directly unlocks exact algorithmic and programmatic state tracking in latent space.
- **Compute:** Eliminates bloated chain-of-thought tokens needed solely to simulate state.
- **Energy:** Dramatically lowers inference energy compared to quadratic attention or long CoT.
- **Memory:** Constant-size latent state replaces growing KV caches for state-heavy tasks.
- **Autonomy:** Enables reliable long-horizon environment tracking in agents.
- **Hardware:** Guides next-generation parallel scan and associative-op accelerator units.
- **Science:** Improves simulation of discrete/symbolic dynamical systems.
- **Scalability:** Scales to arbitrary-length trajectories without quadratic blowup.

**7. Research directions**
Input-dependent structured transition matrices, hybrid linear-attention + gated-delta architectures, and formal $\mathsf{NC}^1$/$\mathsf{TC}^0$ expressiveness benchmarks.

**8. Key references**
- W. Merrill, J. Petty, and A. Sabharwal, "The Illusion of State in State-Space Models," *ICML* / *arXiv preprint*, 2024. https://arxiv.org/abs/2404.08819
- W. Merrill and A. Sabharwal, "The Parallelism Tradeoff: Limitations of Log-Precision Transformers," *Transactions of the Association for Computational Linguistics (TACL)*, 2023. https://direct.mit.edu/tacl/article/doi/10.1162/tacl_a_00562/116035

**9. Confidence and limitations**
High confidence; active frontier with immediate architectural impact in 2027–2028.

---

---

### CS-009 — Dynamic Graph Algorithms and Conditional Update-Time Barriers

**Discipline:** Computer Science  
**Subfield:** Algorithms & Data Structures  
**Problem Category:** Mathematical open problem  
**Status:** OPEN  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** MODERATE  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Medium-term (2029–2032)  
**Priority Score:** 3.00 / 5.00 *(Cap: 3, Comp: 4, Energy: 2, Sci: 3, Auto: 3, Tract: 3, Verif: 3)*

**1. Fundamental question**
Can we achieve subpolynomial worst-case update and query times for fundamental dynamic graph problems (such as exact dynamic All-Pairs Shortest Paths, reachability, or minimum cut) without violating fine-grained complexity hypotheses (APSP, SETH, 3SUM)?

**2. Current state of knowledge**
Abboud and Vassilevska Williams (FOCS 2014) established tight conditional lower bounds showing that exact dynamic shortest paths, reachability, and diameter cannot achieve $n^{o(1)}$ update/query times under SETH or the APSP hypothesis. While deterministic/randomized approximate dynamic max-flow and min-cut have seen major breakthroughs (e.g., Chen et al. near-linear static max-flow and dynamic extensions), exact worst-case dynamic APSP remains stuck near $O(n^2)$ or $O(n^{2+o(1)})$.

**3. Why is it unsolved?**
Maintaining global graph invariants under adversarial edge insertions and deletions requires either recomputing large witness structures or maintaining algebraic matrix inverses whose rank-1 updates still hit fine-grained matrix-multiplication/APSP barriers.

**4. Why does it matter for AI?**
Large-scale knowledge graphs, retrieval-augmented memory graphs (GraphRAG), dynamic causal graphs, and multi-agent routing networks evolve continuously. Fast dynamic graph updates enable real-time reasoning over evolving relational knowledge without full index rebuilds.

**5. Potential breakthrough**
Designing $(1+\epsilon)$-approximate or average-case dynamic graph data structures with polylogarithmic worst-case update time for sparse/power-law AI knowledge graphs.

**6. Potential AI impact**
- **Intelligence:** Supports real-time relational and multi-hop reasoning over updating knowledge graphs.
- **Compute:** Avoids costly periodic re-indexing in dynamic GraphRAG and planning graphs.
- **Energy:** Reduces redundant recomputation in streaming graph workloads.
- **Memory:** Compact dynamic spanners/oracles reduce memory overhead.
- **Autonomy:** Enables fast replanning in dynamic road/network/task graphs.
- **Hardware:** Indirect.
- **Science:** Accelerates dynamic biological/molecular interaction network analysis.
- **Scalability:** Keeps query latency flat as knowledge graphs grow to billions of edges.

**7. Research directions**
Approximate dynamic shortest paths with worst-case guarantees, dynamic expanders, and fine-grained barriers for sparse/structured graphs.

**8. Key references**
- A. Abboud and V. Vassilevska Williams, "Popular Conjectures Imply Strong Lower Bounds for Dynamic Problems," *FOCS*, 2014. https://ieeexplore.ieee.org/document/6979029
- C. Demetrescu and G. F. Italiano, "A New Approach to Dynamic All Pairs Shortest Paths," *Journal of the ACM (JACM)*, 2004. https://dl.acm.org/doi/10.1145/1039488.1039492

**9. Confidence and limitations**
High confidence in theoretical barriers; practical AI impact is concentrated in dynamic GraphRAG and planning.

---

---

### CS-010 — Algorithms with Learned Predictions (Consistency–Robustness Trade-offs)

**Discipline:** Computer Science  
**Subfield:** Algorithms & Data Structures (Beyond Worst-Case Analysis)  
**Problem Category:** Research opportunity  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** EMERGING  
**AI Relevance:** HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 3.80 / 5.00 *(Cap: 4, Comp: 4, Energy: 3, Sci: 3, Auto: 4, Tract: 5, Verif: 4)*

**1. Fundamental question**
What are the tightest Pareto-optimal trade-offs between *consistency* (performance when ML predictions are accurate) and *robustness* (worst-case performance when predictions are adversarial) for core online, scheduling, caching, and data-structure problems?

**2. Current state of knowledge**
Synthesized by Mitzenmacher and Vassilvitskii (2020; arXiv:2006.09123), learning-augmented algorithms have achieved strong bounds for caching, ski rental, bipartite matching, and learned Bloom filters/indexes. However, multi-dimensional online optimization, dynamic graph algorithms with predictions, and algorithms that account for *prediction inference cost* and *distribution shift* remain active open fronts.

**3. Why is it unsolved?**
Classical competitive analysis assumes zero side information, whereas ML predictors have non-zero latency, correlated errors, and calibration drift. Designing algorithms that gracefully fall back to worst-case guarantees without paying prohibitive overhead for verification is non-trivial.

**4. Why does it matter for AI?**
AI systems increasingly sit *inside* classical systems—predicting KV-cache eviction, speculative decoding acceptance, database query plans, and cluster job scheduling. Formal consistency-robustness guarantees prevent catastrophic tail-latency failures when learned predictors hallucinate or encounter OOD workloads.

**5. Potential breakthrough**
Universal black-box wrappers that convert any heuristic ML predictor into a provably robust, near-optimal online algorithm with minimal compute overhead.

**6. Potential AI impact**
- **Intelligence:** Bridges statistical ML intuition with worst-case algorithmic guarantees.
- **Compute:** Speeds up indexing, caching, and scheduling inside AI infrastructure.
- **Energy:** Reduces wasted speculative or scheduling work via calibrated fallback.
- **Memory:** Learned Bloom filters and KV-eviction policies cut memory footprints.
- **Autonomy:** Provides worst-case safety/performance bounds when world-model predictions fail.
- **Hardware:** Informs hardware prefetchers and branch predictors augmented with tiny ML models.
- **Science:** Improves adaptive simulation mesh refinement and solver preconditioning.
- **Scalability:** Maintains predictable tail behavior at hyperscale.

**7. Research directions**
Learning-augmented KV-cache management, cost-aware prediction querying, and robust online algorithms under distribution shift.

**8. Key references**
- M. Mitzenmacher and S. Vassilvitskii, "Algorithms with Predictions," *Beyond the Worst-Case Analysis of Algorithms (Cambridge Univ. Press)* / *arXiv preprint*, 2020. https://arxiv.org/abs/2006.09123
- T. Lykouris and S. Vassilvitskii, "Competitive Caching with Machine Learned Advice," *Journal of the ACM (JACM)*, 2021. https://dl.acm.org/doi/10.1145/3447579

**9. Confidence and limitations**
High confidence; highly tractable with immediate systems impact.

---

---

### CS-011 — Streaming and Sketching Lower Bounds for High-Dimensional Attention & Embeddings

**Discipline:** Computer Science  
**Subfield:** Algorithms & Data Structures (Streaming & Sketching)  
**Problem Category:** Algorithmic limitation  
**Status:** OPEN  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 3.60 / 5.00 *(Cap: 3, Comp: 4, Energy: 4, Sci: 3, Auto: 3, Tract: 4, Verif: 5)*

**1. Fundamental question**
What are the exact space-accuracy lower bounds for single-pass streaming sketches of softmax attention, inner-product heavy hitters, and dynamic high-dimensional embedding matrices?

**2. Current state of knowledge**
Classical Johnson–Lindenstrauss and Count-Sketch bounds give tight space guarantees for linear inner products, and recent work on streaming attention / KV-cache compression (e.g., H2O, StreamingLLM, FastGen) shows strong empirical compression. However, information-theoretic lower bounds for *non-linear softmax* queries over streaming keys/values—especially under adaptive, multi-turn autoregressive queries—show that worst-case $O(n)$ space is unavoidable without distributional assumptions.

**3. Why is it unsolved?**
Softmax is exponential and sensitive to small additive errors in large logits, and adaptive autoregressive decoding breaks standard non-adaptive sketching guarantees (requiring adaptive-adversary sketching bounds).

**4. Why does it matter for AI?**
Sublinear-space KV-cache sketching is essential to run million-token contexts on memory-constrained GPUs and edge devices without reloading weights/caches from host DRAM.

**5. Potential breakthrough**
Proving tight adaptive-streaming bounds for heavy-hitter + random-feature attention sketches, yielding provably bounded-error $O(\operatorname{polylog} n)$-space KV-cache compression.

**6. Potential AI impact**
- **Intelligence:** Preserves long-range recall under tight memory budgets.
- **Compute:** Reduces attention dot-product FLOPs per token.
- **Energy:** Cuts HBM bandwidth traffic, the dominant energy consumer in decoding.
- **Memory:** Directly compresses the KV cache from $O(n)$ toward $O(\log n)$ or $O(1)$ per layer.
- **Autonomy:** Enables long-running edge agents with bounded RAM.
- **Hardware:** Enables fixed-SRAM streaming attention units.
- **Science:** Aids streaming analysis of large-scale sensor/genomic data.
- **Scalability:** Breaks the linear KV-cache memory wall in long-context serving.

**7. Research directions**
Adaptive streaming lower bounds, locality-sensitive hashing (LSH) for exponential kernels, and hybrid heavy-hitter + low-rank sketches.

**8. Key references**
- D. P. Woodruff, "Sketching as a Tool for Numerical Linear Algebra," *Foundations and Trends in Theoretical Computer Science*, 2014. https://www.nowpublishers.com/article/Details/TCS-060
- Z. Zhang et al., "H2O: Heavy-Hitter Oracle for Efficient Generative Inference of Large Language Models," *NeurIPS*, 2023. https://arxiv.org/abs/2306.14048

**9. Confidence and limitations**
High confidence; bridging worst-case sketching lower bounds with adaptive LLM distributions is an active gap.

---

---

### CS-012 — Sublinear-Time Nearest Neighbor Search (ANN) in Non-Euclidean and Dynamic Spaces

**Discipline:** Computer Science  
**Subfield:** Algorithms & Data Structures  
**Problem Category:** Algorithmic limitation  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 3.60 / 5.00 *(Cap: 4, Comp: 4, Energy: 3, Sci: 3, Auto: 4, Tract: 4, Verif: 3)*

**1. Fundamental question**
Can we design dynamic Approximate Nearest Neighbor (ANN) data structures with provable sublinear query time and bounded recall for Maximum Inner Product Search (MIPS), hyperbolic/non-metric spaces, and rapidly mutating vector corpora?

**2. Current state of knowledge**
Graph-based ANN indexes (HNSW, DiskANN) dominate empirical retrieval-augmented generation (RAG) and vector databases, yet they lack worst-case theoretical query guarantees and suffer from recall degradation under frequent deletions/updates or high-skew MIPS distributions. Meanwhile, LSH offers theoretical guarantees for Euclidean/cosine metrics but struggles with MIPS without asymmetric transformations and lags graph indexes in empirical speed.

**3. Why is it unsolved?**
Non-metric similarity functions (like inner product or learned cross-encoder scores) violate the triangle inequality, breaking metric pruning, while dynamic deletions fragment navigable small-world graphs.

**4. Why does it matter for AI?**
Every RAG pipeline, episodic agent memory, and non-parametric kNN-LM relies on fast, fresh, high-recall vector retrieval over billions of embeddings.

**5. Potential breakthrough**
Unifying theoretical LSH/partitioning guarantees with navigable graph structures for dynamic MIPS and learned non-metric distances.

**6. Potential AI impact**
- **Intelligence:** Improves factual grounding and external memory retrieval accuracy.
- **Compute:** Reduces retrieval latency in multi-hop agentic RAG loops.
- **Energy:** Cuts disk/RAM I/O per retrieval query.
- **Memory:** Enables compact SSD-backed or quantized dynamic indexes.
- **Autonomy:** Supports real-time episodic memory updates as agents act.
- **Hardware:** Guides CXL/near-memory vector search accelerators.
- **Science:** Speeds up chemical/protein similarity search in billion-scale libraries.
- **Scalability:** Sustains low latency at $10^{10}+$ vector scale with live updates.

**7. Research directions**
Dynamic HNSW repair with provable connectivity, asymmetric MIPS reductions, and learned routing in vector graphs.

**8. Key references**
- Y. A. Malkov and D. A. Yashunin, "Efficient and Robust Approximate Nearest Neighbor Search Using Hierarchical Navigable Small World Graphs," *IEEE TPAMI*, 2020. https://ieeexplore.ieee.org/document/8594636
- A. Andoni, P. Indyk, T. Laarhoven, I. Razenshteyn, and L. Schmidt, "Practical and Optimal LSH for Angular Distance," *NeurIPS*, 2015. https://arxiv.org/abs/1509.02897

**9. Confidence and limitations**
High confidence; strong practical relevance to RAG and agentic memory.

---

---

### CS-013 — Exact vs. Approximate Sparse Tensor Contraction Complexity

**Discipline:** Computer Science  
**Subfield:** Algorithms & Data Structures  
**Problem Category:** Algorithmic limitation  
**Status:** OPEN  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Medium-term (2029–2032)  
**Priority Score:** 3.30 / 5.00 *(Cap: 3, Comp: 4, Energy: 4, Sci: 4, Auto: 2, Tract: 3, Verif: 3)*

**1. Fundamental question**
What are the optimal output-sensitive algorithms and fine-grained lower bounds for contracting arbitrary sparse tensors (and sparse-times-dense neural operators) across irregular sparsity patterns?

**2. Current state of knowledge**
Worst-case optimal join algorithms (AGM bound / Ngo–Porat–Ré–Rudra) revolutionized relational database joins and sparse tensor algebra (e.g., TACO compiler). However, in AI workloads—such as Mixture-of-Experts (MoE) routing, unstructured weight pruning, and graph neural networks—irregular dynamic sparsity often runs *slower* than dense GEMMs on GPUs unless structured (e.g., 2:4 sparsity) is enforced.

**3. Why is it unsolved?**
Irregular sparsity breaks coalesced memory access and tensor-core tiling, while optimal contraction ordering for arbitrary hypergraphs is $\mathsf{NP}$-hard.

**4. Why does it matter for AI?**
Sparsity (MoE, sparse attention, pruned weights, sparse activations) is the primary algorithmic path to decoupling model parameter count from FLOPs per token.

**5. Potential breakthrough**
Output-sensitive sparse tensor contraction algorithms co-designed with hardware-friendly block-sparse layouts that beat dense GEMMs even at moderate sparsity (50–75%).

**6. Potential AI impact**
- **Intelligence:** Enables much larger sparse capacity models (MoE/sparse networks) at fixed inference cost.
- **Compute:** Converts theoretical FLOP reductions into real wall-clock speedups.
- **Energy:** Avoids multiplying and moving zeros.
- **Memory:** Compresses weights and activations in HBM.
- **Autonomy:** Enables larger models on edge/robotic hardware.
- **Hardware:** Guides sparse tensor-core and dataflow architectures.
- **Science:** Accelerates tensor-network simulations in quantum physics and chemistry.
- **Scalability:** Decouples total knowledge capacity from per-token compute.

**7. Research directions**
Worst-case optimal sparse tensor compilers, dynamic load-balanced MoE kernels, and hardware-aware structured sparsity.

**8. Key references**
- F. Kjolstad, S. Kamil, S. Chou, D. Lugato, and S. Amarasinghe, "The Tensor Algebra Compiler," *OOPSLA*, 2017. https://dl.acm.org/doi/10.1145/3133901
- H. Q. Ngo, E. Porat, C. Ré, and A. Rudra, "Worst-Case Optimal Join Algorithms," *Journal of the ACM (JACM)*, 2018. https://dl.acm.org/doi/10.1145/3180143

**9. Confidence and limitations**
High confidence; bridging theoretical output-sensitive bounds with GPU memory coalescing remains the core gap.

---

---

### CS-014 — Online Learning with Delayed, Bandit, and Non-Stationary Feedback Regret Bounds

**Discipline:** Computer Science  
**Subfield:** Algorithms & Online Learning Theory  
**Problem Category:** Mathematical open problem  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 3.60 / 5.00 *(Cap: 4, Comp: 3, Energy: 3, Sci: 3, Auto: 5, Tract: 4, Verif: 3)*

**1. Fundamental question**
What are the minimax-optimal dynamic regret bounds for online learning and contextual bandits when feedback is simultaneously delayed, partial (bandit), non-stationary, and strategically influenced by the learner's own actions?

**2. Current state of knowledge**
Individual axes (delayed feedback, non-stationary dynamic regret, or contextual bandits) have well-characterized $O(\sqrt{T})$ or $O(T^{2/3})$ bounds, and recent work addresses performative prediction (Perdomo et al., ICML 2020). However, unifying delayed + non-stationary + performative bandit feedback in high-dimensional function approximation (like online RLHF or adaptive agent routing) lacks tight, computationally efficient algorithms.

**3. Why is it unsolved?**
When environments shift in response to the agent's policy (performative shift) while rewards arrive with variable delay, separating non-stationarity from delay-induced staleness without incurring exponential variance is mathematically challenging.

**4. Why does it matter for AI?**
Deployed AI agents, online RLHF systems, and adaptive LLM routers learn from delayed human/environment feedback in non-stationary real-world settings.

**5. Potential breakthrough**
Computationally efficient, parameter-free adaptive algorithms achieving optimal dynamic regret under delayed performative feedback.

**6. Potential AI impact**
- **Intelligence:** Enables safe, fast online adaptation after deployment.
- **Compute:** Improves sample efficiency of online RL and routing.
- **Energy:** Reduces wasted exploration rollouts.
- **Memory:** Online/streaming updates avoid storing massive replay buffers.
- **Autonomy:** Essential for agents operating continuously in shifting environments.
- **Hardware:** Indirect.
- **Science:** Accelerates adaptive experimental design and closed-loop lab automation.
- **Scalability:** Scales online learning to millions of concurrent user interactions.

**7. Research directions**
Performative reinforcement learning, parameter-free dynamic regret under arbitrary delays, and online LLM routing.

**8. Key references**
- J. Perdomo, T. Zrnic, C. Mendler-Dünner, and M. Hardt, "Performative Prediction," *ICML*, 2020. https://arxiv.org/abs/2002.06673
- E. Hazan, "Introduction to Online Convex Optimization," *Foundations and Trends in Optimization*, 2016. https://arxiv.org/abs/1909.05207

**9. Confidence and limitations**
High confidence; tractable progress expected in 2027–2028.

---

---

### CS-015 — Optimal Memory–Compute Trade-offs in Out-of-Core Graph and Tensor Processing

**Discipline:** Computer Science  
**Subfield:** Algorithms & External-Memory Data Structures  
**Problem Category:** Algorithmic limitation  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 3.60 / 5.00 *(Cap: 3, Comp: 4, Energy: 4, Sci: 3, Auto: 3, Tract: 5, Verif: 4)*

**1. Fundamental question**
What are the I/O-optimal scheduling, activation-rematerialization (checkpointing), and tensor-offloading algorithms across multi-tier memory hierarchies (SRAM, HBM, DRAM, NVMe) for arbitrary computation graphs?

**2. Current state of knowledge**
Griewank and Walther's Revolve algorithm solved optimal checkpointing for homogeneous linear chains, and FlashAttention (Dao et al., 2022) demonstrated massive speedups by tiling attention to avoid HBM I/O. However, finding I/O-optimal rematerialization and offloading schedules for arbitrary heterogeneous DAGs (e.g., multimodal/MoE models with dynamic control flow) across 3–4 memory tiers is $\mathsf{NP}$-hard and relies on heuristics.

**3. Why is it unsolved?**
Dynamic tensor shapes, asynchronous DMA overlap, and non-uniform bandwidths across SRAM/HBM/PCIe/NVMe create a combinatorial scheduling space where exact ILP solvers are too slow and local heuristics miss global reuse.

**4. Why does it matter for AI?**
Training and serving frontier models on limited GPU HBM requires orchestrating activation checkpointing, weight offloading, and KV-cache paging without stalling compute units.

**5. Potential breakthrough**
Near-optimal polynomial-time approximation algorithms or learned compiler passes for multi-tier tensor rematerialization and asynchronous prefetching.

**6. Potential AI impact**
- **Intelligence:** Allows training larger/longer-context models on fixed hardware.
- **Compute:** Eliminates GPU stalls caused by memory-hierarchy misses.
- **Energy:** Minimizes expensive off-chip DRAM/PCIe data movement.
- **Memory:** Maximizes effective model/context capacity per GB of HBM.
- **Autonomy:** Enables larger models on memory-limited edge/robotic platforms.
- **Hardware:** Guides optimal SRAM-to-HBM capacity ratios in future accelerators.
- **Science:** Enables larger-scale scientific simulations on single-node workstations.
- **Scalability:** Directly extends single-node and cluster memory scaling.

**7. Research directions**
I/O-complexity lower bounds for Transformer DAGs, compiler-automated rematerialization + offloading, and CXL-tiered memory scheduling.

**8. Key references**
- T. Dao, D. Y. Fu, S. Ermon, A. Rudra, and C. Ré, "FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness," *NeurIPS*, 2022. https://arxiv.org/abs/2205.14135
- A. Griewank and A. Walther, "Algorithm 799: Revolve: An Implementation of Checkpointing for the Reverse or Adjoint Mode of Computational Differentiation," *ACM TOMS*, 2000. https://dl.acm.org/doi/10.1145/347837.347846

**9. Confidence and limitations**
High confidence; highly tractable with immediate engineering and algorithmic payoff.

---

---

### CS-016 — Communication-Avoiding Distributed Training Across Geo-Distributed Islands

**Discipline:** Computer Science  
**Subfield:** Distributed & Parallel Computing  
**Problem Category:** Research opportunity  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** EMERGING  
**AI Relevance:** VERY HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 3.75 / 5.00 *(Cap: 4, Comp: 5, Energy: 4, Sci: 3, Auto: 3, Tract: 4, Verif: 3)*

**1. Fundamental question**
Can infrequent-synchronization distributed optimization algorithms match synchronous all-reduce scaling laws at 100B+ parameter scale across low-bandwidth, high-latency WAN interconnects without degrading convergence or downstream reasoning?

**2. Current state of knowledge**
DiLoCo (Douillard et al., 2023; arXiv:2311.08105) demonstrated that running hundreds of local AdamW steps per cluster "island" with an outer Nesterov momentum step reduces communication by $500\times$ on C4 without losing perplexity at sub-billion/billion-parameter scales. Follow-up work (OpenDiLoCo, Streaming DiLoCo, DeMo) extends this to multi-billion-parameter runs and gradient compression, yet theoretical convergence guarantees for non-convex Transformer pretraining at frontier scale ($10^{25}+$ FLOPs) remain incomplete.

**3. Why is it unsolved?**
Large local step counts $H$ cause model-replica drift on sharp loss-landscape directions, while outer-optimizer hyperparameters interact non-trivially with batch size, learning-rate warmup, and MoE load balancing.

**4. Why does it matter for AI?**
Single-datacenter power and InfiniBand/NVLink fabric limits are becoming hard physical bottlenecks. Geo-distributed training lets AI labs pool stranded renewable power and heterogeneous clusters globally.

**5. Potential breakthrough**
Adaptive, layer-wise or subspace-projected outer synchronization that achieves $1000\times$ communication reduction with provable equivalence to synchronous global-batch training at 100B+ scale.

**6. Potential AI impact**
- **Intelligence:** Unlocks larger frontier training runs by aggregating global compute.
- **Compute:** Removes monolithic single-cluster networking as a hard ceiling.
- **Energy:** Allows training to follow stranded or intermittent clean energy across regions.
- **Memory:** Compatible with model-parallel islands.
- **Autonomy:** Enables decentralized continual training across distributed fleets.
- **Hardware:** Reduces dependence on ultra-expensive all-to-all NVLink/InfiniBand fabrics.
- **Science:** Enables multi-institution consortia to jointly train open scientific foundation models.
- **Scalability:** Directly scales aggregate training FLOPs beyond single-site power limits.

**7. Research directions**
Streaming/pipelined DiLoCo, quantized/sparse pseudo-gradient outer updates, and adaptive synchronization intervals based on gradient-variance drift.

**8. Key references**
- A. Douillard et al., "DiLoCo: Distributed Low-Communication Training of Language Models," *arXiv preprint*, 2023. https://arxiv.org/abs/2311.08105
- B. McMahan et al., "Communication-Efficient Learning of Deep Networks from Decentralized Data," *AISTATS*, 2017. https://proceedings.mlr.press/v54/mcmahan17a.html

**9. Confidence and limitations**
High confidence; scaling behavior above 100B parameters with MoE routing remains actively tested.

---

---

### CS-017 — Asynchronous and Straggler-Resilient Decentralized Optimization Under Staleness

**Discipline:** Computer Science  
**Subfield:** Distributed & Parallel Computing  
**Problem Category:** Algorithmic limitation  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 3.10 / 5.00 *(Cap: 3, Comp: 4, Energy: 3, Sci: 2, Auto: 3, Tract: 4, Verif: 3)*

**1. Fundamental question**
How can asynchronous distributed optimization achieve optimal wall-clock convergence rates in heterogeneous clusters with arbitrary stragglers, node churn, and unbounded gradient staleness?

**2. Current state of knowledge**
Asynchronous SGD (Hogwild!, Recht et al., 2011) and delay-adaptive variants (e.g., Koloskova et al., ICML 2022) establish convergence bounds under bounded or average delay assumptions. However, modern RLHF / post-training pipelines (where rollout generation lengths vary by $10\times$–$100\times$) and heterogeneous volunteer/spot clusters suffer from severe tail-latency stragglers that stall synchronous barriers.

**3. Why is it unsolved?**
Stale gradients introduce implicit momentum bias and instability when step sizes are large or curvature is high, while dropping stragglers biases the training distribution toward shorter/easier samples.

**4. Why does it matter for AI?**
Long-horizon RL for reasoning models (generating variable-length CoT rollouts) is heavily bottlenecked by straggler trajectories waiting at synchronous policy-update barriers.

**5. Potential breakthrough**
Delay-compensated, importance-reweighted asynchronous policy/gradient updates that eliminate straggler idle time without bias toward short rollouts.

**6. Potential AI impact**
- **Intelligence:** Speeds up RL post-training for reasoning and coding models.
- **Compute:** Recovers 30–60% of cluster utilization lost to straggler bubbles.
- **Energy:** Eliminates idle GPU power draw during barrier waits.
- **Memory:** Asynchronous off-policy buffers require careful KV/trajectory memory bounds.
- **Autonomy:** Essential for asynchronous multi-robot or decentralized agent learning.
- **Hardware:** Enables mixing heterogeneous GPU/accelerator generations in one pool.
- **Science:** Accelerates asynchronous simulation-based inference.
- **Scalability:** Keeps cluster efficiency high as worker counts and rollout lengths grow.

**7. Research directions**
Delay-adaptive Adam/Muon variants, unbiased straggler-aware RL batching, and elastic fault-tolerant training protocols.

**8. Key references**
- A. Koloskova, S. U. Stich, and M. Jaggi, "Sharper Convergence Guarantees for Asynchronous SGD for Distributed and Federated Learning," *NeurIPS*, 2022. https://arxiv.org/abs/2206.08307
- B. Recht, C. Re, S. Wright, and F. Niu, "Hogwild!: A Lock-Free Approach to Parallelizing Stochastic Gradient Descent," *NeurIPS*, 2011. https://proceedings.neurips.cc/paper/2011/hash/218a0aefd1d1a4be65601cc6ddc1520e-Abstract.html

**9. Confidence and limitations**
High confidence; immediate payoff in RL reasoning post-training and elastic spot clusters.

---

---

### CS-018 — Byzantine-Resilient Decentralized Learning vs. Statistical Heterogeneity

**Discipline:** Computer Science  
**Subfield:** Distributed & Parallel Computing  
**Problem Category:** Mathematical open problem  
**Status:** OPEN  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** MODERATE  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Medium-term (2029–2032)  
**Priority Score:** 3.05 / 5.00 *(Cap: 3, Comp: 3, Energy: 2, Sci: 2, Auto: 4, Tract: 3, Verif: 5)*

**1. Fundamental question**
What are the information-theoretic limits of Byzantine-resilient distributed optimization when honest workers hold statistically heterogeneous (non-IID) data?

**2. Current state of knowledge**
Robust aggregation rules (Krum, Coordinate-wise Median, Bucketing + Centered Clipping by Karimireddy et al., ICML 2021) achieve optimal convergence under IID data when fewer than $f < n/2$ workers are Byzantine. However, under non-IID data, benign minority gradients look indistinguishable from adversarial outliers, enabling "sybil/data-poisoning" attacks or causing robust aggregators to silence valid minority distributions.

**3. Why is it unsolved?**
Without shared reference data or cryptographic proofs of computation, distinguishing genuine statistical heterogeneity from coordinated Byzantine manipulation is information-theoretically impossible beyond a noise-to-heterogeneity threshold.

**4. Why does it matter for AI?**
Decentralized training, federated foundation-model fine-tuning, and multi-agent swarm learning cannot trust all participants not to inject backdoors, poison gradients, or free-ride.

**5. Potential breakthrough**
Combining lightweight cryptographic/TEE attestation or zero-knowledge gradient proofs with robust non-IID aggregation to separate compute integrity from data heterogeneity.

**6. Potential AI impact**
- **Intelligence:** Enables safe collaborative training on diverse, private real-world datasets.
- **Compute:** Unlocks untrusted/permissionless compute pools.
- **Energy:** Indirect.
- **Memory:** Indirect.
- **Autonomy:** Protects multi-agent swarms against compromised peers.
- **Hardware:** Leverages confidential-computing GPU TEEs.
- **Science:** Enables cross-hospital/cross-lab biomedical model training without centralizing data.
- **Scalability:** Allows open-participation training networks.

**7. Research directions**
Non-IID Byzantine robustness bounds, TEE-assisted gradient verification, and backdoor-resilient federated fine-tuning.

**8. Key references**
- S. P. Karimireddy, L. He, and M. Jaggi, "Learning from History for Byzantine Robust Optimization," *ICML*, 2021. https://arxiv.org/abs/2012.10333
- P. Blanchard, E. M. El Mhamdi, R. Guerraoui, and J. Stainer, "Machine Learning with Adversaries: Byzantine Tolerant Gradient Descent," *NeurIPS*, 2017. https://proceedings.neurips.cc/paper/2017/hash/f4b9ec30ad9f68f89b29639786cb62ef-Abstract.html

**9. Confidence and limitations**
High confidence; purely algorithmic solutions face hard statistical-impossibility limits without hardware/cryptographic trust anchors.

---

---

### CS-019 — Consensus–Throughput Trade-offs in Decentralized AI Compute & Verification Markets

**Discipline:** Computer Science  
**Subfield:** Distributed Computing & Fault-Tolerant Consensus  
**Problem Category:** Engineering bottleneck  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** EMERGING  
**AI Relevance:** MODERATE  
**Evidence Quality:** MEDIUM  
**Timeline Outlook:** Medium-term (2029–2032)  
**Priority Score:** 2.90 / 5.00 *(Cap: 2, Comp: 3, Energy: 3, Sci: 2, Auto: 4, Tract: 3, Verif: 4)*

**1. Fundamental question**
Can Byzantine Fault Tolerant (BFT) consensus and verifiable-compute protocols verify non-deterministic floating-point AI inference and training at high throughput without $O(n)$ redundant re-execution?

**2. Current state of knowledge**
Modern DAG-based BFT protocols (Bullshark, Mysticeti) achieve sub-second finality and high transaction throughput for small state transitions, while ZK-ML (ezkl, RISC Zero) and optimistic fraud-proof systems attempt to verify neural network execution. Yet ZK proofs for a single LLM forward pass remain $10^4\times$–$10^6\times$ slower than native execution, and floating-point non-determinism across GPU architectures breaks bit-exact replication.

**3. Why is it unsolved?**
Cryptographic proof systems operate over finite fields rather than IEEE-754/BF16 floating-point arithmetic, and optimistic verification requires deterministic execution traces across heterogeneous hardware.

**4. Why does it matter for AI?**
Decentralized inference marketplaces, auditable AI-agent actions, and verifiable compute accounting require low-overhead proof that a model actually ran the claimed weights and prompt.

**5. Potential breakthrough**
Sampling-based statistical/cryptographic verification (e.g., Proof-of-Sampling / verifiable intermediate activation commitments) with $<5\%$ overhead and deterministic quantized kernels.

**6. Potential AI impact**
- **Intelligence:** Indirect.
- **Compute:** Reduces redundant verification overhead in decentralized compute networks.
- **Energy:** Avoids wasteful $k$-way replication or heavy ZK proving.
- **Memory:** Compact Merkle/polynomial commitments for activation checkpoints.
- **Autonomy:** Enables trustless agent-to-agent service procurement.
- **Hardware:** Motivates deterministic-reduction and ZK-friendly accelerator instructions.
- **Science:** Supports reproducible, auditable computational science pipelines.
- **Scalability:** Scales decentralized AI serving networks.

**7. Research directions**
Optimistic ML fraud proofs, deterministic quantized inference, and sampling-based verifiable inference.

**8. Key references**
- M. Yin, D. Malkhi, M. K. Reiter, G. G. Gueta, and I. Abraham, "HotStuff: BFT Consensus with Linearity and Responsiveness," *PODC*, 2019. https://dl.acm.org/doi/10.1145/3293611.3331591
- S. Garg, A. Goel, S. Jha, S. Mahloujifar, M. Mahmoody, G.-V. Policharla, and M. Wang, "Experimenting with Zero-Knowledge Proofs of Training," *CCS*, 2023. https://dl.acm.org/doi/10.1145/3576915.3623179

**9. Confidence and limitations**
Medium-high confidence; ZK-ML overhead numbers are rapidly evolving, so exact slowdowns vary by model size.

---

---

### CS-020 — Fine-Grained Overlap of Collectives with Tensor and Pipeline Parallelism

**Discipline:** Computer Science  
**Subfield:** Distributed & Parallel Computing  
**Problem Category:** Engineering bottleneck  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** VERY HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 3.45 / 5.00 *(Cap: 3, Comp: 5, Energy: 4, Sci: 2, Auto: 2, Tract: 5, Verif: 4)*

**1. Fundamental question**
How can we systematically co-schedule fine-grained communication collectives (All-Reduce, All-Gather, All-to-All) with GEMM/attention compute kernels to eliminate exposed communication bubbles in 3D/MoE parallelism?

**2. Current state of knowledge**
Megatron-LM and ZeroBubble pipeline schedules reduce pipeline bubbles, and vendor libraries (e.g., Triton-distributed, Flux, DeepEP) fuse GEMM with communication at the SM/warp level. Yet dynamic MoE token routing creates unpredictable, skewed All-to-All traffic that breaks static overlap schedules and causes severe straggler stalls across thousands of GPUs.

**3. Why is it unsolved?**
Compute and communication contend for shared SM, L2, and PCIe/NVLink resources, and dynamic MoE routing sizes are only known at runtime after the gating layer executes.

**4. Why does it matter for AI?**
At 10,000+ GPU scale, exposed communication and pipeline bubbles routinely consume 20–50% of cluster wall-clock time and power.

**5. Potential breakthrough**
Compiler-synthesized, warp-specialized compute-communication fused kernels with dynamic load-balanced MoE token dispatch that keep tensor cores $>85\%$ utilized.

**6. Potential AI impact**
- **Intelligence:** Enables larger models and faster training iterations per dollar.
- **Compute:** Recovers massive wasted FLOPs in multi-node training and MoE serving.
- **Energy:** Cuts cluster-wide energy per token by eliminating idle wait states.
- **Memory:** Reduces peak activation buffering needed for overlap.
- **Autonomy:** Indirect.
- **Hardware:** Drives hardware-managed collective engines and RDMA-from-register support.
- **Science:** Accelerates large-scale distributed scientific ML.
- **Scalability:** Directly governs weak and strong scaling efficiency past $10^4$ accelerators.

**7. Research directions**
Warp-specialized fused GEMM+NVSHMEM kernels, adaptive MoE capacity/routing balancing, and automated 4D/5D parallelism planners.

**8. Key references**
- M. Shoeybi et al., "Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism," *arXiv preprint*, 2019. https://arxiv.org/abs/1909.08053
- W. Fedus, B. Zoph, and N. Shazeer, "Switch Transformers: Scaling to Trillion Parameter Models with Simple and Efficient Sparsity," *JMLR*, 2022. https://jmlr.org/papers/v23/21-0998.html

**9. Confidence and limitations**
High confidence; immediate, high-tractability systems impact.

---

---

### CS-021 — Breaking the AI Memory Wall (Compute-to-Bandwidth Divergence)

**Discipline:** Computer Science  
**Subfield:** Computer Architecture & Memory Hierarchy  
**Problem Category:** Engineering bottleneck  
**Status:** ENGINEERING BOTTLENECK  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** CRITICAL  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Medium-term (2029–2032)  
**Priority Score:** 4.40 / 5.00 *(Cap: 5, Comp: 5, Energy: 5, Sci: 4, Auto: 4, Tract: 3, Verif: 4)*

**1. Fundamental question**
How can computer architecture and algorithm-hardware co-design overcome the widening divergence between accelerator peak FLOPs ($3\times$ every 2 years) and DRAM/interconnect bandwidth ($1.4\times$–$1.6\times$ every 2 years)?

**2. Current state of knowledge**
Gholami et al. (IEEE Micro 2024; arXiv:2403.14123) quantified how autoregressive LLM decoding is severely memory-bandwidth bound, leaving $>90\%$ of GPU tensor-core FLOPs idle during single-batch generation. Techniques like FlashAttention, PagedAttention (vLLM), GQA/MLA, and speculative decoding (Leviathan et al., ICML 2023) mitigate the wall algorithmically, while HBM3e/HBM4 and SRAM-heavy wafer-scale chips push physical bandwidth, yet the fundamental arithmetic-intensity gap continues to widen.

**3. Why is it unsolved?**
Off-chip DRAM pin density, shoreline bandwidth, and signaling energy scale far more slowly than transistor logic density, while autoregressive token generation has inherently low arithmetic intensity ($O(1)$ reuse per weight byte).

**4. Why does it matter for AI?**
The Memory Wall is the single largest determinant of AI inference latency, serving cost, and datacenter energy consumption.

**5. Potential breakthrough**
Co-designing high-arithmetic-intensity architectures (multi-token prediction, speculative/diffusion decoding, low-bit weights) with 3D-stacked logic-on-memory and massive on-chip SRAM hierarchies.

**6. Potential AI impact**
- **Intelligence:** Enables faster test-time search and deeper reasoning per second.
- **Compute:** Unlocks stranded tensor-core FLOPs during inference.
- **Energy:** Off-chip DRAM access costs $\sim 100\times$ more energy than an FP16 MAC; reducing it slashes AI energy.
- **Memory:** Drives hierarchical SRAM/HBM/CXL memory systems.
- **Autonomy:** Enables real-time low-latency embodied and interactive agents.
- **Hardware:** Redefines accelerator architecture priorities from peak FLOPs to bytes/sec and pJ/bit.
- **Science:** Accelerates memory-bound PDE, CFD, and molecular dynamics solvers.
- **Scalability:** Sustains cost-effective serving as model sizes and context lengths grow.

**7. Research directions**
3D-stacked HBM-logic integration, SRAM-centric dataflow architectures, and algorithmic arithmetic-intensity amplification.

**8. Key references**
- A. Gholami, Z. Yao, S. Kim, C. Hooper, M. W. Mahoney, and K. Keutzer, "AI and Memory Wall," *IEEE Micro*, 2024. https://arxiv.org/abs/2403.14123
- Y. Leviathan, M. Kalman, and Y. Matias, "Fast Inference from Transformers via Speculative Decoding," *ICML*, 2023. https://arxiv.org/abs/2211.17192

**9. Confidence and limitations**
High confidence; well-documented physical and architectural bottleneck.

---

---

### CS-022 — Programming Models and Compilers for Near-Memory and Processing-in-Memory (PIM)

**Discipline:** Computer Science  
**Subfield:** Computer Architecture & Compilers  
**Problem Category:** Engineering bottleneck  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** EMERGING  
**AI Relevance:** VERY HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Medium-term (2029–2032)  
**Priority Score:** 3.60 / 5.00 *(Cap: 3, Comp: 5, Energy: 5, Sci: 3, Auto: 3, Tract: 3, Verif: 3)*

**1. Fundamental question**
What unified programming abstractions, memory-consistency models, and compiler stacks can transparently map tensor and graph workloads onto heterogeneous Processing-in-Memory (PIM) and Near-Memory Processing (NMP) substrates?

**2. Current state of knowledge**
Commercial prototypes (Samsung HBM-PIM, SK hynix AiM, UPMEM) and academic analog/digital SRAM-PIM macros demonstrate $5\times$–$20\times$ energy and bandwidth gains for GEMV and KV-cache attention. However, each PIM device exposes bespoke ISA constraints, limited local registers, no inter-bank coherence, and severe data-layout rigidity, forcing developers to write hand-tuned assembly.

**3. Why is it unsolved?**
PIM breaks the shared-memory von Neumann abstraction: data placement dictates where computation happens, inter-bank communication is expensive, and host-PIM cache coherence adds prohibitive overhead.

**4. Why does it matter for AI?**
LLM decoding (GEMV) and RAG vector similarity search are ideal PIM workloads; without usable compiler abstractions, PIM hardware cannot achieve mainstream adoption.

**5. Potential breakthrough**
MLIR-based layout-and-placement-aware compilers that automatically partition Transformer layers between host tensor cores (compute-bound prefill) and HBM-PIM banks (bandwidth-bound decode/KV).

**6. Potential AI impact**
- **Intelligence:** Indirect; enables much higher tokens/sec for test-time reasoning.
- **Compute:** Offloads low-arithmetic-intensity GEMV from expensive GPU SMs.
- **Energy:** Dramatically cuts data-movement energy in memory-bound inference.
- **Memory:** Turns passive DRAM/HBM capacity into active compute bandwidth.
- **Autonomy:** Enables ultra-low-power edge inference for robotics and wearables.
- **Hardware:** Crucial software enabler for commercial HBM-PIM/CXL-PIM adoption.
- **Science:** Accelerates sparse matrix-vector and graph analytics.
- **Scalability:** Scales aggregate memory bandwidth linearly with memory capacity.

**7. Research directions**
MLIR dialects for PIM data layout, hybrid GPU+PIM runtime scheduling, and analog-PIM noise-aware compilation.

**8. Key references**
- O. Mutlu, S. Ghose, J. Gómez-Luna, and R. Ausavarungnirun, "A Modern Primer on Processing in Memory," *Emerging Computing: From Devices to Systems (Springer)* / *arXiv preprint*, 2020. https://arxiv.org/abs/2012.03112
- S. Lee et al., "Hardware Architecture and Software Stack for PIM Based on Commercial DRAM Technology," *ISCA*, 2021. https://ieeexplore.ieee.org/document/9499894

**9. Confidence and limitations**
High confidence; software/compiler maturity lags hardware prototypes.

---

---

### CS-023 — Systolic Array and Spatial Dataflow Compilation for Dynamic/Sparse Workloads

**Discipline:** Computer Science  
**Subfield:** Computer Architecture & Compilers  
**Problem Category:** Algorithmic limitation  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** VERY HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 3.75 / 5.00 *(Cap: 4, Comp: 5, Energy: 4, Sci: 3, Auto: 3, Tract: 4, Verif: 3)*

**1. Fundamental question**
How can spatial dataflow compilers (for systolic arrays, CGRAs, TPUs, and wafer-scale engines) efficiently map dynamic-shape, data-dependent control flow and irregular sparsity without incurring runtime reconfiguration stalls?

**2. Current state of knowledge**
Polyhedral compilation (MLIR/Affine, Halide, TVM) excels at static dense tensor loops on systolic arrays. Yet modern AI models rely heavily on dynamic sequence lengths, speculative decoding trees, adaptive early exiting, and MoE dynamic routing—causing severe underutilization or recompilation overhead on rigid spatial fabrics.

**3. Why is it unsolved?**
Spatial architectures rely on static compile-time routing and systolic timing; dynamic sparsity and variable loop bounds break static polyhedral schedules and cause bank/NoC conflicts.

**4. Why does it matter for AI?**
TPUs, custom AI ASICs, and spatial dataflow chips offer superior perf/Watt over GPUs on static dense workloads, but risk obsolescence if they cannot efficiently execute dynamic agentic, sparse, and test-time-compute models.

**5. Potential breakthrough**
Dynamic-capable spatial dataflow IRs combining elastic stream-dataflow primitives with fast speculative/predicated execution for MoE and sparse attention.

**6. Potential AI impact**
- **Intelligence:** Allows adaptive/sparse reasoning architectures to run efficiently on ASICs.
- **Compute:** Improves ASIC utilization on dynamic workloads from <30% toward >75%.
- **Energy:** Preserves spatial-dataflow energy efficiency on modern dynamic models.
- **Memory:** Minimizes intermediate SRAM spill/fill buffers.
- **Autonomy:** Supports dynamic-compute-budget edge ASICs.
- **Hardware:** Guides next-generation elastic CGRA/TPU microarchitectures.
- **Science:** Accelerates adaptive-mesh and sparse scientific kernels on dataflow chips.
- **Scalability:** Unlocks ASIC scaling for non-uniform frontier models.

**7. Research directions**
Stream-dataflow ISAs, dynamic MoE spatial mapping, and MLIR abstractions for elastic spatial fabrics.

**8. Key references**
- N. P. Jouppi et al., "TPU v4: An Optically Reconfigurable Supercomputer for Machine Learning with Hardware Support for Embeddings," *ISCA*, 2023. https://dl.acm.org/doi/10.1145/3579371.3589350
- C. Lattner et al., "MLIR: Scaling Compiler Infrastructure for Domain Specific Computation," *CGO*, 2021. https://ieeexplore.ieee.org/document/9370308

**9. Confidence and limitations**
High confidence; critical bridge between ASIC hardware and dynamic AI algorithms.

---

---

### CS-024 — Wafer-Scale and 3D-Stacked Thermal-Aware Interconnect Topology & Routing

**Discipline:** Computer Science  
**Subfield:** Computer Architecture  
**Problem Category:** Engineering bottleneck  
**Status:** ENGINEERING BOTTLENECK  
**Research Maturity:** EMERGING  
**AI Relevance:** HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Medium-term (2029–2032)  
**Priority Score:** 3.30 / 5.00 *(Cap: 3, Comp: 5, Energy: 4, Sci: 3, Auto: 2, Tract: 3, Verif: 3)*

**1. Fundamental question**
What on-package, wafer-scale, and 3D-stacked interconnect topologies, fault-tolerant routing algorithms, and thermal-aware placement strategies maximize bisection bandwidth per watt for trillion-parameter AI clusters?

**2. Current state of knowledge**
Cerebras wafer-scale engines (WSE-3) and chiplet/co-packaged optics (NVLink, UCIe) demonstrate orders-of-magnitude higher on-wafer/on-package bandwidth than board-level PCB links. However, yield defects on wafer-scale dies require dynamic fault-tolerant NoC routing, and 3D-stacked logic+HBM faces severe thermal density limits that throttle clock frequencies and reliability.

**3. Why is it unsolved?**
Co-optimizing 3D thermal dissipation, defect-tolerant deadlock-free routing, and AI collective traffic patterns (All-Reduce, All-to-All) across millions of cores is an intractable multi-physics + combinatorial design problem.

**4. Why does it matter for AI?**
Scaling beyond reticle limits is essential to keep massive model weights and activations within low-energy, high-bandwidth domains.

**5. Potential breakthrough**
Automated thermal- and defect-aware NoC topology synthesis paired with AI-workload-specific optical/3D-vertical collective routing.

**6. Potential AI impact**
- **Intelligence:** Enables ultra-fast single-chip/wafer inference for massive models.
- **Compute:** Sustains high clock/utilization without thermal throttling.
- **Energy:** Replaces power-hungry off-package SerDes with short vertical/on-wafer links.
- **Memory:** Brings gigabytes of SRAM or terabytes of 3D DRAM directly adjacent to compute.
- **Autonomy:** Indirect.
- **Hardware:** Directly shapes next-gen wafer-scale and 3D-IC AI accelerators.
- **Science:** Accelerates tightly coupled multi-physics simulations.
- **Scalability:** Overcomes the reticle-size limit on single-substrate AI compute.

**7. Research directions**
Deadlock-free defect-tolerant wafer routing, co-packaged silicon photonics topologies, and thermal-aware 3D tensor placement.

**8. Key references**
- S. Lie, "Cerebras Architecture Deep Dive: First Look Inside the Hardware/Software Co-Design for Deep Learning," *IEEE Micro*, 2023. https://ieeexplore.ieee.org/document/10106020
- W. J. Dally and B. Towles, *Principles and Practices of Interconnection Networks*, Morgan Kaufmann, 2004. https://www.sciencedirect.com/book/9780122007514/principles-and-practices-of-interconnection-networks

**9. Confidence and limitations**
High confidence; tightly coupled with physical packaging and thermal engineering.

---

---

### CS-025 — Deterministic Hardware/Software Co-Design for Reproducible Low-Precision Reductions

**Discipline:** Computer Science  
**Subfield:** Computer Architecture & Numerical Computing  
**Problem Category:** Engineering bottleneck  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 3.30 / 5.00 *(Cap: 3, Comp: 3, Energy: 2, Sci: 4, Auto: 3, Tract: 4, Verif: 5)*

**1. Fundamental question**
Can we achieve bit-exact deterministic floating-point reductions (FP16/BF16/FP8/FP4) across parallel GPU/TPU threads and varying batch sizes with negligible (<2%) throughput overhead?

**2. Current state of knowledge**
Floating-point addition is non-associative, so parallel reductions in cuBLAS/FlashAttention/All-Reduce vary with thread scheduling and batching. Enabling deterministic kernels today typically incurs 15–50% slowdowns. Meanwhile, super-accumulators (Kulisch) or fixed-point/posit exact accumulation in hardware exist in theory but are absent from mainstream tensor cores.

**3. Why is it unsolved?**
High-throughput tensor cores rely on asynchronous warp-level tree reductions and dynamic atomic adds for speed; enforcing fixed reduction trees constrains scheduling and hurts occupancy.

**4. Why does it matter for AI?**
Non-determinism plagues RL policy-gradient stability, complicates debugging of frontier training instabilities, breaks bit-exact scientific reproducibility, and undermines verifiable/auditable AI inference.

**5. Potential breakthrough**
Hardware-supported deterministic segmented/Kulisch accumulators or compiler-enforced fixed-tree reductions with <2% overhead.

**6. Potential AI impact**
- **Intelligence:** Stabilizes sensitive RL and low-precision training runs.
- **Compute:** Eliminates costly re-runs caused by irreproducible divergence.
- **Energy:** Indirect.
- **Memory:** Minimal impact.
- **Autonomy:** Ensures reproducible, auditable agent decisions in safety-critical domains.
- **Hardware:** Motivates deterministic reduction units in future tensor cores.
- **Science:** Restores bit-exact reproducibility to AI-driven scientific computing.
- **Scalability:** Simplifies debugging across 10,000+ chip runs.

**7. Research directions**
Low-overhead deterministic All-Reduce/GEMM kernels, hardware Kulisch/exact accumulators, and batch-invariant attention reductions.

**8. Key references**
- D. Goldberg, "What Every Computer Scientist Should Know About Floating-Point Arithmetic," *ACM Computing Surveys*, 1991. https://dl.acm.org/doi/10.1145/103162.103163
- P. Micikevicius et al., "FP8 Formats for Deep Learning," *arXiv preprint*, 2022. https://arxiv.org/abs/2209.05433

**9. Confidence and limitations**
High confidence; highly tractable in software/hardware co-design.

---

---

### CS-026 — Neural-Symbolic Automated Theorem Proving at Research-Mathematics Scale

**Discipline:** Computer Science  
**Subfield:** Programming Languages, Formal Verification & AI  
**Problem Category:** Scientific open problem  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** EMERGING  
**AI Relevance:** CRITICAL  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 4.00 / 5.00 *(Cap: 5, Comp: 3, Energy: 2, Sci: 5, Auto: 4, Tract: 4, Verif: 5)*

**1. Fundamental question**
Can neural-symbolic theorem provers scale beyond competition-math (IMO/Putnam) to autonomously formalize, conjecture, and prove open research-level theorems in proof assistants like Lean 4, Isabelle, and Coq?

**2. Current state of knowledge**
AlphaProof (DeepMind, *Nature* 2025) achieved IMO silver-medal-level formal reasoning in Lean 4 via RL + Gemini, and open models like DeepSeek-Prover-V2 (2025; arXiv:2504.21801) reached 88.9% on MiniF2F-test via subgoal decomposition RL. However, research mathematics requires inventing new definitions, navigating huge library dependencies (Mathlib), and bridging informal intuition with rigid type-theoretic tactics—where current provers still struggle.

**3. Why is it unsolved?**
Formal proof search suffers from extreme branching factors, sparse rewards, scarce research-level formal training data, and the difficulty of automated *lemma/abstraction invention*.

**4. Why does it matter for AI?**
Formal proof checkers provide an *infinite, zero-hallucination verifier* for self-play RL, enabling superhuman mathematical, algorithmic, and software-verification capabilities.

**5. Potential breakthrough**
Hierarchical subgoal-and-abstraction-inventing provers that autonomously build reusable formal libraries and verify complex software/math theorems end-to-end.

**6. Potential AI impact**
- **Intelligence:** Establishes a verified self-play engine for abstract reasoning.
- **Compute:** Proof-search compute directly converts into verified mathematical/software artifacts.
- **Energy:** Indirect.
- **Memory:** Requires fast semantic retrieval over million-lemma formal libraries.
- **Autonomy:** Enables self-verifying coding and reasoning agents.
- **Hardware:** Enables formal verification of hardware/chip designs.
- **Science:** Accelerates pure mathematics, theoretical CS, and verified scientific computing.
- **Scalability:** Scales reasoning reliably via kernel-checked verification.

**7. Research directions**
Autoformalization of research papers, hierarchical lemma synthesis, and RL with Lean 4 kernel feedback.

**8. Key references**
- Z. Z. Ren et al., "DeepSeek-Prover-V2: Advancing Formal Mathematical Reasoning via Reinforcement Learning for Subgoal Decomposition," *arXiv preprint*, 2025. https://arxiv.org/abs/2504.21801
- L. de Moura and S. Ullrich, "The Lean 4 Theorem Prover and Programming Language," *CADE*, 2021. https://link.springer.com/chapter/10.1007/978-3-030-79876-5_37

**9. Confidence and limitations**
High confidence; rapid progress observed in 2024–2026, though research-level abstraction invention remains hard.

---

---

### CS-027 — Scalable Formal Verification of Large Neural Networks and Learned Controllers

**Discipline:** Computer Science  
**Subfield:** Formal Verification & AI Safety  
**Problem Category:** Algorithmic limitation  
**Status:** OPEN  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** VERY HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Medium-term (2029–2032)  
**Priority Score:** 3.20 / 5.00 *(Cap: 3, Comp: 2, Energy: 2, Sci: 3, Auto: 5, Tract: 3, Verif: 5)*

**1. Fundamental question**
Can formal verification methods (bound propagation, SMT, SDP, Branch-and-Bound) scale from million-parameter perception/control networks to billion-parameter Transformers and closed-loop learned cyber-physical controllers?

**2. Current state of knowledge**
$\alpha,\beta$-CROWN (Wang et al., NeurIPS 2021; Zhang et al., NeurIPS 2022) dominates VNN-COMP using GPU-accelerated bound propagation and cutting planes, verifying networks up to tens of millions of parameters on $\ell_p$ robustness. However, complete verification is $\mathsf{NP}$-complete (Katz et al., CAV 2017), and verifying non-linear attention layers, autoregressive loops, or semantic safety properties (not just $\ell_p$ balls) remains intractable at LLM scale.

**3. Why is it unsolved?**
Non-convexity of ReLU/softmax/attention, exponential Branch-and-Bound blowup with depth/width, and the lack of formal mathematical specifications for high-level semantic safety properties.

**4. Why does it matter for AI?**
Deploying autonomous vehicles, robotics, medical AI, and critical-infrastructure controllers requires provable safety invariants—not merely empirical test-set accuracy.

**5. Potential breakthrough**
Certified-by-construction architectures (e.g., Lipschitz-bounded / convex-relaxation-friendly layers) combined with compositional assume-guarantee verification for closed-loop learned controllers.

**6. Potential AI impact**
- **Intelligence:** Indirect; constrains models to verifiable representations.
- **Compute:** Verification currently requires orders of magnitude more compute than inference.
- **Energy:** Indirect.
- **Memory:** Tight bound propagation requires storing intermediate relaxation coefficients.
- **Autonomy:** Essential gatekeeper for safety-critical physical and digital autonomy.
- **Hardware:** Indirect.
- **Science:** Enables certified AI controllers in fusion, aerospace, and robotics.
- **Scalability:** Currently fails to scale past ~$10^7$ parameters for tight bounds.

**7. Research directions**
Verification-friendly neural architectures, compositional reachability for closed-loop RL controllers, and probabilistic/PAC-style formal guarantees for LLMs.

**8. Key references**
- S. Wang et al., "Beta-CROWN: Efficient Bound Propagation with Per-neuron Split Constraints for Neural Network Robustness Verification," *NeurIPS*, 2021. https://arxiv.org/abs/2103.06624
- G. Katz, C. Barrett, D. L. Dill, K. Julian, and M. J. Kochenderfer, "Reluplex: An Efficient SMT Solver for Verifying Deep Neural Networks," *CAV*, 2017. https://arxiv.org/abs/1702.01135

**9. Confidence and limitations**
High confidence; exact worst-case verification at LLM scale is likely impossible without architectural/compositional changes.

---

---

### CS-028 — Multi-Level Superoptimization and Equivalence Checking for Heterogeneous AI Accelerators

**Discipline:** Computer Science  
**Subfield:** Programming Languages, Compilers & Synthesis  
**Problem Category:** Research opportunity  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** EMERGING  
**AI Relevance:** VERY HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 3.90 / 5.00 *(Cap: 3, Comp: 5, Energy: 5, Sci: 3, Auto: 3, Tract: 4, Verif: 5)*

**1. Fundamental question**
Can automated superoptimizers jointly search across algebraic graph rewrites, thread-block tiling, and low-level hardware ISA instructions with formal/probabilistic equivalence guarantees to outperform hand-written vendor libraries (cuBLAS/cuDNN/FlashAttention)?

**2. Current state of knowledge**
Mirage (Wu et al., OSDI 2025; arXiv:2405.05751) introduced $\mu$Graphs to jointly superoptimize across kernel, thread-block, and thread levels with abstraction-based pruning and probabilistic equivalence verification, achieving up to $3.5\times$ speedups over existing frameworks. Yet scaling superoptimization to diverse non-NVIDIA accelerators (TPUs, AMD, custom ASICs), dynamic shapes, and floating-point precision tolerance remains open.

**3. Why is it unsolved?**
The joint search space of algebraic identities + memory-hierarchy schedules + ISA intrinsics is astronomical, and floating-point non-associativity makes exact equivalence checking undecidable/intractable without bounded-error semantics.

**4. Why does it matter for AI?**
Hand-writing CUDA/Triton kernels for every new attention variant and chip generation is a massive human engineering bottleneck that locks the ecosystem into a single vendor's software stack.

**5. Potential breakthrough**
LLM-guided + formal-superoptimizer hybrids that synthesize provably equivalent, near-hardware-optimal kernels for arbitrary new operators and accelerators in minutes.

**6. Potential AI impact**
- **Intelligence:** Lets researchers invent novel architectures without waiting months for custom kernels.
- **Compute:** Extracts $1.5\times$–$3.5\times$ real speedups from existing silicon.
- **Energy:** Higher kernel efficiency directly cuts datacenter energy per token.
- **Memory:** Discovers non-obvious operator fusions that eliminate HBM round-trips.
- **Autonomy:** Indirect.
- **Hardware:** Breaks vendor software moats, accelerating heterogeneous AI hardware adoption.
- **Science:** Speeds up custom scientific tensor kernels.
- **Scalability:** Scales compiler optimization across rapidly multiplying accelerator targets.

**7. Research directions**
Equality saturation (e-graphs) for tensor algebra, bounded-error floating-point equivalence checking, and LLM+superoptimizer co-search.

**8. Key references**
- M. Wu et al., "Mirage: A Multi-Level Superoptimizer for Tensor Programs," *OSDI 2025* / *arXiv preprint*, 2024. https://arxiv.org/abs/2405.05751
- T. Chen et al., "TVM: An Automated End-to-End Optimizing Compiler for Deep Learning," *OSDI*, 2018. https://www.usenix.org/conference/osdi18/presentation/chen

**9. Confidence and limitations**
High confidence; very high near-term tractability and impact.

---

---

### CS-029 — Automated Synthesis of Provably Safe, Memory-Safe Systems Code from Specifications

**Discipline:** Computer Science  
**Subfield:** Programming Languages & Program Synthesis  
**Problem Category:** Research opportunity  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** EMERGING  
**AI Relevance:** HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 3.50 / 5.00 *(Cap: 4, Comp: 3, Energy: 2, Sci: 3, Auto: 4, Tract: 4, Verif: 5)*

**1. Fundamental question**
Can LLM-based program synthesis coupled with ownership/refinement type systems and SMT verifiers (e.g., Rust, Verus, Dafny, F*) automatically synthesize and verify production-scale systems code (OS kernels, compilers, distributed protocols) with minimal human proof annotations?

**2. Current state of knowledge**
Neural code generation excels on unit-tested application code but frequently introduces subtle concurrency bugs, memory vulnerabilities, and specification drift. Recent systems combining LLMs with Verus/Dafny/Rust show promising automated invariant synthesis on small modules, yet verifying complex concurrent/lock-free systems code still requires heavy human annotation.

**3. Why is it unsolved?**
Inferring inductive loop invariants, separation-logic framing conditions, and ghost-state protocols for concurrent systems requires deep global reasoning beyond local code patterns.

**4. Why does it matter for AI?**
As AI agents write an increasing share of critical infrastructure and self-improving code, formal verification at synthesis time is essential to prevent catastrophic security/correctness failures.

**5. Potential breakthrough**
Automated invariant/proof-hint synthesis loops where compilers and SMT solvers guide LLMs to produce machine-checked, memory-safe systems software at scale.

**6. Potential AI impact**
- **Intelligence:** Advances grounded, specification-driven reasoning in code models.
- **Compute:** Indirect; produces faster, bug-free systems runtimes.
- **Energy:** Indirect.
- **Memory:** Eliminates memory-safety bugs and leaks in AI infrastructure.
- **Autonomy:** Enables trustworthy autonomous software engineering agents.
- **Hardware:** Extends to formally verified RTL/HDL hardware synthesis.
- **Science:** Ensures correctness of scientific simulation and data-analysis pipelines.
- **Scalability:** Scales verified software engineering beyond human proof-engineer capacity.

**7. Research directions**
LLM-driven Verus/Dafny invariant synthesis, automated C-to-safe-Rust translation with equivalence proofs, and verified distributed-system synthesis.

**8. Key references**
- A. Lattuada et al., "Verus: Verifying Rust Programs using Linear Ghost Types," *OOPSLA*, 2023. https://dl.acm.org/doi/10.1145/3586037
- S. Gulwani, O. Polozov, and R. Singh, "Program Synthesis," *Foundations and Trends in Programming Languages*, 2017. https://www.nowpublishers.com/article/Details/PGL-010

**9. Confidence and limitations**
High confidence; strong momentum in verified AI-generated systems code.

---

---

### CS-030 — Probabilistic Programming Inference Scaling and Differentiable Program Synthesis

**Discipline:** Computer Science  
**Subfield:** Programming Languages & Probabilistic AI  
**Problem Category:** Research opportunity  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Medium-term (2029–2032)  
**Priority Score:** 3.45 / 5.00 *(Cap: 4, Comp: 3, Energy: 3, Sci: 4, Auto: 3, Tract: 3, Verif: 4)*

**1. Fundamental question**
Can universal probabilistic programming languages (PPLs) achieve amortized, GPU-accelerated posterior inference over structured, trans-dimensional program spaces (combining discrete symbolic structure with continuous parameters) at deep-learning scale?

**2. Current state of knowledge**
PPLs (Stan, Pyro, Gen, Turing) excel at interpretable Bayesian modeling with calibrated uncertainty, and amortized/neural-guided SMC/VI speeds up fixed-structure models. However, inference over open-ended discrete+continuous program spaces (e.g., DreamCoder-style library learning or causal program induction) hits severe combinatorial mixing bottlenecks.

**3. Why is it unsolved?**
Discrete structural changes (trans-dimensional jumps) break gradient-based HMC/VI, while MCMC mixing over program ASTs scales poorly without strong learned proposals.

**4. Why does it matter for AI?**
Neuro-symbolic probabilistic programs offer sample-efficient, calibrated, interpretable world models and causal scientific theories that pure black-box neural nets lack.

**5. Potential breakthrough**
LLM/GFlowNet-amortized proposal distributions integrated with differentiable programmable inference engines for fast Bayesian program synthesis.

**6. Potential AI impact**
- **Intelligence:** Unifies Bayesian uncertainty, symbolic compositionality, and deep learning.
- **Compute:** Amortized inference replaces slow per-query MCMC chains.
- **Energy:** Sample-efficient structured models require far less training data/energy than brute-force pretraining.
- **Memory:** Compact symbolic programs replace billions of memorized weights.
- **Autonomy:** Enables calibrated uncertainty in robotic planning and active exploration.
- **Hardware:** Indirect.
- **Science:** Ideal paradigm for automated scientific hypothesis and equation discovery.
- **Scalability:** Scales structured Bayesian modeling to complex real-world domains.

**7. Research directions**
GFlowNet-amortized program inference, differentiable discrete-continuous relaxations, and programmable inference compilers.

**8. Key references**
- M. F. Cusumano-Towner, F. A. Saad, A. K. Lew, and V. K. Mansinghka, "Gen: A General-Purpose Probabilistic Programming System with Programmable Inference," *PLDI*, 2019. https://dl.acm.org/doi/10.1145/3314221.3314642
- K. Ellis et al., "DreamCoder: Bootstrapping Inductive Program Synthesis with Wake-Sleep Library Learning," *PLDI*, 2021. https://dl.acm.org/doi/10.1145/3453483.3454080

**9. Confidence and limitations**
High confidence; bridging neural amortization with formal PPLs is an active, promising frontier.

---

---

### CS-031 — Test-Time Compute Scaling Laws and Compute-Optimal Dynamic Allocation

**Discipline:** Computer Science  
**Subfield:** AI Training & Inference Efficiency  
**Problem Category:** Scientific open problem  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** EMERGING  
**AI Relevance:** CRITICAL  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 4.60 / 5.00 *(Cap: 5, Comp: 5, Energy: 4, Sci: 4, Auto: 5, Tract: 5, Verif: 4)*

**1. Fundamental question**
What are the universal scaling laws governing the trade-off between pre-training parameters, RL post-training compute, and test-time search/reasoning compute, and how should an inference system allocate test-time compute per query?

**2. Current state of knowledge**
Snell et al. (2024; arXiv:2408.03314) demonstrated that compute-optimal test-time allocation (matching search vs. iterative revision to prompt difficulty via process reward models) improves efficiency by $>4\times$ over Best-of-$N$ and allows a smaller model to outperform a $14\times$ larger model at matched FLOPs. Yet general laws predicting when test-time compute saturates—especially on open-ended, non-verifiable tasks without ground-truth unit tests or formal checkers—remain open.

**3. Why is it unsolved?**
Test-time scaling depends on verifier accuracy (which suffers from reward hacking on hard tasks), base-model coverage (pass@$k$ ceilings), and difficulty estimation before solving the problem.

**4. Why does it matter for AI?**
Test-time compute is the primary second scaling axis alongside pre-training, driving reasoning models across math, coding, and agentic workflows.

**5. Potential breakthrough**
Principled difficulty-calibrated meta-controllers that dynamically allocate tree search, latent recurrence, and verifier checks per token/subgoal with provable diminishing-returns stopping rules.

**6. Potential AI impact**
- **Intelligence:** Directly boosts reasoning depth on hard multi-step problems.
- **Compute:** Shifts compute from static parameter count to adaptive per-query spend.
- **Energy:** Avoids over-spending reasoning tokens on trivial queries.
- **Memory:** Search trees (MCTS/beam) require shared prefix KV-cache management.
- **Autonomy:** Enables agents to budget thinking time under real-time deadlines.
- **Hardware:** Favors high-throughput, low-latency batch-1/tree-decoding hardware.
- **Science:** Accelerates hypothesis search and theorem/experiment planning.
- **Scalability:** Sustains capability gains even if pre-training data or cluster size plateaus.

**7. Research directions**
Joint train+test Chinchilla-style scaling laws, calibrated difficulty predictors, and self-verifying process reward models.

**8. Key references**
- C. Snell, J. Lee, K. Xu, and A. Kumar, "Scaling LLM Test-Time Compute Optimally can be More Effective than Scaling Model Parameters," *arXiv preprint*, 2024. https://arxiv.org/abs/2408.03314
- J. Hoffmann et al., "Training Compute-Optimal Large Language Models," *NeurIPS*, 2022. https://arxiv.org/abs/2203.15556

**9. Confidence and limitations**
High confidence; central active frontier in 2027–2028 AI systems.

---

---

### CS-032 — Adaptive Computation, Latent Reasoning, and Learned Halting Criteria

**Discipline:** Computer Science  
**Subfield:** AI Architectures & Inference Efficiency  
**Problem Category:** Algorithmic limitation  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** EMERGING  
**AI Relevance:** CRITICAL  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 4.05 / 5.00 *(Cap: 4, Comp: 5, Energy: 5, Sci: 3, Auto: 4, Tract: 4, Verif: 3)*

**1. Fundamental question**
Can neural architectures learn to perform variable-depth *continuous latent reasoning* (recurrent depth / Adaptive Computation Time) and halt optimally without relying on verbose, discrete natural-language Chain-of-Thought tokens?

**2. Current state of knowledge**
Graves (2016) introduced Adaptive Computation Time (ACT), and recent looped/latent-reasoning Transformers (e.g., Coconut, Hao et al., 2024; looped depth-recurrent Transformers) show that iterating hidden states in continuous latent space can solve multi-hop reasoning with fewer emitted tokens. However, training variable-depth halting end-to-end suffers from gradient variance, collapse to fixed depth, and hardware batching inefficiency.

**3. Why is it unsolved?**
Discrete halting decisions are non-differentiable, while variable per-token depth creates irregular tensor shapes that stall SIMD/GPU batching.

**4. Why does it matter for AI?**
Natural language is a low-bandwidth, lossy bottleneck for intermediate reasoning; latent adaptive computation promises orders-of-magnitude faster, lower-energy reasoning per problem.

**5. Potential breakthrough**
Batch-friendly continuous-depth recurrence with calibrated entropy/uncertainty halting that matches or beats explicit CoT at $5\times$–$10\times$ lower token latency.

**6. Potential AI impact**
- **Intelligence:** Unlocks high-bandwidth continuous thought beyond verbalization limits.
- **Compute:** Focuses FLOPs on hard tokens/steps while skipping easy ones.
- **Energy:** Cuts autoregressive token-generation energy dramatically.
- **Memory:** Eliminates long CoT KV-cache growth for intermediate scratchpad steps.
- **Autonomy:** Enables fast internal deliberation in real-time control loops.
- **Hardware:** Motivates dynamic-depth/early-exit friendly GPU/ASIC scheduling.
- **Science:** Helps continuous spatial/physical reasoning where language is awkward.
- **Scalability:** Decouples effective reasoning depth from parameter count and output length.

**7. Research directions**
Depth-recurrent Transformers, continuous-space RL for latent reasoning, and warp-level dynamic early-exit batching.

**8. Key references**
- A. Graves, "Adaptive Computation Time for Recurrent Neural Networks," *arXiv preprint*, 2016. https://arxiv.org/abs/1603.08983
- S. Hao et al., "Training Large Language Models to Reason in a Continuous Latent Space," *arXiv preprint*, 2024. https://arxiv.org/abs/2412.06769

**9. Confidence and limitations**
High confidence; latent reasoning is emerging rapidly, though interpretability of silent latent steps is a trade-off.

---

---

### CS-033 — KV-Cache and Memory-Bandwidth Limits in Long-Context Autoregressive Inference

**Discipline:** Computer Science  
**Subfield:** AI Systems & Inference Efficiency  
**Problem Category:** Engineering bottleneck  
**Status:** ENGINEERING BOTTLENECK  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** CRITICAL  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 4.25 / 5.00 *(Cap: 4, Comp: 5, Energy: 5, Sci: 3, Auto: 4, Tract: 5, Verif: 4)*

**1. Fundamental question**
How can autoregressive Transformer serving sustain 1M–10M+ token contexts at high batch sizes without hitting HBM capacity exhaustion and memory-bandwidth saturation from the KV cache?

**2. Current state of knowledge**
PagedAttention / vLLM (Kwon et al., SOSP 2023; arXiv:2309.06180) eliminated external/internal fragmentation waste, while GQA, DeepSeek's Multi-Head Latent Attention (MLA), KV-cache quantization (INT4/FP4), and sparse eviction (H2O) cut KV size by $4\times$–$16\times$. Yet at 1M+ tokens and large batch sizes, reading the KV cache from HBM on every decode step still dominates latency and energy.

**3. Why is it unsolved?**
Standard softmax attention has no fixed-size Markov state: every past token's key and value must remain accessible in case a future query attends to a rare "needle in a haystack" detail.

**4. Why does it matter for AI?**
Long-context agents, repository-scale coding assistants, and multi-hour video/audio streams are economically gated by KV-cache HBM cost.

**5. Potential breakthrough**
Exact or near-lossless hierarchical KV compression (combining MLA-style low-rank projection, quantized tiered CXL/NVMe offloading, and learned sparse page-prefetching) with $<5\%$ recall loss at $50\times$ compression.

**6. Potential AI impact**
- **Intelligence:** Makes million-token working memory affordable for everyday queries.
- **Compute:** Unblocks larger batch sizes, increasing tensor-core arithmetic intensity.
- **Energy:** Reduces HBM traffic per generated token.
- **Memory:** Directly addresses the $O(n \cdot L \cdot d)$ KV memory explosion.
- **Autonomy:** Enables persistent, multi-day agentic session contexts.
- **Hardware:** Guides HBM/CXL tiering and attention-offload accelerators.
- **Science:** Enables full-corpus literature synthesis in single context windows.
- **Scalability:** Breaks the batch-size $\times$ context-length serving ceiling.

**7. Research directions**
Sub-4-bit asymmetric KV quantization, page-level sparse attention retrieval, and disaggregated prefill-decode KV transfer.

**8. Key references**
- W. Kwon et al., "Efficient Memory Management for Large Language Model Serving with PagedAttention," *SOSP*, 2023. https://arxiv.org/abs/2309.06180
- DeepSeek-AI, "DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model," *arXiv preprint*, 2024. https://arxiv.org/abs/2405.04434

**9. Confidence and limitations**
High confidence; immediate engineering and algorithmic tractability.

---

---

### CS-034 — Theoretical Limits of Sub-4-Bit and 1.58-Bit Quantization & Compression

**Discipline:** Computer Science  
**Subfield:** AI Training & Model Compression  
**Problem Category:** Scientific open problem  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** EMERGING  
**AI Relevance:** VERY HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 3.80 / 5.00 *(Cap: 3, Comp: 5, Energy: 5, Sci: 3, Auto: 3, Tract: 4, Verif: 4)*

**1. Fundamental question**
What is the fundamental information-theoretic bit-per-parameter floor (e.g., 1.58 bits, 1 bit, or sub-1-bit) for frontier foundation models to retain full-precision reasoning, in-context learning, and knowledge capacity?

**2. Current state of knowledge**
BitNet b1.58 (Ma et al., 2024; arXiv:2402.17764) showed that ternary $\{-1, 0, +1\}$ LLMs trained from scratch can match FP16 Llama-style models at 3B–7B+ scale, replacing FP16 multiplications with integer additions. Meanwhile, post-training 2-bit/3-bit vector quantization (QuIP#, AQLM) preserves perplexity at 70B scale, yet extreme sub-4-bit quantization still degrades fragile multi-step reasoning and outlier-sensitive activations unless model width/tokens are compensated.

**3. Why is it unsolved?**
Scaling laws jointly over $(N, D, b)$—parameters, tokens, and precision bits—are not yet unified, and activation outliers plus non-uniform knowledge density across layers resist uniform ultra-low-bit representations.

**4. Why does it matter for AI?**
Cutting weights from 16 bits to 1.58–2 bits shrinks memory footprint and bandwidth demand by $8\times$–$10\times$ and slashes MAC energy, unlocking frontier intelligence on consumer GPUs and edge devices.

**5. Potential breakthrough**
Unified $(N, D, b)$ scaling laws and native 1.58-bit/2-bit pretraining recipes (with quantized activations and optimizer states) that strictly Pareto-dominate FP16/BF16 at 100B+ scale.

**6. Potential AI impact**
- **Intelligence:** Allows $4\times$–$8\times$ more parameters to fit in the same memory budget.
- **Compute:** Replaces expensive FP multipliers with add/accumulate or lookup-table (LUT) ops.
- **Energy:** Massive energy reduction per inference token.
- **Memory:** $8\times$–$10\times$ weight memory reduction.
- **Autonomy:** Enables frontier-grade local models on robots, drones, and phones.
- **Hardware:** Motivates ternary/1.58-bit and LUT-based silicon accelerators.
- **Science:** Democratizes frontier model inference for academic labs.
- **Scalability:** Extends hardware fleet capacity without new fabs.

**7. Research directions**
$(N, D, b)$ compute-optimal scaling laws, low-bit optimizer states (FP4/INT8 Adam), and LUT-accelerated ternary GPU kernels.

**8. Key references**
- S. Ma et al., "The Era of 1-bit LLMs: All Large Language Models are in 1.58 Bits," *arXiv preprint*, 2024. https://arxiv.org/abs/2402.17764
- T. Dettmers, M. Lewis, Y. Belkada, and L. Zettlemoyer, "LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale," *NeurIPS*, 2022. https://arxiv.org/abs/2208.07339

**9. Confidence and limitations**
High confidence; frontier-scale (>100B) native 1.58-bit training results remain under active validation.

---

---

### CS-035 — Second-Order and Matrix-Preconditioned Optimization Scaling (SOAP, Muon)

**Discipline:** Computer Science  
**Subfield:** Optimization & AI Training Efficiency  
**Problem Category:** Research opportunity  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** EMERGING  
**AI Relevance:** VERY HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 3.80 / 5.00 *(Cap: 4, Comp: 5, Energy: 4, Sci: 3, Auto: 2, Tract: 5, Verif: 4)*

**1. Fundamental question**
Can scalable matrix-preconditioned and second-order optimizers (such as SOAP and Muon) provably and consistently beat AdamW in wall-clock time and final loss at 100B+ parameter, multi-trillion-token scale?

**2. Current state of knowledge**
AdamW has dominated LLM pretraining for years despite treating structured 2D weight matrices as flat vectors. In 2024, SOAP (Vyas, Morwani et al., arXiv:2409.11321) stabilized Shampoo by running Adam in Shampoo's eigenbasis, and Muon (Jordan, 2024) used Newton–Schulz matrix orthogonalization on hidden layers, achieving substantial step and wall-clock speedups on small-to-medium LLMs. Scaling these methods cleanly across distributed tensor/FSDP shards and MoE layers at frontier scale is actively being tested.

**3. Why is it unsolved?**
Second-order preconditioners incur extra memory, SVD/Newton–Schulz compute, and cross-shard communication when matrices are partitioned across hundreds of GPUs, and their interplay with ultra-large batch sizes and FP8 training is not fully understood.

**4. Why does it matter for AI?**
A 20–40% reduction in pretraining tokens/FLOPs to reach target loss saves tens of millions of dollars and megawatt-hours per frontier training run.

**5. Potential breakthrough**
Communication-free, FP8-compatible matrix-orthogonalized optimizers with theoretical non-convex convergence guarantees and seamless FSDP/TP integration.

**6. Potential AI impact**
- **Intelligence:** Reaches lower loss and stronger capabilities per compute budget.
- **Compute:** Directly reduces training FLOPs/steps to target perplexity.
- **Energy:** Proportional reduction in pretraining cluster energy.
- **Memory:** Requires keeping preconditioner state compact (e.g., low-rank or factored).
- **Autonomy:** Indirect.
- **Hardware:** Leverages tensor cores for fast Newton–Schulz orthogonalization.
- **Science:** Improves optimization of stiff PDE/PINN and scientific neural networks.
- **Scalability:** Extends critical batch-size limits during distributed pretraining.

**7. Research directions**
Distributed FSDP-friendly SOAP/Muon, spectral-norm-aware hyperparameter transfer ($\mu$P + Muon), and low-precision preconditioners.

**8. Key references**
- N. Vyas, D. Morwani, R. Zhao, I. Kwun, S. Kakade, and K. Boix-Adsera, "SOAP: Improving and Stabilizing Shampoo using Adam," *arXiv preprint*, 2024. https://arxiv.org/abs/2409.11321
- V. Gupta, T. Koren, and Y. Singer, "Shampoo: Preconditioned Stochastic Tensor Optimization," *ICML*, 2018. https://proceedings.mlr.press/v80/gupta18a.html

**9. Confidence and limitations**
High confidence; highly tractable with rapid adoption in 2026–2028 training stacks.

---

---

### CS-036 — Model Collapse Under Recursive Synthetic Data Training & Data Provenance

**Discipline:** Computer Science  
**Subfield:** Machine Learning Theory & Data Systems  
**Problem Category:** Scientific open problem  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** EMERGING  
**AI Relevance:** CRITICAL  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 3.75 / 5.00 *(Cap: 5, Comp: 3, Energy: 2, Sci: 4, Auto: 4, Tract: 4, Verif: 4)*

**1. Fundamental question**
Under what exact mixing ratios, verifier-filtering rules, and cryptographic/statistical provenance mechanisms can generative models train on synthetic data without suffering progressive *model collapse* (loss of distribution tails and variance)?

**2. Current state of knowledge**
Shumailov et al. (*Nature*, 2024) proved that recursively training generative models on uncurated synthetic outputs from prior generations causes irreversible tail-loss (early collapse) and eventual convergence to degenerate distributions (late collapse). Subsequent theoretical work shows that *accumulating* synthetic data alongside real human data, or filtering synthetic outputs through grounded formal/environment verifiers (code execution, Lean, physics simulators), can prevent collapse.

**3. Why is it unsolved?**
On the open web, synthetic AI text/images are increasingly indistinguishable from human data without reliable watermarking, and for non-verifiable domains (creative writing, subjective reasoning), automated filters risk amplifying bias rather than preserving true diversity.

**4. Why does it matter for AI?**
High-quality human web text is finite; future capability scaling relies heavily on synthetic curricula, self-play, and web-scraped corpora increasingly contaminated by prior-generation models.

**5. Potential breakthrough**
Provably collapse-free synthetic data pipelines combining grounded external verifiers, diversity-preserving importance sampling, and robust cryptographic data provenance.

**6. Potential AI impact**
- **Intelligence:** Determines whether synthetic self-play can scale capabilities indefinitely without mode collapse.
- **Compute:** Avoids wasted pretraining on low-entropy synthetic sludge.
- **Energy:** Indirect.
- **Memory:** Indirect.
- **Autonomy:** Ensures self-improving agents do not drift into degenerate feedback loops.
- **Hardware:** Indirect.
- **Science:** Protects scientific datasets from synthetic contamination.
- **Scalability:** Sustains data scaling beyond the finite human-text wall.

**7. Research directions**
Verifier-grounded synthetic curricula, tail-preserving resampling, and cryptographic/statistical AI-content provenance.

**8. Key references**
- I. Shumailov, Z. Shumaylov, Y. Zhao, N. Papernot, R. J. Anderson, and Y. Gal, "AI models collapse when trained on recursively generated data," *Nature*, 2024. https://www.nature.com/articles/s41586-024-07566-y
- M. Gerstgrasser et al., "Is Model Collapse Inevitable? Breaking the Curse of Recursion by Accumulating Real and Synthetic Data," *COLM* / *arXiv preprint*, 2024. https://arxiv.org/abs/2404.01413

**9. Confidence and limitations**
High confidence; well-established phenomenon with clear mitigation paths in verifiable domains.

---

---

### CS-037 — AI-Driven Algorithm and Kernel Discovery (Self-Improving Code Evolution)

**Discipline:** Computer Science  
**Subfield:** Automated Algorithm Design & AI Systems  
**Problem Category:** Research opportunity  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** EMERGING  
**AI Relevance:** CRITICAL  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 4.50 / 5.00 *(Cap: 5, Comp: 5, Energy: 4, Sci: 5, Auto: 4, Tract: 4, Verif: 4)*

**1. Fundamental question**
Can LLM-driven evolutionary coding agents reliably discover *asymptotically novel* algorithms, mathematical bounds, and hardware-optimal GPU/TPU kernels—creating a measurable positive feedback loop on AI's own compute efficiency?

**2. Current state of knowledge**
FunSearch (Romera-Paredes et al., *Nature* 2024) and AlphaEvolve (Novikov et al., 2025; arXiv:2506.13131) demonstrated that pairing LLMs with evolutionary evaluators discovers state-of-the-art combinatorial constructions, improved $4 \times 4$ complex matrix multiplication (48 multiplications), and optimized Google datacenter scheduling and TPU/training kernels. However, current evolutionary search remains limited by evaluator speed, local optima in code space, and difficulty inventing multi-file architectural abstractions.

**3. Why is it unsolved?**
Algorithmic breakthroughs often require conceptual reframing across thousands of lines of code or mathematical lemmas, whereas current LLM evolution mostly mutates isolated functions against fast scalar benchmarks.

**4. Why does it matter for AI?**
This is the most direct CS feedback loop for recursive AI acceleration: AI agents optimizing the training kernels, compilers, schedulers, and attention algorithms that run the next generation of AI.

**5. Potential breakthrough**
Hierarchical, multi-file evolutionary coding agents coupled with formal equivalence checkers and hardware-in-the-loop profilers that autonomously discover novel distributed optimizers and attention kernels.

**6. Potential AI impact**
- **Intelligence:** Directly accelerates algorithmic discovery across CS and AI.
- **Compute:** Continuously yields faster kernels, schedulers, and numerical algorithms.
- **Energy:** Discovers energy-minimizing dataflow and scheduling policies.
- **Memory:** Synthesizes memory-optimal tiling and compression schemes.
- **Autonomy:** Demonstrates autonomous open-ended scientific/engineering discovery.
- **Hardware:** Assists in RTL/circuit design and hardware-software co-design.
- **Science:** Transfers directly to PDE solvers, bioinformatics, and combinatorial math.
- **Scalability:** Multiplies R&D velocity beyond human engineering headcount.

**7. Research directions**
Quality-diversity (MAP-Elites) evolutionary code search, formal-verifier-backed kernel evolution, and multi-agent literature-augmented algorithm discovery.

**8. Key references**
- A. Novikov et al., "AlphaEvolve: A coding agent for scientific and algorithmic discovery," *arXiv preprint*, 2025. https://arxiv.org/abs/2506.13131
- B. Romera-Paredes et al., "Mathematical discoveries from program search with large language models," *Nature*, 2024. https://www.nature.com/articles/s41586-023-06924-6

**9. Confidence and limitations**
High confidence; verified empirical impact on real production systems.

---

---

### CS-038 — Catastrophic Forgetting and Loss of Plasticity in Deep Continual Learning

**Discipline:** Computer Science  
**Subfield:** Machine Learning & Continual Learning  
**Problem Category:** Scientific open problem  
**Status:** OPEN  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** CRITICAL  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Medium-term (2029–2032)  
**Priority Score:** 3.95 / 5.00 *(Cap: 5, Comp: 3, Energy: 3, Sci: 4, Auto: 5, Tract: 4, Verif: 3)*

**1. Fundamental question**
How can deep neural networks learn continuously from non-stationary data streams indefinitely—retaining prior capabilities (*stability*) while preserving full adaptability to new tasks (*plasticity*)—without storing or replaying all past data?

**2. Current state of knowledge**
Dohare, Sutton, Mahmood et al. (*Nature*, 2024) proved that standard deep networks trained with SGD/Adam progressively *lose plasticity* under continual non-stationary learning—dead units, weight magnitude growth, and loss of rank eventually freeze learning. Continual backpropagation (reinitializing low-utility units) restores plasticity, and replay/LoRA/MoE routing mitigate catastrophic forgetting, yet a unified, biological-grade solution balancing zero-forgetting stability and lifelong plasticity at foundation-model scale remains elusive.

**3. Why is it unsolved?**
Backpropagation's global weight updates overwrite shared representations, while regularization/freezing methods (EWC, LoRA) exhaust capacity or block positive transfer, and naive unit reinitialization erases stored knowledge.

**4. Why does it matter for AI?**
Today's frontier models are frozen at deployment and require costly batch retraining; true autonomous agents must learn continuously from experience, user corrections, and changing environments.

**5. Potential breakthrough**
Modular, sparsely activated architectures with local/neuromodulated plasticity rules and fast-slow memory consolidation (analogous to hippocampal-neocortical replay) at LLM scale.

**6. Potential AI impact**
- **Intelligence:** Enables lifelong skill accumulation and personal/organizational adaptation.
- **Compute:** Eliminates repeated full retraining from scratch as the world changes.
- **Energy:** Incremental updates consume far less energy than periodic global pretraining.
- **Memory:** Decouples episodic fast weights from consolidated slow weights.
- **Autonomy:** Essential for persistent agents and embodied robots operating over years.
- **Hardware:** Motivates on-chip local learning and fast-weight memory support.
- **Science:** Advances computational neuroscience and adaptive scientific models.
- **Scalability:** Enables agents that improve continuously over their operational lifetime.

**7. Research directions**
Continual backpropagation at Transformer scale, test-time training (TTT) / fast weights, and generative/latent replay consolidation.

**8. Key references**
- S. Dohare, J. F. Hernandez-Garcia, Q. Lan, P. Rahman, A. R. Mahmood, and R. S. Sutton, "Loss of plasticity in deep continual learning," *Nature*, 2024. https://www.nature.com/articles/s41586-024-07711-7
- J. Kirkpatrick et al., "Overcoming catastrophic forgetting in neural networks," *PNAS*, 2017. https://www.pnas.org/doi/10.1073/pnas.1611835114

**9. Confidence and limitations**
High confidence; fundamental bottleneck for lifelong learning agents.

---

---

### CS-039 — Grounded Causal Representation Learning and Identifiability in World Models

**Discipline:** Computer Science  
**Subfield:** Causal Inference & World Models  
**Problem Category:** Scientific open problem  
**Status:** OPEN  
**Research Maturity:** EMERGING  
**AI Relevance:** CRITICAL  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Medium-term (2029–2032)  
**Priority Score:** 3.80 / 5.00 *(Cap: 5, Comp: 2, Energy: 2, Sci: 5, Auto: 5, Tract: 3, Verif: 4)*

**1. Fundamental question**
Under what minimal interventional, temporal, or multi-environment assumptions can an AI system learn *provably identifiable* high-level causal variables and structural equations directly from unstructured perceptual observations (video, text, sensors)?

**2. Current state of knowledge**
Schölkopf et al. (*Proceedings of the IEEE*, 2021) framed Causal Representation Learning (CRL) as the bridge between deep learning and Pearlian causality. While recent identifiability theorems prove recovery under strong assumptions (e.g., single-node interventions, linear/polynomial mixing, or known temporal sparsity), general non-linear CRL in high-dimensional multimodal world models remains largely heuristic, causing video/world models to hallucinate physically impossible counterfactuals.

**3. Why is it unsolved?**
Observational data alone suffers from fundamental non-identifiability (Locatello et al., ICML 2019): infinitely many latent coordinate transformations yield identical observational likelihoods but wildly different interventional predictions.

**4. Why does it matter for AI?**
Without causal world models, AI agents fail under distribution shift, cannot reliably predict the effects of novel interventions, and cannot serve as trustworthy scientific discovery engines.

**5. Potential breakthrough**
Active interventional representation learning algorithms that autonomously design minimal experiments/actions to resolve causal identifiability ambiguities in complex environments.

**6. Potential AI impact**
- **Intelligence:** Elevates AI from statistical correlation to interventional and counterfactual reasoning.
- **Compute:** Causal abstractions dramatically compress world-model simulation state.
- **Energy:** Indirect.
- **Memory:** Stores compact invariant causal mechanisms rather than exhaustive correlations.
- **Autonomy:** Enables safe, robust planning under novel out-of-distribution interventions.
- **Hardware:** Indirect.
- **Science:** Core foundation for automated causal discovery in biology, climate, and economics.
- **Scalability:** Improves OOD generalization without brute-force data coverage.

**7. Research directions**
Interventional identifiability theorems, object-centric causal world models, and active causal experiment design.

**8. Key references**
- B. Schölkopf et al., "Toward Causal Representation Learning," *Proceedings of the IEEE*, 2021. https://ieeexplore.ieee.org/document/9363924
- F. Locatello et al., "Challenging Common Assumptions in the Unsupervised Learning of Disentangled Representations," *ICML*, 2019. https://proceedings.mlr.press/v97/locatello19a.html

**9. Confidence and limitations**
High confidence; theoretical identifiability gaps are well-characterized.

---

---

### CS-040 — Long-Horizon Hierarchical Planning, Subgoal Discovery, and Credit Assignment

**Discipline:** Computer Science  
**Subfield:** Reinforcement Learning & Sequential Decision Making  
**Problem Category:** Scientific open problem  
**Status:** OPEN  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** CRITICAL  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Medium-term (2029–2032)  
**Priority Score:** 3.70 / 5.00 *(Cap: 5, Comp: 3, Energy: 2, Sci: 4, Auto: 5, Tract: 3, Verif: 3)*

**1. Fundamental question**
How can autonomous agents autonomously discover reusable temporal abstractions (skills/options/subgoals) and assign credit across $10^4$–$10^6$-step horizons with sparse, delayed rewards?

**2. Current state of knowledge**
Standard RL (PPO, GRPO, MCTS) excels at short-to-medium horizons or dense-reward games, and LLM-based hierarchical planners decompose tasks in natural language. Yet over very long horizons (e.g., multi-day software projects, wet-lab discovery campaigns, complex robotics), temporal credit assignment variance explodes exponentially, and automated subgoal/option discovery still lacks principled, domain-general optimality criteria.

**3. Why is it unsolved?**
Credit assignment over $T$ steps faces $O(T)$–$O(e^T)$ variance in policy gradients without accurate value functions, while learning a world model accurate enough for $T$-step open-loop rollouts compounds errors exponentially.

**4. Why does it matter for AI?**
Bridging the gap from single-turn chat/short-episode tasks to reliable, multi-day autonomous R&D and physical-world agency requires solving long-horizon credit assignment.

**5. Potential breakthrough**
Hierarchical world-model + causal credit-assignment frameworks that learn verifiable subgoal preconditions/postconditions and perform abstract planning at multiple timescales.

**6. Potential AI impact**
- **Intelligence:** Unlocks genuine strategic, multi-week planning and problem decomposition.
- **Compute:** Exponentially reduces search branching factor via temporal abstraction.
- **Energy:** Fewer failed exploratory rollouts.
- **Memory:** Hierarchical episodic/skill memory replaces raw step-by-step logs.
- **Autonomy:** The defining capability bottleneck for long-horizon autonomous agents.
- **Hardware:** Indirect.
- **Science:** Enables autonomous multi-stage scientific discovery workflows.
- **Scalability:** Scales agency from seconds/minutes to days/months of coherent execution.

**7. Research directions**
Causal temporal credit assignment, verifiable skill/option libraries, and multi-timescale hierarchical world models.

**8. Key references**
- R. S. Sutton, D. Precup, and S. Singh, "Between MDPs and semi-MDPs: A framework for temporal abstraction in reinforcement learning," *Artificial Intelligence*, 1999. https://www.sciencedirect.com/science/article/pii/S0004370299000521
- M. Hutsebaut-Buysse, K. Mets, and S. Latré, "Hierarchical Reinforcement Learning: A Survey and Open Research Challenges," *Machine Learning and Knowledge Extraction*, 2022. https://www.mdpi.com/2504-4990/4/1/9

**9. Confidence and limitations**
High confidence; core open problem in RL and agentic AI.

---

---

### CS-041 — Multi-Agent Coordination and PPAD Hardness of Equilibrium Computation

**Discipline:** Computer Science  
**Subfield:** Algorithmic Game Theory & Multi-Agent Systems  
**Problem Category:** Mathematical open problem  
**Status:** OPEN  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Medium-term (2029–2032)  
**Priority Score:** 3.45 / 5.00 *(Cap: 4, Comp: 3, Energy: 2, Sci: 3, Auto: 5, Tract: 3, Verif: 4)*

**1. Fundamental question**
How can large-scale populations of autonomous, self-interested or partially cooperative AI agents compute stable, welfare-enhancing equilibria (correlated/coarse correlated or incentive-compatible mechanisms) in polynomial time despite the $\mathsf{PPAD}$-completeness of Nash equilibria?

**2. Current state of knowledge**
Daskalakis, Goldberg, and Papadimitriou (STOC 2006 / *SICOMP* 2009) proved that computing a Nash equilibrium in $\ge 3$-player games is $\mathsf{PPAD}$-complete (extended to 2-player games by Chen–Deng–Teng, 2009). While no-regret learning converges efficiently to Coarse Correlated Equilibria (CCE) in normal-form games, multi-agent RL in general-sum *Markov games* (partially observable, continuous state, non-stationary opponents, LLM-to-LLM negotiation) still lacks scalable equilibrium selection, collusion prevention, and communication-protocol stability.

**3. Why is it unsolved?**
$\mathsf{PPAD}$-completeness rules out universal polytime Nash solvers (unless $\mathsf{PPAD} \subseteq \mathsf{P}$), while multi-agent non-stationarity, equilibrium multiplicity, and strategic deception/collusion undermine naive independent RL.

**4. Why does it matter for AI?**
As millions of AI agents interact across markets, codebases, traffic, and APIs, uncoordinated or collusive multi-agent dynamics risk flash crashes, deadlocks, and security exploits.

**5. Potential breakthrough**
Polynomial-time mechanism design and decentralized no-swap-regret / mediated-equilibrium protocols tailored for LLM/RL agent ecosystems that guarantee safety and efficiency.

**6. Potential AI impact**
- **Intelligence:** Enables strategic, socially aware multi-agent reasoning.
- **Compute:** Avoids exponential game-tree search in multi-agent planning.
- **Energy:** Indirect.
- **Memory:** Compact opponent-modeling representations.
- **Autonomy:** Directly governs safe multi-agent coordination, negotiation, and market design.
- **Hardware:** Indirect.
- **Science:** Models complex multi-agent economic, ecological, and social systems.
- **Scalability:** Keeps multi-agent systems stable as agent populations scale to millions.

**7. Research directions**
Decentralized Markov-game CCE/swap-regret algorithms, LLM-mediated mechanism design, and anti-collusion auditing.

**8. Key references**
- C. Daskalakis, P. W. Goldberg, and C. H. Papadimitriou, "The Complexity of Computing a Nash Equilibrium," *SIAM Journal on Computing*, 2009. https://epubs.siam.org/doi/10.1137/070699652
- A. Dafoe et al., "Open Problems in Cooperative AI," *arXiv preprint*, 2020. https://arxiv.org/abs/2012.08630

**9. Confidence and limitations**
High confidence; $\mathsf{PPAD}$ hardness is established, while practical LLM multi-agent mechanism design is emerging.

---

---

### CS-042 — Mechanistic Interpretability: Cracking Superposition and Complete Circuit Decomposition

**Discipline:** Computer Science  
**Subfield:** AI Interpretability & Neural Circuits  
**Problem Category:** Scientific open problem  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** EMERGING  
**AI Relevance:** VERY HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Medium-term (2029–2032)  
**Priority Score:** 3.40 / 5.00 *(Cap: 4, Comp: 2, Energy: 2, Sci: 4, Auto: 4, Tract: 3, Verif: 5)*

**1. Fundamental question**
Can we develop scalable, mathematically grounded methods to fully decompose polysemantic frontier neural networks into faithful, human-auditable computational circuits—resolving superposition without losing critical "dark matter" reconstruction error?

**2. Current state of knowledge**
Elhage et al. (2022) explained polysemanticity via *superposition* (packing more sparse features than dimensions), and Templeton et al. (2024) scaled Sparse Autoencoders (SAEs) to extract 34 million interpretable features from Claude 3 Sonnet. However, SAEs still leave significant unexplained reconstruction residual ("dark matter"), struggle with feature splitting/absorption, and cannot yet automatically trace end-to-end algorithmic circuits across all layers of a frontier reasoning model.

**3. Why is it unsolved?**
Superposition is non-linear and geometry-dependent, sparse dictionary learning is computationally expensive and non-unique, and mapping static features to *dynamic causal circuits* across attention heads and MLPs scales combinatorially.

**4. Why does it matter for AI?**
Mechanistic interpretability is the primary path to white-box auditing of deceptive alignment, sleeper backdoors, sycophancy, and faithful reasoning—turning black-box weights into inspectable software.

**5. Potential breakthrough**
Transcoders / circuit-tracing architectures or inherently monosemantic training objectives (e.g., sparse-by-design networks) that yield complete, causally verified circuit graphs at frontier scale.

**6. Potential AI impact**
- **Intelligence:** Reveals how models actually implement reasoning, enabling targeted debugging.
- **Compute:** Interpretability currently adds heavy post-hoc analysis cost; sparse-by-design models could cut inference compute.
- **Energy:** Indirect.
- **Memory:** Sparse feature activations could compress representation storage.
- **Autonomy:** Enables pre-deployment white-box safety audits of autonomous agents.
- **Hardware:** Indirect.
- **Science:** Helps extract novel scientific concepts learned by foundation models (e.g., in protein/physics models).
- **Scalability:** Must automate circuit discovery to keep pace with growing model sizes.

**7. Research directions**
Automated circuit discovery (attribution patching, transcoders), superposition-free / monosemantic-by-design architectures, and faithful-explanation benchmarks.

**8. Key references**
- N. Elhage et al., "Toy Models of Superposition," *Transformer Circuits Thread* / *arXiv preprint*, 2022. https://arxiv.org/abs/2209.10652
- A. Templeton et al., "Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet," *Transformer Circuits Thread*, 2024. https://transformer-circuits.pub/2024/scaling-monosemanticity/

**9. Confidence and limitations**
High confidence; active frontier with open debates on whether SAEs capture true computational primitives.

---

---

### CS-043 — Scalable Oversight and Alignment Verification Beyond Human Evaluation Capacity

**Discipline:** Computer Science  
**Subfield:** AI Safety & Alignment Theory  
**Problem Category:** Scientific open problem  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** EMERGING  
**AI Relevance:** CRITICAL  
**Evidence Quality:** MEDIUM  
**Timeline Outlook:** Medium-term (2029–2032)  
**Priority Score:** 3.55 / 5.00 *(Cap: 4, Comp: 2, Energy: 2, Sci: 4, Auto: 5, Tract: 3, Verif: 5)*

**1. Fundamental question**
How can human supervisors (or weaker trusted models) reliably evaluate, train, and verify the correctness and safety of AI outputs on tasks that are too complex, subtle, or vast for humans to judge directly?

**2. Current state of knowledge**
Standard RLHF fails when human raters cannot spot subtle bugs, fabricated citations, or reward-hacking flaws. Bowman et al. (2022; arXiv:2211.03540) formalized scalable oversight benchmarks, and protocols such as AI Debate (Irving et al., 2018), Recursive Reward Modeling, and Weak-to-Strong Generalization (Burns et al., 2023) show partial gains. Yet empirical evidence that debate or recursive decomposition reliably catches worst-case deceptive or subtle errors in open-ended domains remains inconclusive.

**3. Why is it unsolved?**
In complexity-theoretic terms, when verification is almost as hard as generation (unlike $\mathsf{NP}$ problems with short proofs), asymmetrical AI persuaders can exploit human cognitive blind spots unless structured decomposition forces verifiable claims.

**4. Why does it matter for AI?**
Without scalable oversight, superhuman capabilities in coding, cybersecurity, science, and strategy cannot be safely aligned or trusted.

**5. Potential breakthrough**
Prover–verifier games and formal-grounding debate protocols where any complex claim must be decomposed until leaf claims are independently verifiable by weak/human judges or formal tools.

**6. Potential AI impact**
- **Intelligence:** Unlocks safe training of superhuman reasoning beyond human-labeled ceilings.
- **Compute:** Oversight protocols trade extra inference/debate compute for alignment reliability.
- **Energy:** Indirect.
- **Memory:** Indirect.
- **Autonomy:** Essential prerequisite for delegating high-stakes decisions to superhuman agents.
- **Hardware:** Indirect.
- **Science:** Enables trustworthy AI-assisted peer review and complex hypothesis evaluation.
- **Scalability:** Scales human supervision from human-level to superhuman capability regimes.

**7. Research directions**
Prover–verifier game training, weak-to-strong generalization bounds, and tool-grounded AI debate.

**8. Key references**
- S. R. Bowman et al., "Measuring Progress on Scalable Oversight for Large Language Models," *arXiv preprint*, 2022. https://arxiv.org/abs/2211.03540
- G. Irving, P. Christiano, and D. Amodei, "AI safety via debate," *arXiv preprint*, 2018. https://arxiv.org/abs/1805.00899

**9. Confidence and limitations**
Medium-high confidence; empirical validation at superhuman capability gaps remains inherently difficult to test beforehand.

---

---

### CS-044 — Neuromorphic Event-Driven Algorithms and Local Credit Assignment Beyond BPTT

**Discipline:** Computer Science  
**Subfield:** Neuromorphic Computing & Bio-Inspired Algorithms  
**Problem Category:** Research opportunity  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** EMERGING  
**AI Relevance:** MODERATE  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Long-term (2033–2040)  
**Priority Score:** 3.50 / 5.00 *(Cap: 3, Comp: 4, Energy: 5, Sci: 3, Auto: 4, Tract: 3, Verif: 2)*

**1. Fundamental question**
Can purely local, event-driven, spike-based learning algorithms match the accuracy and scaling laws of global Backpropagation Through Time (BPTT) while preserving $100\times$–$1000\times$ energy efficiency on asynchronous neuromorphic hardware?

**2. Current state of knowledge**
Surrogate gradient learning (Neftci, Mostafa, and Zenke, *IEEE SPM* 2019) enabled training deep Spiking Neural Networks (SNNs) via BPTT, achieving strong results on event-vision and speech. However, BPTT requires storing full activation histories and global backward passes—negating the local, memory-free, event-driven advantages of neuromorphic chips (Intel Loihi 2, SpiNNaker). Local approximations (e-prop, Forward-Forward, eligibility traces) still lag BPTT on deep, large-scale tasks.

**3. Why is it unsolved?**
Solving spatial and temporal credit assignment across deep hierarchies *without* weight transport or storing past activations requires discovering local three-factor learning rules that remain stable at scale.

**4. Why does it matter for AI?**
Biological brains achieve general intelligence on ~20 watts using sparse asynchronous spikes; closing the algorithmic gap could shatter the power wall for edge robotics and always-on sensors.

**5. Potential breakthrough**
Scalable local credit-assignment rules (combining dendritic compartmentalization, eligibility traces, and predictive coding) that match Transformer/SSM scaling on sequential tasks.

**6. Potential AI impact**
- **Intelligence:** Indirect; could enable brain-like continual, low-power intelligence.
- **Compute:** Event-driven computation skips silent neurons, cutting ops by orders of magnitude.
- **Energy:** Primary motivation—milliwatt-level always-on inference and on-chip learning.
- **Memory:** Eliminates global activation history storage during learning.
- **Autonomy:** Ideal for power-starved drones, prosthetics, and autonomous micro-robots.
- **Hardware:** Co-designed with asynchronous event-driven neuromorphic silicon.
- **Science:** Bridges computational neuroscience and scalable machine learning.
- **Scalability:** Remains unproven at multi-billion-parameter language/multimodal scale.

**7. Research directions**
Event-driven state-space SNNs, three-factor local plasticity rules, and neuromorphic hardware-algorithm co-design.

**8. Key references**
- E. O. Neftci, H. Mostafa, and F. Zenke, "Surrogate Gradient Learning in Spiking Neural Networks: Bringing the Power of Gradient-Based Optimization to Spiking Neural Networks," *IEEE Signal Processing Magazine*, 2019. https://arxiv.org/abs/1901.09948
- G. Bellec et al., "A solution to the learning dilemma for recurrent networks of spiking neurons," *Nature Communications*, 2020. https://www.nature.com/articles/s41467-020-17236-y

**9. Confidence and limitations**
High confidence; remains a longer-term alternative to mainstream dense/sparse GPU architectures.

---

---

### CS-045 — Sample-Efficient Out-of-Distribution Generalization and Compositional Extrapolation

**Discipline:** Computer Science  
**Subfield:** Machine Learning Theory & Generalization  
**Problem Category:** Scientific open problem  
**Status:** OPEN  
**Research Maturity:** FOUNDATIONAL  
**AI Relevance:** CRITICAL  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Medium-term (2029–2032)  
**Priority Score:** 3.85 / 5.00 *(Cap: 5, Comp: 3, Energy: 3, Sci: 4, Auto: 5, Tract: 3, Verif: 3)*

**1. Fundamental question**
What inductive biases, training objectives, and architectural structures guarantee *systematic compositional generalization* (extrapolating learned primitives to novel combinations, larger problem sizes, and shifted distributions) with human-like sample efficiency?

**2. Current state of knowledge**
Despite massive pretraining scale, neural networks frequently fail on systematic compositional extrapolation (Lake & Baroni, ICML 2018; SCAN/ARC-AGI-style length and rule generalization) and rely on shortcut/spurious correlations under distribution shift. Grokking, weight decay, and neuro-symbolic hybrids improve specific regimes, yet no general theory or architecture guarantees OOD compositional extrapolation from few examples.

**3. Why is it unsolved?**
Standard ERM (Empirical Risk Minimization) minimizes in-distribution loss without penalizing non-compositional memorization, and identifying minimal-description-length (MDL) algorithmic solutions over gradient descent remains poorly controlled.

**4. Why does it matter for AI?**
Solving compositional extrapolation would dramatically reduce data and compute requirements while eliminating brittle failure modes when agents encounter novel combinations of known concepts.

**5. Potential breakthrough**
Architectures and regularization principles that provably bias gradient descent toward minimum-description-length, modular, compositional programs rather than associative lookup.

**6. Potential AI impact**
- **Intelligence:** Core leap from pattern-matching interpolation to systematic abstraction and extrapolation.
- **Compute:** Slashes training data and compute needed to master new domains.
- **Energy:** Sample-efficient learning cuts pretraining energy.
- **Memory:** Modular compositional primitives replace memorizing combinatorial variants.
- **Autonomy:** Enables reliable generalization to unseen edge cases in open-world environments.
- **Hardware:** Indirect.
- **Science:** Enables extrapolating physical laws across scales and regimes.
- **Scalability:** Breaks dependence on exponentially growing training datasets for rare combinations.

**7. Research directions**
MDL/simplicity-bias optimization, neuro-symbolic modular routing, and length/size-generalizing attention mechanisms.

**8. Key references**
- B. M. Lake and M. Baroni, "Generalization without Systematicity: On the Compositional Skills of Sequence-to-Sequence Recurrent Networks," *ICML*, 2018. https://arxiv.org/abs/1711.00350
- S. Sagawa, P. W. Koh, T. B. Hashimoto, and P. Liang, "Distributionally Robust Neural Networks for Group Shifts: On the Importance of Regularization for Worst-Case Generalization," *ICLR*, 2020. https://arxiv.org/abs/1911.08731

**9. Confidence and limitations**
High confidence; foundational open problem underlying AI robustness and sample efficiency.

---

## 9. Mathematics Open Problems (`MATH-001` – `MATH-045`)

### MATH-001 — Benign Overfitting in Deep Nonlinear Feature-Learning Networks

- **Discipline:** Mathematics
- **Subfield:** Statistical Learning Theory & Overparameterized Models
- **Problem Category:** Generalization Theory
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct
- **Evidence Quality:** High (peer-reviewed linear theory + extensive empirical/kernel follow-ups)
- **Timeline Outlook:** 3–7 years
**Priority Score:** 3.52 / 5.00 *(Cap: 4, Comp: 3.5, Energy: 3, Sci: 4, Auto: 3, Tract: 3, Verif: 4)*

#### 1. Problem Statement
Establish necessary and sufficient mathematical conditions under which deep, nonlinear neural networks trained with gradient-based optimizers interpolate noisy training data (achieving zero training error) while simultaneously achieving vanishing excess test risk (benign overfitting) in genuine feature-learning (rich) regimes, rather than lazy/kernel regimes.

#### 2. Current State of Knowledge
In linear regression, Bartlett, Long, Lugosi, and Tsigler (*PNAS* 2020) characterized benign overfitting for minimum-$\ell_2$-norm interpolators via two notions of the effective rank of the data covariance matrix $\Sigma$: a large tail-eigenvalue sum to absorb label noise (variance condition) and small alignment of the true signal with those tail directions (bias condition). Subsequent work extended parts of this picture to random feature models, two-layer ReLU networks under near-orthogonal data, and Neural Tangent Kernel (NTK) regimes. However, a general characterization for multi-layer nonlinear networks undergoing active feature learning remains open.

#### 3. Why It Is Hard
- **Non-linearity and coupling:** Unlike linear or NTK models, feature-learning networks alter their effective data representation during training, coupling the covariance spectrum to the optimization trajectory.
- **Implicit bias dependence:** Benign vs. catastrophic overfitting depends delicately on the optimizer's implicit bias (SGD step size, batch noise, initialization scale), not just explicit norm minimization.
- **Classification vs. regression:** In classification, interpolating noisy labels interacts with max-margin geometry in ways that do not reduce to $\ell_2$-regression variance bounds.

#### 4. Key Literature & Anchors
- Bartlett, P. L., Long, P. M., Lugosi, G., & Tsigler, A. (2020). *Benign overfitting in linear regression*. PNAS, 117(48), 30063–30070. https://www.pnas.org/doi/10.1073/pnas.1907378117 (arXiv:1906.11300)
- Frei, S., Chatterji, N. S., & Bartlett, P. L. (2022). *Benign overfitting without linearity: Neural network classifiers trained by gradient descent for noisy linear data*. COLT 2022.

#### 5. Why Solving It Accelerates AI
A predictive theory of benign overfitting in deep nonlinear networks would eliminate trial-and-error hyperparameter tuning for overparameterized models, clarify when memorization harms vs. spares generalization, and guide architecture/regularization choices for noisy real-world datasets.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 8 — Enables principled design of architectures that generalize robustly under label noise and distribution shift.
- **Comp (Compute Efficiency):** 7 — Reduces wasted training runs searching for regularization/capacity sweet spots.
- **Energy (Energy Efficiency):** 6 — Cuts redundant hyperparameter sweeps.
- **Sci (Scientific Discovery):** 8 — Sharpens statistical guarantees for AI models trained on noisy experimental data.
- **Auto (Autonomy/Reasoning):** 6 — Improves reliability of self-supervised/noisy-label pipelines.
- **Tract (Tractability):** 6 — Linear/two-layer tools exist, but multi-layer feature learning is analytically hard.
- **Verif (Verifiability):** 8 — Yields testable spectral/rank predictions on real networks.

#### 7. Concrete Milestones Toward Resolution
1. Characterize benign overfitting for 2-layer nonlinear networks under general non-isotropic covariance and SGD.
2. Extend effective-rank conditions to deep networks with residual connections in the $\mu$P/rich feature-learning limit.
3. Prove tight separation between regimes where SGD induces benign vs. tempered/catastrophic overfitting.

#### 8. Failure Modes & Risks
Results may remain restricted to stylized Gaussian or near-orthogonal data models that fail to capture hierarchical natural language or vision distributions.

#### 9. Cross-Disciplinary Links
Links statistical learning theory, high-dimensional probability, random matrix theory, and optimization implicit bias.

---

---

### MATH-002 — First-Principles Derivation of Neural Scaling Laws Beyond Kernel Regimes

- **Discipline:** Mathematics
- **Subfield:** Statistical Learning Theory & Foundation Models
- **Problem Category:** Scaling Theory
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct
- **Evidence Quality:** High (peer-reviewed solvable models + empirical Chinchilla/Kaplan laws)
- **Timeline Outlook:** 2–5 years
**Priority Score:** 3.88 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 4, Sci: 3.5, Auto: 3.5, Tract: 3, Verif: 4.5)*

#### 1. Problem Statement
Derive empirical neural scaling laws ($L(N, D) \approx E + A N^{-\alpha} + B D^{-\beta}$) from first principles for deep, feature-learning architectures (such as Transformers trained on discrete/hierarchical data) rather than static random-feature or kernel approximations, and predict the exact exponents $\alpha, \beta$ and compute-optimal frontier from data structure.

#### 2. Current State of Knowledge
Bahri, Dyer, Kaplan, Lee, and Sharma (*PNAS* 2024; arXiv:2102.06701) classified scaling into variance-limited and resolution-limited regimes, linking exponents to intrinsic data manifold dimension $d$ and target smoothness $s$. Maloney, Roberts, and Sully (arXiv:2210.16859, 2022) constructed a solvable random-feature model where power-law data covariance spectra ($\lambda_i \propto i^{-a}$) translate into power-law test loss scaling in dual $(N, D)$ limits. However, both frameworks rely on fixed-feature/kernel approximations and cannot explain why feature-learning models achieve steeper exponents or sudden capability jumps.

#### 3. Why It Is Hard
- **Dynamic representation learning:** Feature-learning networks reshape their internal kernel during training, invalidating static spectral assumptions.
- **Discrete hierarchical data:** Natural language and reasoning data exhibit compositional, tree-like, or Zipfian structures poorly modeled by smooth manifolds or Gaussian covariance matrices.
- **Emergent transitions:** Power-law loss curves mask sharp phase transitions on downstream reasoning tasks.

#### 4. Key Literature & Anchors
- Bahri, Y., Dyer, E., Kaplan, J., Lee, J., & Sharma, U. (2024). *Explaining neural scaling laws*. PNAS, 121(27), e2311878121. https://www.pnas.org/doi/10.1073/pnas.2311878121 (arXiv:2102.06701)
- Maloney, A., Roberts, D. A., & Sully, J. (2022). *A solvable model of neural scaling laws*. arXiv preprint arXiv:2210.16859.

#### 5. Why Solving It Accelerates AI
A rigorous theory of feature-learning scaling laws would allow labs to predict compute-optimal allocations, data-filtering gains, and architectural scaling exponents analytically before spending \$100M+ on frontier training runs.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 8 — Guides architectural and data-curation choices that steepen scaling exponents.
- **Comp (Compute Efficiency):** 9 — Directly optimizes compute-optimal parameter/token allocation at frontier scale.
- **Energy (Energy Efficiency):** 8 — Prevents massive wasted pretraining runs.
- **Sci (Scientific Discovery):** 7 — Connects statistical mechanics and nonparametric statistics to foundation models.
- **Auto (Autonomy/Reasoning):** 7 — Predicts when reasoning capabilities emerge as a function of scale and data structure.
- **Tract (Tractability):** 6 — Solvable toy models exist; generalizing to deep Transformers is hard.
- **Verif (Verifiability):** 9 — Immediately testable against empirical scaling curves.

#### 7. Concrete Milestones Toward Resolution
1. Solve scaling exponents for 2-layer feature-learning networks on hierarchical/compositional synthetic distributions.
2. Incorporate optimization dynamics (learning rate schedules, batch size) into joint $(N, D, C)$ scaling derivations.
3. Establish theoretical conditions under which data-pruning or synthetic data breaks classical power-law bottlenecks.

#### 8. Failure Modes & Risks
Empirical scaling exponents may depend on idiosyncratic engineering details (tokenization, mixture weights) that resist clean universal mathematical laws.

#### 9. Cross-Disciplinary Links
Bridges statistical learning theory, random matrix theory, statistical mechanics, and foundation model engineering.

---

---

### MATH-003 — Exact Circuit-Complexity Characterization of Bounded-Precision Transformers

- **Discipline:** Mathematics
- **Subfield:** Theoretical Computer Science & Foundation Model Theory
- **Problem Category:** Expressivity & Complexity Bounds
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct
- **Evidence Quality:** High (peer-reviewed TACL/ICLR theorems)
- **Timeline Outlook:** 3–6 years
**Priority Score:** 3.73 / 5.00 *(Cap: 4.5, Comp: 3.5, Energy: 3, Sci: 3.5, Auto: 4.5, Tract: 2.5, Verif: 4)*

#### 1. Problem Statement
Determine the exact circuit complexity class of fixed-depth, log-precision Transformer architectures (matching upper and lower bounds within $\mathsf{TC}^0$), and characterize the minimal chain-of-thought (CoT) or recurrence depth required to cross into $\mathsf{NC}^1$, $\mathsf{L}$, or $\mathsf{P}$ under realistic training and precision constraints.

#### 2. Current State of Knowledge
Merrill and Sabharwal (*TACL* 2023, *The Parallelism Tradeoff: Limitations of Log-Precision Transformers*) proved that constant-depth, log-precision Transformers with softmax attention can be simulated by uniform $\mathsf{TC}^0$ circuits. Assuming $\mathsf{TC}^0 \subsetneq \mathsf{NC}^1$, standard Transformers cannot solve $\mathsf{NC}^1$-complete problems (e.g., general Boolean formula evaluation or regular language recognition) in a single forward pass. In follow-up work (*ICLR* 2024, *The Expressive Power of Transformers with Chain of Thought*), Merrill and Sabharwal showed that $T(n)$ CoT steps elevate expressivity toward $\mathsf{TIME}(T(n))$, but exact matching lower bounds inside $\mathsf{TC}^0$ and tight finite-context trade-offs remain open.

#### 3. Why It Is Hard
- **Unresolved complexity separations:** Proving strict separations such as $\mathsf{TC}^0 \neq \mathsf{NC}^1$ is a notorious open barrier in circuit complexity.
- **Continuous vs. discrete precision:** Softmax attention operates over floating-point/log-precision reals, creating subtle gaps between uniform threshold circuits and realistic attention heads.
- **Expressivity vs. learnability:** Even when a Transformer *can* express a circuit with CoT, gradient descent may fail to learn the state-tracking transition.

#### 4. Key Literature & Anchors
- Merrill, W., & Sabharwal, A. (2023). *The parallelism tradeoff: Limitations of log-precision transformers*. Transactions of the Association for Computational Linguistics (TACL), 11, 531–545. https://aclanthology.org/2023.tacl-1.31/
- Merrill, W., & Sabharwal, A. (2024). *The expressive power of transformers with chain of thought*. ICLR 2024. arXiv:2310.07923.

#### 5. Why Solving It Accelerates AI
Clarifying the exact computational boundaries of attention vs. CoT/recurrence directly informs hybrid architectures (e.g., state-space + attention, looped Transformers) that overcome serial reasoning bottlenecks without sacrificing parallel training.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 9 — Identifies architectural bottlenecks in multi-step algorithmic and formal reasoning.
- **Comp (Compute Efficiency):** 7 — Guides minimal CoT token budgets and hybrid recurrence designs.
- **Energy (Energy Efficiency):** 6 — Avoids brute-force CoT token generation where architectural state suffices.
- **Sci (Scientific Discovery):** 7 — Advances circuit complexity and formal language theory.
- **Auto (Autonomy/Reasoning):** 9 — Directly governs serial state-tracking required for autonomous planning and coding.
- **Tract (Tractability):** 5 — Conditional on $\mathsf{TC}^0 \subsetneq \mathsf{NC}^1$ for unconditional separations, though exact Transformer-vs-$\mathsf{TC}^0$ characterizations are tractable.
- **Verif (Verifiability):** 8 — Predictions are testable via synthetic state-tracking and formal-language benchmarks.

#### 7. Concrete Milestones Toward Resolution
1. Establish whether realistic softmax Transformers equal all of uniform $\mathsf{TC}^0$ or form a strict subclass.
2. Characterize exact CoT length vs. depth trade-offs for $\mathsf{NC}^1$ and $\mathsf{NL}$ tasks.
3. Prove learnability separations showing which $\mathsf{TC}^0$/CoT circuits are reachable by gradient descent.

#### 8. Failure Modes & Risks
Asymptotic circuit bounds may not bind at practical context lengths (e.g., $10^5$–$10^6$ tokens) where constant-depth circuits with large width emulate bounded-depth serial computation.

#### 9. Cross-Disciplinary Links
Connects circuit complexity, automata theory, formal verification, and foundation model architecture design.

---

---

### MATH-004 — Mathematical Theory of Non-Linear In-Context Learning and Mesa-Optimization Dynamics

- **Discipline:** Mathematics
- **Subfield:** Learning Theory & Transformer Dynamics
- **Problem Category:** Algorithmic Learning Theory
- **Status:** Open
- **Research Maturity:** Emerging / Active
- **AI Relevance:** Direct
- **Evidence Quality:** Moderate-High (ICML/NeurIPS theory on linear models; nonlinear case open)
- **Timeline Outlook:** 3–6 years
**Priority Score:** 3.70 / 5.00 *(Cap: 4.5, Comp: 3.5, Energy: 3, Sci: 3.5, Auto: 4, Tract: 3, Verif: 4)*

#### 1. Problem Statement
Prove when and why pre-training a multi-layer nonlinear Transformer with gradient descent converges to weights that implement iterative optimization (mesa-optimization) or Bayes-optimal inference in-context for general nonlinear, compositional, and non-Gaussian task distributions.

#### 2. Current State of Knowledge
Garg, Tsipras, Liang, and Valiant (*NeurIPS* 2022) showed empirically that Transformers can learn linear and simple nonlinear function classes in-context at Bayes-optimal rates. Von Oswald et al. (*ICML* 2023) proved that a single linear self-attention layer can explicitly implement one step of gradient descent on linear regression, and subsequent works (e.g., Ahn et al. 2023) extended this to preconditioned GD. However, current proofs largely rely on linear attention, hand-constructed weights, or linear regression tasks; a general theory covering softmax attention, MLP layers, and pre-training optimization dynamics on nonlinear tasks is lacking.

#### 3. Why It Is Hard
- **Non-convex pre-training:** Explaining *why* pre-training gradient descent discovers an in-context optimizer rather than memorizing training tasks requires analyzing coupled multi-layer Transformer loss landscapes.
- **Unifying Bayesian & optimization views:** It remains unclear mathematically when ICL behaves as implicit Bayesian posterior averaging over a prior vs. active gradient-based mesa-optimization.
- **Nonlinear softmax coupling:** Softmax normalization introduces exponential non-linearities that break clean algebraic equivalence to linear GD steps.

#### 4. Key Literature & Anchors
- Garg, S., Tsipras, D., Liang, P., & Valiant, G. (2022). *What can transformers learn in-context? A case study of simple function classes*. NeurIPS 2022. arXiv:2208.01066.
- von Oswald, J., Niklasson, E., Randazzo, E., Sacramento, J., Mordvintsev, A., Zhmoginov, A., & Vladymyrov, M. (2023). *Transformers learn in-context by gradient descent*. ICML 2023. arXiv:2212.07677.

#### 5. Why Solving It Accelerates AI
Understanding the mathematical mechanism of ICL enables principled pre-training curricula, task-diversity design, and architectural modifications (e.g., looped/recursive attention) that dramatically improve few-shot adaptation without fine-tuning.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 9 — Unlocks stronger few-shot and zero-shot generalization in foundation models.
- **Comp (Compute Efficiency):** 7 — Reduces need for expensive fine-tuning when ICL suffices.
- **Energy (Energy Efficiency):** 6 — Fewer fine-tuning runs needed for downstream adaptation.
- **Sci (Scientific Discovery):** 7 — Clarifies meta-learning and Bayesian inference in neural architectures.
- **Auto (Autonomy/Reasoning):** 8 — Improves reliability of agents adapting to novel environments in-context.
- **Tract (Tractability):** 6 — Linear-attention proofs provide templates, but softmax + MLPs add substantial difficulty.
- **Verif (Verifiability):** 8 — Mechanistic predictions can be probed directly in trained Transformers.

#### 7. Concrete Milestones Toward Resolution
1. Prove global convergence of pre-training GD to GD-implementing weights for 1–2 layer softmax Transformers on linear/ridge tasks.
2. Extend ICL-as-optimization theorems to nonlinear kernel/feature-learning function classes.
3. Establish a unified mathematical theorem characterizing the transition between Bayesian prior retrieval and active mesa-optimization.

#### 8. Failure Modes & Risks
Real LLM in-context learning may rely on heterogeneous mixtures of induction heads, retrieval, and approximate heuristics that do not cleanly reduce to a single optimization algorithm.

#### 9. Cross-Disciplinary Links
Connects meta-learning, Bayesian statistics, non-convex optimization, and mechanistic interpretability.

---

---

### MATH-005 — Phase-Transition Dynamics and Generalization Speed in Grokking

- **Discipline:** Mathematics
- **Subfield:** Optimization Dynamics & Statistical Physics of Learning
- **Problem Category:** Dynamical Systems & Generalization
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct
- **Evidence Quality:** High (ICLR/NeurIPS papers + mechanistic reverse-engineering)
- **Timeline Outlook:** 2–5 years
**Priority Score:** 3.58 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 3.5, Sci: 3.5, Auto: 3.5, Tract: 3, Verif: 4)*

#### 1. Problem Statement
Formulate a rigorous, predictive dynamical-systems theory for *grokking*—predicting the exact critical time $t_{\text{grok}}$ and parameter/regularization phase boundaries at which a neural network transitions abruptly from memorization to generalization—for general multi-layer architectures beyond modular arithmetic.

#### 2. Current State of Knowledge
Power et al. (arXiv:2201.02177, 2022) discovered delayed generalization ("grokking") on algorithmic datasets. Nanda et al. (*ICLR* 2023) reverse-engineered modular-addition networks to show a transition from memorization to Fourier-based trigonometric circuits. Liu et al. (*NeurIPS* 2022) proposed an effective physics-inspired theory ("Goldilocks zone"), and subsequent work framed grokking as a transition from lazy (NTK) to rich feature-learning dynamics. Yet rigorous, non-heuristic proofs predicting $t_{\text{grok}}$ and separating memorization vs. generalization manifolds in general architectures remain incomplete.

#### 3. Why It Is Hard
- **Multi-timescale non-convexity:** Grokking involves slow drift along zero-training-loss manifolds driven by subtle weight-decay or curvature pressures, spanning orders of magnitude in time.
- **Manifold competition:** Analyzing the competition between high-capacity memorizing basins and low-complexity generalizing basins requires global landscape geometry, not local Taylor expansions.

#### 4. Key Literature & Anchors
- Power, A., Burda, Y., Edwards, H., Babuschkin, I., & Misra, V. (2022). *Grokking: Generalization beyond overfitting on small algorithmic datasets*. arXiv preprint arXiv:2201.02177.
- Liu, Z., Kitouni, O., Nolte, N. S., Michaud, E., Tegmark, M., & Williams, M. (2022). *Towards understanding grokking: An effective theory of representation learning*. NeurIPS 2022.
- Nanda, N., Chan, L., Lieberum, T., Smith, J., & Steinhardt, J. (2023). *Progress measures for grokking via mechanistic interpretability*. ICLR 2023. arXiv:2301.05217.

#### 5. Why Solving It Accelerates AI
Understanding delayed phase transitions would allow practitioners to trigger generalization early (eliminating wasted compute on late-stage training) and detect when models are silently transitioning from memorization to structured algorithmic reasoning.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 7 — Improves algorithmic and compositional generalization in reasoning models.
- **Comp (Compute Efficiency):** 8 — Eliminates orders of magnitude of wasted post-memorization training steps.
- **Energy (Energy Efficiency):** 7 — Shorter training schedules to reach generalization.
- **Sci (Scientific Discovery):** 7 — Bridges non-equilibrium statistical mechanics and deep learning.
- **Auto (Autonomy/Reasoning):** 7 — Clarifies how symbolic/algorithmic circuits emerge in neural weights.
- **Tract (Tractability):** 6 — Solvable in 2-layer homogeneous models; harder for Transformers.
- **Verif (Verifiability):** 8 — Directly measurable via progress metrics and transition-time predictions.

#### 7. Concrete Milestones Toward Resolution
1. Prove exact scaling laws for $t_{\text{grok}}$ as a function of weight decay, learning rate, and dataset size in 2-layer ReLU/quadratic networks.
2. Characterize progress measures (e.g., spectral/Fourier norms, RLCT drops) that provably precede generalization spikes.
3. Design principled optimizers or schedules that collapse $t_{\text{grok}}$ without sacrificing final accuracy.

#### 8. Failure Modes & Risks
Grokking may be an artifact of small algorithmic datasets and specific weight-decay regimes that plays a minor role in large-scale, non-repeating web pretraining.

#### 9. Cross-Disciplinary Links
Connects dynamical systems, statistical physics, singular learning theory, and mechanistic interpretability.

---

---

### MATH-006 — Sample Complexity and Minimax Optimality of Diffusion Models Without Smoothness or Log-Concavity

- **Discipline:** Mathematics
- **Subfield:** Statistical Learning Theory & Generative Modeling
- **Problem Category:** Sample & Computational Complexity
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct
- **Evidence Quality:** High (peer-reviewed ALT/ICLR/ICML papers)
- **Timeline Outlook:** 2–5 years
**Priority Score:** 3.77 / 5.00 *(Cap: 4, Comp: 4, Energy: 3.5, Sci: 4, Auto: 3, Tract: 4, Verif: 4)*

#### 1. Problem Statement
Establish tight, dimension-free (or intrinsic-dimension-dependent) end-to-end sample and iteration complexity bounds for score-based diffusion models on general manifold-supported, non-smooth, and multimodal data distributions, jointly accounting for score estimation, neural approximation, and SDE/ODE discretization.

#### 2. Current State of Knowledge
Lee, Lu, and Tan (*ALT* 2023) and Chen, Lee, and Lu (*ICLR* 2023) proved polynomial-time sampling convergence for diffusion models assuming accurate $L^2$ score estimates without log-concavity. Oko, Akiyama, and Suzuki (*ICML* 2023) showed minimax optimality of diffusion models over Besov spaces and adaptation to low-dimensional linear/smooth subspaces. However, full end-to-end bounds that simultaneously avoid ambient dimension $d$ in *both* statistical score estimation and discretization for general curved manifolds, discrete/categorical data, or non-smooth densities remain open.

#### 3. Why It Is Hard
- **Score blow-up near $t \to 0$:** As the diffusion time approaches zero on manifold-supported data, the score function $\nabla \log p_t(x)$ diverges as $O(1/t)$, complicating both neural approximation and discretization error control.
- **Optimization vs. statistical error:** Current minimax bounds assume exact empirical risk minimization of the score-matching loss, ignoring non-convex SGD optimization error.

#### 4. Key Literature & Anchors
- Chen, H., Lee, H., & Lu, J. (2023). *Improved analysis of score-based generative modeling: User-friendly bounds under minimal smoothness assumptions*. ICML 2023 / arXiv:2211.01916.
- Oko, K., Akiyama, S., & Suzuki, T. (2023). *Diffusion models are minimax optimal distribution estimators*. ICML 2023. https://proceedings.mlr.press/v202/oko23a.html
- Lee, H., Lu, J., & Tan, Y. (2023). *Convergence of score-based generative modeling for general data distributions*. ALT 2023.

#### 5. Why Solving It Accelerates AI
Tighter theoretical bounds for manifold-supported and discrete diffusion directly guide noise-schedule design, probability-flow ODE step-size schedules, and few-step distillation for image, video, molecular, and protein generation.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 8 — Improves generative fidelity on structured scientific/multimodal manifolds.
- **Comp (Compute Efficiency):** 8 — Guides minimal sampling steps and optimal noise schedules.
- **Energy (Energy Efficiency):** 7 — Reduces inference compute of large diffusion/flow models.
- **Sci (Scientific Discovery):** 8 — Directly impacts molecular/protein/materials generative modeling.
- **Auto (Autonomy/Reasoning):** 6 — Supports generative world models and planning rollouts.
- **Tract (Tractability):** 8 — Strong recent progress in SDE/Besov analysis makes near-term closure realistic.
- **Verif (Verifiability):** 8 — Quantitative convergence rates are testable on synthetic manifold benchmarks.

#### 7. Concrete Milestones Toward Resolution
1. Prove intrinsic-dimension-only discretization and score-estimation bounds for general smooth curved Riemannian manifolds.
2. Extend minimax sample complexity guarantees to discrete/masked diffusion models (for text and biological sequences).
3. Incorporate non-convex optimization error of neural score networks into end-to-end bounds.

#### 8. Failure Modes & Risks
Worst-case minimax bounds over Besov classes may be overly pessimistic compared to structured natural data, limiting practical guidance.

#### 9. Cross-Disciplinary Links
Connects stochastic differential equations, nonparametric statistics, differential geometry, and generative AI.

---

---

### MATH-007 — Expressivity vs. Efficient Learnability Gaps in Cryptographic and Parity-Type Neural Functions

- **Discipline:** Mathematics
- **Subfield:** Learning Theory & Complexity
- **Problem Category:** Computational Learning Limits
- **Status:** Open
- **Research Maturity:** Established Foundation
- **AI Relevance:** Direct
- **Evidence Quality:** High (peer-reviewed ICML/COLT/STOC results)
- **Timeline Outlook:** 4–8 years
**Priority Score:** 3.60 / 5.00 *(Cap: 4, Comp: 3.5, Energy: 3, Sci: 3.5, Auto: 4, Tract: 3, Verif: 4)*

#### 1. Problem Statement
Characterize precisely which function classes are both *expressible* by polynomial-size neural networks and *efficiently learnable* by gradient-based methods (SGD/Adam) vs. those separated by Statistical Query (SQ) or cryptographic hardness barriers, and identify natural structural priors on data distributions that collapse this gap.

#### 2. Current State of Knowledge
Shalev-Shwartz, Shamir, and Shammah (*ICML* 2017) demonstrated that simple parities and cryptographic-like functions, though easily represented by small neural networks, cause gradient-based learning to fail exponentially due to vanishing gradient variance (the SQ dimension barrier). Subsequent work (e.g., Abbe et al. on leap complexity / staircase functions) mapped out which sparse Boolean polynomials are learnable by SGD in polynomial time vs. requiring superpolynomial samples/steps. However, a complete characterization of the gradient-learnable frontier for multi-layer architectures and structured (non-uniform) input distributions remains open.

#### 3. Why It Is Hard
- **Algorithm-dependent hardness:** Standard SQ lower bounds apply to noisy/statistical-query algorithms, whereas mini-batch SGD on *fixed* datasets can sometimes exploit higher-order correlations or batch reuse to beat SQ bounds.
- **Distribution sensitivity:** Real-world data is far from uniform on the hypercube $\{ \pm 1 \}^d$, and characterizing structural data properties that bypass parity hardness is subtle.

#### 4. Key Literature & Anchors
- Shalev-Shwartz, S., Shamir, O., & Shammah, S. (2017). *Failures of gradient-based deep learning*. ICML 2017. https://proceedings.mlr.press/v70/shalev-shwartz17a.html
- Abbe, E., Boix-Adserà, E., & Misiakiewicz, T. (2023). *Sgd learning on neural networks: leap complexity and saddle-to-saddle dynamics*. COLT 2023. arXiv:2302.11055.

#### 5. Why Solving It Accelerates AI
Understanding exactly when gradient descent hits cryptographic/SQ walls explains why neural networks fail on certain algorithmic, cryptographic, or formal-reasoning tasks—and tells us when architecture changes, curriculum learning, or intermediate supervision (e.g., scratchpads) are mathematically necessary.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 8 — Reveals fundamental limits of end-to-end gradient training and how curricula/supervision bypass them.
- **Comp (Compute Efficiency):** 7 — Prevents wasted compute trying to brute-force unlearnable targets without intermediate supervision.
- **Energy (Energy Efficiency):** 6 — Saves compute on doomed training setups.
- **Sci (Scientific Discovery):** 7 — Clarifies learnability limits for inverse problems and symbolic laws.
- **Auto (Autonomy/Reasoning):** 8 — Directly explains why multi-step intermediate supervision (CoT/process rewards) is needed for hard reasoning.
- **Tract (Tractability):** 6 — Leap-complexity results show concrete progress, though general non-uniform distributions remain hard.
- **Verif (Verifiability):** 8 — Testable via synthetic parity/staircase and algorithmic benchmarks.

#### 7. Concrete Milestones Toward Resolution
1. Extend leap-complexity characterizations from 2-layer networks on uniform inputs to deep Transformers on structured/sequential inputs.
2. Separate the power of reused-batch SGD from single-pass SQ algorithms on realistic function classes.
3. Prove how curriculum/intermediate-token supervision provably reduces leap complexity to $O(1)$.

#### 8. Failure Modes & Risks
Average-case natural distributions may rarely exhibit worst-case parity/SQ pathologies, making the gap less predictive for natural language than for symbolic reasoning.

#### 9. Cross-Disciplinary Links
Bridges computational complexity, cryptography, statistical query learning, and curriculum learning.

---

---

### MATH-008 — Global Convergence of Edge-of-Stability Dynamics and Central Flows in Large-Step Gradient Descent

- **Discipline:** Mathematics
- **Subfield:** Optimization Theory & Dynamical Systems
- **Problem Category:** Non-Convex Optimization
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct
- **Evidence Quality:** High (peer-reviewed ICLR papers)
- **Timeline Outlook:** 2–5 years
**Priority Score:** 3.73 / 5.00 *(Cap: 3.5, Comp: 4.5, Energy: 4, Sci: 3.5, Auto: 2.5, Tract: 4, Verif: 4.5)*

#### 1. Problem Statement
Prove global convergence and implicit regularization guarantees for gradient descent (and Adam/momentum) operating in the *Edge of Stability* (EoS) regime ($\lambda_{\max}(\nabla^2 L) \approx 2/\eta$), where classical descent-lemma assumptions ($\eta < 2/L$) are violated.

#### 2. Current State of Knowledge
Cohen et al. (*ICLR* 2021) discovered that full-batch gradient descent on deep networks undergoes progressive sharpening until Hessian sharpness hits $2/\eta$, then hovers at $2/\eta$ while the loss decreases non-monotonically. Damian, Nichani, and Lee (*ICLR* 2023) explained this locally via *self-stabilization* using a cubic Taylor expansion: oscillations along the top Hessian eigenvector induce a third-order drift that reduces sharpness. Follow-up work introduced *central flows* (Cohen et al. 2024/2025) to track the time-averaged trajectory. However, global convergence rates, generalization effects, and extensions to stochastic mini-batch SGD and adaptive optimizers (Adam) remain open.

#### 3. Why It Is Hard
- **Failure of classical descent lemmas:** Standard optimization proofs require monotonic loss decrease per step, which fails completely at EoS.
- **Multi-timescale oscillations:** Dynamics combine fast period-2 oscillations along sharp directions with slow drift along flat valleys, requiring singular perturbation or averaging theory.
- **Adaptive preconditioning:** Adam/RMSProp dynamically rescale coordinates, creating a moving stability threshold.

#### 4. Key Literature & Anchors
- Cohen, J. M., Kaur, S., Li, Y., Kolter, J. Z., & Talwalkar, A. (2021). *Gradient descent on neural networks typically occurs at the edge of stability*. ICLR 2021. arXiv:2103.00065.
- Damian, A., Nichani, E., & Lee, J. D. (2023). *Self-stabilization: The implicit bias of gradient descent at the edge of stability*. ICLR 2023. arXiv:2209.15594.

#### 5. Why Solving It Accelerates AI
Large learning rates are empirically essential for fast training and flat-minima generalization. A rigorous EoS theory would enable principled learning-rate schedules and optimizers that harness self-stabilization without instability spikes in large-scale training.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 7 — Improves optimizer stability and generalization at scale.
- **Comp (Compute Efficiency):** 9 — Enables maximally aggressive stable learning rates, speeding up convergence.
- **Energy (Energy Efficiency):** 8 — Directly reduces training wall-clock time and energy per run.
- **Sci (Scientific Discovery):** 7 — Advances non-smooth/large-step dynamical systems in optimization.
- **Auto (Autonomy/Reasoning):** 5 — Indirect via better foundation model training.
- **Tract (Tractability):** 8 — Self-stabilization and central flows provide strong analytical footholds.
- **Verif (Verifiability):** 9 — Sharpness and loss oscillations are directly observable in training logs.

#### 7. Concrete Milestones Toward Resolution
1. Prove global convergence of central-flow approximations for 2-layer and deep homogeneous networks.
2. Extend self-stabilization analysis to mini-batch SGD and momentum (heavy-ball/Nesterov).
3. Derive adaptive EoS stability conditions and implicit bias for AdamW.

#### 8. Failure Modes & Risks
In small-batch SGD, gradient noise may dominate deterministic EoS oscillations, making full-batch EoS mechanisms secondary in some regimes.

#### 9. Cross-Disciplinary Links
Connects numerical optimization, bifurcation/averaging theory in dynamical systems, and deep learning training stability.

---

---

### MATH-009 — Tractable Subclasses and Equilibria in Nonconvex-Nonconcave Min-Max Optimization

- **Discipline:** Mathematics
- **Subfield:** Optimization & Game Theory
- **Problem Category:** Computational Complexity & Optimization
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct
- **Evidence Quality:** High (peer-reviewed STOC/ICML results)
- **Timeline Outlook:** 3–7 years
**Priority Score:** 3.60 / 5.00 *(Cap: 4, Comp: 3.5, Energy: 3, Sci: 3.5, Auto: 4, Tract: 3, Verif: 4)*

#### 1. Problem Statement
Identify broad, practically relevant structural subclasses of nonconvex-nonconcave min-max optimization problems (and alternative local equilibrium concepts) that admit polynomial-time first-order convergence guarantees, bypassing the $\mathrm{PPAD}$-completeness and exponential query lower bounds of the general problem.

#### 2. Current State of Knowledge
Daskalakis, Skoulakis, and Zampetakis (*STOC* 2021) proved that finding an $\varepsilon$-approximate local min-max point of a smooth, constrained nonconvex-nonconcave objective is $\mathrm{PPAD}$-complete and requires exponentially many first-order oracle queries in the dimension $d$. This ruled out universal polynomial-time first-order algorithms for general adversarial games. Subsequent work explored restricted settings (Polyak-Łojasiewicz conditions, weak Minty variational inequalities, two-timescale GDA), yet most realistic deep-learning games (adversarial robustness, GANs, multi-agent RL) violate these restrictive conditions.

#### 3. Why It Is Hard
- **Cycling and chaos:** First-order gradient descent-ascent (GDA) exhibits limit cycles and chaotic attractors even in low-dimensional nonconvex-nonconcave games.
- **Hardness barrier:** Any general-purpose structural assumption must be weak enough to include neural-network games while strong enough to avoid $\mathrm{PPAD}$ reductions.

#### 4. Key Literature & Anchors
- Daskalakis, C., Skoulakis, S., & Zampetakis, M. (2021). *The complexity of constrained min-max optimization*. STOC 2021. arXiv:2009.09623.
- Diakonikolas, J., Daskalakis, C., & Jordan, M. I. (2021). *Efficient methods for structured nonconvex-nonconcave min-max optimization*. AISTATS 2021.

#### 5. Why Solving It Accelerates AI
Min-max optimization underpins adversarial robustness, multi-agent RL, RLHF/game-theoretic alignment, and generative adversarial training. Identifying tractable game structures and stable algorithms directly eliminates training collapse and cycling.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 8 — Stabilizes adversarial training, multi-agent self-play, and game-theoretic alignment.
- **Comp (Compute Efficiency):** 7 — Eliminates wasted compute from cycling/oscillating min-max runs.
- **Energy (Energy Efficiency):** 6 — Fewer failed/restarted adversarial training runs.
- **Sci (Scientific Discovery):** 7 — Advances variational inequalities and algorithmic game theory.
- **Auto (Autonomy/Reasoning):** 8 — Critical for multi-agent equilibria and robust autonomous decision-making.
- **Tract (Tractability):** 6 — General case is $\mathrm{PPAD}$-complete, so progress requires sharp structural characterizations.
- **Verif (Verifiability):** 8 — Convergence to local equilibria is verifiable on standard benchmarks.

#### 7. Concrete Milestones Toward Resolution
1. Characterize minimal interaction-dominance or curvature conditions satisfied by neural adversarial games.
2. Prove polynomial-time convergence for extragradient/optimistic methods under weaker Minty-like conditions.
3. Establish complexity classification of alternative solution concepts (e.g., Stackelberg/greedy adversarial equilibria).

#### 8. Failure Modes & Risks
Natural neural min-max objectives may inherently contain $\mathrm{PPAD}$-hard instances, meaning no clean structural condition captures practical training.

#### 9. Cross-Disciplinary Links
Bridges mathematical optimization, algorithmic game theory, complexity theory ($\mathrm{PPAD}$), and adversarial ML.

---

---

### MATH-010 — Global Convergence of Policy Gradient Methods Under Nonlinear Function Approximation and Partial Observability

- **Discipline:** Mathematics
- **Subfield:** Reinforcement Learning & Stochastic Control
- **Problem Category:** Optimization & Sample Complexity
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct
- **Evidence Quality:** High (peer-reviewed JMLR/COLT foundations)
- **Timeline Outlook:** 3–6 years
**Priority Score:** 3.92 / 5.00 *(Cap: 4.5, Comp: 4, Energy: 3.5, Sci: 3.5, Auto: 4.5, Tract: 3, Verif: 4)*

#### 1. Problem Statement
Establish global convergence rates and polynomial sample complexity bounds for policy gradient (PG), natural policy gradient (NPG), and actor-critic methods when policies and value functions are parameterized by nonlinear deep neural networks, particularly in partially observable (POMDP) and long-horizon settings.

#### 2. Current State of Knowledge
Agarwal, Kakade, Lee, and Mahajan (*JMLR* 2021) proved that despite non-concavity, exact PG and NPG converge globally to optimal policies in tabular MDPs, and established distribution-shift-aware bounds for log-linear/restricted policy classes via a concentrability/distribution-mismatch condition number. Subsequent works extended parts of this analysis to linear MDPs and two-timescale actor-critic. However, for general nonlinear neural policies, non-Markovian/POMDP observations, and unknown exploration distributions, global convergence without unrealistic concentrability assumptions remains open.

#### 3. Why It Is Hard
- **Non-stationary state distributions:** Updating the policy changes the visitation distribution, coupling optimization with exploration.
- **Partial observability:** In POMDPs, optimal policies require memory/history dependence, rendering the policy optimization landscape non-smooth and potentially NP-hard in the worst case.
- **Function approximation error:** Neural approximation errors compound across horizons unless controlled by structural MDP properties.

#### 4. Key Literature & Anchors
- Agarwal, A., Kakade, S. M., Lee, J. D., & Mahajan, G. (2021). *On the theory of policy gradient methods: Optimality, approximation, and distribution shift*. JMLR, 22(98), 1–76. https://jmlr.org/papers/v22/19-736.html
- Liu, Q., Chung, A., Szepesvári, C., & Jin, C. (2022). *When is partially observable reinforcement learning not scary?* COLT 2022.

#### 5. Why Solving It Accelerates AI
Policy gradient methods (PPO, GRPO, REINFORCE variants) are the backbone of RLHF, reasoning-model RL, and robotic control. Rigorous convergence guarantees under neural approximation would eliminate reward hacking, collapse, and sample inefficiency.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 9 — Directly improves RL for reasoning models, robotics, and sequential control.
- **Comp (Compute Efficiency):** 8 — Reduces massive rollout sample complexity in RL post-training.
- **Energy (Energy Efficiency):** 7 — Fewer environment/rollout evaluations needed.
- **Sci (Scientific Discovery):** 7 — Advances stochastic control and sequential decision theory.
- **Auto (Autonomy/Reasoning):** 9 — Central to autonomous agents learning in partially observable worlds.
- **Tract (Tractability):** 6 — Linear/tabular tools exist; nonlinear + POMDP is substantially harder.
- **Verif (Verifiability):** 8 — Testable on controlled continuous-control and reasoning-RL benchmarks.

#### 7. Concrete Milestones Toward Resolution
1. Relax global concentrability assumptions via exploratory/optimistic policy-gradient bonuses in neural settings.
2. Prove polynomial convergence for NPG/actor-critic in observable/weakly-revealing POMDPs with recurrent/Transformer policies.
3. Quantify variance-reduction and KL-regularization effects (e.g., PPO/GRPO) on global convergence speed.

#### 8. Failure Modes & Risks
Worst-case POMDP lower bounds may force structural assumptions that are too narrow to describe open-ended language or robotics tasks.

#### 9. Cross-Disciplinary Links
Connects reinforcement learning theory, stochastic optimal control, non-convex optimization, and information-theoretic exploration.

---

---

### MATH-011 — Tight Complexity Bounds for Nonconvex-Strongly-Convex and Nonconvex-Nonconvex Bilevel Optimization

- **Discipline:** Mathematics
- **Subfield:** Mathematical Optimization
- **Problem Category:** Oracle Complexity & Algorithms
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct
- **Evidence Quality:** High (peer-reviewed ICML/NeurIPS/arXiv papers)
- **Timeline Outlook:** 2–5 years
**Priority Score:** 3.60 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 3.5, Sci: 3, Auto: 3.5, Tract: 4, Verif: 4)*

#### 1. Problem Statement
Determine tight matching upper and lower oracle complexity bounds (with respect to condition number $\kappa$, accuracy $\varepsilon$, and problem dimension) for deterministic and stochastic bilevel optimization in both nonconvex-strongly-convex and nonconvex-nonconvex regimes, particularly using purely first-order oracles (without Hessian-vector products).

#### 2. Current State of Knowledge
Ji, Yang, and Liang (*ICML* 2021) established early non-asymptotic complexity bounds for bilevel optimization using hypergradient estimation. Kwon et al. (*ICML* 2023) introduced fully first-order stochastic bilevel methods avoiding second-order derivatives. More recently, Ji (arXiv:2511.19656) derived $\Omega(\kappa^{3/2}\varepsilon^{-2})$ lower bounds for nonconvex-strongly-convex bilevel optimization with first-order oracles. However, matching upper/lower bounds across stochastic, finite-sum, and nonconvex-nonconvex settings (where the lower-level problem has multiple minima or constraints) remain open.

#### 3. Why It Is Hard
- **Implicit differentiation:** Computing hypergradients requires inverting the lower-level Hessian $(\nabla_{yy}^2 g)^{-1}$, which introduces ill-conditioning ($\kappa$ amplification) and bias in stochastic settings.
- **Non-uniqueness in lower level:** When the lower-level objective is nonconvex, the solution set $S(x)$ is multi-valued, making the upper-level objective non-differentiable or discontinuous.

#### 4. Key Literature & Anchors
- Ji, K., Yang, J., & Liang, Y. (2021). *Bilevel optimization: Convergence analysis and enhanced design*. ICML 2021. https://proceedings.mlr.press/v139/ji21c.html
- Kwon, J., Kwon, D., Wright, S., & Nowak, R. D. (2023). *A fully first-order method for stochastic bilevel optimization*. ICML 2023. arXiv:2301.10945.
- Ji, K. (2025). *Lower complexity bounds for nonconvex-strongly-convex bilevel optimization with first-order oracles*. arXiv:2511.19656.

#### 5. Why Solving It Accelerates AI
Bilevel optimization is the mathematical core of hyperparameter optimization, meta-learning, neural architecture search, data-reweighting, and Stackelberg alignment/RLHF. Faster, Hessian-free algorithms with optimal $\kappa$-dependence directly cut training costs.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 7 — Improves meta-learning, automated data curation, and hyperparameter adaptation.
- **Comp (Compute Efficiency):** 8 — Eliminates expensive Hessian-vector products and inner-loop iterations.
- **Energy (Energy Efficiency):** 7 — Cuts compute of nested optimization loops.
- **Sci (Scientific Discovery):** 6 — Advances variational analysis and hierarchical optimization.
- **Auto (Autonomy/Reasoning):** 7 — Enables self-tuning and automated meta-learning pipelines.
- **Tract (Tractability):** 8 — Active progress on both lower bounds and penalty/value-function methods.
- **Verif (Verifiability):** 8 — Complexity rates are directly measurable on synthetic and meta-learning benchmarks.

#### 7. Concrete Milestones Toward Resolution
1. Close the $\kappa$-dependence gap between fully first-order upper bounds and $\Omega(\kappa^{3/2}\varepsilon^{-2})$ lower bounds.
2. Establish tractable stationarity concepts and polynomial-time algorithms for constrained nonconvex-nonconvex bilevel problems.
3. Extend tight complexity bounds to decentralized and federated bilevel settings.

#### 8. Failure Modes & Risks
Penalty-based approximations to nonconvex-nonconvex bilevel problems may converge to spurious stationary points that do not correspond to true hierarchical optima.

#### 9. Cross-Disciplinary Links
Connects mathematical programming, variational analysis, meta-learning, and game theory.

---

---

### MATH-012 — Closing Stochastic Optimization Lower Bounds Beyond Mean-Squared Smoothness and Bounded Variance

- **Discipline:** Mathematics
- **Subfield:** Optimization Theory
- **Problem Category:** Oracle Complexity Lower Bounds
- **Status:** Open
- **Research Maturity:** Established Foundation
- **AI Relevance:** Direct
- **Evidence Quality:** High (peer-reviewed *Mathematical Programming* 2023)
- **Timeline Outlook:** 3–6 years
**Priority Score:** 3.35 / 5.00 *(Cap: 3, Comp: 4, Energy: 3.5, Sci: 3, Auto: 2.5, Tract: 4, Verif: 4)*

#### 1. Problem Statement
Establish tight minimax oracle complexity lower bounds and matching optimal algorithms for non-convex stochastic optimization under realistic deep-learning noise models (heavy-tailed gradient noise, coordinate-wise adaptive clipping, and non-uniform smoothness $(L_0, L_1)$) rather than uniform Lipschitz gradients and bounded variance.

#### 2. Current State of Knowledge
Arjevani, Carmon, Duchi, Foster, Srebro, and Woodworth (*Mathematical Programming*, 2023; arXiv:1912.02365) proved tight lower bounds for finding $\varepsilon$-stationary points in smooth non-convex stochastic optimization: $\Omega(\varepsilon^{-4})$ under bounded variance (matching SGD) and $\Omega(\varepsilon^{-3})$ under mean-squared smoothness (matching variance-reduced methods like SPIDER/STORM). However, empirical deep learning gradients violate bounded variance (exhibiting heavy-tailed noise) and uniform $L$-smoothness (exhibiting $(L_0, L_1)$-smoothness where smoothness scales with gradient norm), leaving optimal complexity bounds under these realistic assumptions open.

#### 3. Why It Is Hard
- **Heavy-tailed noise:** When variance is infinite (bounded only by $p$-th moment for $p \in (1, 2]$), standard concentration fails and clipping/normalization becomes mandatory.
- **Gradient-dependent smoothness:** Under $(L_0, L_1)$-smoothness, step sizes must adapt dynamically to local gradient magnitudes, complicating zero-chain lower-bound constructions.

#### 4. Key Literature & Anchors
- Arjevani, Y., Carmon, Y., Duchi, J. C., Foster, D. J., Srebro, N., & Woodworth, B. (2023). *Lower bounds for non-convex stochastic optimization*. Mathematical Programming, 199, 165–214. https://arxiv.org/abs/1912.02365
- Zhang, J., He, T., Sra, S., & Jadbabaie, A. (2020). *Why gradient clipping accelerates training: A theoretical justification for adaptivity*. ICLR 2020.

#### 5. Why Solving It Accelerates AI
Tighter theory under heavy-tailed noise and $(L_0, L_1)$-smoothness explains why adaptive clipping and Adam outperform SGD on Transformers, directly guiding next-generation memory-efficient optimizers.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 6 — Improves training stability for Transformers and RL with heavy-tailed gradients.
- **Comp (Compute Efficiency):** 8 — Optimizes sample/gradient efficiency under realistic noise.
- **Energy (Energy Efficiency):** 7 — Faster convergence with fewer gradient evaluations.
- **Sci (Scientific Discovery):** 6 — Advances stochastic approximation and information-based complexity.
- **Auto (Autonomy/Reasoning):** 5 — Indirect via better optimizer design.
- **Tract (Tractability):** 8 — Arjevani et al. zero-chain machinery provides a clear blueprint.
- **Verif (Verifiability):** 8 — Bounds are directly verifiable via empirical gradient-noise diagnostics.

#### 7. Concrete Milestones Toward Resolution
1. Prove tight $\varepsilon$-dependence lower bounds under $(L_0, L_1)$-smoothness and bounded $p$-th moment noise.
2. Characterize the exact oracle complexity advantage of coordinate-wise adaptive methods (Adam/SignSGD) over isotropic clipping under structured noise.
3. Unify high-probability (rather than expected) convergence lower bounds for heavy-tailed non-convex optimization.

#### 8. Failure Modes & Risks
Worst-case zero-chain adversarial functions may not reflect the benign Hessian/noise structure of neural network loss landscapes.

#### 9. Cross-Disciplinary Links
Connects mathematical optimization, heavy-tailed probability, and deep learning optimizer engineering.

---

---

### MATH-013 — Implicit Bias of Adaptive Optimizers (Adam/RMSProp) in Non-Linear Deep Architectures

- **Discipline:** Mathematics
- **Subfield:** Optimization & Learning Theory
- **Problem Category:** Implicit Regularization
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct
- **Evidence Quality:** High (peer-reviewed NeurIPS/ICLR/COLT works)
- **Timeline Outlook:** 2–5 years
**Priority Score:** 3.70 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 4, Sci: 3, Auto: 2.5, Tract: 3.5, Verif: 4.5)*

#### 1. Problem Statement
Characterize the exact implicit bias of adaptive gradient methods (Adam, AdamW, Lion, Muon) in non-linear deep networks—explaining mathematically what geometric norm or margin they maximize, why Adam outperforms SGD on Transformers, and when adaptive preconditioning helps or harms generalization.

#### 2. Current State of Knowledge
For linear classification on separable data, Soudry et al. (*JMLR* 2018) proved gradient descent converges to the $\ell_2$ max-margin separator, whereas Wang et al. (*NeurIPS* 2021/2022) and Zhang et al. showed Adam/SignGD converge toward $\ell_\infty$ max-margin solutions in linear/homogeneous models. Kunstner et al. (*ICLR* 2023/2024) demonstrated empirically and theoretically in simplified settings that Adam's advantage on language models stems from heavy-tailed class/feature imbalance rather than noise alone. Yet a rigorous implicit-bias characterization for non-linear, multi-layer attention networks remains open.

#### 3. Why It Is Hard
- **Non-conservative vector fields:** Adam's coordinate-wise normalization and exponential moving averages break gradient-flow structure, making Lyapunov analysis difficult.
- **Scale invariance:** LayerNorm and softmax create scale symmetries that interact non-trivially with decoupled weight decay (AdamW).

#### 4. Key Literature & Anchors
- Soudry, D., Hoffer, E., Nacson, M. S., Gunasekar, S., & Srebro, N. (2018). *The implicit bias of gradient descent on separable data*. JMLR, 19(70), 1–57.
- Kunstner, F., Chen, J., Lavington, J. W., & Schmidt, M. (2023). *Noise is not the main factor behind the gap between SGD and Adam on transformers, but sign descent might be*. ICLR 2023. arXiv:2304.13960.

#### 5. Why Solving It Accelerates AI
Understanding Adam's implicit bias would enable principled design of memory-efficient optimizers (e.g., matrix-preconditioned or 1-bit/low-rank optimizers like Muon/GaLore) that preserve Transformer trainability at a fraction of optimizer-state memory.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 8 — Improves generalization and stability of large-scale Transformer training.
- **Comp (Compute Efficiency):** 9 — Guides low-memory, faster-converging optimizer designs.
- **Energy (Energy Efficiency):** 8 — Reduces memory movement and training iterations.
- **Sci (Scientific Discovery):** 6 — Advances non-autonomous dynamical systems in optimization.
- **Auto (Autonomy/Reasoning):** 5 — Indirect via foundation model quality.
- **Tract (Tractability):** 7 — Linear/homogeneous analyses provide concrete stepping stones.
- **Verif (Verifiability):** 9 — Directly testable via optimizer ablations on language models.

#### 7. Concrete Milestones Toward Resolution
1. Derive continuous-time differential inclusions / ODEs for AdamW with LayerNorm symmetries.
2. Prove implicit margin/norm characterizations for 2-layer attention models under heavy-tailed token distributions.
3. Establish theoretical conditions under which matrix-level preconditioning strictly dominates diagonal preconditioning (Adam).

#### 8. Failure Modes & Risks
Implicit bias in finite-epoch pretraining (before interpolation) may differ fundamentally from asymptotic max-margin limits.

#### 9. Cross-Disciplinary Links
Connects dynamical systems, convex/non-convex duality, and large-scale deep learning systems.

---

---

### MATH-014 — Saddle-Point Escape Time in Deep Overparameterized Landscapes with Degenerate Hessians

- **Discipline:** Mathematics
- **Subfield:** Non-Convex Optimization
- **Problem Category:** Landscape Geometry & Escape Dynamics
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct
- **Evidence Quality:** High (peer-reviewed JACM/ICML results)
- **Timeline Outlook:** 3–6 years
**Priority Score:** 3.28 / 5.00 *(Cap: 3.5, Comp: 3.5, Energy: 3, Sci: 3.5, Auto: 2.5, Tract: 3, Verif: 4)*

#### 1. Problem Statement
Establish polynomial-time escape guarantees for perturbed gradient descent and SGD around *higher-order (degenerate) saddle points*—where both the gradient and all eigenvalues of the Hessian vanish ($\nabla f = 0, \lambda_{\min}(\nabla^2 f) = 0$)—as naturally arise from neuron permutation, scaling, and zero-weight symmetries in deep neural networks.

#### 2. Current State of Knowledge
Jin, Netrapalli, Ge, Kakade, and Jordan (*JACM* 2021; *ICML* 2017) proved that perturbed gradient descent escapes all *strict* saddle points (where $\lambda_{\min}(\nabla^2 f) \le -\gamma < 0$) in polylogarithmic-in-dimension time, finding $\varepsilon$-second-order stationary points efficiently. However, deep neural networks with depth $\ge 3$ or ReLU/homogeneous activations possess pervasive *non-strict* (degenerate) saddles at zero or rank-deficient weight subspaces where third-order or higher derivatives are needed to escape. General polynomial escape bounds for degenerate saddles in deep networks remain open.

#### 3. Why It Is Hard
- **NP-hardness in general:** Deciding whether a degenerate critical point is a local minimum or a higher-order saddle is NP-hard in general (Murty & Kabadi, 1987).
- **Symmetry-induced flat directions:** Neural network parameterizations create continuous manifolds of degenerate saddles where escaping requires coordinated multi-layer movement.

#### 4. Key Literature & Anchors
- Jin, C., Netrapalli, P., Ge, R., Kakade, S. M., & Jordan, M. I. (2021). *On nonconvex optimization for machine learning: Gradients, stochasticity, and saddle points*. Journal of the ACM, 68(2), 1–29. https://dl.acm.org/doi/10.1145/3418526
- Anandkumar, A., & Ge, R. (2016). *Efficient approaches for escaping higher order saddle points in non-convex optimization*. COLT 2016.

#### 5. Why Solving It Accelerates AI
Explaining how neural architectures and initializations avoid or rapidly escape degenerate saddles informs initialization schemes, skip-connection design, and pruning/low-rank adaptation (LoRA) methods that operate near rank-deficient subspaces.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 7 — Prevents training stagnation near rank-deficient or zero-weight saddles.
- **Comp (Compute Efficiency):** 7 — Accelerates early-phase escape from flat plateaus.
- **Energy (Energy Efficiency):** 6 — Shorter plateau phases during training.
- **Sci (Scientific Discovery):** 7 — Advances Morse-Bott theory and high-order optimization.
- **Auto (Autonomy/Reasoning):** 5 — Indirect via better training reliability.
- **Tract (Tractability):** 6 — General case is NP-hard, requiring neural-specific algebraic structure.
- **Verif (Verifiability):** 8 — Escape times can be measured near known rank-deficient saddles.

#### 7. Concrete Milestones Toward Resolution
1. Classify all degenerate saddles arising from weight-space symmetries in deep linear and ReLU networks.
2. Prove polynomial-time escape from rank-deficient saddles under structured initialization or noise perturbations.
3. Quantify how skip connections and normalization layers eliminate non-strict saddles in the loss landscape.

#### 8. Failure Modes & Risks
Practical random initializations may avoid degenerate saddles almost surely, making worst-case escape bounds less relevant than initialization geometry.

#### 9. Cross-Disciplinary Links
Connects differential topology (Morse-Bott theory), algebraic geometry, and deep learning optimization.

---

---

### MATH-015 — Convergence Guarantees for Decentralized and Federated Non-Convex Optimization Under Heterogeneous Data

- **Discipline:** Mathematics
- **Subfield:** Distributed Optimization
- **Problem Category:** Communication & Convergence Complexity
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct
- **Evidence Quality:** High (peer-reviewed ICML/NeurIPS papers)
- **Timeline Outlook:** 2–5 years
**Priority Score:** 3.58 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 3.5, Sci: 3, Auto: 3, Tract: 4, Verif: 4.5)*

#### 1. Problem Statement
Establish tight communication-vs-computation lower bounds and optimal algorithms for decentralized, asynchronous, and federated non-convex optimization (such as Local SGD / DiLoCo) when client/worker data distributions are arbitrarily heterogeneous and communication graphs are sparse or time-varying.

#### 2. Current State of Knowledge
Koloskova et al. (*ICML* 2020) provided a unified convergence theory for decentralized SGD over time-varying topologies, quantifying the dependence on spectral gap $\rho$ and data heterogeneity $\zeta^2$. Woodworth et al. (*ICML* 2020) analyzed Local SGD vs. minibatch SGD in convex settings. However, in non-convex deep learning with rare synchronization (e.g., 100–500 local steps as in DiLoCo), existing bounds degrade severely with heterogeneity, failing to explain the empirical success of infrequent-sync distributed training.

#### 3. Why It Is Hard
- **Client drift:** Local non-convex trajectories diverge between synchronization rounds, and standard bounded-gradient-dissimilarity assumptions are too loose to capture feature-alignment effects.
- **Asynchrony and staleness:** Delayed updates interact non-linearly with adaptive optimizers (Adam) and momentum buffers.

#### 4. Key Literature & Anchors
- Koloskova, A., Loizou, N., Boreiri, S., Jaggi, M., & Stich, S. U. (2020). *A unified theory of decentralized SGD with changing topology and local updates*. ICML 2020. https://proceedings.mlr.press/v119/koloskova20a.html
- Woodworth, B., Patel, K. K., Stich, S., Dai, Z., Bullins, B., McMahan, B., Shamir, O., & Srebro, N. (2020). *Is local SGD better than minibatch SGD?* ICML 2020.

#### 5. Why Solving It Accelerates AI
Optimal infrequent-synchronization theory enables training frontier foundation models across geographically distributed, bandwidth-constrained clusters without centralized all-reduce bottlenecks.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 7 — Enables larger effective training clusters across distributed datacenters.
- **Comp (Compute Efficiency):** 8 — Cuts communication overhead and idle GPU wait time.
- **Energy (Energy Efficiency):** 7 — Reduces interconnect energy and enables geographically distributed renewable compute.
- **Sci (Scientific Discovery):** 6 — Advances distributed stochastic approximation.
- **Auto (Autonomy/Reasoning):** 6 — Supports federated/decentralized learning across autonomous edge agents.
- **Tract (Tractability):** 8 — Unified decentralized analysis frameworks are well-developed.
- **Verif (Verifiability):** 9 — Directly testable on distributed LLM pretraining benchmarks.

#### 7. Concrete Milestones Toward Resolution
1. Replace worst-case heterogeneity bounds with realistic Hessian/feature-similarity conditions for neural networks.
2. Prove convergence rates for infrequent-sync adaptive optimizers (Local AdamW / DiLoCo).
3. Establish matching communication-round lower bounds for non-convex heterogeneous decentralized learning.

#### 8. Failure Modes & Risks
In highly heterogeneous regimes, infrequent synchronization may still hit irreducible drift barriers without periodic shared-data mixing.

#### 9. Cross-Disciplinary Links
Connects distributed optimization, spectral graph theory, and large-scale ML systems.

---

---

### MATH-016 — Concentration of Measure for Heavy-Tailed and Temporally Dependent Data Streams in SGD

- **Discipline:** Mathematics
- **Subfield:** High-Dimensional Probability
- **Problem Category:** Concentration & Statistical Guarantees
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct
- **Evidence Quality:** High (peer-reviewed probability & COLT/NeurIPS works)
- **Timeline Outlook:** 3–6 years
**Priority Score:** 3.33 / 5.00 *(Cap: 3.5, Comp: 3, Energy: 2.5, Sci: 3.5, Auto: 3.5, Tract: 3.5, Verif: 4)*

#### 1. Problem Statement
Develop sharp, dimension-free non-asymptotic concentration inequalities and generalization bounds for stochastic optimization and empirical risk minimization when data streams are simultaneously temporally dependent (non-i.i.d. Markovian or mixing) and heavy-tailed, as encountered in reinforcement learning, continual learning, and autoregressive LLM training.

#### 2. Current State of Knowledge
Classical concentration inequalities (Hoeffding, Bernstein, Talagrand) assume independent, sub-Gaussian random variables. Extensions exist separately for bounded Markov chains (via spectral gap / $\beta$-mixing) and for i.i.d. heavy-tailed distributions (via truncation or median-of-means). However, unified non-asymptotic concentration bounds for high-dimensional matrix/function-valued martingales that are both heavy-tailed and non-stationary/mixing—without losing polynomial factors in mixing time or dimension—remain incomplete.

#### 3. Why It Is Hard
- **Coupled dependence and tail spikes:** Rare heavy-tailed events can persist across multiple correlated steps, breaking standard martingale-difference decoupling.
- **Data-dependent trajectories:** In RL and online learning, the stochastic process depends on the current iterate $x_t$, creating feedback loops between parameter updates and mixing rates.

#### 4. Key Literature & Anchors
- Paulin, D. (2015). *Concentration inequalities for Markov chains by Marton couplings and spectral methods*. Electronic Journal of Probability, 20, 1–32.
- Nagaraj, D., Wu, X., Bresler, G., Jain, P., & Netrapalli, P. (2020). *Least squares regression with Markovian data: Fundamental limits and algorithms*. NeurIPS 2020.

#### 5. Why Solving It Accelerates AI
Provides rigorous finite-sample guarantees for continual learning, RL experience replay, and streaming pretraining without relying on unrealistic i.i.d. shuffling assumptions.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 7 — Improves stability of continual/online and RL learning from correlated streams.
- **Comp (Compute Efficiency):** 6 — Enables principled replay-buffer sizing and mixing-aware batching.
- **Energy (Energy Efficiency):** 5 — Minor indirect savings via better sample efficiency.
- **Sci (Scientific Discovery):** 7 — Advances high-dimensional probability and stochastic processes.
- **Auto (Autonomy/Reasoning):** 7 — Directly supports autonomous agents learning online from sequential trajectories.
- **Tract (Tractability):** 7 — Coupling and Marton-transportation tools offer clear paths forward.
- **Verif (Verifiability):** 8 — Bounds are testable on synthetic Markovian and heavy-tailed streams.

#### 7. Concrete Milestones Toward Resolution
1. Prove dimension-free matrix-Bernstein inequalities for heavy-tailed Markovian sequences with optimal mixing-time dependence.
2. Extend concentration bounds to policy-dependent (controlled) Markov chains in deep RL.
3. Derive minimax-optimal robust estimators (beyond naive clipping) for dependent heavy-tailed gradients.

#### 8. Failure Modes & Risks
Worst-case mixing-time dependencies may still be too pessimistic for practical sequences with long-range semantic correlations.

#### 9. Cross-Disciplinary Links
Connects probability theory, Markov chain mixing, robust statistics, and reinforcement learning.

---

---

### MATH-017 — Free Probability and Exact Spectral Universality of Trained Finite-Width Deep Weight Matrices

- **Discipline:** Mathematics
- **Subfield:** Random Matrix Theory & Free Probability
- **Problem Category:** Spectral Theory of Deep Networks
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct
- **Evidence Quality:** High (peer-reviewed NeurIPS/ICLR papers + RMT foundations)
- **Timeline Outlook:** 3–7 years
**Priority Score:** 3.50 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 3.5, Sci: 4, Auto: 2.5, Tract: 3, Verif: 4)*

#### 1. Problem Statement
Extend free probability and random matrix theory from *at-initialization* infinite-width neural network Jacobians to *trained, finite-width* deep architectures (including attention and residual blocks), deriving exact limiting singular-value and eigenvalue distributions of coupled weight-matrix products after gradient descent.

#### 2. Current State of Knowledge
Pennington, Schoenholz, and Ganguli (*NeurIPS* 2017; *AISTATS* 2018) applied free probability (built on Voiculescu and Speicher's non-commutative probability) to compute exact Jacobian singular-value spectra at initialization, establishing *dynamical isometry* conditions that enable training 10,000-layer networks. However, once training begins, weight matrices across layers become strongly correlated (violating asymptotic freeness), and finite-width fluctuations ($1/N$ corrections) alter the spectral edges.

#### 3. Why It Is Hard
- **Loss of asymptotic freeness:** Gradient updates correlate adjacent layer weight matrices $W_\ell$ and $W_{\ell+1}$ through shared error signals.
- **Non-linear activation coupling:** Pointwise nonlinearities and LayerNorm/softmax break exact algebraic subordination formulas during training.

#### 4. Key Literature & Anchors
- Pennington, J., Schoenholz, S., & Ganguli, S. (2017). *Resurrecting the sigmoid in deep learning through dynamical isometry: theory and practice*. NeurIPS 2017. arXiv:1711.04735.
- Pennington, J., Schoenholz, S., & Ganguli, S. (2018). *The emergence of spectral universality in deep networks*. AISTATS 2018. arXiv:1802.09979.
- Mingo, J. A., & Speicher, R. (2017). *Free Probability and Random Matrices*. Springer.

#### 5. Why Solving It Accelerates AI
Exact spectral tracking during training would enable zero-cost initialization, principled learning-rate/width scaling ($\mu$P extensions), and automated detection of rank collapse or gradient explosion in ultra-deep Transformers.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 7 — Enables deeper, better-conditioned architectures without ad-hoc normalization hacks.
- **Comp (Compute Efficiency):** 8 — Eliminates wasted runs from gradient pathologies or rank collapse.
- **Energy (Energy Efficiency):** 7 — Fewer failed training runs at scale.
- **Sci (Scientific Discovery):** 8 — Advances non-commutative probability for correlated random matrices.
- **Auto (Autonomy/Reasoning):** 5 — Indirect via architectural trainability.
- **Tract (Tractability):** 6 — Initialization is solved; correlated trained matrices are much harder.
- **Verif (Verifiability):** 8 — Spectral predictions are directly measurable via SVD of trained weights.

#### 7. Concrete Milestones Toward Resolution
1. Develop "operator-valued" or traffic-freeness models for weakly correlated trained weight matrices.
2. Compute $1/N$ finite-width spectral edge corrections for deep residual and attention blocks.
3. Prove dynamical-isometry preservation laws under AdamW and LayerNorm.

#### 8. Failure Modes & Risks
Real trained weight matrices may develop low-rank spikes and structured outliers that dominate bulk free-probability behavior.

#### 9. Cross-Disciplinary Links
Connects operator algebras, free probability, random matrix theory, and deep network initialization/scaling.

---

---

### MATH-018 — Rigorous Statistical-Physics Derivation of Heavy-Tailed Self-Regularization in Trained DNNs

- **Discipline:** Mathematics
- **Subfield:** Random Matrix Theory & Statistical Mechanics
- **Problem Category:** Empirical Spectral Density Theory
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct
- **Evidence Quality:** High (peer-reviewed *JMLR* 2021)
- **Timeline Outlook:** 3–7 years
**Priority Score:** 3.28 / 5.00 *(Cap: 3.5, Comp: 3.5, Energy: 3, Sci: 3.5, Auto: 2.5, Tract: 3, Verif: 4)*

#### 1. Problem Statement
Provide a first-principles mathematical derivation explaining how and when Stochastic Gradient Descent (SGD) transforms initially Marchenko–Pastur (Gaussian) weight-matrix spectra into heavy-tailed power-law Empirical Spectral Densities (ESDs), and rigorously prove how the resulting power-law exponent $\alpha$ governs generalization error.

#### 2. Current State of Knowledge
Martin and Mahoney (*JMLR* 2021) documented empirically across dozens of pretrained vision and language models that well-trained DNN weight matrices exhibit heavy-tailed power-law ESDs ($\rho(\lambda) \sim \lambda^{-\alpha}$) analogous to Heavy-Tailed Random Matrix Theory (HT-RMT), identifying "5+1 phases of training" and linking smaller batch sizes to stronger heavy-tailed self-regularization. While HT-RMT describes the *phenomenology*, a dynamical proof showing *how* SGD generates power-law spectra from data correlations and *why* $\alpha \approx 2$–$3$ correlates with generalization remains open.

#### 3. Why It Is Hard
- **Non-equilibrium SGD dynamics:** Power-law tails emerge from multiplicative/coupled stochastic updates rather than static i.i.d. heavy-tailed entries.
- **Data-architecture interaction:** Separating the contribution of heavy-tailed natural data spectra from optimizer-induced correlations is mathematically subtle.

#### 4. Key Literature & Anchors
- Martin, C. H., & Mahoney, M. W. (2021). *Implicit self-regularization in deep neural networks: Evidence from random matrix theory and implications for learning*. JMLR, 22(165), 1–73. https://jmlr.org/papers/v22/20-410.html

#### 5. Why Solving It Accelerates AI
A rigorous theory of heavy-tailed self-regularization would yield label-free, data-free spectral diagnostics (like WeightWatcher) with provable generalization guarantees, guiding pruning, quantization, and early stopping of foundation models.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 7 — Improves model quality diagnostics and layer-wise training/pruning decisions.
- **Comp (Compute Efficiency):** 7 — Enables data-free layer-wise compression and early stopping.
- **Energy (Energy Efficiency):** 6 — Cuts evaluation/validation compute and over-training.
- **Sci (Scientific Discovery):** 7 — Bridges heavy-tailed RMT and non-equilibrium learning dynamics.
- **Auto (Autonomy/Reasoning):** 5 — Indirect via model diagnostics.
- **Tract (Tractability):** 6 — Phenomenology is clear; dynamical proof from SGD is challenging.
- **Verif (Verifiability):** 8 — Power-law exponents are easily measured on open-weight models.

#### 7. Concrete Milestones Toward Resolution
1. Prove power-law ESD emergence in a solvable 2-layer or deep linear model trained with mini-batch SGD on power-law data.
2. Establish rigorous generalization bounds parameterized by the ESD tail exponent $\alpha$.
3. Characterize how batch size, learning rate, and weight decay shift the HT-RMT universality class.

#### 8. Failure Modes & Risks
Power-law ESDs in some layers may be a passive reflection of input data spectra rather than an active causal driver of generalization.

#### 9. Cross-Disciplinary Links
Connects heavy-tailed random matrix theory, statistical physics, and model compression/diagnostics.

---

---

### MATH-019 — Exact High-Dimensional Information Bottleneck Optimality and Deterministic Estimation in Deep Layers

- **Discipline:** Mathematics
- **Subfield:** Information Theory & Learning Theory
- **Problem Category:** Information-Theoretic Limits
- **Status:** Open
- **Research Maturity:** Active Debate
- **AI Relevance:** Direct
- **Evidence Quality:** Moderate-High (peer-reviewed ICLR/Entropy/arXiv works)
- **Timeline Outlook:** 4–8 years
**Priority Score:** 3.25 / 5.00 *(Cap: 3.5, Comp: 3.5, Energy: 3, Sci: 3.5, Auto: 3, Tract: 2.5, Verif: 3.5)*

#### 1. Problem Statement
Formulate a mathematically well-posed, estimator-independent generalization of the Information Bottleneck (IB) functional for deterministic continuous deep networks (where naive mutual information $I(X; T)$ is infinite or vacuous), and determine rigorously whether compression of irrelevant input information is necessary or sufficient for generalization.

#### 2. Current State of Knowledge
Tishby and Zaslavsky (2015) and Shwartz-Ziv and Tishby (arXiv:1703.00810, 2017) proposed that SGD undergoes a fitting phase followed by an information-compression phase in the Information Plane $(I(X;T), I(T;Y))$. Saxe et al. (*ICLR* 2018) proved that in deterministic networks with continuous inputs, $I(X; T)$ is formally infinite (or constant up to discretization/binning artifacts) and that compression depends on bounded activations (tanh vs. ReLU). Variational and noisy-channel IB relaxations exist, but an exact, non-vacuous information-theoretic characterization of representation compression in deterministic deep networks remains open.

#### 3. Why It Is Hard
- **Infinite mutual information:** For any injective deterministic map $T = f(X)$ of a continuous random variable $X$, $I(X; T) = \infty$, making Shannon mutual information ill-defined without artificial noise or binning.
- **Generalization without compression:** Invertible networks (like normalizing flows or residual nets) can generalize well while preserving $100\%$ of input information, showing naive compression is not strictly necessary.

#### 4. Key Literature & Anchors
- Shwartz-Ziv, R., & Tishby, N. (2017). *Opening the black box of deep neural networks via information*. arXiv preprint arXiv:1703.00810.
- Saxe, A. M., Bansal, Y., Dapello, J., Advani, M., Kolchinsky, A., Tracey, B. D., & Cox, D. D. (2018). *On the information bottleneck theory of deep learning*. ICLR 2018. https://openreview.net/forum?id=ry_WPG-A-

#### 5. Why Solving It Accelerates AI
A rigorous, computable IB formulation (e.g., via sliced/usable information or Kolmogorov/rate-distortion proxies) would provide principled representation-learning objectives for self-supervised learning, world models, and out-of-distribution robustness.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 7 — Improves invariance and OOD robustness in learned representations.
- **Comp (Compute Efficiency):** 7 — Guides minimal sufficient representations for downstream tasks.
- **Energy (Energy Efficiency):** 6 — Smaller, compressed latent representations reduce memory/compute.
- **Sci (Scientific Discovery):** 7 — Clarifies foundations of Shannon vs. computational information in ML.
- **Auto (Autonomy/Reasoning):** 6 — Helps world models discard task-irrelevant environmental noise.
- **Tract (Tractability):** 5 — Requires replacing naive Shannon $I(X;T)$ with computationally bounded or geometric analogues.
- **Verif (Verifiability):** 7 — Testable via representation-probing and OOD benchmarks.

#### 7. Concrete Milestones Toward Resolution
1. Establish a consensus mathematically well-defined surrogate for $I(X;T)$ in deterministic networks (e.g., $\mathcal{V}$-information or sliced/rate-distortion bounds).
2. Prove generalization bounds directly in terms of this computable compression measure.
3. Reconcile invertible/residual architectures with information-compression principles.

#### 8. Failure Modes & Risks
Information-theoretic quantities may remain intractable to estimate reliably in $10^4$-dimensional Transformer hidden states.

#### 9. Cross-Disciplinary Links
Connects Shannon information theory, rate-distortion theory, and self-supervised representation learning.

---

---

### MATH-020 — Replica-Symmetry Breaking, Local Entropy, and Algorithmic Accessibility in Deep Non-Convex Landscapes

- **Discipline:** Mathematics
- **Subfield:** Statistical Mechanics & Spin Glass Theory
- **Problem Category:** Landscape Geometry & Phase Transitions
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct
- **Evidence Quality:** High (peer-reviewed *PNAS*/PRL/JSTAT works)
- **Timeline Outlook:** 4–8 years
**Priority Score:** 3.38 / 5.00 *(Cap: 3.5, Comp: 3.5, Energy: 3, Sci: 4, Auto: 3, Tract: 3, Verif: 3.5)*

#### 1. Problem Statement
Rigorously prove the replica-symmetry-breaking (RSB) and Franz-Parisi potential predictions for multi-layer neural networks—establishing mathematically when exponentially rare, wide, high-local-entropy solution clusters exist and why polynomial-time local algorithms (SGD, message passing) find them despite glassy barriers.

#### 2. Current State of Knowledge
Using statistical-physics replica and cavity methods, Baldassi, Ingrosso, Lucibello, Saglietti, and Zecchina (*PNAS* 2016; *PRL* 2015) and Zdeborová et al. showed that in non-convex neural models (such as binary/continuous perceptrons and committee machines), typical isolated minima are exponentially hard to reach, whereas rare, dense clusters of solutions with high *local entropy* (wide flat basins) are algorithmically accessible—motivating algorithms like Entropy-SGD. However, most RSB calculations rely on non-rigorous replica heuristics, and rigorous mathematical proofs (comparable to Talagrand's proof of the Parisi formula for SK spin glasses) for multi-layer neural networks remain open.

#### 3. Why It Is Hard
- **Non-rigorous replica trick:** Converting $n \to 0$ replica calculations into rigorous Guerra-style interpolation bounds for non-linear multi-layer architectures is technically formidable.
- **Algorithmic vs. thermodynamic thresholds:** Even when high-local-entropy clusters exist, proving that SGD (as opposed to idealized message passing) converges to them in polynomial time requires non-equilibrium dynamical analysis.

#### 4. Key Literature & Anchors
- Baldassi, C., Borgs, C., Chayes, J. T., Ingrosso, A., Lucibello, C., Saglietti, L., & Zecchina, R. (2016). *Unreasonable effectiveness of learning neural networks: From accessible states and robust ensembles to basic algorithmic schemes*. PNAS, 113(48), E7655–E7662.
- Zdeborová, L., & Krzakala, F. (2016). *Statistical physics of inference: Thresholds and algorithms*. Advances in Physics, 65(5), 453–552.

#### 5. Why Solving It Accelerates AI
Rigorous identification of algorithmic-accessibility thresholds and local-entropy geometry directly informs flat-minima optimizers (SAM, Entropy-SGD variants) and predicts fundamental sample-complexity phase transitions in neural architectures.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 7 — Guides design of architectures/optimizers that reliably reach flat, generalizing basins.
- **Comp (Compute Efficiency):** 7 — Predicts exact sample/width thresholds separating easy vs. glassy regimes.
- **Energy (Energy Efficiency):** 6 — Avoids training in glassy parameter regimes.
- **Sci (Scientific Discovery):** 8 — Advances rigorous spin-glass mathematics and disordered systems.
- **Auto (Autonomy/Reasoning):** 6 — Indirect via better optimization reliability.
- **Tract (Tractability):** 6 — Committee-machine interpolation proofs are advancing, though deep networks remain hard.
- **Verif (Verifiability):** 7 — Algorithmic phase transitions can be tested on synthetic teacher-student models.

#### 7. Concrete Milestones Toward Resolution
1. Prove rigorous Parisi-type free energy and Franz-Parisi potential formulas for 2-layer committee machines.
2. Establish Overlap Gap Property (OGP) vs. local-entropy barriers for SGD in shallow neural networks.
3. Connect local-entropy basin geometry directly to Sharpness-Aware Minimization (SAM) convergence.

#### 8. Failure Modes & Risks
Mean-field i.i.d. Gaussian teacher-student assumptions may miss structured correlations in real datasets that smooth out glassy traps.

#### 9. Cross-Disciplinary Links
Connects spin-glass probability theory, statistical mechanics, and non-convex optimization.

---

---

### MATH-021 — Deterministic Coding Limits in Rate-Distortion-Perception Theory for Semantic Compression

- **Discipline:** Mathematics
- **Subfield:** Information Theory
- **Problem Category:** Rate-Distortion Limits
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct
- **Evidence Quality:** High (peer-reviewed CVPR/IEEE TIT/NeurIPS works)
- **Timeline Outlook:** 2–5 years
**Priority Score:** 3.55 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 4, Sci: 3, Auto: 3, Tract: 3.5, Verif: 4)*

#### 1. Problem Statement
Characterize the exact operational Rate-Distortion-Perception (RDP) function for *deterministic* encoders and decoders (without shared common randomness) and for semantic/task-oriented distortion metrics, closing the gap between asymptotic information-theoretic achievability bounds and practical neural compression systems.

#### 2. Current State of Knowledge
Blau and Michaeli (*CVPR* 2018) proved a fundamental trade-off between distortion (e.g., MSE) and perceptual quality (divergence between output and true data distributions). Subsequent information-theoretic work extended Shannon's rate-distortion theory to the RDP function $R(D, P)$. However, optimal RDP achievability proofs typically require unlimited *common randomness* shared between encoder and decoder (or randomized decoders), whereas practical neural codecs are largely deterministic. Determining exact deterministic-coding RDP limits and finite-blocklength bounds remains open.

#### 3. Why It Is Hard
- **Randomness bottleneck:** Deterministic decoders cannot easily sample from conditional posterior distributions to match marginal perceptual realism without incurring extra bitrate.
- **Semantic metrics:** Formalizing "semantic" distortion (beyond pixel MSE or $f$-divergences) requires coupling information theory with learned feature manifolds.

#### 4. Key Literature & Anchors
- Blau, Y., & Michaeli, T. (2018). *The perception-distortion tradeoff*. CVPR 2018. https://openaccess.thecvf.com/content_cvpr_2018/html/Blau_The_Perception-Distortion_Tradeoff_CVPR_2018_paper.html
- Blau, Y., & Michaeli, T. (2019). *Rethinking lossy compression: The rate-distortion-perception tradeoff*. ICML 2019.

#### 5. Why Solving It Accelerates AI
Optimal RDP bounds directly accelerate neural video/audio/token compression, multimodal tokenization (discrete latent codebooks for world models), and bandwidth-efficient edge-cloud AI inference.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 7 — Improves discrete/continuous tokenizers for multimodal and world models.
- **Comp (Compute Efficiency):** 8 — Enables tighter latent compression with fewer tokens per image/video.
- **Energy (Energy Efficiency):** 8 — Dramatically reduces data transmission and KV-cache/token storage energy.
- **Sci (Scientific Discovery):** 6 — Advances Shannon rate-distortion and optimal transport theory.
- **Auto (Autonomy/Reasoning):** 6 — Helps embodied agents compress high-bandwidth sensory streams.
- **Tract (Tractability):** 7 — Strong progress via Wasserstein/optimal-transport RDP formulations.
- **Verif (Verifiability):** 8 — Directly testable on neural image/video compression benchmarks.

#### 7. Concrete Milestones Toward Resolution
1. Prove tight one-shot and finite-blocklength RDP bounds for deterministic encoders/decoders.
2. Characterize universal representations that simultaneously achieve multiple $(D, P)$ operating points from a single bitstream.
3. Derive RDP limits under learned semantic/perceptual divergences (e.g., Wasserstein-2 in feature space).

#### 8. Failure Modes & Risks
Worst-case source models (e.g., Gaussian sources) may yield bounds that do not tightly predict compression ratios on highly structured natural video or text.

#### 9. Cross-Disciplinary Links
Connects Shannon information theory, optimal transport, generative modeling, and multimodal tokenization.

---

---

### MATH-022 — A Priori Polynomial-in-Dimension Error Bounds for Deep BSDE Solvers of Nonlinear Parabolic PDEs

- **Discipline:** Mathematics
- **Subfield:** Numerical Analysis & Stochastic PDEs
- **Problem Category:** Curse-of-Dimensionality & Error Bounds
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct
- **Evidence Quality:** High (peer-reviewed *PNAS*/SIAM/FoCM works)
- **Timeline Outlook:** 3–7 years
**Priority Score:** 3.75 / 5.00 *(Cap: 4, Comp: 4, Energy: 3.5, Sci: 4.5, Auto: 3, Tract: 3, Verif: 4)*

#### 1. Problem Statement
Prove complete *a priori* error bounds—scaling polynomially in dimension $d$ and accounting jointly for time discretization, neural network approximation, generalization from finite Monte Carlo trajectories, and non-convex optimization—for Deep BSDE and related deep-learning solvers of high-dimensional nonlinear parabolic PDEs (such as Hamilton-Jacobi-Bellman and coupled FBSDEs).

#### 2. Current State of Knowledge
Han, Jentzen, and E (*PNAS* 2018) introduced the Deep BSDE method, empirically solving 100-dimensional nonlinear PDEs by reformulating them as Forward-Backward SDEs. Subsequent works (e.g., Han & Long 2020; Hutzenthaler et al. 2021) proved *a posteriori* error bounds (bounding true PDE error by the achieved training loss plus time-step error) and *existence* of dimension-polynomial neural approximations for specific semilinear PDEs. However, full *a priori* bounds that include optimization and statistical generalization errors for coupled/fully nonlinear PDEs remain open.

#### 3. Why It Is Hard
- **Non-convex BSDE loss:** Unlike standard regression, the Deep BSDE loss couples gradient networks across all time steps, preventing standard NTK/convexity arguments.
- **Coupled FBSDEs:** When the forward drift depends on $(Y_t, Z_t)$, regularity can break down and blow-up behavior complicates uniform-in-$d$ bounds.

#### 4. Key Literature & Anchors
- Han, J., Jentzen, A., & E, W. (2018). *Solving high-dimensional partial differential equations using deep learning*. PNAS, 115(34), 8505–8510. https://www.pnas.org/doi/10.1073/pnas.1718942115
- Han, J., & Long, J. (2020). *Convergence of the deep BSDE method for coupled FBSDEs*. Probability, Uncertainty and Quantitative Risk, 5(5).

#### 5. Why Solving It Accelerates AI
Certified polynomial-in-$d$ PDE solvers transform high-dimensional stochastic control, quantitative finance, multi-agent mean-field games, and quantum many-body Schrödinger equations where grid-based solvers fail exponentially.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 8 — Enables reliable high-dimensional scientific and control PDE solving.
- **Comp (Compute Efficiency):** 8 — Replaces exponential $O(\varepsilon^{-d})$ grids with polynomial $O(\text{poly}(d)\varepsilon^{-c})$ solvers.
- **Energy (Energy Efficiency):** 7 — Massive compute/energy savings over classical Monte Carlo or grid methods.
- **Sci (Scientific Discovery):** 9 — Directly unlocks high-dimensional physics, chemistry, and stochastic control problems.
- **Auto (Autonomy/Reasoning):** 6 — Supports high-dimensional continuous optimal control for robotics.
- **Tract (Tractability):** 6 — Approximation and *a posteriori* pieces exist; *a priori* optimization is the bottleneck.
- **Verif (Verifiability):** 8 — Testable on high-dimensional analytical-solution PDE benchmarks.

#### 7. Concrete Milestones Toward Resolution
1. Prove polynomial-in-$d$ generalization bounds for Deep BSDEs under finite Monte Carlo sample sizes.
2. Establish *a priori* optimization convergence for Deep BSDEs in overparameterized or mean-field regimes.
3. Extend quantitative convergence rates to fully nonlinear HJB equations and coupled FBSDEs.

#### 8. Failure Modes & Risks
General nonlinear PDEs without compositional or Barron-type solution structure may provably still suffer the curse of dimensionality.

#### 9. Cross-Disciplinary Links
Connects stochastic analysis, numerical PDEs, statistical learning theory, and scientific machine learning.

---

---

### MATH-023 — Quantitative Sample and Approximation Complexity for Nonlinear Neural Operators on Chaotic PDEs

- **Discipline:** Mathematics
- **Subfield:** Numerical Analysis & Operator Learning
- **Problem Category:** Approximation & Generalization in Function Spaces
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct
- **Evidence Quality:** High (peer-reviewed *JMLR* 2021/2023)
- **Timeline Outlook:** 3–6 years
**Priority Score:** 3.95 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 4, Sci: 4.5, Auto: 3, Tract: 3.5, Verif: 4)*

#### 1. Problem Statement
Establish sharp quantitative sample-complexity and approximation-complexity bounds for Neural Operators (such as Fourier Neural Operators and DeepONets) when learning nonlinear, multi-scale, and chaotic PDE solution operators (e.g., 3D Navier-Stokes, Kuramoto-Sivashinsky, or climate dynamics), including long-time rollout stability on invariant attractors.

#### 2. Current State of Knowledge
Kovachki et al. (*JMLR* 2023) formalized discretization-invariant Neural Operators between Banach spaces and proved universal approximation. Kovachki, Lanthaler, and Mishra (*JMLR* 2021) derived explicit error bounds for Fourier Neural Operators (FNOs) on Darcy flow and short-time 2D Navier-Stokes, showing how FNOs avoid the curse of dimensionality for specific elliptic/parabolic operators. However, for chaotic PDEs with positive Lyapunov exponents, high Reynolds numbers, or rough shocks, existing bounds blow up exponentially in time $T$, and sample complexity for learning invariant measures remains open.

#### 3. Why It Is Hard
- **Exponential sensitivity (chaos):** Pointwise trajectory errors grow as $e^{\lambda_{\max} T}$, requiring statistical/ergodic (invariant measure) error metrics rather than pointwise $L^2$ bounds.
- **High-frequency aliasing:** Truncating Fourier modes or mesh resolutions introduces subtle aliasing and energy-cascade errors in turbulent flows.

#### 4. Key Literature & Anchors
- Kovachki, N., Li, Z., Liu, B., Azizzadenesheli, K., Bhattacharya, K., Stuart, A., & Anandkumar, A. (2023). *Neural operator: Learning maps between function spaces with applications to PDEs*. JMLR, 24(89), 1–97. https://jmlr.org/papers/v24/21-1524.html
- Kovachki, N., Lanthaler, S., & Mishra, S. (2021). *On universal approximation and error bounds for Fourier neural operators*. JMLR, 22(290), 1–76.

#### 5. Why Solving It Accelerates AI
Certified, long-time-stable neural operators directly power AI weather forecasting (e.g., FourCastNet/GraphCast), fusion plasma control, and aerodynamic surrogates at $10^3\times$–$10^5\times$ speedup over classical solvers.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 8 — Enables stable, physically faithful long-horizon neural PDE surrogates.
- **Comp (Compute Efficiency):** 9 — Replaces expensive CFD/climate simulations with fast operator inference.
- **Energy (Energy Efficiency):** 8 — Orders-of-magnitude energy reduction in scientific supercomputing.
- **Sci (Scientific Discovery):** 9 — Directly accelerates climate, fluid dynamics, and materials simulation.
- **Auto (Autonomy/Reasoning):** 6 — Enables real-time physical world models for engineering control.
- **Tract (Tractability):** 7 — Strong existing Banach-space framework from Kovachki, Lanthaler, Stuart.
- **Verif (Verifiability):** 8 — Testable via invariant-measure and energy-spectrum diagnostics on PDE benchmarks.

#### 7. Concrete Milestones Toward Resolution
1. Prove sample-complexity bounds for learning invariant measures (rather than finite-time trajectories) of dissipative chaotic PDEs.
2. Establish stability and conservation-law guarantees for autoregressive neural operator rollouts.
3. Derive optimal architectural trade-offs between spectral (FNO) and local/graph-based operators for shock-dominated hyperbolic PDEs.

#### 8. Failure Modes & Risks
In high-Reynolds turbulence or shock physics, universal operator bounds may require prohibitively many training trajectories without embedded physical conservation priors.

#### 9. Cross-Disciplinary Links
Connects functional analysis, ergodic theory, numerical PDEs, and AI for science.

---

---

### MATH-024 — Provable Preconditioning and Loss-Landscape Conditioning for Physics-Informed Neural Networks (PINNs) on Stiff/Convective PDEs

- **Discipline:** Mathematics
- **Subfield:** Scientific Machine Learning & Numerical PDEs
- **Problem Category:** Optimization Conditioning
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct
- **Evidence Quality:** High (peer-reviewed NeurIPS 2021 + extensive follow-ups)
- **Timeline Outlook:** 2–5 years
**Priority Score:** 3.67 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 3.5, Sci: 4.5, Auto: 2.5, Tract: 3.5, Verif: 4.5)*

#### 1. Problem Statement
Design mathematically provable preconditioning, loss-weighting, or weak-formulation schemes for Physics-Informed Neural Networks (PINNs) that guarantee polynomial-time convergence on stiff, convection-dominated, and multi-scale PDEs where standard soft-residual PINNs fail catastrophically.

#### 2. Current State of Knowledge
Krishnapriyan, Gholami, Zhe, Kirby, and Mahoney (*NeurIPS* 2021) demonstrated that PINN failures on convection, reaction-diffusion, and high-frequency PDEs are not expressivity limitations, but rather severe ill-conditioning of the soft PDE-residual loss landscape (conflicting gradients between boundary and interior terms). While heuristics such as curriculum regularization, sequence-to-sequence time marching, and NTK-guided loss weighting mitigate failures empirically, rigorous condition-number bounds and provably well-conditioned architectures for general stiff PDEs remain open.

#### 3. Why It Is Hard
- **Differential operator conditioning:** Including $\nabla^2 u$ or $\partial_t u + c \partial_x u$ inside a soft penalty squares the differential operator's singular values (turning condition number $\kappa$ into $\kappa^2$).
- **Spectral bias:** Neural networks learn low-frequency modes first, stalling on high-frequency boundary layers or sharp fronts.

#### 4. Key Literature & Anchors
- Krishnapriyan, A. S., Gholami, A., Zhe, S., Kirby, R., & Mahoney, M. W. (2021). *Characterizing possible failure modes in physics-informed neural networks*. NeurIPS 2021. arXiv:2109.01050.
- Wang, S., Yu, X., & Perdikaris, P. (2022). *When and why PINNs fail to train: A neural tangent kernel perspective*. Journal of Computational Physics, 449, 110768.

#### 5. Why Solving It Accelerates AI
Fixing PINN conditioning turns mesh-free physics-constrained learning into a reliable, general-purpose solver for inverse problems, PDE-constrained design, and sparse sensor assimilation.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 7 — Unlocks reliable inverse-problem solving for complex multi-scale physics.
- **Comp (Compute Efficiency):** 8 — Eliminates 100k+ wasted Adam/L-BFGS iterations on ill-conditioned residuals.
- **Energy (Energy Efficiency):** 7 — Faster convergence for scientific ML workloads.
- **Sci (Scientific Discovery):** 9 — Directly impacts computational physics, fluid mechanics, and inverse design.
- **Auto (Autonomy/Reasoning):** 5 — Indirect via automated engineering/physics design loops.
- **Tract (Tractability):** 7 — NTK conditioning and weak/variational formulations provide strong analytical levers.
- **Verif (Verifiability):** 9 — Immediately testable via condition numbers and residual errors on standard stiff PDEs.

#### 7. Concrete Milestones Toward Resolution
1. Prove condition-number reduction bounds for variational/weak-form PINNs and operator-preconditioned residuals.
2. Establish convergence guarantees for causal/time-marching PINN training on hyperbolic conservation laws.
3. Unify second-order (Gauss-Newton / natural gradient) preconditioning for differential residual losses.

#### 8. Failure Modes & Risks
For forward PDEs on low-dimensional domains, classical FEM/spectral solvers may remain faster even with optimal PINN preconditioning, confining PINNs' advantage to inverse and high-dimensional problems.

#### 9. Cross-Disciplinary Links
Connects numerical linear algebra (preconditioning), variational PDEs, and scientific machine learning.

---

---

### MATH-025 — Stability and Long-Time Error Propagation of Learned Differentiable Integrators for Stiff ODEs/PDEs

- **Discipline:** Mathematics
- **Subfield:** Numerical Analysis & Dynamical Systems
- **Problem Category:** Numerical Stability & Geometric Integration
- **Status:** Open
- **Research Maturity:** Emerging / Active
- **AI Relevance:** Direct
- **Evidence Quality:** Moderate-High (peer-reviewed NeurIPS/ICLR/SIAM works)
- **Timeline Outlook:** 3–6 years
**Priority Score:** 3.70 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 3.5, Sci: 4.5, Auto: 3, Tract: 3.5, Verif: 4)*

#### 1. Problem Statement
Establish rigorous A-stability, symplectic/energy-conservation, and long-time error propagation bounds for learned neural ODEs and differentiable hybrid numerical integrators when applied to stiff dynamical systems (where Jacobian eigenvalues span many orders of magnitude).

#### 2. Current State of Knowledge
Classical numerical analysis (Hairer & Wanner) provides complete stability regions (A-stability, L-stability, symplectic invariants) for Runge-Kutta and multistep methods on stiff ODEs. In contrast, learned Neural ODEs (Chen et al., *NeurIPS* 2018) and learned coarse-grid PDE corrections frequently suffer from numerical instability, blow-up, or secular energy drift during long rollouts, especially when coupled with explicit adaptive solvers. While Hamiltonian/symplectic neural architectures preserve structure in non-stiff regimes, a general stability theory for learned stiff integrators remains open.

#### 3. Why It Is Hard
- **Learned vector-field stiffness:** Backpropagating through implicit solvers requires solving linear/nonlinear adjoint systems whose conditioning varies dynamically during training.
- **Discrete-continuous mismatch:** Learned correction terms can violate the linear stability region of the outer numerical integrator when extrapolated out-of-distribution.

#### 4. Key Literature & Anchors
- Chen, R. T. Q., Rubanova, Y., Bettencourt, J., & Duvenaud, D. (2018). *Neural ordinary differential equations*. NeurIPS 2018.
- Hairer, E., & Wanner, G. (1996). *Solving Ordinary Differential Equations II: Stiff and Differential-Algebraic Problems*. Springer.

#### 5. Why Solving It Accelerates AI
Provably stable learned integrators enable $10\times$–$100\times$ larger time steps in molecular dynamics, chemical kinetics, battery/combustion modeling, and continuous-time world models without catastrophic numerical blow-up.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 7 — Enables stable long-horizon simulation of stiff physical and chemical systems.
- **Comp (Compute Efficiency):** 8 — Allows much larger stable time steps than classical explicit/implicit solvers.
- **Energy (Energy Efficiency):** 7 — Reduces supercomputing energy in molecular dynamics and chemical simulation.
- **Sci (Scientific Discovery):** 9 — Directly accelerates drug discovery, catalysis, and multi-scale physics.
- **Auto (Autonomy/Reasoning):** 6 — Supports continuous-time physical prediction in robotics/control.
- **Tract (Tractability):** 7 — Classical geometric integration theory provides a solid mathematical foundation.
- **Verif (Verifiability):** 8 — Stability and energy drift are directly testable on stiff benchmark ODEs.

#### 7. Concrete Milestones Toward Resolution
1. Characterize necessary and sufficient architectural constraints on learned vector fields to guarantee A-stability or contractivity.
2. Prove long-time backward-error-analysis (modified equation) bounds for learned hybrid integrators.
3. Develop memory-efficient implicit adjoint differentiation with guaranteed convergence on stiff Jacobians.

#### 8. Failure Modes & Risks
Enforcing strict stability/dissipativity constraints on neural networks may overly restrict expressivity on chaotic or multi-stable systems.

#### 9. Cross-Disciplinary Links
Connects geometric numerical integration, stiff ODE analysis, and continuous-time deep learning.

---

---

### MATH-026 — Mathematical Guarantees for Data-Driven Turbulence Closure Models Under Galilean Invariance and Realizability

- **Discipline:** Mathematics
- **Subfield:** Fluid Dynamics & Scientific Machine Learning
- **Problem Category:** Closure Modeling & PDE Regularity
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct
- **Evidence Quality:** High (peer-reviewed *Annu. Rev. Fluid Mech.* 2019 + JFM/JCP works)
- **Timeline Outlook:** 4–8 years
**Priority Score:** 3.95 / 5.00 *(Cap: 4, Comp: 4, Energy: 4, Sci: 5, Auto: 3, Tract: 3, Verif: 4.5)*

#### 1. Problem Statement
Formulate data-driven Reynolds-Averaged Navier-Stokes (RANS) and Large-Eddy Simulation (LES) turbulence closure models with provable *a posteriori* numerical stability, realizability (positive semi-definiteness of the Reynolds stress tensor), Galilean/rotational invariance, and error bounds across unseen Reynolds numbers and geometries.

#### 2. Current State of Knowledge
Duraisamy, Iaccarino, and Xiao (*Annual Review of Fluid Mechanics*, 2019) surveyed the paradigm shift toward ML-augmented turbulence closures, noting that black-box neural closures trained on Direct Numerical Simulation (DNS) data often perform well *a priori* (predicting stress tensors on frozen fields) but destabilize or diverge when coupled *a posteriori* into a PDE solver. Equivariant tensor-basis neural networks (e.g., Ling et al., *JFM* 2016) enforce Galilean and rotational invariance, yet rigorous well-posedness, realizability, and out-of-distribution generalization guarantees for coupled ML-PDE turbulence solvers remain open.

#### 3. Why It Is Hard
- **Coupled feedback instability:** Small errors in the predicted Reynolds stress $\tau_{ij}$ feed back into the mean velocity PDE, amplifying into non-physical negative eddy viscosities or solver blow-up.
- **Unresolved Navier-Stokes regularity:** Turbulence spans vast inertial ranges whose universal small-scale statistics are tied to open regularity questions in 3D Navier-Stokes.

#### 4. Key Literature & Anchors
- Duraisamy, K., Iaccarino, G., & Xiao, H. (2019). *Turbulence modeling in the age of data*. Annual Review of Fluid Mechanics, 51, 357–377. https://doi.org/10.1146/annurev-fluid-010518-040547
- Ling, J., Kurzawski, A., & Templeton, J. (2016). *Reynolds averaged turbulence modelling using deep neural networks with embedded invariance*. Journal of Fluid Mechanics, 807, 155–166.

#### 5. Why Solving It Accelerates AI
Certified ML turbulence closures would unlock accurate, rapid aerodynamic, climate, plasma, and propulsion simulations without requiring prohibitive DNS resolution.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 8 — Enables generalizable, stable ML-augmented CFD across regimes.
- **Comp (Compute Efficiency):** 8 — Replaces $O(\text{Re}^3)$ DNS with coarse-grid LES/RANS + ML closure.
- **Energy (Energy Efficiency):** 8 — Massive supercomputing energy savings in aerospace, wind, and climate.
- **Sci (Scientific Discovery):** 10 — Solves one of the central bottlenecks in classical physics and engineering.
- **Auto (Autonomy/Reasoning):** 6 — Enables automated aerodynamic/fluid design loops.
- **Tract (Tractability):** 6 — Invariance and realizability constraints are tractable; general Re-extrapolation is hard.
- **Verif (Verifiability):** 9 — Directly testable against DNS/experimental wind-tunnel benchmarks.

#### 7. Concrete Milestones Toward Resolution
1. Prove *a posteriori* stability conditions (dissipativity/coercivity) for neural-network eddy-viscosity and tensor-basis closures.
2. Enforce exact Lumley-triangle realizability and Galilean invariance by architectural construction without accuracy loss.
3. Establish scaling-law generalization bounds across Reynolds numbers using dimensionless invariant features.

#### 8. Failure Modes & Risks
Universal closure models may not exist for massively separated or transitional flows where non-local history effects dominate.

#### 9. Cross-Disciplinary Links
Connects fluid mechanics, equivariant deep learning, numerical PDE stability, and uncertainty quantification.

---

---

### MATH-027 — Constructive Dimension-Independent Approximation of Solutions to High-Dimensional Hamilton-Jacobi-Bellman Equations

- **Discipline:** Mathematics
- **Subfield:** Optimal Control & Numerical PDEs
- **Problem Category:** Curse of Dimensionality
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct
- **Evidence Quality:** High (peer-reviewed SIAM/PNAS/Communications works)
- **Timeline Outlook:** 3–7 years
**Priority Score:** 3.83 / 5.00 *(Cap: 4, Comp: 4, Energy: 3.5, Sci: 4, Auto: 4, Tract: 3, Verif: 4)*

#### 1. Problem Statement
Establish constructive neural-network approximation and sample-complexity theorems proving when value functions of high-dimensional Hamilton-Jacobi-Bellman (HJB) equations (governing continuous-time optimal control and mean-field games) can be approximated to accuracy $\varepsilon$ with parameter count and sample complexity polynomial in state dimension $d$.

#### 2. Current State of Knowledge
Classical grid-based dynamic programming for HJB equations suffers exponentially in dimension $d$ ($O(\varepsilon^{-d})$). Recent empirical methods (Deep BSDE, physics-informed HJB, Hopf-Lax neural solvers) successfully approximate HJB solutions in $d \ge 100$. On the theory side, Barron-space and compositional-function analyses prove dimension-independent rates for *some* linear/semilinear PDEs, but constructive theorems for general nonlinear HJB equations—especially in the presence of viscosity solutions with kinks/non-differentiability—remain open.

#### 3. Why It Is Hard
- **Non-smooth viscosity solutions:** HJB value functions generically develop gradient discontinuities (shocks/kinks) even from smooth initial data, breaking standard Sobolev/Barron regularity assumptions.
- **Control-state coupling:** The infimum/supremum over controls $\inf_u \{ \dots \}$ introduces non-smoothness into the PDE operator itself.

#### 4. Key Literature & Anchors
- Darbon, J., & Osher, S. (2016). *Algorithms for overcoming the curse of dimensionality for certain Hamilton–Jacobi equations arising in control theory and elsewhere*. Research in the Mathematical Sciences, 3(1), 19.
- Han, J., Jentzen, A., & E, W. (2018). *Solving high-dimensional partial differential equations using deep learning*. PNAS, 115(34), 8505–8510.

#### 5. Why Solving It Accelerates AI
Breaks the curse of dimensionality in continuous optimal control, enabling scalable, provably near-optimal controllers for high-DoF robotics, multi-agent coordination, and portfolio/grid optimization.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 8 — Unlocks high-dimensional continuous optimal control and differential games.
- **Comp (Compute Efficiency):** 8 — Replaces exponential dynamic programming grids with polynomial neural solvers.
- **Energy (Energy Efficiency):** 7 — Enables optimal real-time control of energy grids and robotic actuators.
- **Sci (Scientific Discovery):** 8 — Advances viscosity-solution theory and high-dimensional approximation.
- **Auto (Autonomy/Reasoning):** 8 — Directly empowers autonomous planning in continuous state-action spaces.
- **Tract (Tractability):** 6 — Hopf-Lax formulas and tropical/max-plus neural representations offer promising paths.
- **Verif (Verifiability):** 8 — Testable on high-dimensional LQR and nonlinear benchmark control problems.

#### 7. Concrete Milestones Toward Resolution
1. Prove polynomial-in-$d$ ReLU/max-plus approximation bounds for viscosity solutions of convex HJB equations with kinks.
2. Establish sample-complexity guarantees for actor-critic / HJB-residual training along controlled trajectories.
3. Extend constructive bounds to high-dimensional Mean-Field Game (MFG) HJB–Fokker-Planck coupled systems.

#### 8. Failure Modes & Risks
Arbitrary non-convex HJB equations may still admit worst-case instances where viscosity-solution complexity scales exponentially in $d$.

#### 9. Cross-Disciplinary Links
Connects optimal control theory, viscosity solutions of PDEs, tropical/max-plus algebra, and reinforcement learning.

---

---

### MATH-028 — Non-Asymptotic Mixing Time Lower Bounds for Multimodal High-Dimensional Bayesian Posteriors

- **Discipline:** Mathematics
- **Subfield:** Probability & Computational Statistics
- **Problem Category:** Sampling Complexity Lower Bounds
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct
- **Evidence Quality:** High (peer-reviewed COLT/JMLR/Annals of Probability works)
- **Timeline Outlook:** 3–6 years
**Priority Score:** 3.55 / 5.00 *(Cap: 3.5, Comp: 3.5, Energy: 3, Sci: 4, Auto: 3.5, Tract: 3.5, Verif: 4)*

#### 1. Problem Statement
Establish sharp non-asymptotic mixing-time upper and lower bounds for MCMC, Langevin, and diffusion-augmented samplers on realistic multimodal, non-log-concave high-dimensional Bayesian posteriors (such as Bayesian neural networks and mixture models), and characterize minimal structural assumptions (e.g., weak log-concavity, isoperimetry, or tempering) that restore polynomial mixing.

#### 2. Current State of Knowledge
Durmus and Moulines (*Annals of Applied Probability* / *Bernoulli* 2017–2019) established rigorous non-asymptotic convergence bounds for Unadjusted Langevin Algorithms (ULA) under strong log-concavity and dissipativity. More recently, Chewi et al. (*COLT* 2023, *Fisher Information Lower Bounds for Sampling*) proved fundamental query-complexity lower bounds for non-log-concave sampling, showing that even finding stationary points in Fisher information or sampling with small TV error faces severe dimension/barrier bottlenecks. However, bridging worst-case lower bounds to typical-case Bayesian posteriors and proving when parallel tempering, proximal samplers, or score-based annealing achieve polynomial mixing remain open.

#### 3. Why It Is Hard
- **Metastable energy barriers:** Local samplers require $\exp(\Omega(\Delta E))$ steps to cross energy barriers between modes unless aided by global proposals or temperature ladders.
- **No-free-lunch in black-box sampling:** Separating genuinely tractable multimodal posteriors from computationally intractable (NP/counting-hard) posteriors requires fine-grained geometric criteria beyond global Poincaré or log-Sobolev constants.

#### 4. Key Literature & Anchors
- Durmus, A., & Moulines, É. (2017). *Nonasymptotic convergence analysis for the unadjusted Langevin algorithm*. Annals of Applied Probability, 27(3), 1551–1587.
- Chewi, S., Gerber, P., Lu, C., Le Gouic, T., & Rigollet, P. (2023). *Fisher information lower bounds for sampling*. COLT 2023. https://proceedings.mlr.press/v195/chewi23a.html

#### 5. Why Solving It Accelerates AI
Faster, provably mixing Bayesian samplers directly improve uncertainty quantification, active learning, Bayesian optimization, and inference-time posterior sampling (e.g., SMC/MCMC steering for LLMs and molecular ensembles).

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 7 — Enables reliable uncertainty quantification and multi-modal posterior sampling.
- **Comp (Compute Efficiency):** 7 — Replaces brute-force MCMC burn-in with provably fast tempered/diffusion samplers.
- **Energy (Energy Efficiency):** 6 — Cuts redundant sampling steps in scientific/Bayesian inference.
- **Sci (Scientific Discovery):** 8 — Directly accelerates molecular dynamics, lattice QCD, and Bayesian inverse problems.
- **Auto (Autonomy/Reasoning):** 7 — Improves calibrated uncertainty in autonomous decision-making.
- **Tract (Tractability):** 7 — Functional inequalities and proximal-sampler reductions are advancing rapidly.
- **Verif (Verifiability):** 8 — Mixing rates and effective sample size are measurable on multimodal synthetic targets.

#### 7. Concrete Milestones Toward Resolution
1. Prove tight mixing-time bounds for parallel tempering and annealed Langevin dynamics on Gaussian mixtures with varying mode separations.
2. Characterize structural conditions on Bayesian posteriors under which diffusion-based proposal samplers break exponential barriers.
3. Establish query complexity lower bounds for sampling in Wasserstein distance under bounded Poincaré/isoperimetric constants.

#### 8. Failure Modes & Risks
Average-case Bayesian posteriors in neural networks may still be #P-hard in the worst case, limiting guarantees to restricted hierarchical models.

#### 9. Cross-Disciplinary Links
Connects probability theory (functional inequalities), statistical physics, Bayesian statistics, and generative diffusion.

---

---

### MATH-029 — Sharp Computational-Statistical Gaps in Sparse PCA and High-Dimensional Tensor PCA

- **Discipline:** Mathematics
- **Subfield:** High-Dimensional Statistics & Probability
- **Problem Category:** Computational-Statistical Tradeoffs
- **Status:** Open
- **Research Maturity:** Established Foundation
- **AI Relevance:** Indirect-to-Direct
- **Evidence Quality:** High (peer-reviewed *Annals of Statistics*/COLT/STOC works)
- **Timeline Outlook:** 4–8 years
**Priority Score:** 3.30 / 5.00 *(Cap: 3, Comp: 3.5, Energy: 3, Sci: 4, Auto: 2.5, Tract: 3.5, Verif: 4)*

#### 1. Problem Statement
Determine whether the conjectured computational-statistical gaps in high-dimensional Sparse PCA and $k$-order Tensor PCA (where information-theoretically optimal recovery requires $\mathrm{SNR} \sim n^{1/2}$, whereas known polynomial-time algorithms require $\mathrm{SNR} \sim n^{k/4}$ or $k^2$ sparsity) are fundamental under average-case complexity reductions or low-degree polynomial/SQ lower bounds across all algorithmic families.

#### 2. Current State of Knowledge
In Tensor PCA (Richard & Montanari, *NeurIPS* 2014), information-theoretic recovery is possible at signal-to-noise ratio $\lambda \gtrsim d^{1/2}$, yet spectral/SoS/tensor-unfolding algorithms require $\lambda \gtrsim d^{k/4}$. Low-degree polynomial and Sum-of-Squares (SoS) lower bounds strongly support this gap, and Planted Clique reductions explain parts of Sparse PCA. However, unconditional or unified average-case hardness characterizations across general adaptive/gradient algorithms (and structured non-Gaussian tensors) remain open.

#### 3. Why It Is Hard
- **Average-case vs. worst-case:** Standard $\mathrm{P} \neq \mathrm{NP}$ reductions fail to establish average-case hardness on random instances without auxiliary conjectures (Planted Clique, random $k$-XOR).
- **Algorithmic loopholes:** Lattice-basis reduction (LLL) can sometimes bypass statistical-query and low-degree barriers in noiseless/low-noise settings.

#### 4. Key Literature & Anchors
- Richard, E., & Montanari, A. (2014). *A statistical model for tensor PCA*. NeurIPS 2014.
- Kunisky, D., Wein, A. S., & Bandeira, A. S. (2022). *Notes on computational hardness of hypothesis testing: Predictions using the low-degree likelihood ratio*. ISAAC / Springer.

#### 5. Why Solving It Accelerates AI
Clarifies the fundamental signal-to-noise limits of unsupervised multi-way feature extraction, latent-variable discovery, and tensorized representations in foundation models.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 6 — Defines fundamental limits of unsupervised structure recovery from noisy data.
- **Comp (Compute Efficiency):** 7 — Prevents futile search for polynomial-time algorithms below computational thresholds.
- **Energy (Energy Efficiency):** 6 — Guides optimal sample/SNR regimes for tensor/sparse methods.
- **Sci (Scientific Discovery):** 8 — Deeply impacts statistical inference, neuroscience, and genomics tensor analysis.
- **Auto (Autonomy/Reasoning):** 5 — Indirect via unsupervised representation learning.
- **Tract (Tractability):** 7 — Low-degree and SoS frameworks provide strong partial answers.
- **Verif (Verifiability):** 8 — Thresholds are sharply testable via synthetic planted-tensor experiments.

#### 7. Concrete Milestones Toward Resolution
1. Establish tighter average-case reductions from standard cryptographic/CSP assumptions to Tensor PCA.
2. Separate low-degree polynomial hardness from gradient-descent/Langevin hardness on spiked tensor models.
3. Characterize how structural priors (non-negativity, sparsity, smoothness) close the computational-statistical gap.

#### 8. Failure Modes & Risks
Average-case hardness conjectures may remain conditional on Planted Clique or random-CSP assumptions for decades.

#### 9. Cross-Disciplinary Links
Connects high-dimensional statistics, average-case complexity, sum-of-squares optimization, and multilinear algebra.

---

---

### MATH-030 — Mean-Field Limit and Finite-Width Fluctuation Corrections for Multi-Layer Feature Learning

- **Discipline:** Mathematics
- **Subfield:** Probability & Functional Analysis
- **Problem Category:** Mean-Field & Scaling Limits
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct
- **Evidence Quality:** High (peer-reviewed ICML/NeurIPS/Annals works)
- **Timeline Outlook:** 3–6 years
**Priority Score:** 3.58 / 5.00 *(Cap: 4, Comp: 3.5, Energy: 3, Sci: 4, Auto: 3, Tract: 3.5, Verif: 4)*

#### 1. Problem Statement
Prove global convergence and $O(1/\sqrt{N})$ or $O(1/N)$ finite-width fluctuation bounds for the Maximal Update Parameterization ($\mu$P) / mean-field feature-learning limit of *multi-layer* ($L \ge 3$) neural networks and Transformers, rigorously characterizing when the infinite-width PDE/tensor-program limit predicts finite-width training dynamics.

#### 2. Current State of Knowledge
Chizat and Bach (*NeurIPS* 2018) and Mei, Montanari, and Nguyen (*PNAS* 2018) proved global convergence of 2-layer networks in the mean-field (Wasserstein gradient flow) limit. Yang and Hu (*ICML* 2021) introduced Tensor Programs and $\mu$P, demonstrating empirically that $\mu$P enables hyperparameter transfer across widths in deep Transformers. However, proving global convergence of multi-layer ($L \ge 3$) mean-field dynamics and bounding finite-width deviations over long training horizons $T$ remain open.

#### 3. Why It Is Hard
- **Non-convexity in measure space:** Unlike 2-layer mean-field limits (which are convex in the measure $\mu$ when regularized), $L \ge 3$ layer mean-field dynamics lose convexity and couple measures across layers.
- **Horizon growth of fluctuations:** Standard propagation-of-chaos bounds degrade exponentially in training time $T$ unless uniform-in-time contractivity holds.

#### 4. Key Literature & Anchors
- Yang, G., & Hu, E. J. (2021). *Tensor programs IV: Feature learning in infinite-width neural networks*. ICML 2021. arXiv:2011.14522.
- Chizat, L., & Bach, F. (2018). *On the global convergence of gradient descent for over-parameterized models using optimal transport*. NeurIPS 2018.

#### 5. Why Solving It Accelerates AI
Rigorous multi-layer $\mu$P theory guarantees zero-shot hyperparameter transfer from small proxy models ($10^7$ params) to frontier models ($10^{11}+$ params), saving massive tuning compute.

#### 6. AI Impact Dimensions (1–10)
- **Cap (Capability):** 8 — Ensures reliable feature-learning behavior at frontier scale.
- **Comp (Compute Efficiency):** 7 — Directly enables zero-shot hyperparameter transfer across model widths/depths.
- **Energy (Energy Efficiency):** 6 — Eliminates large-scale grid searches.
- **Sci (Scientific Discovery):** 8 — Advances optimal transport, McKean-Vlasov PDEs, and propagation of chaos.
- **Auto (Autonomy/Reasoning):** 6 — Indirect via better foundation model scaling.
- **Tract (Tractability):** 7 — Tensor programs + McKean-Vlasov tools provide strong foundations.
- **Verif (Verifiability):** 8 — Finite-width vs. $\mu$P deviations are directly measurable in width-scaling sweeps.

#### 7. Concrete Milestones Toward Resolution
1. Prove uniform-in-time $O(1/\sqrt{N})$ propagation-of-chaos bounds for 2-layer and 3-layer mean-field networks.
2. Extend rigorous Tensor Program convergence proofs to depth-scaling ($\mu$P + depth) Transformer architectures.
3. Characterize when finite-width variance alters feature-learning trajectories compared to the infinite-width limit.

#### 8. Failure Modes & Risks
Practical finite-width models trained with large learning rates (at EoS) may deviate from continuous-time mean-field PDE predictions.

#### 9. Cross-Disciplinary Links
Connects optimal transport, McKean-Vlasov PDEs, random matrix theory, and foundation model scaling.

---

---

### MATH-031 — Universal Approximation vs. Sample Complexity Trade-Offs in Group-Equivariant Neural Networks

**Discipline:** Mathematics  
**Subfield:** Representation Theory / Geometric Deep Learning  
**Problem Category:** Mathematical open problem  
**Status:** OPEN  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 3.55 / 5.00 *(Cap: 4, Comp: 3, Energy: 2, Sci: 5, Auto: 3, Tract: 4, Verif: 4)*

**1. Fundamental question**
What are the tight minimax sample-complexity and parameter-complexity trade-offs for $G$-equivariant neural networks that simultaneously achieve universal approximation over high-dimensional symmetric spaces without incurring exponential tensor-order blowup?

**2. Current state of knowledge**
Maron et al. (ICML 2019; NeurIPS 2019) proved that invariant/equivariant networks can achieve universality by lifting representations to high-order tensors ($k$-order tensor spaces), while Villar et al. (NeurIPS 2021) characterized invariant/equivariant polynomials for classical groups ($O(d)$, $SO(d)$, $SE(3)$). Theoretical analyses (e.g., Mei et al., 2021; Elesedy & Zaidi, 2021) show that exact group invariance improves sample complexity by a factor scaling with the effective group size or orbit-space dimension in kernel and linear regimes. However, for deep nonlinear architectures with higher-order tensor products (such as $E(3)$-equivariant steerable networks), achieving universality requires arbitrarily high tensor degrees whose parameter count and optimization difficulty can negate statistical gains.

**3. Why is it unsolved?**
Representing all $G$-equivariant polynomials or continuous maps requires either high-order tensor products (whose dimension grows factorially/exponentially in degree) or non-polynomial nonlinearities that break clean representation-theoretic decompositions. Moreover, optimization landscapes of Clebsch-Gordan coupled layers are poorly understood compared to standard MLPs.

**4. Why does it matter for AI?**
AI systems for molecular dynamics, protein folding, materials discovery, and robotics rely on $SE(3)$ and permutation equivariance. Understanding when exact equivariance helps versus when approximate/learned equivariance (e.g., via canonicalization or data augmentation) is statistically and computationally superior directly governs scientific AI architectures.

**5. Potential breakthrough**
Sharp characterization of minimal tensor-order or frame-averaging architectures that attain near-optimal sample complexity with $O(1)$ or $O(d)$ per-layer compute overhead.

**6. Potential AI impact**
- **Intelligence:** High — Improves geometric reasoning and out-of-distribution generalization on structured physical data.
- **Compute:** Moderate — Eliminates redundant high-order tensor contractions if low-order universal equivalents exist.
- **Energy:** Low/Indirect — Fewer training epochs on scientific datasets.
- **Memory:** Moderate — Reduces activation memory of high-order spherical harmonics.
- **Autonomy:** Moderate — Improves 3D spatial perception and manipulation in robotics.
- **Hardware:** Low — Standard tensor cores suffice unless specialized sparse group-convolution kernels emerge.
- **Science:** Critical — Directly accelerates molecular, crystal, and PDE surrogate modeling.
- **Scalability:** Moderate — Resolves whether equivariance should be hard-coded at frontier scale.

**7. Research directions**
- Frame averaging and probabilistic symmetrization bounds.
- Irreducible representation truncation error analysis for $SE(3)$ transformers.
- Sample-complexity separation between exact equivariance and canonicalization-based architectures.

**8. Key references**
- H. Maron, E. Fetaya, N. Segol, and Y. Lipman, "On the Universality of Invariant Networks," *ICML*, 2019. https://arxiv.org/abs/1901.09342
- M. M. Bronstein, J. Bruna, T. Cohen, and P. Veličković, "Geometric Deep Learning: Grids, Groups, Graphs, Geodesics, and Gauges," *arXiv preprint arXiv:2104.13478*, 2021. https://arxiv.org/abs/2104.13478
- S. Villar, D. W. Hogg, K. Storey-Fisher, W. Yao, and B. Blum-Smith, "Scalars are universal: Equivariant machine learning, structured like classical physics," *NeurIPS*, 2021. https://arxiv.org/abs/2106.06610

**9. Confidence and limitations**
High confidence in the representation-theoretic gap; practical impact depends on whether large-scale non-equivariant models (e.g., AlphaFold 3 style diffusion) continue to outperform strictly equivariant ones via scale.

---

---

### MATH-032 — Stability and Computational Scalability of Multiparameter Persistent Homology

**Discipline:** Mathematics  
**Subfield:** Algebraic Topology / Topological Data Analysis  
**Problem Category:** Mathematical open problem  
**Status:** OPEN  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** MODERATE  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Medium-term (2029–2032)  
**Priority Score:** 2.80 / 5.00 *(Cap: 3, Comp: 3, Energy: 1, Sci: 4, Auto: 2, Tract: 3, Verif: 4)*

**1. Fundamental question**
Can computable, stable, and discriminative invariants be constructed for multiparameter persistent homology (MPH) that avoid the NP-hardness of the interleaving distance while retaining strong topological sensitivity for high-dimensional data?

**2. Current state of knowledge**
Single-parameter persistent homology admits a complete, discrete invariant—the persistence barcode—which is stable under the bottleneck distance and computable in polynomial time. In contrast, Carlsson and Zomorodian (2009) showed that multiparameter persistence modules have "wild" representation type, meaning no complete discrete invariant exists. Bjerkevik et al. proved that computing the interleaving distance in $\ge 2$ parameters is NP-hard. Recent surveys (Botnan & Lesnick, 2022) catalog partial invariants such as fibered barcodes, signed barcodes, and generalized persistence landscapes, but their discriminative power versus computational cost trade-off remains unresolved.

**3. Why is it unsolved?**
The category of $\mathbb{R}^n$-indexed persistence modules ($n \ge 2$) lacks a Krull-Schmidt decomposition into simple interval modules, preventing a canonical barcode representation and creating algebraic intractability.

**4. Why does it matter for AI?**
Real-world datasets (e.g., point clouds with both spatial scale and density, or neural network activation graphs across layers and thresholds) naturally require multiparameter filtrations. Scalable, differentiable MPH invariants could provide robust topological features and regularizers for GNNs and scientific ML.

**5. Potential breakthrough**
Polynomial-time computable, Lipschitz-stable vectorizations of 2-parameter persistence modules with provable completeness on natural geometric classes.

**6. Potential AI impact**
- **Intelligence:** Moderate — Enhances topological feature extraction for complex relational data.
- **Compute:** Moderate — Currently bottlenecked by $O(n^3)$ or worse algebraic computations.
- **Energy:** Low — Indirect via faster topological layers.
- **Memory:** Low — Compact topological summaries.
- **Autonomy:** Low — Minor role in SLAM/mapping.
- **Hardware:** Low — Not hardware-specific.
- **Science:** High — Useful in materials pore-network analysis, neuroscience connectomics, and protein topology.
- **Scalability:** Moderate — Needed to apply TDA to million-node graphs.

**7. Research directions**
- Signed barcodes and Möbius inversion over posets.
- Differentiable multiparameter persistence layers for deep learning.
- Approximation algorithms for matching and interleaving distances.

**8. Key references**
- M. B. Botnan and M. Lesnick, "An Introduction to Multiparameter Persistence," *EMS Press (ICRA Proceedings)* / *arXiv:2203.14289*, 2022. https://arxiv.org/abs/2203.14289
- G. Carlsson and A. Zomorodian, "The Theory of Multidimensional Persistence," *Discrete & Computational Geometry*, 42(1):71–93, 2009. https://doi.org/10.1007/s00454-009-9176-0

**9. Confidence and limitations**
High confidence in the mathematical barrier; AI relevance is moderate because neural networks often learn topological proxies without explicit persistent homology.

---

---

### MATH-033 — Exact Tensor Rank and Border Rank Complexity for Structured Multi-Linear Operations

**Discipline:** Mathematics  
**Subfield:** Algebraic Geometry / Multilinear Algebra  
**Problem Category:** Mathematical open problem  
**Status:** OPEN  
**Research Maturity:** FOUNDATIONAL  
**AI Relevance:** HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Long-term (2033–2040)  
**Priority Score:** 3.25 / 5.00 *(Cap: 3, Comp: 5, Energy: 4, Sci: 3, Auto: 1, Tract: 2, Verif: 5)*

**1. Fundamental question**
What are the exact tensor ranks and border ranks of fundamental bilinear and trilinear tensors (such as the matrix multiplication tensor $\langle n, n, n \rangle$ and attention-like 3-tensors), and what algebraic-geometric obstructions separate tensor rank from border rank?

**2. Current state of knowledge**
Unlike matrix rank, tensor rank and border rank for order-3 and higher tensors are NP-hard to compute (Håstad, 1990; Hillar & Lim, *J. ACM* 2013), and tensor rank over $\mathbb{Z}$ is undecidable (Shitov, 2016). Even for $3 \times 3$ matrix multiplication ($\langle 3,3,3 \rangle$), the exact tensor rank remains open (known to be between 19 and 23). Landsberg and collaborators have developed geometric complexity theory (GCT) and secant/cactus variety equations to bound border rank, while AI-assisted search (e.g., AlphaTensor) has discovered new rank decompositions for small fixed sizes without resolving asymptotic or structural gaps.

**3. Why is it unsolved?**
Secant varieties of Segre varieties are not closed, creating a gap between rank and border rank; furthermore, the defining equations of high-order secant varieties are largely unknown beyond small dimensions.

**4. Why does it matter for AI?**
Tensor contractions dominate deep learning (attention, convolutions, tensor-train/Tucker compression, and tensor network quantum simulation). Tighter rank decompositions directly reduce FLOPs, memory bandwidth, and energy per forward/backward pass.

**5. Potential breakthrough**
Systematic algebraic or algorithmic methods to find low-rank decompositions of structured AI tensors (e.g., batched multi-head attention) with guaranteed numerical stability.

**6. Potential AI impact**
- **Intelligence:** Low/Indirect — Enables larger models under fixed compute.
- **Compute:** Critical — Directly reduces arithmetic operations in core ML primitives.
- **Energy:** High — Fewer multiply-accumulates and data movements.
- **Memory:** High — Enables compact tensor-factorized weights and KV caches.
- **Autonomy:** Low — Indirect.
- **Hardware:** Moderate — Guides custom tensor-contraction accelerators.
- **Science:** Moderate — Accelerates tensor network simulations in physics/chemistry.
- **Scalability:** High — Improves asymptotic and practical scaling of dense linear algebra.

**7. Research directions**
- Geometric Complexity Theory (GCT) and Koszul flattenings for border rank lower bounds.
- Numerically stable low-border-rank approximations (since border-rank algorithms can suffer catastrophic cancellation).
- RL/symbolic search over finite fields and $\mathbb{R}$ for structured tensor decompositions.

**8. Key references**
- C. J. Hillar and L.-H. Lim, "Most Tensor Problems Are NP-Hard," *Journal of the ACM*, 60(6):1–39, 2013. https://arxiv.org/abs/0911.1393
- J. M. Landsberg, *Tensors: Geometry and Applications*, Graduate Studies in Mathematics, Vol. 128, AMS, 2012. https://www.ams.org/books/gsm/128/

**9. Confidence and limitations**
High confidence in the mathematical intractability; practical AI gains require decompositions that are also numerically stable in FP16/FP8, not merely low algebraic rank.

---

---

### MATH-034 — Singular Learning Theory: Exact Computation of the Real Log Canonical Threshold (RLCT) in Deep Architectures

**Discipline:** Mathematics  
**Subfield:** Algebraic Geometry / Statistical Learning Theory  
**Problem Category:** Mathematical open problem  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** EMERGING  
**AI Relevance:** VERY HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 3.65 / 5.00 *(Cap: 4, Comp: 3, Energy: 2, Sci: 5, Auto: 3, Tract: 4, Verif: 5)*

**1. Fundamental question**
Can the Real Log Canonical Threshold (RLCT) $\lambda$ and multiplicity $m$ of singular neural network parameter spaces (including transformers and deep residual networks) be characterized analytically or estimated with rigorous finite-sample error bounds?

**2. Current state of knowledge**
Watanabe's Singular Learning Theory (2009) established via Hironaka's resolution of singularities that the asymptotic free energy and generalization error of a singular Bayesian model are governed by the RLCT $\lambda$ rather than half the parameter count $d/2$. Exact RLCTs have been computed for simple architectures (e.g., 3-layer linear networks, reduced-rank regression, small ReLU networks), but exact algebraic resolution is intractable for deep nonlinear networks. Recently, Lau et al. (2023/2024) introduced the Local Learning Coefficient (LLC) as a scalable MCMC-based estimator of $\lambda$ for modern neural networks, linking LLC jumps to phase transitions and grokking.

**3. Why is it unsolved?**
Computing the RLCT requires resolving singularities of the Kullback-Leibler divergence $K(w) = 0$ variety via blow-ups, a process that grows super-exponentially in complexity with network depth, width, and non-polynomial activations. Furthermore, proving that empirical LLC estimators converge to the true $\lambda$ in non-equilibrium SGD trajectories remains open.

**4. Why does it matter for AI?**
SLT provides one of the few mathematically principled frameworks explaining why heavily overparameterized neural networks generalize, why phase transitions (like induction-head formation and grokking) occur during training, and how to measure effective model complexity.

**5. Potential breakthrough**
Rigorous non-asymptotic bounds linking LLC estimates to out-of-distribution generalization and emergent capability transitions in transformers.

**6. Potential AI impact**
- **Intelligence:** High — Explains and predicts structural phase transitions and compositional generalization.
- **Compute:** Moderate — Could enable early stopping or architecture selection based on singularity geometry.
- **Energy:** Low — Indirect via avoiding wasted training runs.
- **Memory:** Low — Analytical tool.
- **Autonomy:** Moderate — Predicts when agents undergo abrupt behavioral shifts.
- **Hardware:** Low — Not hardware-focused.
- **Science:** Critical — Bridges algebraic geometry and empirical deep learning science.
- **Scalability:** High — Provides a complexity measure that scales with effective degrees of freedom rather than raw parameter count.

**7. Research directions**
- Analytical RLCT formulas for attention-head and MLP parameter symmetries.
- Convergence guarantees for SGLD-based Local Learning Coefficient estimators.
- Connecting RLCT phase transitions to mechanistic interpretability circuit formation.

**8. Key references**
- S. Watanabe, *Algebraic Geometry and Statistical Learning Theory*, Cambridge University Press, 2009. https://doi.org/10.1017/CBO9780511800474
- E. Lau, D. Murfet, and S. Wei, "Quantifying Degeneracy in Singular Models via the Learning Coefficient," *arXiv preprint arXiv:2308.12108*, 2023. https://arxiv.org/abs/2308.12108

**9. Confidence and limitations**
High confidence in the mathematical foundation; extending equilibrium Bayesian SLT results to non-equilibrium Adam/SGD training remains an active theoretical gap.

---

---

### MATH-035 — Information Geometry and Natural Gradient Tractability on Singular Neural Manifolds

**Discipline:** Mathematics  
**Subfield:** Information Geometry / Differential Geometry  
**Problem Category:** Mathematical open problem  
**Status:** OPEN  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Medium-term (2029–2032)  
**Priority Score:** 3.50 / 5.00 *(Cap: 3, Comp: 5, Energy: 4, Sci: 3, Auto: 2, Tract: 4, Verif: 4)*

**1. Fundamental question**
How can natural gradient descent and Fisher-Rao geometry be formulated and approximated with provable convergence guarantees on singular statistical manifolds where the Fisher Information Matrix (FIM) is rank-deficient and exhibits extreme eigenvalue anisotropy?

**2. Current state of knowledge**
Amari (1998) introduced natural gradient descent using the inverse FIM $F(\theta)^{-1}$ as a Riemannian metric, achieving parameterization invariance. Martens (2014/2020) connected natural gradient to Generalized Gauss-Newton methods and scalable approximations like K-FAC. However, Karakida et al. (2019) showed via random matrix theory that the FIM of deep neural networks has a pathological spectrum: a tiny number of huge eigenvalues and a bulk of near-zero eigenvalues due to parameter symmetries and singularities. Standard Tikhonov damping $F + \lambda I$ breaks parameterization invariance and lacks tight global convergence guarantees on singular manifolds.

**3. Why is it unsolved?**
At singularities, the Fisher metric ceases to be a Riemannian metric (it becomes degenerate), so geodesics and steepest-descent directions are non-unique or ill-defined. Designing an invariant, computationally $O(N)$-scalable preconditioner that handles zero-eigenvalue subspaces remains open.

**4. Why does it matter for AI?**
Second-order and natural-gradient approximations (such as K-FAC, Shampoo, SOAP, and Muon) have shown major wall-clock speedups in LLM pretraining. A rigorous geometric theory for singular manifolds would unlock faster, more stable optimizers without ad-hoc damping heuristics.

**5. Potential breakthrough**
A parameterization-invariant generalized inverse or quotient-manifold natural gradient with $O(N)$ per-step cost and provable acceleration over Adam.

**6. Potential AI impact**
- **Intelligence:** Moderate — Better optimization reaches flatter, better-generalizing minima.
- **Compute:** Very High — Directly reduces training steps and wall-clock FLOPs.
- **Energy:** High — Fewer training iterations directly cut data-center energy.
- **Memory:** Moderate — Requires low-memory curvature approximations.
- **Autonomy:** Low — Indirect.
- **Hardware:** Moderate — Shapes matrix-preconditioning support in future accelerators.
- **Science:** Moderate — Advances differential geometry of statistical models.
- **Scalability:** High — Crucial for training trillion-parameter models within power budgets.

**7. Research directions**
- Quotient-manifold geometry modulo neural network symmetries (scaling, permutation).
- Spectral-bulk-aware adaptive damping for Generalized Gauss-Newton matrices.
- Connection between Wasserstein information geometry and Fisher-Rao geometry in generative models.

**8. Key references**
- J. Martens, "New Insights and Perspectives on the Natural Gradient Method," *Journal of Machine Learning Research*, 21(146):1–76, 2020. https://arxiv.org/abs/1412.1193
- R. Karakida, S. Akaho, and S. Amari, "Universal Statistics of Fisher Information in Deep Neural Networks: Mean Field Approach," *AISTATS*, 2019. https://arxiv.org/abs/1808.07172

**9. Confidence and limitations**
High confidence in the spectral pathology of deep FIMs; practical impact depends on keeping preconditioner memory and communication overhead below first-order baselines.

---

---

### MATH-036 — Expressive Completeness Beyond the $k$-Weisfeiler-Leman Hierarchy for Geometric and Subgraph GNNs

**Discipline:** Mathematics  
**Subfield:** Graph Theory / Combinatorics  
**Problem Category:** Mathematical open problem  
**Status:** OPEN  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 3.35 / 5.00 *(Cap: 4, Comp: 3, Energy: 2, Sci: 4, Auto: 2, Tract: 4, Verif: 5)*

**1. Fundamental question**
What is the minimal polynomial-time hierarchy of graph invariants or subgraph-aggregation operators that strictly exceeds 1-WL (and bounded-$k$ WL) expressiveness while maintaining linear or near-linear complexity in graph size?

**2. Current state of knowledge**
Morris et al. (AAAI 2019) and Xu et al. (ICLR 2019) proved that standard message-passing GNNs are bounded in expressive power by the 1-dimensional Weisfeiler-Leman (1-WL) isomorphism test. Higher-order $k$-GNNs and Maron et al.'s tensor networks match $k$-WL / folklore $k$-WL, but require $O(n^k)$ space and time, which is prohibitive for large graphs. Subgraph GNNs, random-feature GNNs, and homomorphism-counting architectures break 1-WL, yet a unified, tight classification of their exact expressive power relative to $k$-WL and their generalization trade-offs remains incomplete (Morris et al., *JMLR* 2023).

**3. Why is it unsolved?**
Graph isomorphism itself sits in quasi-polynomial time (Babai, 2016) and is not known to be in P; moreover, Cai-Fürer-Immerman (CFI) graphs show that fixed-$k$ WL cannot distinguish all non-isomorphic graphs, creating a fundamental tension between combinatorial completeness and $O(|E|)$ scalability.

**4. Why does it matter for AI?**
Graphs represent molecules, protein interaction networks, chip netlists, and knowledge graphs. Standard GNNs cannot even count triangles or distinguish simple regular graphs, limiting reasoning in molecular design, EDA/chip placement, and relational AI.

**5. Potential breakthrough**
Scalable $O(n \log n)$ or $O(|E|)$ graph architectures with provable completeness on planar, bounded-treewidth, or molecular graph classes.

**6. Potential AI impact**
- **Intelligence:** High — Strengthens relational and structural reasoning.
- **Compute:** Moderate — Avoids $O(n^3)$ tensor blowup of 3-WL networks.
- **Energy:** Low — Indirect.
- **Memory:** Moderate — Keeps graph representations sparse.
- **Autonomy:** Moderate — Improves planning over state-transition graphs.
- **Hardware:** Low — Standard sparse GPU kernels.
- **Science:** Very High — Directly boosts drug discovery, materials screening, and circuit design.
- **Scalability:** High — Enables expressive GNNs on million-node industrial graphs.

**7. Research directions**
- Subgraph GNNs with bounded-radius ego-network policies.
- Topological and simplicial/cellular message passing.
- Homomorphism-count bases and spectral/cycle-basis encodings.

**8. Key references**
- C. Morris, Y. Lipman, H. Maron, B. Rieck, N. M. Kriege, M. Grohe, M. Fey, and K. Borgwardt, "Weisfeiler and Leman go Machine Learning: The Story so Far," *Journal of Machine Learning Research*, 24(333):1–59, 2023. https://arxiv.org/abs/2112.09992
- K. Xu, W. Hu, J. Leskovec, and S. Jegelka, "How Powerful are Graph Neural Networks?," *ICLR*, 2019. https://arxiv.org/abs/1810.00826

**9. Confidence and limitations**
High confidence in the 1-WL ceiling; practical gains on real-world graphs also depend on feature noise and generalization, not just isomorphism power.

---

---

### MATH-037 — Explicit Optimal Spectral Expander Constructions and Sparse Neural Connectivity Lower Bounds

**Discipline:** Mathematics  
**Subfield:** Combinatorics / Spectral Graph Theory  
**Problem Category:** Mathematical open problem  
**Status:** PARTIALLY SOLVED  
**Research Maturity:** FOUNDATIONAL  
**AI Relevance:** MODERATE  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Medium-term (2029–2032)  
**Priority Score:** 3.00 / 5.00 *(Cap: 2, Comp: 4, Energy: 4, Sci: 3, Auto: 1, Tract: 3, Verif: 5)*

**1. Fundamental question**
Can explicit, deterministic, polynomial-time constructions of optimal bipartite Ramanujan expanders be found for arbitrary degree $d$ and arbitrary layer sizes $(n, m)$, and what are the tight lower bounds on sparsity versus representational expressivity and gradient mixing in deep sparse networks?

**2. Current state of knowledge**
Hoory, Linial, and Wigderson (2006) surveyed explicit algebraic constructions of expanders, and Marcus, Spielman, and Srivastava (2015) proved the existence of infinite families of bipartite Ramanujan graphs of all degrees via interlacing polynomials—though converting that existence proof into fast deterministic constructions for arbitrary sizes remains challenging (Cohen, 2016 gave polynomial-time constructions in certain regimes). In deep learning, Prabhu et al. (ICML 2018) and others showed that Ramanujan expander topologies preserve accuracy at extreme sparsity, but tight theoretical bounds linking spectral gap to nonlinear gradient flow remain open.

**3. Why is it unsolved?**
Constructing optimal unbalanced bipartite expanders for arbitrary $(n, m, d)$ requires deep algebraic number theory or interlacing polynomial methods that do not easily generalize to layered, weighted, nonlinear compositions.

**4. Why does it matter for AI?**
Static and dynamic sparse neural networks reduce parameter count and memory bandwidth—the primary energy bottleneck in AI inference. Provably optimal sparse connectivity graphs prevent layer collapse and disconnected subnetworks without expensive dense-to-sparse training.

**5. Potential breakthrough**
Hardware-friendly, block-structured Ramanujan expander topologies that match dense transformer/MLP quality at 90%+ sparsity.

**6. Potential AI impact**
- **Intelligence:** Low — Preserves rather than increases dense capability.
- **Compute:** High — Cuts FLOPs and memory fetches in linear/MLP layers.
- **Energy:** High — Directly reduces off-chip SRAM/HBM traffic.
- **Memory:** Very High — Enables much larger models in fixed memory.
- **Autonomy:** Low — Indirect via edge deployment.
- **Hardware:** Moderate — Co-designs well with structured 2:4 or block-sparse tensor cores.
- **Science:** Moderate — Advances explicit combinatorics.
- **Scalability:** High — Reduces cost of frontier inference.

**7. Research directions**
- Explicit constructions of unbalanced bipartite Ramanujan graphs for rectangular weight matrices.
- Spectral-gap-preserving dynamic sparse training (rigged lottery tickets).
- Hardware-aligned block-expander topologies.

**8. Key references**
- S. Hoory, N. Linial, and A. Wigderson, "Expander Graphs and their Applications," *Bulletin of the American Mathematical Society*, 43(4):439–561, 2006. https://doi.org/10.1090/S0273-0979-06-01126-8
- A. W. Marcus, D. A. Spielman, and N. Srivastava, "Interlacing Families I: Bipartite Ramanujan Graphs of All Degrees," *Annals of Mathematics*, 182(1):307–325, 2015. https://arxiv.org/abs/1304.4132

**9. Confidence and limitations**
High confidence in the mathematical theory; practical speedups on GPUs require structured sparsity patterns rather than arbitrary unstructured expanders.

---

---

### MATH-038 — Phase Transitions and Algorithmic Hardness Thresholds in Random Constraint Satisfaction Problems

**Discipline:** Mathematics  
**Subfield:** Combinatorics / Average-Case Complexity  
**Problem Category:** Mathematical open problem  
**Status:** OPEN  
**Research Maturity:** FOUNDATIONAL  
**AI Relevance:** MODERATE  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Long-term (2033–2040)  
**Priority Score:** 2.95 / 5.00 *(Cap: 3, Comp: 3, Energy: 2, Sci: 4, Auto: 2, Tract: 2, Verif: 5)*

**1. Fundamental question**
What precisely characterizes the statistical-to-computational gaps and algorithmic phase transitions (such as the overlap gap property) in random constraint satisfaction problems ($k$-SAT, planted clique, spin-glass ground states) for polynomial-time algorithms including Sum-of-Squares and neural solvers?

**2. Current state of knowledge**
Barak et al. (2019) established nearly tight Sum-of-Squares lower bounds for the planted clique problem via pseudocalibration, proving that constant-degree SoS cannot cross the $k = \Theta(\sqrt{n})$ barrier despite information-theoretic detectability at $k \approx 2 \log_2 n$. In random $k$-SAT and spin glasses, Gamarnik and Sudan introduced the Overlap Gap Property (OGP), showing that geometric clustering of solutions obstructs stable local and low-degree polynomial algorithms. However, whether OGP is a universal barrier for all polynomial-time algorithms (including learned neural heuristics) remains open.

**3. Why is it unsolved?**
Average-case lower bounds cannot rely on worst-case NP-hardness reductions and instead require proving that specific broad classes of algorithms (low-degree polynomials, SoS, message passing) fail over random ensembles, which still leaves gaps for non-local or algebraic algorithms.

**4. Why does it matter for AI?**
Combinatorial reasoning, SAT/SMT solving, planning, and probabilistic inference in AI agents frequently encounter phase transitions between easy and hard instances. Understanding which problem structures are inherently intractable versus learnable prevents wasted compute on unsolvable regimes.

**5. Potential breakthrough**
Tight characterization of average-case hardness for neural/reinforcement-learning combinatorial solvers relative to SoS and low-degree polynomials.

**6. Potential AI impact**
- **Intelligence:** Moderate — Clarifies theoretical limits of neural combinatorial reasoning.
- **Compute:** Moderate — Guides hybrid neural-symbolic solver allocation.
- **Energy:** Low — Indirect.
- **Memory:** Low — Analytical.
- **Autonomy:** Moderate — Bounds worst/average-case planning reliability.
- **Hardware:** Low — Also benchmarks Ising/annealing hardware claims.
- **Science:** High — Deeply connected to statistical physics of disordered systems.
- **Scalability:** Low — Fundamental complexity barrier.

**7. Research directions**
- Low-degree polynomial hardness and pseudocalibration for planted inference.
- Multi-overlap gap property (m-OGP) bounds for Lipschitz algorithms and GNNs.
- Average-case reductions between planted problems.

**8. Key references**
- B. Barak, S. Hopkins, J. Kelner, P. K. Kothari, A. Moitra, and A. Potechin, "A Nearly Tight Sum-of-Squares Lower Bound for the Planted Clique Problem," *SIAM Journal on Computing*, 48(2):687–735, 2019. https://arxiv.org/abs/1604.03084
- D. Gamarnik, "The overlap gap property: A topological barrier to optimizing over random structures," *PNAS*, 118(41):e2108492118, 2021. https://doi.org/10.1073/pnas.2108492118

**9. Confidence and limitations**
High confidence in SoS/OGP barriers; whether structured real-world AI planning instances exhibit the same gaps as random ensembles is an open empirical question.

---

---

### MATH-039 — Dynamic and Streaming Submodular Optimization Under Complex Matroid Constraints

**Discipline:** Mathematics  
**Subfield:** Combinatorial Optimization  
**Problem Category:** Algorithmic limitation  
**Status:** PARTIALLY SOLVED  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** MODERATE  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 3.05 / 5.00 *(Cap: 3, Comp: 4, Energy: 2, Sci: 2, Auto: 3, Tract: 4, Verif: 4)*

**1. Fundamental question**
What are the tightest achievable approximation ratios and polylogarithmic update-time bounds for fully dynamic and streaming submodular maximization under general matroid and $p$-system constraints?

**2. Current state of knowledge**
For insertion-only streaming, tight approximation bounds and memory-optimal algorithms exist for cardinality and matroid constraints (e.g., Kazemi et al., ICML 2019). For fully dynamic streams (supporting both insertions and deletions), Lattanzi et al. (NeurIPS 2020) solved cardinality constraints, and Dütting et al. (ICML 2023) achieved the first constant-factor (4-approximate) fully dynamic algorithm over matroids with $\tilde{O}(k^2)$ amortized update time. Closing the gap between the 4-approximation and the static $(1 - 1/e)$ or $1/2$ bounds while achieving polylogarithmic-in-$k$ update times remains open.

**3. Why is it unsolved?**
Deletions can invalidate the greedy marginal-gain invariant across dependent matroid bases, forcing expensive re-evaluations unless intricate randomized or continuous-greedy data structures are maintained.

**4. Why does it matter for AI?**
Submodular maximization underpins active learning, data-subset selection (coreset curation for LLM pretraining), diverse retrieval-augmented generation (RAG), and multi-agent sensor placement. Dynamic algorithms allow real-time data curation as corpora evolve.

**5. Potential breakthrough**
$(1 - 1/e - \epsilon)$ or $2$-approximate fully dynamic matroid algorithms with $\text{polylog}(n, k)$ update time.

**6. Potential AI impact**
- **Intelligence:** Low/Moderate — Improves diversity and informativeness in active data selection.
- **Compute:** High — Cuts training compute via dynamic coreset maintenance.
- **Energy:** Moderate — Less redundant data processed during continual training.
- **Memory:** Moderate — Streaming algorithms bound memory footprint.
- **Autonomy:** Moderate — Real-time sensor/task allocation in robotic fleets.
- **Hardware:** Low — Software algorithmic advance.
- **Science:** Low — General optimization utility.
- **Scalability:** High — Enables continual dataset deduplication at web scale.

**7. Research directions**
- Dynamic continuous-greedy and multilinear-extension maintenance.
- Submodular maximization under differential privacy and dynamic streams.
- Lower bounds on query complexity in dynamic matroid models.

**8. Key references**
- P. Dütting, F. Fusco, S. Lattanzi, A. Norouzi-Fard, and M. Zadimoghaddam, "Fully Dynamic Submodular Maximization over Matroids," *ICML*, 2023. https://arxiv.org/abs/2305.19918
- E. Kazemi, M. Mitrovic, M. Zadimoghaddam, S. Lattanzi, and A. Karbasi, "Submodular Streaming in All Its Glory: Tight Approximation, Minimum Memory and Low Adaptive Complexity," *ICML*, 2019. https://arxiv.org/abs/1905.00948

**9. Confidence and limitations**
High confidence in the algorithmic bounds; practical AI impact depends on whether coreset selection outperforms simple random/heuristic filtering at trillion-token scale.

---

---

### MATH-040 — Superpolynomial Proof-Complexity Lower Bounds for Frege and Extended Frege Systems

**Discipline:** Mathematics  
**Subfield:** Mathematical Logic / Proof Complexity  
**Problem Category:** Mathematical open problem  
**Status:** OPEN  
**Research Maturity:** FOUNDATIONAL  
**AI Relevance:** MODERATE  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Fundamental unknown  
**Priority Score:** 2.75 / 5.00 *(Cap: 4, Comp: 2, Energy: 1, Sci: 4, Auto: 2, Tract: 1, Verif: 5)*

**1. Fundamental question**
Do there exist families of propositional tautologies that require superpolynomial proof size in Frege ($F$) or Extended Frege ($EF$) proof systems?

**2. Current state of knowledge**
Exponential lower bounds are known for weak proof systems such as Resolution, Cutting Planes, Polynomial Calculus, and bounded-depth ($\text{AC}^0$) Frege (Beame & Pitassi, 1998; Krajíček, 1996). However, proving *any* superpolynomial lower bound for unrestricted Frege or Extended Frege remains completely open. Moreover, proving an Extended Frege lower bound is intimately tied to circuit lower bounds and $\text{NP} \neq \text{coNP}$ (Cook & Reckhow, 1979), and Krajíček's feasible interpolation results show that certain $EF$ lower bounds would imply breaking cryptographic one-way functions.

**3. Why is it unsolved?**
$EF$ can introduce arbitrary auxiliary variables ($p \leftrightarrow \phi$), effectively simulating polynomial-size Boolean circuits; thus, proving lower bounds for $EF$ faces the same "natural proofs" and relativization barriers as general circuit lower bounds.

**4. Why does it matter for AI?**
Automated theorem provers, SAT/SMT solvers, and formal verification engines for AI systems are fundamentally constrained by proof length. Understanding which tautologies have short $EF$ proofs (via lemma/definition invention) versus which are inherently exponential clarifies the theoretical ceiling of automated reasoning.

**5. Potential breakthrough**
Even conditional or structured lower bounds for Frege systems, or proof-complexity characterizations of neural lemma-generation heuristics.

**6. Potential AI impact**
- **Intelligence:** High — Illuminates the power of auxiliary definitions (lemmas) in mathematical reasoning.
- **Compute:** Low/Indirect — Theoretical limit on proof search.
- **Energy:** Low — Not directly applicable.
- **Memory:** Low — Theoretical.
- **Autonomy:** Low — Indirect via formal verification.
- **Hardware:** Low — Not applicable.
- **Science:** High — Deep foundational question in logic and complexity.
- **Scalability:** Low — Fundamental barrier.

**7. Research directions**
- Proof complexity generators and pseudo-randomness connections (Krajíček).
- Lower bounds for $\text{TC}^0$-Frege (relevant to neural threshold circuits).
- Algebraic proof systems with extension variables.

**8. Key references**
- P. Beame and T. Pitassi, "Propositional Proof Complexity: Past, Present, and Future," *Bulletin of the EATCS*, 65:66–89, 1998. https://cseweb.ucsd.edu/~russell/beame-pitassi.pdf
- T. Pitassi and I. Tzameret, "Algebraic Proof Complexity: Progress, Frontiers and Challenges," *ACM SIGLOG News*, 3(3):21–43, 2016. https://arxiv.org/abs/1607.02660

**9. Confidence and limitations**
High confidence that this is one of the deepest open problems in logic; its timeline is a fundamental unknown, and its connection to practical AI theorem proving is foundational rather than immediate.

---

---

### MATH-041 — Automated Translation Between Informal Mathematics and Dependent Type Theory (Autoformalization)

**Discipline:** Mathematics  
**Subfield:** Mathematical Logic / Type Theory  
**Problem Category:** Research opportunity  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** EMERGING  
**AI Relevance:** VERY HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 4.00 / 5.00 *(Cap: 5, Comp: 3, Energy: 2, Sci: 5, Auto: 4, Tract: 4, Verif: 5)*

**1. Fundamental question**
Can formal semantic equivalence and faithful, library-coherent translation be guaranteed when mapping informal mathematical prose into dependent type theory (such as Lean's Calculus of Inductive Constructions)?

**2. Current state of knowledge**
Wu et al. (NeurIPS 2022) demonstrated that LLMs can translate competition-level math statements into Isabelle/HOL, and subsequent benchmarks (ProofNet, LeanDojo, PutnamBench) extended this to Lean 4 and `mathlib`. However, as Szegedy and collaborators noted, a proof assistant kernel only checks *type-correctness* and internal consistency—it cannot verify *semantic faithfulness* to the informal statement. Models frequently suffer from "semantic drift" (trivializing hypotheses, misinterpreting implicit domain conventions, or duplicating existing `mathlib` definitions).

**3. Why is it unsolved?**
Informal mathematics relies on massive implicit context, abuse of notation, and unstated type coercions, whereas dependent type theory requires total explicitness down to universe levels and definitional equality. There is no formal oracle for informal-to-formal equivalence.

**4. Why does it matter for AI?**
Autoformalization is the bottleneck for scaling verified mathematical and scientific reasoning: once a problem is formalized, proof assistants provide 100% hallucination-free verification, enabling self-play and RL over infinite synthetic mathematical curricula.

**5. Potential breakthrough**
Bidirectional formal-informal round-trip verification and project-scale dependency-graph autoformalization that faithfully formalizes entire research papers.

**6. Potential AI impact**
- **Intelligence:** Critical — Unlocks verified self-play in mathematics and formal reasoning.
- **Compute:** Moderate — Enables targeted proof search without noisy reward models.
- **Energy:** Low — Indirect.
- **Memory:** Moderate — Requires retrieval over massive formal libraries (`mathlib`).
- **Autonomy:** High — Enables autonomous mathematical research assistants.
- **Hardware:** Low — Software/AI-for-Math.
- **Science:** Critical — Turns informal scientific theories into machine-checked specifications.
- **Scalability:** Very High — Overcomes human formalization labor bottleneck.

**7. Research directions**
- Semantic faithfulness verification via back-translation and unit-testing (counterexample search).
- Agentic compiler-in-the-loop repair for Lean 4 / Rocq.
- Type-theoretic representations tailored for LLM generation.

**8. Key references**
- Y. Wu, A. Q. Jiang, W. Li, M. Rabe, C. Staats, M. Jamnik, and C. Szegedy, "Autoformalization with Large Language Models," *NeurIPS*, 2022. https://arxiv.org/abs/2205.12615
- Z. Azerbayev, B. Piotrowski, H. Schoelkopf, E. W. Ayers, D. Radev, and J. Avigad, "ProofNet: Autoformalizing and Formally Proving Undergraduate-Level Mathematics," *arXiv preprint arXiv:2302.12433*, 2023. https://arxiv.org/abs/2302.12433

**9. Confidence and limitations**
High confidence in both rapid near-term progress and the fundamental semantic-faithfulness gap; complete formalization of open research-level mathematics remains challenging.

---

---

### MATH-042 — Soundness and Completeness of Causal Identifiability in Partially Observed Cyclic Structural Causal Models

**Discipline:** Mathematics  
**Subfield:** Causal Inference / Probability & Graph Theory  
**Problem Category:** Mathematical open problem  
**Status:** PARTIALLY SOLVED  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 3.55 / 5.00 *(Cap: 4, Comp: 3, Energy: 2, Sci: 4, Auto: 4, Tract: 4, Verif: 4)*

**1. Fundamental question**
Under what general graphical and algebraic conditions is an interventional or counterfactual causal effect identifiable from observational (and partial experimental) data in cyclic Structural Causal Models (SCMs) with latent confounders and selection bias?

**2. Current state of knowledge**
For acyclic SCMs (DAGs/ADMGs), Pearl's do-calculus and Shpitser & Pearl's ID algorithm are sound and complete for nonparametric interventional identifiability. However, real-world physical, biological, and economic systems contain feedback loops (cycles). Bongers, Forré, Peters, and Mooij (*Annals of Statistics*, 2021) established rigorous foundations for cyclic SCMs via "simple SCMs" and $\sigma$-separation, and Forré & Mooij (2020) extended do-calculus to modular/cyclic settings. Yet complete, polynomial-time identification algorithms for general cyclic SCMs (especially for counterfactuals and non-simple cycles) remain open.

**3. Why is it unsolved?**
In cyclic models, interventions can alter solvability, create multiple equilibria, or break uniqueness, meaning standard marginalization and graphical d-separation fail without delicate regularity assumptions.

**4. Why does it matter for AI?**
Autonomous agents operating in closed-loop environments, biological gene-regulatory networks, and economic markets interact with cyclic feedback systems. Reliable causal reasoning and safe policy evaluation require mathematically sound cyclic identifiability.

**5. Potential breakthrough**
Complete, algorithmically efficient identification and counterfactual bounding procedures for cyclic SCMs with latent variables.

**6. Potential AI impact**
- **Intelligence:** High — Enables principled causal reasoning in feedback systems.
- **Compute:** Low/Moderate — Avoids exponential brute-force causal discovery.
- **Energy:** Low — Indirect.
- **Memory:** Low — Analytical.
- **Autonomy:** Very High — Essential for safe closed-loop control and policy intervention.
- **Hardware:** Low — Software/theory.
- **Science:** Very High — Critical for systems biology, climate modeling, and economics.
- **Scalability:** Moderate — Graph algorithms can be computationally heavy on dense cyclic graphs.

**7. Research directions**
- Complete ID algorithms under $\sigma$-separation for directed mixed graphs.
- Partial identification (tight causal bounds) in non-identifiable cyclic regimes.
- Integration of cyclic SCM theory with neural causal discovery.

**8. Key references**
- S. Bongers, P. Forré, J. Peters, and J. M. Mooij, "Foundations of Structural Causal Models with Cycles and Latent Variables," *The Annals of Statistics*, 49(5):2885–2915, 2021. https://arxiv.org/abs/1611.06221
- P. Forré and J. M. Mooij, "Causal Calculus in the Presence of Cycles, Latent Confounders and Selection Bias," *UAI*, 2020. https://arxiv.org/abs/1901.00433

**9. Confidence and limitations**
High confidence in the mathematical framework; practical impact requires bridging nonparametric graphical identifiability with high-dimensional representation learning.

---

---

### MATH-043 — Categorical Semantics and Compositional Generalization for Differentiable Programming

**Discipline:** Mathematics  
**Subfield:** Category Theory / Semantics of Computation  
**Problem Category:** Mathematical open problem  
**Status:** ACTIVE RESEARCH  
**Research Maturity:** EMERGING  
**AI Relevance:** MODERATE  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Medium-term (2029–2032)  
**Priority Score:** 3.10 / 5.00 *(Cap: 3, Comp: 3, Energy: 2, Sci: 4, Auto: 3, Tract: 3, Verif: 4)*

**1. Fundamental question**
Can a unified categorical semantics (combining reverse derivative categories, optics/lenses, and probabilistic monads) rigorously characterize when composed neural-symbolic and differentiable programs preserve convergence, differentiability, and compositional generalization?

**2. Current state of knowledge**
Fong, Spivak, and Tuyéras (2019) modeled supervised learning as functors, while Cruttwell, Gavranović, Ghani, Wilson, and Zanasi (ESOP 2022 / arXiv:2103.01931) unified parameterized maps (`Para`), bidirectional lenses, and Cartesian Reverse Differential Categories to capture gradient-based learning categorically. However, extending these semantics cleanly to stochastic control flow, discontinuous/piecewise-smooth activations, non-Euclidean manifolds, and higher-order optimization (meta-learning) without losing compositional soundness remains open.

**3. Why is it unsolved?**
Standard reverse-mode automatic differentiation breaks down at measure-zero non-differentiable boundaries (e.g., ReLU kinks, branching control flow) and in stochastic sampling nodes, where naive categorical composition fails to match Clarke subdifferentials or unbiased score-function estimators.

**4. Why does it matter for AI?**
Modern AI pipelines compose heterogeneous modules (transformers, physics simulators, differentiable renderers, and discrete planners). A sound compositional semantics prevents subtle gradient bugs, enables compiler-level algebraic optimizations, and clarifies architectural inductive biases.

**5. Potential breakthrough**
Complete denotational semantics for stochastic, higher-order differentiable programming languages that guides automatic compiler fusion and correctness verification.

**6. Potential AI impact**
- **Intelligence:** Moderate — Supports principled neural-symbolic compositionality.
- **Compute:** Moderate — Enables algebraic/categorical compiler optimizations for AD.
- **Energy:** Low — Indirect via cleaner compiler IRs.
- **Memory:** Moderate — Better checkpointing and adjoint-mode memory management.
- **Autonomy:** Moderate — Safer composition of learned and classical control modules.
- **Hardware:** Low — Compiler/PL theory.
- **Science:** High — Unifies physics-based differentiable simulation with ML.
- **Scalability:** Moderate — Improves maintainability of complex multi-modal training graphs.

**7. Research directions**
- Categorical semantics of Clarke subdifferentials and stochastic AD.
- String-diagrammatic compiler intermediate representations for tensor + AD pipelines.
- Compositional game theory and multi-agent learning via open games.

**8. Key references**
- G. S. H. Cruttwell, B. Gavranović, N. Ghani, P. Wilson, and F. Zanasi, "Categorical Foundations of Gradient-Based Learning," *ESOP*, 2022. https://arxiv.org/abs/2103.01931
- B. Fong, D. I. Spivak, and R. Tuyéras, "Backprop as Functor: A Compositional Perspective on Supervised Learning," *LICS*, 2019. https://arxiv.org/abs/1711.10455

**9. Confidence and limitations**
High confidence in the mathematical coherence of existing frameworks; direct impact on frontier AI performance is currently indirect compared to empirical scaling.

---

---

### MATH-044 — Decidability and Complexity Boundaries of Nonlinear Real Arithmetic ($\text{Th}(\mathbb{R}, +, \times, \exp)$) for Formal Neural Verification

**Discipline:** Mathematics  
**Subfield:** Model Theory / Mathematical Logic  
**Problem Category:** Mathematical open problem  
**Status:** OPEN  
**Research Maturity:** FOUNDATIONAL  
**AI Relevance:** HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Fundamental unknown  
**Priority Score:** 3.00 / 5.00 *(Cap: 3, Comp: 3, Energy: 1, Sci: 4, Auto: 4, Tract: 1, Verif: 5)*

**1. Fundamental question**
Is the first-order theory of the real numbers with addition, multiplication, and exponentiation—$\text{Th}(\mathbb{R}, +, \times, \exp)$, known as Tarski's exponential function problem—decidable, and what are the tightest decidable fragments applicable to verifying neural networks with smooth activations?

**2. Current state of knowledge**
Tarski proved that real closed fields $\text{Th}(\mathbb{R}, +, \times)$ are decidable (with doubly exponential complexity). Macintyre and Wilkie (1996) proved that $\text{Th}(\mathbb{R}, +, \times, \exp)$ is decidable *if* Schanuel's conjecture in transcendental number theory holds. Recently, Isac et al. (2023) proved that the formal verification problem for neural networks with smooth exponential-based activations (such as Sigmoid and $\tanh$) is computationally equivalent to Tarski's exponential function problem, directly linking AI safety verification to one of mathematics' deepest open conjectures.

**3. Why is it unsolved?**
Proving decidability unconditionally requires resolving algebraic independence of exponentials (Schanuel's conjecture), which has resisted proof for over half a century.

**4. Why does it matter for AI?**
Formal verification of safety-critical AI controllers (autonomous vehicles, aerospace, power grids) relies on SMT solvers over real arithmetic. While ReLU networks reduce to decidable linear arithmetic, smooth architectures (transformers with Softmax/GELU, Sigmoid/tanh controllers) hit the $\mathbb{R}_{\exp}$ barrier.

**5. Potential breakthrough**
Practically fast, sound over-approximation and $\delta$-complete decision procedures (building on dReal) for bounded-domain Softmax/GELU/Sigmoid verification.

**6. Potential AI impact**
- **Intelligence:** Low — Verification rather than capability generation.
- **Compute:** Moderate — Determines whether exact verification scales or requires relaxation.
- **Energy:** Low — Not applicable.
- **Memory:** Low — Analytical.
- **Autonomy:** Very High — Enables formal safety certificates for autonomous physical systems.
- **Hardware:** Low — Software/verification.
- **Science:** High — Connects AI safety to model theory and number theory.
- **Scalability:** Moderate — Doubly exponential worst-case complexity limits scale without structural relaxations.

**7. Research directions**
- $\delta$-decidability and interval-constraint propagation for $\mathbb{R}_{\exp}$ fragments.
- Verification-friendly smooth activation surrogates with tight polynomial bounds.
- Bounded-precision floating-point reductions vs. exact real arithmetic.

**8. Key references**
- A. Macintyre and A. J. Wilkie, "On the Decidability of the Real Exponential Field," in *Kreiseliana: About and Around Georg Kreisel*, A K Peters, 1996.
- O. Isac, Y. Zohar, C. Barrett, and G. Katz, "On the Equivalence of Neural Network Verification and Tarski's Exponential Function Problem," *arXiv preprint arXiv:2307.01850*, 2023. https://arxiv.org/abs/2307.01850

**9. Confidence and limitations**
High confidence in the formal equivalence; full decidability of $\mathbb{R}_{\exp}$ is a fundamental unknown, though $\delta$-complete practical verifiers can bypass exact decidability for bounded engineering tolerances.

---

---

### MATH-045 — Distribution-Free Uncertainty Quantification Under Arbitrary Covariate, Label, and Feedback Shifts

**Discipline:** Mathematics  
**Subfield:** Mathematical Statistics / Learning Theory  
**Problem Category:** Mathematical open problem  
**Status:** PARTIALLY SOLVED  
**Research Maturity:** ESTABLISHED  
**AI Relevance:** VERY HIGH  
**Evidence Quality:** HIGH  
**Timeline Outlook:** Near-term (2027–2028)  
**Priority Score:** 3.80 / 5.00 *(Cap: 4, Comp: 3, Energy: 2, Sci: 4, Auto: 5, Tract: 4, Verif: 5)*

**1. Fundamental question**
What are the tightest finite-sample, distribution-free coverage and conditional-validity guarantees achievable by conformal prediction when data violate exchangeability due to unknown covariate shift, label shift, temporal non-stationarity, or agent-induced feedback loops?

**2. Current state of knowledge**
Standard conformal prediction guarantees marginal coverage $P(Y_{n+1} \in \mathcal{C}(X_{n+1})) \ge 1 - \alpha$ under exchangeability. Tibshirani, Barber, Candès, and Ramdas (NeurIPS 2019) extended this to known or estimable covariate shift via likelihood-ratio weighting. Barber et al. (2023, *Annals of Statistics*) established conformal prediction "beyond exchangeability" using weighted quantiles with explicit coverage-gap bounds proportional to total variation distance, and Gibbs & Candès (2021) introduced Adaptive Conformal Inference (ACI) for online shifts. However, achieving *conditional* coverage $P(Y \in \mathcal{C}(X) \mid X = x)$ or tight guarantees under unknown, adversarial, or performative feedback shifts remains mathematically impossible without structural assumptions, leaving open the optimal assumption-to-guarantee frontier.

**3. Why is it unsolved?**
Foygel Barber et al. (2021) proved that exact distribution-free *conditional* coverage is impossible with finite prediction sets; simultaneously, under arbitrary unmeasured distribution shift, no finite-sample method can bound the density ratio without prior structural knowledge.

**4. Why does it matter for AI?**
Deployed AI agents, medical diagnostic models, and LLM factuality/abstention systems operate in non-stationary environments where inputs shift and model actions alter future data distributions. Rigorous uncertainty quantification is essential to prevent silent, high-confidence failures.

**5. Potential breakthrough**
Sharp minimax bounds for group-conditional and online conformal calibration under performative distribution shifts, enabling calibrated abstention in autonomous agents.

**6. Potential AI impact**
- **Intelligence:** High — Enables calibrated abstention, active querying, and reliable self-evaluation.
- **Compute:** Moderate — Enables dynamic compute routing (escalating uncertain queries to larger models).
- **Energy:** Moderate — Saves energy by routing easy/certain queries to small models.
- **Memory:** Low — Lightweight calibration layer.
- **Autonomy:** Critical — Essential for safe, self-monitoring long-horizon agents.
- **Hardware:** Low — Software/statistical.
- **Science:** High — Provides rigorous error bars for AI scientific predictions.
- **Scalability:** High — Low-overhead post-hoc calibration scales to any foundation model.

**7. Research directions**
- Performative conformal prediction where model outputs shift future test distributions.
- Multi-group and multicalibrated conformal sets for foundation models.
- Conformal risk control for structured outputs (code, reasoning traces, molecules).

**8. Key references**
- R. J. Tibshirani, R. F. Barber, E. J. Candès, and A. Ramdas, "Conformal Prediction Under Covariate Shift," *NeurIPS*, 2019. https://arxiv.org/abs/1904.06019
- R. F. Barber, E. J. Candès, A. Ramdas, and R. J. Tibshirani, "Conformal Prediction Beyond Exchangeability," *The Annals of Statistics*, 51(2):816–845, 2023. https://arxiv.org/abs/2202.13415

**9. Confidence and limitations**
High confidence in impossibility/possibility boundaries; practical deployment in LLMs still faces challenges in defining meaningful non-conformity scores over open-ended text.

---

## 10. Physics Open Problems (`PHY-001` – `PHY-035`)

### PHY-001 — Real-Time Fault-Tolerant Decoding of High-Rate qLDPC Codes Under Circuit-Level Noise

- **Discipline:** Physics
- **Subfield:** Quantum Computing & Quantum Error Correction
- **Problem Category:** Scientific Open Problem (Algorithmic-Physical Co-Design)
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct — Enables compact, fault-tolerant quantum processors for quantum-accelerated linear algebra and quantum chemistry data generation
- **Evidence Quality:** High (peer-reviewed *Nature* 2024 architecture and circuit-level simulations)
- **Timeline Outlook:** 2027–2032
**Priority Score:** 4.12 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 4, Sci: 4.5, Auto: 3.5, Tract: 4.2, Verif: 4.2)*

#### 1. Problem Statement
While bivariate bicycle quantum low-density parity-check (qLDPC) codes reduce physical-to-logical qubit overhead by roughly an order of magnitude compared to surface codes, decoding their non-local, overlapping parity-check syndromes in real time within the microsecond coherence window of physical qubits remains an unsolved problem.

#### 2. Current State of Knowledge
Bravyi et al. (*Nature*, 2024, `10.1038/s41586-024-07107-7`) demonstrated that bivariate bicycle qLDPC codes achieve a ~0.7%–0.8% circuit-level error threshold and can encode 12 logical qubits in 288 physical qubits (versus ~3,000 for surface codes). However, standard decoding uses Belief Propagation with Ordered Statistics Decoding (BP-OSD), whose worst-case cubic complexity in check matrix size and sequential matrix inversion steps exceed the ~1 µs syndrome cycle budget of superconducting hardware.

#### 3. Why It Is Hard
Unlike 2D topological surface codes that permit parallelizable Minimum-Weight Perfect Matching (MWPM), qLDPC Tanner graphs exhibit short cycles and degenerate error patterns ("trapping sets") that stall iterative belief propagation. Accelerating OSD or neural decoders onto cryogenic or near-cryogenic ASICs/FPGAs without violating thermal dissipation budgets at 4 K or 10 mK introduces a tight physical-computational trade-off.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics / Theory:** Characterization of trapping-set error floors under correlated circuit-level noise and non-local syndrome extraction schedules.
- **Engineering Bottleneck:** High-throughput, ultra-low-power classical decoder hardware co-located near dilution refrigerators.

#### 5. Key Literature & Primary Sources
- Bravyi, S., Cross, A. W., Gambetta, J. M., Maslov, D., Rall, P., & Yoder, T. J. (2024). *High-threshold and low-overhead fault-tolerant quantum memory*. Nature, 627, 778–782. DOI: `10.1038/s41586-024-07107-7`

#### 6. Potential Breakthrough Paths
- Localizing qLDPC syndrome extraction using reconfigurable neutral-atom shuttling or 2.5D/3D superconducting couplers.
- Hardware-aware, constant-depth parallel decoders (e.g., localized BP + learned neural post-processing) that suppress trapping sets without full matrix inversion.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 8.0):** Unlocks logical qubit counts sufficient for fault-tolerant quantum simulation and quantum linear algebra subroutines.
2. **Compute Efficiency (Comp = 9.0):** Cuts physical qubit count by ~10× for equivalent logical error suppression, directly reducing hardware footprint.
3. **Energy Efficiency (Energy = 8.0):** Avoids the massive cryogenic cooling overhead of million-qubit surface-code architectures.
4. **Scientific Discovery (Sci = 9.0):** Enables exact ground-state and dynamics simulations of catalytic, battery, and pharmaceutical molecules.
5. **Autonomy & Control (Auto = 7.0):** Requires ultra-fast, autonomous real-time feedback loops for syndrome decoding and feed-forward correction.
6. **Tractability (Tract = 8.5):** High momentum across superconducting and neutral-atom hardware teams following 2024 demonstrations.
7. **Verifiability (Verif = 8.5):** Syndrome error rates and logical memory lifetimes are directly benchmarkable in hardware.
8. **Cross-Domain Leverage:** Decoding algorithms overlap directly with machine learning message-passing and graph neural networks.

---

---

### PHY-002 — Eliminating Magic State Distillation Overhead via In-Place Cultivation and Constant-Time Protocols

- **Discipline:** Physics
- **Subfield:** Quantum Computing & Quantum Error Correction
- **Problem Category:** Scientific Open Problem
- **Status:** Open
- **Research Maturity:** Emerging / Active Frontier
- **AI Relevance:** Direct — Non-Clifford $T$-gate throughput dictates clock speed and footprint of fault-tolerant quantum accelerators
- **Evidence Quality:** High (peer-reviewed *Quantum* 2019, *PRX Quantum* 2024, and recent arXiv preprints)
- **Timeline Outlook:** 2026–2031
**Priority Score:** 3.90 / 5.00 *(Cap: 3.8, Comp: 4.5, Energy: 3.8, Sci: 4, Auto: 3.2, Tract: 4, Verif: 4.2)*

#### 1. Problem Statement
Universal fault-tolerant quantum computation requires non-Clifford gates (such as $T$ gates) implemented via magic states, yet traditional multi-level magic state distillation factories consume up to 80%–90% of a processor's space-time volume; whether in-place "cultivation" or constant-time transversal protocols can universally achieve $10^{-12}$–$10^{-15}$ logical error rates without prohibitive postselection failure remains open.

#### 2. Current State of Knowledge
Litinski (*Quantum*, 2019, `10.22331/q-2019-12-02-205`) showed that variable-distance surface code patches reduce distillation factory volume by an order of magnitude. More recently, soft-information fault-tolerant postselection (FTPS, *PRX Quantum*, 2024) and "magic state cultivation" (Gidney, Shutty, & Jones, arXiv preprint, 2024) propose growing high-purity $|T\rangle$ states directly inside standard code patches without dedicated multi-level factories.

#### 3. Why It Is Hard
Cultivation relies on postselection: if an error is detected during state growth, the attempt must be aborted and restarted. As target logical error rates drop below $10^{-10}$, the acceptance probability can plummet exponentially unless physical gate fidelities and soft-information syndrome metrics are exceptionally clean.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics / Theory:** Proving fault-tolerant thresholds and space-time scaling laws for cultivation and constant-time $\mathcal{O}(1)$ transversal distillation under realistic biased and correlated circuit-level noise.
- **Engineering Bottleneck:** Implementing fast mid-circuit readout and dynamic routing to discard failed postselected patches without stalling downstream logical operations.

#### 5. Key Literature & Primary Sources
- Litinski, D. (2019). *Magic State Distillation: Not as Costly as You Think*. Quantum, 3, 205. DOI: `10.22331/q-2019-12-02-205`
- Gidney, C., Shutty, N., & Jones, C. (2024). *Magic state cultivation: growing T states as cheap as CNOT gates*. arXiv preprint `arXiv:2409.17595`

#### 6. Potential Breakthrough Paths
- Combining hardware erasure conversion (known error locations) with cultivation to boost postselection survival rates.
- Exploiting 3D color codes or qLDPC transversal non-Clifford gates to bypass 2D surface-code topological restrictions.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 7.5):** Determines whether deep quantum circuits (e.g., quantum phase estimation for materials discovery) can execute in practical wall-clock times.
2. **Compute Efficiency (Comp = 9.0):** Eliminates the dominant space-time bottleneck of universal fault-tolerant architectures.
3. **Energy Efficiency (Energy = 7.5):** Shrinks total physical qubit count and cryogenic power per logical $T$-gate.
4. **Scientific Discovery (Sci = 8.0):** Accelerates quantum chemistry and materials simulations that require millions of $T$-gates.
5. **Autonomy & Control (Auto = 6.5):** Dynamic resource scheduling of probabilistic state preparation factories.
6. **Tractability (Tract = 8.0):** Directly testable on near-term logical qubit processors with ~50–100 physical qubits.
7. **Verifiability (Verif = 8.5):** State tomography and logical error rate benchmarking provide unambiguous verification.
8. **Cross-Domain Leverage:** Soft-information decoding bridges statistical inference and fault-tolerant control.

---

---

### PHY-003 — Microscopic Origin and Mitigation of $1/f$ Magnetic Flux Noise in Superconducting Qubits

- **Discipline:** Physics
- **Subfield:** Quantum Computing & Condensed Matter Interfaces
- **Problem Category:** Scientific Open Problem (Unresolved Microscopic Physics)
- **Status:** Open
- **Research Maturity:** Long-Standing Unresolved Problem
- **AI Relevance:** Indirect — Governs pure dephasing ($T_\phi$) and two-qubit gate fidelity in tunable superconducting quantum processors
- **Evidence Quality:** High (decades of experimental measurements across labs; *Reviews of Modern Physics* and *PRL* literature)
- **Timeline Outlook:** 2027–2033
**Priority Score:** 3.39 / 5.00 *(Cap: 3.2, Comp: 3.5, Energy: 3.2, Sci: 3.8, Auto: 2.8, Tract: 3.5, Verif: 4)*

#### 1. Problem Statement
Flux-tunable superconducting qubits universally suffer from low-frequency magnetic flux noise with a $1/f^\alpha$ power spectral density and a remarkably universal amplitude ($\sqrt{S_\Phi(1\text{ Hz})} \approx 1\,\mu\Phi_0/\text{Hz}^{1/2}$), yet the exact microscopic identity, spin-spin interaction dynamics, and clustering physics of the surface spins responsible remain unresolved.

#### 2. Current State of Knowledge
Experiments demonstrate that $1/f$ flux noise originates from unpaired electron spins residing at metal-air, metal-substrate, and substrate-air interfaces (e.g., adsorbed $\text{O}_2$, native oxides, or dangling bonds). Applying weak in-plane magnetic fields alters the $1/f$ spectrum toward Lorentzian features, indicating interacting spin clusters rather than independent paramagnetic defects.

#### 3. Why It Is Hard
Surface spin densities are typically $\sim 10^{17}\text{ m}^{-2}$, residing in disordered, amorphous, few-nanometer-thick native oxide layers that are notoriously difficult to probe spectroscopically at millikelvin temperatures without perturbing the qubit circuit itself.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Explaining why disparate materials and fabrication recipes yield nearly identical $1\,\mu\Phi_0/\text{Hz}^{1/2}$ noise amplitudes, and how spin-glass or RKKY-like interactions generate broadband $1/f$ spectra.
- **Engineering Bottleneck:** Ultra-high-vacuum (UHV) surface passivation, encapsulation (e.g., TiN, Ta capping), and cleanroom fabrication to eliminate native surface oxides.

#### 5. Key Literature & Primary Sources
- Kumar, P., Sendelbach, S., Beck, M. A., Freeland, J. W., Wang, Z., Wang, H., Yu, C. C., Wu, R. Q., Pappas, D. P., & McDermott, R. (2016). *Origin and Reduction of $1/f$ Magnetic Flux Noise in Superconducting Devices*. Physical Review Applied, 6, 041001. DOI: `10.1103/PhysRevApplied.6.041001`
- Paladino, E., Galperin, Y. M., Falci, G., & Altshuler, B. L. (2014). *$1/f$ noise: Implications for solid-state quantum information*. Reviews of Modern Physics, 86, 361–418. DOI: `10.1103/RevModPhys.86.361`

#### 6. Potential Breakthrough Paths
- Surface-sensitive spin-resonance spectroscopy at mK temperatures combined with UHV in-situ surface termination.
- Flux-insensitive circuit topologies (e.g., gradiometric loops, fluxonium at sweet spots) paired with spin-passivated substrates.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 6.5):** Higher $T_2$ coherence directly improves two-qubit gate fidelities below QEC thresholds.
2. **Compute Efficiency (Comp = 7.0):** Reduces physical-to-logical qubit overhead in superconducting quantum processors.
3. **Energy Efficiency (Energy = 6.5):** Fewer physical qubits needed per logical operation reduces cryogenic load.
4. **Scientific Discovery (Sci = 7.5):** Deepens understanding of disordered 2D spin systems and amorphous surface physics.
5. **Autonomy & Control (Auto = 5.5):** Reduces frequency drift, lowering calibration frequency for large qubit arrays.
6. **Tractability (Tract = 7.0):** Amenable to materials screening and surface-science characterization.
7. **Verifiability (Verif = 8.0):** Directly measurable via Ramsey, spin-echo, and CPMG dephasing spectroscopy.
8. **Cross-Domain Leverage:** Insights into surface spin noise inform magnetic sensors, SQUIDs, and spintronic interfaces.

---

---

### PHY-004 — Dielectric Two-Level System (TLS) Decoherence and Spectral Diffusion in Amorphous Oxide Interfaces

- **Discipline:** Physics
- **Subfield:** Quantum Computing & Amorphous Solid-State Physics
- **Problem Category:** Scientific Open Problem
- **Status:** Open
- **Research Maturity:** Long-Standing Unresolved Problem
- **AI Relevance:** Indirect — Primary limit on $T_1$ energy relaxation and frequency stability in transmon quantum processors
- **Evidence Quality:** High (extensive circuit-QED spectroscopy and review literature)
- **Timeline Outlook:** 2027–2032
**Priority Score:** 3.49 / 5.00 *(Cap: 3.2, Comp: 3.8, Energy: 3.2, Sci: 3.8, Auto: 3, Tract: 3.5, Verif: 4.2)*

#### 1. Problem Statement
Atomic-scale tunneling defects known as Two-Level Systems (TLS) inside amorphous Josephson junction barriers ($\text{AlO}_x$) and native surface oxides cause resonant energy relaxation ($T_1$) and temporal frequency fluctuations (spectral diffusion) in superconducting qubits, yet a predictive microscopic theory of interacting TLSs beyond the Standard Tunneling Model remains incomplete.

#### 2. Current State of Knowledge
While the Standard Tunneling Model (STM) treats TLSs as non-interacting atoms tunneling between two potential wells, circuit-QED measurements reveal TLS-TLS dipole and strain interactions that drive spectral diffusion—causing qubit $T_1$ times to fluctuate unpredictably over minutes or hours. Transitioning from Al/Nb to Ta-based capacitor pads has pushed $T_1$ above 300–500 µs by reducing native oxide loss, but junction-barrier TLSs persist.

#### 3. Why It Is Hard
Amorphous oxides lack long-range crystalline order, making first-principles density functional theory (DFT) identification of exact atomic tunneling motifs computationally expensive and statistically underconstrained.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Microscopic identity of tunneling atoms/bonds and non-equilibrium TLS-TLS interaction dynamics causing telegraphic frequency jumps.
- **Engineering Bottleneck:** Epitaxial crystalline tunnel barriers (e.g., $\text{Al}_2\text{O}_3$ or nitride barriers) and interface participation-ratio minimization.

#### 5. Key Literature & Primary Sources
- Müller, C., Cole, J. H., & Lisenfeld, J. (2019). *Towards understanding two-level-systems in amorphous solids: insights from quantum circuits*. Reports on Progress in Physics, 82(12), 124501. DOI: `10.1088/1361-6633/ab3a7e`

#### 6. Potential Breakthrough Paths
- Machine-learned interatomic potentials to search amorphous $\text{AlO}_x$ energy landscapes for low-barrier double-well motifs.
- Replacing amorphous $\text{AlO}_x$ barriers with crystalline van der Waals or epitaxial nitride Josephson junctions.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 6.5):** Stabilizes qubit $T_1$ lifetimes, preventing "dropout" qubits in large superconducting arrays.
2. **Compute Efficiency (Comp = 7.5):** Higher baseline gate fidelity reduces required QEC code distance $d$.
3. **Energy Efficiency (Energy = 6.5):** Fewer physical qubits and less frequent recalibration.
4. **Scientific Discovery (Sci = 7.5):** Solves a 50-year-old problem in glassy/amorphous condensed matter physics.
5. **Autonomy & Control (Auto = 6.0):** Eliminates sudden TLS-induced $T_1$ drops that complicate automated qubit tune-up.
6. **Tractability (Tract = 7.0):** Active materials-science and ML-potential progress.
7. **Verifiability (Verif = 8.5):** Qubits themselves act as single-defect spectrometers for direct validation.
8. **Cross-Domain Leverage:** Reduces dielectric loss in superconducting resonators, kinetic inductance detectors, and cryogenic electronics.

---

---

### PHY-005 — Cosmic-Ray and Ambient Ionizing Radiation-Induced Correlated Quasiparticle Error Bursts

- **Discipline:** Physics
- **Subfield:** Quantum Computing & Solid-State Quasiparticle Dynamics
- **Problem Category:** Both (Unresolved Phonon/Quasiparticle Transport Physics + Engineering Mitigation)
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct — Correlated multi-qubit error bursts violate standard QEC independence assumptions and can crash logical memories
- **Evidence Quality:** High (peer-reviewed *Nature* 2021 and *Nature Physics* 2022 experimental demonstrations)
- **Timeline Outlook:** 2026–2030
**Priority Score:** 3.62 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 3.2, Sci: 3.5, Auto: 3.2, Tract: 4, Verif: 4.2)*

#### 1. Problem Statement
High-energy cosmic-ray muons and ambient gamma rays striking quantum processor substrates generate dense clouds of high-frequency phonons and non-equilibrium quasiparticles that propagate across millimeters, causing simultaneous, spatially correlated relaxation bursts across dozens of qubits every few seconds.

#### 2. Current State of Knowledge
Wilen et al. (*Nature*, 2021, `10.1038/s41586-021-03557-5`) observed correlated charge jumps and relaxation errors across >600 µm, and McEwen et al. (*Nature Physics*, 2022, `10.1038/s41567-021-01432-8`) resolved catastrophic error bursts across Google's Sycamore array occurring roughly once every 10 seconds. Phonon-trapping normal-metal pads and superconducting gap engineering have reduced burst durations, but complete suppression without deep-underground operation remains unachieved.

#### 3. Why It Is Hard
A single MeV-scale muon deposits orders of magnitude more energy than the superconducting gap ($\Delta \approx 200\,\mu\text{eV}$), exciting athermal pair-breaking phonons with long mean free paths in ultra-pure silicon or sapphire substrates.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Non-equilibrium athermal phonon-quasiparticle cascade dynamics and quasiparticle trapping/recombination rates at complex superconducting-dielectric interfaces.
- **Engineering Bottleneck:** Deep-underground cryogenic facilities, lead shielding, and wafer-scale backside normal-metal phonon sinks.

#### 5. Key Literature & Primary Sources
- Wilen, C. D., et al. (2021). *Correlated charge noise and relaxation errors in superconducting qubits*. Nature, 594, 369–373. DOI: `10.1038/s41586-021-03557-5`
- McEwen, M., et al. (2022). *Resolving catastrophic error bursts from cosmic rays in large arrays of superconducting qubits*. Nature Physics, 18, 107–111. DOI: `10.1038/s41567-021-01432-8`

#### 6. Potential Breakthrough Paths
- Monolithic phonon-bandgap metamaterials or backside normal-metal/low-gap superconducting "phonon traps" that down-convert pair-breaking phonons below $2\Delta$ before they reach Josephson junctions.
- Distributed multi-chiplet architectures where physical substrate breaks prevent inter-module phonon propagation.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 7.0):** Prevents catastrophic logical qubit resets during long quantum algorithms.
2. **Compute Efficiency (Comp = 8.0):** Eliminates need for extreme code distances or redundant fault-tolerant checkpoints.
3. **Energy Efficiency (Energy = 6.5):** Avoids costly deep-underground infrastructure or massive shielding overhead.
4. **Scientific Discovery (Sci = 7.0):** Advances non-equilibrium condensed matter physics of pair-breaking cascades.
5. **Autonomy & Control (Auto = 6.5):** Enables real-time burst detection and dynamic erasure flagging in QEC decoders.
6. **Tractability (Tract = 8.0):** Phonon-trapping structures are already showing strong experimental suppression.
7. **Verifiability (Verif = 8.5):** Multi-qubit parity-check telemetry directly measures burst frequency and spatial extent.
8. **Cross-Domain Leverage:** Directly benefits superconducting astronomical detectors (MKIDs, TES) and dark-matter sensors.

---

---

### PHY-006 — Microscopic Mechanism of Anomalous Electric-Field Heating Near Trapped-Ion Electrode Surfaces

- **Discipline:** Physics
- **Subfield:** Quantum Computing & Surface Physics
- **Problem Category:** Scientific Open Problem
- **Status:** Open
- **Research Maturity:** Long-Standing Unresolved Problem
- **AI Relevance:** Indirect — Limits miniaturization, shuttling speed, and two-qubit entangling gate fidelity in scalable trapped-ion processors
- **Evidence Quality:** High (comprehensive *Reviews of Modern Physics* 2015 synthesis and ongoing surface-science experiments)
- **Timeline Outlook:** 2027–2033
**Priority Score:** 3.31 / 5.00 *(Cap: 3.2, Comp: 3.5, Energy: 3, Sci: 3.5, Auto: 2.8, Tract: 3.5, Verif: 4)*

#### 1. Problem Statement
Trapped ions confined tens of micrometers above microfabricated trap electrodes experience motional heating rates orders of magnitude higher than predicted by Johnson-Nyquist thermal noise, with an unexplained scaling ($\propto d^{-4}$) and sensitivity to surface adsorbates and crystal grain boundaries.

#### 2. Current State of Knowledge
Brownnutt et al. (*Reviews of Modern Physics*, 2015, `10.1103/RevModPhys.87.1419`) synthesized decades of anomalous heating data, establishing that fluctuating surface patch potentials—likely driven by mobile hydrocarbon adsorbates or subsurface TLSs—dominate over resistive thermal noise. *In situ* ion-beam milling and cryogenic cooling reduce heating by 1–2 orders of magnitude, but the exact microscopic fluctuator remains unidentified.

#### 3. Why It Is Hard
The noise originates from sub-nanometer surface layers under ultra-high vacuum at MHz frequencies, where multiple mechanisms (adatom diffusion, dipole-dipole fluctuations, oxide TLSs) coexist and exhibit overlapping temperature and frequency dependencies.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Determining the dominant microscopic fluctuator (adsorbate diffusion vs. localized oxide TLSs) and its exact spatial correlation length.
- **Engineering Bottleneck:** Maintaining atomically clean, passivated electrode surfaces during chip packaging and UHV bakeout.

#### 5. Key Literature & Primary Sources
- Brownnutt, M., Kumph, M., Rabl, P., & Blatt, R. (2015). *Ion-trap measurements of electric-field noise near surfaces*. Reviews of Modern Physics, 87(4), 1419–1482. DOI: `10.1103/RevModPhys.87.1419`

#### 6. Potential Breakthrough Paths
- Monolithic graphene or noble-metal-encapsulated electrodes tested with correlated *in situ* scanning probe and ion-heating thermometry.
- Sympathetic cooling and dynamical decoupling sequences co-designed with surface treatments.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 6.5):** Enables tighter ion-electrode spacing ($d < 30\,\mu\text{m}$), faster motional gates, and higher-density QCCD ion traps.
2. **Compute Efficiency (Comp = 7.0):** Higher two-qubit Mølmer-Sørensen gate fidelities reduce QEC overhead.
3. **Energy Efficiency (Energy = 6.0):** Lower RF trap voltages and reduced laser cooling duty cycles.
4. **Scientific Discovery (Sci = 7.0):** Uses single trapped ions as ultra-sensitive electrometers of nanoscale surface dynamics.
5. **Autonomy & Control (Auto = 5.5):** Reduces motional decoherence during autonomous ion shuttling.
6. **Tractability (Tract = 7.0):** Active experimental programs at NIST, Innsbruck, and commercial trapped-ion labs.
7. **Verifiability (Verif = 8.0):** Sideband thermometry measures motional quanta ($\dot{\bar{n}}$) with sub-quantum precision.
8. **Cross-Domain Leverage:** Informs Casimir force precision measurements and nanomechanical sensors.

---

---

### PHY-007 — Erasure Conversion Efficiency and Mid-Circuit Loss Limits in Neutral-Atom Rydberg Arrays

- **Discipline:** Physics
- **Subfield:** Quantum Computing & Atomic, Molecular, and Optical (AMO) Physics
- **Problem Category:** Both (Atomic Decay Physics + Optical Tweezer Engineering)
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct — Erasure conversion raises QEC thresholds from ~1% to >4%, potentially enabling rapid scaling to thousands of logical qubits
- **Evidence Quality:** High (peer-reviewed *Nature Communications* 2022 and *Nature* 2024 demonstrations)
- **Timeline Outlook:** 2026–2030
**Priority Score:** 3.95 / 5.00 *(Cap: 4, Comp: 4.2, Energy: 3.8, Sci: 4, Auto: 3.5, Tract: 4, Verif: 4.2)*

#### 1. Problem Statement
Encoding qubits in metastable nuclear-spin states of alkaline-earth atoms ($^{171}\text{Yb}$) converts dominant Rydberg gate decay errors into detectable erasures, yet achieving >99% erasure-conversion fraction alongside fast, non-destructive mid-circuit readout and atom-loss replenishment remains an open physical and architectural challenge.

#### 2. Current State of Knowledge
Wu et al. (*Nature Communications*, 2022, `10.1038/s41467-022-32094-6`) showed theoretically that converting Rydberg decay to erasures lifts the surface-code threshold from ~0.94% to ~4.15%. Bluvstein et al. (*Nature*, 2024, `10.1038/s41586-023-06927-3`) demonstrated reconfigurable logical processors with up to 48 logical qubits using neutral-atom shuttling, while experimental erasure conversion in $^{171}\text{Yb}$ (Ma et al., *Nature*, 2023) confirmed significant threshold gains.

#### 3. Why It Is Hard
Fluorescence imaging to detect erasure states takes hundreds of microseconds to milliseconds, risking motional heating or off-resonant scattering on neighboring computational qubits unless atoms are physically shuttled to separate readout zones or shielded via optical shelving.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Suppressing blackbody-radiation-induced Rydberg transitions that leak into undetected states rather than the erasure-monitored manifold.
- **Engineering Bottleneck:** High-speed, low-heating optical tweezers, spatial light modulators, and continuous atom-reservoir reloading.

#### 5. Key Literature & Primary Sources
- Wu, Y., Kolkowitz, S., Puri, S., & Thompson, J. D. (2022). *Erasure conversion for fault-tolerant quantum computing in alkaline earth Rydberg atom arrays*. Nature Communications, 13, 4657. DOI: `10.1038/s41467-022-32094-6`
- Bluvstein, D., et al. (2024). *Logical quantum processor based on reconfigurable atom arrays*. Nature, 626, 58–65. DOI: `10.1038/s41586-023-06927-3`

#### 6. Potential Breakthrough Paths
- Cryogenic Rydberg environments (4 K–77 K) to suppress blackbody-radiation-driven leakage.
- Cavity-enhanced fast readout (<10 µs) integrated with parallelized optical tweezer shuttling.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 8.0):** Accelerates arrival of fault-tolerant quantum processors with hundreds of logical qubits.
2. **Compute Efficiency (Comp = 8.5):** Higher QEC thresholds (~4%) dramatically lower physical-to-logical overhead.
3. **Energy Efficiency (Energy = 7.5):** Room-temperature/moderate-cooling atomic arrays avoid massive mK dilution refrigerators.
4. **Scientific Discovery (Sci = 8.0):** Enables programmable quantum simulation of lattice gauge theories and chemistry.
5. **Autonomy & Control (Auto = 7.0):** Autonomous tweezer rearrangement and real-time erasure-aware decoding.
6. **Tractability (Tract = 8.0):** Rapid experimental progress across $^{171}\text{Yb}$ and $^{87}\text{Rb}$ platforms.
7. **Verifiability (Verif = 8.5):** Direct fluorescence imaging verifies erasure locations and logical fidelity.
8. **Cross-Domain Leverage:** Advances optical metrology, atomic clocks, and neutral-atom quantum sensors.

---

---

### PHY-008 — Noise-Induced Barren Plateaus and Dequantization Boundaries in Quantum Machine Learning

- **Discipline:** Physics
- **Subfield:** Quantum Information & Quantum Machine Learning
- **Problem Category:** Scientific Open Problem
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct — Determines whether near-term or fault-tolerant QML can ever achieve provable exponential or polynomial speedups on classical data
- **Evidence Quality:** High (peer-reviewed *Nature Communications* 2021, *Nature Physics* 2021, and STOC 2019)
- **Timeline Outlook:** 2026–2030
**Priority Score:** 3.85 / 5.00 *(Cap: 4, Comp: 4.2, Energy: 3.2, Sci: 4, Auto: 3.5, Tract: 4, Verif: 4)*

#### 1. Problem Statement
Variational quantum machine learning models suffer from exponentially vanishing gradients (barren plateaus) due to circuit expressibility and local hardware noise, while quantum linear-algebra routines on low-rank classical data can be classically "dequantized"; identifying which physically realizable quantum data or problem structures escape both traps remains unresolved.

#### 2. Current State of Knowledge
Tang (*STOC*, 2019, `10.1145/3313276.3316310`) dequantized quantum recommendation systems via classical sampling-and-query access. Meanwhile, Wang et al. (*Nature Communications*, 2021, `10.1038/s41467-021-27045-6`) proved that local Pauli noise induces barren plateaus in linear-depth circuits, and Stilck França & García-Patrón (*Nature Physics*, 2021, `10.1038/s41567-021-01356-3`) bounded noisy circuit depth via entropic convergence. Recent Lie-algebraic analyses suggest that only architectures avoiding exponential dynamical Lie algebras (often rendering them classically simulable) escape barren plateaus.

#### 3. Why It Is Hard
There is a fundamental tension between **trainability** (requiring constrained, shallow, or structured Hilbert-space exploration) and **non-classicality** (requiring entanglement and complexity beyond classical tensor-network or Clifford/matchgate simulation).

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics / Theory:** Establishing whether any non-trivial, classically intractable problem class admits trainable variational circuits or genuine quantum-data learning advantage.
- **Engineering Bottleneck:** Building fault-tolerant QRAM or direct quantum-sensor-to-quantum-processor interfaces to bypass classical data-loading overhead.

#### 5. Key Literature & Primary Sources
- Wang, S., Fontana, E., Cerezo, M., Sharma, K., Sone, A., Cincio, L., & Coles, P. J. (2021). *Noise-induced barren plateaus in variational quantum algorithms*. Nature Communications, 12, 6961. DOI: `10.1038/s41467-021-27045-6`
- Stilck França, D., & García-Patrón, R. (2021). *Limitations of optimization algorithms on noisy quantum devices*. Nature Physics, 17, 1221–1227. DOI: `10.1038/s41567-021-01356-3`
- Tang, E. (2019). *A quantum-inspired classical algorithm for recommendation systems*. Proceedings of the 51st Annual ACM SIGACT Symposium on Theory of Computing (STOC), 217–228. DOI: `10.1145/3313276.3316310`

#### 6. Potential Breakthrough Paths
- Focusing QML on inherently quantum-mechanical data (learning quantum states/channels directly from quantum sensors via shadow tomography) rather than classical tabular datasets.
- Symmetry-equivariant quantum architectures operating in polynomially sized subspaces that still resist classical approximation.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 8.0):** Clarifies where quantum hardware can genuinely augment AI (e.g., quantum-data physics/chemistry) versus where classical AI suffices.
2. **Compute Efficiency (Comp = 8.5):** Redirects R&D away from dequantizable or untrainable NISQ heuristics toward provable speedups.
3. **Energy Efficiency (Energy = 6.5):** Avoids wasted compute on exponentially flat optimization landscapes.
4. **Scientific Discovery (Sci = 8.0):** Unlocks quantum-enhanced learning of quantum many-body phases and molecular spectra.
5. **Autonomy & Control (Auto = 7.0):** Guides automated architecture search for trainable quantum circuits.
6. **Tractability (Tract = 8.0):** Mathematically rigorous Lie-algebraic and complexity-theoretic tools are actively maturing.
7. **Verifiability (Verif = 8.0):** Gradient variance scaling and classical simulability benchmarks are rigorously testable.
8. **Cross-Domain Leverage:** Quantum-inspired classical algorithms (dequantization) directly accelerate randomized classical linear algebra in AI.

---

---

### PHY-009 — Circumventing the Fermionic Sign Problem in Strongly Correlated Quantum Monte Carlo

- **Discipline:** Physics
- **Subfield:** Quantum Simulation & Computational Condensed Matter
- **Problem Category:** Scientific Open Problem
- **Status:** Open
- **Research Maturity:** Long-Standing Unresolved Problem
- **AI Relevance:** Direct — Blocks exact classical generation of ground-truth datasets for strongly correlated materials, catalysts, and quantum chemistry
- **Evidence Quality:** High (peer-reviewed *Physical Review Letters* 2005 NP-hardness proof)
- **Timeline Outlook:** 2028–2035
**Priority Score:** 3.84 / 5.00 *(Cap: 4, Comp: 4.2, Energy: 3.5, Sci: 4.5, Auto: 3, Tract: 3.2, Verif: 4.2)*

#### 1. Problem Statement
Quantum Monte Carlo (QMC) simulations of fermionic and frustrated spin systems suffer from negative or complex configuration weights—the fermionic sign problem—causing the signal-to-noise ratio to decay exponentially with particle number and inverse temperature; while a generic polynomial-time solution is NP-hard, discovering basis transformations, Majorana representations, or neural-network ansatzes that cure specific physically relevant classes remains open.

#### 2. Current State of Knowledge
Troyer & Wiese (*Physical Review Letters*, 2005, `10.1103/PhysRevLett.94.170201`) proved that finding a universal, system-independent polynomial-time solution to the sign problem is NP-hard. However, system-specific breakthroughs—such as Majorana-fermion QMC, split-orthogonal group symmetries, and neural-network quantum states (e.g., FermiNet, PauliNet) combined with variational Monte Carlo (VMC)—have alleviated sign-problem biases for select models and small molecules.

#### 3. Why It Is Hard
The sign problem is basis-dependent: changing the computational basis can eliminate negative weights for one Hamiltonian while worsening them for another. Optimizing local unitary basis rotations across an exponential Hilbert space without losing locality or introducing variance blow-up is mathematically formidable.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics / Theory:** Identifying hidden symmetries (e.g., Meron-cluster, Kramers-time-reversal) or exact sign-problem-free dualities for doped Hubbard and frustrated 2D models.
- **Engineering Bottleneck:** Scaling GPU/TPU clusters for high-variance VMC and auxiliary-field QMC sampling.

#### 5. Key Literature & Primary Sources
- Troyer, M., & Wiese, U.-J. (2005). *Computational Complexity and Fundamental Limitations to Fermionic Quantum Monte Carlo Simulations*. Physical Review Letters, 94(17), 170201. DOI: `10.1103/PhysRevLett.94.170201`

#### 6. Potential Breakthrough Paths
- AI-guided discovery of optimal local unitary basis transformations that minimize average sign severity.
- Hybrid neural-network VMC + fault-tolerant quantum simulation benchmarks.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 8.0):** Unlocks exact simulation of high-temperature superconductors, transition-metal catalysts, and correlated oxides.
2. **Compute Efficiency (Comp = 8.5):** Replaces exponential sampling overhead with polynomial-time sign-mitigated estimators.
3. **Energy Efficiency (Energy = 7.0):** Cuts massive supercomputing power spent on exponentially converging QMC runs.
4. **Scientific Discovery (Sci = 9.0):** Enables *ab initio* materials design for clean energy, batteries, and catalysis.
5. **Autonomy & Control (Auto = 6.0):** Automated symmetry and basis-rotation discovery via RL/differentiable programming.
6. **Tractability (Tract = 6.5):** Generic case is NP-hard, but physically relevant subclasses (e.g., doped cuprates) remain open to targeted breakthroughs.
7. **Verifiability (Verif = 8.5):** Variational energy upper bounds and exact small-cluster benchmarks provide strict validation.
8. **Cross-Domain Leverage:** Directly enriches physics-informed neural networks and generative molecular modeling.

---

---

### PHY-010 — Polynomial-Time Approximate Contraction of Two-Dimensional Projected Entangled Pair States (PEPS)

- **Discipline:** Physics
- **Subfield:** Quantum Simulation & Tensor Network Theory
- **Problem Category:** Scientific Open Problem
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct — Tensor networks are used both to simulate quantum computers/matter and to compress massive AI weight matrices
- **Evidence Quality:** High (peer-reviewed *Physical Review Letters* 2007 `#P`-completeness proof and ongoing algorithmic work)
- **Timeline Outlook:** 2027–2032
**Priority Score:** 3.74 / 5.00 *(Cap: 3.8, Comp: 4.2, Energy: 3.5, Sci: 4, Auto: 3, Tract: 3.8, Verif: 4)*

#### 1. Problem Statement
While 2D Projected Entangled Pair States (PEPS) naturally satisfy the entanglement area law of gapped local Hamiltonians, exact classical contraction of arbitrary 2D PEPS is `#P`-complete; proving rigorous accuracy guarantees and polynomial-time stability for approximate contraction algorithms (CTMRG, boundary MPS, belief propagation) on physical ground states remains open.

#### 2. Current State of Knowledge
Schuch et al. (*Physical Review Letters*, 2007, `10.1103/PhysRevLett.98.140506`) proved that exact PEPS contraction is `#P`-complete by mapping PEPS to postselected quantum circuits. In practice, heuristic methods like Corner Transfer Matrix Renormalization Group (CTMRG) and boundary-MPS contraction achieve high accuracy on physical 2D spin liquids and Hubbard models, but suffer from ill-conditioned environment tensors and bond-dimension scaling $\mathcal{O}(\chi^{10}\text{–}\chi^{12})$ at criticality.

#### 3. Why It Is Hard
Unlike 1D Matrix Product States (MPS), 2D PEPS contain closed loops of virtual entanglement, preventing canonical gauge fixing and causing approximate truncation errors to amplify uncontrollably near gapless or topologically ordered phases.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics / Theory:** Establishing rigorous average-case complexity bounds for gapped/critical physical PEPS vs. worst-case `#P`-complete instances, and stabilizing loop-free gauge choices.
- **Engineering Bottleneck:** Distributed GPU tensor-contraction kernels for high bond-dimension ($\chi \ge 10$) 2D environments.

#### 5. Key Literature & Primary Sources
- Schuch, N., Wolf, M. M., Verstraete, F., & Cirac, J. I. (2007). *Computational Complexity of PEPS*. Physical Review Letters, 98(14), 140506. DOI: `10.1103/PhysRevLett.98.140506`

#### 6. Potential Breakthrough Paths
- Belief-propagation-guided gauging combined with isometric tensor networks (isoTNS) to enforce 2D canonical forms.
- Differentiable automatic-differentiation PEPS optimization with variational Monte Carlo sampling to bypass exact environment contraction.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 7.5):** Enables classical simulation of 2D quantum matter and tighter classical baselines against quantum advantage claims.
2. **Compute Efficiency (Comp = 8.5):** Tensor-network contraction heuristics directly inform tensorized compression of large neural networks.
3. **Energy Efficiency (Energy = 7.0):** Reduces supercomputing energy for 2D quantum many-body and quantum-circuit verification.
4. **Scientific Discovery (Sci = 8.0):** Resolves competing ground states in frustrated magnets, spin liquids, and 2D superconductors.
5. **Autonomy & Control (Auto = 6.0):** Automated contraction-path and truncation-schedule optimization.
6. **Tractability (Tract = 7.5):** Rapid recent progress via VMC+PEPS and isometric PEPS.
7. **Verifiability (Verif = 8.0):** Variational energy comparisons and exact diagonalization on small patches verify accuracy.
8. **Cross-Domain Leverage:** Directly transfers to probabilistic graphical models and tensor-train/PEPS neural compression.

---

---

### PHY-011 — Unified Pairing Mechanism in Cuprate and Pressurized Bilayer Nickelate High-$T_c$ Superconductors

- **Discipline:** Physics
- **Subfield:** Condensed Matter & Strongly Correlated Electrons
- **Problem Category:** Scientific Open Problem
- **Status:** Open
- **Research Maturity:** Long-Standing Unresolved Problem (revitalized in 2023)
- **AI Relevance:** Indirect — Room-temperature or liquid-nitrogen-cooled superconductors would revolutionize lossless power delivery, interconnects, and cryogenic computing
- **Evidence Quality:** High (peer-reviewed *Nature* 2015 review and *Nature* 2023 nickelate discovery)
- **Timeline Outlook:** 2028–2035
**Priority Score:** 3.62 / 5.00 *(Cap: 3.8, Comp: 3.2, Energy: 4.5, Sci: 4.5, Auto: 2.2, Tract: 3, Verif: 4)*

#### 1. Problem Statement
Nearly forty years after the discovery of cuprate high-temperature superconductors, no consensus microscopic theory predicts $T_c$ from first principles or unifies the $d$-wave pairing in single-band cuprates with the ~80 K superconductivity recently observed in pressurized bilayer nickelate $\text{La}_3\text{Ni}_2\text{O}_7$.

#### 2. Current State of Knowledge
Keimer et al. (*Nature*, 2015, `10.1038/nature14165`) synthesized the cuprate phase diagram—highlighting intertwined pseudogap, charge-density-wave, strange-metal, and antiferromagnetic spin-fluctuation orders. In 2023, Sun et al. (*Nature*, 2023, `10.1038/s41586-023-06408-7`) discovered superconductivity near 80 K in $\text{La}_3\text{Ni}_2\text{O}_7$ above 14 GPa, implicating active $d_{z^2}$ interlayer orbitals alongside $d_{x^2-y^2}$ orbitals.

#### 3. Why It Is Hard
Both systems sit in the strong-coupling Mott/charge-transfer regime where perturbation theory fails, multiple orders compete at comparable energy scales (~meV), and the fermionic sign problem blocks exact large-scale QMC calculations.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Determining whether short-range antiferromagnetic superexchange ($J$), Hund's coupling, or intertwined nematic/charge fluctuations are sufficient to drive high-$T_c$ pairing.
- **Engineering Bottleneck:** Stabilizing high-$T_c$ nickelate phases at ambient pressure via epitaxial strain or chemical substitution, and fabricating low-cost superconducting wires.

#### 5. Key Literature & Primary Sources
- Keimer, B., Kivelson, S. A., Norman, M. R., Uchida, S., & Zaanen, J. (2015). *From quantum matter to high-temperature superconductivity in copper oxides*. Nature, 518, 179–186. DOI: `10.1038/nature14165`
- Sun, H., et al. (2023). *Signatures of superconductivity near 80 K in a nickelate under high pressure*. Nature, 621, 493–498. DOI: `10.1038/s41586-023-06408-7`

#### 6. Potential Breakthrough Paths
- Fault-tolerant quantum simulation of multi-band Hubbard models to resolve competing pairing channels.
- AI-accelerated crystal-structure and chemical-pressure screening to stabilize bilayer nickelates at ambient pressure.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 7.5):** Enables ultra-fast, lossless superconducting digital/quantum interconnects at higher operating temperatures.
2. **Compute Efficiency (Comp = 6.5):** Reduces cryogenic cooling overhead for superconducting SFQ/RSFQ and quantum processors.
3. **Energy Efficiency (Energy = 9.0):** Transformative reduction in data-center power distribution losses and magnet energy use.
4. **Scientific Discovery (Sci = 9.0):** Resolves one of the greatest unsolved problems in modern condensed matter physics.
5. **Autonomy & Control (Auto = 4.5):** Minimal direct impact on autonomous software agents.
6. **Tractability (Tract = 6.0):** Nickelates provide a fresh experimental testbed, though ambient-pressure stabilization is challenging.
7. **Verifiability (Verif = 8.0):** Zero resistance and Meissner effect provide unambiguous experimental signatures.
8. **Cross-Domain Leverage:** Impacts fusion magnets, grid transmission, MRI, and particle accelerators.

---

---

### PHY-012 — Stability of Many-Body Localization (MBL) in Two Dimensions and the Thermodynamic Limit

- **Discipline:** Physics
- **Subfield:** Non-Equilibrium Quantum Many-Body Dynamics
- **Problem Category:** Scientific Open Problem
- **Status:** Open
- **Research Maturity:** Active Frontier (Debated)
- **AI Relevance:** Indirect — Governs whether disordered quantum memories can passively preserve quantum information without active cooling or QEC
- **Evidence Quality:** High (peer-reviewed *Reviews of Modern Physics* 2019 and recent thermalization-avalanche debates)
- **Timeline Outlook:** 2027–2033
**Priority Score:** 2.92 / 5.00 *(Cap: 2.8, Comp: 2.8, Energy: 2.5, Sci: 4, Auto: 2.2, Tract: 3, Verif: 3.5)*

#### 1. Problem Statement
While strongly disordered 1D interacting quantum systems exhibit Many-Body Localization (MBL) over finite system sizes and timescales, whether true MBL survives in the infinite-time, infinite-size thermodynamic limit—or in two dimensions against rare thermalizing "ergodic bubbles" (quantum avalanches)—remains unresolved.

#### 2. Current State of Knowledge
Abanin et al. (*Reviews of Modern Physics*, 2019, `10.1103/RevModPhys.91.021001`) reviewed the emergent local integrals of motion ($l$-bits) picture of MBL and experimental signatures in ultracold atoms. Subsequent theoretical and numerical studies argued that rare thermalizing regions act as baths that trigger "quantum avalanches," destabilizing MBL in $d \ge 2$ and pushing the 1D critical disorder threshold far higher than previously estimated.

#### 3. Why It Is Hard
Exact diagonalization is limited to ~20–24 spins in 1D, while quantum simulators suffer from finite coherence times and residual coupling to the environment, making it impossible to distinguish true asymptotic localization from astronomically slow prethermalization.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Asymptotic stability of $l$-bits against rare-region thermalization avalanches in 1D and 2D.
- **Engineering Bottleneck:** Extending coherence times and isolation in 2D optical-lattice and superconducting-qubit simulators beyond $10^3$ tunneling times.

#### 5. Key Literature & Primary Sources
- Abanin, D. A., Altman, E., Bloch, I., & Serbyn, M. (2019). *Colloquium: Many-body localization, thermalization, and entanglement*. Reviews of Modern Physics, 91(2), 021001. DOI: `10.1103/RevModPhys.91.021001`

#### 6. Potential Breakthrough Paths
- Programmable 2D quantum simulators (Rydberg arrays, superconducting grids) probing avalanche propagation from engineered thermalizing seeds.
- Rigorous renormalization-group proofs of avalanche thresholds in quasiperiodic vs. random potentials.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 5.5):** Determines limits of passive, disorder-protected quantum memories.
2. **Compute Efficiency (Comp = 5.5):** Benchmarks classical tensor-network limits for non-equilibrium entanglement growth.
3. **Energy Efficiency (Energy = 5.0):** Explores zero-active-power memory retention mechanisms.
4. **Scientific Discovery (Sci = 8.0):** Fundamental to quantum statistical mechanics and the foundations of thermalization.
5. **Autonomy & Control (Auto = 4.5):** Limited direct impact on control software.
6. **Tractability (Tract = 6.0):** Finite-size effects make asymptotic proofs difficult.
7. **Verifiability (Verif = 7.0):** Experimental avalanche-seed protocols are testable on current ~100-qubit simulators.
8. **Cross-Domain Leverage:** Connects to glassy dynamics, spin glasses, and optimization landscapes.

---

---

### PHY-013 — Controlling Quantum Many-Body Scars and Non-Ergodic Dynamics in Clean Spin-Lattice Simulators

- **Discipline:** Physics
- **Subfield:** Non-Equilibrium Quantum Many-Body Dynamics
- **Problem Category:** Scientific Open Problem
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Indirect — Offers disorder-free, protected quantum state revivals and benchmarks for quantum simulators
- **Evidence Quality:** High (peer-reviewed *Nature Physics* 2021 review and *Nature* 2017 Rydberg experiments)
- **Timeline Outlook:** 2027–2032
**Priority Score:** 3.10 / 5.00 *(Cap: 3, Comp: 3, Energy: 2.8, Sci: 4, Auto: 2.2, Tract: 3.2, Verif: 3.8)*

#### 1. Problem Statement
In clean, non-integrable quantum many-body systems that otherwise obey the Eigenstate Thermalization Hypothesis (ETH), a measure-zero subset of low-entanglement "quantum many-body scar" (QMBS) eigenstates can prevent thermalization from specific initial states; a general algebraic classification of all scarred Hamiltonians and how to stabilize scar revivals against generic perturbations remains open.

#### 2. Current State of Knowledge
Serbyn, Abanin, & Papić (*Nature Physics*, 2021, `10.1038/s41567-021-01230-2`) synthesized the theory of weak ergodicity breaking following observations of persistent Néel-state revivals in 51-atom Rydberg chains. While spectrum-generating algebras explain exact scar towers in models like the AKLT and spin-1 XY chains, the Rydberg PXP scar tower is only approximate and eventually thermalizes.

#### 3. Why It Is Hard
Scar eigenstates are embedded at finite energy density inside an exponentially dense thermal spectrum, so generic local perturbations hybridize them with surrounding thermal eigenstates unless protected by hidden dynamical symmetries or kinetically constrained Hilbert-space fragmentation.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Complete mathematical classification of approximate vs. exact scar mechanisms and their stability in 2D/3D lattices.
- **Engineering Bottleneck:** Suppressing laser-intensity and detuning inhomogeneities in Rydberg and superconducting analog simulators.

#### 5. Key Literature & Primary Sources
- Serbyn, M., Abanin, D. A., & Papić, Z. (2021). *Quantum many-body scars and weak breaking of ergodicity*. Nature Physics, 17, 675–685. DOI: `10.1038/s41567-021-01230-2`

#### 6. Potential Breakthrough Paths
- Floquet (periodic driving) stabilization of scar trajectories in programmable Rydberg arrays.
- AI/symbolic-regression searches over local Hamiltonians for exact spectrum-generating scar algebras.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 6.0):** Enables long-lived coherent state storage in analog quantum simulators without disorder.
2. **Compute Efficiency (Comp = 6.0):** Provides rigorous non-ergodic dynamical benchmarks for neural-network quantum states.
3. **Energy Efficiency (Energy = 5.5):** Passive dynamical protection without continuous error-correction overhead.
4. **Scientific Discovery (Sci = 8.0):** Bridges quantum chaos, semiclassical periodic orbits, and statistical mechanics.
5. **Autonomy & Control (Auto = 4.5):** Limited direct impact on autonomous systems.
6. **Tractability (Tract = 6.5):** Directly testable on existing neutral-atom and superconducting processors.
7. **Verifiability (Verif = 7.5):** Local magnetization revivals and entanglement entropy growth are directly measurable.
8. **Cross-Domain Leverage:** Informs quantum sensing protocols using entangled, non-thermalizing probe states.

---

---

### PHY-014 — *Ab Initio* Prediction of Ambient-Pressure High-$T_c$ Superconductivity in Hydrides and Flat-Band Systems

- **Discipline:** Physics
- **Subfield:** Condensed Matter & Electron-Phonon / Flat-Band Physics
- **Problem Category:** Scientific Open Problem
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct — AI-driven materials discovery needs reliable physical theories of anharmonic electron-phonon and flat-band pairing to avoid false positives
- **Evidence Quality:** High (peer-reviewed *Nature*/*PRL* hydride and twisted-bilayer graphene literature)
- **Timeline Outlook:** 2028–2035
**Priority Score:** 3.70 / 5.00 *(Cap: 3.8, Comp: 3.5, Energy: 4.5, Sci: 4.5, Auto: 2.5, Tract: 3, Verif: 4)*

#### 1. Problem Statement
While compressed superhydrides ($\text{LaH}_{10}$, $\text{H}_3\text{S}$) achieve $T_c > 200\text{ K}$ at megabar pressures, predicting whether metastable light-element hydrides or flat-band moiré/kagome systems can sustain high-$T_c$ superconductivity at ambient pressure exceeds the accuracy of standard Migdal-Eliashberg and DFT approximations.

#### 2. Current State of Knowledge
Standard harmonic DFT + Migdal-Eliashberg theory often mispredicts $T_c$ and crystal stability in light-element hydrides because quantum zero-point motion and strong anharmonicity of hydrogen nuclei drastically renormalize phonon spectra. Meanwhile, twisted bilayer graphene and flat-band systems exhibit superconductivity where geometric quantum-metric effects (rather than conventional Fermi velocity) govern superfluid stiffness.

#### 3. Why It Is Hard
Accurately computing $T_c$ requires simultaneously treating quantum nuclear anharmonicity (via stochastic self-consistent harmonic approximation, SSCHA), non-adiabatic vertex corrections beyond Migdal's theorem, and strongly screened Coulomb pseudopotentials ($\mu^*$) from first principles.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Non-adiabatic, anharmonic, and quantum-geometric pairing physics beyond standard Migdal-Eliashberg theory.
- **Engineering Bottleneck:** High-pressure diamond-anvil synthesis and chemical pre-compression stabilization at ambient pressure.

#### 5. Key Literature & Primary Sources
- Drozdov, A. P., Kong, P. P., Minkov, V. S., Besedin, S. P., Kuzovnikov, M. A., Mozaffari, S., Balicas, L., Balakirev, F. F., Graf, D. E., Prakapenka, V. B., Greenberg, E., Knyazev, D. A., Tkacz, M., & Eremets, M. I. (2019). *Superconductivity at 250 K in lanthanum hydride under high pressures*. Nature, 569, 528–531. DOI: `10.1038/s41586-019-1201-8`
- Errea, I., et al. (2020). *Quantum crystal structure in the 250-kelvin superconducting lanthanum hydride*. Nature, 578, 66–69. DOI: `10.1038/s41586-020-1955-z`

#### 6. Potential Breakthrough Paths
- Machine-learned quantum interatomic potentials trained on path-integral molecular dynamics to screen ternary/quaternary hydrides at 1 atm.
- Engineering flat-band quantum-metric superconductors in van der Waals heterostructures.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 7.5):** Enables room-temperature superconducting electronics and lossless interconnects.
2. **Compute Efficiency (Comp = 7.0):** Superconducting SFQ logic operates at ~100 GHz with attojoule switching if cooling overhead is removed.
3. **Energy Efficiency (Energy = 9.0):** Massive global energy savings in power grids, data centers, and magnets.
4. **Scientific Discovery (Sci = 9.0):** Grand challenge of computational materials physics and AI-for-Science.
5. **Autonomy & Control (Auto = 5.0):** Closed-loop autonomous synthesis labs could accelerate hydride screening.
6. **Tractability (Tract = 6.0):** High-throughput ML + SSCHA workflows are actively narrowing candidate spaces.
7. **Verifiability (Verif = 8.0):** Strict experimental criteria (zero resistance, Meissner diamagnetism, isotope effect) prevent false claims.
8. **Cross-Domain Leverage:** Advances quantum nuclear dynamics in catalysis, hydrogen storage, and planetary interiors.

---

---

### PHY-015 — Bridging the $10^6\times$ Energy Gap Between Practical CMOS Switching and the Landauer Bound

- **Discipline:** Physics
- **Subfield:** Thermodynamics of Computation
- **Problem Category:** Both (Device Physics + Thermodynamic/Architectural Bottleneck)
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct — AI training and inference energy scales are bounded by CMOS $CV^2$ dissipation, sitting ~6 orders of magnitude above $k_B T \ln 2$
- **Evidence Quality:** High (peer-reviewed *Nature* 2012 Landauer verification and IEEE/Sandia physical-limits analyses)
- **Timeline Outlook:** 2027–2035
**Priority Score:** 4.05 / 5.00 *(Cap: 3.8, Comp: 4.2, Energy: 5, Sci: 3.8, Auto: 3.5, Tract: 3.8, Verif: 4.5)*

#### 1. Problem Statement
While Landauer's principle sets the fundamental minimum heat dissipation for erasing one bit at $k_B T \ln 2 \approx 2.8 \times 10^{-21}\text{ J}$ (at 300 K)—verified experimentally in single-particle traps—practical CMOS logic gates dissipate $\sim 10^{-15}\text{ to }10^{-14}\text{ J}$ per switching event, leaving a $\sim 10^6\times$ energy gap whose physical closure at GHz speeds without catastrophic thermal bit-error rates remains unresolved.

#### 2. Current State of Knowledge
Bérut et al. (*Nature*, 2012, `10.1038/nature10872`) experimentally saturated the Landauer bound using a colloidal bead in an optical double-well over multi-second erasure cycles. In contrast, CMOS transistors require supply voltages $V_{dd} \gg k_B T / q$ (~0.5–0.7 V vs. 26 mV thermal voltage) due to the Boltzmann subthreshold slope limit ($60\text{ mV/dec}$ at 300 K) and interconnect parasitic capacitance ($CV^2$).

#### 3. Why It Is Hard
Lowered energy barriers ($E_b \to \text{few } k_B T$) exponentially increase thermally activated bit-flip error rates ($\propto e^{-E_b / k_B T}$), while operating near thermodynamic reversibility requires quasi-static switching times ($\tau \to \infty$) that destroy GHz compute throughput.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Finite-time thermodynamic dissipation bounds for coupled, high-speed non-equilibrium logic networks with reliability constraints.
- **Engineering Bottleneck:** Steep-slope beyond-CMOS switches (tunnel FETs, negative-capacitance ferroelectrics) and ultra-low-capacitance 3D interconnects.

#### 5. Key Literature & Primary Sources
- Bérut, A., Arakelyan, A., Petrosyan, A., Ciliberto, S., Dillenschneider, R., & Lutz, E. (2012). *Experimental verification of Landauer's principle linking information and thermodynamics*. Nature, 483, 187–189. DOI: `10.1038/nature10872`
- Frank, M. P. (2017). *Throwing Computing into Reverse*. IEEE Spectrum, 54(9), 32–37. DOI: `10.1109/MSPEC.2017.8012237`

#### 6. Potential Breakthrough Paths
- Error-tolerant AI architectures operating at sub-threshold voltages ($V_{dd} < 0.2\text{ V}$) where stochastic bit flips are absorbed by neural-network redundancy.
- Steep-slope ferroelectric negative-capacitance FETs combined with adiabatic charge-recovery rails.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 7.5):** Enables orders-of-magnitude larger AI models within fixed data-center power envelopes.
2. **Compute Efficiency (Comp = 8.5):** Directly increases FLOPS/Watt across all digital AI accelerators.
3. **Energy Efficiency (Energy = 10.0):** Addresses the single largest physical bottleneck in sustainable global AI scaling.
4. **Scientific Discovery (Sci = 7.5):** Connects finite-time stochastic thermodynamics to information processing.
5. **Autonomy & Control (Auto = 7.0):** Unlocks high-intelligence edge AI on milliwatt-scale autonomous drones and wearables.
6. **Tractability (Tract = 7.5):** Incremental steep-slope and sub-threshold CMOS gains are achievable in the near term.
7. **Verifiability (Verif = 9.0):** Energy per MAC/bit-op and bit-error rates are directly measurable on silicon test chips.
8. **Cross-Domain Leverage:** Impacts all digital electronics, telecommunications, and mobile computing.

---

---

### PHY-016 — Physical Implementation and Adiabatic Dissipation Limits of Generalized Reversible Computing

- **Discipline:** Physics
- **Subfield:** Thermodynamics of Computation & Reversible Logic
- **Problem Category:** Both (Non-Equilibrium Dissipation Physics + Resonant Clocking Engineering)
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct — Only known physical mechanism to surpass the $k_B T \ln 2$ floor per logical operation in deterministic hardware
- **Evidence Quality:** High (peer-reviewed *IEEE* / Sandia reversible-computing analyses and adiabatic CMOS/superconducting demonstrations)
- **Timeline Outlook:** 2029–2036
**Priority Score:** 3.62 / 5.00 *(Cap: 3.2, Comp: 3.8, Energy: 4.8, Sci: 3.8, Auto: 2.8, Tract: 3, Verif: 4.2)*

#### 1. Problem Statement
Logically reversible computing can in principle bypass Landauer's $k_B T \ln 2$ dissipation limit, yet physical implementations (adiabatic CMOS, reversible superconducting flux logic) suffer from unavoidable parasitic leakage, finite-time non-adiabatic losses ($\propto 1/\tau$), and resonant power-clock quality-factor ($Q$) limits that cap practical energy recovery.

#### 2. Current State of Knowledge
Frank (2017, `10.1109/MSPEC.2017.8012237`) and Sandia's Generalized Reversible Computing (GRC) roadmap demonstrated that adiabatic CMOS can recover >90% of switching energy at MHz frequencies, while superconducting Adiabatic Quantum-Flux-Parametron (AQFP) circuits operate near ~$10^{-21}\text{ J}$ per junction at 4.2 K. However, scaling resonant power-clocks to GHz frequencies across billions of transistors without phase skew or $Q$-factor collapse remains unsolved.

#### 3. Why It Is Hard
Energy dissipation in adiabatic circuits scales inversely with transition time ($\tau$), whereas static leakage energy scales proportionally with $\tau$—creating a fundamental optimal-speed energy floor unless leakage is suppressed by orders of magnitude or cryogenic operation is used.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Fundamental dissipation-delay trade-offs in ballistic/quantum-coherent reversible logic gates (e.g., ballistic quantum-dot cellular automata or AQFP) under finite-temperature bath coupling.
- **Engineering Bottleneck:** Ultra-high-$Q$ on-chip resonant power-clock distribution networks and reversible compiler/memory-hierarchy overheads.

#### 5. Key Literature & Primary Sources
- Frank, M. P. (2017). *Throwing Computing into Reverse*. IEEE Spectrum, 54(9), 32–37. DOI: `10.1109/MSPEC.2017.8012237`
- Takeuchi, N., Yamanashi, Y., & Yoshikawa, N. (2015). *Thermodynamic study of energy dissipation in adiabatic superconductor logic*. Physical Review Applied, 4(3), 034007. DOI: `10.1103/PhysRevApplied.4.034007`

#### 6. Potential Breakthrough Paths
- Hybrid cryogenic AQFP or superconducting-CMOS reversible systolic arrays tailored for reversible neural-network inference (e.g., invertible/normalizing-flow layers).
- High-$Q$ MEMS or superconducting tank resonators integrated directly onto 3D-stacked logic dies.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 6.5):** Enables ultra-dense 3D compute stacks that would otherwise melt under irreversible $CV^2$ heat loads.
2. **Compute Efficiency (Comp = 7.5):** Particularly suited to regular, pipelined matrix-multiply systolic arrays.
3. **Energy Efficiency (Energy = 9.5):** Offers a path to sub-$k_B T$ effective dissipation per bit operation.
4. **Scientific Discovery (Sci = 7.5):** Tests non-equilibrium adiabaticity limits in mesoscopic circuits.
5. **Autonomy & Control (Auto = 5.5):** Indirectly benefits power-constrained autonomous platforms.
6. **Tractability (Tract = 6.0):** Requires major architectural and EDA tool-chain shifts beyond standard CMOS.
7. **Verifiability (Verif = 8.5):** Calorimetry and $Q$-factor energy-recovery measurements are straightforward.
8. **Cross-Domain Leverage:** Directly informs reversible/unitary neural-network architectures (RevNets, normalizing flows).

---

---

### PHY-017 — Thermodynamic Uncertainty Relations (TUR) in High-Speed, Non-Linear Computing and Learning Circuits

- **Discipline:** Physics
- **Subfield:** Stochastic Thermodynamics & Physics of Learning
- **Problem Category:** Scientific Open Problem
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct — Establishes fundamental physical lower bounds on the energy cost of achieving a given signal-to-noise precision in analog/stochastic AI
- **Evidence Quality:** High (peer-reviewed *Physical Review Letters* 2015 TUR theorem and subsequent stochastic-thermodynamics extensions)
- **Timeline Outlook:** 2027–2032
**Priority Score:** 3.56 / 5.00 *(Cap: 3.2, Comp: 3.5, Energy: 4.2, Sci: 4.2, Auto: 2.8, Tract: 3.2, Verif: 3.8)*

#### 1. Problem Statement
The Thermodynamic Uncertainty Relation (TUR) proves that in steady-state Markovian systems, reducing relative output noise below $\text{Var}(J)/\langle J \rangle^2$ requires at least $2k_B / \Sigma$ in entropy production; extending tight, actionable TUR bounds to time-dependent, non-Markovian, and nonlinearly coupled learning circuits (such as neuromorphic and analog-training hardware) remains an open theoretical physics problem.

#### 2. Current State of Knowledge
Barato & Seifert (*Physical Review Letters*, 2015, `10.1103/PhysRevLett.114.158101`) established the steady-state TUR $\text{Var}(J)/\langle J \rangle^2 \ge 2k_B / \Sigma$. Subsequent generalizations extended TURs to finite-time protocols, periodic driving, and quantum regimes, showing that precision-dissipation trade-offs tighten or loosen under broken time-reversal symmetry and non-Markovian feedback.

#### 3. Why It Is Hard
Real learning circuits (e.g., gradient descent, equilibrium propagation, or spiking neural networks) are strongly non-stationary, nonlinearly coupled across millions of nodes, and operate far from steady state with feedback-dependent driving protocols.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Deriving tight, multi-variable TUR and speed-limit bounds for adaptive, feedback-driven learning dynamics.
- **Engineering Bottleneck:** Designing analog/neuromorphic circuits that actually approach these theoretical precision-dissipation Pareto frontiers.

#### 5. Key Literature & Primary Sources
- Barato, A. C., & Seifert, U. (2015). *Thermodynamic Uncertainty Relation for Biomolecular Processes*. Physical Review Letters, 114(15), 158101. DOI: `10.1103/PhysRevLett.114.158101`

#### 6. Potential Breakthrough Paths
- Information-geometric and stochastic-optimal-transport formulations of multi-node learning thermodynamics.
- Experimental TUR benchmarking on physical analog learning testbeds (e.g., resistor/memristor networks and RLC thermodynamic computers).

#### 7. AI Impact Dimensions
1. **Capability (Cap = 6.5):** Guides the design of noise-resilient analog and stochastic AI architectures.
2. **Compute Efficiency (Comp = 7.0):** Quantifies the minimum energy cost per bit of gradient precision.
3. **Energy Efficiency (Energy = 8.5):** Identifies where digital precision is thermodynamically wasteful for inherently noisy ML tasks.
4. **Scientific Discovery (Sci = 8.5):** Unifies non-equilibrium statistical mechanics with statistical learning theory.
5. **Autonomy & Control (Auto = 5.5):** Bounds energy-precision trade-offs in biological and artificial sensorimotor control.
6. **Tractability (Tract = 6.5):** Active theoretical community in stochastic thermodynamics and ML physics.
7. **Verifiability (Verif = 7.5):** Measurable via current fluctuations and power dissipation in analog circuits.
8. **Cross-Domain Leverage:** Explains metabolic efficiency in biological brains and molecular computing.

---

---

### PHY-018 — Scaling Continuous-Variable Thermodynamic Computing (Stochastic Processing Units) for Probabilistic AI

- **Discipline:** Physics
- **Subfield:** Thermodynamic Computing & Analog Physics-Based AI
- **Problem Category:** Both (Coupled Stochastic Dynamics Physics + Analog Scaling Engineering)
- **Status:** Open
- **Research Maturity:** Emerging
- **AI Relevance:** Direct — Replaces expensive digital MCMC/diffusion/linear-algebra loops with native physical relaxation in thermal noise
- **Evidence Quality:** Moderate-High (arXiv 2023 experimental SPU demonstration, subsequently peer-reviewed in *Nature Communications*)
- **Timeline Outlook:** 2027–2032
**Priority Score:** 3.89 / 5.00 *(Cap: 3.8, Comp: 4.2, Energy: 4.5, Sci: 3.8, Auto: 3.2, Tract: 3.8, Verif: 4)*

#### 1. Problem Statement
Continuous-variable thermodynamic computers—such as networks of coupled RLC oscillators driven by thermal noise—can natively perform Gaussian sampling, matrix inversion, and diffusion-model denoising in physical relaxation time, yet scaling from ~10–100 coupled modes to $10^4$–$10^6$ variables without parasitic capacitance, component mismatch, and coupling-network ($N^2$) bottlenecks remains unsolved.

#### 2. Current State of Knowledge
Melanson et al. (2023, `arXiv:2312.04836`, subsequently published in *Nature Communications*) demonstrated a printed-circuit-board Stochastic Processing Unit (SPU) with all-to-all coupled RLC resonators performing thermodynamic linear algebra (matrix inversion) and Gaussian sampling. The physical system solves linear systems $Ax = b$ by relaxing to a Boltzmann distribution whose covariance encodes $A^{-1}$.

#### 3. Why It Is Hard
As problem dimension $N$ grows, ill-conditioned matrices ($A$ with high condition number $\kappa$) cause critical slowing down of physical relaxation times ($\tau_{\text{relax}} \propto \kappa$), while analog component tolerances (~1%) and parasitic cross-coupling limit dynamic range and numerical accuracy.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Non-equilibrium preconditioning, non-Gaussian/nonlinear potential engineering (for non-convex sampling and energy-based models), and critical-slowing-down mitigation in large coupled stochastic networks.
- **Engineering Bottleneck:** Monolithic CMOS integration of dense, programmable $N \times N$ resistive/capacitive coupling matrices with low parasitic capacitance.

#### 5. Key Literature & Primary Sources
- Melanson, D., Abu Khater, M., Aifer, M., Donatella, K., Gordon, M. H., Ahle, T., Crooks, G., Martinez, A. J., Sbahi, F., & Coles, P. J. (2023/2025). *Thermodynamic Computing System for AI Applications*. arXiv preprint `arXiv:2312.04836` (subsequently published in *Nature Communications*).

#### 6. Potential Breakthrough Paths
- On-chip CMOS switched-capacitor or memristive crossbar arrays coupled to analog noise sources for $10^4$-node SPUs.
- Physics-aware preconditioning and hybrid digital-thermodynamic iterative refinement to achieve FP16/FP32 accuracy from low-precision analog relaxation.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 7.5):** Native hardware acceleration for Bayesian inference, uncertainty quantification, and diffusion/score-based generative models.
2. **Compute Efficiency (Comp = 8.5):** Solves $N \times N$ linear systems and sampling in physical $RC$ relaxation time rather than $\mathcal{O}(N^3)$ digital operations.
3. **Energy Efficiency (Energy = 9.0):** Harnesses ambient thermal fluctuations rather than fighting them with digital error margins.
4. **Scientific Discovery (Sci = 7.5):** Bridges Langevin dynamics, statistical physics, and generative AI.
5. **Autonomy & Control (Auto = 6.5):** Enables fast, low-power onboard probabilistic state estimation and planning.
6. **Tractability (Tract = 7.5):** Uses standard CMOS passive/active components without cryogenics.
7. **Verifiability (Verif = 8.0):** Output covariance and matrix-inversion residuals are directly measurable.
8. **Cross-Domain Leverage:** Connects directly to Ising machines and analog PDE solvers.

---

---

### PHY-019 — Fluctuation-Dissipation Limits and Thermal Stability in Low-Barrier Nanomagnet p-Bits

- **Discipline:** Physics
- **Subfield:** Stochastic Spintronics & Probabilistic Computing
- **Problem Category:** Both (Nanoscale Magnetization Physics + Device Variability Engineering)
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct — Probabilistic bits (p-bits) provide compact, room-temperature hardware for Boltzmann machines, Ising optimization, and Bayesian networks
- **Evidence Quality:** High (peer-reviewed *Physical Review X* 2017 and *Nature* 2019 hardware demonstrations)
- **Timeline Outlook:** 2026–2030
**Priority Score:** 3.83 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 4.5, Sci: 3.8, Auto: 3.2, Tract: 4, Verif: 4)*

#### 1. Problem Statement
Low-barrier nanomagnets (LBMs) in stochastic magnetic tunnel junctions (s-MTJs) exploit thermal fluctuations governed by the Fluctuation-Dissipation Theorem (FDT) to realize nanosecond-scale probabilistic bits (p-bits), yet controlling process-variation-induced energy-barrier shifts ($\Delta E_b$), temperature sensitivity, and spin-transfer-torque bias drift across millions of s-MTJs remains unresolved.

#### 2. Current State of Knowledge
Camsari et al. (*Physical Review X*, 2017, `10.1103/PhysRevX.7.031014`) formalized Probabilistic Spin Logic (PSL) using s-MTJs, and Borders et al. (*Nature*, 2019, `10.1038/s41586-019-1557-9`) demonstrated integer factorization using a hardware p-computer. Because dwell time scales exponentially as $\tau \propto \tau_0 \exp(E_b / k_B T)$, sub-nanometer lithographic variations in nanomagnet volume cause orders-of-magnitude spread in fluctuation rates.

#### 3. Why It Is Hard
Operating in the $E_b \lesssim k_B T$ superparamagnetic regime makes devices exquisitely sensitive to stray magnetic fields, ambient temperature swings, and read-current spin-transfer torque disturbances that distort the intended sigmoidal activation probability.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Exact stochastic Landau-Lifshitz-Gilbert-Slonczewski (LLGS) dynamics in zero-barrier circular/in-plane nanomagnets where FDT noise couples to nonlinear dipolar/spin-orbit fields.
- **Engineering Bottleneck:** Wafer-scale uniformity of sub-20 nm s-MTJ free layers and CMOS-integrated temperature-compensation feedback loops.

#### 5. Key Literature & Primary Sources
- Camsari, K. Y., Faria, R., Sutton, B. M., & Datta, S. (2017). *Stochastic p-Bits for Invertible Logic*. Physical Review X, 7(3), 031014. DOI: `10.1103/PhysRevX.7.031014`
- Borders, W. A., Pervaiz, A. Z., Fukami, S., Camsari, K. Y., Ohno, H., & Datta, S. (2019). *Integer factorization using stochastic magnetic tunnel junctions*. Nature, 573, 390–393. DOI: `10.1038/s41586-019-1557-9`

#### 6. Potential Breakthrough Paths
- Double-free-layer or synthetic-antiferromagnet s-MTJs that cancel stray fields and stabilize nanosecond fluctuations.
- Asynchronous, self-calibrating CMOS-MTJ hybrid circuits that absorb device-to-device barrier variation via local bias tuning.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 7.0):** Accelerates combinatorial optimization, SAT solving, and restricted Boltzmann machine sampling.
2. **Compute Efficiency (Comp = 8.0):** Replaces bulky digital PRNGs (LFSRs) with single-device nanoscale entropy sources.
3. **Energy Efficiency (Energy = 9.0):** Room-temperature, non-cryogenic stochastic computing at femtojoule-per-flip scales.
4. **Scientific Discovery (Sci = 7.5):** Probes FDT and Kramers escape physics in the zero-barrier limit.
5. **Autonomy & Control (Auto = 6.5):** Enables compact probabilistic reasoning modules on edge robotics.
6. **Tractability (Tract = 8.0):** Compatible with commercial MRAM foundry processes.
7. **Verifiability (Verif = 8.0):** Autocorrelation times and sigmoidal tuning curves are directly measurable.
8. **Cross-Domain Leverage:** Provides ultra-compact true random number generators (TRNGs) for cryptography and security.

---

---

### PHY-020 — Non-Equilibrium Free-Energy Efficiency Bounds in Physical Neural Networks and Analog Training

- **Discipline:** Physics
- **Subfield:** Thermodynamics of Computation & Physical Learning
- **Problem Category:** Scientific Open Problem
- **Status:** Open
- **Research Maturity:** Emerging
- **AI Relevance:** Direct — Governs whether local physics-based training rules (like Equilibrium Propagation) can train large AI models at a fraction of digital backpropagation energy
- **Evidence Quality:** High (peer-reviewed *Nature Physics* / *PNAS* / *PRX* physical-learning literature)
- **Timeline Outlook:** 2027–2033
**Priority Score:** 3.69 / 5.00 *(Cap: 3.5, Comp: 3.8, Energy: 4.5, Sci: 4, Auto: 3, Tract: 3.2, Verif: 3.8)*

#### 1. Problem Statement
Digital backpropagation requires non-local weight transport and massive memory movement, whereas physical learning systems (coupled elastic, resistor, or optical networks) update internal degrees of freedom via local physical relaxation (e.g., Equilibrium Propagation or Contrastive Local Learning); establishing fundamental thermodynamic lower bounds on the free energy required per bit of learned generalization remains open.

#### 2. Current State of Knowledge
Theoretical frameworks (e.g., Stern et al., *Physical Review X*, 2021; Scellier & Bengio, 2017) show that dissipative physical networks can perform supervised learning via local nudging of boundary conditions. However, practical physical-learning prototypes face hysteresis, material fatigue, and dissipation overhead during repeated forward-backward clamping cycles.

#### 3. Why It Is Hard
Unlike static inference, training requires plastic degrees of freedom (weights) to evolve slowly on a separate timescale from fast state relaxation, coupling non-equilibrium entropy production to statistical generalization bounds.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Connecting non-equilibrium fluctuation theorems (Jarzynski/Crooks) to sample complexity and parameter-update fidelity in physical learning machines.
- **Engineering Bottleneck:** Endurance and linearity of programmable analog weights (memristors, phase-change materials, electrochemical RAM).

#### 5. Key Literature & Primary Sources
- Stern, M., Hexner, D., Rocks, J. W., & Liu, A. J. (2021). *Supervised Learning in Physical Networks: From Machine Learning to Learning Machines*. Physical Review X, 11(2), 021045. DOI: `10.1103/PhysRevX.11.021045`

#### 6. Potential Breakthrough Paths
- Demonstrating large-scale contrastive local learning on programmable analog CMOS or photonic hardware with measured energy-per-epoch benchmarks.
- Formulating thermodynamic "no-free-lunch" bounds relating dissipated work to generalization error.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 7.0):** Enables on-device, continual physical learning without cloud GPU clusters.
2. **Compute Efficiency (Comp = 7.5):** Eliminates the memory wall of digital backpropagation's activation storage.
3. **Energy Efficiency (Energy = 9.0):** Targets orders-of-magnitude reduction in AI training energy.
4. **Scientific Discovery (Sci = 8.0):** Bridges statistical physics of adaptive matter with machine learning theory.
5. **Autonomy & Control (Auto = 6.0):** Allows embodied physical robots/sensors to adapt weights locally in real time.
6. **Tractability (Tract = 6.5):** Small-scale resistor and optical testbeds already validate the principle.
7. **Verifiability (Verif = 7.5):** Energy dissipation and classification accuracy are directly measurable.
8. **Cross-Domain Leverage:** Explains adaptive metamaterials and biological synaptic plasticity.

---

---

### PHY-021 — Achieving Strong All-Optical Nonlinearities at the Attojoule (Few-Photon) Switching Regime

- **Discipline:** Physics
- **Subfield:** Photonics & Optical Computing
- **Problem Category:** Scientific Open Problem
- **Status:** Open
- **Research Maturity:** Long-Standing Unresolved Problem
- **AI Relevance:** Direct — Photonic neural networks can compute linear layers at the speed of light, but lack low-energy all-optical nonlinear activation functions
- **Evidence Quality:** High (peer-reviewed *Nature Photonics* 2010 & 2017 benchmarks)
- **Timeline Outlook:** 2028–2035
**Priority Score:** 3.98 / 5.00 *(Cap: 4, Comp: 4.2, Energy: 4.5, Sci: 4, Auto: 3.2, Tract: 3.5, Verif: 4.2)*

#### 1. Problem Statement
Photons do not interact directly in vacuum, and conventional Kerr/free-carrier optical nonlinearities in silicon require picojoules or femtojoules of energy to switch; achieving cascadable, room-temperature, chip-scale all-optical nonlinear activation at the attojoule ($\sim 10^{-18}\text{ J}$, few-photon) scale without crippling insertion loss or slow carrier-recombination times remains unsolved.

#### 2. Current State of Knowledge
Miller (*Nature Photonics*, 2010, `10.1038/nphoton.2010.163`) established strict physical criteria (cascadability, fan-out, logic-level restoration, attojoule energy) for optical computing. Shen et al. (*Nature Photonics*, 2017, `10.1038/nphoton.2017.93`) demonstrated coherent silicon photonic MZI meshes for deep learning, but had to offload nonlinear activation functions to digital electronics (O-E-O conversion), incurring latency and ADC/DAC power penalties.

#### 3. Why It Is Hard
Strong photon-photon interactions require extreme spatial and spectral field confinement (ultra-high-$Q/V$ photonic crystal cavities or exciton-polaritons), which inherently narrows optical bandwidth (slowing clock speeds) and increases sensitivity to fabrication disorder and two-photon absorption.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Designing room-temperature, broadband, non-absorptive light-matter interactions (e.g., 2D excitonic materials, Rydberg excitons, or sub-wavelength polaritonic cavities) that yield $\pi$-phase shifts at single-to-few-photon energies.
- **Engineering Bottleneck:** Wafer-scale integration of nonlinear materials (e.g., $\text{LiNbO}_3$, 2D TMDs, III-V quantum dots) onto silicon photonic waveguides.

#### 5. Key Literature & Primary Sources
- Miller, D. A. B. (2010). *Are optical transistors the logical next step?* Nature Photonics, 4, 3–5. DOI: `10.1038/nphoton.2010.163`
- Shen, Y., Harris, N. C., Skirlo, S., Prabhu, M., Baehr-Jones, T., Hochberg, M., Sun, X., Zhao, S., Larochelle, H., Englund, D., & Soljačić, M. (2017). *Deep learning with coherent nanophotonic circuits*. Nature Photonics, 11, 441–446. DOI: `10.1038/nphoton.2017.93`

#### 6. Potential Breakthrough Paths
- Thin-film lithium niobate (TFLN) or barium titanate (BTO) Pockels-effect electro-optic nonlinearities with ultra-low-capacitance photodetectors (<1 fF) bypassing high-energy O-E-O ADCs.
- Room-temperature exciton-polariton condensates or 2D-material cavity QED integrated on silicon nitride.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 8.0):** Unlocks fully all-optical, sub-nanosecond-latency deep neural networks.
2. **Compute Efficiency (Comp = 8.5):** Eliminates the electronic O-E-O bottleneck between photonic linear layers.
3. **Energy Efficiency (Energy = 9.0):** Approaches attojoule-per-activation optical AI inference.
4. **Scientific Discovery (Sci = 8.0):** Advances nonlinear nanophotonics and cavity quantum electrodynamics.
5. **Autonomy & Control (Auto = 6.5):** Enables ultra-low-latency optical vision/control loops for high-speed autonomous systems.
6. **Tractability (Tract = 7.0):** Hybrid electro-optic low-capacitance nonlinearities offer a near-term bridge while all-optical cavities mature.
7. **Verifiability (Verif = 8.5):** Switching energy, bandwidth, and extinction ratio are directly measurable.
8. **Cross-Domain Leverage:** Directly advances quantum photonic gates, optical telecommunications, and LiDAR.

---

---

### PHY-022 — Mitigating Noise Accumulation and Effective Bit-Precision Degradation in Analog Photonic Matrix-Vector Multipliers

- **Discipline:** Physics
- **Subfield:** Photonics & Optical Computing
- **Problem Category:** Both (Quantum/Thermal Shot-Noise Physics + Calibration Engineering)
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct — Analog optical MVM precision is currently capped at ~3–8 effective bits, limiting its use in frontier LLM training and high-precision inference
- **Evidence Quality:** High (peer-reviewed *Nature* 2020 reviews by Wetzstein et al. and Bogaerts et al.)
- **Timeline Outlook:** 2026–2030
**Priority Score:** 3.95 / 5.00 *(Cap: 3.8, Comp: 4.5, Energy: 4.2, Sci: 3.5, Auto: 3.2, Tract: 4.2, Verif: 4.5)*

#### 1. Problem Statement
Analog photonic matrix-vector multipliers (MZIs, microring weight banks, free-space diffractive optics) suffer from laser relative intensity noise (RIN), photodetector shot/thermal noise, and cascading phase errors that degrade effective numerical precision to ~3–8 bits, raising the question of how to scale optical MVM to >8–12 effective bits without losing its energy and speed advantages to ADC/DAC overhead.

#### 2. Current State of Knowledge
Wetzstein et al. (*Nature*, 2020, `10.1038/s41586-020-2973-6`) and Bogaerts et al. (*Nature*, 2020, `10.1038/s41586-020-2764-0`) identified accumulated noise and limited dynamic range as the central barrier to scaling optical neural networks. Noise-aware training and bit-slicing (decomposing 8–16-bit numbers into multiple low-precision optical passes) help, but bit-slicing multiplies optical energy and ADC/DAC conversion costs.

#### 3. Why It Is Hard
In an $N \times N$ coherent MZI mesh, phase errors scale with mesh depth ($\mathcal{O}(N)$), while fundamental quantum shot noise sets a hard signal-to-noise floor requiring $\propto 4^b$ photons per operation to achieve $b$ bits of precision—causing optical energy to scale exponentially with bit-width.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Quantum shot-noise and thermal phase-noise limits on maximum achievable bit-precision per unit optical energy in coherent vs. incoherent architectures.
- **Engineering Bottleneck:** Low-power, high-speed (>50 GS/s) ADCs/DACs and automated *in situ* calibration loops for large photonic meshes.

#### 5. Key Literature & Primary Sources
- Wetzstein, G., Ozcan, A., Gigan, S., Fan, S., Englund, D., Soljačić, M., Denz, C., Miller, D. A. B., & Psaltis, D. (2020). *Inference in artificial intelligence with deep optics and photonics*. Nature, 588, 39–47. DOI: `10.1038/s41586-020-2973-6`
- Bogaerts, W., Pérez, D., Capmany, J., Miller, D. A. B., Poon, J., Englund, D., Morichetti, F., & Melloni, A. (2020). *Programmable photonic circuits*. Nature, 586, 207–216. DOI: `10.1038/s41586-020-2764-0`

#### 6. Potential Breakthrough Paths
- Co-designing ultra-low-bitwidth quantized AI models (e.g., 1.58-bit ternary / 4-bit weights) natively matched to photonic SNR floors.
- Non-cascading shallow photonic architectures (e.g., wavelength-multiplexed microring crossbars or spatial-light modulators) that avoid $\mathcal{O}(N)$-depth error accumulation.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 7.5):** Determines whether optical accelerators can run frontier quantized LLMs and vision transformers.
2. **Compute Efficiency (Comp = 9.0):** Unlocks massive WDM-parallel matrix multiplication throughput.
3. **Energy Efficiency (Energy = 8.5):** Avoids the $\propto 4^b$ shot-noise energy wall via quantization-optics co-design.
4. **Scientific Discovery (Sci = 7.0):** Connects quantum optical noise limits to low-precision numerical linear algebra.
5. **Autonomy & Control (Auto = 6.5):** Self-calibrating photonic meshes require autonomous feedback control.
6. **Tractability (Tract = 8.5):** Rapid commercial and academic progress in WDM photonic accelerators.
7. **Verifiability (Verif = 9.0):** Effective number of bits (ENOB) and inference accuracy are directly measurable.
8. **Cross-Domain Leverage:** Advances optical signal processing, RF photonics, and coherent communications.

---

---

### PHY-023 — Sub-10 fJ/bit Optical Interconnects: Overcoming Silicon Photonic Waveguide Loss and Coupling Penalties

- **Discipline:** Physics
- **Subfield:** Photonics & Optical Interconnects
- **Problem Category:** Engineering Bottleneck (Known Waveguide/Coupling Physics, Hard Nanofabrication & Packaging)
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct — Inter-chip and rack-to-rack data movement dominates energy and memory-bandwidth walls in distributed AI training clusters
- **Evidence Quality:** High (peer-reviewed *Journal of Lightwave Technology* 2017 Miller roadmap)
- **Timeline Outlook:** 2026–2030
**Priority Score:** 3.99 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 4.5, Sci: 3, Auto: 3.2, Tract: 4.5, Verif: 4.5)*

#### 1. Problem Statement
While electrical copper interconnects hit severe capacitive and resistive attenuation walls above ~100 Gbps/lane, replacing short-reach chip-to-chip links with co-packaged silicon photonics at <10–100 fJ/bit requires eliminating multi-decibel fiber-to-chip coupling losses, waveguide sidewall scattering, and laser wall-plug inefficiency.

#### 2. Current State of Knowledge
Miller (*Journal of Lightwave Technology*, 2017, `10.1109/JLT.2017.2647779`) showed that while photon energy at 1 eV is only ~0.16 aJ, practical silicon photonic links typically consume ~1–5 pJ/bit due to 3–5 dB fiber-coupling insertion losses, 1–3 dB/cm SOI waveguide propagation losses, modulator capacitance, and thermal tuning power. Co-packaged optics (CPO) and ultra-low-loss $\text{Si}_3\text{N}_4$ waveguides (<0.1 dB/cm) are narrowing this gap, but sub-10 fJ/bit end-to-end links remain unrealized.

#### 3. Why It Is Hard
Every decibel of passive optical insertion loss forces higher laser input power, which—given ~20%–30% laser wall-plug efficiency—multiplies total electrical power consumption and thermal load on the AI package.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Minimal unresolved fundamental physics; governed by well-understood Maxwell scattering, mode-overlap, and semiconductor laser physics.
- **Engineering Bottleneck:** Sub-nanometer sidewall roughness control, sub-1 dB broadband fiber-array packaging, and capacitor-free (<1 fF) optical modulators without thermal heaters.

#### 5. Key Literature & Primary Sources
- Miller, D. A. B. (2017). *Attojoule Optoelectronics for Low-Energy Information Processing and Communications: a Tutorial Review*. Journal of Lightwave Technology, 35(3), 343–393. DOI: `10.1109/JLT.2017.2647779`

#### 6. Potential Breakthrough Paths
- Monolithic photonic wire bonding and adiabatic inverse-taper edge couplers achieving <0.5 dB/facet loss.
- Dense wavelength-division multiplexing (DWDM) microcomb sources paired with athermal modulators.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 8.0):** Enables unified, high-bandwidth memory fabrics across thousands of AI accelerators (dissolving the cluster interconnect wall).
2. **Compute Efficiency (Comp = 9.0):** Eliminates GPU/TPU idle stalls waiting on all-reduce communication.
3. **Energy Efficiency (Energy = 9.0):** Cuts data-center networking power, which consumes ~20%–30% of cluster energy.
4. **Scientific Discovery (Sci = 6.0):** Primarily engineering-driven, though microcomb physics plays a supporting role.
5. **Autonomy & Control (Auto = 6.5):** Automated optical link alignment and WDM locking.
6. **Tractability (Tract = 9.0):** High commercial investment in co-packaged optics for AI clusters.
7. **Verifiability (Verif = 9.0):** Bit-error rate (BER) and pJ/bit / fJ/bit link budgets are standard metrics.
8. **Cross-Domain Leverage:** Transforms telecommunications, disaggregated data centers, and quantum networking.

---

---

### PHY-024 — Thermal Crosstalk and Phase-Drift Stabilization in Large-Scale Programmable Photonic Meshes

- **Discipline:** Physics
- **Subfield:** Photonics & Integrated Optics
- **Problem Category:** Engineering Bottleneck (Thermo-Optic Physics Known, High-Density Control Hard)
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct — Caps the maximum matrix dimension ($N \times N$) of programmable silicon photonic AI accelerators
- **Evidence Quality:** High (peer-reviewed *Nature* 2020 Bogaerts et al. review)
- **Timeline Outlook:** 2026–2029
**Priority Score:** 3.69 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 4, Sci: 2.8, Auto: 3.5, Tract: 4.2, Verif: 4.2)*

#### 1. Problem Statement
Programmable photonic processors rely on dense arrays of thermo-optic phase shifters in silicon whose heat diffuses laterally across neighboring waveguides, causing severe thermal crosstalk, milliwatt-per-shifter static power draw, and continuous phase drift that destabilize large-scale ($N > 64$) optical matrix operations.

#### 2. Current State of Knowledge
Bogaerts et al. (*Nature*, 2020, `10.1038/s41586-020-2764-0`) highlighted thermal crosstalk and static tuning power (~10–20 mW per $\pi$ phase shift) as primary scaling limits. Thermal isolation trenches reduce crosstalk but slow modulation response times, while electro-optic (Pockels) or MEMS/phase-change phase shifters offer near-zero static power but face CMOS integration hurdles.

#### 3. Why It Is Hard
Silicon's high thermal conductivity ($148\text{ W/m}\cdot\text{K}$) spreads heat rapidly across millimeter-scale chips, coupling thousands of phase shifters into a dense, nonlinear thermal-cross-talk matrix while ambient chip temperatures fluctuate with workload.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Minimal; heat diffusion and thermo-optic index shifts ($dn/dT$) are well understood.
- **Engineering Bottleneck:** Replacing thermo-optic heaters with non-volatile phase-change materials ($\text{Sb}_2\text{Se}_3$), MEMS actuators, or BTO/TFLN electro-optic shifters at foundry scale.

#### 5. Key Literature & Primary Sources
- Bogaerts, W., Pérez, D., Capmany, J., Miller, D. A. B., Poon, J., Englund, D., Morichetti, F., & Melloni, A. (2020). *Programmable photonic circuits*. Nature, 586, 207–216. DOI: `10.1038/s41586-020-2764-0`

#### 6. Potential Breakthrough Paths
- Non-volatile chalcogenide phase-change weights for static AI inference (zero static tuning power).
- Closed-loop on-chip self-configuration algorithms using integrated transparent photoconductive monitors.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 7.0):** Scales photonic MVM chips from small $16 \times 16$ demos to $256 \times 256+$ tiles.
2. **Compute Efficiency (Comp = 8.0):** Higher integration density increases TOPS/$\text{mm}^2$.
3. **Energy Efficiency (Energy = 8.0):** Eliminates watts of static heater power per photonic chip.
4. **Scientific Discovery (Sci = 5.5):** Primarily device/materials engineering.
5. **Autonomy & Control (Auto = 7.0):** Requires autonomous real-time thermal-drift compensation algorithms.
6. **Tractability (Tract = 8.5):** Clear near-term solutions via MEMS and non-volatile phase-change photonics.
7. **Verifiability (Verif = 8.5):** Matrix fidelity (Frobenius norm error) vs. temperature is directly measurable.
8. **Cross-Domain Leverage:** Benefits programmable optical switches, LiDAR beam steering, and quantum photonic circuits.

---

---

### PHY-025 — Monolithic Integration of On-Chip III-V Light Sources with CMOS-Compatible Silicon Nitride Photonics

- **Discipline:** Physics
- **Subfield:** Photonics & Heterogeneous Epitaxy
- **Problem Category:** Both (Lattice-Mismatch Defect Physics + Foundry Integration Engineering)
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct — Eliminates external laser packaging bottlenecks for dense, scalable optical AI interconnects and photonic processors
- **Evidence Quality:** High (peer-reviewed *Nature Photonics* / *IEEE* silicon-laser literature)
- **Timeline Outlook:** 2027–2032
**Priority Score:** 3.71 / 5.00 *(Cap: 3.8, Comp: 4, Energy: 4, Sci: 3.2, Auto: 3, Tract: 4, Verif: 4.2)*

#### 1. Problem Statement
Silicon and silicon nitride ($\text{Si}_3\text{N}_4$) have indirect bandgaps and cannot efficiently emit light, forcing photonic AI chips to rely on bulky, lossy external lasers; growing or integrating reliable, high-wall-plug-efficiency III-V (InP/GaAs) quantum-dot lasers directly on 300 mm silicon wafers without threading-dislocation degradation remains unresolved.

#### 2. Current State of Knowledge
Heterogeneous wafer bonding (bonding InP dies onto SOI) is commercially deployed in transceivers, but monolithic epitaxial growth of III-V quantum-dot lasers on Si suffers from a ~4%–8% lattice mismatch and thermal expansion mismatch, generating threading dislocations that act as non-radiative recombination centers and shorten laser lifetimes at high temperatures ($>85^\circ\text{C}$ near AI GPUs).

#### 3. Why It Is Hard
High-temperature CMOS/AI accelerator packages accelerate dislocation climb and dark-line defect growth in III-V active regions, while aligning sub-micron III-V gain regions to low-loss $\text{Si}_3\text{N}_4$ waveguides requires nanometer-scale mode-matching tapers.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Nucleation kinetics of antiphase boundaries and misfit dislocations during heteroepitaxy of polar III-V semiconductors on non-polar Si(001).
- **Engineering Bottleneck:** 300 mm CMOS-foundry-compatible III-V epitaxy, micro-transfer printing, and thermal isolation from hot AI logic dies.

#### 5. Key Literature & Primary Sources
- Zhou, Z., Ou, X., Fang, Y., Alkhazraji, E., Xu, R., Wan, Y., & Bowers, J. E. (2023). *Prospects and applications of on-chip lasers*. eLight, 3, 1. DOI: `10.1186/s43593-022-00027-x`

#### 6. Potential Breakthrough Paths
- Selective-area epitaxial growth of InAs quantum-dot lasers (which are inherently tolerant to threading dislocations) inside oxide trenches on Si.
- Micro-transfer printing of pre-tested III-V comb lasers directly onto $\text{Si}_3\text{N}_4$ interposers.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 7.5):** Enables thousands of on-chip WDM laser channels per AI package.
2. **Compute Efficiency (Comp = 8.0):** Dramatically increases optical I/O shoreline bandwidth density ($\text{Tbps/mm}$).
3. **Energy Efficiency (Energy = 8.0):** Cuts laser-to-waveguide coupling losses and external fiber-array overhead.
4. **Scientific Discovery (Sci = 6.5):** Advances heteroepitaxial defect-suppression physics.
5. **Autonomy & Control (Auto = 6.0):** Enables integrated on-chip optical feedback stabilization.
6. **Tractability (Tract = 8.0):** Quantum-dot lasers on Si have already demonstrated >100,000-hour extrapolated lifetimes in lab tests.
7. **Verifiability (Verif = 8.5):** Threshold current, wall-plug efficiency, and high-temperature aging are directly measurable.
8. **Cross-Domain Leverage:** Benefits LiDAR, optical atomic clocks, and biosensing.

---

---

### PHY-026 — Suppressing Source-to-Drain Direct Quantum Tunneling in Sub-2 nm 2D-Channel GAAFETs

- **Discipline:** Physics
- **Subfield:** Semiconductor Physics & Nanoelectronics
- **Problem Category:** Scientific Open Problem (Fundamental Quantum Limit)
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct — Governs whether transistor scaling can continue past the 1 nm node without catastrophic static leakage power in AI accelerators
- **Evidence Quality:** High (peer-reviewed *Nature Electronics* / *IEEE IEDM* 2D-transistor scaling analyses)
- **Timeline Outlook:** 2028–2034
**Priority Score:** 3.86 / 5.00 *(Cap: 4, Comp: 4.2, Energy: 4.5, Sci: 3.8, Auto: 2.8, Tract: 3.5, Verif: 4.2)*

#### 1. Problem Statement
As physical gate lengths shrink toward 1–5 nm in sub-2 nm technology nodes, classical electrostatic control breaks down and electrons tunnel quantum-mechanically directly from source to drain through the potential barrier, causing exponential off-state leakage ($I_{\text{off}}$); identifying channel materials and Gate-All-Around (GAA) geometries that simultaneously suppress tunneling and preserve high ballistic injection velocity remains open.

#### 2. Current State of Knowledge
Atomically thin 2D transition metal dichalcogenides (TMDs like $\text{MoS}_2$, $\text{WSe}_2$) resist short-channel effects down to ~1–2 nm gate lengths due to their sub-nanometer body thickness and dangling-bond-free surfaces (e.g., Liu et al., *Nature Electronics*, 2021, `10.1038/s41928-021-00632-7`). However, materials with low effective mass ($m^*$) suffer severe source-to-drain tunneling (SDT) below $L_g \approx 5\text{ nm}$, whereas high-$m^*$ materials suffer lower on-current ($I_{\text{on}}$).

#### 3. Why It Is Hard
By the WKB approximation, tunneling probability scales as $\exp(-2 L_g \sqrt{2 m^* \Phi_B} / \hbar)$. Overcoming the fundamental $m^*$ vs. $v_{\text{inj}}$ trade-off requires anisotropic band structures (high $m^*$ along transport direction or engineered heterojunction barriers) or non-Boltzmann switching mechanisms.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Quantum transport (NEGF) limits of anisotropic 2D semiconductors, electron-phonon scattering in ultra-thin dielectrics, and band-to-band/direct tunneling suppression at $L_g < 5\text{ nm}$.
- **Engineering Bottleneck:** Atomic-layer deposition of ultra-thin ($\text{EOT} < 0.5\text{ nm}$) high-$\kappa$ gate dielectrics on inert 2D surfaces without interface traps.

#### 5. Key Literature & Primary Sources
- Liu, Y., Duan, X., Shin, H.-J., Park, S., Huang, Y., & Duan, X. (2021). *Promises and prospects of two-dimensional transistors*. Nature, 591, 43–53. DOI: `10.1038/s41586-021-03339-z`

#### 6. Potential Breakthrough Paths
- Anisotropic 2D channels or stacked 2D GAA nanosheets with engineered source/drain underlap barriers.
- Steep-slope ferroelectric or cold-source Dirac-source FETs integrated with 2D TMD channels.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 8.0):** Sustains Moore's Law transistor density scaling for future monolithic AI GPUs/TPUs.
2. **Compute Efficiency (Comp = 8.5):** Higher logic density reduces wire-delay and SRAM footprint.
3. **Energy Efficiency (Energy = 9.0):** Controls static leakage power ($P_{\text{static}}$) that otherwise dominates ultra-scaled chips.
4. **Scientific Discovery (Sci = 7.5):** Advances nanoscale quantum transport and 2D interface physics.
5. **Autonomy & Control (Auto = 5.5):** Indirectly enables denser edge AI SoCs.
6. **Tractability (Tract = 7.0):** Major semiconductor foundries (TSMC, IMEC, Intel) actively prototype 2D CFET/GAAFETs.
7. **Verifiability (Verif = 8.5):** $I_{\text{on}}/I_{\text{off}}$ ratio and subthreshold swing are standard device benchmarks.
8. **Cross-Domain Leverage:** Impacts all high-performance computing, mobile SoCs, and cryogenic CMOS.

---

---

### PHY-027 — Approaching the Landauer-Büttiker Quantum Contact Resistance Limit in Monolayer 2D Semiconductors

- **Discipline:** Physics
- **Subfield:** Semiconductor Physics & Quantum Transport
- **Problem Category:** Both (Interface Band-Alignment Physics + Metallization Engineering)
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct — High contact resistance currently masks the intrinsic ballistic performance of 2D transistors for future AI logic and SRAM
- **Evidence Quality:** High (peer-reviewed *Nature* 2021/2023 semimetal-contact demonstrations)
- **Timeline Outlook:** 2026–2030
**Priority Score:** 3.76 / 5.00 *(Cap: 3.8, Comp: 4.2, Energy: 4, Sci: 3.5, Auto: 2.5, Tract: 4.2, Verif: 4.5)*

#### 1. Problem Statement
In ballistic sub-10 nm 2D-channel transistors, channel resistance vanishes and total device resistance is bounded by the Landauer-Büttiker quantum contact resistance limit $R_{cq} = h / (2 q^2 M)$ (~30–100 $\Omega\cdot\mu\text{m}$); yet conventional metal-2D interfaces suffer from Fermi-level pinning and van der Waals tunnel barriers that inflate contact resistance ($R_c$) by 1–2 orders of magnitude, especially for $p$-type 2D channels.

#### 2. Current State of Knowledge
Shen et al. (*Nature*, 2021, `10.1038/s41586-021-03472-9`) achieved near-quantum-limit $n$-type contact resistance (~123 $\Omega\cdot\mu\text{m}$) on monolayer $\text{MoS}_2$ using semimetallic Bismuth (Bi) contacts that suppress metal-induced gap states (MIGS). Antimony (Sb) contacts pushed $n$-type $R_c$ even lower (~42 $\Omega\cdot\mu\text{m}$), but achieving CMOS-compatible, thermally stable ($>400^\circ\text{C}$ BEOL), low-$R_c$ **$p$-type** contacts remains unresolved.

#### 3. Why It Is Hard
Most high-work-function metals needed for $p$-type hole injection react chemically with 2D chalcogenides during deposition, creating defect states that pin the Fermi level mid-gap and form thick Schottky barriers.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Microscopic mechanisms of Fermi-level pinning, van der Waals gap tunneling, and orbital hybridization at semimetal/2D interfaces.
- **Engineering Bottleneck:** Low-melting-point semimetals (like Bi at $271^\circ\text{C}$) cannot survive standard $400^\circ\text{C}$–$450^\circ\text{C}$ CMOS back-end-of-line (BEOL) thermal budgets.

#### 5. Key Literature & Primary Sources
- Shen, P.-C., Su, C., Lin, Y., Chou, A.-S., Cheng, C.-C., Park, J.-H., Chiu, M.-H., Lu, A.-Y., Tang, H.-L., Tavakoli, M. M., Pitner, G., Ji, X., Cai, Z., Mao, N., Wang, J., Tung, V., Li, J., Bokor, J., Zettl, A., Wu, C.-I., Palacios, T., Li, L.-J., & Kong, J. (2021). *Ultralow contact resistance between semimetal and monolayer semiconductors*. Nature, 593, 211–217. DOI: `10.1038/s41586-021-03472-9`

#### 6. Potential Breakthrough Paths
- High-melting-point semimetallic or topological-semimetal contacts (e.g., $\text{Sb}$, $\text{TaAs}$, or degenerately doped 2D metallic $\text{NbS}_2$) for both $n$- and $p$-type 2D CMOS.
- Edge-contacted multi-layer 2D nanosheets with atomically sharp covalent bonding.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 7.5):** Unlocks complementary ($n$- and $p$-type) 2D CFET logic and ultra-dense SRAM for AI caches.
2. **Compute Efficiency (Comp = 8.5):** Lower $R_c$ directly increases drive current and switching speed ($1/RC$).
3. **Energy Efficiency (Energy = 8.0):** Reduces $I^2 R_c$ parasitic Joule heating at transistor contacts.
4. **Scientific Discovery (Sci = 7.0):** Deepens understanding of 2D metal-semiconductor interface quantum transport.
5. **Autonomy & Control (Auto = 5.0):** Indirect hardware enabler.
6. **Tractability (Tract = 8.5):** Rapid experimental progress in Sb and van der Waals contacts.
7. **Verifiability (Verif = 9.0):** Transfer length method (TLM) directly measures $R_c$ in $\Omega\cdot\mu\text{m}$.
8. **Cross-Domain Leverage:** Improves 2D photodetectors, flexible electronics, and quantum-dot spin qubits.

---

---

### PHY-028 — Surpassing Heavy-Metal Spin Hall Angle Limits in Spin-Orbit Torque (SOT-MRAM) Switching

- **Discipline:** Physics
- **Subfield:** Spintronics & Non-Volatile Memory
- **Problem Category:** Scientific Open Problem (Quantum Material Efficiency + Endurance)
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct — Non-volatile, fast SOT-MRAM could replace power-hungry SRAM in AI last-level caches and in-memory compute crossbars
- **Evidence Quality:** High (peer-reviewed *IEEE Transactions on Magnetics* 2021 SOT Roadmap)
- **Timeline Outlook:** 2027–2032
**Priority Score:** 3.84 / 5.00 *(Cap: 3.8, Comp: 4.2, Energy: 4.5, Sci: 3.8, Auto: 2.8, Tract: 3.8, Verif: 4.2)*

#### 1. Problem Statement
Spin-Orbit Torque MRAM (SOT-MRAM) decouples read and write paths to achieve sub-nanosecond switching and $>10^{12}$ endurance, yet conventional heavy-metal spin sources (Pt, W, Ta) are limited by modest effective spin Hall angles ($\theta_{\text{SH}} \sim 0.05\text{–}0.3$) and high resistivity, requiring large write current densities ($J_c \sim 10^7\text{ A/cm}^2$) that hinder dense AI memory integration.

#### 2. Current State of Knowledge
Shao et al. (*IEEE Transactions on Magnetics*, 2021, `10.1109/TMAG.2021.3078583`) mapped the SOT roadmap, showing that topological insulators ($\text{Bi}_x\text{Te}_{1-x}$, BiSb) and Weyl/2D quantum materials can achieve $\theta_{\text{SH}} \ge 1$ via spin-momentum-locked surface states. However, topological insulators suffer from high bulk resistivity (causing shunting and Joule heating), interface intermixing at $400^\circ\text{C}$ BEOL temperatures, and need an external magnetic field to break symmetry for perpendicular MTJ switching.

#### 3. Why It Is Hard
Maximizing damping-like torque efficiency ($\xi_{\text{DL}}$) while simultaneously maintaining low electrical resistivity ($\rho_{xx} < 100\,\mu\Omega\cdot\text{cm}$), field-free deterministic perpendicular switching, and CMOS BEOL thermal stability involves competing band-structure and interfacial spin-transparency physics.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Microscopic role of orbital Hall currents, interfacial spin-memory loss, and field-free symmetry-breaking torques in chiral/antiferromagnetic heterostructures.
- **Engineering Bottleneck:** CMOS-compatible sputtering of topological/orbital-Hall layers with $400^\circ\text{C}$ thermal endurance.

#### 5. Key Literature & Primary Sources
- Shao, Q., Li, P., Liu, L., Yang, H., Fukami, S., Razavi, A., Wu, H., Wang, K., Freimuth, F., Mokrousov, Y., Stiles, M. D., Emori, S., Hoffmann, A., Åkerman, J., Roy, K., Wang, J.-P., Yang, S.-H., Garello, K., & Zhang, W. (2021). *Roadmap of Spin–Orbit Torques*. IEEE Transactions on Magnetics, 57(7), 1–39. DOI: `10.1109/TMAG.2021.3078583`

#### 6. Potential Breakthrough Paths
- Exploiting the **Orbital Hall Effect** in light metals (e.g., Ti, Cr, Mn) converted to spin torque at engineered interfaces, achieving high efficiency with low resistivity.
- Field-free perpendicular switching using lateral composition gradients, exchange bias, or out-of-plane spin polarizations from low-symmetry crystals ($\text{WTe}_2$).

#### 7. AI Impact Dimensions
1. **Capability (Cap = 7.5):** Enables massive, non-volatile on-chip weight storage directly next to AI compute units (eliminating off-chip HBM bottlenecks).
2. **Compute Efficiency (Comp = 8.5):** Sub-nanosecond write speeds approach SRAM performance at ~3–5× higher density.
3. **Energy Efficiency (Energy = 9.0):** Zero static leakage power in non-volatile caches and lower dynamic write energy.
4. **Scientific Discovery (Sci = 7.5):** Advances topological spin-orbit and orbitronic transport physics.
5. **Autonomy & Control (Auto = 5.5):** Instant-on, radiation-tolerant non-volatile memory for autonomous edge/space AI.
6. **Tractability (Tract = 7.5):** Foundry-level 300 mm SOT-MRAM pilot lines already exist.
7. **Verifiability (Verif = 8.5):** Critical switching current $J_c$, tunneling magnetoresistance (TMR), and endurance cycles are directly measurable.
8. **Cross-Domain Leverage:** Feeds into neuromorphic synapses and cryogenic superconducting-spintronic memory.

---

---

### PHY-029 — Overcoming the Skyrmion Hall Effect and Defect Pinning in Topological Racetrack Memory

- **Discipline:** Physics
- **Subfield:** Spintronics & Topological Magnetism
- **Problem Category:** Both (Topological Soliton Dynamics + Defect Pinning Physics)
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Indirect — Promises ultra-dense, low-energy neuromorphic synapses and racetrack memory for AI edge weights
- **Evidence Quality:** High (peer-reviewed *Nature Reviews Materials* 2017 Fert et al. review)
- **Timeline Outlook:** 2028–2034
**Priority Score:** 3.30 / 5.00 *(Cap: 3, Comp: 3.5, Energy: 4, Sci: 3.8, Auto: 2.2, Tract: 3, Verif: 3.8)*

#### 1. Problem Statement
Magnetic skyrmions—nanoscale topologically protected spin textures—can be driven at ultra-low current densities for high-density racetrack memory and neuromorphic computing, yet the Magnus-like **Skyrmion Hall Effect** (SkHE) deflects skyrmions into track edges where they annihilate, while atomic/grain-boundary disorder pins skyrmions and destroys deterministic timing.

#### 2. Current State of Knowledge
Fert, Reyren, & Cros (*Nature Reviews Materials*, 2017, `10.1038/natrevmats.2017.31`) laid out the skyrmion device roadmap. Antiferromagnetic or ferrimagnetic compensated skyrmions cancel the net topological Magnus force (suppressing SkHE), and thermal fluctuations can assist depinning, but achieving deterministic, gigahertz-speed, room-temperature motion of sub-10 nm skyrmions in realistic sputtered films remains elusive.

#### 3. Why It Is Hard
In polycrystalline magnetic multilayers (e.g., Pt/Co/Ir), grain-to-grain variations in magnetic anisotropy and Dzyaloshinskii-Moriya interaction (DMI) create a rugged pinning potential landscape, causing stochastic creep rather than uniform flow at low currents.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Collective dynamics of skyrmion lattices and antiferromagnetic skyrmions interacting with correlated disorder and thermal magnons.
- **Engineering Bottleneck:** Epitaxial-grade, ultra-low-pinning synthetic antiferromagnetic (SAF) racetracks with single-skyrmion electrical readout (TMR).

#### 5. Key Literature & Primary Sources
- Fert, A., Reyren, N., & Cros, V. (2017). *Magnetic skyrmions: advances in physics and potential applications*. Nature Reviews Materials, 2, 17031. DOI: `10.1038/natrevmats.2017.31`

#### 6. Potential Breakthrough Paths
- Compensated synthetic antiferromagnetic (SAF) skyrmions eliminating SkHE combined with voltage-controlled magnetic anisotropy (VCMA) gating.
- Embracing stochastic skyrmion motion for probabilistic/reservoir neuromorphic computing rather than deterministic shift registers.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 6.0):** High-density 3D racetrack storage and analog skyrmion-count synaptic weights.
2. **Compute Efficiency (Comp = 7.0):** Compact physical reservoir computing and reshuffling-free stochastic logic.
3. **Energy Efficiency (Energy = 8.0):** Ultra-low depinning currents compared to magnetic domain walls.
4. **Scientific Discovery (Sci = 7.5):** Probes topological soliton physics in disordered media.
5. **Autonomy & Control (Auto = 4.5):** Limited direct impact on control agents.
6. **Tractability (Tract = 6.0):** Requires breakthroughs in pinning-free film deposition or SAF integration.
7. **Verifiability (Verif = 7.5):** Lorentz TEM, MOKE, and Hall-effect imaging directly track skyrmion trajectories.
8. **Cross-Domain Leverage:** Connects to superconducting vortices and topological photonics.

---

---

### PHY-030 — Low-Damping Coherent Spin-Wave Propagation and Nonlinear Interference in Nanoscale Magnonic Logic

- **Discipline:** Physics
- **Subfield:** Spintronics & Magnonics
- **Problem Category:** Scientific Open Problem (Wave-Based Computing Physics)
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Indirect — Enables charge-free, Joule-heating-free wave-based inference and RF signal processing at sub-100 nm wavelengths
- **Evidence Quality:** High (peer-reviewed *Nature Physics* 2015 Chumak et al. review)
- **Timeline Outlook:** 2028–2035
**Priority Score:** 3.30 / 5.00 *(Cap: 3, Comp: 3.5, Energy: 4, Sci: 3.8, Auto: 2.2, Tract: 3, Verif: 3.8)*

#### 1. Problem Statement
Magnonics encodes information in the amplitude and phase of charge-free spin waves (magnons) with nanometer wavelengths at GHz–THz frequencies, yet metallic ferromagnets suffer high Gilbert damping ($\alpha \sim 10^{-2}$) that attenuates waves within micrometers, while ultra-low-damping insulators like YIG ($\alpha \sim 10^{-4}$) face severe nano-patterning degradation, inefficient magnon-to-charge transduction, and weak nonlinearities.

#### 2. Current State of Knowledge
Chumak et al. (*Nature Physics*, 2015, `10.1038/nphys3347`) established the magnon-spintronics paradigm, demonstrating majority gates and spin-wave multiplexers. While inverse-designed magnonic neural networks have been simulated and prototyped at micron scales, scaling to sub-100 nm exchange-dominated magnons with cascadable nonlinear gain remains an open challenge.

#### 3. Why It Is Hard
Spin-wave dispersion in thin films is anisotropic and nonlinear, while converting electrical signals to short-wavelength magnons and back via inductive antennas or Spin Hall interfaces incurs >10–20 dB insertion loss.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Controlling multi-magnon nonlinear scattering and parametric amplification at nanoscale wavelengths in confined geometries.
- **Engineering Bottleneck:** High-efficiency magnetoelectric transducers (replacing lossy inductive antennas) and nanoscale YIG/low-damping film etching.

#### 5. Key Literature & Primary Sources
- Chumak, A. V., Vasyuchka, V. I., Serga, A. A., & Hillebrands, B. (2015). *Magnon spintronics*. Nature Physics, 11, 453–461. DOI: `10.1038/nphys3347`

#### 6. Potential Breakthrough Paths
- Voltage-controlled magnetoelectric (strain/multiferroic) magnon transducers to cut transduction energy by orders of magnitude.
- Inverse-designed 2D magnonic crystals acting as passive, ultra-compact wave-interference neural layers.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 6.0):** Enables compact, GHz-THz analog wave-interference accelerators for RF/edge signal AI.
2. **Compute Efficiency (Comp = 7.0):** Wave superposition performs parallel linear/nonlinear interference in zero-charge-flow media.
3. **Energy Efficiency (Energy = 8.0):** Avoids Ohmic Joule heating during wave propagation.
4. **Scientific Discovery (Sci = 7.5):** Advances nonlinear wave physics and hybrid magnon-phonon/photon systems.
5. **Autonomy & Control (Auto = 4.5):** Limited direct impact on control software.
6. **Tractability (Tract = 6.0):** Transduction loss remains a major barrier to competitive system-level energy.
7. **Verifiability (Verif = 7.5):** Brillouin light scattering (BLS) and VNA spin-wave spectroscopy directly image wave interference.
8. **Cross-Domain Leverage:** Connects to RF filters, 6G communications, and hybrid quantum magnonics.

---

---

### PHY-031 — Reducing Kapitza Thermal Boundary Resistance Across Heterogeneous Interfaces in 3D-Stacked Chips

- **Discipline:** Physics
- **Subfield:** Nanoscale Heat Transfer & Phononics
- **Problem Category:** Both (Interfacial Phonon Physics + Bonding Engineering)
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct — Thermal bottlenecks in 3D-stacked HBM/logic AI accelerators force frequency throttling and limit vertical stacking density
- **Evidence Quality:** High (peer-reviewed *Nature Reviews Physics* 2021 Chen review and experimental TBR measurements)
- **Timeline Outlook:** 2026–2030
**Priority Score:** 3.96 / 5.00 *(Cap: 4, Comp: 4.2, Energy: 4.2, Sci: 3.8, Auto: 3, Tract: 4.2, Verif: 4.5)*

#### 1. Problem Statement
In 3D-stacked AI processors (chiplets, High Bandwidth Memory, and monolithic 3D ICs), heat must cross dozens of heterogeneous nanoscale interfaces (Cu-Cu hybrid bonds, $\text{SiO}_2$/$\text{SiCN}$ dielectrics, GaN-SiC/diamond) where acoustic and vibrational phonon-spectrum mismatches create large **Kapitza thermal boundary resistance (TBR)**, trapping heat in upper compute tiers.

#### 2. Current State of Knowledge
Chen (*Nature Reviews Physics*, 2021, `10.1038/s42254-021-00334-1`) reviewed how interfacial phonon transmission diverges from classical Acoustic/Diffuse Mismatch Models due to inelastic phonon scattering, interfacial atomic disorder, and electron-phonon coupling across metal-dielectric boundaries. Time-domain thermoreflectance (TDTR) shows that even sub-nanometer disordered interlayers can double or triple effective TBR.

#### 3. Why It Is Hard
Materials with extreme thermal conductivity (like diamond at $>2000\text{ W/m}\cdot\text{K}$) have very high Debye temperatures and stiff phonon modes that overlap poorly with softer silicon or metal modes, creating a severe interfacial phonon bottleneck precisely where heat spreading is most needed.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Role of inelastic multi-phonon processes, interfacial localized modes ("bridging modes"), and coupled electron-phonon thermalization at sub-nanometer disordered interfaces.
- **Engineering Bottleneck:** Void-free, low-temperature ($<250^\circ\text{C}$) hybrid bonding and atomic-layer interfacial phonon-matching interlayers at 300 mm wafer scale.

#### 5. Key Literature & Primary Sources
- Chen, G. (2021). *Non-Fourier phonon heat conduction at the microscale and nanoscale*. Nature Reviews Physics, 3, 555–569. DOI: `10.1038/s42254-021-00334-1`

#### 6. Potential Breakthrough Paths
- AI-guided discovery of 1–3 nm vibrational "phonon-bridge" interlayers (e.g., $\text{BN}$, $\text{SiC}$, or self-assembled monolayers) that smoothly grade acoustic impedance.
- Monolithic diamond-on-silicon/GaN integration with atomically sharp, carbide-free interfaces.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 8.0):** Unlocks taller 3D logic-on-memory stacks (e.g., 16+ HBM tiers and 3D chiplets) without thermal meltdown.
2. **Compute Efficiency (Comp = 8.5):** Prevents thermal clock throttling in dense AI training accelerators.
3. **Energy Efficiency (Energy = 8.5):** Lowers die operating temperatures, exponentially reducing transistor leakage power and chiller load.
4. **Scientific Discovery (Sci = 7.5):** Advances non-equilibrium interfacial phonon transport physics.
5. **Autonomy & Control (Auto = 6.0):** Enables tighter thermal-aware workload scheduling.
6. **Tractability (Tract = 8.5):** Immediate industrial pull from HBM and CoWoS/hybrid-bonding AI packaging.
7. **Verifiability (Verif = 9.0):** TDTR and steady-state thermal test vehicles directly measure TBR in $\text{m}^2\cdot\text{K/GW}$.
8. **Cross-Domain Leverage:** Directly benefits power electronics (GaN/SiC EVs), aerospace, and laser diodes.

---

---

### PHY-032 — Modeling Non-Fourier Ballistic and Quasiballistic Phonon Transport in Nanoscale Hotspot Dissipation

- **Discipline:** Physics
- **Subfield:** Nanoscale Heat Transfer & Phononics
- **Problem Category:** Scientific Open Problem
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct — Standard Fourier thermal models underpredict peak hotspot temperatures in sub-5 nm GAAFETs, risking premature AI chip degradation
- **Evidence Quality:** High (peer-reviewed *Nature Reviews Physics* 2021 and *PRL*/*Nature Materials* phonon-hydrodynamics studies)
- **Timeline Outlook:** 2026–2031
**Priority Score:** 3.61 / 5.00 *(Cap: 3.5, Comp: 3.8, Energy: 3.8, Sci: 4, Auto: 2.8, Tract: 3.8, Verif: 4)*

#### 1. Problem Statement
In modern sub-5 nm transistors, active channel dimensions are smaller than the mean free paths (10–1000 nm) of heat-carrying acoustic phonons, causing Fourier's law of heat conduction to break down into ballistic and quasiballistic transport; fast, predictive, full-chip-scale solvers for the spectral Phonon Boltzmann Transport Equation (BTE) remain an open computational physics challenge.

#### 2. Current State of Knowledge
Chen (*Nature Reviews Physics*, 2021, `10.1038/s42254-021-00334-1`) detailed how ballistic phonon transport around nanoscale hotspots produces effective thermal conductivities significantly lower than bulk values, elevating peak junction temperatures above Fourier predictions. While full *ab initio* phonon BTE solvers are accurate for single transistors, their 6D phase space (space $\times$ wavevector $\times$ polarization) makes them intractable for billion-transistor AI dies.

#### 3. Why It Is Hard
Phonons span orders of magnitude in frequency and mean free path, and electron-phonon non-equilibrium (hot optical phonons decaying into acoustic modes) couples electrical and thermal transport at picosecond timescales.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Reduced-order continuum-ballistic models (e.g., hydrodynamic phonon equations, fractional/non-local diffusion) that remain accurate across complex 3D transistor geometries.
- **Engineering Bottleneck:** Integrating non-Fourier thermal solvers into commercial Electronic Design Automation (EDA) floorplanning tools.

#### 5. Key Literature & Primary Sources
- Chen, G. (2021). *Non-Fourier phonon heat conduction at the microscale and nanoscale*. Nature Reviews Physics, 3, 555–569. DOI: `10.1038/s42254-021-00334-1`

#### 6. Potential Breakthrough Paths
- Physics-informed neural operators (PINOs) trained on *ab initio* phonon BTE solutions to act as fast nanoscale thermal surrogates in EDA.
- Exploiting phonon hydrodynamics ("second sound") in 2D materials (graphene, h-BN) as active lateral heat spreaders.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 7.0):** Enables aggressive 3D transistor/GAAFET floorplanning without conservative thermal guardbands.
2. **Compute Efficiency (Comp = 7.5):** Higher sustained boost clocks on AI dies.
3. **Energy Efficiency (Energy = 7.5):** Eliminates hotspot-induced thermal runaway and leakage spikes.
4. **Scientific Discovery (Sci = 8.0):** Advances non-equilibrium statistical mechanics of phonons and hydrodynamic heat flow.
5. **Autonomy & Control (Auto = 5.5):** Informs predictive thermal-throttling firmware.
6. **Tractability (Tract = 7.5):** AI surrogate models for BTE are already showing strong speedups.
7. **Verifiability (Verif = 8.0):** Nanoscale thermometry (Raman, SThM, TDTR) validates hotspot profiles.
8. **Cross-Domain Leverage:** Informs thermoelectric energy harvesting and ultrafast laser-matter interactions.

---

---

### PHY-033 — Critical Heat Flux and Flow-Instability Limits in Monolithically Embedded Two-Phase Microfluidic Cooling

- **Discipline:** Physics
- **Subfield:** Fluid Dynamics & Phase-Change Heat Transfer
- **Problem Category:** Both (Two-Phase Boiling Physics + Microfabrication Engineering)
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct — Next-generation AI GPUs exceed $100\text{–}300\text{ W/cm}^2$ average and $>1\text{ kW/cm}^2$ local flux, outstripping air and cold-plate cooling
- **Evidence Quality:** High (peer-reviewed *Nature* 2020 van Erp et al. demonstration)
- **Timeline Outlook:** 2026–2030
**Priority Score:** 4.00 / 5.00 *(Cap: 4, Comp: 4.2, Energy: 4.5, Sci: 3.5, Auto: 3.2, Tract: 4.2, Verif: 4.5)*

#### 1. Problem Statement
Monolithically embedding liquid microchannels directly into the backside of semiconductor chips eliminates thermal interface materials and achieves $>1.7\text{ kW/cm}^2$ cooling, yet scaling to **two-phase** (boiling) microfluidic cooling for even higher latent-heat extraction is limited by rapid vapor-bubble expansion, flow-reversal instabilities, and dryout at the Critical Heat Flux (CHF).

#### 2. Current State of Knowledge
van Erp et al. (*Nature*, 2020, `10.1038/s41586-020-2666-1`) demonstrated single-phase manifold microchannels etched directly into GaN-on-Si, dissipating $>1.7\text{ kW/cm}^2$ with only $0.57\text{ W/cm}^2$ pumping power. Two-phase flow boiling promises isothermal cooling at even lower pumping power, but confined microchannels ($<50\,\mu\text{m}$) suffer from explosive bubble nucleation that blocks liquid supply and triggers catastrophic local dryout.

#### 3. Why It Is Hard
In microchannels, capillary forces dominate over gravity (low Bond number), and bubble growth timescales are milliseconds; coupling compressible vapor dynamics, conjugate silicon heat conduction, and nanoscale surface wettability makes predicting CHF and two-phase instabilities notoriously difficult.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Predictive multiscale models of confined-bubble nucleation, thin-film microlayer evaporation, and CHF dryout under non-uniform AI chip hotspot profiles.
- **Engineering Bottleneck:** Leak-proof 3D manifold sealing, corrosion/fouling prevention, and integrating backside microchannels alongside backside power delivery networks (BSPDN).

#### 5. Key Literature & Primary Sources
- van Erp, R., Soleimanzadeh, R., Nela, L., Kampitsis, G., & Matioli, E. (2020). *Co-designing electronics with microfluidics for more sustainable cooling*. Nature, 585, 211–216. DOI: `10.1038/s41586-020-2666-1`

#### 6. Potential Breakthrough Paths
- Hierarchical vapor-venting porous membranes or superhydrophilic nanostructured microchannel walls that passively separate vapor and liquid pathways.
- Co-designing backside power delivery (BSPDN) and microfluidic manifolds on 300 mm silicon wafers.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 8.0):** Enables $>1000\text{ W}$ AI accelerator dies and dense 3D rack-scale packaging.
2. **Compute Efficiency (Comp = 8.5):** Allows maximum sustained clock speeds without thermal throttling.
3. **Energy Efficiency (Energy = 9.0):** Cuts data-center cooling PUE overhead (water/chiller energy) by enabling high-temperature liquid heat recovery.
4. **Scientific Discovery (Sci = 7.0):** Advances microscale multiphase fluid mechanics and phase-change physics.
5. **Autonomy & Control (Auto = 6.5):** Enables real-time dynamic flow-valve control matched to AI compute bursts.
6. **Tractability (Tract = 8.5):** Single-phase embedded microfluidics is already validated; two-phase stabilization is actively progressing.
7. **Verifiability (Verif = 9.0):** Heat flux ($\text{W/cm}^2$), pressure drop, and COP are directly measurable.
8. **Cross-Domain Leverage:** Impacts EV inverters, aerospace avionics, and concentrated photovoltaics.

---

---

### PHY-034 — Multi-Scale Gyrokinetic Turbulence Modeling from Ion to Electron Scales in Burning Fusion Plasmas

- **Discipline:** Physics
- **Subfield:** Plasma Physics & Magnetic Confinement Fusion
- **Problem Category:** Scientific Open Problem
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct — Fusion energy provides the gigawatt-scale carbon-free baseload power needed for frontier AI data centers, and AI surrogates are essential to accelerate gyrokinetic codes
- **Evidence Quality:** High (peer-reviewed *Reviews of Modern Physics* / *Nuclear Fusion* gyrokinetic literature)
- **Timeline Outlook:** 2027–2033
**Priority Score:** 3.75 / 5.00 *(Cap: 3.2, Comp: 3.8, Energy: 4.8, Sci: 4.5, Auto: 3, Tract: 3.2, Verif: 3.8)*

#### 1. Problem Statement
Heat and particle confinement in tokamaks and stellarators are governed by nonlinear plasma micro-turbulence spanning a $60\times$–$100\times$ scale separation between ion gyroradii ($\rho_i$) and electron gyroradii ($\rho_e$), alongside a $10^6\times$ timescale separation to transport equilibrium evolution; solving coupled 5D multi-scale gyrokinetic equations fast enough for reactor design and real-time control remains computationally intractable.

#### 2. Current State of Knowledge
Exascale gyrokinetic codes (e.g., GENE, CGYRO, XGC) have revealed that cross-scale coupling—where electron-scale ETG streamers interact nonlinearly with ion-scale ITG/TEM eddies—can significantly alter turbulent heat flux predictions. However, a single full-device multi-scale gyrokinetic simulation can consume millions of GPU-hours, forcing reactor designers to rely on quasi-linear reduced models (TGLF, QuaLiKiz) that lose accuracy in burning-plasma regimes with energetic alpha particles.

#### 3. Why It Is Hard
The 5D (3D space + 2D velocity) Vlasov-Maxwell gyrokinetic system is stiff, nonlinear, and exhibits strong electromagnetic and kinetic-electron effects near the tokamak edge pedestal.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Cross-scale energy cascades between ion/electron turbulence, alpha-particle-driven Alfvén eigenmodes, and edge pedestal transport physics.
- **Engineering Bottleneck:** Coupling exascale 5D gyrokinetic solvers with fast neural-operator surrogates for whole-device modeling.

#### 5. Key Literature & Primary Sources
- Garbet, X., Idomura, Y., Villard, L., & Watanabe, T. H. (2010). *Gyrokinetic simulations of turbulent transport*. Nuclear Fusion, 50(4), 043002. DOI: `10.1088/0029-5515/50/4/043002`

#### 6. Potential Breakthrough Paths
- Physics-informed neural operators and foundation models trained on curated exascale gyrokinetic databases to predict turbulent transport fluxes in milliseconds.
- Adaptive-mesh, GPU-native particle-in-cell/continuum algorithms for burning-plasma regimes (ITER, SPARC).

#### 7. AI Impact Dimensions
1. **Capability (Cap = 6.5):** Accelerates design of compact, high-gain fusion reactors (stellarators and high-field tokamaks).
2. **Compute Efficiency (Comp = 7.5):** Neural surrogates replace million-GPU-hour turbulence runs with millisecond inference.
3. **Energy Efficiency (Energy = 9.5):** Unlocks abundant, firm, zero-carbon electricity for gigawatt-scale AI compute clusters.
4. **Scientific Discovery (Sci = 9.0):** Solves multi-scale kinetic plasma turbulence.
5. **Autonomy & Control (Auto = 6.0):** Feeds fast transport predictions into real-time plasma scenario optimization.
6. **Tractability (Tract = 6.5):** Exascale datasets and neural surrogates are actively advancing, though alpha-heating regimes await burning-plasma validation.
7. **Verifiability (Verif = 7.5):** Validated against diagnostic heat-flux profiles on JET, ASDEX Upgrade, and DIII-D.
8. **Cross-Domain Leverage:** Informs astrophysical plasma turbulence (solar wind, accretion disks) and general 5D/6D PDE solvers.

---

---

### PHY-035 — Real-Time Prediction and Suppression of Edge-Localized Modes (ELMs) and Tokamak Disruptions

- **Discipline:** Physics
- **Subfield:** Plasma Physics & Autonomous Reactor Control
- **Problem Category:** Both (MHD Stability Physics + Sub-Millisecond Control Engineering)
- **Status:** Open
- **Research Maturity:** Active Frontier
- **AI Relevance:** Direct — Flagship testbed for physics-grounded deep reinforcement learning (RL) in safety-critical continuous control, and essential for commercial fusion power
- **Evidence Quality:** High (peer-reviewed *Nature* 2022 Degrave et al. RL tokamak control)
- **Timeline Outlook:** 2026–2030
**Priority Score:** 3.95 / 5.00 *(Cap: 3.5, Comp: 3.2, Energy: 4.5, Sci: 4, Auto: 4.8, Tract: 3.8, Verif: 4)*

#### 1. Problem Statement
High-confinement (H-mode) tokamak plasmas develop steep edge pressure gradients that periodically erupt as Edge-Localized Modes (ELMs) and can trigger major magnetohydrodynamic (MHD) disruptions—releasing destructive multi-megajoule heat loads onto reactor walls within milliseconds; predicting disruptions with zero false negatives and autonomously suppressing ELMs across changing reactor regimes remains unsolved.

#### 2. Current State of Knowledge
Degrave et al. (*Nature*, 2022, `10.1038/s41586-021-04301-9`) demonstrated the first deep RL agent controlling magnetic coils in real time on the TCV tokamak to sculpt diverse plasma shapes. Subsequent ML disruption predictors achieve >90% recall on single machines, yet generalizing across devices (e.g., from DIII-D/JET to ITER/SPARC without destructive training runs) and actively suppressing ELMs via Resonant Magnetic Perturbations (RMPs) or natural ELM-free regimes (QH/I-mode) remain open.

#### 3. Why It Is Hard
Disruptions arise from coupled nonlinear chains of tearing modes, vertical displacement events, and runaway-electron avalanches; reactor-grade devices cannot afford trial-and-error RL exploration that risks wall damage, requiring zero-shot sim-to-real transfer from imperfect MHD models.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Nonlinear 3D resistive MHD + kinetic physics of ELM-free pedestals and runaway-electron avalanche mitigation.
- **Engineering Bottleneck:** Sub-millisecond edge-AI inference pipelines coupled to high-voltage superconducting/copper control coils and massive gas-injection actuators.

#### 5. Key Literature & Primary Sources
- Degrave, J., Felici, F., Buchli, J., Neunert, M., Tracey, B., Carpanese, F., Ewalds, T., Hafner, R., Abdolmaleki, A., de Las Casas, D., Donner, C., Fritz, L., Galperti, C., Huber, A., Keeling, J., Tsimpoukelli, M., Kay, J., Merle, A., Moret, J.-M., Noury, S., Pesamosca, F., Pfau, D., Sauter, O., Sommariva, C., Coda, S., Duval, B., Fasoli, A., Kohli, P., Kavukcuoglu, K., Hassabis, D., & Riedmiller, M. (2022). *Magnetic control of tokamak plasmas through deep reinforcement learning*. Nature, 602, 414–419. DOI: `10.1038/s41586-021-04301-9`

#### 6. Potential Breakthrough Paths
- Safe, physics-constrained offline/model-based RL trained on differentiable 3D MHD + neural plasma simulators for zero-shot reactor transfer.
- Real-time integrated control combining RMP coils, pellet pacing, and magnetic shaping to hold plasmas in ELM-free regimes.

#### 7. AI Impact Dimensions
1. **Capability (Cap = 7.0):** Pushes safe, physics-constrained RL to millisecond continuous control of unstable nonlinear systems.
2. **Compute Efficiency (Comp = 6.5):** Requires ultra-low-latency (<100 µs) edge inference on FPGA/ASIC hardware.
3. **Energy Efficiency (Energy = 9.0):** Directly enables reliable, steady-state commercial fusion power plants for AI infrastructure.
4. **Scientific Discovery (Sci = 8.0):** Uncovers optimal non-equilibrium plasma-confinement trajectories.
5. **Autonomy & Control (Auto = 9.5):** Premier physical-world benchmark for autonomous safety-critical control under uncertainty.
6. **Tractability (Tract = 7.5):** Active collaborations across DIII-D, KSTAR, TCV, and private fusion startups.
7. **Verifiability (Verif = 8.0):** Directly measurable via disruption false-negative/false-positive rates and ELM heat-flux reduction.
8. **Cross-Domain Leverage:** Transfers to hypersonic flight control, power-grid stabilization, and industrial process control.

---

## 11. Materials Science Open Problems (`MAT-001` – `MAT-035`)

### MAT-001 — Wafer-Scale Defect-Free Single-Crystal Growth of 2D Transition Metal Dichalcogenides (TMDs)

- **Discipline:** Materials Science
- **Subfield:** Beyond-Silicon & 2D Semiconductors
- **Problem Category:** Synthesis & Crystal Growth Bottleneck
- **Status:** Active Research Frontier
- **Research Maturity:** Proof-of-Concept / Pilot Wafer Scale
- **AI Relevance:** Direct Hardware Scaling (Sub-1nm Logic & Monolithic 3D)
- **Evidence Quality:** High (Peer-reviewed *Nature Materials* 2025, *ACS Nano*, PMC-indexed studies)
- **Timeline Outlook:** 3–7 years to foundry-grade 300 mm defect targets
**Priority Score:** 4.17 / 5.00 *(Cap: 4.5, Comp: 4.5, Energy: 4, Sci: 4, Auto: 4, Tract: 4, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 9/10 — Enables sub-1nm gate-length CFET/GAA logic beyond silicon short-channel limits.
- **Compute Efficiency (Comp):** 9/10 — Eliminates grain-boundary carrier scattering, boosting drive current and wafer-wide $V_T$ uniformity.
- **Energy & Sustainability (Energy):** 8/10 — Ultra-thin body electrostatics reduce off-state leakage in dense AI accelerators.
- **Scientific Discovery (Sci):** 8/10 — Advances 2D liquid-to-solid crystallization physics (2D Czochralski).
- **Automation & Manufacturing (Auto):** 8/10 — Essential for 99%+ die yield across 300 mm automated CMOS fabs.
- **Tractability (Tract):** 8/10 — Recent 2D Czochralski and miscut-sapphire epitaxy show clear pathways.
- **Verifiability (Verif):** 8/10 — Quantifiable via defect density ($\text{cm}^{-2}$), carrier mobility, and FET array yield.
- **Cross-Domain Leverage:** Unlocks monolithic 3D BEOL logic-on-memory integration for AI.

1. **Problem Statement & Core Bottleneck:** Growing continuous, wafer-scale single-crystal 2D TMDs (e.g., $\text{MoS}_2$, $\text{WSe}_2$) with defect densities low enough for VLSI logic ($<10^{10}\text{ cm}^{-2}$ vacancies and zero grain boundaries) remains unresolved at 300 mm foundry scale.
2. **Why It Matters for AI Progress:** Silicon channels suffer severe mobility degradation below ~3 nm thickness due to surface-roughness scattering. Monolayer TMDs maintain high mobility at sub-1 nm body thickness, enabling continued transistor density scaling for AI compute.
3. **Current State of Knowledge & Key Literature:** Conventional CVD merges unidirectionally aligned domains on miscut sapphire, reaching 98–99% domain alignment but retaining stitching seams. In 2025, *Nature Materials* reported a "Two-Dimensional Czochralski" liquid-to-solid crystallization method using a eutectic $\text{Na}_2\text{Mo}_2\text{O}_7$ intermediate liquid film prior to sulfurization, achieving ultrafast lateral crystallization ($\sim 75\text{ }\mu\text{m s}^{-1}$), grain-boundary-free cm-scale domains, defect density $\sim 2.9 \times 10^{12}\text{ cm}^{-2}$, mobility $\sim 105.4\text{ cm}^2\text{ V}^{-1}\text{ s}^{-1}$, and $\sim 96\%$ FET array yield.
4. **Root Causes & Failure Modes:** Multi-domain coalescence introduces translational lattice mismatches and anti-parallel twin boundaries; chalcogen (S, Se) vacancies form thermodynamically during high-temperature vapor-phase growth; substrate step edges and thermal expansion mismatches induce local strain.
5. **Competing Approaches & Trade-Offs:** Miscut-sapphire vapor epitaxy (high alignment, residual stitching defects) vs. 2D Czochralski liquid-mediated growth (grain-boundary-free, potential alkali-metal contamination risk in CMOS fabs) vs. MOCVD (wafer-scale uniformity, smaller grain size and higher carbon/vacancy defects).
6. **Tractability & What Would Unlock Progress:** Alkali-free eutectic liquid precursors compatible with silicon CMOS contamination rules, combined with in-situ chalcogen-vacancy healing and low-temperature ($<450^\circ\text{C}$) direct growth on BEOL wafers.
7. **Verification, Benchmarks & Falsifiability:** Wafer-scale STEM/STM vacancy mapping, Raman/PL spatial uniformity, and $>10,000$-transistor array benchmarks measuring $V_T$ standard deviation ($\sigma_{V_T} < 20\text{ mV}$) and yield $>99\%$.
8. **Cross-Disciplinary Dependencies:** Depends on ALD high-k dielectrics (`MAT-003`), semimetal contacts (`MAT-002`), and atomic-scale transfer/BEOL integration.
9. **Key References:**
   - Two-Dimensional Czochralski growth of single-crystal $\text{MoS}_2$, *Nature Materials* (2025), PMC/NIH-indexed summary via [PubMed Central](https://pubmed.ncbi.nlm.nih.gov/).
   - Wafer-scale single-crystal $\text{MoS}_2$ epitaxy on miscut sapphire, *Nature Nanotechnology* / *ACS Nano* (2021–2024).

---

---

### MAT-002 — Contact Resistance & Fermi-Level Pinning at 2D Semiconductor / Metal Interfaces

- **Discipline:** Materials Science
- **Subfield:** Beyond-Silicon & 2D Semiconductors
- **Problem Category:** Interfacial Electronic Transport
- **Status:** Active Research Frontier
- **Research Maturity:** Lab Demonstration / Early Integration
- **AI Relevance:** Direct Hardware Scaling & Energy Efficiency
- **Evidence Quality:** High (Peer-reviewed *Nature* 2021, *ACS Nano* 2024)
- **Timeline Outlook:** 2–5 years for CMOS-thermal-budget-compliant p- and n-type contacts
**Priority Score:** 4.17 / 5.00 *(Cap: 4.5, Comp: 4.5, Energy: 4, Sci: 4, Auto: 4, Tract: 4, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 9/10 — Contact resistance ($R_c$) dominates total on-resistance in sub-10nm 2D FETs.
- **Compute Efficiency (Comp):** 9/10 — Lowering $R_c$ toward the quantum limit directly boosts clock frequency and $I_{on}/I_{off}$.
- **Energy & Sustainability (Energy):** 8/10 — Reduces parasitic $I^2R$ contact heating in dense 3D AI chips.
- **Scientific Discovery (Sci):** 8/10 — Probes metal-induced gap states (MIGS) and van der Waals interlayer charge transfer.
- **Automation & Manufacturing (Auto):** 8/10 — Requires BEOL-stable ($>400^\circ\text{C}$) metallization compatible with standard fab tools.
- **Tractability (Tract):** 8/10 — Bi/Sb semimetal contacts broke the n-type IRDS barrier; p-type remains harder.
- **Verifiability (Verif):** 8/10 — Transfer length method (TLM) extraction of $R_c$ ($\Omega\cdot\mu\text{m}$).
- **Cross-Domain Leverage:** Critical for both 2D logic and 2D-channel memory selectors.

1. **Problem Statement & Core Bottleneck:** Traditional 3D metals (Au, Ti) deposited on 2D TMDs induce metal-induced gap states (MIGS) and chemical damage, pinning the Fermi level mid-gap and creating high Schottky barriers. While semimetals (Bi, Sb) achieve low n-type $R_c$, they suffer from low melting points (Bi $\sim 271^\circ\text{C}$) incompatible with BEOL thermal budgets ($400^\circ\text{C}$) and fail to solve p-type contact resistance.
2. **Why It Matters for AI Progress:** Without $R_c < 100\text{ }\Omega\cdot\mu\text{m}$ for both n-FETs and p-FETs, 2D CMOS transistors cannot deliver higher drive current than silicon FinFETs/GAAFETs, stalling post-silicon AI compute scaling.
3. **Current State of Knowledge & Key Literature:** Shen et al. (*Nature*, 2021) demonstrated Bi semimetal contacts on monolayer $\text{MoS}_2$ achieving $R_c \sim 123\text{ }\Omega\cdot\mu\text{m}$ by suppressing MIGS via low density of states and van der Waals bonding; Sb contacts pushed n-type $R_c$ down to $\sim 42\text{ }\Omega\cdot\mu\text{m}$. Follow-up 2023–2024 studies (*ACS Nano*, *Nature Electronics*) combined contact-front/contact-end TLM with self-consistent modeling on $\text{MoSe}_2$/$\text{MoS}_2$ and explored reverse-sputtering and 1D edge contacts.
4. **Root Causes & Failure Modes:** High-energy metal atom bombardment damages the 2D lattice; strong orbital hybridization creates MIGS; low-melting-point semimetals diffuse or dewet during standard $400^\circ\text{C}$ forming-gas anneals.
5. **Competing Approaches & Trade-Offs:** Bi/Sb semimetal vdW contacts (ultra-low n-type $R_c$, poor thermal stability) vs. 1D edge contacts (scalable, difficult to etch cleanly) vs. high-work-function vdW metals/interlayers like $\text{PtSe}_2$ or $\text{NbS}_2$ for p-type (better thermal stability, higher contact resistance).
6. **Tractability & What Would Unlock Progress:** Discovery of refractory semimetals or metallic 2D/intermetallic compounds with low DOS near $E_F$, melting points $>600^\circ\text{C}$, and aligned work functions for both conduction and valence bands.
7. **Verification, Benchmarks & Falsifiability:** Four-probe TLM measurements across channel lengths down to 10 nm after $400^\circ\text{C}$ thermal cycling, targeting $R_c < 50\text{ }\Omega\cdot\mu\text{m}$ for both n- and p-type.
8. **Cross-Disciplinary Dependencies:** Coupled with 2D p-type doping (`MAT-004`) and damage-free ALE (`MAT-033`).
9. **Key References:**
   - Shen et al., "Ultralow contact resistance between semimetal and monolayer semiconductor," *Nature* 593, 211–217 (2021).
   - Recent Bi/Sb contact-end modeling and reverse-sputtering studies, *ACS Nano* / *Nature Electronics* (2023–2024).

---

---

### MAT-003 — High-$\kappa$ Gate Dielectric Integration & Interface Trap Suppression ($D_{it}$) on 2D Channels

- **Discipline:** Materials Science
- **Subfield:** Beyond-Silicon & 2D Semiconductors
- **Problem Category:** Dielectric / Semiconductor Interface
- **Status:** Active Research Frontier
- **Research Maturity:** Lab Demonstration
- **AI Relevance:** Direct Hardware Scaling & Reliability
- **Evidence Quality:** High (Peer-reviewed *Nature Electronics*, *Nature Materials* 2022–2024)
- **Timeline Outlook:** 3–6 years to sub-0.5 nm EOT with $D_{it} < 10^{11}\text{ cm}^{-2}\text{ eV}^{-1}$
**Priority Score:** 4.10 / 5.00 *(Cap: 4.5, Comp: 4, Energy: 4, Sci: 4, Auto: 4, Tract: 4, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 9/10 — Required for sub-1nm Equivalent Oxide Thickness (EOT) electrostatic gate control.
- **Compute Efficiency (Comp):** 8/10 — Suppressing $D_{it}$ eliminates hysteresis and restores near-ideal 60 mV/dec subthreshold swing.
- **Energy & Sustainability (Energy):** 8/10 — Enables lower supply voltage ($V_{DD} < 0.6\text{ V}$) without gate leakage.
- **Scientific Discovery (Sci):** 8/10 — Advances vdW-layered high-$\kappa$ dielectrics and molecular seeding chemistry.
- **Automation & Manufacturing (Auto):** 8/10 — Needs conformal ALD nucleation on inert basal planes in 300 mm tools.
- **Tractability (Tract):** 8/10 — Molecular seeding ($\text{Sb}_2\text{O}_3$) and perovskite/layered vdW oxides show strong progress.
- **Verifiability (Verif):** 8/10 — Multi-frequency $C$-$V$ and conductance spectroscopy for $D_{it}$ and EOT extraction.
- **Cross-Domain Leverage:** Applies to 2D logic, FeFETs, and 2D-channel memory.

1. **Problem Statement & Core Bottleneck:** Pristine 2D TMD basal planes lack surface dangling bonds, preventing uniform nucleation of standard Atomic Layer Deposition (ALD) high-$\kappa$ oxides ($\text{HfO}_2$, $\text{Al}_2\text{O}_3$). Direct deposition yields pinholes, high interface trap density ($D_{it}$), $C$-$V$ hysteresis, and mobility degradation.
2. **Why It Matters for AI Progress:** Aggressive AI transistor scaling requires EOT $< 0.5\text{ nm}$ with low gate leakage and zero threshold-voltage drift; interface traps cause bias-temperature instability (BTI) that degrades AI accelerator reliability.
3. **Current State of Knowledge & Key Literature:** 2022–2024 studies in *Nature* and *Nature Electronics* demonstrated two main paths: (1) non-destructive inorganic molecular crystal seeding layers (e.g., $\text{Sb}_2\text{O}_3$) enabling uniform ultrathin ALD $\text{HfO}_2$ on $\text{MoS}_2$/$\text{WSe}_2$; and (2) single-crystalline van der Waals layered high-$\kappa$ dielectrics and perovskite membranes (e.g., $\text{SrTiO}_3$) integrated via clean vdW gaps, achieving low $D_{it}$ and steep subthreshold swing.
4. **Root Causes & Failure Modes:** Chemically inert 2D surfaces force island-like Volmer-Weber ALD growth; plasma-enhanced ALD damages the top chalcogen layer; remote phonon scattering and hydroxyl/carbon residues in disordered high-$\kappa$ films create slow border traps.
5. **Competing Approaches & Trade-Offs:** Molecular seeding + ALD (CMOS-compatible, adds ~0.3–0.5 nm to EOT) vs. crystalline vdW/perovskite oxide transfer (ultralow $D_{it}$, difficult to scale to 300 mm monolithic GAA/CFET).
6. **Tractability & What Would Unlock Progress:** Sub-monolayer, high-$\kappa$ self-limiting nucleation chemistry or direct epitaxial growth of layered high-$\kappa$ dielectrics ($\kappa > 20$) at $<400^\circ\text{C}$.
7. **Verification, Benchmarks & Falsifiability:** Subthreshold swing $< 65\text{ mV/dec}$, hysteresis $< 10\text{ mV}$, $D_{it} < 10^{11}\text{ cm}^{-2}\text{ eV}^{-1}$ at EOT $< 0.6\text{ nm}$ across 10-year BTI stress projections.
8. **Cross-Disciplinary Dependencies:** Intersects with AS-ALD (`MAT-031`) and 2D wafer growth (`MAT-001`).
9. **Key References:**
   - Single-crystalline high-$\kappa$ perovskite and vdW-layered dielectric integration on 2D channels, *Nature* / *Nature Electronics* (2022–2024).
   - Molecular crystal ($\text{Sb}_2\text{O}_3$) seeding for ultrathin high-$\kappa$ ALD on $\text{MoS}_2$, *Nature Electronics* / *Nature* (2023).

---

---

### MAT-004 — Controllable, Thermally Stable p-Type Doping in 2D Semiconductors for CMOS Logic

- **Discipline:** Materials Science
- **Subfield:** Beyond-Silicon & 2D Semiconductors
- **Problem Category:** Doping & Complementary Integration
- **Status:** Active Research Frontier
- **Research Maturity:** Lab Demonstration
- **AI Relevance:** Direct Hardware Scaling (2D CFET/CMOS)
- **Evidence Quality:** High (Peer-reviewed *Nature Electronics*, *Nature Communications* 2024–2025)
- **Timeline Outlook:** 3–6 years for foundry-stable CMOS inverter parity
**Priority Score:** 3.95 / 5.00 *(Cap: 4, Comp: 4, Energy: 4, Sci: 4, Auto: 4, Tract: 3.5, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 8/10 — True CMOS requires matched n-FET and p-FET performance; p-type 2D FETs lag n-type.
- **Compute Efficiency (Comp):** 8/10 — Balanced p/n drive currents enable high noise margins and fast CMOS switching.
- **Energy & Sustainability (Energy):** 8/10 — Eliminates static power loss in complementary 2D logic.
- **Scientific Discovery (Sci):** 8/10 — Advances substitutional doping and controlled surface charge-transfer physics in 2D lattices.
- **Automation & Manufacturing (Auto):** 8/10 — Requires spatially selective n/p patterning on a single wafer.
- **Tractability (Tract):** 7/10 — Recent 2024–2025 substitutional and oxidation methods show promising gains.
- **Verifiability (Verif):** 8/10 — Hole density ($10^{11}\text{–}10^{13}\text{ cm}^{-2}$), Hall mobility, and CMOS inverter voltage gain.
- **Cross-Domain Leverage:** Essential for 2D CFETs stacking p-on-n or n-on-p channels.

1. **Problem Statement & Core Bottleneck:** Achieving spatially selective, thermally stable, and damage-free p-type doping in monolayer 2D TMDs (e.g., $\text{WSe}_2$, $\text{MoTe}_2$) without degrading carrier mobility or drifting under BEOL thermal/bias stress remains an open manufacturing challenge.
2. **Why It Matters for AI Progress:** AI logic accelerators rely on CMOS inverters and SRAM cells; without high-performance, air- and thermally-stable p-type 2D transistors matching n-type $\text{MoS}_2$, 2D semiconductors cannot replace silicon in logic.
3. **Current State of Knowledge & Key Literature:** 2024 studies in *Nature Communications* and *Nature Electronics* demonstrated wafer-scale substitutional doping on $2\text{H-MoTe}_2$ for single-step p/n CMOS inverter arrays and layer-thickness-controlled p-type FETs. 2025 work refined low-temperature surface oxidation/nitric oxide doping on $\text{WSe}_2$ to tune hole densities ($10^{11}\text{–}10^{12}\text{ cm}^{-2}$) without mobility collapse.
4. **Root Causes & Failure Modes:** Ion implantation destroys 1-atom-thick 2D lattices; surface charge-transfer dopants desorb at $>200^\circ\text{C}$ or degrade in air; substitutional dopants (e.g., Nb, V) often introduce deep-level scattering centers or phase transitions.
5. **Competing Approaches & Trade-Offs:** Substitutional metal doping during CVD (thermally stable, risks mobility scattering and spatial patterning complexity) vs. surface/interlayer oxide charge transfer (high mobility, sensitive to thermal budget and encapsulation).
6. **Tractability & What Would Unlock Progress:** Atomic-layer substitutional doping with shallow acceptor levels combined with hermetic high-$\kappa$ encapsulation (`MAT-003`) to lock surface dipoles.
7. **Verification, Benchmarks & Falsifiability:** Symmetric n/p CMOS inverter gain $>50\text{ V/V}$, hole mobility $>50\text{ cm}^2\text{ V}^{-1}\text{ s}^{-1}$, and $<5\%$ threshold shift after $400^\circ\text{C}$ annealing.
8. **Cross-Disciplinary Dependencies:** Directly coupled with 2D p-type contact resistance (`MAT-002`) and high-$\kappa$ encapsulation (`MAT-003`).
9. **Key References:**
   - Spatially selective substitutional doping of 2D $2\text{H-MoTe}_2$ for CMOS inverters, *Nature Communications* (2024).
   - High-performance p-type 2D FETs and controllable surface oxidation doping on $\text{WSe}_2$, *Nature Electronics* / *ACS* (2024–2025).

---

---

### MAT-005 — Sub-10nm Contacted Gate Pitch & >99.9999% Semiconducting Purity in Aligned Carbon Nanotube (ACNT) Arrays

- **Discipline:** Materials Science
- **Subfield:** Beyond-Silicon & 1D Nanomaterials
- **Problem Category:** Purity, Alignment & Pitch Scaling
- **Status:** Active Research Frontier
- **Research Maturity:** Lab-to-Fab Transition (Sub-10nm CGP Demonstrations)
- **AI Relevance:** Direct Hardware Scaling (Post-Silicon Logic & SRAM)
- **Evidence Quality:** High (Peer-reviewed *Science* 2020, *Nature Electronics* 2023)
- **Timeline Outlook:** 4–8 years for VLSI-grade wafer uniformity
**Priority Score:** 3.95 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 4, Sci: 3.5, Auto: 4, Tract: 3.5, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 8/10 — 1D ballistic transport enables sub-5nm gate lengths with superior electrostatics.
- **Compute Efficiency (Comp):** 9/10 — High carrier velocity and low capacitance offer major energy-delay product gains.
- **Energy & Sustainability (Energy):** 8/10 — Low-temperature BEOL fabrication enables monolithic 3D compute-on-memory.
- **Scientific Discovery (Sci):** 7/10 — Solution-phase sorting and dimension-limited self-alignment physics.
- **Automation & Manufacturing (Auto):** 8/10 — Even 1 ppm metallic CNT contamination causes fatal shorts in billion-transistor chips.
- **Tractability (Tract):** 7/10 — $>99.9999\%$ purity achieved, but uniform pitch/diameter at 300 mm remains hard.
- **Verifiability (Verif):** 8/10 — Raman/optical purity assays, linear density ($\text{CNTs}/\mu\text{m}$), and SRAM yield.
- **Cross-Domain Leverage:** Enables monolithic 3D CNT logic + RRAM/DRAM AI accelerators.

1. **Problem Statement & Core Bottleneck:** Scaling aligned carbon nanotube (ACNT) arrays to sub-10nm contacted gate pitch (CGP) while maintaining $>99.99999\%$ semiconducting purity (less than 1 metallic CNT per $10^7$ tubes), uniform diameter ($1.4 \pm 0.1\text{ nm}$), and exact linear density ($125\text{–}250\text{ CNTs}/\mu\text{m}$) without bundling or empty gaps.
2. **Why It Matters for AI Progress:** ACNT FETs offer ~2–3x energy-delay product improvement over silicon at sub-5nm nodes and can be deposited at $<400^\circ\text{C}$ for monolithic 3D integration of compute directly atop memory.
3. **Current State of Knowledge & Key Literature:** Liu et al. (*Science*, 2020) achieved $>99.9999\%$ s-CNT purity with 125–250 CNTs/$\mu\text{m}$ via dimension-limited self-alignment. In 2023, *Nature Electronics* demonstrated top-gated ACNT FETs and SRAM cells scaled to sub-10nm CGP, outperforming equivalent silicon node geometries.
4. **Root Causes & Failure Modes:** Trace metallic CNTs create source-drain short circuits; polymer wrapping residues from sorting degrade contact resistance and trap charges; Poisson variations in nanotube spacing cause wide threshold-voltage ($V_T$) distributions.
5. **Competing Approaches & Trade-Offs:** Solution-sorted ACNT self-alignment (high purity, polymer residue and diameter variation) vs. direct chirality-controlled CVD growth (clean surface, insufficient semiconducting purity).
6. **Tractability & What Would Unlock Progress:** Sub-ppm metallic CNT selective breakdown/etching at wafer scale, residue-free removable conjugated polymers, and deterministic pitch-templated placement.
7. **Verification, Benchmarks & Falsifiability:** Million-transistor ring-oscillator and 6T SRAM array yield $>99.9\%$ at CGP $< 12\text{ nm}$ with $I_{on}/I_{off} > 10^5$.
8. **Cross-Disciplinary Dependencies:** Relies on high-$\kappa$ ALD (`MAT-003`) and BEOL interconnect scaling (`MAT-007`).
9. **Key References:**
   - Liu et al., "Aligned, high-density semiconducting carbon nanotube arrays for high-performance electronics," *Science* 368, 850–856 (2020).
   - Sub-10nm contacted gate pitch ACNT FETs and SRAM, *Nature Electronics* (2023).

---

---

### MAT-006 — Ultra-Wide Bandgap Semiconductors ($\beta$-$\text{Ga}_2\text{O}_3$ p-Type Doping & Single-Crystal Diamond Heteroepitaxy) for AI Power Delivery

- **Discipline:** Materials Science
- **Subfield:** Ultra-Wide Bandgap (UWBG) Semiconductors
- **Problem Category:** Doping Asymmetry & Heteroepitaxial Defects
- **Status:** Active Research Frontier
- **Research Maturity:** Lab Demonstration / 2–3 Inch Heteroepitaxy
- **AI Relevance:** Data Center Power Conversion & Efficiency
- **Evidence Quality:** High (Peer-reviewed *ACS*, *Nature*-family, *MDPI* 2022–2025)
- **Timeline Outlook:** 5–10 years for commercial UWBG power switches
**Priority Score:** 3.68 / 5.00 *(Cap: 3, Comp: 3.5, Energy: 4.5, Sci: 4, Auto: 3.5, Tract: 3.5, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 6/10 — Indirectly enables higher power density racks (>100 kW/rack) for AI clusters.
- **Compute Efficiency (Comp):** 7/10 — Reduces power-conversion losses from grid to GPU voltage regulators.
- **Energy & Sustainability (Energy):** 9/10 — Ultra-low switching/conduction losses cut data-center power waste.
- **Scientific Discovery (Sci):** 8/10 — Solves deep-acceptor self-trapping in oxides and Ir-buffered diamond epitaxy.
- **Automation & Manufacturing (Auto):** 7/10 — Needs 4–6 inch crack-free wafers for power-device fabs.
- **Tractability (Tract):** 7/10 — Recent 2025 in-situ N-doped $\text{Ga}_2\text{O}_3$ and 2–3 inch Ir/diamond show momentum.
- **Verifiability (Verif):** 8/10 — Hall hole mobility/concentration, dislocation density, and Baliga's Figure of Merit.
- **Cross-Domain Leverage:** Also serves as thermal spreader (`MAT-026`) and high-voltage grid electronics.

1. **Problem Statement & Core Bottleneck:** Ultra-wide bandgap semiconductors needed for next-generation high-voltage, high-efficiency power conversion face fundamental material walls: $\beta$-$\text{Ga}_2\text{O}_3$ (~4.8 eV) suffers from hole self-trapping and deep acceptor ionization preventing reliable intrinsic p-type conductivity, while single-crystal diamond (~5.5 eV) lacks large native wafers and suffers high dislocation density and cracking during heteroepitaxy on Ir-buffered substrates.
2. **Why It Matters for AI Progress:** Hyperscale AI data centers require multi-megawatt, high-voltage DC-DC conversion; UWBG power switches drastically reduce conversion losses and cooling overhead compared to Si and SiC.
3. **Current State of Knowledge & Key Literature:** Recent 2025 work demonstrated *in situ* nitrogen doping in MOCVD $\beta$-$\text{Ga}_2\text{O}_3$ using $\text{N}_2\text{O}$, achieving hole concentrations $\sim 1.04 \times 10^{18}\text{ cm}^{-3}$ with activation energy $\sim 0.168\text{ eV}$, alongside Zn-complex and $\text{NiO}_x/\beta\text{-Ga}_2\text{O}_3$ heterojunction workarounds. For diamond, MPCVD heteroepitaxy on Ir/oxide/Si substrates has progressed toward 2–3 inch crack-free wafers, though dislocation densities remain $>10^7\text{ cm}^{-2}$.
4. **Root Causes & Failure Modes:** Oxygen-2p-derived flat valence bands in $\beta$-$\text{Ga}_2\text{O}_3$ localize holes (small polarons); large lattice and CTE mismatch between diamond and Ir/Si causes bowing, cracking, and threading dislocations.
5. **Competing Approaches & Trade-Offs:** $\text{NiO}_x/\beta\text{-Ga}_2\text{O}_3$ heterojunctions (bypasses p-doping, interfacial recombination limits avalanche capability) vs. bulk N/Zn co-doping (true homojunction, low hole mobility) vs. GaN-on-Si (commercial at 650V, lower Baliga FOM than diamond/$\text{Ga}_2\text{O}_3$).
6. **Tractability & What Would Unlock Progress:** Strain-engineered compliant buffer layers for 4-inch diamond heteroepitaxy and shallow-acceptor defect complexes in $\beta$-$\text{Ga}_2\text{O}_3$ with hole mobility $>10\text{ cm}^2\text{ V}^{-1}\text{ s}^{-1}$.
7. **Verification, Benchmarks & Falsifiability:** Temperature-dependent Hall effect confirming stable p-type conduction without compensation, and breakdown voltage $>3\text{ kV}$ with specific on-resistance $<1\text{ m}\Omega\cdot\text{cm}^2$.
8. **Cross-Disciplinary Dependencies:** Shares thermal integration challenges with GaN-on-diamond (`MAT-026`).
9. **Key References:**
   - *In situ* nitrogen doping for p-type $\beta$-$\text{Ga}_2\text{O}_3$ via MOCVD, *ACS* / *Nature*-indexed literature (2025).
   - Heteroepitaxial single-crystal diamond wafer scaling on Ir-buffered substrates, *MDPI* / *Materials Science* reviews (2022–2024).

---

---

### MAT-007 — Copper Resistivity Collapse & Electromigration at Sub-10nm BEOL Interconnect Pitches

- **Discipline:** Materials Science
- **Subfield:** Interconnects & Back-End-of-Line (BEOL)
- **Problem Category:** Nanoscale Electron Transport & Reliability
- **Status:** Critical Industry Bottleneck
- **Research Maturity:** Production Limit Reached (<20 nm pitch)
- **AI Relevance:** Direct Compute & Memory Bandwidth Scaling
- **Evidence Quality:** High (IEEE IEDM, IITC, imec 2021–2024)
- **Timeline Outlook:** 2–5 years for full replacement in critical M0–M2 layers
**Priority Score:** 4.35 / 5.00 *(Cap: 4.5, Comp: 4.5, Energy: 4.5, Sci: 3.5, Auto: 4.5, Tract: 4.5, Verif: 4.5)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 9/10 — Interconnect $RC$ delay now dominates transistor gate delay in AI chips.
- **Compute Efficiency (Comp):** 9/10 — High line resistance degrades clock speed and signal integrity.
- **Energy & Sustainability (Energy):** 9/10 — Interconnect Joule heating and charging consume >30–50% of dynamic chip power.
- **Scientific Discovery (Sci):** 7/10 — Well-understood scattering physics; materials replacement is the challenge.
- **Automation & Manufacturing (Auto):** 9/10 — Dual-damascene Cu fill fails at high aspect ratios below 10 nm.
- **Tractability (Tract):** 9/10 — Ru, Mo, and intermetallics are actively entering pilot lines.
- **Verifiability (Verif):** 9/10 — Standardized line resistance ($\Omega/\mu\text{m}$) and electromigration MTTF tests.
- **Cross-Domain Leverage:** Impacts all logic, SRAM, and HBM/3D-NAND word-lines.

1. **Problem Statement & Core Bottleneck:** Below ~10–15 nm linewidths, copper's effective electrical resistivity skyrockets exponentially above its $1.7\text{ }\mu\Omega\cdot\text{cm}$ bulk value, while electromigration (EM) voiding accelerates under high AI current densities.
2. **Why It Matters for AI Progress:** Dense AI accelerators (GPUs, TPUs, wafer-scale engines) are severely $RC$-delay and power-delivery limited by lower-level BEOL metal layers (M0–M2).
3. **Current State of Knowledge & Key Literature:** IEEE IEDM and IITC publications (2021–2024) quantify two coupled mechanisms: Cu's long electron mean free path ($\lambda \approx 40\text{ nm}$) causes severe surface and grain-boundary scattering below 10 nm, and mandatory TaN/Ta diffusion barriers consume a growing fraction of the trench cross-section. Alternatives like Ru, Mo, and binary intermetallics ($\text{Al}_3\text{Sc}$, $\text{CuAl}$) are being benchmarked.
4. **Root Causes & Failure Modes:** Electron mean-free-path confinement ($\text{width} < \lambda$), high-resistivity TaN liners, void nucleation at Cu/cap interfaces under electromigration, and pinch-off voids during damascene electroplating.
5. **Competing Approaches & Trade-Offs:** Ruthenium (barrier-free, short $\lambda$, higher bulk resistivity than Cu) vs. Molybdenum (low $RA$ contact resistance, higher etch complexity) vs. ordered intermetallics/topological semimetals (lowest theoretical sub-10nm resistivity, immature etching/deposition).
6. **Tractability & What Would Unlock Progress:** Discovery of low-resistivity, barrier-free topological or intermetallic conductors with $\lambda < 5\text{ nm}$ and CMOS-compatible dry/wet etch chemistries.
7. **Verification, Benchmarks & Falsifiability:** Effective resistivity $< 10\text{ }\mu\Omega\cdot\text{cm}$ at 10 nm CD and electromigration lifetime $>10$ years at $>2\text{ MA/cm}^2$.
8. **Cross-Disciplinary Dependencies:** Directly linked to subtractive Ru/Mo integration (`MAT-008`) and ultra-low-k dielectrics (`MAT-011`).
9. **Key References:**
   - imec & IEEE IEDM/IITC interconnect scaling papers on Cu resistivity collapse and Ru/Mo/intermetallics (2021–2024).

---

---

### MAT-008 — Subtractive Etch & Airgap Dielectric Reliability for Ruthenium (Ru) and Molybdenum (Mo) Interconnects

- **Discipline:** Materials Science
- **Subfield:** Interconnects & Back-End-of-Line (BEOL)
- **Problem Category:** Metallization & Capacitance Reduction
- **Status:** Active Industry Transition
- **Research Maturity:** Pilot Line / IEDM 2024 Demonstrations
- **AI Relevance:** Direct Compute Speed & Power Efficiency
- **Evidence Quality:** High (Intel IEDM 2024, imec 2023–2024)
- **Timeline Outlook:** 1–3 years for sub-25nm pitch production
**Priority Score:** 4.15 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 4.5, Sci: 3.5, Auto: 4.5, Tract: 4, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 8/10 — Enables sub-20nm metal pitch scaling without dual-damascene fill voids.
- **Compute Efficiency (Comp):** 9/10 — Cuts $RC$ delay via lower line resistance and airgap capacitance reduction.
- **Energy & Sustainability (Energy):** 9/10 — 25% capacitance reduction directly lowers dynamic switching energy ($CV^2f$).
- **Scientific Discovery (Sci):** 7/10 — Focuses on Ru/Mo plasma etch selectivity and dielectric pinch-off control.
- **Automation & Manufacturing (Auto):** 9/10 — Eliminates CMP dishing and damascene barrier-liner complexity.
- **Tractability (Tract):** 8/10 — Intel demonstrated subtractive Ru + airgaps at IEDM 2024.
- **Verifiability (Verif):** 8/10 — Line-to-line capacitance, $RC$ product, and TDDB breakdown benchmarks.
- **Cross-Domain Leverage:** Mo also replaces W in 3D NAND word-lines and DRAM bit-lines.

1. **Problem Statement & Core Bottleneck:** Transitioning from Cu dual-damascene to subtractive/semi-damascene Ruthenium (Ru) and Molybdenum (Mo) requires damage-free, vertical-sidewall dry etching without volatile toxic byproducts (e.g., $\text{RuO}_4$) and uniform, mechanically stable airgap formation between tight-pitch lines.
2. **Why It Matters for AI Progress:** Reducing both $R$ and $C$ in tight-pitch BEOL layers directly lowers AI accelerator power consumption and boosts clock speeds.
3. **Current State of Knowledge & Key Literature:** At IEEE IEDM 2024, Intel Foundry demonstrated a subtractive Ru process combined with airgaps for sub-25nm pitches, bypassing dual-damascene limits and achieving up to 25% line-to-line capacitance reduction. imec has similarly advanced Ru semi-damascene direct metal etch flows for $<20\text{ nm}$ pitches, while Mo is being adopted for high-aspect-ratio contacts and word-lines.
4. **Root Causes & Failure Modes:** Non-uniform airgap pinch-off leads to moisture ingress or dielectric breakdown; Ru etch residues cause line-to-line leakage; thermal stress in un-supported airgap stacks causes mechanical collapse during packaging.
5. **Competing Approaches & Trade-Offs:** Subtractive Ru + airgaps (25% lower $C$, mechanical fragility) vs. semi-damascene Ru with ultra-low-k gap-fill (better mechanical support, higher $C$) vs. Mo damascene (simpler CMP, higher bulk resistivity than Cu at larger pitches).
6. **Tractability & What Would Unlock Progress:** Atomic-layer-precision Ru/Mo etch chemistries with zero sidewall taper and self-sealing hermetic airgap capping layers.
7. **Verification, Benchmarks & Falsifiability:** Time-Dependent Dielectric Breakdown (TDDB) > 10 years under 25% capacitance reduction and $<1\%$ line-width roughness across 300 mm wafers.
8. **Cross-Disciplinary Dependencies:** Coupled with ALE (`MAT-033`) and porous ultra-low-k dielectrics (`MAT-011`).
9. **Key References:**
   - Intel Foundry, Subtractive Ruthenium with Airgaps for sub-25nm pitch interconnects, *IEEE IEDM* (2024).
   - imec, Ruthenium semi-damascene integration for sub-20nm pitches, *IEEE IITC/IEDM* (2023–2024).

---

---

### MAT-009 — Cu-Cu Hybrid Bonding Void Formation, CMP Dishing & Warpage at Sub-Micron Pitches

- **Discipline:** Materials Science
- **Subfield:** 3D Heterogeneous Integration & Packaging
- **Problem Category:** Interfacial Metallurgy & Thermomechanics
- **Status:** Critical Packaging Bottleneck
- **Research Maturity:** High-Volume at >4–9 $\mu$m; R&D at <1–2 $\mu$m
- **AI Relevance:** Direct Chiplet & HBM Scaling
- **Evidence Quality:** High (IEEE ECTC, IEDM, imec 2023–2025)
- **Timeline Outlook:** 2–4 years for sub-1 $\mu$m D2W production yields
**Priority Score:** 4.28 / 5.00 *(Cap: 4.5, Comp: 4.5, Energy: 4, Sci: 3.5, Auto: 4.5, Tract: 4.5, Verif: 4.5)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 9/10 — Sub-micron hybrid bonding enables 10x–100x interconnect density between AI chiplets and HBM.
- **Compute Efficiency (Comp):** 9/10 — Replaces micro-bumps to slash vertical interconnect parasitics and latency.
- **Energy & Sustainability (Energy):** 8/10 — Lowers I/O energy per bit to sub-0.1 pJ/bit.
- **Scientific Discovery (Sci):** 7/10 — Interfacial Cu self-diffusion, oxide-oxide covalent bonding, and fracture mechanics.
- **Automation & Manufacturing (Auto):** 9/10 — Particle-induced voids and die warpage cause catastrophic yield loss in D2W assembly.
- **Tractability (Tract):** 9/10 — Active progress via Cu-Mn self-formed barriers, plasma dicing, and deformable chucks.
- **Verifiability (Verif):** 9/10 — CSAM void imaging, Kelvin contact resistance, and daisy-chain yield.
- **Cross-Domain Leverage:** Backbone of 3D-stacked HBM, SRAM-on-logic, and co-packaged optics.

1. **Problem Statement & Core Bottleneck:** Scaling Die-to-Wafer (D2W) and Wafer-to-Wafer (W2W) Cu-Cu hybrid bonding below $1\text{–}2\text{ }\mu\text{m}$ pitch is limited by nanoscale Cu CMP dishing/recess variability, particle-induced non-bonding voids, trapped air, and CTE-mismatch-driven warpage causing $<350\text{ nm}$ overlay failures.
2. **Why It Matters for AI Progress:** AI accelerators rely on 3D stacking of logic, cache, and HBM; hybrid bonding pitch directly determines vertical bandwidth density and thermal resistance.
3. **Current State of Knowledge & Key Literature:** IEEE ECTC/IEDM papers (2023–2025) identify CSAM "comet tail" voids from sub-micron dicing particles, Cu oxidation preventing low-temperature ($<200^\circ\text{C}$) diffusion, and asymmetric dielectric stack bow. Innovations include $\text{Cu-Mn}$ alloy seeds forming self-limiting $\text{MnO}_x$ passivation barriers, plasma dicing (imec 2 $\mu$m D2W), and deformable vacuum chucks.
4. **Root Causes & Failure Modes:** Excess Cu recess prevents pad contact during annealing; excess Cu protrusion causes dielectric gap voids; Si/Cu/SiCN CTE mismatch induces bow; surface $\text{CuO}_x$ blocks atomic interdiffusion.
5. **Competing Approaches & Trade-Offs:** Rigid SiCN dielectric bonding (high thermal conductivity, extreme particle sensitivity) vs. particle-accommodating polymer-hybrid dielectrics (higher yield, lower thermal conductivity and higher moisture uptake).
6. **Tractability & What Would Unlock Progress:** Self-passivating Cu alloys enabling void-free bonding at $<150^\circ\text{C}$ without CMP dishing sensitivity, paired with zero-debris stealth/plasma dicing.
7. **Verification, Benchmarks & Falsifiability:** $>99.9\%$ daisy-chain yield at $\le 1\text{ }\mu\text{m}$ pitch with zero CSAM voids after 1,000 thermal shock cycles ($-55^\circ\text{C}$ to $125^\circ\text{C}$).
8. **Cross-Disciplinary Dependencies:** Coupled with glass-core substrates (`MAT-010`) and HBM vertical scaling (`MAT-012`).
9. **Key References:**
   - IEEE ECTC Proceedings on Cu-Cu hybrid bonding voids, warpage, and Cu-Mn passivation (2023–2025).
   - imec, 2 $\mu$m pitch Die-to-Wafer hybrid bonding demonstrations, *IEEE IEDM/ECTC* (2023–2024).

---

---

### MAT-010 — Glass-Core Substrate Edge Cracking (SeWaRe) & Through-Glass Via (TGV) Delamination

- **Discipline:** Materials Science
- **Subfield:** Advanced AI Packaging Substrates
- **Problem Category:** Brittle Fracture & Interfacial Reliability
- **Status:** Active Industry Challenge
- **Research Maturity:** Pilot Qualification
- **AI Relevance:** Large-Format Multi-Chiplet AI Package Scaling
- **Evidence Quality:** High (IEEE ECTC 2023–2025, Binghamton/Industry)
- **Timeline Outlook:** 2–4 years for high-volume hyperscale AI deployment
**Priority Score:** 3.98 / 5.00 *(Cap: 4, Comp: 4, Energy: 3.5, Sci: 3.5, Auto: 4.5, Tract: 4.5, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 8/10 — Glass substrates enable $>100\text{ mm}\times 100\text{ mm}$ ultra-flat packages holding more GPUs and HBM stacks.
- **Compute Efficiency (Comp):** 8/10 — Lower dielectric loss tangent and finer RDL lines improve high-speed chiplet signaling.
- **Energy & Sustainability (Energy):** 7/10 — Lower signal loss reduces SerDes power across large packages.
- **Scientific Discovery (Sci):** 7/10 — Fracture mechanics (Strain Energy Release Rate) of glass/ABF/Cu interfaces.
- **Automation & Manufacturing (Auto):** 9/10 — Panel handling and singulation breakage severely impact substrate yield.
- **Tractability (Tract):** 9/10 — Laser-Induced Deep Etching (LIDE), edge coatings, and RDL pull-back are maturing fast.
- **Verifiability (Verif):** 8/10 — MSL reflow ($260^\circ\text{C}$), thermal cycling ($-40^\circ\text{C}$ to $125^\circ\text{C}$), and ERR modeling.
- **Cross-Domain Leverage:** Supports co-packaged optics (`MAT-020`, `MAT-022`) directly on glass interposers.

1. **Problem Statement & Core Bottleneck:** Large-format glass-core substrates for AI packages suffer catastrophic brittle fracture—specifically Substrate Edge Wafering (SeWaRe), singulation micro-cracks, and Cu-filled Through-Glass Via (TGV) interfacial delamination—under reflow and thermal cycling.
2. **Why It Matters for AI Progress:** Organic ABF substrates warp excessively above $80\text{–}100\text{ mm}$ package sizes, limiting how many AI dies and HBM stacks can be co-packaged; glass cores solve flatness and wiring density but fail mechanically.
3. **Current State of Knowledge & Key Literature:** IEEE ECTC 2023–2025 studies quantify Strain Energy Release Rate ($ERR$) via 2D/3D FEA, showing top-edge cracks at the glass/RDL interface pose the highest failure risk. Mitigations include polymer edge encapsulation, RDL pull-back from panel edges, Laser-Induced Deep Etching (LIDE) singulation, and pulse-reverse Cu TGV plating.
4. **Root Causes & Failure Modes:** CTE mismatch between glass core ($\sim 3\text{–}8\text{ ppm/K}$), organic ABF build-up films ($\sim 20\text{–}40\text{ ppm/K}$), and Cu TGVs ($\sim 17\text{ ppm/K}$) generates high shear and peeling stresses during $260^\circ\text{C}$ solder reflow.
5. **Competing Approaches & Trade-Offs:** Low-CTE borosilicate/aluminosilicate glass + edge polymer coating (low warpage, edge-crack risk) vs. organic-core substrates with embedded silicon bridges (mature yield, inferior flatness and high-frequency loss).
6. **Tractability & What Would Unlock Progress:** Toughened glass compositions with matched CTE to build-up dielectrics, defect-free laser singulation, and compliant void-free TGV liners.
7. **Verification, Benchmarks & Falsifiability:** Zero cohesive cracking or TGV delamination after MSL3 $260^\circ\text{C}$ reflow and 1,000 thermal shock cycles on $>100\text{ mm}\times 100\text{ mm}$ panels.
8. **Cross-Disciplinary Dependencies:** Interacts with Cu-Cu hybrid bonding (`MAT-009`) and liquid-metal TIM warpage (`MAT-027`).
9. **Key References:**
   - IEEE ECTC proceedings on glass core substrate edge cracking (SeWaRe), ERR fracture modeling, and TGV reliability (2023–2025).

---

---

### MAT-011 — Ultra-Low-$\kappa$ Porous Dielectric Mechanical Fragility & Plasma Damage in Advanced BEOL Stacks

- **Discipline:** Materials Science
- **Subfield:** Interconnects & Back-End-of-Line (BEOL)
- **Problem Category:** Dielectric Porosity vs. Mechanical Strength
- **Status:** Persistent Scaling Wall
- **Research Maturity:** Production Limit Reached ($\kappa < 2.4$)
- **AI Relevance:** Interconnect Capacitance & Packaging Integrity
- **Evidence Quality:** High (IEEE IITC/IEDM, Materials Reviews 2021–2024)
- **Timeline Outlook:** 3–6 years for non-porous or self-assembled low-$\kappa$ breakthroughs
**Priority Score:** 3.77 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 4, Sci: 3.5, Auto: 4, Tract: 3.5, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 7/10 — Limits further reduction of interlayer capacitance in dense AI chips.
- **Compute Efficiency (Comp):** 8/10 — Higher $\kappa$ increases $RC$ delay and crosstalk noise.
- **Energy & Sustainability (Energy):** 8/10 — Directly governs dynamic interconnect switching power ($CV^2f$).
- **Scientific Discovery (Sci):** 7/10 — Balancing pore-size distribution, Young's modulus, and dielectric constant.
- **Automation & Manufacturing (Auto):** 8/10 — Weak porous films delaminate during CMP and package assembly (CPI).
- **Tractability (Tract):** 7/10 — MOFs/COFs and airgap hybrids offer paths, but CMP integration is tough.
- **Verifiability (Verif):** 8/10 — Nanoindentation modulus, $\kappa$-value, and TDDB reliability.
- **Cross-Domain Leverage:** Critical for chip-package interaction (CPI) under hybrid bonding (`MAT-009`).

1. **Problem Statement & Core Bottleneck:** Introducing $>30\%$ porosity into organosilicate glass (SiCOH) to push $\kappa$ below $2.4$ causes catastrophic collapse of Young's modulus ($<5\text{ GPa}$), severe plasma-etch damage (carbon depletion and moisture uptake raising $\kappa$ back up), and chip-package interaction (CPI) delamination.
2. **Why It Matters for AI Progress:** Every 10% reduction in BEOL dielectric constant directly reduces dynamic power and $RC$ delay in massive AI logic dies, but fragile ultra-low-$\kappa$ films crack under the high thermomechanical stresses of 3D packaging.
3. **Current State of Knowledge & Key Literature:** Industry has largely stalled near $\kappa \approx 2.4\text{–}2.55$ in production, pivoting partially toward localized airgaps (e.g., Intel's 2024 subtractive Ru + airgap demonstration) rather than uniformly porous ultra-low-$\kappa$ ($\kappa < 2.0$) films. Exploratory research investigates crystalline Metal-Organic Frameworks (MOFs) and Covalent Organic Frameworks (COFs) for ordered nanoporosity with higher stiffness.
4. **Root Causes & Failure Modes:** Random porogen burnout creates interconnected pores that absorb moisture and Cu ions; oxygen/fluorine plasma radicals strip $-\text{CH}_3$ hydrophobic groups, creating silanol ($\text{Si-OH}$) traps.
5. **Competing Approaches & Trade-Offs:** Porous SiCOH (mature CVD, poor modulus below $\kappa=2.4$) vs. selective airgaps (lowest $\kappa \approx 1.0$, complex pinch-off and thermal dissipation penalty) vs. dense low-polarizability polymers/MOFs (ordered pores, thermal stability and CMP challenges).
6. **Tractability & What Would Unlock Progress:** Pore-sealing atomic-layer passivation combined with ordered, high-modulus ($>15\text{ GPa}$) nanoporous dielectrics or localized airgap architectures.
7. **Verification, Benchmarks & Falsifiability:** $\kappa < 2.0$ with Young's modulus $>10\text{ GPa}$, zero moisture uptake, and $>10$-year TDDB lifetime post-CMP and packaging reflow.
8. **Cross-Disciplinary Dependencies:** Directly trades off with subtractive Ru/airgaps (`MAT-008`) and thermal dissipation (`MAT-026`).
9. **Key References:**
   - IEEE IITC/IEDM reviews on ultra-low-$\kappa$ dielectric scaling, plasma damage, and CPI reliability (2021–2024).

---

---

### MAT-012 — High-Aspect-Ratio (>50:1) MIM Capacitor Dielectric Tunneling Leakage & Pillar Collapse in HBM/DRAM

- **Discipline:** Materials Science
- **Subfield:** Memory Materials & High-Bandwidth Memory (HBM)
- **Problem Category:** Dielectric Scaling & Mechanical Aspect-Ratio Limit
- **Status:** Critical Industry Wall
- **Research Maturity:** Production Limit Reached (Sub-10nm DRAM)
- **AI Relevance:** Direct HBM Capacity & Bandwidth Scaling
- **Evidence Quality:** High (IEEE IEDM 2023–2024, imec)
- **Timeline Outlook:** 2–5 years before forced transition to 3D/capacitorless DRAM
**Priority Score:** 4.30 / 5.00 *(Cap: 4.5, Comp: 4.5, Energy: 4.5, Sci: 3.5, Auto: 4.5, Tract: 4, Verif: 4.5)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 9/10 — HBM capacity per die is gated by 1T1C DRAM cell scaling.
- **Compute Efficiency (Comp):** 9/10 — Memory wall limits LLM training and inference throughput.
- **Energy & Sustainability (Energy):** 9/10 — Capacitor leakage forces frequent DRAM refresh cycles, wasting huge data-center power.
- **Scientific Discovery (Sci):** 7/10 — High-$\kappa$ band-offset engineering vs. quantum tunneling.
- **Automation & Manufacturing (Auto):** 9/10 — 50:1–100:1 aspect-ratio pillars collapse during wet-etch drying.
- **Tractability (Tract):** 8/10 — Transitioning to $\text{TiO}_2$/perovskite $\kappa > 60$ or deleting the capacitor (`MAT-013`).
- **Verifiability (Verif):** 9/10 — Leakage current ($J < 10^{-7}\text{ A/cm}^2$ at 0.8V), EOT $< 0.4\text{ nm}$, and refresh time.
- **Cross-Domain Leverage:** Determines HBM4/HBM5 bit density for all AI accelerators.

1. **Problem Statement & Core Bottleneck:** Conventional 1T1C DRAM requires $\sim 10\text{–}20\text{ fF}$ storage capacitance per cell. Shrinking cell footprint toward $4F^2$ forces Metal-Insulator-Metal (MIM) capacitors into $>50:1\text{–}100:1$ aspect-ratio pillars with $<4\text{ nm}$ high-$\kappa$ dielectrics, triggering severe direct quantum tunneling leakage and mechanical pillar collapse.
2. **Why It Matters for AI Progress:** AI training and inference are fundamentally memory-bandwidth and memory-capacity bound; HBM stacks cannot scale density without solving DRAM cell storage limits.
3. **Current State of Knowledge & Key Literature:** IEEE IEDM 2023–2024 sessions document the exhaustion of $\text{ZrO}_2/\text{Al}_2\text{O}_3/\text{ZrO}_2$ (ZAZ) stacks ($\kappa \sim 35\text{–}40$). Higher-$\kappa$ candidates (rutile $\text{TiO}_2$, $\text{SrTiO}_3$) suffer from narrower bandgaps and higher oxygen-vacancy leakage, requiring high-work-function electrodes (Ru, $\text{MoO}_x$) to suppress Schottky emission.
4. **Root Causes & Failure Modes:** Trade-off between dielectric constant ($\kappa$) and bandgap ($E_g$); capillary forces during wet cleaning bend and short adjacent 100:1 pillars; ALD precursor depletion inside deep trenches causes non-uniform bottom thickness.
5. **Competing Approaches & Trade-Offs:** Ultra-high-$\kappa$ doped $\text{TiO}_2$/$\text{SrTiO}_3$ MIMs (preserves 1T1C architecture, severe leakage/ALD hurdles) vs. deleting the capacitor entirely via $4F^2$ IGZO 2T0C (`MAT-013`) or 3D-stacked DRAM.
6. **Tractability & What Would Unlock Progress:** Atomic-layer-engineered high-$\kappa$ + wide-bandgap nanolaminates with EOT $< 0.35\text{ nm}$ and $J_{leak} < 10^{-7}\text{ A/cm}^2$, or architectural migration to capacitorless 3D DRAM.
7. **Verification, Benchmarks & Falsifiability:** Cell capacitance $>10\text{ fF}$ at $<12\text{ nm}$ half-pitch with $>64\text{ ms}$ retention at $85^\circ\text{C}$ and zero pillar-bridging defects.
8. **Cross-Disciplinary Dependencies:** Directly motivates IGZO 2T0C (`MAT-013`) and AS-ALD/ALE (`MAT-031`, `MAT-033`).
9. **Key References:**
   - IEEE IEDM sessions on HBM, DRAM capacitor dielectric scaling, and $4F^2$ roadmap (2023–2024).



---

---

### MAT-013 — Capacitorless $4F^2$ 2T0C 3D DRAM Integration Using Vertical-Channel IGZO Thin-Film Transistors

- **Discipline:** Materials Science
- **Subfield:** Memory Materials & Oxide Semiconductors
- **Problem Category:** Oxygen-Vacancy Stability & Vertical Channel Control
- **Status:** Active Research Frontier
- **Research Maturity:** IEDM 2023–2024 Demonstrators (Pre-Commercial)
- **AI Relevance:** Direct HBM Density & 3D Memory-on-Logic Breakthrough
- **Evidence Quality:** High (IEEE IEDM 2023–2024, imec, Samsung, SK hynix)
- **Timeline Outlook:** 3–6 years to 3D DRAM / HBM commercialization
**Priority Score:** 4.25 / 5.00 *(Cap: 4.5, Comp: 4.5, Energy: 4.5, Sci: 4, Auto: 4, Tract: 4, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 9/10 — Enables true $4F^2$ and monolithic 3D-stacked DRAM for multi-terabyte AI memory.
- **Compute Efficiency (Comp):** 9/10 — Eliminates refresh bottlenecks via ultra-low off-state leakage ($I_{off} < 10^{-19}\text{ A}/\mu\text{m}$).
- **Energy & Sustainability (Energy):** 9/10 — Slashes DRAM standby refresh power in AI clusters.
- **Scientific Discovery (Sci):** 8/10 — Oxygen-vacancy and hydrogen-diffusion control in amorphous/crystalline IGZO.
- **Automation & Manufacturing (Auto):** 8/10 — BEOL-compatible ($<400^\circ\text{C}$) ALD IGZO allows Peri-under-Cell stacking.
- **Tractability (Tract):** 8/10 — Dual-gate vertical IGZO TFTs with 4-bit/cell storage shown at IEDM 2024.
- **Verifiability (Verif):** 8/10 — Retention time ($>10^3\text{ s}$ at $85^\circ\text{C}$), BTI $V_T$ shift, and write speed ($<10\text{ ns}$).
- **Cross-Domain Leverage:** Also powers 3D-stacked neuromorphic synapses and display/edge AI.

1. **Problem Statement & Core Bottleneck:** Deleting the DRAM capacitor via Indium Gallium Zinc Oxide (IGZO) 2T0C cells requires vertical Channel-All-Around (CAA) IGZO TFTs with ultra-low $I_{off}$, high on-current ($>10\text{ }\mu\text{A}/\mu\text{m}$) for $<10\text{ ns}$ writes, and zero threshold-voltage ($V_T$) drift under positive/negative bias-temperature illumination stress (PBTI/NBTI).
2. **Why It Matters for AI Progress:** Overcomes the 1T1C capacitor scaling wall (`MAT-012`), enabling 3D-stacked DRAM and HBM with dramatically higher bit density and lower refresh power.
3. **Current State of Knowledge & Key Literature:** At IEEE IEDM 2023–2024, imec, Samsung, and SK hynix demonstrated monolithically stacked vertical CAA-IGZO FETs, dual-gate vertical IGZO TFTs achieving 4-bit/cell multi-level storage, and Peri-under-Cell 3D DRAM integration paths.
4. **Root Causes & Failure Modes:** Hydrogen diffusion from surrounding $\text{SiN}_x$/$\text{Al}_2\text{O}_3$ passivation layers creates shallow donors that spike $I_{off}$; oxygen vacancies migrate under gate bias causing $V_T$ instability; low electron mobility ($\sim 10\text{–}30\text{ cm}^2\text{ V}^{-1}\text{ s}^{-1}$) limits write speed.
5. **Competing Approaches & Trade-Offs:** Amorphous ALD IGZO (low thermal budget, lower mobility) vs. $c$-axis aligned crystalline (CAAC) IGZO (higher stability, tighter stoichiometry control) vs. ITO/IWO channels (higher mobility, higher $I_{off}$).
6. **Tractability & What Would Unlock Progress:** Atomic-layer-deposited crystalline IGZO with hydrogen-blocking dielectrics and mobility $>50\text{ cm}^2\text{ V}^{-1}\text{ s}^{-1}$ at $<350^\circ\text{C}$.
7. **Verification, Benchmarks & Falsifiability:** $>1,000\text{ s}$ retention at $85^\circ\text{C}$, $<10\text{ ns}$ write/read speed, $>10^{12}$ endurance cycles, and $\Delta V_T < 30\text{ mV}$ under PBTI stress.
8. **Cross-Disciplinary Dependencies:** Solves the capacitor bottleneck (`MAT-012`) and relies on AS-ALD (`MAT-031`).
9. **Key References:**
   - IEEE IEDM 2023–2024 sessions on vertical CAA-IGZO FETs, dual-gate 4-bit/cell 2T0C, and 3D DRAM integration (imec, Samsung, SK hynix).

---

---

### MAT-014 — Conductive-Filament Stochasticity vs. Endurance in Oxide Resistive RAM (RRAM)

- **Discipline:** Materials Science
- **Subfield:** Neuromorphic & Non-Volatile Memory
- **Problem Category:** Ionic Stochasticity & Dielectric Breakdown
- **Status:** Active Research Frontier
- **Research Maturity:** Commercial Embedded Niche; Analog AI Limited
- **AI Relevance:** In-Memory Compute & Edge AI Weights
- **Evidence Quality:** High (Peer-reviewed *Nature Materials*, *Nature Electronics*, *ACS Nano* 2022–2024)
- **Timeline Outlook:** 3–6 years for high-precision analog RRAM arrays
**Priority Score:** 3.92 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 4, Sci: 3.5, Auto: 3.5, Tract: 4, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 8/10 — Enables dense, non-volatile analog crossbar arrays for compute-in-memory (CIM).
- **Compute Efficiency (Comp):** 9/10 — Eliminates von Neumann weight-transfer bottlenecks in inference/training.
- **Energy & Sustainability (Energy):** 8/10 — Sub-pJ switching and zero static leakage for edge and data-center inference.
- **Scientific Discovery (Sci):** 7/10 — Nanoscale oxygen-vacancy filament nucleation and thermal-runaway physics.
- **Automation & Manufacturing (Auto):** 7/10 — CMOS-BEOL compatible ($\text{HfO}_x$, $\text{TaO}_x$), but forming/yield varies.
- **Tractability (Tract):** 8/10 — Guided filament interlayers and grain-boundary templates show strong variance reduction.
- **Verifiability (Verif):** 8/10 — Cycle-to-cycle $\sigma/\mu$, conductance-state linearity, and $>10^8$ endurance.
- **Cross-Domain Leverage:** Complements FeFET (`MAT-015`), PCM (`MAT-016`), and ECRAM (`MAT-017`).

1. **Problem Statement & Core Bottleneck:** Filamentary RRAM ($\text{HfO}_x$, $\text{TaO}_x$) relies on the formation and rupture of nanoscale conductive filaments of oxygen vacancies or metal cations. Because nucleation and Joule-heated migration are inherently stochastic, devices suffer severe cycle-to-cycle and device-to-device conductance variability, limiting analog bit precision and causing stuck-at-SET/RESET endurance failures.
2. **Why It Matters for AI Progress:** Analog compute-in-memory crossbars require predictable, linear, multi-bit ($>4\text{–}6\text{ bits}$) weight updates with high endurance; filamentary stochasticity degrades neural network accuracy unless compensated by costly peripheral circuitry.
3. **Current State of Knowledge & Key Literature:** 2022–2024 studies in *Nature Materials*, *Nature Electronics*, and *ACS* venues demonstrate guided-filament confinement using engineered interlayers, 2D material templates, and stoichiometry/defect engineering to anchor nucleation sites, alongside closed-loop Incremental Step Pulse Programming (ISPP) to suppress stochastic excursions.
4. **Root Causes & Failure Modes:** Exponential temperature/field dependence of vacancy hopping causes thermal runaway during forming/SET; random lateral vacancy diffusion accumulates debris over cycling, causing permanent dielectric breakdown or resistance-window collapse.
5. **Competing Approaches & Trade-Offs:** Filamentary RRAM (fast, high $R_{off}/R_{on}$, high stochasticity) vs. non-filamentary/interfacial RRAM (lower variability, slower switching and lower retention).
6. **Tractability & What Would Unlock Progress:** Forming-free, atomically engineered 1D/2D defect channels that confine ionic motion to a single deterministic path without thermal runaway.
7. **Verification, Benchmarks & Falsifiability:** $<2\%$ cycle-to-cycle conductance variation across $\ge 32$ analog states with $>10^9$ endurance cycles and 10-year retention at $85^\circ\text{C}$.
8. **Cross-Disciplinary Dependencies:** Competes with ECRAM (`MAT-017`) and ferroelectric HZO (`MAT-015`) for AI CIM weights.
9. **Key References:**
   - Reviews and experimental studies on filamentary RRAM stochasticity, endurance, and guided-filament engineering, *Nature Materials* / *Nature Electronics* / *ACS Nano* (2022–2024).

---

---

### MAT-015 — Wake-Up Effect, Polarization Fatigue & Imprint in Ferroelectric $\text{HfO}_2$/HZO Thin Films

- **Discipline:** Materials Science
- **Subfield:** Neuromorphic & Non-Volatile Memory
- **Problem Category:** Metastable Phase & Oxygen-Vacancy Reliability
- **Status:** Active Research Frontier
- **Research Maturity:** Early Embedded FeRAM/FeFET Prototyping
- **AI Relevance:** Low-Power Non-Volatile AI Memory & Logic-in-Memory
- **Evidence Quality:** High (Peer-reviewed *Nature Materials*, *Nature Reviews Materials*, Sandia 2022–2024)
- **Timeline Outlook:** 2–5 years for $>10^{11}$ endurance wake-up-free FeFETs
**Priority Score:** 4.03 / 5.00 *(Cap: 4, Comp: 4, Energy: 4.5, Sci: 4, Auto: 4, Tract: 3.5, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 8/10 — Enables CMOS-compatible non-volatile FeRAM and 1T FeFETs for AI weights.
- **Compute Efficiency (Comp):** 8/10 — Voltage-driven switching avoids high write currents of PCM/MRAM.
- **Energy & Sustainability (Energy):** 9/10 — Ultra-low fJ-scale write energy per bit.
- **Scientific Discovery (Sci):** 8/10 — Metastable polar orthorhombic ($Pca2_1$) phase stabilization and domain-pinning physics.
- **Automation & Manufacturing (Auto):** 8/10 — Uses standard fab ALD $\text{HfO}_2/\text{ZrO}_2$, but requires tight strain/anneal control.
- **Tractability (Tract):** 7/10 — Superlattices and built-in field engineering reduce wake-up, but endurance $>10^{11}$ in FeFETs remains hard.
- **Verifiability (Verif):** 8/10 — Synchrotron XRD, $2P_r$ hysteresis vs. cycles, and retention/imprint baking at $85^\circ\text{C}$.
- **Cross-Domain Leverage:** Also used in negative-capacitance steep-slope logic (`MAT-003`).

1. **Problem Statement & Core Bottleneck:** Ferroelectric $\text{HfO}_2$ and $\text{Hf}_{0.5}\text{Zr}_{0.5}\text{O}_2$ (HZO) thin films suffer from three coupled reliability bottlenecks: the "wake-up" effect (initial increase of remanent polarization $2P_r$ over $10^3\text{–}10^5$ cycles), polarization fatigue (collapse of $2P_r$ after $10^6\text{–}10^{10}$ cycles), and imprint/retention loss in ultrathin ($<5\text{ nm}$) films.
2. **Why It Matters for AI Progress:** Field-driven ferroelectric switching consumes orders of magnitude less energy than current-driven memories, making HZO ideal for dense AI weight storage—if endurance and retention match SRAM/DRAM needs.
3. **Current State of Knowledge & Key Literature:** 2022–2024 synchrotron XRD and *in-situ* TEM studies (*Nature Materials*, *Nature Reviews Materials*, Sandia) established that wake-up stems from tetragonal/monoclinic-to-orthorhombic ($Pca2_1$) phase conversion and domain depinning, while fatigue is driven by oxygen-vacancy accumulation pinning domain walls at grain boundaries/electrodes. Superlattice ($\text{HfO}_2/\text{ZrO}_2$) and built-in field engineering have demonstrated wake-up-free films at $1\text{–}3\text{ V}$.
4. **Root Causes & Failure Modes:** Metastable $Pca2_1$ phase competes with non-polar monoclinic and tetragonal phases; mobile oxygen vacancies migrate to electrodes, creating space-charge imprint fields and pinning domains; charge trapping at the $\text{SiO}_x$ interlayer limits FeFET endurance.
5. **Competing Approaches & Trade-Offs:** Doped HZO (Si, Al, La, Y) (CMOS-compatible, polycrystalline grain-to-grain variability) vs. epitaxial/superlattice HZO (wake-up-free, higher process complexity) vs. AlScN wurtzite ferroelectrics (higher $2P_r$ and retention, higher coercive field near breakdown).
6. **Tractability & What Would Unlock Progress:** Defect-free, oxygen-vacancy-compensated epitaxial or superlattice HZO with zero interfacial dead-layer on silicon/2D channels.
7. **Verification, Benchmarks & Falsifiability:** Zero wake-up ($<5\%$ $2P_r$ change from cycle 1 to $10^6$), endurance $>10^{12}$ cycles at $<2.0\text{ V}$, and 10-year retention at $85^\circ\text{C}$.
8. **Cross-Disciplinary Dependencies:** Intersects with 2D high-$\kappa$ interfaces (`MAT-003`) and BEOL thermal budgets.
9. **Key References:**
   - Reviews on ferroelectric $\text{HfO}_2$/HZO wake-up, fatigue, and retention, *Nature Reviews Materials* / *Nature Materials* (2022–2024).
   - Synchrotron XRD and *in-situ* TEM tracking of HZO domain pinning, Sandia / *arXiv* / *Nature*-indexed studies (2022–2024).

---

---

### MAT-016 — Amorphous Resistance Drift & High Reset Current in Phase-Change Memory (PCM)

- **Discipline:** Materials Science
- **Subfield:** Neuromorphic & Non-Volatile Memory
- **Problem Category:** Amorphous Structural Relaxation & Electro-Thermal Scaling
- **Status:** Active Research Frontier
- **Research Maturity:** Commercial (3D XPoint / Embedded PCM); Analog AI Limited
- **AI Relevance:** Analog In-Memory Computing (IBM Analog AI Chips)
- **Evidence Quality:** High (Peer-reviewed *Nature Materials*, *ACS Nano*, Technion/IBM 2022–2024)
- **Timeline Outlook:** 2–5 years for drift-free multi-level analog PCM
**Priority Score:** 3.85 / 5.00 *(Cap: 4, Comp: 4, Energy: 3.5, Sci: 4, Auto: 3.5, Tract: 4, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 8/10 — Proven in large-scale analog AI inference tiles, gated by multi-bit drift.
- **Compute Efficiency (Comp):** 8/10 — Resistance drift corrupts stored neural weights over time, forcing recalibration.
- **Energy & Sustainability (Energy):** 7/10 — High melt-quench RESET current ($\sim 100\text{–}500\text{ }\mu\text{A}$) limits energy efficiency and cell density.
- **Scientific Discovery (Sci):** 8/10 — Physics of structural relaxation in melt-quenched amorphous chalcogenides ($\text{Ge}_2\text{Sb}_2\text{Te}_5$).
- **Automation & Manufacturing (Auto):** 7/10 — Mature fab integration, but thermal crosstalk limits pitch scaling.
- **Tractability (Tract):** 8/10 — High-field drift acceleration, projected/confined architectures, and Sb-rich alloys show strong gains.
- **Verifiability (Verif):** 8/10 — Drift exponent $\nu$ ($R(t) = R_0 (t/t_0)^\nu$), RESET current, and MAC accuracy over time.
- **Cross-Domain Leverage:** Relevant to reconfigurable silicon photonics using GST.

1. **Problem Statement & Core Bottleneck:** Phase-change memory ($\text{Ge}_2\text{Sb}_2\text{Te}_5$, GST) suffers from two fundamental material bottlenecks for analog AI: (1) temporal resistance drift in the melt-quenched amorphous state ($R \propto t^\nu$), which shifts analog weights continuously after programming; and (2) high RESET current densities needed to melt-quench the chalcogenide, limiting selector scaling and causing thermal crosstalk.
2. **Why It Matters for AI Progress:** PCM is one of the most mature non-volatile analog crossbar technologies for AI inference; eliminating drift and cutting RESET current by 5–10x would enable dense, low-power, drift-free AI accelerators.
3. **Current State of Knowledge & Key Literature:** 2022–2024 studies (*arXiv*, *ACS Nano*, Technion 2024) showed that resistance drift couples tightly with initial RESET state geometry and read voltage, and that high electric-field stress ($>26\text{ MV/m}$) can accelerate and halt drift within minutes in a-GST line cells. Projected PCM (surrounding GST with a conductive liner) and heater-all-around geometries reduce drift impact and RESET current.
4. **Root Causes & Failure Modes:** Spontaneous structural relaxation of the disordered amorphous network widens the mobility gap and lowers carrier concentration over time; high thermal conductivity of surrounding dielectrics leaks heat during the RESET pulse.
5. **Competing Approaches & Trade-Offs:** Projected PCM (masks drift via parallel liner, adds fabrication steps) vs. elemental Sb or superlattice $\text{GeTe}/\text{Sb}_2\text{Te}_3$ (lower RESET energy, crystallization retention trade-off at $85^\circ\text{C}$).
6. **Tractability & What Would Unlock Progress:** Zero-drift ($\nu < 0.005$) amorphous chalcogenide compositions or interfacial confinement combined with sub-20 $\mu$A RESET current thermal-barrier heaters.
7. **Verification, Benchmarks & Falsifiability:** Drift exponent $\nu < 0.005$ across 16+ analog levels over 1 year at $85^\circ\text{C}$ with RESET current $<20\text{ }\mu\text{A}$.
8. **Cross-Disciplinary Dependencies:** Competes with RRAM (`MAT-014`) and ECRAM (`MAT-017`) for analog CIM.
9. **Key References:**
   - High-field suppression of resistance drift in melt-quenched a-GST, *arXiv* / *Nature*-indexed studies (2022).
   - Nir-Harwood et al., Resistance drift dependencies on reset state and read voltage in PCM (2024).

---

---

### MAT-017 — Speed vs. CMOS Foundry Compatibility Trade-Off in Electrochemical RAM (ECRAM)

- **Discipline:** Materials Science
- **Subfield:** Neuromorphic & Analog Synaptic Memory
- **Problem Category:** Solid-State Ionics & CMOS Compatibility
- **Status:** Active Research Frontier
- **Research Maturity:** Lab-Scale Arrays (MIT, Stanford, IBM, Sandia)
- **AI Relevance:** Analog Training & Symmetric Synaptic Weight Updates
- **Evidence Quality:** High (Peer-reviewed *Nature Materials*, *Nature Electronics*, *Science* 2022–2024)
- **Timeline Outlook:** 4–8 years for foundry-compatible analog training accelerators
**Priority Score:** 3.95 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 4, Sci: 4, Auto: 3.5, Tract: 3.5, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 8/10 — Three-terminal decoupled read/write enables $>1,000$ linear, symmetric analog states for on-chip backpropagation.
- **Compute Efficiency (Comp):** 9/10 — Solves the asymmetric update problem that breaks RRAM/PCM during analog AI training.
- **Energy & Sustainability (Energy):** 8/10 — Ultra-low switching energy via reversible ion intercalation.
- **Scientific Discovery (Sci):** 8/10 — Nanosecond protonic (Grotthuss) vs. $\text{Li}^+$ vs. $\text{O}^{2-}$ solid-state ionic transport.
- **Automation & Manufacturing (Auto):** 7/10 — $\text{Li}^+$ contaminates CMOS fabs; $\text{H}^+$ needs hermetic encapsulation; $\text{O}^{2-}$ is slow.
- **Tractability (Tract):** 7/10 — Inorganic protonic ($\text{WO}_3$/PSG) and $\text{HfO}_2/\text{ZrO}_2$ oxygen-ion ECRAM are closing the gap.
- **Verifiability (Verif):** 8/10 — Update symmetry/linearity, nanosecond pulse switching, and $>10$-year retention.
- **Cross-Domain Leverage:** Shares solid-electrolyte physics with solid-state batteries (`MAT-028`).

1. **Problem Statement & Core Bottleneck:** Three-terminal Electrochemical RAM (ECRAM) faces a severe materials trilemma across mobile ions: $\text{Li}^+$ ions achieve $>1,000$ linear states but are incompatible with CMOS foundries; protons ($\text{H}^+$) enable nanosecond switching but suffer from hydrogen outgassing/retention loss; oxygen ions/vacancies ($\text{O}^{2-}$) are CMOS-compatible and thermally stable but require slow, high-voltage programming.
2. **Why It Matters for AI Progress:** Analog AI *training* (unlike inference) requires highly symmetric, linear, reproducible weight updates; ECRAM is the leading hardware candidate to realize energy-efficient analog training.
3. **Current State of Knowledge & Key Literature:** 2022–2024 publications (*Nature Materials*, *Science*, *Nature Electronics*) from MIT, Stanford, IBM, and Sandia demonstrated nanosecond inorganic protonic ECRAM, $>1,000$-state $\text{LiPON}/\text{LiCoO}_2$ cells, and CMOS-compatible $\text{HfO}_2/\text{ZrO}_2$ oxygen-vacancy ECRAM with strong room-temperature retention.
4. **Root Causes & Failure Modes:** High activation energy for $\text{O}^{2-}$ bulk diffusion limits speed at room temperature; $\text{H}^+$ volatility degrades retention without hermetic barriers; $\text{Li}^+$ diffuses into silicon transistors, ruining CMOS gate oxides.
5. **Competing Approaches & Trade-Offs:** Protonic ECRAM (fastest, retention/encapsulation challenge) vs. $\text{O}^{2-}$ ECRAM (CMOS-compatible, slower/higher voltage) vs. $\text{Li}^+$ ECRAM (highest state precision, fab-incompatible).
6. **Tractability & What Would Unlock Progress:** CMOS-compatible solid electrolytes with high proton or oxygen-ion conductivity at 300 K paired with atomically thin hermetic capping layers.
7. **Verification, Benchmarks & Falsifiability:** $>100$ symmetric linear states switched with $<10\text{ ns}$ pulses at $<2\text{ V}$, $>10^8$ updates, and $>10$-year retention in a CMOS-BEOL-compatible stack.
8. **Cross-Disciplinary Dependencies:** Directly leverages solid-state battery electrolyte engineering (`MAT-028`).
9. **Key References:**
   - Inorganic protonic ECRAM and nanosecond switching, MIT/Stanford *Science* / *Nature Materials* (2022–2024).
   - CMOS-compatible $\text{HfO}_2/\text{ZrO}_2$ oxygen-vacancy ECRAM, IBM/Sandia *Nature Electronics* / *ACS* (2022–2024).

---

---

### MAT-018 — Room-Temperature Field-Free Switching & Topological Spin-Orbit Torque Efficiency in SOT-MRAM

- **Discipline:** Materials Science
- **Subfield:** Spintronics & Non-Volatile Cache Memory
- **Problem Category:** Quantum Spin-Orbit Coupling & Symmetry Breaking
- **Status:** Active Research Frontier
- **Research Maturity:** Lab-to-Fab Transition (IEDM 2022, *Nature Materials* 2024)
- **AI Relevance:** Ultra-Fast Non-Volatile Last-Level Cache (SRAM Replacement)
- **Evidence Quality:** High (Peer-reviewed *Nature Materials* 2024, IEEE IEDM, imec)
- **Timeline Outlook:** 3–6 years for LLC embedded SOT-MRAM
**Priority Score:** 3.88 / 5.00 *(Cap: 4, Comp: 4, Energy: 4, Sci: 4, Auto: 3.5, Tract: 3.5, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 8/10 — Replaces leaky, area-hungry 6T SRAM in AI chip last-level caches.
- **Compute Efficiency (Comp):** 8/10 — Sub-nanosecond switching with virtually unlimited endurance ($>10^{14}$).
- **Energy & Sustainability (Energy):** 8/10 — Zero standby leakage cuts AI SRAM static power.
- **Scientific Discovery (Sci):** 8/10 — Topological insulator/vdW spin-momentum locking and symmetry-lifted spin polarization.
- **Automation & Manufacturing (Auto):** 7/10 — Topological insulators (BiSb, $\text{Bi}_2\text{Se}_3$) face $400^\circ\text{C}$ BEOL thermal-budget and stoichiometry issues.
- **Tractability (Tract):** 7/10 — Room-temperature field-free switching shown in 2024, but fab integration lags heavy metals.
- **Verifiability (Verif):** 8/10 — Spin Hall angle ($\theta_{SH}$), critical switching current density ($J_c$), and TMR ratio.
- **Cross-Domain Leverage:** Relevant to cryogenic AI/quantum control electronics.

1. **Problem Statement & Core Bottleneck:** Spin-Orbit Torque MRAM (SOT-MRAM) with perpendicular magnetic anisotropy (PMA) historically required an external magnetic field to break symmetry for deterministic switching, while conventional heavy metals (Ta, W, Pt) require excessively high write current densities. Topological insulators (TIs) and low-symmetry quantum materials offer giant charge-to-spin conversion and field-free switching, but suffer from poor thermal stability at $400^\circ\text{C}$ BEOL budgets and high resistivity.
2. **Why It Matters for AI Progress:** On-chip SRAM consumes massive die area and static leakage power in AI GPUs/TPUs; field-free, low-current SOT-MRAM offers a non-volatile, dense, sub-nanosecond cache replacement.
3. **Current State of Knowledge & Key Literature:** 2022–2024 studies (*Nature Materials* 2024, IEDM, imec) demonstrated room-temperature field-free switching of high-coercivity PMA magnets using symmetry-broken $\text{BiSb}$, $\text{PtTe}_2/\text{WTe}_2$ vdW heterostructures, and lateral structural anisotropy, dramatically lowering $J_c$.
4. **Root Causes & Failure Modes:** Bi/Te/Se diffusion into CoFeB/MgO magnetic tunnel junctions during $400^\circ\text{C}$ annealing destroys Tunnel Magnetoresistance (TMR); high TI bulk resistivity shunts current poorly or increases Joule heating.
5. **Competing Approaches & Trade-Offs:** Heavy-metal SOT + built-in nanomagnet/wedge asymmetry (CMOS-ready, higher write current) vs. topological insulators/vdW semimetals (giant spin Hall angle, BEOL thermal instability).
6. **Tractability & What Would Unlock Progress:** CMOS-stable ($>400^\circ\text{C}$) low-symmetry intermetallic or topological spin sources with $\theta_{SH} > 1.0$, low resistivity ($<100\text{ }\mu\Omega\cdot\text{cm}$), and $>150\%$ TMR.
7. **Verification, Benchmarks & Falsifiability:** Deterministic field-free switching at $J_c < 5\text{ MA/cm}^2$ with $<1\text{ ns}$ pulses, $>150\%$ TMR, and 10-year retention post-$400^\circ\text{C}$ anneal.
8. **Cross-Disciplinary Dependencies:** Shares BEOL thermal and vdW integration challenges with 2D contacts (`MAT-002`).
9. **Key References:**
   - Room-temperature field-free SOT switching using topological/vdW heterostructures, *Nature Materials* (2024).
   - imec & IEEE IEDM papers on SOT-MRAM for last-level cache (2022–2024).

---

---

### MAT-019 — Dielectric Two-Level System (TLS) Loss & Surface Oxide Defects in Superconducting Quantum Films

- **Discipline:** Materials Science
- **Subfield:** Quantum Hardware & Cryogenic Electronics
- **Problem Category:** Surface Oxide & Interface Coherence Limits
- **Status:** Active Research Frontier
- **Research Maturity:** Lab-to-Fab Transition (Nb, Ta, TiN Resonators/Qubits)
- **AI Relevance:** Quantum-Accelerated AI & Cryogenic Superconducting Logic
- **Evidence Quality:** High (Peer-reviewed *Nature Materials*, *PRL*, *NPJ Quantum Information* 2021–2024)
- **Timeline Outlook:** 3–7 years for millisecond-scale planar qubit coherence
**Priority Score:** 3.45 / 5.00 *(Cap: 3, Comp: 3, Energy: 3, Sci: 4.5, Auto: 3.5, Tract: 3.5, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 6/10 — Gates fault-tolerant quantum processors and quantum-AI hybrid workloads.
- **Compute Efficiency (Comp):** 6/10 — Higher $T_1$ coherence reduces physical-to-logical qubit overhead.
- **Energy & Sustainability (Energy):** 6/10 — Reduces cryogenic cooling overhead per logical qubit.
- **Scientific Discovery (Sci):** 9/10 — Microscopic origin of two-level systems (TLS) in amorphous surface oxides ($\text{Nb}_2\text{O}_5$, $\text{Ta}_2\text{O}_5$).
- **Automation & Manufacturing (Auto):** 7/10 — Requires ultra-clean UHV wafer encapsulation to prevent native oxidation.
- **Tractability (Tract):** 7/10 — Replacing Nb with Ta and self-limiting capping layers (TiN, Au, graphene) already doubled $T_1$.
- **Verifiability (Verif):** 8/10 — Microwave resonator internal quality factor ($Q_i > 10^7$) at single-photon power and qubit $T_1$.
- **Cross-Domain Leverage:** Also impacts superconducting digital logic (SFQ/RSFQ) for ultra-low-power AI.

1. **Problem Statement & Core Bottleneck:** Superconducting qubits and microwave resonators made from Nb, Ta, or TiN lose coherence primarily due to dielectric Two-Level System (TLS) defects residing in native amorphous surface oxides (e.g., $\text{Nb}_2\text{O}_5$) and substrate-metal interfaces.
2. **Why It Matters for AI Progress:** Scaling fault-tolerant quantum computers (for quantum chemistry, optimization, and quantum ML) requires orders of magnitude fewer error-correction cycles if physical qubit $T_1$ coherence improves via materials engineering.
3. **Current State of Knowledge & Key Literature:** Replacing Nb with Ta (forming thinner, more stoichiometric $\text{Ta}_2\text{O}_5$) pushed transmon $T_1$ past $0.3\text{–}0.5\text{ ms}$; *in-situ* UHV capping of Nb with noble metals or nitrides suppresses sub-oxide TLS formation, pushing resonator $Q_i$ above $10^7$.
4. **Root Causes & Failure Modes:** Native niobium pentoxide hosts paramagnetic oxygen vacancies and structural tunneling states that couple to microwave electric fields; air exposure and wet-etch residues contaminate metal-air and substrate-air interfaces.
5. **Competing Approaches & Trade-Offs:** Tantalum films (cleaner oxide, requires higher-temperature sapphire/Si growth) vs. UHV-capped Nb (CMOS-foundry compatible, capping-layer proximity loss risks) vs. crystalline TiN/NbTiN (harder stoichiometry control).
6. **Tractability & What Would Unlock Progress:** Atomic-scale *in-situ* passivation that completely eliminates native oxide growth without introducing normal-metal or magnetic losses.
7. **Verification, Benchmarks & Falsifiability:** Single-photon resonator $Q_i > 5 \times 10^7$ and reproducible wafer-scale transmon $T_1 > 1\text{ ms}$.
8. **Cross-Disciplinary Dependencies:** Relies on ultra-clean ALD/ALE (`MAT-031`, `MAT-033`) and cryo-compatible packaging.
9. **Key References:**
   - Place et al. / *Nature Communications* & *Nature Materials* studies on Ta superconducting qubits and Nb surface-oxide TLS loss (2021–2024).

---

---

### MAT-020 — Heterogeneous CMOS Integration & Bias Drift in Thin-Film Lithium Niobate (TFLN) Modulators

- **Discipline:** Materials Science
- **Subfield:** Integrated Photonics & Optical I/O
- **Problem Category:** Ferroelectric Ion Drift & Heterogeneous Wafer Bonding
- **Status:** Active Research Frontier
- **Research Maturity:** Pilot Foundry Prototyping (LNOI)
- **AI Relevance:** Direct AI Cluster Optical Interconnects & Co-Packaged Optics (CPO)
- **Evidence Quality:** High (Peer-reviewed *Nature*, *Nature Photonics* 2022–2024)
- **Timeline Outlook:** 2–5 years for volume CPO deployment in AI data centers
**Priority Score:** 4.17 / 5.00 *(Cap: 4.5, Comp: 4.5, Energy: 4.5, Sci: 3.5, Auto: 4, Tract: 4, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 9/10 — Unlocks $>1.6\text{ Tbps}$ optical links per fiber for massive GPU/TPU cluster scaling.
- **Compute Efficiency (Comp):** 9/10 — Sub-1V CMOS-compatible drive voltage and $>100\text{ GHz}$ electro-optic bandwidth.
- **Energy & Sustainability (Energy):** 9/10 — Cuts optical I/O energy from $>5\text{ pJ/bit}$ toward $<1\text{ pJ/bit}$ in AI data centers.
- **Scientific Discovery (Sci):** 7/10 — Photorefractive and space-charge DC-bias drift physics in etched LNOI.
- **Automation & Manufacturing (Auto):** 8/10 — Lithium contamination concerns and Ar-ion milling sidewall scaling in CMOS fabs.
- **Tractability (Tract):** 8/10 — Wafer-bonded TFLN-on-SiN and microresonator $Q > 10^7$ are already demonstrated.
- **Verifiability (Verif):** 8/10 — Half-wave voltage ($V_\pi L$), 3-dB bandwidth, propagation loss (dB/cm), and DC drift stability.
- **Cross-Domain Leverage:** Also enables photonic analog AI matrix-vector multiplication.

1. **Problem Statement & Core Bottleneck:** Thin-film lithium niobate (TFLN / LNOI) provides a linear Pockels effect ideal for high-speed AI optical interconnects, but faces two material barriers: (1) DC-bias drift and photorefractive instability caused by mobile impurities ($\text{H}^+$, $\text{Li}^+$) and cladding interface traps; and (2) CMOS-foundry contamination rules and etching complexity (non-volatile Li byproducts).
2. **Why It Matters for AI Progress:** Electrical copper interconnects between AI server racks hit severe bandwidth-distance-energy walls; TFLN co-packaged optics (CPO) directly scales cluster-level AI training bandwidth.
3. **Current State of Knowledge & Key Literature:** 2022–2024 *Nature* and *Nature Photonics* papers demonstrated TFLN microresonators with intrinsic $Q$ in the tens of millions, $<1\text{ V}$ CMOS-driven modulators, and centimeter-scale microwave photonic engines. Heterogeneous bonding onto Si/SiN foundry wafers bypasses direct Li-etching in CMOS lines.
4. **Root Causes & Failure Modes:** Ar-ion milling leaves slanted sidewalls and surface damage; $\text{SiO}_2$ top cladding traps space charges that cause DC operating-point drift under continuous bias; Li ions risk contaminating CMOS gate oxides.
5. **Competing Approaches & Trade-Offs:** TFLN (ultra-broadband, linear Pockels, ~2–3 cm modulator footprint) vs. BTO (`MAT-021`, 10x smaller footprint, ferroelectric hysteresis) vs. silicon photonics carrier-depletion (CMOS-native, limited bandwidth and higher loss).
6. **Tractability & What Would Unlock Progress:** Cladding-free or trap-free crystalline oxide passivation eliminating DC-bias drift, plus back-end wafer-level transfer onto SiN photonic interposers.
7. **Verification, Benchmarks & Falsifiability:** $V_\pi < 1\text{ V}$ at $>100\text{ GHz}$ bandwidth, propagation loss $< 0.1\text{ dB/cm}$, and $<10\text{ mV}$ DC-bias drift over 1,000 hours at $85^\circ\text{C}$.
8. **Cross-Disciplinary Dependencies:** Directly pairs with low-loss SiN waveguides (`MAT-022`) and III-V quantum-dot lasers (`MAT-023`).
9. **Key References:**
   - Integrated lithium niobate photonics and microwave photonic engines, *Nature* / *Nature Photonics* (2022–2024).

---

---

### MAT-021 — Tetragonal Phase Stabilization & Domain Hysteresis in Barium Titanate (BTO) Electro-Optic Modulators

- **Discipline:** Materials Science
- **Subfield:** Integrated Photonics & Ferroelectric Oxides
- **Problem Category:** Epitaxial Strain & Ferroelectric Domain Control
- **Status:** Active Research Frontier
- **Research Maturity:** Lab-to-Pilot (Si/SiN Integration Demonstrated)
- **AI Relevance:** Ultra-Compact Co-Packaged Optics for AI Accelerators
- **Evidence Quality:** High (Peer-reviewed *Nature Materials*, *Optica*, *APS* 2022–2024)
- **Timeline Outlook:** 4–7 years for volume CPO foundry adoption
**Priority Score:** 4.03 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 4.5, Sci: 4, Auto: 3.5, Tract: 3.5, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 8/10 — Giant Pockels coefficient ($r_{eff} > 150\text{–}900\text{ pm/V}$) shrinks modulator footprint 10x vs. TFLN.
- **Compute Efficiency (Comp):** 9/10 — Enables millimeter-scale terabit-per-second optical engines right next to GPU dies.
- **Energy & Sustainability (Energy):** 9/10 — Sub-volt drive reduces modulator energy per bit to femtojoules.
- **Scientific Discovery (Sci):** 8/10 — Strain-engineered tetragonal phase stability and domain-wall dynamics on Si/SiN.
- **Automation & Manufacturing (Auto):** 7/10 — MBE/RF-sputtering epitaxy on 300 mm SOI wafers needs tight thickness/strain uniformity.
- **Tractability (Tract):** 7/10 — Multi-hundred Gb/s and Tbps coherent links shown in 2023–2024; hysteresis control remains active.
- **Verifiability (Verif):** 8/10 — Effective Pockels coefficient ($r_{eff}$), domain orientation ratio, and thermal stability ($-40^\circ\text{C}$ to $125^\circ\text{C}$).
- **Cross-Domain Leverage:** Shares ferroelectric oxide physics with HZO (`MAT-015`).

1. **Problem Statement & Core Bottleneck:** Barium titanate ($\text{BaTiO}_3$, BTO) possesses a giant Pockels coefficient (an order of magnitude larger than $\text{LiNbO}_3$), but integrating it onto Si/SiN photonic wafers suffers from multi-domain polarization hysteresis, optical scattering at domain walls, and tetragonal-to-orthorhombic phase instability across data-center operating temperatures.
2. **Why It Matters for AI Progress:** TFLN modulators are often millimeters to centimeters long; BTO's giant Pockels effect enables ultra-compact ($\sim 100\text{ }\mu\text{m}$) modulators that fit densely around AI GPUs for co-packaged optics.
3. **Current State of Knowledge & Key Literature:** 2023–2024 studies (*Optica*, *APS*, *arXiv*) demonstrated epitaxial BTO on SOI and SiN platforms supporting multi-hundred Gb/s to Tbps coherent optical links at low drive voltages, using buffer layers (e.g., $\text{SrTiO}_3$) and strain/orientation engineering to stabilize the tetragonal $a$-axis phase.
4. **Root Causes & Failure Modes:** CTE mismatch with Si induces competing $c$-axis and $a$-axis domains; $90^\circ$ domain walls scatter guided light and cause RF-frequency-dependent Pockels dispersion and hysteresis.
5. **Competing Approaches & Trade-Offs:** Epitaxial BTO on SOI (giant $r_{eff}$, complex $\text{SrTiO}_3$ buffer MBE) vs. TFLN (`MAT-020`, zero ferroelectric hysteresis, lower $r_{eff}$ and larger footprint).
6. **Tractability & What Would Unlock Progress:** Single-domain, poled-locked tetragonal BTO thin films grown via scalable ALD/sputtering with zero domain-wall hysteresis from $0^\circ\text{C}$ to $125^\circ\text{C}$.
7. **Verification, Benchmarks & Falsifiability:** Stable $r_{eff} > 200\text{ pm/V}$ with $<1\text{ dB/cm}$ optical loss, zero $V_\pi$ hysteresis across $25\text{–}100^\circ\text{C}$, and $>100\text{ GHz}$ modulation bandwidth.
8. **Cross-Disciplinary Dependencies:** Requires low-loss SiN waveguides (`MAT-022`) and hybrid wafer bonding (`MAT-009`).
9. **Key References:**
   - High-speed BTO-on-Si/SiN electro-optic modulators and coherent Tbps links, *Optica* / *arXiv* (2023–2024).

---

---

### MAT-022 — Anneal-Free, Low-Temperature ($\le 270^\circ\text{C}$) BEOL Deposition of Ultra-Low-Loss Stoichiometric $\text{Si}_3\text{N}_4$ Waveguides

- **Discipline:** Materials Science
- **Subfield:** Integrated Photonics & Optical Interconnects
- **Problem Category:** Stoichiometry & Hydrogen-Impurity Elimination
- **Status:** Active Research Frontier
- **Research Maturity:** Lab Demonstration (2023–2024 Breakthroughs)
- **AI Relevance:** Monolithic Optical Routing on Active CMOS & TFLN Chips
- **Evidence Quality:** High (Peer-reviewed *Nature Photonics*, *Optica*, EPFL 2021–2024)
- **Timeline Outlook:** 2–4 years for BEOL photonic foundry PDKs
**Priority Score:** 4.00 / 5.00 *(Cap: 4, Comp: 4, Energy: 4, Sci: 3.5, Auto: 4.5, Tract: 4, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 8/10 — Enables dense, multi-layer optical waveguide routing directly above active CMOS logic.
- **Compute Efficiency (Comp):** 8/10 — Ultra-low propagation loss ($\sim 1\text{ dB/m}$) preserves laser power budgets in optical interconnects.
- **Energy & Sustainability (Energy):** 8/10 — Cuts required laser pump power across AI cluster optical links.
- **Scientific Discovery (Sci):** 7/10 — Eliminating $\text{N-H}$ and $\text{Si-H}$ absorption bonds without $>1000^\circ\text{C}$ annealing.
- **Automation & Manufacturing (Auto):** 9/10 — High-temperature LPCVD ($>1200^\circ\text{C}$ anneal) destroys CMOS metals and LNOI; BEOL requires $\le 400^\circ\text{C}$.
- **Tractability (Tract):** 8/10 — Deuterated-silane processes at $\le 270^\circ\text{C}$ already achieved $Q > 10^7$ (~1.77 dB/m).
- **Verifiability (Verif):** 8/10 — Propagation loss (dB/m) at 1550 nm and visible bands, film stress (MPa), and $Q$-factor.
- **Cross-Domain Leverage:** Backbone passive layer for TFLN (`MAT-020`), BTO (`MAT-021`), and quantum-dot lasers (`MAT-023`).

1. **Problem Statement & Core Bottleneck:** Stoichiometric $\text{Si}_3\text{N}_4$ achieves record-low optical losses ($\sim 1\text{ dB/m}$) only via high-temperature LPCVD and $>1000^\circ\text{C}$ annealing to drive out hydrogen ($\text{N-H}$/$\text{Si-H}$ absorption bonds) and densify the film, which also generates massive tensile stress. Achieving the same ultra-low loss and low film stress at BEOL-compatible temperatures ($\le 270\text{–}400^\circ\text{C}$) remains challenging.
2. **Why It Matters for AI Progress:** Co-packaged optics and 3D photonic-electronic integration require depositing passive $\text{Si}_3\text{N}_4$ waveguides directly on top of finished CMOS ASICs or TFLN/BTO modulators without melting BEOL copper/ruthenium interconnects.
3. **Current State of Knowledge & Key Literature:** EPFL's photonic Damascene process (*Nature Communications*/*Nature Photonics* vector, 2021) hit $\sim 1\text{ dB/m}$ via high-temperature LPCVD. In 2023–2024, anneal-free low-temperature ($\le 250\text{–}270^\circ\text{C}$) processes using deuterated silane ($\text{SiD}_4$) shifted $\text{N-H}$ vibrational absorption out of the telecom C-band, achieving $Q > 10\text{–}14$ million and $\sim 1.77\text{ dB/m}$ loss, while 2024 studies tuned stoichiometry for visible-band quantum photonics.
4. **Root Causes & Failure Modes:** Standard $\text{SiH}_4/\text{NH}_3$ PECVD incorporates 10–20% hydrogen, causing severe 1520 nm $\text{N-H}$ overtone absorption; thick stoichiometric films crack under $>1\text{ GPa}$ tensile stress.
5. **Competing Approaches & Trade-Offs:** Deuterated-silane PECVD (BEOL-compatible, higher precursor cost and residual $\text{Si-D}$/scattering) vs. high-temp LPCVD + wafer bonding (lowest loss, extra bonding/etch complexity).
6. **Tractability & What Would Unlock Progress:** Cost-effective, hydrogen-free low-temperature reactive sputtering or ALD/PECVD yielding stress-balanced ($<200\text{ MPa}$), thick ($>400\text{ nm}$) stoichiometric $\text{Si}_3\text{N}_4$ at $<350^\circ\text{C}$.
7. **Verification, Benchmarks & Falsifiability:** Propagation loss $<1\text{ dB/m}$ across C/O-bands in $>400\text{ nm}$ thick cores deposited at $\le 350^\circ\text{C}$ with zero film cracking.
8. **Cross-Disciplinary Dependencies:** Directly enables TFLN (`MAT-020`) and BTO (`MAT-021`) photonic interposers.
9. **Key References:**
   - EPFL photonic Damascene $\text{Si}_3\text{N}_4$ waveguides and anneal-free deuterated-silane low-loss processes, *Nature Communications* / *arXiv* (2021–2024).

---

---

### MAT-023 — Monolithic III-V Quantum-Dot Laser Integration on Silicon for Co-Packaged AI Optical I/O

- **Discipline:** Materials Science
- **Subfield:** Integrated Photonics & Optoelectronics
- **Problem Category:** Polar-on-Nonpolar Epitaxy & Dislocation Suppression
- **Status:** Active Research Frontier
- **Research Maturity:** Pilot Demonstration (UCSB / Industry)
- **AI Relevance:** On-Chip Light Sources for Co-Packaged AI Optics
- **Evidence Quality:** High (Peer-reviewed *Nature Photonics*, *Optica* 2022–2024)
- **Timeline Outlook:** 3–6 years for monolithic CMOS-scale laser integration
**Priority Score:** 3.95 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 4, Sci: 3.5, Auto: 4, Tract: 3.5, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 8/10 — Eliminates external laser-to-chip fiber coupling bottlenecks in dense AI optical I/O.
- **Compute Efficiency (Comp):** 9/10 — Enables multi-wavelength WDM comb lasers directly on silicon/SiN interposers.
- **Energy & Sustainability (Energy):** 8/10 — Lower coupling loss improves wall-plug efficiency of optical links.
- **Scientific Discovery (Sci):** 7/10 — Antiphase boundary and threading dislocation suppression in InAs/GaAs-on-Si.
- **Automation & Manufacturing (Auto):** 8/10 — Monolithic epitaxy replaces expensive individual die-bonding of InP lasers.
- **Tractability (Tract):** 7/10 — Quantum dots tolerate higher dislocation densities than quantum wells, but >85°C lifetime needs work.
- **Verifiability (Verif):** 8/10 — Threshold current density, wall-plug efficiency, and $>10,000$-hour aging at $85^\circ\text{C}$.
- **Cross-Domain Leverage:** Feeds optical power into TFLN (`MAT-020`) and BTO (`MAT-021`) modulators.

1. **Problem Statement & Core Bottleneck:** Silicon lacks a direct bandgap, requiring III-V (InAs/GaAs/InP) lasers for optical interconnects. Monolithic heteroepitaxy of III-V lasers on 300 mm silicon substrates suffers from 4–8% lattice mismatch, CTE mismatch, and polar-on-nonpolar antiphase domains, creating threading dislocations that degrade laser lifetime at data-center operating temperatures ($85^\circ\text{C}$).
2. **Why It Matters for AI Progress:** Co-packaged optics for AI clusters need thousands of wavelength-multiplexed laser channels; discrete external laser packaging limits scalability and increases insertion loss.
3. **Current State of Knowledge & Key Literature:** Quantum-dot (QD) active regions (e.g., InAs QDs on GaAs-on-Si) confine carriers in 3D, making them orders of magnitude more tolerant to threading dislocations than quantum wells. Recent demonstrations achieved low-threshold continuous-wave lasing and optical frequency combs on silicon, though dislocation densities ($\sim 10^6\text{ cm}^{-2}$) and thick buffer layers still complicate butt-coupling to Si/SiN waveguides.
4. **Root Causes & Failure Modes:** Threading dislocations act as non-radiative recombination centers that climb under high current injection and $85^\circ\text{C}$ operation; thick ($>2\text{ }\mu\text{m}$) GaAs/InP buffers crack due to CTE mismatch and block efficient optical coupling into underlying Si waveguides.
5. **Competing Approaches & Trade-Offs:** Monolithic QD epitaxy on Si (lowest wafer-scale cost, buffer-thickness coupling challenge) vs. heterogeneous wafer/die bonding of InP on SOI (commercialized, lower throughput and higher cost).
6. **Tractability & What Would Unlock Progress:** Aspect-ratio trapping (ART) and selective-area epitaxy growing defect-free ($<10^4\text{ cm}^{-2}$) QD lasers directly in-plane with Si/SiN waveguides without thick buffers.
7. **Verification, Benchmarks & Falsifiability:** Continuous-wave operation at $85^\circ\text{C}$ with $>25\%$ wall-plug efficiency, $<10\text{ mA}$ threshold, and extrapolated MTTF $>10^5$ hours.
8. **Cross-Disciplinary Dependencies:** Integrates with SiN (`MAT-022`), TFLN (`MAT-020`), and hybrid bonding (`MAT-009`).
9. **Key References:**
   - Monolithic InAs quantum-dot lasers and optical combs on silicon, *Nature Photonics* / *Optica* (2022–2024).

---

---

### MAT-024 — High-Angle Grain-Boundary Critical Current ($J_c$) Collapse in REBCO High-$T_c$ Superconducting Tapes

- **Discipline:** Materials Science
- **Subfield:** Superconducting Materials & Energy Infrastructure
- **Problem Category:** Grain-Boundary Weak Links & Vortex Pinning
- **Status:** Active Research Frontier
- **Research Maturity:** Industrial Coated Conductors (IBAD/RABiTS); High Cost
- **AI Relevance:** Compact Fusion Power & Lossless Data-Center Power Grids
- **Evidence Quality:** High (Peer-reviewed *Nature Materials* 2024, National MagLab, PMC)
- **Timeline Outlook:** 3–7 years for low-cost, high-$J_c$ coated conductors
**Priority Score:** 3.62 / 5.00 *(Cap: 3, Comp: 3, Energy: 5, Sci: 4, Auto: 3.5, Tract: 3, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 6/10 — Indirectly unlocks compact fusion and superconducting data-center power buses.
- **Compute Efficiency (Comp):** 6/10 — Enables zero-resistance power delivery to high-density AI racks.
- **Energy & Sustainability (Energy):** 10/10 — Critical for compact high-field fusion magnets and lossless grid transmission for AI.
- **Scientific Discovery (Sci):** 8/10 — Atomic-scale hole depletion, strain, and vortex pinning at cuprate grain boundaries.
- **Automation & Manufacturing (Auto):** 7/10 — Expensive IBAD/MOCVD biaxial texturing limits tape production throughput.
- **Tractability (Tract):** 6/10 — Artificial pinning centers ($\text{BaZrO}_3$) boost in-field $J_c$, but grain-boundary angle sensitivity remains intrinsic.
- **Verifiability (Verif):** 8/10 — Critical current density $J_c$ ($\text{MA/cm}^2$) at 4.2 K / 20 K in 14–30 T fields.
- **Cross-Domain Leverage:** Insights from cuprate/iron-based $J_c$ physics inform superconducting electronics.

1. **Problem Statement & Core Bottleneck:** Rare-earth barium copper oxide (REBCO, $\text{REBa}_2\text{Cu}_3\text{O}_{7-\delta}$) high-$T_c$ superconductors suffer an exponential collapse in critical current density ($J_c$) across grain boundaries with misorientation angles $>3^\circ\text{–}7^\circ$. Manufacturing long tapes therefore requires expensive biaxial texturing (IBAD or RABiTS) to keep every grain aligned within a few degrees.
2. **Why It Matters for AI Progress:** Compact tokamak fusion reactors (a major candidate for clean, baseload gigawatt power for future AI data centers) and lossless high-current DC power distribution depend on affordable, high-field REBCO magnets.
3. **Current State of Knowledge & Key Literature:** Recent 2022–2024 work (National MagLab, *Nature Materials* 2024 on high-$T_c$ depairing/grain-boundary physics) focused on thick-film MOCVD REBCO tapes with $\text{BaZrO}_3$ artificial pinning centers to maximize in-field $I_c$ at 4.2–20 K above 14–30 T, alongside Ca-doping strategies to relieve grain-boundary strain and hole depletion.
4. **Root Causes & Failure Modes:** Short coherence length ($\xi \sim 1\text{–}2\text{ nm}$) in cuprates makes superconductivity hypersensitive to atomic-scale lattice disorder, oxygen vacancies, and local band-bending/hole depletion at grain-boundary cores.
5. **Competing Approaches & Trade-Offs:** IBAD/MOCVD REBCO tapes (highest in-field $J_c$ at 20 K, $> \$100/\text{kA}\cdot\text{m}$ cost) vs. iron-based superconductors (less grain-boundary angle sensitivity, lower $T_c$ and lower maturity).
6. **Tractability & What Would Unlock Progress:** Grain-boundary chemical/electronic passivation (e.g., targeted over-doping at boundaries) relaxing the alignment tolerance from $3^\circ$ to $>15^\circ$, slashing tape manufacturing cost 10x.
7. **Verification, Benchmarks & Falsifiability:** Engineering critical current $J_e > 1,000\text{ A/mm}^2$ at 20 K, 20 T in tapes produced without expensive IBAD texturing.
8. **Cross-Disciplinary Dependencies:** Complements ambient-pressure superconductor discovery (`MAT-025`) and grid storage (`MAT-029`, `MAT-030`).
9. **Key References:**
   - National MagLab & *Nature Materials* studies on REBCO grain-boundary weak links, $\text{BaZrO}_3$ vortex pinning, and high-$T_c$ critical currents (2022–2024).


---

---

### MAT-025 — Ambient-Pressure High-$T_c$ / Room-Temperature Superconductor Stabilization Beyond Cuprates & High-Pressure Hydrides

- **Discipline:** Materials Science
- **Subfield:** Superconducting Materials & Condensed Matter
- **Problem Category:** Electron-Phonon Coupling & Kinetic Phase Stabilization
- **Status:** Grand Challenge (Unsolved)
- **Research Maturity:** Theoretical Screening & High-Pressure Anvil Proof-of-Concept
- **AI Relevance:** Zero-Loss AI Compute Interconnects & Grid Transmission
- **Evidence Quality:** High (Peer-reviewed *Nature*, *PNAS*, *APS* 2023–2025)
- **Timeline Outlook:** 10+ years (High-risk, transformative)
**Priority Score:** 3.53 / 5.00 *(Cap: 3.5, Comp: 3.5, Energy: 5, Sci: 5, Auto: 2, Tract: 1.5, Verif: 3.5)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 7/10 — Would eliminate resistive $I^2R$ heating across chips and data-center power buses.
- **Compute Efficiency (Comp):** 7/10 — Enables zero-loss superconducting interconnects and ultra-fast Josephson logic at 77–300 K.
- **Energy & Sustainability (Energy):** 10/10 — Eliminates grid transmission losses and cryogenic cooling overhead.
- **Scientific Discovery (Sci):** 10/10 — Holy grail of condensed matter physics; tests Eliashberg theory and unconventional pairing.
- **Automation & Manufacturing (Auto):** 4/10 — Current 200+ GPa superhydrides require diamond anvil cells.
- **Tractability (Tract):** 3/10 — Very low near-term tractability; LK-99 was debunked as $\text{Cu}_2\text{S}$ impurity artifact.
- **Verifiability (Verif):** 7/10 — Strict four-probe zero resistance, Meissner diamagnetism, and specific-heat jump.
- **Cross-Domain Leverage:** Directly drives AI-guided crystal discovery (`MAT-034`).

1. **Problem Statement & Core Bottleneck:** Known superconductors achieving $T_c > 200\text{ K}$ (superhydrides like $\text{LaH}_{10}$) require extreme pressures ($>100\text{–}200\text{ GPa}$) in diamond anvil cells, while the highest confirmed ambient-pressure $T_c$ remains stuck near $\sim 133\text{–}151\text{ K}$ in mercury-based cuprates (Hg-1223). Claims of ambient-pressure room-temperature superconductivity (e.g., LK-99 in 2023) failed replication.
2. **Why It Matters for AI Progress:** Ambient-pressure superconductivity above 77 K (or 300 K) in a ductile, processable material would revolutionize AI power delivery, superconducting digital logic, and fusion energy.
3. **Current State of Knowledge & Key Literature:** Following the 2023 LK-99 arXiv claim ($\text{Pb}_{10-x}\text{Cu}_x(\text{PO}_4)_6\text{O}$), *Nature* and independent labs traced the apparent resistance drop to $\text{Cu}_2\text{S}$ impurities, confirming pure LK-99 is an insulator. High-throughput DFT and *PNAS*/*APS* studies now screen ternary boron/hydride clathrates ($M_2XH_6$) and pressure-quenched cuprates/nickelates for metastable ambient-pressure high-$T_c$ phases.
4. **Root Causes & Failure Modes:** Light-element covalent/metallic hydrogen networks destabilize at ambient pressure; strong electron-phonon coupling often triggers Peierls or charge-density-wave lattice instabilities instead of superconductivity.
5. **Competing Approaches & Trade-Offs:** Pressure-quenched metastable hydrides/cuprates (experimental stabilization challenge) vs. AI-guided inverse design of ambient-pressure ternary/quaternary superconductors (`MAT-034`).
6. **Tractability & What Would Unlock Progress:** Kinetic stabilization (chemical pre-compression or epitaxial strain) of metallic hydrogen-rich or light-element covalent frameworks at $<1\text{ GPa}$.
7. **Verification, Benchmarks & Falsifiability:** Reproducible bulk zero resistance, verified Meissner magnetic flux expulsion, and thermodynamic specific-heat jump at $T_c > 200\text{ K}$ under ambient pressure across multiple independent labs.
8. **Cross-Disciplinary Dependencies:** Relies on generative crystal discovery (`MAT-034`) and autonomous synthesis (`MAT-035`).
9. **Key References:**
   - Independent replication and $\text{Cu}_2\text{S}$ impurity resolution of LK-99, *Nature* (2023–2024).
   - High-throughput DFT screening of near-ambient ternary hydrides and pressure-quenched Hg-1223, *PNAS* / *APS* (2023–2025).

---

---

### MAT-026 — Thermal Boundary Resistance (TBR) at GaN-on-Diamond & Diamond-on-Silicon Interfaces

- **Discipline:** Materials Science
- **Subfield:** Thermal Management & Wide-Bandgap Packaging
- **Problem Category:** Interfacial Phonon Scattering & Nucleation Dislocations
- **Status:** Active Research Frontier
- **Research Maturity:** Lab-to-Pilot (TDTR / GaN HEMT Demonstrations)
- **AI Relevance:** Direct High-Power-Density GPU/AI Accelerator Cooling
- **Evidence Quality:** High (Peer-reviewed *Nature Electronics*, *arXiv*, Stanford/Cardiff 2022–2024)
- **Timeline Outlook:** 3–6 years for commercial wafer-scale GaN/Si-on-diamond heat spreaders
**Priority Score:** 3.92 / 5.00 *(Cap: 4, Comp: 4, Energy: 4, Sci: 4, Auto: 3.5, Tract: 4, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 8/10 — Enables $>1,000\text{ W}$ per AI package without thermal throttling.
- **Compute Efficiency (Comp):** 8/10 — Lower junction temperatures reduce transistor leakage and boost clock stability.
- **Energy & Sustainability (Energy):** 8/10 — Reduces data-center chiller/pump energy by enabling higher coolant temperatures.
- **Scientific Discovery (Sci):** 8/10 — Acoustic/diffuse mismatch phonon transport across covalent-ionic interfaces.
- **Automation & Manufacturing (Auto):** 7/10 — CVD diamond growth temperatures ($>700^\circ\text{C}$) warp Si/GaN wafers.
- **Tractability (Tract):** 8/10 — Room-temperature Surface-Activated Bonding (SAB) and 3D nanopatterning cut TBR multi-fold.
- **Verifiability (Verif):** 8/10 — Time-Domain Thermoreflectance (TDTR) measuring $\text{TBR}_{\text{eff}}$ ($\text{m}^2\text{K/GW}$).
- **Cross-Domain Leverage:** Directly supports 3D-stacked logic/HBM thermal extraction (`MAT-009`).

1. **Problem Statement & Core Bottleneck:** Integrating CVD diamond ($\kappa > 1,500\text{–}2,000\text{ W/m}\cdot\text{K}$) onto silicon or GaN power/AI dies is bottlenecked by high Thermal Boundary Resistance (TBR) at the interface—often dominated by amorphous $\text{SiN}_x$/$\text{SiO}_x$ nucleation interlayers and fine-grained, defective initial diamond coalescence layers.
2. **Why It Matters for AI Progress:** Modern AI accelerators exceed $750\text{–}1,000\text{ W}$ per package; hotspot thermal resistance inside 3D-stacked chiplets limits clock frequencies and reliability more than total cooling capacity.
3. **Current State of Knowledge & Key Literature:** 2022–2024 studies (*arXiv*, Stanford, Cardiff) demonstrated room-temperature Surface-Activated Bonding (SAB) using hybrid $\text{SiO}_x$-Ar ion sources followed by annealing to form low-TBR Si-C-N networks, nanoscale interface trenching/3D nanopatterning reducing $\text{TBR}_{\text{eff}}$ multi-fold, and graphoepitaxial diamond-on-silicon texturing.
4. **Root Causes & Failure Modes:** Phonon vibrational density-of-states mismatch between diamond and Si/GaN; amorphous dielectric adhesion layers ($\kappa \sim 1\text{–}2\text{ W/m}\cdot\text{K}$) act as thermal blankets; sub-micron diamond grain boundaries near the growth interface scatter phonons.
5. **Competing Approaches & Trade-Offs:** Direct CVD diamond growth on GaN/Si (high thermal stress/bowing, nucleation layer TBR) vs. room-temperature SAB of polished single/poly-diamond wafers (low bow, requires sub-nm surface roughness $<0.5\text{ nm}$).
6. **Tractability & What Would Unlock Progress:** Sub-nanometer crystalline carbide/nitride bonding interlayers achieving $\text{TBR} < 5\text{ m}^2\text{K/GW}$ at wafer scale without high-temperature bowing.
7. **Verification, Benchmarks & Falsifiability:** TDTR-verified $\text{TBR} < 5\text{ m}^2\text{K/GW}$ across 200–300 mm bonded interfaces after 1,000 thermal cycles ($-40^\circ\text{C}$ to $150^\circ\text{C}$).
8. **Cross-Disciplinary Dependencies:** Complements liquid-metal TIMs (`MAT-027`) and diamond heteroepitaxy (`MAT-006`).
9. **Key References:**
   - Surface-activated bonding, 3D nanopatterning, and graphoepitaxy for GaN/diamond TBR reduction, *arXiv* / *Nature*-indexed studies (2022–2024).

---

---

### MAT-027 — Pump-Out, Copper Corrosion & Intermetallic Embrittlement in Gallium Liquid-Metal Thermal Interface Materials (TIMs)

- **Discipline:** Materials Science
- **Subfield:** Thermal Management & High-Power Packaging
- **Problem Category:** Liquid-Solid Intermetallic Corrosion & Rheology
- **Status:** Critical Packaging Bottleneck
- **Research Maturity:** Early Commercial (Enthusiast/Server TIMs); Long-Term Reliability Open
- **AI Relevance:** Direct High-TDP GPU/TPU Package Thermal Dissipation
- **Evidence Quality:** High (Peer-reviewed *Nature Materials*, *Nature Electronics*, NSF/Indium 2022–2024)
- **Timeline Outlook:** 2–4 years for 10-year-reliable LMEE / barrier-protected server TIMs
**Priority Score:** 3.98 / 5.00 *(Cap: 4, Comp: 4, Energy: 4, Sci: 3, Auto: 4.5, Tract: 4.5, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 8/10 — Prevents thermal throttling in $>800\text{ W}$ multi-chiplet AI accelerators.
- **Compute Efficiency (Comp):** 8/10 — Gallium LMs ($\kappa \sim 25\text{–}40\text{ W/m}\cdot\text{K}$) cut TIM thermal resistance vs. 3–8 W/m·K greases.
- **Energy & Sustainability (Energy):** 8/10 — Allows higher coolant temperatures and lower fan/pump power in data centers.
- **Scientific Discovery (Sci):** 6/10 — Metallurgy of $\text{CuGa}_2$ intermetallic growth and elastomer-LM composites.
- **Automation & Manufacturing (Auto):** 9/10 — Electrical shorting from LM squeeze-out and pump-out ruins data-center server yield.
- **Tractability (Tract):** 9/10 — Liquid Metal-Embedded Elastomers (LMEEs) and ALD/noble-metal diffusion barriers are advancing rapidly.
- **Verifiability (Verif):** 8/10 — Power-cycling pump-out tests, cross-sectional SEM for $\text{CuGa}_2$ dry-out, and thermal impedance ($\text{mm}^2\text{K/W}$).
- **Cross-Domain Leverage:** Directly protects large-format glass/organic AI packages (`MAT-010`).

1. **Problem Statement & Core Bottleneck:** Gallium-based liquid metals (EGaIn, Galinstan) offer superior thermal conductivity ($25\text{–}40\text{ W/m}\cdot\text{K}$) and near-zero interfacial contact resistance for high-power AI accelerators, but suffer from three severe reliability failures: (1) cyclic "pump-out" and gravitational pooling during die warpage; (2) aggressive gallium dissolution of Cu/Ni heat spreaders forming brittle $\text{CuGa}_2$ intermetallics (causing joint dry-out); and (3) catastrophic electrical shorting if liquid metal leaks onto passives.
2. **Why It Matters for AI Progress:** As AI GPUs push past 800–1,200 W TDP, polymer thermal greases hit a thermal impedance wall; reliable liquid-metal TIMs are essential to keep 3D-stacked dies below thermal limits over a 5–7 year data-center lifetime.
3. **Current State of Knowledge & Key Literature:** 2022–2024 literature highlights Liquid Metal-Embedded Elastomers (LMEEs) that trap microscale Ga-alloy droplets inside a compliant stretchable polymer matrix to prevent pump-out and electrical leakage, alongside ALD inert oxide or noble-metal diffusion barriers to block $\text{CuGa}_2$ intermetallic corrosion.
4. **Root Causes & Failure Modes:** Differential CTE warpage between Si die and Cu lid pumps low-viscosity LM out of the gap; Ga rapidly diffuses along Cu/Ni grain boundaries, consuming the liquid phase and raising its melting point until the joint dries out.
5. **Competing Approaches & Trade-Offs:** Pure LM + physical dam-and-fill + Ni/Au barrier (lowest thermal impedance, leak/dry-out risk) vs. LMEE composites (zero pump-out/leakage, slightly higher bulk thermal resistance) vs. indium solder TIMs (solid reliability, cracking under large-die warpage).
6. **Tractability & What Would Unlock Progress:** Self-healing, electrically insulating outer-shell LMEE composites with $\kappa_{eff} > 20\text{ W/m}\cdot\text{K}$ and zero Ga-Cu intermetallic reaction over 10,000 power cycles.
7. **Verification, Benchmarks & Falsifiability:** Thermal impedance $<5\text{ mm}^2\text{K/W}$ sustained over 5,000 power-on/off thermal cycles ($25\text{–}100^\circ\text{C}$) with zero IMC dry-out or dielectric breakdown.
8. **Cross-Disciplinary Dependencies:** Interacts with glass-core/package warpage (`MAT-010`) and GaN/diamond spreaders (`MAT-026`).
9. **Key References:**
   - Liquid Metal-Embedded Elastomers (LMEEs) and Ga-Cu intermetallic corrosion mitigation in high-power packaging, *Nature*-indexed / *NSF* / *Indium* literature (2022–2024).

---

---

### MAT-028 — Lithium Dendrite Wedge-Opening & Brittle Solid-Electrolyte Interphase (SEI) Fracture in Solid-State Batteries

- **Discipline:** Materials Science
- **Subfield:** Energy Storage & Solid-State Ionics
- **Problem Category:** Chemo-Mechanical Fracture & Interphase Ductility
- **Status:** Active Research Frontier
- **Research Maturity:** Lab-to-Pilot (Cell Prototyping)
- **AI Relevance:** High-Density Backup Power & Autonomous Robotics / Edge AI
- **Evidence Quality:** High (Peer-reviewed *Nature*, *Nature Materials*, *Science* 2023–2025)
- **Timeline Outlook:** 3–7 years for commercial high-rate solid-state batteries
**Priority Score:** 3.67 / 5.00 *(Cap: 3, Comp: 3, Energy: 4.5, Sci: 4.5, Auto: 3.5, Tract: 3.5, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 6/10 — Powers autonomous AI robotics, drones, and compact data-center UPS systems.
- **Compute Efficiency (Comp):** 6/10 — Indirectly supports mobile/edge AI compute runtime.
- **Energy & Sustainability (Energy):** 9/10 — Enables safe, $>400\text{–}500\text{ Wh/kg}$ lithium-metal energy storage.
- **Scientific Discovery (Sci):** 9/10 — Decoupled subsurface pore initiation vs. wedge-opening crack propagation physics.
- **Automation & Manufacturing (Auto):** 7/10 — Requires low-stack-pressure ($<1\text{–}5\text{ MPa}$) roll-to-roll solid-electrolyte processing.
- **Tractability (Tract):** 7/10 — 2025 *Nature* shift toward ductile multi-phase SEIs ($\text{Li}_3\text{N}$-rich) is promising.
- **Verifiability (Verif):** 8/10 — Critical current density ($\text{mA/cm}^2$), cryo-EM/X-ray CT crack imaging, and $>1,000$-cycle retention.
- **Cross-Domain Leverage:** Shares solid-state ionic transport physics with ECRAM (`MAT-017`).

1. **Problem Statement & Core Bottleneck:** Solid-state lithium-metal batteries (SSLBs) suffer internal short circuits at practical charging currents ($>3\text{–}5\text{ mA/cm}^2$) because lithium plates into subsurface pores and propagates as dry cracks through brittle ceramic electrolytes (e.g., LLZO, argyrodites), while rigid inorganic SEIs (e.g., pure $\text{LiF}$) fracture under local plating/stripping volume changes.
2. **Why It Matters for AI Progress:** Embodied AI (humanoids, autonomous drones, edge sensors) and fire-safe data-center backup power are energy-density limited by conventional Li-ion batteries.
3. **Current State of Knowledge & Key Literature:** *Nature* (2023) decoupled dendrite initiation (viscoplastic Li pressure inside subsurface pores) from propagation (dry wedge-opening fracture driven from the rear). In 2025, *Nature* studies showed that stiff, lithiophobic $\text{LiF}$ SEIs fracture at high areal capacities, driving a shift toward **ductile inorganic-rich SEIs** (e.g., $\text{Li}_3\text{N}$-composite or mixed ionic-electronic interlayers) that deform homogeneously.
4. **Root Causes & Failure Modes:** Slow Li viscoplastic creep builds GPa-level hydrostatic stress in surface microcracks; non-zero electronic conductivity in solid electrolytes reduces $\text{Li}^+$ internally; brittle SEIs crack during rapid stripping/voiding.
5. **Competing Approaches & Trade-Offs:** Rigid oxide electrolytes like LLZO (high stability, brittle fracture and high sintering cost) vs. sulfide argyrodites (soft/cold-pressable, narrow electrochemical window and $\text{H}_2\text{S}$ sensitivity) vs. ductile composite SEIs.
6. **Tractability & What Would Unlock Progress:** Self-healing, ductile, electronically insulating interphases paired with pore-free solid electrolytes operating at $<1\text{ MPa}$ stack pressure.
7. **Verification, Benchmarks & Falsifiability:** Dendrite-free cycling at $>5\text{ mA/cm}^2$ and $>4\text{ mAh/cm}^2$ areal capacity for $>1,000$ cycles at $25^\circ\text{C}$ and $<2\text{ MPa}$ stack pressure.
8. **Cross-Disciplinary Dependencies:** Shares interfacial ion-transport design with ECRAM (`MAT-017`) and Na-ion batteries (`MAT-029`).
9. **Key References:**
   - Dendrite initiation vs. wedge-opening propagation in solid electrolytes, *Nature* (2023).
   - Ductile inorganic-rich solid-electrolyte interphases for high-rate SSLBs, *Nature* (2025).

---

---

### MAT-029 — High-Voltage Structural Degradation & Lattice Breathing in Cobalt-Free Sodium-Ion Cathodes for AI Grid Storage

- **Discipline:** Materials Science
- **Subfield:** Grid-Scale Energy Storage
- **Problem Category:** Phase Transition & Transition-Metal Redox Stability
- **Status:** Active Research Frontier
- **Research Maturity:** Early Commercialization (CATL / Pilot Grid Cells)
- **AI Relevance:** Low-Cost, Supply-Chain-Resilient Data-Center Power Buffering
- **Evidence Quality:** High (Peer-reviewed *Nature Energy*, *Nature Materials* 2023–2025)
- **Timeline Outlook:** 2–5 years for widespread stationary grid deployment
**Priority Score:** 3.62 / 5.00 *(Cap: 2.5, Comp: 2.5, Energy: 5, Sci: 4, Auto: 4, Tract: 4, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 5/10 — Indirectly enables gigawatt-scale AI data centers co-located with intermittent renewables.
- **Compute Efficiency (Comp):** 5/10 — Stabilizes power quality for AI training clusters.
- **Energy & Sustainability (Energy):** 10/10 — Eliminates Li and Co supply bottlenecks for multi-hour data-center storage.
- **Scientific Discovery (Sci):** 8/10 — Reversible lattice-oxygen redox, entropy stabilization, and solvent co-intercalation.
- **Automation & Manufacturing (Auto):** 8/10 — Drop-in compatibility with existing Li-ion gigafactory lines.
- **Tractability (Tract):** 8/10 — Cobalt-free pouch cells recently reached $\sim 200\text{–}206\text{ Wh/kg}$ in *Nature Energy*.
- **Verifiability (Verif):** 8/10 — Pouch-cell energy density (Wh/kg), $>5,000$-cycle retention, and $/kWh cost.
- **Cross-Domain Leverage:** Complements long-duration redox flow batteries (`MAT-030`).

1. **Problem Statement & Core Bottleneck:** Replacing lithium and cobalt with earth-abundant sodium, iron, and manganese in grid-scale batteries is gated by irreversible phase transitions, severe "lattice breathing" volume changes, and oxygen release at high voltages ($>4.0\text{ V}$), which cause rapid capacity fade and lower energy density compared to LFP.
2. **Why It Matters for AI Progress:** Hyperscale AI data centers require multi-hundred-megawatt stationary storage to buffer renewable energy and grid peaks; sodium-ion decouples storage cost from lithium/cobalt volatility.
3. **Current State of Knowledge & Key Literature:** 2023–2025 *Nature Energy* and *Nature Materials* papers demonstrated cobalt-free Fe/Mn layered oxides with iron-mediated lattice-oxygen redox achieving $\sim 200\text{–}206\text{ Wh/kg}$ in practical pouch cells, single-phase $\text{Na}_x\text{V}_2(\text{PO}_4)_3$ variants reaching $\sim 3.7\text{ V}$, and reversible solvent co-intercalation acting as subnano-pillars for ultrafast kinetics.
4. **Root Causes & Failure Modes:** Large $\text{Na}^+$ ionic radius induces destructive P2–O2 phase gliding; $\text{Mn}^{3+}$ Jahn-Teller distortion dissolves transition metals; moisture sensitivity of layered Na-oxides complicates electrode processing.
5. **Competing Approaches & Trade-Offs:** Layered Fe/Mn oxides (high energy density, air sensitivity and phase-gliding fade) vs. polyanionic phosphates like NFPP (excellent $>5,000$-cycle life, lower energy density) vs. Prussian blue analogues (low cost, crystal-water defects).
6. **Tractability & What Would Unlock Progress:** High-entropy or honeycomb-ordered Fe/Mn cathodes eliminating P2–O2 phase transitions while maintaining air stability and $>3.5\text{ V}$ average voltage.
7. **Verification, Benchmarks & Falsifiability:** $>200\text{ Wh/kg}$ cell-level energy density, $>80\%$ capacity retention after 5,000 cycles at $25^\circ\text{C}$, and pack cost $< \$50/\text{kWh}$.
8. **Cross-Disciplinary Dependencies:** Pairs with organic redox flow batteries (`MAT-030`) for multi-duration AI grid storage.
9. **Key References:**
   - Cobalt-free Na-ion cathodes, iron-mediated oxygen redox, and reversible co-intercalation, *Nature Energy* / *Nature Materials* (2023–2025).

---

---

### MAT-030 — Active-Species Crossover & Membrane Selectivity-Conductivity Trade-Off in Organic Redox Flow Batteries

- **Discipline:** Materials Science
- **Subfield:** Long-Duration Grid Energy Storage
- **Problem Category:** Molecular Sieving Membranes & Radical Stability
- **Status:** Active Research Frontier
- **Research Maturity:** Lab-to-Pilot (kW-Scale Prototypes)
- **AI Relevance:** Multi-Day Renewable Baseload Power for AI Data Centers
- **Evidence Quality:** High (Peer-reviewed *Nature Energy* 2022–2024)
- **Timeline Outlook:** 4–8 years for gigawatt-hour LDES commercialization
**Priority Score:** 3.42 / 5.00 *(Cap: 2.5, Comp: 2.5, Energy: 5, Sci: 4, Auto: 3, Tract: 3.5, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 5/10 — Enables 10–100+ hour renewable power buffering for remote AI campuses.
- **Compute Efficiency (Comp):** 5/10 — Supports 24/7 clean baseload operation of AI training clusters.
- **Energy & Sustainability (Energy):** 10/10 — Replaces scarce vanadium with earth-abundant C/H/N/O organic electrolytes.
- **Scientific Discovery (Sci):** 8/10 — Sub-nanometer microporous polymer sieving and organic radical dimerization stability.
- **Automation & Manufacturing (Auto):** 6/10 — Scalable synthesis of microporous membranes and stable electrolytes.
- **Tractability (Tract):** 7/10 — Sulfonated spirobifluorene microporous membranes showed strong crossover suppression in *Nature Energy*.
- **Verifiability (Verif):** 8/10 — Capacity fade rate ($\%/\text{day}$), area-specific resistance ($\Omega\cdot\text{cm}^2$), and $>100\text{ mA/cm}^2$ cycling.
- **Cross-Domain Leverage:** Complements Na-ion (`MAT-029`) for 4–8 hour vs. 10–100 hour storage.

1. **Problem Statement & Core Bottleneck:** Aqueous organic redox flow batteries (AORFBs) decouple power and energy for long-duration grid storage, but suffer irreversible capacity fade from active-species crossover through ion-exchange membranes and chemical degradation (e.g., hydrolysis, disproportionation) of organic anolytes/catholytes over multi-year calendar lifetimes.
2. **Why It Matters for AI Progress:** AI data centers running 24/7 on solar/wind require multi-day (10–100 hour) long-duration energy storage (LDES) where lithium-ion batteries are economically prohibitive.
3. **Current State of Knowledge & Key Literature:** 2022–2024 *Nature Energy* studies introduced subnanometer size-sieving microporous polymer membranes (e.g., sulfonated spirobifluorene networks) that pass $\text{K}^+/\text{Cl}^-$ ions freely while blocking larger organic molecules, alongside modular TEMPO-dimer catholytes operating stably at mild pH (pH 9) and $>100\text{ mA/cm}^2$.
4. **Root Causes & Failure Modes:** Conventional Nafion membranes swell in aqueous electrolytes, opening $>2\text{ nm}$ channels that leak organic redox couples; radical intermediates undergo side reactions at extreme pH.
5. **Competing Approaches & Trade-Offs:** Aqueous organic RFBs (safe, low cost, chemical degradation/crossover limits) vs. all-vanadium RFBs (commercial, 20-year life, high vanadium cost and supply volatility) vs. iron-air batteries (ultra-low cost, low round-trip efficiency).
6. **Tractability & What Would Unlock Progress:** Zero-swelling sub-nanometer microporous membranes with $<0.1\text{ }\Omega\cdot\text{cm}^2$ area resistance and molecularly engineered electrolytes with $<0.01\%/\text{day}$ calendar fade.
7. **Verification, Benchmarks & Falsifiability:** $<1\%/\text{year}$ capacity fade over 10,000 cycles at $>100\text{ mA/cm}^2$ and $>75\%$ round-trip energy efficiency.
8. **Cross-Disciplinary Dependencies:** Directly benefits from AI-driven molecular discovery (`MAT-034`).
9. **Key References:**
   - Size-sieving microporous membranes and organic radical electrolytes for AORFBs, *Nature Energy* (2022–2024).

---

---

### MAT-031 — Parasitic Nucleation & Selectivity Breakdown in Sub-5nm Area-Selective Atomic Layer Deposition (AS-ALD)

- **Discipline:** Materials Science
- **Subfield:** Atomic-Scale Semiconductor Manufacturing
- **Problem Category:** Surface Chemistry & Edge Placement Error (EPE)
- **Status:** Active Industry Bottleneck
- **Research Maturity:** Pilot Fab Integration (Sub-5nm Logic/BEOL)
- **AI Relevance:** Direct Sub-3nm / CFET Transistor & Interconnect Yield
- **Evidence Quality:** High (Peer-reviewed *Chemistry of Materials*, *Nature*-family 2022–2024)
- **Timeline Outlook:** 2–5 years for $>10\text{ nm}$ selective thickness at $<10^{-4}$ defectivity
**Priority Score:** 4.15 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 4, Sci: 4, Auto: 4.5, Tract: 4, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 8/10 — Eliminates Edge Placement Error (EPE) in sub-5nm GAA/CFET and self-aligned vias.
- **Compute Efficiency (Comp):** 9/10 — Enables tighter via/gate pitches without lithography overlay shorts.
- **Energy & Sustainability (Energy):** 8/10 — Cuts multi-patterning EUV lithography masks and chemical waste.
- **Scientific Discovery (Sci):** 8/10 — Surface-dependent precursor physisorption, SAM degradation, and ALD/ALE supercycles.
- **Automation & Manufacturing (Auto):** 9/10 — Bottom-up self-alignment directly improves automated fab yield.
- **Tractability (Tract):** 8/10 — Inherent selectivity + periodic ALE "supercycles" are showing strong thickness gains.
- **Verifiability (Verif):** 8/10 — Selectivity parameter ($S > 0.99$), XPS/AFM island density on non-growth areas, and EPE yield.
- **Cross-Domain Leverage:** Enables 2D high-$\kappa$ (`MAT-003`), Ru/Mo vias (`MAT-008`), and 3D DRAM (`MAT-013`).

1. **Problem Statement & Core Bottleneck:** As transistor and interconnect dimensions shrink below 5 nm, lithographic Edge Placement Error (EPE) causes fatal shorts. Area-Selective ALD (AS-ALD) aims to deposit dielectrics or metals bottom-up only on target surfaces, but selectivity breaks down after ~2–5 nm of growth as precursors physisorb onto defects in Self-Assembled Monolayer (SAM) or small-molecule inhibitors, nucleating parasitic islands.
2. **Why It Matters for AI Progress:** Continued transistor density scaling for AI accelerators (GAA nanosheets, CFETs, sub-20nm BEOL vias) is physically blocked by EPE unless bottom-up AS-ALD replaces top-down subtractive alignment.
3. **Current State of Knowledge & Key Literature:** 2022–2024 *Chemistry of Materials* and *Nature* studies advanced thermally stable small-molecule inhibitors resistant to $\text{H}_2\text{O}$/plasma co-reactants, inherent precursor-surface selectivity, and **ALD/ALE supercycles** that periodically etch away stray nuclei on non-growth regions before they coalesce.
4. **Root Causes & Failure Modes:** SAM pinholes and thermal desorption above $250\text{–}300^\circ\text{C}$; lateral overgrowth ("mushrooming") from growth areas onto adjacent non-growth surfaces; reactive plasma radicals stripping inhibitor molecules.
5. **Competing Approaches & Trade-Offs:** Inhibitor/SAM-blocked AS-ALD (broad material applicability, finite cycle limit) vs. inherent surface-selective ALD (simpler flow, narrow material pairs) vs. ALD/ALE supercycles (thickest selectivity, longer fab cycle time).
6. **Tractability & What Would Unlock Progress:** Self-regenerating vapor-phase small-molecule inhibitors stable to $400^\circ\text{C}$ combined with real-time *in-situ* quartz-crystal/optical selectivity control.
7. **Verification, Benchmarks & Falsifiability:** $>10\text{ nm}$ selective film thickness with $<10^{-4}$ defectivity ($<1$ stray nucleus per $\mu\text{m}^2$) on 300 mm patterned GAA/BEOL wafers.
8. **Cross-Disciplinary Dependencies:** Directly paired with ALE (`MAT-033`) and 2D high-$\kappa$ nucleation (`MAT-003`).
9. **Key References:**
   - Reviews and studies on AS-ALD selectivity breakdown, small-molecule inhibitors, and ALD/ALE supercycles, *Chemistry of Materials* / *Nature Electronics* (2022–2024).

---

---

### MAT-032 — Kinetic Trapping & Defect Density ($<0.01\text{ cm}^{-2}$) in High-$\chi$ Block Copolymer Directed Self-Assembly (DSA)

- **Discipline:** Materials Science
- **Subfield:** Sub-10nm Lithography & Nanopatterning
- **Problem Category:** Polymer Thermodynamics & Kinetic Defect Annihilation
- **Status:** Active Industry Challenge
- **Research Maturity:** Pilot Fab Co-Patterning (EUV + DSA, imec)
- **AI Relevance:** Sub-10nm Pitch Logic/Memory Patterning & EUV Stochastic Rectification
- **Evidence Quality:** High (Peer-reviewed *ACS Nano*, *PNAS*, imec 2022–2024)
- **Timeline Outlook:** 2–5 years for HVM EUV-DSA rectification
**Priority Score:** 3.77 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 3.5, Sci: 3.5, Auto: 4.5, Tract: 3.5, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 7/10 — Enables sub-10nm pitch line/space and contact-hole arrays beyond single-exposure EUV.
- **Compute Efficiency (Comp):** 8/10 — Rectifies EUV photon shot-noise line-edge roughness (LER), tightening $V_T$ variance.
- **Energy & Sustainability (Energy):** 7/10 — Reduces energy-intensive High-NA EUV multi-patterning exposures.
- **Scientific Discovery (Sci):** 7/10 — Activation energy barriers for dislocation/disclination annihilation in high-$\chi$ BCPs.
- **Automation & Manufacturing (Auto):** 9/10 — Defect density must drop below $0.01\text{ defects/cm}^2$ for fab HVM.
- **Tractability (Tract):** 7/10 — Hybrid EUV-DSA rectification and sequential brush grafting are closing the defect gap.
- **Verifiability (Verif):** 8/10 — Automated CD-SEM defectivity ($<0.01\text{ cm}^{-2}$) and LER ($<1.5\text{ nm}$).
- **Cross-Domain Leverage:** Supports dense DRAM (`MAT-012`), ACNT (`MAT-005`), and BEOL (`MAT-007`) patterning.

1. **Problem Statement & Core Bottleneck:** Directed Self-Assembly (DSA) of high-$\chi$ block copolymers (BCPs) can multiply sub-10nm lithographic pitches and heal EUV stochastic roughness, but kinetic trapping of dislocations and disclinations during microphase separation keeps defect densities orders of magnitude above the $<0.01\text{ defects/cm}^2$ high-volume manufacturing (HVM) threshold.
2. **Why It Matters for AI Progress:** High-NA EUV lithography suffers from photon shot noise at sub-10nm dimensions; EUV-DSA co-patterning offers a cost-effective path to ultra-dense, low-variability AI logic and HBM/DRAM arrays.
3. **Current State of Knowledge & Key Literature:** 2022–2024 studies (*ACS Nano*, *PNAS*, imec) showed that coarse EUV guiding templates can rectify stochastic placement errors and LER for sub-15nm line/space and sub-30nm contact holes, while sequential homopolymer brush grafting and solvent/thermal annealing lower defect annihilation barriers in high-$\chi$ BCPs.
4. **Root Causes & Failure Modes:** High Flory-Huggins interaction parameter ($\chi$) polymers needed for $<10\text{ nm}$ pitches have high glass-transition temperatures and slow chain reptation, trapping topological defects; mismatch between polymer blocks causes uneven plasma etch resistance.
5. **Competing Approaches & Trade-Offs:** PS-$b$-PMMA (mature, hits pitch wall at ~12–14 nm) vs. high-$\chi$ Si-containing BCPs (sub-10nm pitch, slow kinetics and complex etch/annealing) vs. High-NA EUV multi-patterning (high cost, no kinetic trapping).
6. **Tractability & What Would Unlock Progress:** High-$\chi$ BCPs with fast-annealing low-viscosity blocks and built-in etch-contrast elements (e.g., sequential infiltration synthesis) achieving $<0.01\text{ cm}^{-2}$ defects in $<60\text{ s}$ anneals.
7. **Verification, Benchmarks & Falsifiability:** $<0.01\text{ defects/cm}^2$ across 300 mm wafers at $<14\text{ nm}$ pitch with $>30\%$ LER reduction over bare EUV templates.
8. **Cross-Disciplinary Dependencies:** Feeds into ALE pattern transfer (`MAT-033`) and AS-ALD (`MAT-031`).
9. **Key References:**
   - High-$\chi$ block copolymer defect annihilation kinetics and EUV-DSA rectification, *ACS Nano* / *PNAS* / imec (2022–2024).

---

---

### MAT-033 — Isotropic, Infinite-Selectivity, Damage-Free Atomic Layer Etching (ALE) for CFETs & 500-Layer 3D NAND

- **Discipline:** Materials Science
- **Subfield:** Atomic-Scale Semiconductor Manufacturing
- **Problem Category:** Surface Ligand Chemistry & Sub-Surface Damage
- **Status:** Active Industry Bottleneck
- **Research Maturity:** Early Production (GAA Channel Release); Scaling to CFET/3D NAND
- **AI Relevance:** Direct 3D NAND Weight Storage & Stacked CFET AI Logic
- **Evidence Quality:** High (Peer-reviewed *JVST*, *Nature*-family, Lam Research/PPPL 2022–2024)
- **Timeline Outlook:** 2–5 years for CFET and 500-layer 3D NAND HVM
**Priority Score:** 4.05 / 5.00 *(Cap: 4, Comp: 4, Energy: 3.5, Sci: 4, Auto: 4.5, Tract: 4, Verif: 4.5)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 8/10 — Required for vertical CFET logic stacking and 400–500+ layer 3D NAND.
- **Compute Efficiency (Comp):** 8/10 — Ångström-level channel release prevents $V_T$ variability in stacked nanosheets.
- **Energy & Sustainability (Energy):** 7/10 — Damage-free interfaces reduce carrier scattering and leakage.
- **Scientific Discovery (Sci):** 8/10 — Thermal ligand-exchange and fluorination/oxidation self-limiting surface reactions.
- **Automation & Manufacturing (Auto):** 9/10 — Replaces directional RIE inside $>100:1$ aspect-ratio 3D cavities.
- **Tractability (Tract):** 8/10 — Thermal ALE of SiGe/Si and $\text{SiO}_2/\text{Si}_3\text{N}_4$ is advancing rapidly.
- **Verifiability (Verif):** 9/10 — Etch-per-cycle (EPC $\sim$ Å), selectivity ratio ($>100:1$), and TEM sub-surface damage checks.
- **Cross-Domain Leverage:** Directly enables AS-ALD supercycles (`MAT-031`), Ru/Mo interconnect etch (`MAT-008`), and 2D contacts (`MAT-002`).

1. **Problem Statement & Core Bottleneck:** Vertical CFET logic (stacking n- and p-nanosheets) and 400–500+ layer 3D NAND ($>100:1$ aspect ratios) require lateral, isotropic removal of sacrificial layers with Ångström-level control, near-infinite selectivity ($>100:1$), and zero sub-surface crystal damage—tasks where energetic ion-beam RIE fails.
2. **Why It Matters for AI Progress:** Stacked CFETs double AI logic density, while ultra-tall 3D NAND provides the terabyte-scale fast storage feeding AI training pipelines.
3. **Current State of Knowledge & Key Literature:** 2022–2024 *JVST* and industry publications highlight **thermal and radical-based isotropic ALE** using alternating gas-phase fluorination/oxidation and ligand-exchange volatilization to release SiGe/Si nanosheets, recess 3D NAND word-lines for Mo/W replacement, and trim stray nuclei in AS-ALD supercycles.
4. **Root Causes & Failure Modes:** Mass-transport diffusion limits reactants at the bottom of $>100:1$ aspect-ratio channels, causing etch loading effects; non-volatile fluoride/halide residues roughen channel surfaces; residual radicals oxidize adjacent high-$\kappa$ or 2D layers.
5. **Competing Approaches & Trade-Offs:** Wet chemical selective etching (high throughput, capillary collapse of delicate nanosheets) vs. thermal vapor-phase ALE (zero capillary collapse, slower etch-per-cycle and precursor transport limits).
6. **Tractability & What Would Unlock Progress:** Fast-diffusing, residue-free thermal ALE ligand chemistries achieving $>100:1$ selectivity between Si/SiGe, $\text{SiO}_2/\text{Si}_3\text{N}_4$, and metals at $<300^\circ\text{C}$.
7. **Verification, Benchmarks & Falsifiability:** $<1\text{ Å}$ roughness, $>100:1$ etch selectivity, $<2\%$ loading non-uniformity across $>100:1$ aspect ratios, and zero TEM-detectable crystal damage.
8. **Cross-Disciplinary Dependencies:** Forms a unified Atomic Layer Processing (ALP) loop with AS-ALD (`MAT-031`).
9. **Key References:**
   - Thermal and radical-based isotropic ALE for 3D NAND and CFETs, *Journal of Vacuum Science & Technology (JVST)* / *Nature*-family (2022–2024).

---

---

### MAT-034 — The Synthesizability & Kinetic Stability Gap in AI-Driven Generative Materials Discovery (GNoME / MatterGen)

- **Discipline:** Materials Science
- **Subfield:** Computational & AI-Driven Materials Discovery
- **Problem Category:** Thermodynamic Hull vs. Kinetic Reaction Pathways
- **Status:** Active Research Frontier
- **Research Maturity:** Large-Scale Foundation Models (*Nature* 2023–2025)
- **AI Relevance:** Meta-Accelerator for All AI Hardware, Battery & Superconductor Materials
- **Evidence Quality:** High (Peer-reviewed *Nature* 2023 & 2025, *ACS* Cheetham/Seshadri 2024)
- **Timeline Outlook:** 3–6 years for kinetics-aware generative synthesis planning
**Priority Score:** 4.28 / 5.00 *(Cap: 4, Comp: 4, Energy: 4, Sci: 5, Auto: 4.5, Tract: 4, Verif: 4.5)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 8/10 — Accelerates discovery of new dielectrics, conductors, electrolytes, and superconductors.
- **Compute Efficiency (Comp):** 8/10 — Replaces brute-force DFT screening with property-conditioned diffusion models.
- **Energy & Sustainability (Energy):** 8/10 — Directly targets battery, solar, and low-power electronic materials.
- **Scientific Discovery (Sci):** 10/10 — Bridges zero-Kelvin DFT convex hulls with real finite-temperature synthesis kinetics.
- **Automation & Manufacturing (Auto):** 9/10 — Feeds directly into autonomous robotic synthesis labs (`MAT-035`).
- **Tractability (Tract):** 8/10 — Higher-accuracy functionals ($r^2\text{SCAN}$) and reaction-pathway ML models are rapidly improving hit rates.
- **Verifiability (Verif):** 9/10 — Experimental synthesis hit rate ($\%$), XRD phase purity, and $r^2\text{SCAN}$ hull-flip audits.
- **Cross-Domain Leverage:** Force-multiplier across every materials problem (`MAT-001` through `MAT-033`).

1. **Problem Statement & Core Bottleneck:** AI models like GNoME (2.2M predicted crystals, 381k on the convex hull) and generative diffusion models like MatterGen can propose millions of thermodynamically plausible crystals, but **zero-Kelvin DFT stability does not equal physical synthesizability**. Models neglect kinetic nucleation barriers, competing intermediate phases, precursor reactivity, and metastable phases, while baseline PBE functionals suffer 13–26% "hull flips" under higher-fidelity $r^2\text{SCAN}$ audits.
2. **Why It Matters for AI Progress:** AI-for-Science promises to compress 20-year materials discovery cycles (for HBM dielectrics, solid electrolytes, or superconductors) to months—but only if predicted materials can actually be synthesized in a lab.
3. **Current State of Knowledge & Key Literature:** Following GNoME (*Nature*, Nov 2023) and MatterGen (*Nature*, early 2025), materials chemists (Cheetham & Seshadri, 2024) and $r^2\text{SCAN}$ thermodynamic audits exposed hull-flip error rates and element-substitution redundancy. Newer pipelines integrate ML synthesizability scores and multi-step reaction-pathway prediction.
4. **Root Causes & Failure Modes:** Static 0 K DFT ignores configurational/vibrational entropy, defects, and solvent/gas-phase chemical potentials; modeling transition states and nucleation kinetics across multi-component phase diagrams is computationally intractable with standard DFT.
5. **Competing Approaches & Trade-Offs:** Brute-force hull screening (GNoME: huge coverage, low functional specificity) vs. conditioned generative diffusion (MatterGen: targeted properties, requires post-hoc synthesis filtering) vs. ML interatomic potentials (MACE/CHGNet) for finite-temperature molecular dynamics.
6. **Tractability & What Would Unlock Progress:** Differentiable, physics-informed generative models conditioned jointly on target properties ($T_c$, $\kappa$, $\sigma_{ion}$), $r^2\text{SCAN}$-level thermodynamics, and kinetically accessible precursor reaction trees.
7. **Verification, Benchmarks & Falsifiability:** $>75\%$ experimental phase-pure synthesis hit rate on out-of-distribution generative targets verified by automated XRD/Rietveld refinement.
8. **Cross-Disciplinary Dependencies:** Closed-loop partner of autonomous self-driving labs (`MAT-035`).
9. **Key References:**
   - Merchant et al., "Scaling deep learning for materials discovery" (GNoME), *Nature* 624, 80–85 (2023).
   - MatterGen generative inorganic materials discovery, *Nature* (2025); Cheetham & Seshadri critique & $r^2\text{SCAN}$ audits (2024).

---

---

### MAT-035 — The Characterization & Processing-Structure-Property Bottleneck in Autonomous Self-Driving Laboratories (SDLs)

- **Discipline:** Materials Science
- **Subfield:** Autonomous Synthesis & Lab Robotics
- **Problem Category:** In-Line Metrology & Microstructure Automation
- **Status:** Active Research Frontier
- **Research Maturity:** First-Generation Platforms (LBNL A-Lab, *Nature* 2023)
- **AI Relevance:** Closed-Loop AI Scientist Embodiment
- **Evidence Quality:** High (Peer-reviewed *Nature* 2023, *ACS* 2024–2025)
- **Timeline Outlook:** 3–6 years for thin-film & device-grade autonomous SDLs
**Priority Score:** 4.22 / 5.00 *(Cap: 4, Comp: 3.5, Energy: 4, Sci: 5, Auto: 5, Tract: 4, Verif: 4)*

**8 AI Impact Dimensions:**
- **Capability Scaling (Cap):** 8/10 — Closes the loop between AI material hypotheses and physical hardware validation.
- **Compute Efficiency (Comp):** 7/10 — Active learning reduces wasted experiments by 10x–100x.
- **Energy & Sustainability (Energy):** 8/10 — Accelerates discovery of low-carbon battery, catalyst, and semiconductor materials.
- **Scientific Discovery (Sci):** 10/10 — Turns failed syntheses into structured negative data to refine thermodynamic/kinetic models.
- **Automation & Manufacturing (Auto):** 10/10 — Core bottleneck of robotic materials science is characterization and thin-film processing.
- **Tractability (Tract):** 8/10 — In-situ XRD, automated Rietveld refinement, and modular SDLs are advancing rapidly.
- **Verifiability (Verif):** 8/10 — Throughput (samples/day), phase-purity yield (A-Lab: 36/57), and autonomous device FOMs.
- **Cross-Domain Leverage:** Directly closes the loop for `MAT-034` and all semiconductor/battery discovery.

1. **Problem Statement & Core Bottleneck:** While AI models propose thousands of candidate materials per second, autonomous Self-Driving Laboratories (SDLs) are bottlenecked by two physical gaps: (1) **offline characterization queues** (XRD, TEM, electrical/ionic testing) that cannot keep pace with synthesis or handle air-sensitive/messy intermediates; and (2) the **processing-structure-property gap**—robots can automate powder mixing, but cannot yet autonomously optimize thin-film microstructures, defect densities, and device interfaces.
2. **Why It Matters for AI Progress:** Without high-throughput, closed-loop experimental validation, AI-driven materials discovery (`MAT-034`) remains open-loop and cannot rapidly deliver new chips, memories, or batteries.
3. **Current State of Knowledge & Key Literature:** LBNL's A-Lab (*Nature*, Dec 2023) combined Materials Project/GNoME data, NLP-extracted recipes, and active learning to autonomously synthesize 36/57 target inorganic powders in 17 days using automated XRD/Rietveld refinement. 2024–2025 evaluations (*ACS*, *Knowable*, *Nature*-indexed) highlight the shift toward *in-situ*/*in-line* characterization and multi-objective Bayesian optimization learning from failed syntheses.
4. **Root Causes & Failure Modes:** Sequential sample transfer to analytical instruments creates throughput bottlenecks; automated XRD Rietveld refinement struggles with unknown impurity phases or amorphous intermediates; powder synthesis fails to predict thin-film epitaxial/interfacial properties.
5. **Competing Approaches & Trade-Offs:** Bulk powder robotic labs (high throughput, limited to ceramics/battery powders) vs. cluster-tool thin-film/ALD SDLs (directly relevant to semiconductors/photonics, much higher capital cost and slower cycle time).
6. **Tractability & What Would Unlock Progress:** Universal *in-situ* multimodal characterization (synchrotron-free fast XRD + Raman + automated electrical/optical probing) integrated directly into thin-film PVD/ALD cluster SDLs.
7. **Verification, Benchmarks & Falsifiability:** $>100$ closed-loop synthesis-characterization-learning cycles per week for both bulk powders and epitaxial/ALD thin films with $>90\%$ automated phase-identification accuracy.
8. **Cross-Disciplinary Dependencies:** Directly executes candidates from `MAT-034` across `MAT-001` through `MAT-033`.
9. **Key References:**
   - Szymanski et al., "An autonomous laboratory for the accelerated synthesis of novel materials" (A-Lab), *Nature* 624, 86–91 (2023).
   - 2024–2025 evaluations of SDL characterization and processing-structure-property bottlenecks, *ACS* / *Nature*-indexed reviews.

---

## 12. Neuroscience Open Problems (`NEURO-001` – `NEURO-035`)

### NEURO-001 — Biological Credit Assignment and the Weight Transport Problem

- **Discipline:** Neuroscience
- **Subfield:** Synaptic Plasticity & Theoretical Neuroscience
- **Problem Category:** Algorithmic / Circuit-Level Learning Mechanism
- **Status:** Open (Active Theoretical & Experimental Investigation)
- **Research Maturity:** Hypothesis-Rich / Partial Circuit Models
- **AI Relevance:** Very High (Local, Asynchronous, Hardware-Friendly Deep Learning)
- **Evidence Quality:** High (Theoretical proofs + emerging cortical circuit evidence)
- **Timeline Outlook:** 3–7 years for definitive cortical mechanism
**Priority Score:** 3.96 / 5.00 *(Cap: 3.8, Comp: 4, Energy: 4.5, Sci: 4.2, Auto: 3.5, Tract: 3.8, Verif: 4)*

#### 1. Core Problem Statement
In artificial neural networks, backpropagation solves spatial credit assignment across deep hierarchies by transporting the exact transpose ($W^T$) of forward synaptic weights to backward error pathways. In mammalian cortex, feedforward and feedback projections use physically separate axonal and synaptic populations, with no known biological mechanism to copy exact synaptic weights between distinct neurons—the "weight transport problem." How biological circuits assign credit across many cortical layers using only locally available signals remains unresolved.

#### 2. Current State of Knowledge & Key Literature
- **Lillicrap et al. (2020)**, *"Backpropagation and the brain"*, *Nature Reviews Neuroscience* 21, 335–346 — Synthesizes why exact weight transport is biologically implausible and reviews local alternatives including feedback alignment, target propagation, and equilibrium propagation.
- **Lillicrap et al. (2016)**, *"Random synaptic feedback weights support error backpropagation for deep learning"*, *Nature Communications* 7, 13276 — Showed that fixed random feedback matrices can align forward weights in shallow/moderate networks, though scaling to ImageNet-level tasks degrades.
- **Akrout et al. (2019)**, *"Deep learning without weight transport"*, *NeurIPS* — Demonstrated weight mirroring and Kolen-Pollack algorithms that approximate $W^T$ locally without explicit weight copying.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Simple feedback alignment fails to scale reliably to deep convolutional or transformer-scale architectures on complex benchmarks.
- Experimental neuroscience lacks simultaneous, synapse-resolved measurements of feedforward and feedback weights in behaving animals during learning to confirm whether cortex uses weight mirroring, target propagation, or non-gradient heuristics.

#### 4. Potential Computational & AI Principles
- **Decoupled, Asynchronous Local Learning:** Eliminating global backward locking enables layer-local updates, reducing memory traffic and activation-storage overhead in neuromorphic and edge accelerators.
- **Implicit Error Signals:** Computing learning signals from local differences in neural activity states rather than explicit scalar error gradients.

#### 5. Silicon Transferability & Caveats
Biological alternatives to weight transport (e.g., feedback alignment, target propagation) are **not** yet proven to match or outperform standard backpropagation on large-scale vision or language benchmarks. On GPU/TPU hardware optimized for dense matrix transposes, avoiding weight transport offers little advantage; its value is primarily for analog, in-memory, or neuromorphic silicon where symmetric backward wiring is physically expensive.

#### 6. Proposed Research Directions & Experiments
- Combine two-photon voltage/calcium imaging across L2/3 and L5/6 with optogenetic perturbation of feedback axons during perceptual learning to test whether feedback perturbations induce sign-aligned plasticity.
- Benchmark local weight-mirroring and contrastive-Hebbian rules on modern residual and attention architectures under strict memory-bandwidth constraints.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Causal demonstration that perturbing top-down cortical feedback alters bottom-up synaptic weights in a manner consistent with gradient-approximating credit assignment.
- Computational: Local learning rules matching >95% of backprop accuracy on ImageNet-1K and mid-scale sequence modeling without activation caching.

#### 8. Cross-Disciplinary Dependencies
- Neuromorphic hardware design (local memory co-location), optogenetics/connectomics (feedback-to-feedforward wiring motifs), and optimization theory.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 7.5
- **Compute/Data Efficiency (Comp):** 8.0
- **Energy/Hardware Efficiency (Energy):** 9.0
- **Scientific Discovery (Sci):** 8.5
- **Autonomy/Embodied Control (Auto):** 7.0
- **Tractability (Tract):** 7.5
- **Verifiability (Verif):** 8.0
- **Safety/Alignment/Interpretability (Safety):** 6.5
- **Priority Score:** `0.20(7.5) + 0.15(8.0) + 0.15(9.0) + 0.15(8.5) + 0.15(7.0) + 0.10(7.5) + 0.10(8.0) = 7.95`

---

---

### NEURO-002 — Dendritic Computation and Burst-Dependent Credit Assignment

- **Discipline:** Neuroscience
- **Subfield:** Cellular & Computational Neuroscience
- **Problem Category:** Subcellular Computation & Plasticity
- **Status:** Open (Active Experimental Testing)
- **Research Maturity:** Strong Biophysical Models / Partial In Vivo Validation
- **AI Relevance:** High (Multiplexed Forward/Error Signaling)
- **Evidence Quality:** High (Peer-reviewed Nature Neuroscience & modeling studies)
- **Timeline Outlook:** 2–5 years
**Priority Score:** 3.81 / 5.00 *(Cap: 3.5, Comp: 3.8, Energy: 4, Sci: 4.2, Auto: 3.8, Tract: 3.8, Verif: 3.8)*

#### 1. Core Problem Statement
Cortical pyramidal neurons possess electrotonically compartmentalized basal dendrites (receiving feedforward sensory input) and apical tuft dendrites (receiving top-down contextual/feedback input). How single neurons multiplex forward inference and top-down credit-assignment signals simultaneously—without corrupting ongoing perception—remains an open mechanistic and computational problem.

#### 2. Current State of Knowledge & Key Literature
- **Payeur, Guerguiev, Zenke, Richards, & Naud (2021)**, *"Burst-dependent synaptic plasticity can coordinate learning in hierarchical circuits"*, *Nature Neuroscience* 24(7), 1010–1019 — Proposed that high-frequency somatic spike bursts triggered by apical dendritic plateau potentials serve as a multiplexed channel for top-down error signals, enabling deep credit assignment without separate backward passes.
- **Larkum (2013)**, *"A cellular mechanism for cortical associations: an organizing principle for the cerebral cortex"*, *Trends in Neurosciences* 36(3), 141–151 — Established BAC firing (backpropagation-activated calcium spike firing) as a coincidence detector between apical and basal inputs.
- **Sacramento et al. (2018)**, *"Dendritic cortical microcircuits approximate the backpropagation algorithm"*, *NeurIPS* — Formulated dendritic predictive-coding microcircuits using somatostatin/VIP interneurons.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- In vivo causal proof that burst-rate changes directly encode signed prediction errors across deep cortical hierarchies during complex tasks is still incomplete.
- Dendritic plateau potentials also support non-learning functions (attention, perceptual gating), making it hard to disentangle inference from plasticity.

#### 4. Potential Computational & AI Principles
- **Multiplexed Dual-Stream Neurons:** Replacing scalar point neurons with two-compartment units that carry both inference (event rate) and credit (burst probability) on the same wire.
- **Local Phase-Free Learning:** Avoiding alternating forward/backward phases by using dendritic compartments to compute local error differences continuously.

#### 5. Silicon Transferability & Caveats
Two-compartment dendritic models are **not** proven to outperform standard point-neuron ANNs on GPU clusters; simulating dendritic nonlinearities adds per-neuron FLOPs. Their potential advantage lies in event-based neuromorphic chips or continuous-time recurrent networks where phase-locked backpropagation is infeasible.

#### 6. Proposed Research Directions & Experiments
- Dual-plane two-photon imaging of apical tuft calcium spikes and somatic spikes in V1/V2/PPC during hierarchical visuomotor learning.
- Scale burst-dependent plasticity rules to deep spiking networks on temporal sequence benchmarks.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Selective silencing of apical-dendrite-targeting feedback alters burst probability and halts downstream plasticity without abolishing baseline sensory responses.
- Computational: Two-compartment SNNs achieving competitive accuracy on sequential/continual benchmarks with zero backward-pass phase.

#### 8. Cross-Disciplinary Dependencies
- Subcellular biophysics, inhibitory interneuron circuit mapping (SOM/VIP/PV), and neuromorphic circuit engineering.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 7.0
- **Compute/Data Efficiency (Comp):** 7.5
- **Energy/Hardware Efficiency (Energy):** 8.0
- **Scientific Discovery (Sci):** 8.5
- **Autonomy/Embodied Control (Auto):** 7.5
- **Tractability (Tract):** 7.5
- **Verifiability (Verif):** 7.5
- **Safety/Alignment/Interpretability (Safety):** 6.0
- **Priority Score:** `0.20(7.0) + 0.15(7.5) + 0.15(8.0) + 0.15(8.5) + 0.15(7.5) + 0.10(7.5) + 0.10(7.5) = 7.65`

---

---

### NEURO-003 — Three-Factor Hebbian and Neuromodulated Plasticity Rules

- **Discipline:** Neuroscience
- **Subfield:** Synaptic Plasticity & Reinforcement Learning
- **Problem Category:** Temporal Credit Assignment
- **Status:** Open (Mechanistic Details & Scaling Unresolved)
- **Research Maturity:** Well-Established Concept / Active Molecular & Circuit Dissection
- **AI Relevance:** High (Sample-Efficient Online RL & Continual Adaptation)
- **Evidence Quality:** High (Peer-reviewed physiological & theoretical work)
- **Timeline Outlook:** 3–6 years
**Priority Score:** 3.91 / 5.00 *(Cap: 3.8, Comp: 4, Energy: 4.2, Sci: 3.8, Auto: 4.2, Tract: 3.8, Verif: 3.5)*

#### 1. Core Problem Statement
Classical two-factor Hebbian plasticity (pre- and postsynaptic co-activity) cannot incorporate behavioral outcomes (reward, punishment, surprise) that arrive hundreds of milliseconds to seconds later. While three-factor rules combine local **eligibility traces** with delayed global **neuromodulators** (dopamine, acetylcholine, norepinephrine), how multiple overlapping eligibility traces with distinct molecular timescales interact with spatially heterogeneous neuromodulator release to scale to high-dimensional behavior remains unclear.

#### 2. Current State of Knowledge & Key Literature
- **Frémaux & Gerstner (2016)**, *"Neuromodulated spike-timing-dependent plasticity, and theory of three-factor learning rules"*, *Frontiers in Neural Circuits* 9:85 — Formalized neo-Hebbian three-factor plasticity and eligibility traces as biological analogues of TD($\lambda$).
- **Gerstner, Lehmann, Liakoni, Corneil, & Brea (2018)**, *"Eligibility traces and plasticity on behavioral time scales: experimental support of neoHebbian three-factor learning rules"*, *Frontiers in Neural Circuits* 12:53 — Synthesized experimental evidence (e.g., Yagishita et al. in striatum) showing seconds-long synaptic eligibility windows gated by dopamine.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Eligibility traces have high variance in high-dimensional action/state spaces compared to backpropagation-through-time (BPTT).
- It is unknown how the brain prevents spurious credit assignment when multiple actions and stimuli overlap within the same 1–5 second eligibility window.

#### 4. Potential Computational & AI Principles
- **O(1)-Memory Online Temporal Credit Assignment:** Eligibility traces enable streaming, online reinforcement learning without storing full trajectory histories for BPTT.
- **Multi-Timescale Trace Hierarchies:** Combining fast and slow molecular traces to bridge variable reward delays.

#### 5. Silicon Transferability & Caveats
In standard deep RL, three-factor / REINFORCE-style eligibility traces suffer from high gradient variance and are **not** competitive with actor-critic BPTT or PPO on complex benchmarks unless paired with strong structural priors or critic baselines.

#### 6. Proposed Research Directions & Experiments
- Map the exact biochemical decay constants of CaMKII/PKA/cAMP eligibility traces across cortical vs. striatal synapses.
- Test hybrid architectures pairing local three-factor traces with learned dendritic/critic baselines in embodied agents.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Quantifying trace-gating specificity across simultaneous neuromodulators (DA + ACh + NE).
- Computational: Online streaming RL agents matching BPTT sample efficiency on partially observable delayed-reward tasks.

#### 8. Cross-Disciplinary Dependencies
- Molecular neurobiology, reinforcement learning theory (variance reduction), and neuromorphic on-chip learning.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 7.5
- **Compute/Data Efficiency (Comp):** 8.0
- **Energy/Hardware Efficiency (Energy):** 8.5
- **Scientific Discovery (Sci):** 7.5
- **Autonomy/Embodied Control (Auto):** 8.5
- **Tractability (Tract):** 7.5
- **Verifiability (Verif):** 7.0
- **Safety/Alignment/Interpretability (Safety):** 6.5
- **Priority Score:** `0.20(7.5) + 0.15(8.0) + 0.15(8.5) + 0.15(7.5) + 0.15(8.5) + 0.10(7.5) + 0.10(7.0) = 7.75`

---

---

### NEURO-004 — Behavioral Timescale Synaptic Plasticity (BTSP) and One-Shot Learning

- **Discipline:** Neuroscience
- **Subfield:** Hippocampal Physiology & Learning Theory
- **Problem Category:** One-Shot / Few-Shot Plasticity
- **Status:** Open (Generality Beyond Hippocampus Unknown)
- **Research Maturity:** Strong Experimental Discovery in CA1 / Early Computational Modeling
- **AI Relevance:** High (Rapid One-Shot Binding Without Destructive Interference)
- **Evidence Quality:** High (Science 2017 & follow-up studies)
- **Timeline Outlook:** 2–5 years
**Priority Score:** 3.80 / 5.00 *(Cap: 3.8, Comp: 4.2, Energy: 3.8, Sci: 3.8, Auto: 3.8, Tract: 3.8, Verif: 3.5)*

#### 1. Core Problem Statement
Unlike millisecond-scale STDP requiring many repetitions, **Behavioral Timescale Synaptic Plasticity (BTSP)** modifies hippocampal CA1 synapses across an asymmetric, seconds-long window around a dendritic plateau potential, enabling single-trial place-field formation. Whether BTSP operates as a general principle in neocortex—and how a system using seconds-wide one-shot plasticity avoids catastrophic interference across experiences—remains an open problem.

#### 2. Current State of Knowledge & Key Literature
- **Bittner, Milstein, Grienberger, Romani, & Magee (2017)**, *"Behavioral time scale synaptic plasticity underlies CA1 place fields"*, *Science* 357(6355), 1033–1036 (DOI: `10.1126/science.aan3846`) — Discovered that dendritic plateau potentials induce rapid, bidirectional weight changes over seconds-long behavioral timescales.
- **Milstein et al. (2021)**, *"Bidirectional synaptic plasticity rapidly modifies hippocampal representations"*, *eLife* 10:e73046 — Showed BTSP can both potentiate and depress synapses depending on prior synaptic weight, preventing saturation.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- The instructive signal triggering plateau potentials (entorhinal cortex + neuromodulation) is only partially characterized outside spatial navigation.
- Weight-dependent bidirectional saturation rules help stability in CA1, but scaling BTSP to deep associative networks without erasing prior memories is unproven.

#### 4. Potential Computational & AI Principles
- **Weight-Dependent One-Shot Binding:** Plasticity rules where the sign and magnitude of update depend on current weight state, enabling bounded, single-trial memory formation.
- **Event-Triggered Behavioral Windows:** Using rare, salient plateau events to bind preceding and succeeding multi-second context.

#### 5. Silicon Transferability & Caveats
BTSP is **not** yet proven to outperform modern gradient-based few-shot or in-context learning (e.g., transformer attention KV-caches) on general AI tasks. Its niche is continual, non-parametric associative memory in sparse recurrent networks.

#### 6. Proposed Research Directions & Experiments
- Test for BTSP-like plateau-driven plasticity in neocortical associative areas (e.g., retrosplenial, prefrontal cortex).
- Evaluate BTSP-inspired bounded weight updates in sparse Hopfield / associative memory benchmarks.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Direct demonstration of seconds-scale plateau-induced plasticity in neocortex during non-spatial episodic learning.
- Computational: One-shot associative recall capacity and interference resistance vs. standard Hopfield/attention baselines.

#### 8. Cross-Disciplinary Dependencies
- Dendritic biophysics, associative memory theory, and continual learning benchmarks.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 7.5
- **Compute/Data Efficiency (Comp):** 8.5
- **Energy/Hardware Efficiency (Energy):** 7.5
- **Scientific Discovery (Sci):** 7.5
- **Autonomy/Embodied Control (Auto):** 7.5
- **Tractability (Tract):** 7.5
- **Verifiability (Verif):** 7.0
- **Safety/Alignment/Interpretability (Safety):** 6.0
- **Priority Score:** `0.20(7.5) + 0.15(8.5) + 0.15(7.5) + 0.15(7.5) + 0.15(7.5) + 0.10(7.5) + 0.10(7.0) = 7.55`

---

---

### NEURO-005 — Structural Plasticity, Spine Turnover, and Dynamic Sparse Wiring

- **Discipline:** Neuroscience
- **Subfield:** Synaptic & Structural Plasticity
- **Problem Category:** Network Topology & Sparse Optimization
- **Status:** Open
- **Research Maturity:** Rich In Vivo Imaging Data / Early Algorithmic Analogues
- **AI Relevance:** Medium-High (Dynamic Sparse Training & Hardware-Efficient Pruning)
- **Evidence Quality:** High (Longitudinal two-photon microscopy)
- **Timeline Outlook:** 3–6 years
**Priority Score:** 3.59 / 5.00 *(Cap: 3.2, Comp: 4, Energy: 4.2, Sci: 3.5, Auto: 3, Tract: 3.8, Verif: 3.5)*

#### 1. Core Problem Statement
Unlike standard ANNs that optimize fixed dense weight matrices (or prune once post-training), the mammalian brain operates at extreme sparsity (<1–5% local connectivity) while continuously forming and eliminating dendritic spines (synaptogenesis and pruning) throughout life. How local activity, metabolic cost, and learning signals coordinate structural rewiring to discover optimal sparse topologies without global gradient access is poorly understood.

#### 2. Current State of Knowledge & Key Literature
- **Holtmaat & Svoboda (2009)**, *"Experience-dependent structural synaptic plasticity in the mammalian brain"*, *Nature Reviews Neuroscience* 10, 647–658 — Established how sensory experience drives rapid spine formation and selective stabilization.
- **Mocanu et al. (2018)**, *"Scalable training of artificial neural networks with adaptive sparse connectivity inspired by network science"*, *Nature Communications* 9, 2383 (SET algorithm) — Showed dynamic prune-and-regrow training can match dense networks at a fraction of parameters.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Biological spine turnover occurs even in the absence of overt learning, raising questions about whether it serves exploration, homeostatic maintenance, or continual capacity allocation.
- Current dynamic sparse training (DST) algorithms in ML often still require dense gradient computation or struggle on modern transformer attention blocks without hardware-specific block sparsity.

#### 4. Potential Computational & AI Principles
- **Co-Optimization of Topology and Weights:** Jointly evolving graph structure and synaptic strength under strict wiring-length and energy budgets.
- **Stochastic Structural Exploration:** Using baseline turnover as a regularizer and structural search mechanism.

#### 5. Silicon Transferability & Caveats
Fine-grained unstructured sparsity is **not** natively efficient on current GPU tensor cores, which favor dense or 2:4 structured blocks. Biological structural plasticity only translates to compute savings on sparse-native accelerators or neuromorphic hardware.

#### 6. Proposed Research Directions & Experiments
- Longitudinal connectomics + functional imaging to track which new spines survive and which are pruned during skill acquisition.
- Develop hardware-aware block-sparse dynamic rewiring rules for LLMs and vision models.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Predictive model of single-spine survival probability from local dendritic activity and neuromodulator state.
- Computational: Wall-clock speedup and memory reduction on sparse-aware hardware at iso-accuracy with dense models.

#### 8. Cross-Disciplinary Dependencies
- Longitudinal two-photon imaging, graph theory, and sparse hardware architecture.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 6.5
- **Compute/Data Efficiency (Comp):** 8.0
- **Energy/Hardware Efficiency (Energy):** 8.5
- **Scientific Discovery (Sci):** 7.0
- **Autonomy/Embodied Control (Auto):** 6.0
- **Tractability (Tract):** 7.5
- **Verifiability (Verif):** 7.0
- **Safety/Alignment/Interpretability (Safety):** 6.0
- **Priority Score:** `0.20(6.5) + 0.15(8.0) + 0.15(8.5) + 0.15(7.0) + 0.15(6.0) + 0.10(7.5) + 0.10(7.0) = 7.15`

---

---

### NEURO-006 — Dale’s Law, Excitation-Inhibition (E/I) Balance, and Homeostatic Stability

- **Discipline:** Neuroscience
- **Subfield:** Circuit Dynamics & Plasticity
- **Problem Category:** Stability-Plasticity Tradeoff
- **Status:** Open
- **Research Maturity:** Well-Characterized Phenomenon / Active Theoretical Synthesis
- **AI Relevance:** Medium-High (Stable Recurrent Training & Continual Adaptation)
- **Evidence Quality:** High (Experimental & computational literature)
- **Timeline Outlook:** 3–5 years
**Priority Score:** 3.55 / 5.00 *(Cap: 3, Comp: 3.5, Energy: 3.8, Sci: 3.8, Auto: 3.5, Tract: 4, Verif: 3.8)*

#### 1. Core Problem Statement
Biological neurons obey Dale’s Law (a neuron is strictly excitatory or inhibitory) and maintain tight excitation-inhibition (E/I) balance via fast inhibitory plasticity and slow homeostatic synaptic scaling. How cortical circuits coordinate rapid Hebbian plasticity with slow homeostatic mechanisms to prevent runaway excitation or silent collapse—without erasing newly learned representations—remains an open problem.

#### 2. Current State of Knowledge & Key Literature
- **Turrigiano (2012)**, *"Homeostatic synaptic plasticity: local and global mechanisms for stabilizing neuronal function"*, *Cold Spring Harbor Perspectives in Biology* 4(1):a005736 — Detailed synaptic scaling and intrinsic excitability regulation.
- **Vogels et al. (2011)**, *"Inhibitory plasticity balances excitation and inhibition in sensory pathways and memory networks"*, *Science* 334(6062), 1569–1573 — Showed inhibitory STDP can self-organize E/I balance and gate memory expression.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Multiplicative synaptic scaling operates on hours-to-days timescales, yet networks remain stable during rapid second-to-minute learning; the exact division of labor between fast inhibitory plasticity and slow scaling is unresolved.
- Enforcing Dale's Law in ANNs often impairs optimization unless specialized parameterization (e.g., Cornford et al., 2021) is used.

#### 4. Potential Computational & AI Principles
- **Self-Stabilizing Recurrent Networks:** Local E/I balance rules that prevent gradient explosion/vanishing in continuous-time RNNs without LayerNorm or gradient clipping.
- **Inhibitory Gating of Memory:** Storing memories in balanced E/I ensembles that remain silent until disinhibited.

#### 5. Silicon Transferability & Caveats
Standard deep learning already achieves stability cheaply via LayerNorm, RMSNorm, and AdamW; Dale’s Law itself is **not** proven to confer computational superiority over unconstrained signed weights on digital silicon.

#### 6. Proposed Research Directions & Experiments
- Test how cell-type-specific inhibitory plasticity (PV vs. SOM) interacts with excitatory LTP in vivo.
- Benchmark E/I-balanced recurrent layers against standard normalization in long-horizon continuous-time sequence tasks.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Dissecting causal roles of PV vs. SOM plasticity in preventing runaway activity during learning.
- Computational: Stable training of deep/recurrent networks over arbitrary horizons without external normalization layers.

#### 8. Cross-Disciplinary Dependencies
- Cellular neurophysiology, dynamical systems stability theory, and RNN optimization.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 6.0
- **Compute/Data Efficiency (Comp):** 7.0
- **Energy/Hardware Efficiency (Energy):** 7.5
- **Scientific Discovery (Sci):** 7.5
- **Autonomy/Embodied Control (Auto):** 7.0
- **Tractability (Tract):** 8.0
- **Verifiability (Verif):** 7.5
- **Safety/Alignment/Interpretability (Safety):** 6.5
- **Priority Score:** `0.20(6.0) + 0.15(7.0) + 0.15(7.5) + 0.15(7.5) + 0.15(7.0) + 0.10(8.0) + 0.10(7.5) = 7.10`

---

---

### NEURO-007 — Astrocytic and Tripartite Synapse Modulation of Computation

- **Discipline:** Neuroscience
- **Subfield:** Neuro-Glial Interactions & Systems Neuroscience
- **Problem Category:** Non-Neuronal Computation & Metaplasticity
- **Status:** Open (Emerging Paradigm)
- **Research Maturity:** Early Computational Formalization / Active Experimental Discovery
- **AI Relevance:** Medium (Multi-Timescale Context & Memory Stabilization)
- **Evidence Quality:** Moderate-High (Growing physiological & modeling evidence)
- **Timeline Outlook:** 5–10 years
**Priority Score:** 3.25 / 5.00 *(Cap: 3, Comp: 3.2, Energy: 3.2, Sci: 4, Auto: 3, Tract: 3, Verif: 3.2)*

#### 1. Core Problem Statement
Classical neuroscience and AI treat neurons as the sole computational units, ignoring astrocytes—glial cells that ensheathe hundreds of thousands of synapses ("tripartite synapses") and integrate local activity via slow intracellular $\text{Ca}^{2+}$ waves. Whether astrocytes perform essential, non-redundant computations (such as slow temporal buffering, metaplasticity, or regional gain control) that neuron-only architectures cannot easily replicate remains open.

#### 2. Current State of Knowledge & Key Literature
- **Kozachkov, Slotine, & Krotov (2023)** / **Neuron-Astrocyte modeling (EBRAINS/NEST)** — Recent computational frameworks formalize astrocytic calcium dynamics as slow-timescale state variables providing higher-order interactions and stabilizing recurrent circuits.
- **Santello, Toni, & Volterra (2019)**, *"Astrocyte function from information processing to cognition and cognitive impairment"*, *Nature Neuroscience* 22, 154–166 — Reviewed how astrocytic gliotransmission modulates synaptic plasticity and contextual memory.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Causal manipulation of astrocyte $\text{Ca}^{2+}$ signaling without perturbing metabolic support (lactate shuttle, glutamate clearance) is experimentally difficult.
- Computational models of tripartite synapses are often small-scale and lack rigorous comparison against neuron-only RNNs with heterogeneous time constants.

#### 4. Potential Computational & AI Principles
- **Spatially Coupled Slow Context Fields:** A slower, diffusion-coupled network layer that modulates fast synaptic plasticity and gates memory consolidation across local neighborhoods.
- **Metaplastic Stabilization:** Slow glial state variables protecting critical synapses from catastrophic forgetting.

#### 5. Silicon Transferability & Caveats
Astrocytic dynamics are **not** yet proven to offer computational advantages over standard multi-timescale recurrent units (e.g., LSTMs, State-Space Models) or elastic weight consolidation in silicon.

#### 6. Proposed Research Directions & Experiments
- Simultaneous two-photon imaging of neuronal spikes and astrocytic $\text{Ca}^{2+}$ microdomains during multi-task learning.
- Controlled ablation studies comparing tripartite-inspired ANNs against multi-timescale SSMs on continual learning benchmarks.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Demonstrating that selective disruption of astrocytic GPCR signaling impairs specific cognitive computations while leaving neuronal metabolism intact.
- Computational: Statistically significant continual-learning or noise-robustness gains over parameter-matched neuron-only baselines.

#### 8. Cross-Disciplinary Dependencies
- Glial biology, multi-scale simulation (NEST/NEURON), and continual learning theory.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 6.0
- **Compute/Data Efficiency (Comp):** 6.5
- **Energy/Hardware Efficiency (Energy):** 6.5
- **Scientific Discovery (Sci):** 8.0
- **Autonomy/Embodied Control (Auto):** 6.0
- **Tractability (Tract):** 6.0
- **Verifiability (Verif):** 6.5
- **Safety/Alignment/Interpretability (Safety):** 5.5
- **Priority Score:** `0.20(6.0) + 0.15(6.5) + 0.15(6.5) + 0.15(8.0) + 0.15(6.0) + 0.10(6.0) + 0.10(6.5) = 6.55`

---

---

### NEURO-008 — Systems Consolidation and Hippocampal-Neocortical Replay

- **Discipline:** Neuroscience
- **Subfield:** Memory Systems & Sleep Physiology
- **Problem Category:** Continual Learning & Generative Consolidation
- **Status:** Open
- **Research Maturity:** Strong Theoretical Framework (CLS) / Active Circuit Dissection
- **AI Relevance:** Very High (Solving Catastrophic Forgetting & Generative Replay)
- **Evidence Quality:** High (Peer-reviewed Nature, Neuron, TICS)
- **Timeline Outlook:** 3–6 years
**Priority Score:** 4.04 / 5.00 *(Cap: 4.2, Comp: 4.2, Energy: 3.8, Sci: 4, Auto: 4.2, Tract: 3.8, Verif: 3.8)*

#### 1. Core Problem Statement
Mammalian brains rapidly encode episodic experiences in the hippocampus and gradually consolidate structured knowledge into neocortex via sleep-dependent sharp-wave ripples and replay, without suffering catastrophic forgetting of old skills. How the brain selects *which* experiences to replay, compresses and interleaves them with prior neocortical schemas, and avoids overwriting old knowledge during offline consolidation remains unresolved.

#### 2. Current State of Knowledge & Key Literature
- **Kumaran, Hassabis, & McClelland (2016)**, *"What learning systems do intelligent agents need? Complementary learning systems theory updated"*, *Trends in Cognitive Sciences* 20(7), 512–534 — Updated CLS theory to show replay is prioritized by reward, novelty, and goal relevance rather than uniform passive transfer.
- **McClelland, McNaughton, & O'Reilly (1995)**, *"Why there are complementary learning systems in the hippocampus and neocortex"*, *Psychological Review* 102(3), 419–457 — Foundational dual-system architecture explaining interleaved learning.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- How the hippocampus-neocortex loop generates *generative* (recombined/novel) replay rather than verbatim playback—and how neocortex integrates replayed patterns without an explicit rehearsal buffer of all past data—is not fully understood.
- AI experience replay buffers scale poorly in memory and compute for lifelong agents.

#### 4. Potential Computational & AI Principles
- **Dual-Speed Complementary Architectures:** Coupling a fast, high-capacity episodic key-value store with a slow parametric world model.
- **Prioritized Generative Sleep Cycles:** Offline phases that synthesize compressed, interleaved pseudo-samples from latent models to consolidate skills and prune redundant weights.

#### 5. Silicon Transferability & Caveats
In AI, generative replay often suffers from "model collapse" or compounding generator errors over many tasks, whereas storing raw data in external RAG/vector databases is trivial and exact on silicon. Biological replay may partly reflect physical storage limits of brain tissue rather than an algorithmic optimum when cheap SSD/RAM is available.

#### 6. Proposed Research Directions & Experiments
- Record simultaneous hippocampal CA1 ripples and neocortical L2/3/L5 ensembles across natural sleep cycles during multi-task continual learning.
- Test generative-replay + synaptic-importance hybrids in multimodal foundation models under strict memory caps.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Causal perturbation of prioritized replay sequences selectively impairs generalization while sparing rote recall.
- Computational: Zero-forgetting continual learning across 50+ sequential tasks with bounded memory footprint.

#### 8. Cross-Disciplinary Dependencies
- Sleep neurobiology, generative modeling, and continual learning theory.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 8.5
- **Compute/Data Efficiency (Comp):** 8.5
- **Energy/Hardware Efficiency (Energy):** 7.5
- **Scientific Discovery (Sci):** 8.0
- **Autonomy/Embodied Control (Auto):** 8.5
- **Tractability (Tract):** 7.5
- **Verifiability (Verif):** 7.5
- **Safety/Alignment/Interpretability (Safety):** 7.0
- **Priority Score:** `0.20(8.5) + 0.15(8.5) + 0.15(7.5) + 0.15(8.0) + 0.15(8.5) + 0.10(7.5) + 0.10(7.5) = 8.05`

---

---

### NEURO-009 — Activity-Silent vs. Persistent Attractor Working Memory

- **Discipline:** Neuroscience
- **Subfield:** Cognitive & Computational Neuroscience
- **Problem Category:** Short-Term Memory & Energy Efficiency
- **Status:** Open (Active Debate)
- **Research Maturity:** Competing Models with Empirical Support for Both
- **AI Relevance:** High (Energy-Efficient Context & Latent State Maintenance)
- **Evidence Quality:** High (Peer-reviewed TICS, Nature Neuroscience)
- **Timeline Outlook:** 2–5 years
**Priority Score:** 3.76 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 4.5, Sci: 3.8, Auto: 3.5, Tract: 3.8, Verif: 3.2)*

#### 1. Core Problem Statement
Working memory was classically modeled as persistent, elevated firing in prefrontal attractor networks. However, neural recordings frequently show silent delay periods where stored items can still be decoded via external "impulse" perturbations ("activity-silent" working memory), likely mediated by short-term synaptic facilitation (e.g., residual presynaptic calcium). How the brain dynamically arbitrates between metabolically expensive persistent firing and low-power activity-silent synaptic traces—and how silent traces are protected from interference—remains open.

#### 2. Current State of Knowledge & Key Literature
- **Stokes (2015)**, *"'Activity-silent' working memory in prefrontal cortex: a dynamic coding framework"*, *Trends in Cognitive Sciences* 19(7), 394–405 — Proposed dynamic coding and latent short-term synaptic states as energy-saving alternatives to continuous persistent firing.
- **Mongillo, Barak, & Tsodyks (2008)**, *"Synaptic theory of working memory"*, *Science* 319(5869), 1543–1546 — Formalized calcium-mediated short-term synaptic facilitation for working memory maintenance.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Direct in vivo measurement of short-term synaptic calcium traces across intact prefrontal populations during working memory delays is technically challenging.
- Activity-silent storage is vulnerable to overwriting by intervening inputs unless protected by orthogonal subspaces or gating.

#### 4. Potential Computational & AI Principles
- **Fast-Weight / Synaptic Context Buffers:** Storing short-term context in transient fast-weight updates rather than maintaining large active KV-caches or continuous RNN activations.
- **On-Demand Reactivation:** Paying compute/energy cost only when a latent trace is queried.

#### 5. Silicon Transferability & Caveats
Fast-weight programmers and linear attention already implement mathematically related mechanisms; on digital GPUs, KV-cache lookups are often faster and more exact than transient synaptic state updates, whereas neuromorphic/analog hardware benefits directly from activity-silent power savings.

#### 6. Proposed Research Directions & Experiments
- Combine prefrontal Neuropixels recordings with optogenetic impulse probing and two-photon presynaptic calcium imaging during multi-item working memory.
- Benchmark hybrid persistent + fast-weight RNNs on long-context energy-constrained tasks.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Direct observation of item-specific presynaptic facilitation during firing-silent delay intervals.
- Computational: Significant reduction in active neuron firing / energy per token at equal working-memory accuracy.

#### 8. Cross-Disciplinary Dependencies
- Synaptic physiology, fast-weight/state-space architectures, and neuromorphic engineering.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 7.0
- **Compute/Data Efficiency (Comp):** 8.0
- **Energy/Hardware Efficiency (Energy):** 9.0
- **Scientific Discovery (Sci):** 7.5
- **Autonomy/Embodied Control (Auto):** 7.0
- **Tractability (Tract):** 7.5
- **Verifiability (Verif):** 6.5
- **Safety/Alignment/Interpretability (Safety):** 6.5
- **Priority Score:** `0.20(7.0) + 0.15(8.0) + 0.15(9.0) + 0.15(7.5) + 0.15(7.0) + 0.10(7.5) + 0.10(6.5) = 7.50`

---

---

### NEURO-010 — Engram Allocation, Co-Allocation, and Interference-Free Memory Linking

- **Discipline:** Neuroscience
- **Subfield:** Molecular & Systems Memory
- **Problem Category:** Continual Learning & Modularity
- **Status:** Open
- **Research Maturity:** Strong Experimental Manipulation (Optogenetics) / Emerging Theory
- **AI Relevance:** High (Modular Parameter Allocation & Continual Learning)
- **Evidence Quality:** High (Science 2020 & peer-reviewed engram literature)
- **Timeline Outlook:** 3–6 years
**Priority Score:** 3.76 / 5.00 *(Cap: 3.8, Comp: 4, Energy: 3.8, Sci: 3.8, Auto: 3.8, Tract: 3.5, Verif: 3.8)*

#### 1. Core Problem Statement
When an animal forms a new memory, only a sparse subset of neurons is recruited into the memory **engram**, driven by competitive intrinsic excitability (e.g., CREB levels). Memories formed close in time co-allocate to overlapping engrams (linking them), whereas temporally separated memories allocate to distinct ensembles. How the brain scales this competitive allocation across a lifetime of thousands of memories without running out of neurons or causing cross-engram interference remains unresolved.

#### 2. Current State of Knowledge & Key Literature
- **Josselyn & Tonegawa (2020)**, *"Memory engrams: Recalling the past and imagining the future"*, *Science* 367(6473), eaaw4325 (DOI: `10.1126/science.aaw4325`) — Synthesized how excitability-based competition allocates engrams, supports memory linking, and enables constructive recall.
- **Rashid et al. (2016)**, *"Competition between engrams influences fear memory formation and recall"*, *Science* 353(6297), 383–387 — Demonstrated temporal windows of excitability-driven co-allocation vs. separation.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Most engram experiments study 1–3 discrete fear or spatial memories; how sparse engram allocation behaves under high-capacity, lifelong multi-task load is largely untested.
- The mechanisms that recycle or abstract overlapping engrams into semantic networks are unclear.

#### 4. Potential Computational & AI Principles
- **Excitability-Based Sparse Routing:** Dynamically recruiting sparse subnetworks for new tasks based on transient unit excitability, naturally creating temporal linking and task separation.
- **Compositional Ensemble Binding:** Combining modular sparse ensembles rather than updating all parameters globally.

#### 5. Silicon Transferability & Caveats
Sparse Mixture-of-Experts (MoE) models already route inputs to sparse subnetworks; excitability-based allocation is **not** yet proven to outperform learned MoE routers at internet scale, though it may aid unsupervised online task-boundary discovery.

#### 6. Proposed Research Directions & Experiments
- Track engram ensemble overlap across 20+ sequential learning episodes using longitudinal calcium imaging.
- Formalize excitability-driven allocation as an unsupervised routing prior in continual-learning MoE architectures.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Quantifying engram capacity limits and turnover over weeks of continuous multi-task training.
- Computational: Continual learning accuracy without explicit task-ID labels on Split-ImageNet / sequential RL.

#### 8. Cross-Disciplinary Dependencies
- Molecular memory biology, sparse MoE architectures, and continual learning.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 7.5
- **Compute/Data Efficiency (Comp):** 8.0
- **Energy/Hardware Efficiency (Energy):** 7.5
- **Scientific Discovery (Sci):** 7.5
- **Autonomy/Embodied Control (Auto):** 7.5
- **Tractability (Tract):** 7.0
- **Verifiability (Verif):** 7.5
- **Safety/Alignment/Interpretability (Safety):** 7.0
- **Priority Score:** `0.20(7.5) + 0.15(8.0) + 0.15(7.5) + 0.15(7.5) + 0.15(7.5) + 0.10(7.0) + 0.10(7.5) = 7.50`

---

---

### NEURO-011 — Representational Drift and Stable Readout Under Changing Codes

- **Discipline:** Neuroscience
- **Subfield:** Systems & Computational Neuroscience
- **Problem Category:** Plasticity-Stability & Invariant Readout
- **Status:** Open (Active Controversy & Modeling)
- **Research Maturity:** Replicated Across Regions / Competing Mechanistic Theories
- **AI Relevance:** Medium-High (Robustness to Parameter Perturbation & Continual Adaptation)
- **Evidence Quality:** High (Current Opinion in Neurobiology, Nature Neuroscience)
- **Timeline Outlook:** 3–6 years
**Priority Score:** 3.58 / 5.00 *(Cap: 3.2, Comp: 3.5, Energy: 3.2, Sci: 4, Auto: 3.8, Tract: 3.8, Verif: 3.8)*

#### 1. Core Problem Statement
Longitudinal recordings show that single-neuron tuning to stimuli, space, and actions gradually reorganizes over days and weeks—**representational drift**—even when behavior remains completely stable. How downstream circuits maintain invariant behavioral readouts while upstream neural codes continuously drift, and whether drift is an unavoidable consequence of ongoing plasticity/noise or an active computational mechanism for continual learning, remains unknown.

#### 2. Current State of Knowledge & Key Literature
- **Driscoll, Duncker, & Harvey (2022)**, *"Representational drift: Emerging theories for continual learning and experimental future directions"*, *Current Opinion in Neurobiology* 76, 102609 — Reviewed evidence ruling out recording artifacts and proposed theories linking drift to continual learning, time-stamping, and null-space redundancy.
- **Gallego, Perich, Chowdhury, Solla, & Miller (2020)**, *"Long-term stability of cortical population dynamics underlying consistent behavior"*, *Nature Neuroscience* 23, 260–270 — Showed that despite single-unit drift, low-dimensional latent neural manifolds remain remarkably stable over years.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Separating passive noise-driven drift from active learning-induced reorganization is experimentally difficult.
- How downstream readout synapses co-adapt (or sit in a drift-invariant subspace) without external supervision is unresolved.

#### 4. Potential Computational & AI Principles
- **Null-Space Plasticity:** Allowing continuous weight/representation exploration in task-irrelevant subspaces while preserving task-relevant manifold geometry.
- **Self-Aligned Readout Adaptation:** Local unsupervised mechanisms that track slow encoder drift without catastrophic forgetting.

#### 5. Silicon Transferability & Caveats
On digital silicon, parameters do not spontaneously degrade or drift unless intentionally perturbed; drift is **not** inherently desirable in static deployed models, though null-space regularization could benefit continual fine-tuning and brain-computer interfaces (BCIs).

#### 6. Proposed Research Directions & Experiments
- Simultaneous chronic recording of upstream and downstream areas during stable vs. learning phases to measure co-drift.
- Apply drift-resilient manifold alignment to long-term non-stationary BCI decoders.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Causal test of whether suppressing synaptic turnover reduces drift and impairs subsequent continual learning.
- Computational: Long-horizon BCI decoding stability over months without daily supervised recalibration.

#### 8. Cross-Disciplinary Dependencies
- Chronic neural recording, BCI engineering, and continual learning theory.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 6.5
- **Compute/Data Efficiency (Comp):** 7.0
- **Energy/Hardware Efficiency (Energy):** 6.5
- **Scientific Discovery (Sci):** 8.0
- **Autonomy/Embodied Control (Auto):** 7.5
- **Tractability (Tract):** 7.5
- **Verifiability (Verif):** 7.5
- **Safety/Alignment/Interpretability (Safety):** 6.5
- **Priority Score:** `0.20(6.5) + 0.15(7.0) + 0.15(6.5) + 0.15(8.0) + 0.15(7.5) + 0.10(7.5) + 0.10(7.5) = 7.15`

---

---

### NEURO-012 — Episodic-to-Semantic Abstraction and Schema Formation

- **Discipline:** Neuroscience
- **Subfield:** Memory Systems & Cognitive Neuroscience
- **Problem Category:** Abstraction & Generalization
- **Status:** Open
- **Research Maturity:** Behavioral & Imaging Evidence / Early Circuit Models
- **AI Relevance:** Very High (Sample-Efficient Abstraction from Raw Experience)
- **Evidence Quality:** High
- **Timeline Outlook:** 4–8 years
**Priority Score:** 3.94 / 5.00 *(Cap: 4.2, Comp: 4.2, Energy: 3.5, Sci: 4, Auto: 4, Tract: 3.5, Verif: 3.8)*

#### 1. Core Problem Statement
Humans rapidly extract abstract, reusable **schemas** (relational rules and causal structures) from just a few episodic experiences, and then use those schemas to accelerate subsequent learning. How neocortical circuits transform specific hippocampal episodes into compositional, schema-level abstractions—and how existing schemas gate rapid assimilation of new facts—remains a major open problem.

#### 2. Current State of Knowledge & Key Literature
- **Tse et al. (2007)**, *"Schemas and memory consolidation"*, *Science* 316(5821), 76–82 — Showed that when a cortical schema is established, new paired associates consolidate into neocortex within 48 hours instead of weeks.
- **Gilboa & Marlatte (2017)**, *"Neurobiology of schemas and schema-mediated memory"*, *Trends in Cognitive Sciences* 21(8), 618–631 — Mapped ventromedial prefrontal cortex (vmPFC) and hippocampal interactions in schema instantiation and conflict resolution.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Current neural networks require massive datasets to induce abstract relational rules and struggle with zero-shot schema transfer when surface statistics shift.
- The cellular and circuit-level representation of an abstract schema in vmPFC/neocortex is not well characterized.

#### 4. Potential Computational & AI Principles
- **Schema-Gated Fast Consolidation:** Routing new observations through existing structural templates to enable rapid weight updates only for residual novel bindings.
- **Factorized Structure-Content Separation:** Storing invariant relational graphs separately from variable sensory fillers.

#### 5. Silicon Transferability & Caveats
In-context learning in LLMs exhibits emergent schema-like behavior, but relies on massive pretraining corpora. Biological schema formation may rely on evolutionary/developmental priors not yet isolated from experience.

#### 6. Proposed Research Directions & Experiments
- High-density recordings across hippocampus, mPFC, and sensory cortex as animals learn a sequence of structurally isomorphic tasks.
- Design neuro-symbolic / factorized memory architectures explicitly separating schema templates from episodic bindings.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Decoding invariant task-structure representations in mPFC that transfer immediately to novel sensory stimuli.
- Computational: Few-shot relational generalization benchmarks (e.g., ARC-AGI-style structural transfer) with orders-of-magnitude less pretraining data.

#### 8. Cross-Disciplinary Dependencies
- Cognitive neuroscience, neuro-symbolic AI, and meta-learning.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 8.5
- **Compute/Data Efficiency (Comp):** 8.5
- **Energy/Hardware Efficiency (Energy):** 7.0
- **Scientific Discovery (Sci):** 8.0
- **Autonomy/Embodied Control (Auto):** 8.0
- **Tractability (Tract):** 7.0
- **Verifiability (Verif):** 7.5
- **Safety/Alignment/Interpretability (Safety):** 7.5
- **Priority Score:** `0.20(8.5) + 0.15(8.5) + 0.15(7.0) + 0.15(8.0) + 0.15(8.0) + 0.10(7.0) + 0.10(7.5) = 7.90`

---

---

### NEURO-013 — Canonical Predictive Coding Microcircuits in Neocortex

- **Discipline:** Neuroscience
- **Subfield:** Cortical Microcircuits & Sensory Processing
- **Problem Category:** Hierarchical Inference & Error-Driven Computation
- **Status:** Open (Competing Circuit Implementations)
- **Research Maturity:** Strong Conceptual Model / Active Cell-Type Dissection
- **AI Relevance:** Very High (Local Hierarchical Inference & Generative World Models)
- **Evidence Quality:** High (Neuron 2018 & L2/3 mismatch experiments)
- **Timeline Outlook:** 3–6 years
**Priority Score:** 3.95 / 5.00 *(Cap: 4, Comp: 3.8, Energy: 4, Sci: 4.2, Auto: 4, Tract: 3.8, Verif: 3.8)*

#### 1. Core Problem Statement
Predictive coding posits that higher cortical areas transmit predictions top-down while lower areas transmit prediction errors bottom-up, minimizing surprise locally. While mismatches between motor expectations and sensory feedback have been observed in V1 layer 2/3, whether neocortex universally implements a canonical predictive-coding microcircuit—and how positive vs. negative prediction error neurons are wired across layers L2/3, L5, and L6—remains unresolved.

#### 2. Current State of Knowledge & Key Literature
- **Keller & Mrsic-Flogel (2018)**, *"Predictive Processing: A Canonical Cortical Computation"*, *Neuron* 100(2), 424–435 — Formulated testable circuit motifs separating representation neurons from positive and negative prediction-error neurons across cortical layers.
- **Rao & Ballard (1999)**, *"Predictive coding in the visual cortex: a functional interpretation of some extra-classical receptive-field effects"*, *Nature Neuroscience* 2, 79–87 — Foundational hierarchical predictive coding model explaining end-stopping.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Empirical evidence for dedicated, cell-type-specific prediction-error neurons outside sensorimotor mismatch paradigms (e.g., in passive object recognition or abstract reasoning) is mixed.
- Standard predictive coding requires symmetric top-down/bottom-up connectivity or slow iterative settling phases per input frame, which conflicts with rapid ~100 ms feedforward visual recognition.

#### 4. Potential Computational & AI Principles
- **Bidirectional Generative-Discriminative Loops:** Replacing purely feedforward inference with top-down expectation refinement that handles occlusion, ambiguity, and out-of-distribution inputs.
- **Local Energy-Based Learning:** Training deep hierarchical models via local prediction-error minimization without global backpropagation.

#### 5. Silicon Transferability & Caveats
Iterative predictive coding networks are **not** yet competitive in throughput or accuracy with feedforward/transformer architectures on standard benchmarks due to multi-step settling latency per sample; their potential lies in continual adaptation, robustness under noise, and analog/neuromorphic hardware.

#### 6. Proposed Research Directions & Experiments
- Map transcriptomic cell types (L2/3 excitatory, SST, VIP, PV) in V1/V2/PPC during orthogonal sensory-prediction violations.
- Benchmark amortized + iterative hybrid predictive coding on continual and occluded-vision tasks.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Direct identification of distinct positive and negative prediction-error cell classes with opposite sign-matched connectivity.
- Computational: Predictive-coding models matching feedforward backprop accuracy with <5 settling steps and superior OOD robustness.

#### 8. Cross-Disciplinary Dependencies
- Spatial transcriptomics, cortical connectomics, and energy-based ML.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 8.0
- **Compute/Data Efficiency (Comp):** 7.5
- **Energy/Hardware Efficiency (Energy):** 8.0
- **Scientific Discovery (Sci):** 8.5
- **Autonomy/Embodied Control (Auto):** 8.0
- **Tractability (Tract):** 7.5
- **Verifiability (Verif):** 7.5
- **Safety/Alignment/Interpretability (Safety):** 7.5
- **Priority Score:** `0.20(8.0) + 0.15(7.5) + 0.15(8.0) + 0.15(8.5) + 0.15(8.0) + 0.10(7.5) + 0.10(7.5) = 7.90`

---

---

### NEURO-014 — Sparse and Efficient Coding Under Overcomplete Dictionaries

- **Discipline:** Neuroscience
- **Subfield:** Sensory Coding & Information Theory
- **Problem Category:** Representation Efficiency & Compression
- **Status:** Open (Scaling Beyond Early Sensory Cortex)
- **Research Maturity:** Foundational Theory in V1 / Unclear in Association Cortex
- **AI Relevance:** High (Sparse Autoencoders, Mechanistic Interpretability & Compute Sparsity)
- **Evidence Quality:** High (Nature 1996, Barlow 1961)
- **Timeline Outlook:** 2–5 years
**Priority Score:** 3.76 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 4.2, Sci: 3.8, Auto: 3.2, Tract: 4, Verif: 3.8)*

#### 1. Core Problem Statement
Early sensory cortex transforms dense, redundant inputs into highly overcomplete yet sparsely active representations (only ~1–5% of neurons fire per stimulus). While Olshausen & Field showed sparse coding reproduces V1 simple-cell receptive fields, how hierarchical brains maintain sparse, disentangled, yet metabolically cheap codes across deep association cortices—where representations must support nonlinear relational reasoning—remains an open problem.

#### 2. Current State of Knowledge & Key Literature
- **Olshausen & Field (1996)**, *"Emergence of simple-cell receptive field properties by learning a sparse code for natural images"*, *Nature* 381, 607–609 — Demonstrated unsupervised sparse dictionary learning yields Gabor-like V1 filters.
- **Barlow (1961)**, *"Possible principles underlying the transformations of sensory messages"*, *Sensory Communication* — Formulated the efficient coding / redundancy reduction hypothesis.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Classic sparse coding relies on lateral inhibition / iterative ISTA-like optimization, which is slow to settle across deep hierarchies.
- In higher cortical areas, neurons exhibit dense *mixed selectivity* rather than simple sparse monosemantic features, creating tension between sparse coding and high-dimensional mixed codes.

#### 4. Potential Computational & AI Principles
- **Sparse Overcomplete Feature Dictionaries:** Directly inspires Sparse Autoencoders (SAEs) used in mechanistic interpretability to decompose polysemantic LLM neurons into interpretable monosemantic features.
- **Event-Driven Compute Sparsity:** Activating <5% of units per input to slash inference energy.

#### 5. Silicon Transferability & Caveats
Unstructured sparse activations do **not** automatically yield wall-clock speedups on dense GPU tensor cores; realizing biological energy gains requires sparse-native or event-driven hardware, and enforcing extreme sparsity can hurt raw capacity on dense language tasks.

#### 6. Proposed Research Directions & Experiments
- Measure population lifetime vs. population sparseness simultaneously across V1, V4, IT, and PFC during naturalistic tasks.
- Integrate hierarchical sparse dictionary layers into transformer MLPs with hardware-aligned block sparsity.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Quantitative characterization of how sparsity vs. mixed selectivity trades off along the ventral visual stream.
- Computational: Sparse-MLP/attention architectures achieving iso-perplexity at <10% active parameters with measurable energy savings.

#### 8. Cross-Disciplinary Dependencies
- Information theory, mechanistic interpretability (SAEs), and sparse accelerator design.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 7.0
- **Compute/Data Efficiency (Comp):** 8.0
- **Energy/Hardware Efficiency (Energy):** 8.5
- **Scientific Discovery (Sci):** 7.5
- **Autonomy/Embodied Control (Auto):** 6.5
- **Tractability (Tract):** 8.0
- **Verifiability (Verif):** 7.5
- **Safety/Alignment/Interpretability (Safety):** 9.0
- **Priority Score:** `0.20(7.0) + 0.15(8.0) + 0.15(8.5) + 0.15(7.5) + 0.15(6.5) + 0.10(8.0) + 0.10(7.5) = 7.50`

---

---

### NEURO-015 — Spike-Timing vs. Rate Coding and Multiplexed Temporal Codes

- **Discipline:** Neuroscience
- **Subfield:** Neural Coding & Electrophysiology
- **Problem Category:** Information Representation & Event-Based Signaling
- **Status:** Open (Long-Standing Debate)
- **Research Maturity:** Extensive Experimental Evidence for Both / Unified Theory Lacking
- **AI Relevance:** Medium-High (Event-Based Neuromorphic Computing & Latency Reduction)
- **Evidence Quality:** High
- **Timeline Outlook:** 3–6 years
**Priority Score:** 3.56 / 5.00 *(Cap: 3, Comp: 3.5, Energy: 4.5, Sci: 3.8, Auto: 3.5, Tract: 3.5, Verif: 3.2)*

#### 1. Core Problem Statement
Whether cortical neurons primarily communicate via mean firing rates (rate coding) or precise millisecond spike timing, phase-of-firing, and rank-order latencies (temporal coding) remains unresolved across brain regions. Understanding when and how the brain multiplexes rate and spike-timing channels—and how downstream circuits decode sub-millisecond timing amid biological noise—is critical for event-based computing.

#### 2. Current State of Knowledge & Key Literature
- **Brette (2015)**, *"Philosophy of the spike: rate-based vs. spike-based theories of the brain"*, *Frontiers in Systems Neuroscience* 9:151 — Critically analyzed the assumptions and experimental tests distinguishing rate from spike-timing codes.
- **VanRullen, Guyonneau, & Thorpe (2005)**, *"Spike times make sense"*, *Trends in Neurosciences* 28(1), 1–4 — Showed first-spike latency codes enable ultra-fast (~100 ms) visual categorization.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Downstream causal perturbations that alter *only* spike timing while holding mean firing rate strictly constant are technically difficult in behaving mammals.
- Training deep Spiking Neural Networks (SNNs) with exact spike-timing gradients remains harder and often less accurate than rate-approximated ANN-to-SNN conversions.

#### 4. Potential Computational & AI Principles
- **Time-to-First-Spike (TTFS) Coding:** Encoding analog magnitude in latency rather than spike count, allowing single-spike inference.
- **Phase-Multiplexed Routing:** Using oscillatory phase (theta/gamma) to separate concurrent streams on shared hardware wires.

#### 5. Silicon Transferability & Caveats
On standard synchronous GPUs, SNNs and temporal codes are **not** competitive with float16/fp8 matrix multiplication; their advantage is restricted to asynchronous, event-driven neuromorphic silicon (e.g., Loihi, SpiNNaker) processing sparse streaming sensor data (event cameras).

#### 6. Proposed Research Directions & Experiments
- Closed-loop optogenetic pattern stimulation varying inter-spike intervals at fixed firing rates during perceptual discrimination.
- Benchmark TTFS-trained SNNs against quantized CNNs/ViTs on neuromorphic event-camera datasets.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Causal behavioral sensitivity to sub-5 ms spike-timing shifts at constant spike count in cortex.
- Computational: >10x energy efficiency advantage on physical neuromorphic hardware at <1% accuracy drop.

#### 8. Cross-Disciplinary Dependencies
- Electrophysiology, surrogate-gradient SNN optimization, and asynchronous neuromorphic VLSI.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 6.0
- **Compute/Data Efficiency (Comp):** 7.0
- **Energy/Hardware Efficiency (Energy):** 9.0
- **Scientific Discovery (Sci):** 7.5
- **Autonomy/Embodied Control (Auto):** 7.0
- **Tractability (Tract):** 7.0
- **Verifiability (Verif):** 6.5
- **Safety/Alignment/Interpretability (Safety):** 6.0
- **Priority Score:** `0.20(6.0) + 0.15(7.0) + 0.15(9.0) + 0.15(7.5) + 0.15(7.0) + 0.10(7.0) + 0.10(6.5) = 7.05`

---

---

### NEURO-016 — Nonlinear Mixed Selectivity and High-Dimensional Cognitive Geometry

- **Discipline:** Neuroscience
- **Subfield:** Cognitive & Systems Neuroscience
- **Problem Category:** Representational Geometry & Compositionality
- **Status:** Open
- **Research Maturity:** Well-Established Phenomenon / Active Geometry & Readout Theory
- **AI Relevance:** High (Superposition, Polysemanticity & Linear Readout Expressivity)
- **Evidence Quality:** High (Nature 2013, Neuron 2024)
- **Timeline Outlook:** 2–5 years
**Priority Score:** 3.76 / 5.00 *(Cap: 3.8, Comp: 3.8, Energy: 3.2, Sci: 4, Auto: 3.8, Tract: 4, Verif: 4)*

#### 1. Core Problem Statement
Prefrontal and associative cortical neurons exhibit **nonlinear mixed selectivity**—responding to idiosyncratic nonlinear conjunctions of task variables rather than pure, disentangled features. While this expands representational dimensionality so simple linear readouts can implement arbitrary task rules, it also risks overfitting and poor out-of-distribution generalization. How the brain balances high-dimensional mixed selectivity (for flexibility) against low-dimensional abstraction (for generalization) remains open.

#### 2. Current State of Knowledge & Key Literature
- **Rigotti, Barak, Warden, Wang, Daw, Miller, & Fusi (2013)**, *"The importance of mixed selectivity in complex cognitive tasks"*, *Nature* 497, 585–590 — Proved nonlinear mixed selectivity maximizes linear separability of task combinations and collapses on error trials.
- **Tye, Miller, Taschbach, Benna, Rigotti, & Fusi (2024)**, *"Mixed selectivity: Cellular computations for complexity"*, *Neuron* 112(14), 2289–2303 — Synthesized cellular mechanisms and geometric tradeoffs between disentangled vs. high-dimensional representations.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- It is unclear how cortical networks dynamically tune representational dimensionality between low-D abstract manifolds (for cross-context generalization) and high-D nonlinear expansions (for context-specific discrimination).
- Directly parallels the "superposition" phenomenon in LLMs, where interpretability suffers when features are entangled.

#### 4. Potential Computational & AI Principles
- **Adaptive Representational Dimensionality:** Dynamically modulating network nonlinearity/expansion ratio based on task familiarity vs. interference risk.
- **Geometric Capacity Laws:** Formalizing the tradeoff between shattering dimensionality and zero-shot generalization.

#### 5. Silicon Transferability & Caveats
Artificial neural networks naturally learn mixed-selective (polysemantic) representations via SGD; the open question is not *how* to get mixed selectivity in silicon, but how to control the geometry for optimal generalization-vs-capacity and interpretability.

#### 6. Proposed Research Directions & Experiments
- Track representational dimensionality across PFC and hippocampus as animals transition from novel rule learning to expert generalization.
- Apply shattering-dimensionality and cross-condition generalization performance (CCGP) metrics to LLM hidden states.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Causal demonstration of context-dependent shifts between low-D abstract and high-D mixed-selective regimes.
- Computational: Regularizers that optimize CCGP and shattering dimensionality simultaneously on compositional benchmarks.

#### 8. Cross-Disciplinary Dependencies
- High-dimensional geometry, mechanistic interpretability, and cognitive control.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 7.5
- **Compute/Data Efficiency (Comp):** 7.5
- **Energy/Hardware Efficiency (Energy):** 6.5
- **Scientific Discovery (Sci):** 8.0
- **Autonomy/Embodied Control (Auto):** 7.5
- **Tractability (Tract):** 8.0
- **Verifiability (Verif):** 8.0
- **Safety/Alignment/Interpretability (Safety):** 8.5
- **Priority Score:** `0.20(7.5) + 0.15(7.5) + 0.15(6.5) + 0.15(8.0) + 0.15(7.5) + 0.10(8.0) + 0.10(8.0) = 7.55`

---

---

### NEURO-017 — Metabolic Constraints, Communication-vs-Computation Costs, and ~20W Brain Efficiency

- **Discipline:** Neuroscience
- **Subfield:** Neuroenergetics & Systems Neuroscience
- **Problem Category:** Energy-Optimal Architecture & Communication Compression
- **Status:** Open
- **Research Maturity:** Quantitative Energy Audits Available / Algorithmic Translation Early
- **AI Relevance:** Very High (Breaking the Interconnect & Energy Wall in AI Hardware)
- **Evidence Quality:** High (PNAS 2021, Attwell & Laughlin 2001)
- **Timeline Outlook:** 3–7 years
**Priority Score:** 4.06 / 5.00 *(Cap: 3.5, Comp: 4.2, Energy: 5, Sci: 4, Auto: 4, Tract: 3.8, Verif: 4)*

#### 1. Core Problem Statement
The human brain performs general intelligence on ~20 watts. Metabolic audits reveal that **communication** (axonal action potentials and synaptic transmission) consumes ~35x more ATP than local intracellular **computation** in human cortex—mirroring modern AI clusters where data movement across HBM and interconnects dominates energy over FLOPs. How neural circuits co-optimize coding, wiring topology, quantization, and sparsity under severe communication-energy constraints remains incompletely understood.

#### 2. Current State of Knowledge & Key Literature
- **Levy & Calvert (2021)**, *"Communication consumes 35 times more energy than computation in the human cortex, but both costs are needed to predict synapse number"*, *PNAS* 118(18):e2008173118 — Quantified the 35:1 communication-to-computation ATP ratio and showed energy optimization predicts cortical synapse counts.
- **Attwell & Laughlin (2001)**, *"An energy budget for signaling in the grey matter of the brain"*, *Journal of Cerebral Blood Flow & Metabolism* 21(10), 1133–1145 — Foundational cellular ATP budget.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Knowing the energy budget does not yet yield a constructive algorithm for designing a ~20W general-purpose learner.
- Silicon hardware faces different physical tradeoffs (e.g., clock frequency, leakage, copper/optical interconnect capacitance) than ion-channel biophysics.

#### 4. Potential Computational & AI Principles
- **Communication-Minimizing Architectures:** Prioritizing local compute density over global all-to-all attention/communication, using extreme sparsity and low-bit event packets.
- **Information-Per-Joule Objective Functions:** Explicitly regularizing neural network architectures and routing by bit-movement energy rather than parameter count.

#### 5. Silicon Transferability & Caveats
Biological energy efficiency relies heavily on slow (~1–50 Hz), asynchronous, analog-biochemical signaling in 3D wetware; directly copying spike rates onto synchronous CMOS GPUs does **not** yield 20W intelligence without co-designing compute-in-memory and 3D-integrated neuromorphic substrates.

#### 6. Proposed Research Directions & Experiments
- Measure bits-per-ATP across cortical layers and long-range cortico-cortical tracts during cognitive load.
- Train AI architectures under explicit communication-energy penalties (penalizing inter-chip/inter-layer activations) to discover bio-like modular topologies.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Whole-circuit energy-information efficiency curves across cortical vs. subcortical circuits.
- Computational: Orders-of-magnitude reduction in Joules-per-token on compute-in-memory / neuromorphic hardware at matched capability.

#### 8. Cross-Disciplinary Dependencies
- Neuroenergetics, information theory, and VLSI / compute-in-memory hardware architecture.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 7.0
- **Compute/Data Efficiency (Comp):** 8.5
- **Energy/Hardware Efficiency (Energy):** 10.0
- **Scientific Discovery (Sci):** 8.0
- **Autonomy/Embodied Control (Auto):** 8.0
- **Tractability (Tract):** 7.5
- **Verifiability (Verif):** 8.0
- **Safety/Alignment/Interpretability (Safety):** 6.0
- **Priority Score:** `0.20(7.0) + 0.15(8.5) + 0.15(10.0) + 0.15(8.0) + 0.15(8.0) + 0.10(7.5) + 0.10(8.0) = 8.15`

---

---

### NEURO-018 — Low-Dimensional Neural Manifolds and Cross-Subject Latent Dynamics

- **Discipline:** Neuroscience
- **Subfield:** Motor & Systems Neuroscience
- **Problem Category:** Dynamical Systems & Population Latent Representations
- **Status:** Open
- **Research Maturity:** Strong Empirical Support / Active Foundation-Model Translation
- **AI Relevance:** High (Brain Foundation Models, BCI Decoding & Modular Latent Spaces)
- **Evidence Quality:** High (Neuron 2017, Nature Neuroscience 2020)
- **Timeline Outlook:** 2–4 years
**Priority Score:** 3.76 / 5.00 *(Cap: 3.5, Comp: 3.8, Energy: 3.5, Sci: 4, Auto: 4, Tract: 4, Verif: 3.8)*

#### 1. Core Problem Statement
Although cortical regions contain millions of neurons, task-related population activity is consistently constrained to low-dimensional **neural manifolds** spanned by correlated neural modes. How the brain structures these manifolds to permit rapid skill learning *within* the existing manifold while resisting learning *outside* it—and whether universal canonical manifold geometries exist across individuals and species—remains an open question.

#### 2. Current State of Knowledge & Key Literature
- **Gallego, Perich, Miller, & Solla (2017)**, *"Neural manifolds for the control of movement"*, *Neuron* 94(5), 978–984 — Conceptualized motor cortex control via low-dimensional neural modes.
- **Sadtler et al. (2014)**, *"Neural constraints on learning"*, *Nature* 512, 423–426 — Showed via BCI experiments that animals rapidly learn perturbations within the intrinsic manifold but struggle with out-of-manifold mappings.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Most manifold analyses rely on linear PCA/FA on trial-averaged or simple tasks; during rich, naturalistic behavior, manifolds may be nonlinear and higher-dimensional than previously estimated.
- How structural connectivity constrains manifold geometry vs. how dynamics reshape it is still debated.

#### 4. Potential Computational & AI Principles
- **Manifold-Constrained Skill Acquisition:** Initializing and constraining policy adaptation within a learned low-dimensional latent subspace for safe, fast fine-tuning.
- **Cross-Agent Latent Alignment:** Aligning representations across heterogeneous networks (or subjects) via shared dynamical manifolds.

#### 5. Silicon Transferability & Caveats
Low-rank adaptation (LoRA) and latent-space world models already exploit low-dimensional subspaces in AI; biological manifolds primarily inform BCI decoding and safe continual adaptation rather than offering a fundamentally new deep-learning primitive.

#### 6. Proposed Research Directions & Experiments
- Test nonlinear manifold dimensionality during complex multi-task naturalistic behavior using 10,000+ simultaneous neuron recordings.
- Develop zero-shot cross-subject manifold alignment for neural foundation models.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Predicting learning speed of arbitrary novel tasks from their alignment with pre-existing intrinsic manifolds.
- Computational: Zero-shot cross-subject BCI decoding accuracy using manifold alignment.

#### 8. Cross-Disciplinary Dependencies
- Dynamical systems, Riemannian geometry, and neural interfaces.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 7.0
- **Compute/Data Efficiency (Comp):** 7.5
- **Energy/Hardware Efficiency (Energy):** 7.0
- **Scientific Discovery (Sci):** 8.0
- **Autonomy/Embodied Control (Auto):** 8.0
- **Tractability (Tract):** 8.0
- **Verifiability (Verif):** 7.5
- **Safety/Alignment/Interpretability (Safety):** 7.0
- **Priority Score:** `0.20(7.0) + 0.15(7.5) + 0.15(7.0) + 0.15(8.0) + 0.15(8.0) + 0.10(8.0) + 0.10(7.5) = 7.50`

---

---

### NEURO-019 — Prefrontal-Basal Ganglia Gating of Working Memory and Action Selection

- **Discipline:** Neuroscience
- **Subfield:** Cognitive Control & Subcortical Circuits
- **Problem Category:** Executive Control & Dynamic Routing
- **Status:** Open
- **Research Maturity:** Strong Computational Models (PBWM) / Active Circuit Testing
- **AI Relevance:** High (Selective Memory Updating, Hierarchical Control & Tool Use)
- **Evidence Quality:** High (Neural Computation 2006 & Basal Ganglia physiology)
- **Timeline Outlook:** 3–6 years
**Priority Score:** 3.85 / 5.00 *(Cap: 4, Comp: 3.8, Energy: 3.8, Sci: 3.8, Auto: 4.2, Tract: 3.8, Verif: 3.5)*

#### 1. Core Problem Statement
To solve complex sequential tasks without a central "homunculus," the brain must selectively decide *what* enters working memory, *when* to maintain it against distractors, and *when* to clear or output it. The Prefrontal-Basal Ganglia Working Memory (PBWM) framework proposes that striatal Go/NoGo pathways learn to gate prefrontal stripes via dopamine reinforcement learning, yet how multiple nested corticostriatal loops coordinate hierarchical subgoals at scale remains unresolved.

#### 2. Current State of Knowledge & Key Literature
- **O'Reilly & Frank (2006)**, *"Making working memory work: A computational model of learning in the prefrontal cortex and basal ganglia"*, *Neural Computation* 18(2), 283–328 — Formalized the PBWM actor-critic gating model without a homunculus.
- **Frank, Loughry, & O'Reilly (2001)**, *"Interactions between frontal cortex and basal ganglia in working memory: a computational model"*, *Cognitive, Affective, & Behavioral Neuroscience* 1, 137–160 — Early basal ganglia gating model.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Scaling PBWM-style reinforcement-learned gating to deep hierarchies with thousands of concurrent memory slots suffers from credit-assignment bottlenecks.
- The exact interplay between striatal gating and thalamic (mediodorsal) maintenance loops in primates is still being mapped.

#### 4. Potential Computational & AI Principles
- **Learned Selective Memory Gating:** Explicitly separating *content storage* (cortex/KV-cache) from *learned RL-driven write/keep/clear gates* (basal ganglia), preventing context pollution.
- **Opponent Go/NoGo Control:** Dual-pathway gating balancing action initiation vs. inhibition.

#### 5. Silicon Transferability & Caveats
Transformer self-attention implicitly performs soft gating over context tokens via QKV dot products; explicit RL-trained hard gating (like PBWM) is **not** proven to beat attention on static language benchmarks, but may improve long-horizon agentic memory management where context windows fill with noise.

#### 6. Proposed Research Directions & Experiments
- Simultaneous recording of prefrontal cortex, striatum (D1/D2 MSNs), and mediodorsal thalamus during hierarchical multi-step tasks.
- Integrate RL-trained memory write/evict gates into long-horizon LLM agents.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Causal silencing of D1 vs. D2 striatal pathways selectively impairs working-memory updating vs. maintenance.
- Computational: Long-horizon agent benchmarks with bounded memory capacity under heavy distractor noise.

#### 8. Cross-Disciplinary Dependencies
- Reinforcement learning, cognitive control, and agentic memory architectures.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 8.0
- **Compute/Data Efficiency (Comp):** 7.5
- **Energy/Hardware Efficiency (Energy):** 7.5
- **Scientific Discovery (Sci):** 7.5
- **Autonomy/Embodied Control (Auto):** 8.5
- **Tractability (Tract):** 7.5
- **Verifiability (Verif):** 7.0
- **Safety/Alignment/Interpretability (Safety):** 7.5
- **Priority Score:** `0.20(8.0) + 0.15(7.5) + 0.15(7.5) + 0.15(7.5) + 0.15(8.5) + 0.10(7.5) + 0.10(7.0) = 7.65`

---

---

### NEURO-020 — Distributional Reinforcement Learning and Dopaminergic Risk Coding

- **Discipline:** Neuroscience
- **Subfield:** Decision Neuroscience & Computational RL
- **Problem Category:** Value Representation & Risk-Sensitive Decision Making
- **Status:** Open (Mechanistic Downstream Readout Unresolved)
- **Research Maturity:** Landmark Empirical Discovery (Nature 2020) / Active Follow-up
- **AI Relevance:** High (Risk-Aware RL & Multi-Objective Value Learning)
- **Evidence Quality:** Very High (Nature 2020)
- **Timeline Outlook:** 2–5 years
**Priority Score:** 3.77 / 5.00 *(Cap: 3.8, Comp: 3.8, Energy: 3.2, Sci: 4, Auto: 4, Tract: 4, Verif: 3.8)*

#### 1. Core Problem Statement
Classical RL and neuroscience assumed midbrain dopamine neurons broadcast a single scalar Reward Prediction Error (RPE) reflecting the *expected mean* reward. Dabney et al. (2020) discovered that individual VTA dopamine neurons instead encode distinct **quantiles** of the full reward probability distribution (distributional RL). How downstream striatal circuits read out, integrate, and act upon this full reward distribution—and how distributional coding interacts with risk sensitivity and exploration—remains open.

#### 2. Current State of Knowledge & Key Literature
- **Dabney, Kurth-Nelson, Uchida, Starkweather, Hassabis, Munos, & Botvinick (2020)**, *"A distributional code for value in dopamine-based reinforcement learning"*, *Nature* 577, 671–675 — Demonstrated asymmetric optimistic/pessimistic scaling across VTA dopamine neurons matching expectile/quantile distributional RL.
- **Bellemare, Dabney, & Munos (2017)**, *"A distributional perspective on reinforcement learning"*, *ICML* — Introduced C51 distributional RL in AI.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- It is unknown how striatal spiny projection neurons (D1/D2) decode heterogeneous dopaminergic expectiles into risk-averse or risk-seeking policies.
- Whether other neuromodulators or non-reward modalities (e.g., aversive/punishment distributions) use parallel distributional codes is unresolved.

#### 4. Potential Computational & AI Principles
- **Distributional Value Critics:** Learning the full return distribution rather than scalar expectations stabilizes deep RL representation learning and enables risk-aware (CVaR) decision making.
- **Heterogeneous Optimistic/Pessimistic Populations:** Maintaining diverse value estimators within a single agent.

#### 5. Silicon Transferability & Caveats
Distributional RL is already well established in AI (C51, QR-DQN, IQN); the remaining gap is understanding how biological striatal microcircuits exploit distributional signals for safe exploration and multi-timescale credit assignment.

#### 6. Proposed Research Directions & Experiments
- Record from identified VTA-to-striatum projection pathways alongside D1/D2 striatal neurons during risk-sensitive choice tasks.
- Test biologically inspired asymmetric D1/D2 expectile readouts in safety-critical RL agents.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Causal manipulation of optimistic vs. pessimistic dopamine subpopulations shifts behavioral risk preferences predictably.
- Computational: Improved tail-risk (CVaR) control and sample efficiency in stochastic/safety-constrained RL environments.

#### 8. Cross-Disciplinary Dependencies
- Deep RL theory, neuroeconomics, and basal ganglia physiology.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 7.5
- **Compute/Data Efficiency (Comp):** 7.5
- **Energy/Hardware Efficiency (Energy):** 6.5
- **Scientific Discovery (Sci):** 8.0
- **Autonomy/Embodied Control (Auto):** 8.0
- **Tractability (Tract):** 8.0
- **Verifiability (Verif):** 7.5
- **Safety/Alignment/Interpretability (Safety):** 8.0
- **Priority Score:** `0.20(7.5) + 0.15(7.5) + 0.15(6.5) + 0.15(8.0) + 0.15(8.0) + 0.10(8.0) + 0.10(7.5) = 7.55`

---

---

### NEURO-021 — Neuromodulatory Control of Uncertainty, Exploration-Exploitation, and Meta-Learning

- **Discipline:** Neuroscience
- **Subfield:** Neuromodulation & Computational Psychiatry
- **Problem Category:** Meta-Learning & Adaptive Gain Control
- **Status:** Open
- **Research Maturity:** Influential Normative Theories / Active Circuit Dissection
- **AI Relevance:** Very High (Adaptive Learning Rates, Exploration & Context-Switch Detection)
- **Evidence Quality:** High (Neuron 2005, Annual Review of Neuroscience 2005)
- **Timeline Outlook:** 3–6 years
**Priority Score:** 3.92 / 5.00 *(Cap: 4, Comp: 4, Energy: 3.8, Sci: 4, Auto: 4.2, Tract: 3.8, Verif: 3.5)*

#### 1. Core Problem Statement
To survive in non-stationary environments, brains must dynamically tune learning rates, sensory gain, and the exploration-exploitation tradeoff. Normative models propose that **norepinephrine** (LC-NE) signals *unexpected uncertainty* (context switches) and regulates tonic exploration vs. phasic exploitation, while **acetylcholine** (ACh) signals *expected uncertainty* (cue unreliability). How these interacting neuromodulators—alongside serotonin and dopamine—coordinate global meta-learning across cortex without destabilizing prior knowledge remains unresolved.

#### 2. Current State of Knowledge & Key Literature
- **Yu & Dayan (2005)**, *"Uncertainty, neuromodulation, and attention"*, *Neuron* 46(4), 681–692 — Formalized Bayesian dissociation between ACh (expected uncertainty) and NE (unexpected uncertainty / neural interrupt).
- **Aston-Jones & Cohen (2005)**, *"An integrative theory of locus coeruleus-norepinephrine function: adaptive gain and optimal performance"*, *Annual Review of Neuroscience* 28, 403–450 — Proposed phasic LC-NE drives exploitation while tonic LC-NE drives exploration.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Recent fiber-photometry and two-photon studies reveal far greater spatial and temporal heterogeneity in LC-NE and basal forebrain ACh release than global "broadcast" models assumed.
- How neuromodulators interact combinatorially at single synapses to set meta-parameters (learning rate, temperature, precision) is poorly quantified.

#### 4. Potential Computational & AI Principles
- **Uncertainty-Gated Meta-Learning:** Separating expected noise (downweight sensory likelihood) from unexpected regime shifts (reset priors and spike learning rate).
- **Low-Dimensional Gain Modulation:** Controlling global exploration/exploitation modes via a handful of scalar/vector modulatory signals rather than retraining weights.

#### 5. Silicon Transferability & Caveats
Meta-RL and Bayesian filtering already model uncertainty explicitly; biological neuromodulation is **not** proven superior to explicit Bayesian or transformer-based in-context meta-learning on stationary tasks, though it offers a lightweight blueprint for continuous non-stationary adaptation in edge agents.

#### 6. Proposed Research Directions & Experiments
- Simultaneous multi-color fiber photometry of DA, NE, ACh, and 5-HT during volatile reversal-learning tasks.
- Design neuromodulated adaptive-gain layers for continual RL agents in non-stationary environments.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Dissecting independent vs. synergistic causal effects of NE and ACh on cortical learning rates during volatility shifts.
- Computational: Faster adaptation to sudden regime shifts with minimal catastrophic forgetting on non-stationary RL benchmarks.

#### 8. Cross-Disciplinary Dependencies
- Bayesian inference, meta-RL, and neuromodulatory imaging.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 8.0
- **Compute/Data Efficiency (Comp):** 8.0
- **Energy/Hardware Efficiency (Energy):** 7.5
- **Scientific Discovery (Sci):** 8.0
- **Autonomy/Embodied Control (Auto):** 8.5
- **Tractability (Tract):** 7.5
- **Verifiability (Verif):** 7.0
- **Safety/Alignment/Interpretability (Safety):** 7.0
- **Priority Score:** `0.20(8.0) + 0.15(8.0) + 0.15(7.5) + 0.15(8.0) + 0.15(8.5) + 0.10(7.5) + 0.10(7.0) = 7.85`

---

---

### NEURO-022 — Tolman-Eichenbaum Relational Maps and Structural Generalization

- **Discipline:** Neuroscience
- **Subfield:** Hippocampal-Entorhinal Systems & Cognitive Maps
- **Problem Category:** Relational Reasoning & World Modeling
- **Status:** Open
- **Research Maturity:** Strong Computational & Empirical Synthesis (Cell 2020)
- **AI Relevance:** Very High (Zero-Shot Structural Generalization & Abstract World Models)
- **Evidence Quality:** Very High (Cell 2020)
- **Timeline Outlook:** 3–6 years
**Priority Score:** 4.00 / 5.00 *(Cap: 4.2, Comp: 4.2, Energy: 3.5, Sci: 4, Auto: 4.2, Tract: 3.8, Verif: 3.8)*

#### 1. Core Problem Statement
The hippocampal-entorhinal formation supports both spatial navigation (place cells, grid cells) and abstract non-spatial relational reasoning (social hierarchies, conceptual spaces). The Tolman-Eichenbaum Machine (TEM) proposes that medial entorhinal cortex (MEC) encodes factorized structural/transition bases while hippocampus binds structure to sensory observations. How this factorized relational machinery scales to arbitrary, deeply nested, or continuous real-world causal graphs remains an open problem.

#### 2. Current State of Knowledge & Key Literature
- **Whittington, Muller, Mark, Chen, Barry, Burgess, & Behrens (2020)**, *"The Tolman-Eichenbaum Machine: Unifying space and relational memory through generalization in the hippocampal formation"*, *Cell* 183(5), 1249–1263 — Unified spatial and non-spatial generalization via factorized structural-sensory binding; emergent grid, border, and place cells.
- **Behrens et al. (2018)**, *"What is a cognitive map? Organizing knowledge for flexible behavior"*, *Neuron* 100(2), 490–509 — Reviewed how cognitive maps generalize across domains.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- TEM models primarily handle 2D/graph-like discrete transitions; how entorhinal-hippocampal circuits handle hierarchical, compositional, or high-dimensional physical dynamics is unresolved.
- Standard transformers lack explicit structural-sensory factorization, often failing at systematic relational extrapolation.

#### 4. Potential Computational & AI Principles
- **Factorized Transition-Observation Binding:** Separating reusable transition/relational structure from domain-specific sensory content for zero-shot transfer to isomorphic worlds.
- **Structural Remapping Priors:** Constraining memory binding to preserve underlying graph topology across contexts.

#### 5. Silicon Transferability & Caveats
TEM-inspired relational architectures (e.g., TEM-t) are promising on structured graph/spatial benchmarks, but scaling factorized structural bases to noisy, open-ended multimodal internet data without losing flexibility remains unproven.

#### 6. Proposed Research Directions & Experiments
- Record MEC grid and hippocampal place cells during rapid transfer between isomorphic non-spatial relational tasks.
- Incorporate TEM-style factorized structural-sensory binding into multimodal world models and test on systematic generalization suites.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Demonstrating invariant structural codes in human/rodent MEC across abstract non-spatial task transfers.
- Computational: Significant gains in out-of-distribution relational and spatial extrapolation over standard transformer baselines.

#### 8. Cross-Disciplinary Dependencies
- Graph representation learning, world models, and hippocampal physiology.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 8.5
- **Compute/Data Efficiency (Comp):** 8.5
- **Energy/Hardware Efficiency (Energy):** 7.0
- **Scientific Discovery (Sci):** 8.0
- **Autonomy/Embodied Control (Auto):** 8.5
- **Tractability (Tract):** 7.5
- **Verifiability (Verif):** 7.5
- **Safety/Alignment/Interpretability (Safety):** 7.5
- **Priority Score:** `0.20(8.5) + 0.15(8.5) + 0.15(7.0) + 0.15(8.0) + 0.15(8.5) + 0.10(7.5) + 0.10(7.5) = 8.00`

---

---

### NEURO-023 — Thalamic (Pulvinar / Mediodorsal) Routing and Cortico-Cortical Gating

- **Discipline:** Neuroscience
- **Subfield:** Thalamocortical Systems & Attention
- **Problem Category:** Dynamic Information Routing
- **Status:** Open
- **Research Maturity:** Strong Causal Evidence in Primates/Rodents / Under-Explored in AI
- **AI Relevance:** High (Dynamic Sparse Routing & Context-Dependent Attention)
- **Evidence Quality:** High (Science 2012, Nature Neuroscience 2017/2018)
- **Timeline Outlook:** 3–6 years
**Priority Score:** 3.73 / 5.00 *(Cap: 3.8, Comp: 3.8, Energy: 3.8, Sci: 3.8, Auto: 3.8, Tract: 3.8, Verif: 3.5)*

#### 1. Core Problem Statement
Higher-order thalamic nuclei—such as the pulvinar and mediodorsal (MD) thalamus—do not merely relay sensory inputs; they sit in dense reciprocal loops with cortex, acting as a dynamic "switchboard" that synchronizes cortical areas and gates information transmission based on behavioral goals. How transthalamic routing complements direct cortico-cortical connections—and whether an analogous low-dimensional "routing hub" improves artificial architectures—remains open.

#### 2. Current State of Knowledge & Key Literature
- **Saalmann, Pinsk, Wang, Li, & Kastner (2012)**, *"The pulvinar regulates information transmission between cortical areas based on attention demands"*, *Science* 337(6095), 753–756 — Showed pulvinar synchronizes V4 and TEO in alpha/beta bands to route attended information.
- **Halassa & Kastner (2017)**, *"Thalamic functions in distributed cognitive control"*, *Nature Neuroscience* 20, 1669–1679 — Synthesized how MD thalamus and pulvinar provide gain control and flexible switching across cortical ensembles.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- The exact computational division of labor between direct cortico-cortical projections and indirect cortico-thalamo-cortical pathways is still unclear.
- Modern AI relies on dense quadratic self-attention or flat MoE routers rather than a compact, recurrently coupled thalamic routing hub.

#### 4. Potential Computational & AI Principles
- **Centralized Low-Bandwidth Routing Hubs:** Using a small, specialized "thalamic" bottleneck to dynamically modulate gain and synchronize communication between large cortical modules, reducing $O(N^2)$ direct cross-module routing.
- **Oscillatory / Phase-Gated Routing:** Coordinating subnetwork communication via shared control signals.

#### 5. Silicon Transferability & Caveats
Standard transformer attention already achieves flexible routing via QKV projections; transthalamic hub routing is **not** yet proven to outperform multi-head self-attention on language/vision tasks, though it may reduce communication overhead in modular/distributed multi-agent or neuromorphic systems.

#### 6. Proposed Research Directions & Experiments
- Dual-region perturbations testing how MD/pulvinar silencing alters cortico-cortical effective connectivity during task switching.
- Design modular AI architectures with a compact recurrent "thalamic" router mediating communication between specialized sub-networks.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Quantitative dissociation of information content carried by direct vs. transthalamic pathways.
- Computational: Modular multi-task networks with a thalamic routing bottleneck matching dense cross-attention at lower FLOPs/memory.

#### 8. Cross-Disciplinary Dependencies
- Thalamocortical anatomy, modular deep learning, and oscillatory dynamics.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 7.5
- **Compute/Data Efficiency (Comp):** 7.5
- **Energy/Hardware Efficiency (Energy):** 7.5
- **Scientific Discovery (Sci):** 7.5
- **Autonomy/Embodied Control (Auto):** 7.5
- **Tractability (Tract):** 7.5
- **Verifiability (Verif):** 7.0
- **Safety/Alignment/Interpretability (Safety):** 7.0
- **Priority Score:** `0.20(7.5) + 0.15(7.5) + 0.15(7.5) + 0.15(7.5) + 0.15(7.5) + 0.10(7.5) + 0.10(7.0) = 7.45`

---

---

### NEURO-024 — Active Inference, Expected Free Energy, and Unified Perception-Action

- **Discipline:** Neuroscience
- **Subfield:** Theoretical & Computational Neuroscience
- **Problem Category:** Unified Objective Functions for Embodied Agents
- **Status:** Open (Active Debate Over Empirical Falsifiability & Scaling)
- **Research Maturity:** Mature Mathematical Formalism / Early Deep-RL Scaling
- **AI Relevance:** High (Principled Exploration-Exploitation & Epistemic Curiosity)
- **Evidence Quality:** Moderate-High (Extensive theoretical literature; mixed empirical specificity)
- **Timeline Outlook:** 4–8 years
**Priority Score:** 3.67 / 5.00 *(Cap: 3.8, Comp: 3.8, Energy: 3.2, Sci: 3.8, Auto: 4.2, Tract: 3.5, Verif: 3.2)*

#### 1. Core Problem Statement
Active inference proposes that perception, learning, and action all emerge from a single objective: minimizing **variational free energy** (for inference) and **expected free energy** (for planning), naturally unifying pragmatic reward-seeking with epistemic information-gain (curiosity). Whether the brain literally computes expected free energy—and whether active inference can scale beyond low-dimensional POMDPs to high-dimensional robotics and open-ended environments—remains an open challenge.

#### 2. Current State of Knowledge & Key Literature
- **Friston, FitzGerald, Rigoli, Schwartenbeck, & Pezzulo (2017)**, *"Active inference: A process theory"*, *Neural Computation* 29(1), 1–49 — Mapped variational free-energy minimization onto neuronal message passing and dopaminergic/cholinergic dynamics.
- **Parr, Pezzulo, & Friston (2022)**, *Active Inference: The Free Energy Principle in Mind, Brain, and Behavior*, MIT Press — Comprehensive synthesis of continuous and discrete-time active inference.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Exact evaluation of expected free energy over deep planning horizons is computationally intractable ($O(|A|^T)$) without strong amortizations or approximations.
- Critics note the Free Energy Principle can be overly flexible/unfalsifiable unless paired with specific, constrained process models.

#### 4. Potential Computational & AI Principles
- **Intrinsic Epistemic-Pragmatic Unification:** Treating curiosity (information gain about latent states/parameters) and goal achievement as two terms of one principled objective, avoiding ad-hoc intrinsic-reward tuning.
- **Amortized Generative Planning:** Casting control as probabilistic inference over future trajectories.

#### 5. Silicon Transferability & Caveats
Deep active inference agents currently lag behind state-of-the-art model-based RL (e.g., DreamerV3, TD-MPC2) on high-dimensional continuous-control benchmarks; biological plausibility does **not** automatically yield sample or compute superiority in silicon.

#### 6. Proposed Research Directions & Experiments
- Derive falsifiable neural predictions contrasting expected free energy against standard KL-regularized RL in primate foraging tasks.
- Combine amortized world models (e.g., Dreamer-style latent dynamics) with expected-free-energy planners on sparse-reward robotics tasks.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Quantitative model comparison showing expected-free-energy terms explain human/animal exploratory choices better than $\epsilon$-greedy or UCB baselines.
- Computational: Matching or exceeding DreamerV3 / PPO on sparse-reward, partially observable embodied benchmarks.

#### 8. Cross-Disciplinary Dependencies
- Variational Bayesian inference, model-based RL, and control theory.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 7.5
- **Compute/Data Efficiency (Comp):** 7.5
- **Energy/Hardware Efficiency (Energy):** 6.5
- **Scientific Discovery (Sci):** 7.5
- **Autonomy/Embodied Control (Auto):** 8.5
- **Tractability (Tract):** 7.0
- **Verifiability (Verif):** 6.5
- **Safety/Alignment/Interpretability (Safety):** 7.5
- **Priority Score:** `0.20(7.5) + 0.15(7.5) + 0.15(6.5) + 0.15(7.5) + 0.15(8.5) + 0.10(7.0) + 0.10(6.5) = 7.40`

---

---

### NEURO-025 — Hierarchical Reinforcement Learning, Options, and Rostro-Caudal Prefrontal Gradients

- **Discipline:** Neuroscience
- **Subfield:** Decision Neuroscience & Executive Control
- **Problem Category:** Temporal Abstraction & Hierarchical Planning
- **Status:** Open
- **Research Maturity:** Influential Conceptual Mapping / Early Circuit Mechanisms
- **AI Relevance:** Very High (Long-Horizon Agentic Planning & Reusable Subroutines)
- **Evidence Quality:** High (Cognition 2009 & neuroimaging/electrophysiology)
- **Timeline Outlook:** 3–7 years
**Priority Score:** 3.96 / 5.00 *(Cap: 4.2, Comp: 4, Energy: 3.5, Sci: 3.8, Auto: 4.5, Tract: 3.8, Verif: 3.8)*

#### 1. Core Problem Statement
Animals effortlessly decompose multi-step goals into reusable, temporally extended subroutines ("options" in Hierarchical RL), organized along a rostro-caudal gradient in prefrontal cortex (more abstract goals anteriorly, concrete motor plans posteriorly). How the brain autonomously *discovers* useful subgoals/options from unstructured experience—and learns option-level credit assignment across nested timescales—remains an open problem in both neuroscience and AI.

#### 2. Current State of Knowledge & Key Literature
- **Botvinick, Niv, & Barto (2009)**, *"Hierarchically organized behavior and its neural foundations: A reinforcement-learning perspective"*, *Cognition* 113(3), 262–280 — Mapped the RL options framework onto prefrontal-striatal hierarchies and dopaminergic subgoal RPEs.
- **Badre & Nee (2018)**, *"Frontal cortex and the hierarchical control of behavior"*, *Trends in Cognitive Sciences* 22(2), 170–188 — Refined the functional organization of rostro-caudal prefrontal abstraction.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Autonomous option/subgoal discovery without hand-engineered bottlenecks remains brittle in both biological models and deep HRL.
- How dopamine signals simultaneously train low-level motor policies and high-level option-selection policies without cross-level credit confusion is unresolved.

#### 4. Potential Computational & AI Principles
- **Temporally Abstracted Skill Libraries:** Learning reusable sub-policies with learned initiation and termination sets that compress long-horizon planning trees.
- **Hierarchical Prediction Errors:** Computing nested RPEs at subgoal boundaries rather than only at atomic timesteps.

#### 5. Silicon Transferability & Caveats
In modern AI, LLM-based agents achieve hierarchical planning via natural-language chain-of-thought and tool calls rather than continuous-state HRL options; biological HRL mechanisms are **not** yet proven to outperform language-scaffolded planning on symbolic tasks, though they are critical for continuous embodied robotics.

#### 6. Proposed Research Directions & Experiments
- Record across rostral/caudal PFC and striatum while animals learn multi-step tasks requiring spontaneous subgoal discovery.
- Pair successor-representation graph partitioning with cortical-style hierarchical option discovery in embodied agents.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Identifying distinct option-boundary RPEs in striatum/VTA that decouple from atomic action outcomes.
- Computational: Zero-shot recombination of learned continuous-control options on unseen long-horizon robotics tasks.

#### 8. Cross-Disciplinary Dependencies
- Hierarchical RL, robotics, and prefrontal-striatal physiology.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 8.5
- **Compute/Data Efficiency (Comp):** 8.0
- **Energy/Hardware Efficiency (Energy):** 7.0
- **Scientific Discovery (Sci):** 7.5
- **Autonomy/Embodied Control (Auto):** 9.0
- **Tractability (Tract):** 7.5
- **Verifiability (Verif):** 7.5
- **Safety/Alignment/Interpretability (Safety):** 7.5
- **Priority Score:** `0.20(8.5) + 0.15(8.0) + 0.15(7.0) + 0.15(7.5) + 0.15(9.0) + 0.10(7.5) + 0.10(7.5) = 7.90`

---

---

### NEURO-026 — Successor Representations and Predictive Cognitive Maps

- **Discipline:** Neuroscience
- **Subfield:** Hippocampal Systems & Reinforcement Learning
- **Problem Category:** Model-Based / Model-Free Hybrid Planning
- **Status:** Open
- **Research Maturity:** Strong Empirical & Computational Support (Nature Neuroscience 2017)
- **AI Relevance:** High (Fast Re-Planning Under Shifting Goals & Latent Transition Maps)
- **Evidence Quality:** High (Dayan 1993, Stachenfeld et al. 2017)
- **Timeline Outlook:** 2–5 years
**Priority Score:** 3.89 / 5.00 *(Cap: 3.8, Comp: 4, Energy: 3.8, Sci: 3.8, Auto: 4.2, Tract: 4, Verif: 3.8)*

#### 1. Core Problem Statement
Pure model-free RL is fast but inflexible when rewards change; pure model-based tree search is flexible but computationally prohibitive over long horizons. The **Successor Representation (SR)** bridges both by caching expected discounted future state occupancies ($M = (I - \gamma T)^{-1}$), allowing instant value recomputation via $V = M R$ when rewards shift. How hippocampal-entorhinal circuits learn, compress, and generalize SRs across continuous, high-dimensional state spaces—and combine them with full model-based replay when transition structure itself changes—remains open.

#### 2. Current State of Knowledge & Key Literature
- **Stachenfeld, Botvinick, & Gershman (2017)**, *"The hippocampus as a predictive map"*, *Nature Neuroscience* 20, 845–853 — Showed hippocampal place fields exhibit asymmetric skewing and clustering around bottlenecks predicted by the Successor Representation.
- **Dayan (1993)**, *"Improving generalization for temporal difference learning: the successor representation"*, *Neural Computation* 5(4), 613–624 — Introduced the SR formalism.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Because $M$ is policy-dependent, changing the optimal policy (e.g., after a wall opens or reward moves far away) invalidates the cached SR, requiring either slow experience or hippocampal replay to update.
- Scaling tabular SR to continuous, pixel-level environments (Successor Features) requires learning linearizing state-feature spaces whose generality is still limited.

#### 4. Potential Computational & AI Principles
- **Decoupled Dynamics-Reward Caching:** Separating transition-occupancy statistics from reward functions for instant zero-shot goal re-weighting.
- **Spectral Graph Compression:** Using eigenvectors of the SR (proto-value functions / grid-cell-like bases) for multi-scale spatial/relational abstraction.

#### 5. Silicon Transferability & Caveats
Successor Features have not displaced world-model rollouts (e.g., Dreamer, MuZero) in general deep RL because policy-dependence limits off-policy reuse when environments are highly non-stationary.

#### 6. Proposed Research Directions & Experiments
- Test how hippocampal replay updates SRs vs. full transition models after abrupt barrier/topology changes.
- Combine Successor Features with latent world models for fast test-time goal adaptation in robotics.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Dissociating SR-cached re-valuation from full model-based tree search in rodent/human navigation.
- Computational: Faster test-time adaptation to novel reward functions than model-free and lower compute than full MCTS.

#### 8. Cross-Disciplinary Dependencies
- Reinforcement learning, spectral graph theory, and hippocampal physiology.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 7.5
- **Compute/Data Efficiency (Comp):** 8.0
- **Energy/Hardware Efficiency (Energy):** 7.5
- **Scientific Discovery (Sci):** 7.5
- **Autonomy/Embodied Control (Auto):** 8.5
- **Tractability (Tract):** 8.0
- **Verifiability (Verif):** 7.5
- **Safety/Alignment/Interpretability (Safety):** 7.0
- **Priority Score:** `0.20(7.5) + 0.15(8.0) + 0.15(7.5) + 0.15(7.5) + 0.15(8.5) + 0.10(8.0) + 0.10(7.5) = 7.65`

---

---

### NEURO-027 — Efference Copy, Internal Forward Models, and Cerebellar-Cortical Prediction

- **Discipline:** Neuroscience
- **Subfield:** Sensorimotor Control & Cerebellar Physiology
- **Problem Category:** Predictive State Estimation & Embodied Control
- **Status:** Open (Extension from Motor to Cognitive Forward Models)
- **Research Maturity:** Classic Motor Theory / Emerging Cognitive Evidence
- **AI Relevance:** High (Low-Latency Robotics Control & World-Model State Estimation)
- **Evidence Quality:** High (Nature Reviews Neuroscience 2008/2011, Nature 2017)
- **Timeline Outlook:** 3–6 years
**Priority Score:** 3.81 / 5.00 *(Cap: 3.5, Comp: 3.8, Energy: 3.8, Sci: 3.8, Auto: 4.5, Tract: 3.8, Verif: 3.8)*

#### 1. Core Problem Statement
Biological sensory feedback is slow (tens to hundreds of milliseconds), yet animals execute rapid, fluid movements and distinguish self-generated sensations from external events using **efference copies** routed into **internal forward models** (primarily in the cerebellum). Recently, cerebellar circuits have been shown to encode cognitive and reward expectations as well. How cerebro-cerebellar loops implement general-purpose, ultra-fast forward models for both motor control and abstract cognitive state transitions remains an open problem.

#### 2. Current State of Knowledge & Key Literature
- **Wolpert, Diedrichsen, & Flanagan (2011)**, *"Principles of sensorimotor learning"*, *Nature Reviews Neuroscience* 12, 739–751 — Synthesized forward/inverse internal models, sensory prediction errors, and state estimation.
- **Crapse & Sommer (2008)**, *"Corollary discharge across the animal kingdom"*, *Nature Reviews Neuroscience* 9, 587–600 — Mapped corollary discharge circuits across species.
- **Wagner, Kim, Savall, Schnitzer, & Luo (2017)**, *"Cerebellar granule cells encode the expectation of reward"*, *Nature* 544, 96–100; **Wagner & Luo (2020)**, *Trends in Neurosciences* — Extended cerebellar predictive coding into cognitive domains.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- How the uniform, crystalline cerebellar microcircuit (granule cells $\to$ Purkinje cells $\to$ deep cerebellar nuclei) interfaces with diverse neocortical areas to predict non-motor cognitive states is poorly understood.
- Separating sensory prediction errors from reward prediction errors in cerebro-cerebellar loops remains experimentally challenging.

#### 4. Potential Computational & AI Principles
- **Dedicated Fast Forward-Model Coprocessors:** Offloading high-frequency dynamics prediction and sensory-cancellation to a specialized, massively parallel expansion-recoding module (cerebellum-like architecture).
- **Self-Other Sensory Cancellation:** Subtracting predicted self-action consequences before higher-level world modeling.

#### 5. Silicon Transferability & Caveats
Standard robotics already uses Kalman filters, MPC, and learned dynamics models; cerebellar-specific architectures are **not** yet proven to outperform transformer/MLP world models in simulation, though their high-fanout sparse expansion (granule layer) is attractive for low-latency edge motor controllers.

#### 6. Proposed Research Directions & Experiments
- Simultaneous recording of motor/prefrontal cortex and cerebellar Purkinje/granule cells during coupled motor-cognitive tasks.
- Benchmark cerebellar-inspired sparse-expansion forward-model modules in high-DoF legged/dexterous robotics with realistic sensor delays.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Causal perturbation of cerebro-cerebellar loops impairing non-motor predictive timing/state estimation.
- Computational: Superior real-time control stability under 50–150 ms sensorimotor feedback delays.

#### 8. Cross-Disciplinary Dependencies
- Cerebellar physiology, optimal control theory, and dexterous robotics.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 7.0
- **Compute/Data Efficiency (Comp):** 7.5
- **Energy/Hardware Efficiency (Energy):** 7.5
- **Scientific Discovery (Sci):** 7.5
- **Autonomy/Embodied Control (Auto):** 9.0
- **Tractability (Tract):** 7.5
- **Verifiability (Verif):** 7.5
- **Safety/Alignment/Interpretability (Safety):** 6.5
- **Priority Score:** `0.20(7.0) + 0.15(7.5) + 0.15(7.5) + 0.15(7.5) + 0.15(9.0) + 0.10(7.5) + 0.10(7.5) = 7.50`

---

---

### NEURO-028 — Developmental Critical Periods, Molecular Brakes, and Staged Curriculum Plasticity

- **Discipline:** Neuroscience
- **Subfield:** Developmental Neurobiology
- **Problem Category:** Curriculum Learning & Plasticity Scheduling
- **Status:** Open
- **Research Maturity:** Well-Characterized Cellular Triggers/Brakes / Early AI Analogues
- **AI Relevance:** Medium-High (Staged Pretraining-to-Fine-Tuning & Plasticity Decay)
- **Evidence Quality:** High (Nature Reviews Neuroscience 2005)
- **Timeline Outlook:** 3–7 years
**Priority Score:** 3.58 / 5.00 *(Cap: 3.2, Comp: 3.8, Energy: 3.2, Sci: 4, Auto: 3.5, Tract: 3.8, Verif: 3.8)*

#### 1. Core Problem Statement
Developing brains open **critical periods** of heightened structural plasticity—triggered by maturation of fast-spiking parvalbumin ($PV^+$) inhibitory interneurons—and subsequently close them using structural "brakes" like perineuronal nets (PNNs) and myelin-associated inhibitors, locking in foundational sensory/language representations while permitting restricted adult plasticity. Why biological intelligence requires sequential critical periods rather than uniform lifelong plasticity—and how staged plasticity schedules might prevent early overfitting or late-stage forgetting in AI—remains open.

#### 2. Current State of Knowledge & Key Literature
- **Hensch (2005)**, *"Critical period plasticity in local cortical circuits"*, *Nature Reviews Neuroscience* 6, 877–888 — Established E/I balance ($PV^+$ maturation) as the trigger and PNNs as structural brakes for critical periods.
- **Achille, Rovere, & Soatto (2019)**, *"Critical learning periods in deep networks"*, *ICLR* — Showed deep CNNs exhibit analogous "critical periods" where early sensory deficits permanently impair final performance.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- How the brain coordinates cascading critical periods across sensory, motor, and associative hierarchies so lower layers stabilize before higher layers finalize is not fully mapped.
- In AI, artificial "plasticity loss" in continual RL is typically treated as a bug to eliminate, whereas biology intentionally *closes* critical periods to stabilize foundations.

#### 4. Potential Computational & AI Principles
- **Hierarchical Plasticity Annealing:** Progressively locking lower-level feature extractors via structural regularization once E/I-like statistics stabilize, preserving capacity in higher associative layers.
- **Targeted Re-Opening of Plasticity:** Selectively dissolving "brakes" on specific subnetworks for controlled domain adaptation.

#### 5. Silicon Transferability & Caveats
In AI, freezing early layers and learning-rate cosine schedules already capture coarse analogues of critical periods; biological PNN mechanisms are **not** proven to beat standard layer-wise learning-rate decay on static pretraining, though they offer insights for lifelong continual RL.

#### 6. Proposed Research Directions & Experiments
- Map transcriptional and PNN trajectories across sensory-to-prefrontal cortical hierarchies in developing animals.
- Test hierarchical layer-wise plasticity-brake schedules in lifelong embodied agents.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Causal demonstration that premature or delayed PNN formation in V1 disrupts downstream associative circuit maturation.
- Computational: Improved stability-plasticity frontier in continual multi-stage training vs. uniform learning rates.

#### 8. Cross-Disciplinary Dependencies
- Developmental neurobiology, continual learning, and optimization dynamics.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 6.5
- **Compute/Data Efficiency (Comp):** 7.5
- **Energy/Hardware Efficiency (Energy):** 6.5
- **Scientific Discovery (Sci):** 8.0
- **Autonomy/Embodied Control (Auto):** 7.0
- **Tractability (Tract):** 7.5
- **Verifiability (Verif):** 7.5
- **Safety/Alignment/Interpretability (Safety):** 6.5
- **Priority Score:** `0.20(6.5) + 0.15(7.5) + 0.15(6.5) + 0.15(8.0) + 0.15(7.0) + 0.10(7.5) + 0.10(7.5) = 7.10`

---

---

### NEURO-029 — The Genomic Bottleneck: Innate Wiring Priors vs. Experience-Driven Learning

- **Discipline:** Neuroscience
- **Subfield:** Evolutionary & Developmental Neurobiology
- **Problem Category:** Inductive Biases & Neural Architecture Compression
- **Status:** Open
- **Research Maturity:** Influential Theoretical Critique (Nature Communications 2019) / Active Modeling
- **AI Relevance:** Very High (Few-Shot Generalization & Compressed Architectural Priors)
- **Evidence Quality:** High (Nature Communications 2019 + developmental neurobiology)
- **Timeline Outlook:** 4–8 years
**Priority Score:** 3.98 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 3.8, Sci: 4, Auto: 4.2, Tract: 3.5, Verif: 3.5)*

#### 1. Core Problem Statement
Animals exhibit complex, adaptive behaviors almost immediately after birth (precocial locomotion, innate avoidance, rapid few-shot learning) despite the genome (~$10^9$ bits) being orders of magnitude too small to specify ~$10^{14}$ individual synaptic weights. Zador (2019) termed this the **genomic bottleneck**: evolution must compress wiring rules and inductive biases into compact developmental programs that self-assemble functional circuits. What mathematical form these compressed wiring rules take—and how to discover analogous developmental priors for AI—remains an open frontier.

#### 2. Current State of Knowledge & Key Literature
- **Zador (2019)**, *"A critique of pure learning and what artificial neural networks can learn from animal brains"*, *Nature Communications* 10, 3770 — Argued that animal rapid learning depends on evolutionarily encoded wiring rules compressed through the genomic bottleneck rather than *tabula rasa* unsupervised learning.
- **Koulakov, Shuvaev, Lachi, & Zador (2021)**, *"Encoding innate ability through a genomic bottleneck"*, *bioRxiv* / *PNAS* (preprint-to-paper line) — Formalized low-rank/bilinear developmental weight compression.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Current ML pretraining achieves strong inductive biases via massive data + compute rather than compact developmental programs; evolutionary/outer-loop search over architectures in AI is computationally expensive.
- Biological developmental programs (chemoaffinity gradients, cell-type-specific adhesion molecules) are only partially mapped at connectome resolution.

#### 4. Potential Computational & AI Principles
- **Generative / Developmental Weight Compression:** Encoding large neural networks via compact hypernetworks or local cell-type-pair wiring rules ($W = f(\text{cell-type}_i, \text{cell-type}_j, \text{position})$) that unfold into ready-to-act circuits.
- **Strong Innate Structural Priors:** Separating evolutionary/developmental structural initialization from fast lifetime plasticity.

#### 5. Silicon Transferability & Caveats
In AI, large-scale self-supervised pretraining on internet data already serves as an effective "outer loop" for inductive biases; genomic-bottleneck developmental encodings are **not** yet proven to beat large-scale pretraining in general capabilities, though they are compelling for sample-efficient embodied robotics where internet-scale interaction data does not exist.

#### 6. Proposed Research Directions & Experiments
- Extract cell-type-to-cell-type connectivity rules from whole-brain connectomes (FlyWire, mouse MICrONS) to quantify compressibility.
- Train compact developmental hypernetworks that generate zero-shot capable embodied control policies.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Predicting >80% of synaptic connectivity statistics in a cortical column from transcriptomic cell-type rules alone.
- Computational: Orders-of-magnitude fewer lifetime samples to reach competence in unseen embodied environments.

#### 8. Cross-Disciplinary Dependencies
- Developmental genetics, connectomics, and meta-learning / hypernetworks.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 8.0
- **Compute/Data Efficiency (Comp):** 9.0
- **Energy/Hardware Efficiency (Energy):** 7.5
- **Scientific Discovery (Sci):** 8.0
- **Autonomy/Embodied Control (Auto):** 8.5
- **Tractability (Tract):** 7.0
- **Verifiability (Verif):** 7.0
- **Safety/Alignment/Interpretability (Safety):** 7.0
- **Priority Score:** `0.20(8.0) + 0.15(9.0) + 0.15(7.5) + 0.15(8.0) + 0.15(8.5) + 0.10(7.0) + 0.10(7.0) = 7.95`

---

---

### NEURO-030 — Multimodal Sensory Binding and Communication Through Coherence

- **Discipline:** Neuroscience
- **Subfield:** Sensory Integration & Oscillatory Dynamics
- **Problem Category:** Dynamic Feature Binding & Cross-Modal Alignment
- **Status:** Open (Debated Mechanism)
- **Research Maturity:** Decades of Empirical Correlates / Causal Sufficiency Contested
- **AI Relevance:** Medium-High (Dynamic Compositional Binding Without Quadratic Cross-Attention)
- **Evidence Quality:** High (Neuron 2015, Nature Reviews Neuroscience 2001)
- **Timeline Outlook:** 3–7 years
**Priority Score:** 3.55 / 5.00 *(Cap: 3.5, Comp: 3.5, Energy: 3.5, Sci: 3.8, Auto: 3.8, Tract: 3.5, Verif: 3.2)*

#### 1. Core Problem Statement
The brain processes visual, auditory, tactile, and semantic features in anatomically segregated areas, yet integrates them into unified, compositional objects without confounding simultaneous items ("the binding problem"). Whether this relies primarily on **oscillatory synchrony / Communication Through Coherence (CTC)** (gamma/beta phase-locking), spatial/feature attention, or high-dimensional conjunctive coding—and how distributed dynamic binding operates without exploding parameter count—remains unresolved.

#### 2. Current State of Knowledge & Key Literature
- **Fries (2015)**, *"Rhythms for cognition: communication through coherence"*, *Neuron* 88(1), 220–235 — Proposed rhythmic excitability windows synchronize sender and receiver populations to route and bind distributed information.
- **Engel, Fries, & Singer (2001)**, *"Dynamic predictions: oscillations and synchrony in top-down processing"*, *Nature Reviews Neuroscience* 2, 704–716 — Reviewed temporal binding-by-synchrony.
- **Treisman (1996)** — Feature Integration Theory emphasizing spatial attention as the binding substrate.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Critics (e.g., Ray & Maunsell) argue gamma oscillations vary with stimulus contrast/size in ways inconsistent with a universal binding clock, suggesting synchrony may be an epiphenomenon of local E/I balance rather than a causal routing code.
- Standard AI models suffer from "binding errors" (e.g., swapping attributes across multiple objects) unless using heavy cross-attention or object-centric slot architectures.

#### 4. Potential Computational & AI Principles
- **Complex-Valued / Phase-Tagging Binding:** Using phase offsets in complex-valued or oscillatory neural networks to dynamically group distributed features into coherent object slots without duplicating weights.
- **Slot-Free Compositional Grouping:** Dynamic temporal/phase tagging of active feature subsets.

#### 5. Silicon Transferability & Caveats
Complex-valued / oscillatory binding networks (e.g., Deep Complex Networks, AKOrN) are intriguing for object-centric vision, but are **not** yet proven to outperform standard transformer cross-attention + slot attention at scale.

#### 6. Proposed Research Directions & Experiments
- Closed-loop phase-specific optogenetic perturbations disrupting inter-areal gamma coherence while holding firing rates constant during multi-object binding tasks.
- Benchmark oscillatory/phase-binding layers on multi-object compositional reasoning and OOD visual binding benchmarks.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Causal demonstration that shifting inter-areal oscillatory phase induces predictable feature-binding swaps.
- Computational: Zero-shot multi-object binding accuracy under high object clutter with lower memory than full quadratic attention.

#### 8. Cross-Disciplinary Dependencies
- Oscillatory electrophysiology, complex-valued neural networks, and object-centric representation learning.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 7.0
- **Compute/Data Efficiency (Comp):** 7.0
- **Energy/Hardware Efficiency (Energy):** 7.0
- **Scientific Discovery (Sci):** 7.5
- **Autonomy/Embodied Control (Auto):** 7.5
- **Tractability (Tract):** 7.0
- **Verifiability (Verif):** 6.5
- **Safety/Alignment/Interpretability (Safety):** 7.0
- **Priority Score:** `0.20(7.0) + 0.15(7.0) + 0.15(7.0) + 0.15(7.5) + 0.15(7.5) + 0.10(7.0) + 0.10(6.5) = 7.10`

---

---

### NEURO-031 — Neural Criticality and Homeostatic Tuning to the Edge of Chaos

- **Discipline:** Neuroscience
- **Subfield:** Theoretical & Systems Neuroscience
- **Problem Category:** Dynamical Regimes & Information Transmission
- **Status:** Open
- **Research Maturity:** Strong In Vivo Evidence (Neuron 2019) / Causal Necessity Debated
- **AI Relevance:** Medium (Self-Tuning Recurrent Stability & Maximal Dynamic Range)
- **Evidence Quality:** High (J. Neurosci 2003, Neuron 2019)
- **Timeline Outlook:** 3–6 years
**Priority Score:** 3.49 / 5.00 *(Cap: 3.2, Comp: 3.5, Energy: 3.5, Sci: 4, Auto: 3.2, Tract: 3.5, Verif: 3.5)*

#### 1. Core Problem Statement
Cortical networks exhibit power-law **neuronal avalanches** characteristic of systems poised near a critical phase transition ("edge of chaos"), and Ma et al. (2019) demonstrated that living cortex actively homeostatically re-tunes itself back to criticality after sensory perturbation—independently of mean firing rates. Why criticality is actively defended as a homeostatic setpoint, what exact computational quantities it optimizes in behaving animals, and how to build self-tuning critical dynamics into deep recurrent AI remain open.

#### 2. Current State of Knowledge & Key Literature
- **Ma, Turrigiano, Wessel, & Hengen (2019)**, *"Cortical circuit dynamics are homeostatically tuned to criticality in vivo"*, *Neuron* 104(4), 655–664 — Proved criticality is an actively regulated homeostatic setpoint in freely behaving rodents.
- **Beggs & Plenz (2003)**, *"Neuronal avalanches in neocortical circuits"*, *Journal of Neuroscience* 23(35), 11167–11177 — First experimental observation of power-law neuronal avalanches in cortex.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Power-law distributions alone can arise from non-critical mechanisms (e.g., neutral models or spatial subsampling artifacts), sparking ongoing methodological debate.
- The causal link between deviation from criticality and specific cognitive/computational failure modes in real-time behavior is still being established.

#### 4. Potential Computational & AI Principles
- **Homeostatic Criticality Regularizers:** Local unsupervised rules that keep recurrent Jacobians near unit spectral radius ($\lambda_{\max} \approx 1$), maximizing memory horizon and dynamic range without vanishing/exploding gradients.
- **Self-Organized Reservoir Adaptation:** Online tuning of recurrent networks to changing input statistics.

#### 5. Silicon Transferability & Caveats
Modern State-Space Models (e.g., S4, Mamba) and unitary/orthogonal RNNs achieve long-range memory via explicit mathematical parameterization (HiPPO / eigenvalue constraints) rather than self-organized criticality; biological criticality is **not** proven to outperform engineered SSM parameterizations.

#### 6. Proposed Research Directions & Experiments
- Track trial-by-trial behavioral accuracy alongside real-time criticality metrics (branching ratio, DCC) during perceptual tasks.
- Compare homeostatic criticality-tuned RNNs against modern SSMs on continual non-stationary time-series benchmarks.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Causal demonstration that pushing cortical circuits away from criticality degrades information capacity and task performance before firing rates change.
- Computational: Autonomous recovery of long-range sequence memory after severe weight/input perturbations.

#### 8. Cross-Disciplinary Dependencies
- Statistical physics, dynamical systems, and state-space sequence modeling.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 6.5
- **Compute/Data Efficiency (Comp):** 7.0
- **Energy/Hardware Efficiency (Energy):** 7.0
- **Scientific Discovery (Sci):** 8.0
- **Autonomy/Embodied Control (Auto):** 6.5
- **Tractability (Tract):** 7.0
- **Verifiability (Verif):** 7.0
- **Safety/Alignment/Interpretability (Safety):** 6.0
- **Priority Score:** `0.20(6.5) + 0.15(7.0) + 0.15(7.0) + 0.15(8.0) + 0.15(6.5) + 0.10(7.0) + 0.10(7.0) = 6.95`

---

---

### NEURO-032 — Connectome-to-Function Indeterminacy: Neuromodulation and Dynamics on Fixed Anatomy

- **Discipline:** Neuroscience
- **Subfield:** Connectomics & Circuit Dynamics
- **Problem Category:** Structure-Function Mapping & Multifunctional Circuits
- **Status:** Open (Fundamental Principle)
- **Research Maturity:** Classic Invertebrate Proof (Bargmann & Marder 2013) + Whole-Brain *Drosophila* Connectome (2024)
- **AI Relevance:** High (Dynamic Weight/State Modulation on Fixed Hardware Topology)
- **Evidence Quality:** Very High (Nature Methods 2013, Nature 2024)
- **Timeline Outlook:** 3–7 years
**Priority Score:** 3.81 / 5.00 *(Cap: 3.5, Comp: 3.8, Energy: 4, Sci: 4.5, Auto: 3.5, Tract: 3.8, Verif: 3.8)*

#### 1. Core Problem Statement
With the completion of the whole-brain adult *Drosophila* connectome (~140,000 neurons, >50M synapses; FlyWire, 2024), neuroscience faces **connectome-to-function indeterminacy**: a static wiring diagram alone cannot uniquely predict circuit dynamics or behavior because neuromodulators, extrasynaptic signaling, and intrinsic membrane properties dynamically reconfigure the same physical anatomy into multiple distinct functional circuits. Determining what minimal physiological/modulatory annotations are needed alongside a connectome to predict whole-brain computation remains open.

#### 2. Current State of Knowledge & Key Literature
- **Bargmann & Marder (2013)**, *"From the connectome to brain function"*, *Nature Methods* 10, 483–490 (DOI: `10.1038/nmeth.2451`) — Demonstrated in *C. elegans* and crustacean STG that identical wiring diagrams produce radically different outputs under neuromodulation.
- **Dorkenwald et al. & Schlegel et al. (2024)**, *"Neuronal wiring diagram of an adult brain"* & *"Whole-brain annotation and multi-connectome cell typing of Drosophila"*, *Nature* 634 — Delivered the complete adult *Drosophila* brain connectome (FlyWire).

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Connectomes capture chemical synapses and morphology, but miss synaptic sign/strength, gap junctions, neuropeptide/extrasynaptic receptors, and dynamic short-term plasticity.
- Simulating the FlyWire connectome with simple leaky-integrate-and-fire models predicts coarse sensorimotor reflexes, but fails on state-dependent, context-modulated behaviors.

#### 4. Potential Computational & AI Principles
- **Multifunctional Fixed-Topology Computing:** Running multiple distinct algorithms/policies on one fixed physical graph by broadcasting low-dimensional neuromodulatory gain/bias vectors—highly relevant for fixed-wire analog/neuromorphic ASICs.
- **Connectome-Constrained Model Fitting:** Using structural connectivity as a strong sparse prior while learning minimal biophysical/modulatory parameters from neural recordings.

#### 5. Silicon Transferability & Caveats
In software AI, changing weights in RAM is trivial, so multiplexing behaviors on fixed physical wiring is less urgent than on analog/photonic/neuromorphic chips where physical weights are etched or costly to rewrite.

#### 6. Proposed Research Directions & Experiments
- Combine the FlyWire connectome with whole-brain pan-neuronal calcium imaging and spatial neuropeptide receptor maps to fit state-dependent whole-brain models.
- Test connectome-constrained RNNs with low-dimensional modulatory control on multi-task behavioral suites.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Predicting state-dependent behavioral switches in *Drosophila* from connectome + neuromodulator state without per-trial fitting.
- Computational: High multi-task capacity on fixed-weight sparse graphs modulated solely by low-dimensional context vectors.

#### 8. Cross-Disciplinary Dependencies
- Electron-microscopy connectomics, spatial transcriptomics, and neuromorphic hardware.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 7.0
- **Compute/Data Efficiency (Comp):** 7.5
- **Energy/Hardware Efficiency (Energy):** 8.0
- **Scientific Discovery (Sci):** 9.0
- **Autonomy/Embodied Control (Auto):** 7.0
- **Tractability (Tract):** 7.5
- **Verifiability (Verif):** 7.5
- **Safety/Alignment/Interpretability (Safety):** 7.0
- **Priority Score:** `0.20(7.0) + 0.15(7.5) + 0.15(8.0) + 0.15(9.0) + 0.15(7.0) + 0.10(7.5) + 0.10(7.5) = 7.55`

---

---

### NEURO-033 — Biophysical Detail vs. Abstract Functional Models: Finding the Minimal Computational Abstraction

- **Discipline:** Neuroscience
- **Subfield:** Multi-Scale Computational Neuroscience
- **Problem Category:** Abstraction Level & Surrogate Modeling
- **Status:** Open
- **Research Maturity:** Long-Standing Methodological Divide / Active ML Surrogate Bridging
- **AI Relevance:** Medium-High (Identifying Which Biological Details Actually Matter for Intelligence)
- **Evidence Quality:** High (Dayan & Abbott; Blue Brain / Allen Institute modeling)
- **Timeline Outlook:** 3–6 years
**Priority Score:** 3.65 / 5.00 *(Cap: 3.2, Comp: 3.8, Energy: 3.8, Sci: 4.2, Auto: 3.2, Tract: 3.8, Verif: 3.8)*

#### 1. Core Problem Statement
Computational neuroscience is split between ultra-detailed biophysical simulations (multi-compartment Hodgkin-Huxley morphologies with dozens of ion channels) and abstract point-neuron/rate models. We still lack a principled theory specifying *which* biophysical details (e.g., dendritic nonlinearities, short-term plasticity, neuromodulatory timescales) are computationally essential for intelligence versus which are evolutionary/metabolic implementation artifacts of wetware.

#### 2. Current State of Knowledge & Key Literature
- **Dayan & Abbott (2001)**, *Theoretical Neuroscience*, MIT Press — Established abstract/analytical modeling principles.
- **Markram et al. (2015)**, *"Reconstruction and simulation of neocortical microcircuitry"*, *Cell* 163(2), 456–492 — Demonstrated bottom-up biophysical reconstruction of a rat somatosensory microcircuit.
- **Beniaguev, Segev, & London (2021)**, *"Single cortical neurons as deep artificial neural networks"*, *Neuron* 109(17), 2727–2739 — Showed a single biophysically detailed L5 pyramidal neuron requires a 5–8 layer deep temporal CNN to approximate its I/O function.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Simulating detailed biophysical networks at cognitive scale is prohibitively slow, making it hard to test whether biophysical richness confers algorithmic advantages on complex tasks.
- Conversely, abstract rate models often miss phenomena (e.g., dendritic plateau-driven one-shot BTSP) that turn out to have major algorithmic consequences.

#### 4. Potential Computational & AI Principles
- **Multi-Scale Model Reduction:** Systematically distilling biophysical mechanisms into minimal differentiable surrogate primitives (e.g., compact dendritic nonlinearities or fast-weight traces) that capture computational benefits without Hodgkin-Huxley overhead.
- **Neuron-as-Subnetwork Abstraction:** Recognizing that a single biological neuron may correspond to a multi-layer ANN block rather than a single ReLU unit.

#### 5. Silicon Transferability & Caveats
Detailed Hodgkin-Huxley ion-channel kinetics are **not** computationally superior on digital silicon and are vastly more expensive per neuron; only the *abstracted functional primitives* (e.g., multiplicative gating, plateau coincidence) should be transferred.

#### 6. Proposed Research Directions & Experiments
- Perform systematic ablation studies on ML surrogates of biophysical cortical columns to identify which cellular mechanisms improve task learning or robustness.
- Establish standardized benchmarks comparing biophysical-abstracted units against standard transformer/RNN blocks at matched FLOP budgets.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental/Theoretical: Formal equivalence bounds showing which biophysical details alter circuit-level learning capacity.
- Computational: Iso-FLOPs comparison demonstrating whether any distilled biophysical primitive outperforms standard artificial units.

#### 8. Cross-Disciplinary Dependencies
- Multi-scale biophysics, model distillation, and hardware-software co-design.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 6.5
- **Compute/Data Efficiency (Comp):** 7.5
- **Energy/Hardware Efficiency (Energy):** 7.5
- **Scientific Discovery (Sci):** 8.5
- **Autonomy/Embodied Control (Auto):** 6.5
- **Tractability (Tract):** 7.5
- **Verifiability (Verif):** 7.5
- **Safety/Alignment/Interpretability (Safety):** 6.5
- **Priority Score:** `0.20(6.5) + 0.15(7.5) + 0.15(7.5) + 0.15(8.5) + 0.15(6.5) + 0.10(7.5) + 0.10(7.5) = 7.15`

---

---

### NEURO-034 — Neural Foundation Models and Cross-Species, Single-Spike Population Decoding

- **Discipline:** Neuroscience
- **Subfield:** NeuroAI & Neural Data Science
- **Problem Category:** Scientific Foundation Models & Cross-Subject Generalization
- **Status:** Open (Rapidly Advancing)
- **Research Maturity:** Early Breakouts (POYO-1, NDT2/3) / Scaling & Causal Validation Ongoing
- **AI Relevance:** Very High (Bidirectional Brain-AI Interfaces & Closed-Loop Scientific Discovery)
- **Evidence Quality:** High (NeurIPS 2023 + arXiv/open-review 2023–2024 preprints)
- **Timeline Outlook:** 2–4 years
**Priority Score:** 3.98 / 5.00 *(Cap: 3.8, Comp: 4, Energy: 3.2, Sci: 4.8, Auto: 4, Tract: 4.2, Verif: 4)*

#### 1. Core Problem Statement
Unlike text or images, neural recordings vary wildly across sessions, subjects, species, recording modalities (Neuropixels, calcium imaging, iEEG), and unaligned neuron identities. Building unified **neural foundation models** that tokenize single spikes or population states across thousands of heterogeneous sessions to discover universal principles of neural dynamics—and enable zero-shot BCI decoding and closed-loop causal perturbation—remains an open challenge.

#### 2. Current State of Knowledge & Key Literature
- **Azabou, Arora, Ganesh, ... Dyer, Richards, Perich, & Lajoie (2023)**, *"A Unified, Scalable Framework for Neural Population Decoding"* (POYO-1), *NeurIPS 2023* — Introduced spike-level tokenization and Perceiver-IO latent cross-attention across unaligned multi-session primate recordings.
- **Azabou et al. (2024)**, *POYO+* / **Ye et al. (2024)**, *NDT2/NDT3* (arXiv preprints) — Extended neural foundation models to multi-task, multi-region, and cross-species neural decoding.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Current models mostly perform observational decoding or masked spike prediction, and often struggle to generalize causally under novel optogenetic/electrical perturbations.
- Pretraining data volume for single-unit spikes is orders of magnitude smaller than internet text/video, risking overfitting to session-specific artifacts.

#### 4. Potential Computational & AI Principles
- **Permutation-Invariant Spike Tokenization:** Learning continuous-time, asynchronous event-stream representations over unordered, dynamically changing sensor sets.
- **Universal Latent Neural Translators:** Aligning heterogeneous dynamical systems into a shared latent space.

#### 5. Silicon Transferability & Caveats
This problem directly *uses* AI (transformers/Perceiver-IO) to accelerate neuroscience and BCIs; its broader AI contribution is advancing irregular, asynchronous, multi-modal event-stream foundation models.

#### 6. Proposed Research Directions & Experiments
- Pretrain unified foundation models spanning *Drosophila*, mouse, NHP, and human iEEG/Neuropixels datasets with causal perturbation benchmarks.
- Test whether latent representations of neural foundation models recover known mechanistic circuit motifs and predict unseen lesion effects.

#### 7. Evaluation Benchmarks & Verification Criteria
- Computational: Zero-shot cross-subject and cross-species decoding accuracy on held-out tasks and perturbation prediction.
- Experimental: Closed-loop BCI and adaptive optogenetic experiments guided in real time by foundation-model predictions.

#### 8. Cross-Disciplinary Dependencies
- Large-scale neural data consortia (IBL, Allen Institute), transformer architectures, and causal inference.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 7.5
- **Compute/Data Efficiency (Comp):** 8.0
- **Energy/Hardware Efficiency (Energy):** 6.5
- **Scientific Discovery (Sci):** 9.5
- **Autonomy/Embodied Control (Auto):** 8.0
- **Tractability (Tract):** 8.5
- **Verifiability (Verif):** 8.0
- **Safety/Alignment/Interpretability (Safety):** 7.0
- **Priority Score:** `0.20(7.5) + 0.15(8.0) + 0.15(6.5) + 0.15(9.5) + 0.15(8.0) + 0.10(8.5) + 0.10(8.0) = 7.90`

---

---

### NEURO-035 — Global Neuronal Workspace, Conscious Access, and Executive Broadcast

- **Discipline:** Neuroscience
- **Subfield:** Cognitive Neuroscience & Consciousness Science
- **Problem Category:** Global Information Routing & Metacognitive Access
- **Status:** Open (Key Predictions Challenged by Adversarial Collaboration)
- **Research Maturity:** Formalized Competing Theories (GNWT vs. IIT) / Active Empirical Testing
- **AI Relevance:** High (Global Workspace Bottlenecks, Metacognition & AI Safety/Sentience Assessment)
- **Evidence Quality:** Very High (Nature 2025 adversarial collaboration)
- **Timeline Outlook:** 5–10 years
**Priority Score:** 3.65 / 5.00 *(Cap: 3.5, Comp: 3.5, Energy: 3.2, Sci: 4.5, Auto: 3.8, Tract: 3.5, Verif: 3.5)*

#### 1. Core Problem Statement
How distributed unconscious parallel processors in the brain give rise to unified **conscious access**—allowing information to be flexibly reported, held in working memory, and used for deliberate reasoning—remains unresolved. **Global Neuronal Workspace Theory (GNWT)** posits a prefrontal-parietal nonlinear "ignition" and broadcast bottleneck, whereas **Integrated Information Theory (IIT)** posits posterior cortical integrated structure ($\Phi$). Recent adversarial testing (Cogitate Consortium, *Nature* 2025) challenged key predictions of *both* theories, leaving the true computational architecture of conscious access open.

#### 2. Current State of Knowledge & Key Literature
- **Cogitate Consortium (Melloni, Mudrik, Pitts, et al., 2025)**, *"Adversarial testing of global neuronal workspace and integrated information theories of consciousness"*, *Nature* 642(8066), 133–142 — Preregistered multi-lab fMRI/MEG/iEEG study ($n=256$); challenged IIT's sustained posterior synchronization and GNWT's prefrontal offset ignition and full content representation.
- **Dehaene, Changeux, Naccache, Sackur, & Sergent (2006)** / **Mashour et al. (2020)**, *Neuron* — Formulated Global Neuronal Workspace ignition and broadcast.

#### 3. Why It Remains Open (Bottlenecks & Failure Modes)
- Confounding conscious experience with task reportability, attention, and motor preparation remains difficult even in no-report paradigms.
- Neither GNWT nor IIT currently provides a scalable, task-competitive algorithmic blueprint explaining *why* a low-bandwidth global workspace improves generalization in high-dimensional AI.

#### 4. Potential Computational & AI Principles
- **Global Workspace Bottleneck (GWB):** Routing outputs of specialized modules through a shared, low-bandwidth, competitively selected workspace (e.g., Goyal et al., 2021) to force compositional, out-of-distribution generalization and cross-module synchronization.
- **Metacognitive Self-Monitoring:** Architectures that maintain explicit, reportable global state summaries of internal uncertainty and goals.

#### 5. Silicon Transferability & Caveats
Global-workspace-inspired bottlenecks can improve compositional generalization in modular neural nets, but conscious-access theories are **not** proven to confer general capability advantages over standard large-scale attention, and conflating architectural "global workspace" modules with phenomenal sentience in AI is unwarranted without validated empirical markers.

#### 6. Proposed Research Directions & Experiments
- Follow-up adversarial collaborations testing revised GNWT/IIT predictions and higher-order / recurrent-processing theories with laminar iEEG and single-unit recordings.
- Evaluate whether explicit Global Workspace bottlenecks improve systematic compositional generalization and metacognitive calibration in multimodal AI agents.

#### 7. Evaluation Benchmarks & Verification Criteria
- Experimental: Replicated, preregistered neural signatures dissociating conscious access from report, attention, and working memory.
- Computational: Measurable gains in OOD compositional generalization and calibrated self-monitoring from workspace bottlenecks.

#### 8. Cross-Disciplinary Dependencies
- Cognitive neuroscience, adversarial open science, modular AI architectures, and AI safety/moral-status assessment.

#### 9. AI Impact Dimensions
- **Capability Gain (Cap):** 7.0
- **Compute/Data Efficiency (Comp):** 7.0
- **Energy/Hardware Efficiency (Energy):** 6.5
- **Scientific Discovery (Sci):** 9.0
- **Autonomy/Embodied Control (Auto):** 7.5
- **Tractability (Tract):** 7.0
- **Verifiability (Verif):** 7.0
- **Safety/Alignment/Interpretability (Safety):** 9.0
- **Priority Score:** `0.20(7.0) + 0.15(7.0) + 0.15(6.5) + 0.15(9.0) + 0.15(7.5) + 0.10(7.0) + 0.10(7.0) = 7.50`

---

## 13. Cross-Disciplinary Open Problems (`RM-001` – `RM-025`)

### RM-001 — Automated Informal-to-Formal Mathematical Conjecture & Proof Synthesis at Research Scale

- **Discipline:** Mathematics × Computer Science
- **Subfield:** Automated Theorem Proving & Neuro-Symbolic Reasoning
- **Problem Category:** Algorithmic / Formal Verification
- **Status:** Open (Active Frontier)
- **Research Maturity:** Competition-Grade Breakthroughs; Research-Math Nascent
- **AI Relevance:** Critical (Eliminates reasoning hallucinations via machine-checkable proofs)
- **Evidence Quality:** High (Peer-reviewed *Nature* 2024, 2025; NeurIPS 2023)
- **Timeline Outlook:** 2026–2030
**Priority Score:** 4.05 / 5.00 *(Cap: 4.5, Comp: 3.5, Energy: 2.5, Sci: 4.5, Auto: 4.5, Tract: 4, Verif: 5)*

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

#### 8. 8 AI Impact Dimensions
- **Capability (`Cap`): 9** — Unlocks reliable multi-step symbolic and mathematical reasoning.
- **Compute Efficiency (`Comp`): 7** — Hierarchical lemmas cut search trees, though test-time RL remains costly.
- **Energy Efficiency (`Energy`): 5** — High search compute per proof, offset by reuse of verified libraries.
- **Scientific Acceleration (`Sci`): 9** — Directly accelerates pure mathematics and formalizable sciences.
- **Autonomy (`Auto`): 9** — Provides an exact, self-contained correctness oracle (Lean).
- **Tractability (`Tract`): 8** — Clear benchmark progression from IMO to research math.
- **Verifiability (`Verif`): 10** — 100% machine-checkable proof certificates.
- **Safety / Alignment Impact:** High positive impact via formal verification of AI-generated code and safety invariants.

#### 9. Cross-Links
`RM-002`, `RM-003`, `RM-004`, `RM-023`

---

---

### RM-002 — LLM-Driven Evolutionary Program Search for Open Combinatorial & Extremal Bounds

- **Discipline:** Mathematics × Computer Science
- **Subfield:** Evolutionary Computation & Extremal Combinatorics
- **Problem Category:** Algorithmic / Discovery
- **Status:** Open (Active Frontier)
- **Research Maturity:** Peer-Reviewed Proof of Concept (*Nature* 2024)
- **AI Relevance:** High (Transforms LLMs from answer generators into interpretable algorithm evolvers)
- **Evidence Quality:** High (Peer-reviewed *Nature*, January 2024)
- **Timeline Outlook:** 2025–2029
**Priority Score:** 3.98 / 5.00 *(Cap: 4, Comp: 4, Energy: 3, Sci: 4.5, Auto: 4, Tract: 4, Verif: 4.5)*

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

#### 8. 8 AI Impact Dimensions
- **Capability (`Cap`): 8** — Generates novel, non-trivial algorithmic constructions.
- **Compute Efficiency (`Comp`): 8** — Directly optimizes packing, scheduling, and algorithmic constants.
- **Energy Efficiency (`Energy`): 6** — Search loop uses moderate inference, but outputs yield runtime savings.
- **Scientific Acceleration (`Sci`): 9** — Proven to break open mathematical records.
- **Autonomy (`Auto`): 8** — Closed-loop mutation and evaluation without human intervention.
- **Tractability (`Tract`): 8** — Already validated in *Nature* 2024; clear engineering path.
- **Verifiability (`Verif`): 9** — Outputs are deterministic, executable, inspectable programs.
- **Safety / Alignment Impact:** High transparency because discovered artifacts are readable code.

#### 9. Cross-Links
`RM-001`, `RM-003`, `RM-023`

---

---

### RM-003 — Reinforcement-Learning Discovery of Subquadratic & Hardware-Optimal Tensor Decomposition Algorithms

- **Discipline:** Mathematics × Computer Science
- **Subfield:** Algebraic Complexity Theory & Compiler/Kernel Optimization
- **Problem Category:** Algorithmic / Hardware-Software Co-Design
- **Status:** Open (Active Frontier)
- **Research Maturity:** Peer-Reviewed Breakthrough (*Nature* 2022)
- **AI Relevance:** Critical (Matrix multiplication underpins virtually all deep learning compute)
- **Evidence Quality:** High (Peer-reviewed *Nature*, 2022)
- **Timeline Outlook:** 2025–2030
**Priority Score:** 4.15 / 5.00 *(Cap: 4, Comp: 5, Energy: 4.5, Sci: 4, Auto: 3.5, Tract: 3.5, Verif: 4.5)*

#### 1. Core Problem Statement
How to scale reinforcement-learning and algebraic search methods beyond small fixed-size tensors ($4 \times 4$ or $5 \times 5$ matrices) to discover asymptotically faster subquadratic bilinear algorithms and hardware-specific low-latency kernels for large-scale AI workloads (attention, convolutions, and structured linear layers).

#### 2. Why It Is Cross-Disciplinary
Algebraic complexity theory and multilinear algebra define tensor rank decompositions over finite and real fields, while computer science provides deep RL over massive action spaces ($>10^{12}$) and hardware-aware latency profiling on GPUs/TPUs.

#### 3. Current State of Knowledge & Verified Literature
- **AlphaTensor** (Fawzi et al., *Nature*, 2022, *"Discovering faster matrix multiplication algorithms with reinforcement learning"*, Google DeepMind) framed matrix multiplication tensor decomposition as a single-player game (*TensorGame*). It discovered algorithms for $4 \times 4$ matrices over finite fields requiring fewer multiplications than Strassen's two-level algorithm for the first time in 50 years, and generated custom GPU/TPU-tailored algorithms minimizing hardware latency.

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

#### 8. 8 AI Impact Dimensions
- **Capability (`Cap`): 8** — Unlocks larger models and longer contexts within fixed compute budgets.
- **Compute Efficiency (`Comp`): 10** — Directly targets the core arithmetic bottleneck of AI.
- **Energy Efficiency (`Energy`): 9** — Fewer operations and lower latency translate directly to lower datacenter power.
- **Scientific Acceleration (`Sci`): 8** — Accelerates all linear-algebra-bound scientific simulations.
- **Autonomy (`Auto`): 7** — Automated search with exact algebraic verification.
- **Tractability (`Tract`): 7** — Hard scaling beyond $5 \times 5$, but hardware-specific kernel search is tractable.
- **Verifiability (`Verif`): 9** — Algebraic identities are 100% verifiable; numerical stability is empirically testable.
- **Safety / Alignment Impact:** Neutral/positive (pure efficiency multiplier).

#### 9. Cross-Links
`RM-001`, `RM-002`, `RM-005`

---

---

### RM-004 — Automated Numerical-to-Symbolic Conjecture Generation for Fundamental Mathematical Constants

- **Discipline:** Mathematics × Computer Science
- **Subfield:** Experimental Mathematics & Symbolic Discovery
- **Problem Category:** Algorithmic / Discovery
- **Status:** Open (Active Frontier)
- **Research Maturity:** Peer-Reviewed Proof of Concept (*Nature* 2021)
- **AI Relevance:** Medium-High (Tests automated hypothesis generation without prior human intuition)
- **Evidence Quality:** High (Peer-reviewed *Nature*, 2021)
- **Timeline Outlook:** 2026–2032
**Priority Score:** 3.50 / 5.00 *(Cap: 3.5, Comp: 3, Energy: 2.5, Sci: 4.5, Auto: 4, Tract: 3.5, Verif: 3.5)*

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

#### 8. 8 AI Impact Dimensions
- **Capability (`Cap`): 7** — Advances automated hypothesis formation.
- **Compute Efficiency (`Comp`): 6** — Moderate search compute; fast numerical evaluation.
- **Energy Efficiency (`Energy`): 5** — Minor direct energy impact.
- **Scientific Acceleration (`Sci`): 9** — High value for number theory and mathematical physics.
- **Autonomy (`Auto`): 8** — Autonomous conjecture discovery; needs proof coupling for full closure.
- **Tractability (`Tract`): 7** — Demonstrated in *Nature* 2021.
- **Verifiability (`Verif`): 7** — High-precision numerical verification is easy; formal proof remains harder.
- **Safety / Alignment Impact:** Low risk, pure mathematical discovery.

#### 9. Cross-Links
`RM-001`, `RM-002`, `RM-025`

---

---

### RM-005 — Continuous-Variable Thermodynamic Computing for Native Probabilistic AI & Linear Algebra

- **Discipline:** Physics × Computer Science
- **Subfield:** Statistical Mechanics & Probabilistic Hardware Architecture
- **Problem Category:** Hardware / Algorithmic Co-Design
- **Status:** Open (Active Frontier)
- **Research Maturity:** Early Experimental Prototypes (*Nature Communications* 2025)
- **AI Relevance:** Critical (Targets energy wall of diffusion models, Bayesian inference, and matrix inversion)
- **Evidence Quality:** High (Peer-reviewed *Nature Communications* April 2025; arXiv 2023–2025)
- **Timeline Outlook:** 2026–2031
**Priority Score:** 4.15 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 5, Sci: 4, Auto: 3.5, Tract: 4, Verif: 4)*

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

#### 8. 8 AI Impact Dimensions
- **Capability (`Cap`): 8** — Unlocks native probabilistic and uncertainty-aware AI at scale.
- **Compute Efficiency (`Comp`): 9** — Replaces iterative digital Monte Carlo/matrix inversion with physical relaxation.
- **Energy Efficiency (`Energy`): 10** — Directly converts ambient thermal noise into computational work.
- **Scientific Acceleration (`Sci`): 8** — Accelerates Bayesian inverse problems and statistical physics sampling.
- **Autonomy (`Auto`): 7** — Hardware executes sampling autonomously once programmed.
- **Tractability (`Tract`): 8** — PCB prototypes already peer-reviewed; silicon scaling underway.
- **Verifiability (`Verif`): 8** — Output distributions can be statistically verified against exact target measures.
- **Safety / Alignment Impact:** Positive via native, affordable uncertainty quantification (reducing overconfident hallucinations).

#### 9. Cross-Links
`RM-006`, `RM-007`, `RM-008`

---

---

### RM-006 — Scalable End-to-End In-Situ & Fully-Forward Optical Training for Photonic Neural Networks

- **Discipline:** Physics × Computer Science
- **Subfield:** Integrated Photonics & Physical Neural Training
- **Problem Category:** Hardware / Algorithmic Co-Design
- **Status:** Open (Active Frontier)
- **Research Maturity:** Experimental Chip Prototypes (*Science* 2023, *Nature* 2024, *Nature* 2026)
- **AI Relevance:** Critical (Eliminates digital GPU training dependency and sim-to-real mismatch in optical AI)
- **Evidence Quality:** High (Peer-reviewed *Science* 2023; *Nature* 2024, 2026)
- **Timeline Outlook:** 2026–2031
**Priority Score:** 4.15 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 5, Sci: 3.5, Auto: 4, Tract: 4, Verif: 4)*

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

#### 8. 8 AI Impact Dimensions
- **Capability (`Cap`): 8** — Enables ultra-low-latency, high-bandwidth neural processing.
- **Compute Efficiency (`Comp`): 9** — Exploits passive wave interference and WDM parallelism.
- **Energy Efficiency (`Energy`): 10** — Photonic linear algebra avoids capacitive wire-charging losses.
- **Scientific Acceleration (`Sci`): 7** — High impact on optical computing and physical neural systems.
- **Autonomy (`Auto`): 8** — On-chip training removes digital host-in-the-loop calibration.
- **Tractability (`Tract`): 8** — Rapidly advancing from *Science* 2023 to *Nature* 2026 demonstrations.
- **Verifiability (`Verif`): 8** — Measurable accuracy and energy-per-MAC benchmarks.
- **Safety / Alignment Impact:** Neutral/positive (hardware efficiency enabler).

#### 9. Cross-Links
`RM-005`, `RM-007`, `RM-008`, `RM-020`

---

---

### RM-007 — Adiabatic & Reversible Logic Architectures Approaching the Landauer Limit for AI Inference and Training

- **Discipline:** Physics × Computer Science
- **Subfield:** Thermodynamics of Computation & Low-Power Hardware
- **Problem Category:** Hardware / Theoretical Physics
- **Status:** Open (Foundational & Engineering Frontier)
- **Research Maturity:** Early Hardware Startups & Theoretical Bounds
- **AI Relevance:** High (Addresses long-term physical energy ceiling of post-Moore AI scaling)
- **Evidence Quality:** Medium-High (Foundational physics + recent arXiv thermodynamic DNN bounds; startup engineering)
- **Timeline Outlook:** 2028–2035
**Priority Score:** 3.65 / 5.00 *(Cap: 3, Comp: 3.5, Energy: 5, Sci: 3.5, Auto: 3, Tract: 3.5, Verif: 4.5)*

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

#### 8. 8 AI Impact Dimensions
- **Capability (`Cap`): 6** — Primarily an efficiency/scaling enabler rather than a direct algorithmic leap.
- **Compute Efficiency (`Comp`): 7** — High throughput requires careful pipelining to offset adiabatic ramp times.
- **Energy Efficiency (`Energy`): 10** — Directly attacks the fundamental physics of compute heat dissipation.
- **Scientific Acceleration (`Sci`): 7** — Advances non-equilibrium thermodynamics of information.
- **Autonomy (`Auto`): 6** — Hardware substrate enabler.
- **Tractability (`Tract`): 7** — Resonant CMOS prototypes exist; scaling to full AI accelerators is challenging.
- **Verifiability (`Verif`): 9** — Power dissipation and reversibility are directly measurable.
- **Safety / Alignment Impact:** Positive environmental and energy-sustainability impact.

#### 9. Cross-Links
`RM-005`, `RM-006`, `RM-013`, `RM-020`

---

---

### RM-008 — Scalable Coherent Ising Machines & Physical Dynamical Solvers for NP-Hard Combinatorial Optimization

- **Discipline:** Physics × Computer Science
- **Subfield:** Nonlinear Optics, Quantum/Thermal Annealing & Combinatorial Optimization
- **Problem Category:** Hardware / Algorithmic
- **Status:** Open (Active Frontier)
- **Research Maturity:** Experimental Systems & Benchmarking (*Nature Reviews Physics* 2022)
- **AI Relevance:** High (Accelerates discrete optimization, Boltzmann sampling, and neuro-symbolic constraint solving)
- **Evidence Quality:** High (Peer-reviewed *Nature Reviews Physics*, 2022)
- **Timeline Outlook:** 2026–2031
**Priority Score:** 3.90 / 5.00 *(Cap: 3.5, Comp: 4.5, Energy: 4, Sci: 4, Auto: 3.5, Tract: 3.5, Verif: 4.5)*

#### 1. Core Problem Statement
How to scale physical Ising machines—including optical Coherent Ising Machines (CIMs), simulated bifurcation processors, spintronic thermal annealers, and quantum annealers—to solve dense, high-precision NP-hard combinatorial optimization problems with provable or empirically superior Time-to-Solution (TTS) scaling compared to classical heuristic algorithms on GPUs.

#### 2. Why It Is Cross-Disciplinary
Statistical physics and nonlinear optics provide the Ising Hamiltonian $H = -\sum_{i<j} J_{ij}\sigma_i\sigma_j - \sum_i h_i \sigma_i$, Degenerate Optical Parametric Oscillators (DOPOs), and phase-transition dynamics, while computer science supplies NP-hardness reductions, benchmarking against branch-and-bound/tabu search, and hybrid ML-optimization pipelines.

#### 3. Current State of Knowledge & Verified Literature
- **Ising Machines Review** (Mohseni, McMahon & Byrnes, *Nature Reviews Physics*, 2022, *"Ising machines as hardware solvers of combinatorial optimization problems"*) established a standardized taxonomy comparing optical CIMs, classical thermal annealers, and quantum annealers using Success Probability, Time-to-Solution (TTS), and $N$-spin scaling relations.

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

#### 8. 8 AI Impact Dimensions
- **Capability (`Cap`): 7** — Strengthens discrete planning and constraint satisfaction.
- **Compute Efficiency (`Comp`): 9** — Native analog relaxation for NP-hard search.
- **Energy Efficiency (`Energy`): 8** — Optical/spintronic relaxation avoids digital branch-and-bound overhead.
- **Scientific Acceleration (`Sci`): 8** — Impacts logistics, molecular docking, and statistical physics.
- **Autonomy (`Auto`): 7** — Hardware solver operates autonomously once QUBO is compiled.
- **Tractability (`Tract`): 7** — Strong prototypes exist; beating tuned GPU heuristics at scale is the key hurdle.
- **Verifiability (`Verif`): 9** — Candidate solutions are trivially verifiable in polynomial time.
- **Safety / Alignment Impact:** Neutral/positive.

#### 9. Cross-Links
`RM-005`, `RM-006`, `RM-020`

---

---

### RM-009 — Resolution-Invariant Neural Operators & Physics-Informed Solvers for Multi-Scale PDEs

- **Discipline:** Physics × Computer Science
- **Subfield:** Scientific Machine Learning & Operator Learning
- **Problem Category:** Algorithmic / Modeling
- **Status:** Open (Active Frontier)
- **Research Maturity:** Widely Adopted Foundation Methods (ICLR 2021, *Nature Reviews Physics* 2021)
- **AI Relevance:** Critical (Unlocks orders-of-magnitude faster physical simulation for world models and engineering)
- **Evidence Quality:** High (Peer-reviewed ICLR 2021; *Nature Reviews Physics*, 2021)
- **Timeline Outlook:** 2025–2029
**Priority Score:** 4.03 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 4, Sci: 4.5, Auto: 3.5, Tract: 4, Verif: 3.5)*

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

#### 8. 8 AI Impact Dimensions
- **Capability (`Cap`): 8** — Gives AI systems fast, physically consistent simulation capabilities.
- **Compute Efficiency (`Comp`): 9** — Orders-of-magnitude speedup over classical numerical solvers.
- **Energy Efficiency (`Energy`): 8** — Drastically reduces HPC cluster energy for PDE workloads.
- **Scientific Acceleration (`Sci`): 9** — Broadly accelerates fluid dynamics, climate, fusion, and mechanics.
- **Autonomy (`Auto`): 7** — Enables fast inner-loop simulation for autonomous design agents.
- **Tractability (`Tract`): 8** — Strong theoretical and empirical foundations already established.
- **Verifiability (`Verif`): 7** — Checkable against PDE residuals and conservation laws, though OOD bounds remain open.
- **Safety / Alignment Impact:** Positive (interpretable physical constraints).

#### 9. Cross-Links
`RM-010`, `RM-011`, `RM-025`

---

---

### RM-010 — First-Principles Neural Quantum States for Strongly Correlated Fermionic Systems & Excited States

- **Discipline:** Physics × Materials Science
- **Subfield:** Quantum Many-Body Physics & Ab Initio Quantum Chemistry
- **Problem Category:** Modeling / Computational Physics
- **Status:** Open (Active Frontier)
- **Research Maturity:** Peer-Reviewed Breakthroughs (*Science* 2017, *Phys. Rev. Res.* 2020, *Science* 2024)
- **AI Relevance:** High (Solves quantum many-body bottleneck for materials and quantum hardware design)
- **Evidence Quality:** High (Peer-reviewed *Science* 2017, 2024; *Physical Review Research* 2020)
- **Timeline Outlook:** 2026–2031
**Priority Score:** 3.90 / 5.00 *(Cap: 4, Comp: 3.5, Energy: 3, Sci: 5, Auto: 3.5, Tract: 4, Verif: 4.5)*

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

#### 8. 8 AI Impact Dimensions
- **Capability (`Cap`): 8** — Breaks classical basis-set limits in quantum simulation.
- **Compute Efficiency (`Comp`): 7** — Better scaling than exact diagonalization/CCSD(T), though still VMC-heavy.
- **Energy Efficiency (`Energy`): 6** — High HPC cost per system, amortized when distilling into MLIPs.
- **Scientific Acceleration (`Sci`): 10** — Transformative for condensed matter, catalysis, and quantum chemistry.
- **Autonomy (`Auto`): 7** — Variational energy provides an exact, parameter-free objective.
- **Tractability (`Tract`): 8** — Rapidly advancing from 2020 to *Science* 2024.
- **Verifiability (`Verif`): 9** — Upper-bound variational principle guarantees rigorous benchmarking.
- **Safety / Alignment Impact:** Positive (clean energy, batteries, quantum tech).

#### 9. Cross-Links
`RM-011`, `RM-012`, `RM-019`

---

---

### RM-011 — Universal Higher-Order Equivariant Machine Learning Interatomic Potentials Across the Periodic Table

- **Discipline:** Physics × Materials Science
- **Subfield:** Computational Materials Science & Geometric Deep Learning
- **Problem Category:** Modeling / Foundation Models
- **Status:** Open (Active Frontier)
- **Research Maturity:** Rapidly Scaling Foundation Models (NeurIPS 2022–2025)
- **AI Relevance:** Critical (Core simulation engine for autonomous materials discovery)
- **Evidence Quality:** High (Peer-reviewed NeurIPS 2022; *Nature* / *npj* 2023–2025)
- **Timeline Outlook:** 2025–2028
**Priority Score:** 4.22 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 4, Sci: 5, Auto: 4, Tract: 4.5, Verif: 3.5)*

#### 1. Core Problem Statement
How to build universal machine learning interatomic potentials (uMLIPs) that maintain quantum-mechanical accuracy not only on near-equilibrium bulk crystals, but also across out-of-distribution regimes—including surfaces, grain boundaries, point defects, chemical reactions, extreme pressures, and long-range electrostatics—across the entire periodic table.

#### 2. Why It Is Cross-Disciplinary
Condensed matter physics and quantum chemistry define $E(3)$ Euclidean symmetries, many-body cluster expansions, and DFT/beyond-DFT potential energy surfaces, while computer science supplies higher-order equivariant message-passing neural networks and large-scale multi-task pre-training.

#### 3. Current State of Knowledge & Verified Literature
- **MACE** (Batatia et al., NeurIPS 2022, *"MACE: Higher Order Equivariant Message Passing Neural Networks for Fast and Accurate Force Fields"*) introduced 4-body higher-order equivariant messages via atomic cluster expansion, achieving chemical accuracy in just 2 layers with high GPU parallelizability.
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

#### 8. 8 AI Impact Dimensions
- **Capability (`Cap`): 8** — Enables large-scale dynamical simulation of real-world materials.
- **Compute Efficiency (`Comp`): 9** — $10^4\times$+ speedup over ab initio MD.
- **Energy Efficiency (`Energy`): 8** — Slashes HPC compute for materials R&D.
- **Scientific Acceleration (`Sci`): 10** — Backbone of modern computational materials science.
- **Autonomy (`Auto`): 8** — Essential evaluator inside autonomous discovery loops.
- **Tractability (`Tract`): 9** — Mature architectures (MACE) already deployed; clear path to long-range fixes.
- **Verifiability (`Verif`): 7** — Benchmarkable against DFT/experiment, though OOD uncertainty needs calibration.
- **Safety / Alignment Impact:** Positive (accelerates clean energy and sustainable materials).

#### 9. Cross-Links
`RM-010`, `RM-012`, `RM-013`, `RM-018`, `RM-019`, `RM-025`

---

---

### RM-012 — AI-Accelerated High-Throughput Discovery of Solid-State Spin-Defect Qubits & Telecom-Band 2D Hosts

- **Discipline:** Physics × Materials Science
- **Subfield:** Quantum Information Science & Defect Informatics
- **Problem Category:** Materials Discovery / Quantum Hardware
- **Status:** Open (Active Frontier)
- **Research Maturity:** High-Throughput Screening & Early ML Surrogates (2022–2024)
- **AI Relevance:** High (Accelerates scalable solid-state quantum networking and sensing)
- **Evidence Quality:** High (Peer-reviewed *Nature Communications* 2022; *npj Computational Materials* / arXiv 2022–2024)
- **Timeline Outlook:** 2026–2032
**Priority Score:** 3.70 / 5.00 *(Cap: 3.5, Comp: 3.5, Energy: 3.5, Sci: 4.5, Auto: 3.5, Tract: 4, Verif: 3.5)*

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

#### 8. 8 AI Impact Dimensions
- **Capability (`Cap`): 7** — Advances quantum hardware and sensing capabilities.
- **Compute Efficiency (`Comp`): 7** — MLIPs slash vibrational and electron-phonon screening cost.
- **Energy Efficiency (`Energy`): 7** — Potential room-temperature quantum operation reduces cryogenics.
- **Scientific Acceleration (`Sci`): 9** — Transforms quantum defect engineering into a data-driven discipline.
- **Autonomy (`Auto`): 7** — Automated screening and experimental spin tuning.
- **Tractability (`Tract`): 8** — Large defect databases and MLIPs already operational.
- **Verifiability (`Verif`): 7** — Experimental $T_2$ and photoluminescence spectra provide clear validation.
- **Safety / Alignment Impact:** Neutral/positive (quantum sensing and secure communications).

#### 9. Cross-Links
`RM-010`, `RM-011`, `RM-018`

---

---

### RM-013 — Machine Learning-Guided Anharmonic Phonon Engineering & Defect Control in Ultra-High Thermal Conductivity Materials

- **Discipline:** Physics × Materials Science
- **Subfield:** Phonon Transport & AI Hardware Thermal Management
- **Problem Category:** Materials / Hardware Bottleneck
- **Status:** Open (Active Frontier)
- **Research Maturity:** Experimental BAs Synthesis + ML Potential Modeling (2022–2024)
- **AI Relevance:** High (Directly addresses the thermal dissipation wall of dense AI GPUs and 3D chips)
- **Evidence Quality:** High (Peer-reviewed *Physical Review* / *Nature* / *Science* ecosystem 2022–2024)
- **Timeline Outlook:** 2026–2030
**Priority Score:** 3.90 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 4.5, Sci: 4, Auto: 3.5, Tract: 4, Verif: 4)*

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

#### 8. 8 AI Impact Dimensions
- **Capability (`Cap`): 7** — Enables higher sustained TDP and denser 3D chiplet packaging.
- **Compute Efficiency (`Comp`): 8** — Prevents thermal throttling at peak utilization.
- **Energy Efficiency (`Energy`): 9** — Slashes active cooling power in AI datacenters.
- **Scientific Acceleration (`Sci`): 8** — Advances 4-phonon transport physics and defect engineering.
- **Autonomy (`Auto`): 7** — ML potentials automate anharmonic screening.
- **Tractability (`Tract`): 8** — Experimental BAs + s-BAs TIMs already demonstrated.
- **Verifiability (`Verif`): 8** — Time-domain thermoreflectance (TDTR) directly measures $\kappa$ and interface resistance.
- **Safety / Alignment Impact:** Positive (datacenter energy reduction).

#### 9. Cross-Links
`RM-007`, `RM-011`, `RM-020`

---

---

### RM-014 — Scaling Biologically Plausible Local Learning Rules to Match Deep Backpropagation

- **Discipline:** Neuroscience × Mathematics / Computer Science
- **Subfield:** Biologically Plausible Credit Assignment & Energy-Based Learning
- **Problem Category:** Algorithmic / Theoretical Neuroscience
- **Status:** Open (Active Frontier)
- **Research Maturity:** Theoretical Unification & Small-Scale CNN/RNN Parity (NeurIPS 2022–2024)
- **AI Relevance:** Critical (Unlocks local on-chip training without global weight transport or backward memory buffers)
- **Evidence Quality:** High (Peer-reviewed *Nature Reviews Neuroscience* 2020; NeurIPS/ICLR 2022–2024)
- **Timeline Outlook:** 2026–2031
**Priority Score:** 4.03 / 5.00 *(Cap: 4, Comp: 4, Energy: 4.5, Sci: 4, Auto: 4, Tract: 3.5, Verif: 4)*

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

#### 8. 8 AI Impact Dimensions
- **Capability (`Cap`): 8** — Enables continual, local, and test-time-relaxation learning.
- **Compute Efficiency (`Comp`): 8** — Removes backward activation storage (memory wall), though iterative relaxation adds steps on digital hardware.
- **Energy Efficiency (`Energy`): 9** — Unlocks ultra-low-power analog/neuromorphic training.
- **Scientific Acceleration (`Sci`): 8** — Bridges computational neuroscience and deep learning theory.
- **Autonomy (`Auto`): 8** — Supports autonomous lifelong on-device learning.
- **Tractability (`Tract`): 7** — Depth scaling beyond 7 layers remains a hard theoretical challenge.
- **Verifiability (`Verif`): 8** — Directly measurable against backprop on standard benchmarks.
- **Safety / Alignment Impact:** Neutral/positive.

#### 9. Cross-Links
`RM-006`, `RM-015`, `RM-016`, `RM-017`

---

---

### RM-015 — Dendritic Burst-Dependent Plasticity & Multiplexed Credit Assignment in Hierarchical Spiking Circuits

- **Discipline:** Neuroscience × Mathematics / Computer Science
- **Subfield:** Dendritic Computation & Spiking Neural Networks
- **Problem Category:** Algorithmic / Neuro-Inspired Architecture
- **Status:** Open (Active Frontier)
- **Research Maturity:** Peer-Reviewed Mechanistic Proof (*Nature Neuroscience* 2021)
- **AI Relevance:** High (Provides a biophysically grounded multi-compartment spiking alternative to scalar point-neuron SNNs)
- **Evidence Quality:** High (Peer-reviewed *Nature Neuroscience*, 2021)
- **Timeline Outlook:** 2026–2032
**Priority Score:** 3.92 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 4.5, Sci: 4.5, Auto: 3.5, Tract: 3.5, Verif: 4)*

#### 1. Core Problem Statement
How to translate multi-compartmental dendritic computation—where apical dendritic bursts multiplex top-down feedback error signals with bottom-up sensory spikes to coordinate local synaptic plasticity—into scalable, event-driven spiking neural network (SNN) architectures and neuromorphic silicon that solve deep hierarchical tasks without global surrogate-gradient backpropagation.

#### 2. Why It Is Cross-Disciplinary
Cellular and systems neuroscience provide the biophysics of pyramidal neurons, apical dendrites, and short-term synaptic depression/facilitation, while mathematics and computer science supply hierarchical credit-assignment theory and event-driven SNN compilers.

#### 3. Current State of Knowledge & Verified Literature
- **Burst-Dependent Synaptic Plasticity** (Payeur, Guerguiev, Zenke, Richards & Naud, *Nature Neuroscience*, 2021, *"Burst-dependent synaptic plasticity can coordinate learning in hierarchical circuits"*) showed that high-frequency spike bursts mediated by apical dendrites act as a multiplexed feedback channel dictating the sign and magnitude of local synaptic updates, enabling deep spiking networks to learn hierarchical tasks without weight transport.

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

#### 8. 8 AI Impact Dimensions
- **Capability (`Cap`): 7** — Enhances temporal and hierarchical spiking computation.
- **Compute Efficiency (`Comp`): 8** — Sparse event-driven updates avoid dense clock-driven MACs.
- **Energy Efficiency (`Energy`): 9** — Ultra-low-power spike communication.
- **Scientific Acceleration (`Sci`): 9** — Directly tests biophysical theories of cortical learning.
- **Autonomy (`Auto`): 7** — Enables continuous online edge adaptation.
- **Tractability (`Tract`): 7** — Requires both algorithmic scaling and custom multi-compartment silicon.
- **Verifiability (`Verif`): 8** — Benchmarkable on event-based datasets and energy-per-inference metrics.
- **Safety / Alignment Impact:** Neutral/positive.

#### 9. Cross-Links
`RM-014`, `RM-016`, `RM-021`

---

---

### RM-016 — Algorithm–Hardware Co-Design of Volatile Memristive Spiking Neurons & Temporal Coding

- **Discipline:** Neuroscience × Mathematics / Computer Science
- **Subfield:** Neuromorphic Engineering & Memristive In-Memory Computing
- **Problem Category:** Hardware / Algorithmic Co-Design
- **Status:** Open (Active Frontier)
- **Research Maturity:** Device Demonstrations & Small-Array Co-Design (2023–2025)
- **AI Relevance:** High (Addresses extreme edge-AI energy efficiency and sensor-processor integration)
- **Evidence Quality:** High (Peer-reviewed *Nature* / *MEMRISYS* / IEEE literature 2023–2025)
- **Timeline Outlook:** 2026–2031
**Priority Score:** 3.98 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 5, Sci: 3.5, Auto: 4, Tract: 4, Verif: 4)*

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

#### 8. 8 AI Impact Dimensions
- **Capability (`Cap`): 7** — Unlocks real-time, milliwatt-scale embodied perception.
- **Compute Efficiency (`Comp`): 8** — In-memory compute eliminates memory-wall latency.
- **Energy Efficiency (`Energy`): 10** — Orders-of-magnitude lower energy than digital edge GPUs.
- **Scientific Acceleration (`Sci`): 7** — Advances ionic/electronic device physics and temporal coding.
- **Autonomy (`Auto`): 8** — Enables autonomous, untethered edge agents.
- **Tractability (`Tract`): 8** — TSMs and RRAM crossbars already demonstrated in foundries.
- **Verifiability (`Verif`): 8** — Directly measurable accuracy, endurance, and energy/inference.
- **Safety / Alignment Impact:** Neutral/positive.

#### 9. Cross-Links
`RM-014`, `RM-015`, `RM-020`, `RM-021`

---

---

### RM-017 — Active Inference & Expected Free Energy Minimization as a Mathematical Foundation for Deep World Models

- **Discipline:** Neuroscience × Mathematics / Computer Science
- **Subfield:** Theoretical Neurobiology, Variational Inference & Autonomous Agents
- **Problem Category:** Theoretical / Algorithmic
- **Status:** Open (Active Frontier)
- **Research Maturity:** Conceptual Unification & Early Deep-RL Scaling (2022–2024)
- **AI Relevance:** High (Provides principled intrinsic motivation, exploration, and homeostatic planning for world models)
- **Evidence Quality:** Medium-High (Peer-reviewed *Nature Reviews Neuroscience* 2010; arXiv/workshops 2022–2024)
- **Timeline Outlook:** 2026–2031
**Priority Score:** 3.83 / 5.00 *(Cap: 4, Comp: 3.5, Energy: 3.5, Sci: 4, Auto: 4.5, Tract: 3.5, Verif: 3.5)*

#### 1. Core Problem Statement
How to scale Friston's Free Energy Principle (FEP) and Active Inference—where perception and action are unified as minimizing Expected Free Energy (EFE) over a generative world model—to high-dimensional, continuous-control and open-ended reasoning tasks at parity with or exceeding modern deep reinforcement learning, while resolving the computational intractability of exact EFE planning trees.

#### 2. Why It Is Cross-Disciplinary
Theoretical neuroscience supplies the Free Energy Principle and homeostatic Markov blankets, variational mathematics supplies information-theoretic bounds (epistemic vs. pragmatic value), and deep learning supplies amortized world models (VAEs, JEPAs, GFlowNets).

#### 3. Current State of Knowledge & Verified Literature
- **Free Energy Principle** (Friston, *Nature Reviews Neuroscience*, 2010) framed brain perception and action under variational free-energy minimization.
- **Deep Learning & Active Inference (2022–2024):** Works such as *"The Free Energy Principle for Perception and Action: A Deep Learning Perspective"* (Mazzaglia et al., 2022) parameterized generative models with deep networks for amortized planning, while 2023–2024 analyses highlighted structural parallels with Yann LeCun's **JEPA** (latent-space prediction) and **GFlowNets** (reward-proportional policy sampling).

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

#### 8. 8 AI Impact Dimensions
- **Capability (`Cap`): 8** — Principled unification of world modeling, exploration, and planning.
- **Compute Efficiency (`Comp`): 7** — Amortized inference cuts planning cost, though ensemble epistemic estimates add overhead.
- **Energy Efficiency (`Energy`): 7** — Higher sample efficiency reduces environment interaction/training steps.
- **Scientific Acceleration (`Sci`): 8** — Directly connects to Bayesian experimental design (`RM-024`).
- **Autonomy (`Auto`): 9** — Intrinsic epistemic drive enables self-directed learning.
- **Tractability (`Tract`): 7** — Mathematically rich, but empirical scaling lags behind standard RL.
- **Verifiability (`Verif`): 7** — Benchmarkable on RL/control suites, though theoretical claims can be overly broad.
- **Safety / Alignment Impact:** Positive (homeostatic bounds and explicit uncertainty awareness).

#### 9. Cross-Links
`RM-014`, `RM-022`, `RM-024`

---

---

### RM-018 — Bridging Computational Crystal Stability Prediction and Physical Synthesizability in Closed-Loop Self-Driving Labs

- **Discipline:** Materials Science × AI
- **Subfield:** Autonomous Solid-State Synthesis & Crystal Informatics
- **Problem Category:** Experimental Automation / Discovery
- **Status:** Open (Active Frontier)
- **Research Maturity:** Landmark *Nature* 2023 Demonstrations Under Active Scrutiny
- **AI Relevance:** Critical (Closes the sim-to-real bottleneck for AI-discovered hardware, battery, and quantum materials)
- **Evidence Quality:** High (Peer-reviewed *Nature*, Nov/Dec 2023, plus 2024–2026 community re-evaluations)
- **Timeline Outlook:** 2025–2029
**Priority Score:** 4.12 / 5.00 *(Cap: 4, Comp: 3.5, Energy: 3.5, Sci: 5, Auto: 4.5, Tract: 4, Verif: 4.5)*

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

#### 8. 8 AI Impact Dimensions
- **Capability (`Cap`): 8** — Grounds AI materials predictions in physical reality.
- **Compute Efficiency (`Comp`): 7** — Active learning minimizes wasted physical synthesis runs.
- **Energy Efficiency (`Energy`): 7** — Enables discovery of energy-storage and low-loss hardware materials.
- **Scientific Acceleration (`Sci`): 10** — Compresses decades-long materials discovery cycles.
- **Autonomy (`Auto`): 9** — End-to-end robotic planning, execution, and characterization.
- **Tractability (`Tract`): 8** — A-Lab and cloud labs already operational; refinement of characterization is underway.
- **Verifiability (`Verif`): 9** — Physical crystals can be independently characterized and audited.
- **Safety / Alignment Impact:** Positive (clean energy, batteries; requires chemical safety guardrails).

#### 9. Cross-Links
`RM-011`, `RM-013`, `RM-019`, `RM-022`

---

---

### RM-019 — Multi-Objective Equivariant Diffusion Models for Inverse Design of Energy & Quantum Materials

- **Discipline:** Materials Science × AI
- **Subfield:** Generative Crystal Design & Inverse Materials Engineering
- **Problem Category:** Algorithmic / Discovery
- **Status:** Open (Active Frontier)
- **Research Maturity:** Peer-Reviewed Breakthrough (*Nature* 2025)
- **AI Relevance:** High (Replaces brute-force screening with property-conditioned inverse generation)
- **Evidence Quality:** High (Peer-reviewed *Nature*, March 2025; open-source `microsoft/mattergen`)
- **Timeline Outlook:** 2025–2029
**Priority Score:** 4.15 / 5.00 *(Cap: 4, Comp: 4, Energy: 4, Sci: 5, Auto: 4, Tract: 4, Verif: 4)*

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

#### 8. 8 AI Impact Dimensions
- **Capability (`Cap`): 8** — Enables goal-directed inverse physical design.
- **Compute Efficiency (`Comp`): 8** — Avoids brute-force DFT screening of millions of candidates.
- **Energy Efficiency (`Energy`): 8** — Directly targets battery, solar, and low-power hardware materials.
- **Scientific Acceleration (`Sci`): 10** — Paradigm shift from screening to inverse generation.
- **Autonomy (`Auto`): 8** — Plugs directly into autonomous lab pipelines.
- **Tractability (`Tract`): 8** — Open-source MatterGen already validated in *Nature* 2025.
- **Verifiability (`Verif`): 8** — Generated structures are directly testable via DFT and XRD synthesis.
- **Safety / Alignment Impact:** Positive (clean energy & sustainable materials).

#### 9. Cross-Links
`RM-010`, `RM-011`, `RM-018`, `RM-020`

---

---

### RM-020 — Monolithic 3D Integration of Carbon Nanotube Logic & Memristive Memory for Sub-Nanometer Interlayer AI Hardware

- **Discipline:** Materials Science × AI
- **Subfield:** Monolithic 3D Nanoelectronics & Post-Silicon AI Architecture
- **Problem Category:** Hardware / Materials Engineering
- **Status:** Open (Active Frontier)
- **Research Maturity:** Foundry-Compatible Prototypes (*Nature Materials* 2023, IEDM 2024–2025)
- **AI Relevance:** Critical (Breaks the von Neumann memory wall via dense vertical logic-memory interleaving)
- **Evidence Quality:** High (Peer-reviewed *Nature Materials* 2023; MIT/Stanford/CMU/UPenn IEDM & SkyWater foundry demos 2024–2025)
- **Timeline Outlook:** 2026–2031
**Priority Score:** 4.20 / 5.00 *(Cap: 4, Comp: 5, Energy: 5, Sci: 3.5, Auto: 3.5, Tract: 4, Verif: 4.5)*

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

#### 8. 8 AI Impact Dimensions
- **Capability (`Cap`): 8** — Enables much larger models within fixed area/memory-bandwidth envelopes.
- **Compute Efficiency (`Comp`): 10** — Nanoscale vertical ILVs crush memory-wall latency.
- **Energy Efficiency (`Energy`): 10** — Eliminates expensive off-chip DRAM/HBM data movement.
- **Scientific Acceleration (`Sci`): 7** — Advances low-temperature nanoelectronics and BEOL integration.
- **Autonomy (`Auto`): 7** — Hardware substrate enabling autonomous edge intelligence.
- **Tractability (`Tract`): 8** — Already transitioning into commercial 200mm foundries.
- **Verifiability (`Verif`): 9** — Measured directly via silicon yield, EDP, and TOPS/W.
- **Safety / Alignment Impact:** Neutral/positive.

#### 9. Cross-Links
`RM-006`, `RM-007`, `RM-013`, `RM-016`, `RM-021`

---

---

### RM-021 — Electrically Programmable Temporal Dynamics in Solid-Ion-Gated Neuromorphic & Reservoir Materials

- **Discipline:** Materials Science × AI
- **Subfield:** Ion-Gated Nanodevices & Temporal Reservoir Computing
- **Problem Category:** Materials / Hardware Co-Design
- **Status:** Open (Active Frontier)
- **Research Maturity:** Early Device Prototypes (2025–2026)
- **AI Relevance:** Medium-High (Enables hardware-native multi-timescale temporal processing for edge AI)
- **Evidence Quality:** High (Peer-reviewed *Nature* / IEEE / semiconductor literature 2025–2026)
- **Timeline Outlook:** 2027–2032
**Priority Score:** 3.83 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 4.5, Sci: 3.5, Auto: 3.5, Tract: 4, Verif: 4)*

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

#### 8. 8 AI Impact Dimensions
- **Capability (`Cap`): 7** — Native multi-timescale temporal sequence processing.
- **Compute Efficiency (`Comp`): 8** — Physical dynamics replace recurrent digital matrix multiplies.
- **Energy Efficiency (`Energy`): 9** — Sub-milliwatt continuous temporal inference.
- **Scientific Acceleration (`Sci`): 7** — Advances solid-state ionics for neuromorphics.
- **Autonomy (`Auto`): 7** — Supports real-time adaptive edge control.
- **Tractability (`Tract`): 8** — Device-level prototypes already demonstrated.
- **Verifiability (`Verif`): 8** — Directly measurable time constants and benchmark accuracy.
- **Safety / Alignment Impact:** Neutral/positive.

#### 9. Cross-Links
`RM-015`, `RM-016`, `RM-020`

---

---

### RM-022 — Safe, Closed-Loop LLM Agents for Autonomous Wet-Lab Experimental Planning & Execution

- **Discipline:** AI × Autonomous Scientific Discovery
- **Subfield:** Embodied Scientific Agents & Cloud-Lab Automation
- **Problem Category:** Autonomous Systems / Safety & Verification
- **Status:** Open (Active Frontier)
- **Research Maturity:** Peer-Reviewed Milestone (*Nature* 2023)
- **AI Relevance:** Critical (Connects frontier LLM reasoning directly to physical wet-lab experimentation)
- **Evidence Quality:** High (Peer-reviewed *Nature*, 2023)
- **Timeline Outlook:** 2025–2029
**Priority Score:** 3.98 / 5.00 *(Cap: 4, Comp: 3, Energy: 3, Sci: 5, Auto: 4.5, Tract: 4, Verif: 4.5)*

#### 1. Core Problem Statement
How to enable LLM-based scientific agents to autonomously plan, debug, and execute complex multi-step wet-lab experiments via robotic cloud-lab APIs—integrating literature search, hardware documentation parsing, and real-time error recovery—while providing formal, unbypassable chemical/biological safety guardrails and reproducible protocol verification.

#### 2. Why It Is Cross-Disciplinary
Experimental chemistry and laboratory automation supply reaction protocols, safety data sheets (SDS), and robotic liquid-handling/synthesis APIs, while AI supplies tool-augmented reasoning, code generation, and closed-loop error handling.

#### 3. Current State of Knowledge & Verified Literature
- **Coscientist** (Boiko, MacKnight, Kline & Gomes, *Nature*, 2023, *"Autonomous chemical research with large language models"*) demonstrated a GPT-4-driven agent capable of browsing documentation, searching the web, writing robotic control code, and autonomously planning and executing palladium-catalyzed cross-coupling reactions on cloud-lab hardware (Emerald Cloud Lab).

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

#### 8. 8 AI Impact Dimensions
- **Capability (`Cap`): 8** — Extends AI agency into physical experimental science.
- **Compute Efficiency (`Comp`): 6** — Bottlenecked by physical reaction times rather than FLOPs.
- **Energy Efficiency (`Energy`): 6** — Robotic lab efficiency improves via optimized experimental designs.
- **Scientific Acceleration (`Sci`): 10** — Directly multiplies wet-lab research throughput.
- **Autonomy (`Auto`): 9** — End-to-end literature-to-hardware execution.
- **Tractability (`Tract`): 8** — Proven in *Nature* 2023; active engineering scaling.
- **Verifiability (`Verif`): 9** — Physical yields, NMR/MS, and safety logs provide ground truth.
- **Safety / Alignment Impact:** High stakes — requires strict dual-use screening and physical interlocks.

#### 9. Cross-Links
`RM-018`, `RM-023`, `RM-024`

---

---

### RM-023 — Open-Ended Autonomous Computational Research Loops & Automated Scientific Peer Review

- **Discipline:** AI × Autonomous Scientific Discovery
- **Subfield:** Automated ML Research & Epistemic Verification
- **Problem Category:** Autonomous Systems / Recursive AI
- **Status:** Open (Active Frontier)
- **Research Maturity:** Preprint Demonstrations (arXiv 2024–2025)
- **AI Relevance:** Critical (Direct prototype of recursive AI-improving-AI research loops)
- **Evidence Quality:** Medium-High (Preprints: arXiv:2408.06292, 2024 & v2 2025; not yet peer-reviewed journal)
- **Timeline Outlook:** 2025–2029
**Priority Score:** 4.05 / 5.00 *(Cap: 4.5, Comp: 3.5, Energy: 3, Sci: 4.5, Auto: 5, Tract: 4, Verif: 3.5)*

#### 1. Core Problem Statement
How to design open-ended autonomous computational research agents—which generate hypotheses, write and execute experimental code, analyze plots, draft manuscripts, and critique results—that produce genuinely novel, reproducible, and non-trivial scientific/AI breakthroughs rather than incremental variations, cherry-picked baselines, or reward-hacked metrics.

#### 2. Why It Is Cross-Disciplinary
Metascience, philosophy of science, and peer-review methodology define novelty, statistical rigor, and falsifiability, while AI agent engineering supplies code-execution sandboxes, automated experiment orchestration, and LLM-based critique.

#### 3. Current State of Knowledge & Verified Literature
- **The AI Scientist** (Lu, Lu, Lange, Foerster, Clune & Ha, arXiv:2408.06292, 2024 preprint; followed by v2 in 2025) demonstrated an end-to-end automated pipeline that brainstorms ML research ideas from a seed codebase, runs Python experiments, plots figures, drafts LaTeX papers, and evaluates them via an automated LLM reviewer at low cost per paper.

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

#### 8. 8 AI Impact Dimensions
- **Capability (`Cap`): 9** — Directly accelerates AI algorithmic capability.
- **Compute Efficiency (`Comp`): 7** — High parallel experiment cost, offset by discovered algorithmic efficiency.
- **Energy Efficiency (`Energy`): 6** — Significant cluster usage during search.
- **Scientific Acceleration (`Sci`): 9** — Generalizes to all computational sciences.
- **Autonomy (`Auto`): 10** — Full end-to-end research lifecycle automation.
- **Tractability (`Tract`): 8** — Working open-source prototypes already exist.
- **Verifiability (`Verif`): 7** — Code is reproducible, but scientific novelty/significance auditing remains hard.
- **Safety / Alignment Impact:** Critical — requires strict sandboxing and oversight for recursive self-improvement.

#### 9. Cross-Links
`RM-001`, `RM-002`, `RM-022`, `RM-024`

---

---

### RM-024 — Amortized Sequential Bayesian Optimal Experimental Design for Real-Time Adaptive Science

- **Discipline:** AI × Autonomous Scientific Discovery
- **Subfield:** Bayesian Experimental Design & Amortized Inference
- **Problem Category:** Algorithmic / Statistical Decision Theory
- **Status:** Open (Active Frontier)
- **Research Maturity:** Peer-Reviewed Foundation Method (ICML 2021)
- **AI Relevance:** High (Eliminates the online optimization bottleneck in active learning and autonomous labs)
- **Evidence Quality:** High (Peer-reviewed ICML 2021)
- **Timeline Outlook:** 2025–2029
**Priority Score:** 4.22 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 4, Sci: 4.5, Auto: 4.5, Tract: 4, Verif: 4)*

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

#### 8. 8 AI Impact Dimensions
- **Capability (`Cap`): 8** — Dramatically improves active data acquisition and sample efficiency.
- **Compute Efficiency (`Comp`): 9** — Millisecond forward-pass design replaces heavy online MCMC/optimization.
- **Energy Efficiency (`Energy`): 8** — Fewer physical and computational experiments required.
- **Scientific Acceleration (`Sci`): 9** — Universally applicable across experimental sciences.
- **Autonomy (`Auto`): 9** — Real-time closed-loop decision-making without human intervention.
- **Tractability (`Tract`): 8** — Strong ICML 2021 foundation; clear robustness extensions.
- **Verifiability (`Verif`): 8** — Directly measurable via posterior entropy reduction and experiment count.
- **Safety / Alignment Impact:** Positive (minimizes hazardous or wasteful physical trials).

#### 9. Cross-Links
`RM-017`, `RM-018`, `RM-022`, `RM-023`

---

---

### RM-025 — Symmetry-Preserving Symbolic Regression & Causal Law Discovery from High-Dimensional Physical Data

- **Discipline:** AI × Autonomous Scientific Discovery
- **Subfield:** Scientific Foundation Models, Geometric Deep Learning & Symbolic Discovery
- **Problem Category:** Modeling / Epistemic Interpretability
- **Status:** Open (Active Frontier)
- **Research Maturity:** Peer-Reviewed Milestones (*Science Advances* 2020, ICML 2021, *Nature* 2025)
- **AI Relevance:** Critical (Turns black-box scientific foundation models into human-interpretable, causally valid physical laws)
- **Evidence Quality:** High (Peer-reviewed *Science Advances* 2020; ICML 2021; *Nature* 2025)
- **Timeline Outlook:** 2026–2031
**Priority Score:** 4.22 / 5.00 *(Cap: 4.5, Comp: 4, Energy: 3.5, Sci: 5, Auto: 4, Tract: 4, Verif: 4.5)*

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

#### 8. 8 AI Impact Dimensions
- **Capability (`Cap`): 9** — Combines foundation-model scale with exact out-of-distribution law generalization.
- **Compute Efficiency (`Comp`): 8** — Distilled symbolic laws execute at negligible runtime cost.
- **Energy Efficiency (`Energy`): 7** — Cuts inference energy of massive scientific models.
- **Scientific Acceleration (`Sci`): 10** — Directly produces human-understandable scientific theories.
- **Autonomy (`Auto`): 8** — Automates hypothesis-to-equation synthesis.
- **Tractability (`Tract`): 8** — Built on proven AI Feynman, EGNN, and Aurora foundations.
- **Verifiability (`Verif`): 9** — Symbolic equations are transparent, unit-checkable, and falsifiable.
- **Safety / Alignment Impact:** High positive impact via complete mechanistic interpretability.

#### 9. Cross-Links
`RM-004`, `RM-009`, `RM-011`, `RM-024`

---

## 14. Top 25 AI Capability Problems

Ranked by **AI Capability (`Cap`)** with overall Priority Score as tiebreaker. Dominated by test-time compute allocation, subquadratic state-tracking beyond $\\mathsf{TC}^0$, continual learning without plasticity loss, formal theorem proving, and causal world models.

| Rank | ID | Problem | Discipline | Cap | Priority Score | Timeline |
|---:|---|---|---|---:|---:|---|
| 1 | [CS-031](#cs-031-test-time-compute-scaling-laws-and-compute-optimal-dynamic-allocation) | Test-Time Compute Scaling Laws and Compute-Optimal Dynamic Allocation | Computer Science | 5.0/5 | **4.60** | Near-term |
| 2 | [CS-037](#cs-037-ai-driven-algorithm-and-kernel-discovery-self-improving-code-evolution) | AI-Driven Algorithm and Kernel Discovery (Self-Improving Code Evolution) | Computer Science | 5.0/5 | **4.50** | Near-term |
| 3 | [CS-008](#cs-008-subquadratic-sequence-modeling-expressiveness-vs-state-tracking-mathsftc0-ceiling) | Subquadratic Sequence Modeling Expressiveness vs. State-Tracking ($\mathsf{TC}^0$ Ceiling) | Computer Science | 5.0/5 | **4.50** | Near-term |
| 4 | [CS-021](#cs-021-breaking-the-ai-memory-wall-compute-to-bandwidth-divergence) | Breaking the AI Memory Wall (Compute-to-Bandwidth Divergence) | Computer Science | 5.0/5 | **4.40** | Medium-term |
| 5 | [CS-003](#cs-003-fine-grained-complexity-seth-and-subquadratic-attention-limits) | Fine-Grained Complexity (SETH) and Subquadratic Attention Limits | Computer Science | 5.0/5 | **4.20** | Near-term |
| 6 | [CS-026](#cs-026-neural-symbolic-automated-theorem-proving-at-research-mathematics-scale) | Neural-Symbolic Automated Theorem Proving at Research-Mathematics Scale | Computer Science | 5.0/5 | **4.00** | Near-term |
| 7 | [MATH-041](#math-041-automated-translation-between-informal-mathematics-and-dependent-type-theory-autoformalization) | Automated Translation Between Informal Mathematics and Dependent Type Theory (Autoformalization) | Mathematics | 5.0/5 | **4.00** | Near-term |
| 8 | [CS-038](#cs-038-catastrophic-forgetting-and-loss-of-plasticity-in-deep-continual-learning) | Catastrophic Forgetting and Loss of Plasticity in Deep Continual Learning | Computer Science | 5.0/5 | **3.95** | Medium-term |
| 9 | [CS-045](#cs-045-sample-efficient-out-of-distribution-generalization-and-compositional-extrapolation) | Sample-Efficient Out-of-Distribution Generalization and Compositional Extrapolation | Computer Science | 5.0/5 | **3.85** | Medium-term |
| 10 | [CS-039](#cs-039-grounded-causal-representation-learning-and-identifiability-in-world-models) | Grounded Causal Representation Learning and Identifiability in World Models | Computer Science | 5.0/5 | **3.80** | Medium-term |
| 11 | [CS-036](#cs-036-model-collapse-under-recursive-synthetic-data-training-data-provenance) | Model Collapse Under Recursive Synthetic Data Training & Data Provenance | Computer Science | 5.0/5 | **3.75** | Near-term |
| 12 | [CS-040](#cs-040-long-horizon-hierarchical-planning-subgoal-discovery-and-credit-assignment) | Long-Horizon Hierarchical Planning, Subgoal Discovery, and Credit Assignment | Computer Science | 5.0/5 | **3.70** | Medium-term |
| 13 | [CS-001](#cs-001-p-vs-np-and-the-limits-of-efficient-search-and-verification) | P vs NP and the Limits of Efficient Search and Verification | Computer Science | 5.0/5 | **3.00** | Fundamental unknown |
| 14 | [MAT-007](#mat-007-copper-resistivity-collapse-electromigration-at-sub-10nm-beol-interconnect-pitches) | Copper Resistivity Collapse & Electromigration at Sub-10nm BEOL Interconnect Pitches | Materials Science | 4.5/5 | **4.35** | 2–5 years for full replac... |
| 15 | [MAT-012](#mat-012-high-aspect-ratio-501-mim-capacitor-dielectric-tunneling-leakage-pillar-collapse-in-hbmdram) | High-Aspect-Ratio (>50:1) MIM Capacitor Dielectric Tunneling Leakage & Pillar Collapse in HBM/DRAM | Materials Science | 4.5/5 | **4.30** | 2–5 years before forced t... |
| 16 | [MAT-009](#mat-009-cu-cu-hybrid-bonding-void-formation-cmp-dishing-warpage-at-sub-micron-pitches) | Cu-Cu Hybrid Bonding Void Formation, CMP Dishing & Warpage at Sub-Micron Pitches | Materials Science | 4.5/5 | **4.28** | 2–4 years for sub-1 $\mu$... |
| 17 | [MAT-013](#mat-013-capacitorless-4f2-2t0c-3d-dram-integration-using-vertical-channel-igzo-thin-film-transistors) | Capacitorless $4F^2$ 2T0C 3D DRAM Integration Using Vertical-Channel IGZO Thin-Film Transistors | Materials Science | 4.5/5 | **4.25** | 3–6 years to 3D DRAM / HB... |
| 18 | [RM-025](#rm-025-symmetry-preserving-symbolic-regression-causal-law-discovery-from-high-dimensional-physical-data) | Symmetry-Preserving Symbolic Regression & Causal Law Discovery from High-Dimensional Physical Data | Cross-Disciplinary | 4.5/5 | **4.22** | 2026–2031 |
| 19 | [MAT-001](#mat-001-wafer-scale-defect-free-single-crystal-growth-of-2d-transition-metal-dichalcogenides-tmds) | Wafer-Scale Defect-Free Single-Crystal Growth of 2D Transition Metal Dichalcogenides (TMDs) | Materials Science | 4.5/5 | **4.17** | 3–7 years to foundry-grad... |
| 20 | [MAT-002](#mat-002-contact-resistance-fermi-level-pinning-at-2d-semiconductor-metal-interfaces) | Contact Resistance & Fermi-Level Pinning at 2D Semiconductor / Metal Interfaces | Materials Science | 4.5/5 | **4.17** | 2–5 years for CMOS-therma... |
| 21 | [MAT-020](#mat-020-heterogeneous-cmos-integration-bias-drift-in-thin-film-lithium-niobate-tfln-modulators) | Heterogeneous CMOS Integration & Bias Drift in Thin-Film Lithium Niobate (TFLN) Modulators | Materials Science | 4.5/5 | **4.17** | 2–5 years for volume CPO ... |
| 22 | [MAT-003](#mat-003-high-kappa-gate-dielectric-integration-interface-trap-suppression-d_it-on-2d-channels) | High-$\kappa$ Gate Dielectric Integration & Interface Trap Suppression ($D_{it}$) on 2D Channels | Materials Science | 4.5/5 | **4.10** | 3–6 years to sub-0.5 nm E... |
| 23 | [RM-001](#rm-001-automated-informal-to-formal-mathematical-conjecture-proof-synthesis-at-research-scale) | Automated Informal-to-Formal Mathematical Conjecture & Proof Synthesis at Research Scale | Cross-Disciplinary | 4.5/5 | **4.05** | 2026–2030 |
| 24 | [RM-023](#rm-023-open-ended-autonomous-computational-research-loops-automated-scientific-peer-review) | Open-Ended Autonomous Computational Research Loops & Automated Scientific Peer Review | Cross-Disciplinary | 4.5/5 | **4.05** | 2025–2029 |
| 25 | [MATH-010](#math-010-global-convergence-of-policy-gradient-methods-under-nonlinear-function-approximation-and-partial-observability) | Global Convergence of Policy Gradient Methods Under Nonlinear Function Approximation and Partial Observability | Mathematics | 4.5/5 | **3.92** | 3–6 years |

---

## 15. Top 25 Computational Efficiency Problems

Ranked by **Computational Efficiency (`Comp`)** with overall Priority Score as tiebreaker. Highlights the compute-to-memory-bandwidth wall, KV-cache bottlenecks, subquadratic sequence architectures, AI-driven kernel synthesis, and photonic/3D hardware integration.

| Rank | ID | Problem | Discipline | Comp | Priority Score | Timeline |
|---:|---|---|---|---:|---:|---|
| 1 | [CS-031](#cs-031-test-time-compute-scaling-laws-and-compute-optimal-dynamic-allocation) | Test-Time Compute Scaling Laws and Compute-Optimal Dynamic Allocation | Computer Science | 5.0/5 | **4.60** | Near-term |
| 2 | [CS-008](#cs-008-subquadratic-sequence-modeling-expressiveness-vs-state-tracking-mathsftc0-ceiling) | Subquadratic Sequence Modeling Expressiveness vs. State-Tracking ($\mathsf{TC}^0$ Ceiling) | Computer Science | 5.0/5 | **4.50** | Near-term |
| 3 | [CS-037](#cs-037-ai-driven-algorithm-and-kernel-discovery-self-improving-code-evolution) | AI-Driven Algorithm and Kernel Discovery (Self-Improving Code Evolution) | Computer Science | 5.0/5 | **4.50** | Near-term |
| 4 | [CS-021](#cs-021-breaking-the-ai-memory-wall-compute-to-bandwidth-divergence) | Breaking the AI Memory Wall (Compute-to-Bandwidth Divergence) | Computer Science | 5.0/5 | **4.40** | Medium-term |
| 5 | [CS-033](#cs-033-kv-cache-and-memory-bandwidth-limits-in-long-context-autoregressive-inference) | KV-Cache and Memory-Bandwidth Limits in Long-Context Autoregressive Inference | Computer Science | 5.0/5 | **4.25** | Near-term |
| 6 | [RM-020](#rm-020-monolithic-3d-integration-of-carbon-nanotube-logic-memristive-memory-for-sub-nanometer-interlayer-ai-hardware) | Monolithic 3D Integration of Carbon Nanotube Logic & Memristive Memory for Sub-Nanometer Interlayer AI Hardware | Cross-Disciplinary | 5.0/5 | **4.20** | 2026–2031 |
| 7 | [CS-003](#cs-003-fine-grained-complexity-seth-and-subquadratic-attention-limits) | Fine-Grained Complexity (SETH) and Subquadratic Attention Limits | Computer Science | 5.0/5 | **4.20** | Near-term |
| 8 | [RM-003](#rm-003-reinforcement-learning-discovery-of-subquadratic-hardware-optimal-tensor-decomposition-algorithms) | Reinforcement-Learning Discovery of Subquadratic & Hardware-Optimal Tensor Decomposition Algorithms | Cross-Disciplinary | 5.0/5 | **4.15** | 2025–2030 |
| 9 | [CS-032](#cs-032-adaptive-computation-latent-reasoning-and-learned-halting-criteria) | Adaptive Computation, Latent Reasoning, and Learned Halting Criteria | Computer Science | 5.0/5 | **4.05** | Near-term |
| 10 | [CS-028](#cs-028-multi-level-superoptimization-and-equivalence-checking-for-heterogeneous-ai-accelerators) | Multi-Level Superoptimization and Equivalence Checking for Heterogeneous AI Accelerators | Computer Science | 5.0/5 | **3.90** | Near-term |
| 11 | [CS-034](#cs-034-theoretical-limits-of-sub-4-bit-and-158-bit-quantization-compression) | Theoretical Limits of Sub-4-Bit and 1.58-Bit Quantization & Compression | Computer Science | 5.0/5 | **3.80** | Near-term |
| 12 | [CS-035](#cs-035-second-order-and-matrix-preconditioned-optimization-scaling-soap-muon) | Second-Order and Matrix-Preconditioned Optimization Scaling (SOAP, Muon) | Computer Science | 5.0/5 | **3.80** | Near-term |
| 13 | [CS-016](#cs-016-communication-avoiding-distributed-training-across-geo-distributed-islands) | Communication-Avoiding Distributed Training Across Geo-Distributed Islands | Computer Science | 5.0/5 | **3.75** | Near-term |
| 14 | [CS-023](#cs-023-systolic-array-and-spatial-dataflow-compilation-for-dynamicsparse-workloads) | Systolic Array and Spatial Dataflow Compilation for Dynamic/Sparse Workloads | Computer Science | 5.0/5 | **3.75** | Near-term |
| 15 | [CS-022](#cs-022-programming-models-and-compilers-for-near-memory-and-processing-in-memory-pim) | Programming Models and Compilers for Near-Memory and Processing-in-Memory (PIM) | Computer Science | 5.0/5 | **3.60** | Medium-term |
| 16 | [MATH-035](#math-035-information-geometry-and-natural-gradient-tractability-on-singular-neural-manifolds) | Information Geometry and Natural Gradient Tractability on Singular Neural Manifolds | Mathematics | 5.0/5 | **3.50** | Medium-term |
| 17 | [CS-020](#cs-020-fine-grained-overlap-of-collectives-with-tensor-and-pipeline-parallelism) | Fine-Grained Overlap of Collectives with Tensor and Pipeline Parallelism | Computer Science | 5.0/5 | **3.45** | Near-term |
| 18 | [CS-002](#cs-002-matrix-multiplication-exponent-omega-convergence-toward-2) | Matrix Multiplication Exponent ($\omega$) Convergence Toward 2 | Computer Science | 5.0/5 | **3.30** | Long-term |
| 19 | [CS-024](#cs-024-wafer-scale-and-3d-stacked-thermal-aware-interconnect-topology-routing) | Wafer-Scale and 3D-Stacked Thermal-Aware Interconnect Topology & Routing | Computer Science | 5.0/5 | **3.30** | Medium-term |
| 20 | [MATH-033](#math-033-exact-tensor-rank-and-border-rank-complexity-for-structured-multi-linear-operations) | Exact Tensor Rank and Border Rank Complexity for Structured Multi-Linear Operations | Mathematics | 5.0/5 | **3.25** | Long-term |
| 21 | [MAT-007](#mat-007-copper-resistivity-collapse-electromigration-at-sub-10nm-beol-interconnect-pitches) | Copper Resistivity Collapse & Electromigration at Sub-10nm BEOL Interconnect Pitches | Materials Science | 4.5/5 | **4.35** | 2–5 years for full replac... |
| 22 | [MAT-012](#mat-012-high-aspect-ratio-501-mim-capacitor-dielectric-tunneling-leakage-pillar-collapse-in-hbmdram) | High-Aspect-Ratio (>50:1) MIM Capacitor Dielectric Tunneling Leakage & Pillar Collapse in HBM/DRAM | Materials Science | 4.5/5 | **4.30** | 2–5 years before forced t... |
| 23 | [MAT-009](#mat-009-cu-cu-hybrid-bonding-void-formation-cmp-dishing-warpage-at-sub-micron-pitches) | Cu-Cu Hybrid Bonding Void Formation, CMP Dishing & Warpage at Sub-Micron Pitches | Materials Science | 4.5/5 | **4.28** | 2–4 years for sub-1 $\mu$... |
| 24 | [MAT-013](#mat-013-capacitorless-4f2-2t0c-3d-dram-integration-using-vertical-channel-igzo-thin-film-transistors) | Capacitorless $4F^2$ 2T0C 3D DRAM Integration Using Vertical-Channel IGZO Thin-Film Transistors | Materials Science | 4.5/5 | **4.25** | 3–6 years to 3D DRAM / HB... |
| 25 | [RM-011](#rm-011-universal-higher-order-equivariant-machine-learning-interatomic-potentials-across-the-periodic-table) | Universal Higher-Order Equivariant Machine Learning Interatomic Potentials Across the Periodic Table | Cross-Disciplinary | 4.5/5 | **4.22** | 2025–2028 |

---

## 16. Top 25 Energy Efficiency Problems

Ranked by **Energy Efficiency (`Energy`)** with overall Priority Score as tiebreaker. Centered on breaking the 35:1 communication-vs-compute energy asymmetry, thermodynamic/reversible computing, optical neural networks, sub-10nm interconnect resistivity, and solid-state energy storage.

| Rank | ID | Problem | Discipline | Energy | Priority Score | Timeline |
|---:|---|---|---|---:|---:|---|
| 1 | [CS-021](#cs-021-breaking-the-ai-memory-wall-compute-to-bandwidth-divergence) | Breaking the AI Memory Wall (Compute-to-Bandwidth Divergence) | Computer Science | 5.0/5 | **4.40** | Medium-term |
| 2 | [CS-033](#cs-033-kv-cache-and-memory-bandwidth-limits-in-long-context-autoregressive-inference) | KV-Cache and Memory-Bandwidth Limits in Long-Context Autoregressive Inference | Computer Science | 5.0/5 | **4.25** | Near-term |
| 3 | [RM-020](#rm-020-monolithic-3d-integration-of-carbon-nanotube-logic-memristive-memory-for-sub-nanometer-interlayer-ai-hardware) | Monolithic 3D Integration of Carbon Nanotube Logic & Memristive Memory for Sub-Nanometer Interlayer AI Hardware | Cross-Disciplinary | 5.0/5 | **4.20** | 2026–2031 |
| 4 | [RM-005](#rm-005-continuous-variable-thermodynamic-computing-for-native-probabilistic-ai-linear-algebra) | Continuous-Variable Thermodynamic Computing for Native Probabilistic AI & Linear Algebra | Cross-Disciplinary | 5.0/5 | **4.15** | 2026–2031 |
| 5 | [RM-006](#rm-006-scalable-end-to-end-in-situ-fully-forward-optical-training-for-photonic-neural-networks) | Scalable End-to-End In-Situ & Fully-Forward Optical Training for Photonic Neural Networks | Cross-Disciplinary | 5.0/5 | **4.15** | 2026–2031 |
| 6 | [NEURO-017](#neuro-017-metabolic-constraints-communication-vs-computation-costs-and-20w-brain-efficiency) | Metabolic Constraints, Communication-vs-Computation Costs, and ~20W Brain Efficiency | Neuroscience | 5.0/5 | **4.06** | 3–7 years |
| 7 | [CS-032](#cs-032-adaptive-computation-latent-reasoning-and-learned-halting-criteria) | Adaptive Computation, Latent Reasoning, and Learned Halting Criteria | Computer Science | 5.0/5 | **4.05** | Near-term |
| 8 | [PHY-015](#phy-015-bridging-the-106times-energy-gap-between-practical-cmos-switching-and-the-landauer-bound) | Bridging the $10^6\times$ Energy Gap Between Practical CMOS Switching and the Landauer Bound | Physics | 5.0/5 | **4.05** | 2027–2035 |
| 9 | [RM-016](#rm-016-algorithmhardware-co-design-of-volatile-memristive-spiking-neurons-temporal-coding) | Algorithm–Hardware Co-Design of Volatile Memristive Spiking Neurons & Temporal Coding | Cross-Disciplinary | 5.0/5 | **3.98** | 2026–2031 |
| 10 | [CS-028](#cs-028-multi-level-superoptimization-and-equivalence-checking-for-heterogeneous-ai-accelerators) | Multi-Level Superoptimization and Equivalence Checking for Heterogeneous AI Accelerators | Computer Science | 5.0/5 | **3.90** | Near-term |
| 11 | [CS-034](#cs-034-theoretical-limits-of-sub-4-bit-and-158-bit-quantization-compression) | Theoretical Limits of Sub-4-Bit and 1.58-Bit Quantization & Compression | Computer Science | 5.0/5 | **3.80** | Near-term |
| 12 | [RM-007](#rm-007-adiabatic-reversible-logic-architectures-approaching-the-landauer-limit-for-ai-inference-and-training) | Adiabatic & Reversible Logic Architectures Approaching the Landauer Limit for AI Inference and Training | Cross-Disciplinary | 5.0/5 | **3.65** | 2028–2035 |
| 13 | [MAT-024](#mat-024-high-angle-grain-boundary-critical-current-j_c-collapse-in-rebco-high-t_c-superconducting-tapes) | High-Angle Grain-Boundary Critical Current ($J_c$) Collapse in REBCO High-$T_c$ Superconducting Tapes | Materials Science | 5.0/5 | **3.62** | 3–7 years for low-cost, h... |
| 14 | [MAT-029](#mat-029-high-voltage-structural-degradation-lattice-breathing-in-cobalt-free-sodium-ion-cathodes-for-ai-grid-storage) | High-Voltage Structural Degradation & Lattice Breathing in Cobalt-Free Sodium-Ion Cathodes for AI Grid Storage | Materials Science | 5.0/5 | **3.62** | 2–5 years for widespread ... |
| 15 | [CS-022](#cs-022-programming-models-and-compilers-for-near-memory-and-processing-in-memory-pim) | Programming Models and Compilers for Near-Memory and Processing-in-Memory (PIM) | Computer Science | 5.0/5 | **3.60** | Medium-term |
| 16 | [MAT-025](#mat-025-ambient-pressure-high-t_c-room-temperature-superconductor-stabilization-beyond-cuprates-high-pressure-hydrides) | Ambient-Pressure High-$T_c$ / Room-Temperature Superconductor Stabilization Beyond Cuprates & High-Pressure Hydrides | Materials Science | 5.0/5 | **3.53** | 10+ years |
| 17 | [CS-044](#cs-044-neuromorphic-event-driven-algorithms-and-local-credit-assignment-beyond-bptt) | Neuromorphic Event-Driven Algorithms and Local Credit Assignment Beyond BPTT | Computer Science | 5.0/5 | **3.50** | Long-term |
| 18 | [MAT-030](#mat-030-active-species-crossover-membrane-selectivity-conductivity-trade-off-in-organic-redox-flow-batteries) | Active-Species Crossover & Membrane Selectivity-Conductivity Trade-Off in Organic Redox Flow Batteries | Materials Science | 5.0/5 | **3.42** | 4–8 years for gigawatt-ho... |
| 19 | [PHY-034](#phy-034-multi-scale-gyrokinetic-turbulence-modeling-from-ion-to-electron-scales-in-burning-fusion-plasmas) | Multi-Scale Gyrokinetic Turbulence Modeling from Ion to Electron Scales in Burning Fusion Plasmas | Physics | 4.8/5 | **3.75** | 2027–2033 |
| 20 | [PHY-016](#phy-016-physical-implementation-and-adiabatic-dissipation-limits-of-generalized-reversible-computing) | Physical Implementation and Adiabatic Dissipation Limits of Generalized Reversible Computing | Physics | 4.8/5 | **3.62** | 2029–2036 |
| 21 | [MAT-007](#mat-007-copper-resistivity-collapse-electromigration-at-sub-10nm-beol-interconnect-pitches) | Copper Resistivity Collapse & Electromigration at Sub-10nm BEOL Interconnect Pitches | Materials Science | 4.5/5 | **4.35** | 2–5 years for full replac... |
| 22 | [MAT-012](#mat-012-high-aspect-ratio-501-mim-capacitor-dielectric-tunneling-leakage-pillar-collapse-in-hbmdram) | High-Aspect-Ratio (>50:1) MIM Capacitor Dielectric Tunneling Leakage & Pillar Collapse in HBM/DRAM | Materials Science | 4.5/5 | **4.30** | 2–5 years before forced t... |
| 23 | [MAT-013](#mat-013-capacitorless-4f2-2t0c-3d-dram-integration-using-vertical-channel-igzo-thin-film-transistors) | Capacitorless $4F^2$ 2T0C 3D DRAM Integration Using Vertical-Channel IGZO Thin-Film Transistors | Materials Science | 4.5/5 | **4.25** | 3–6 years to 3D DRAM / HB... |
| 24 | [MAT-020](#mat-020-heterogeneous-cmos-integration-bias-drift-in-thin-film-lithium-niobate-tfln-modulators) | Heterogeneous CMOS Integration & Bias Drift in Thin-Film Lithium Niobate (TFLN) Modulators | Materials Science | 4.5/5 | **4.17** | 2–5 years for volume CPO ... |
| 25 | [RM-003](#rm-003-reinforcement-learning-discovery-of-subquadratic-hardware-optimal-tensor-decomposition-algorithms) | Reinforcement-Learning Discovery of Subquadratic & Hardware-Optimal Tensor Decomposition Algorithms | Cross-Disciplinary | 4.5/5 | **4.15** | 2025–2030 |

---

## 17. Top 25 Autonomy Problems

Ranked by **Autonomy (`Auto`)** with overall Priority Score as tiebreaker. Focuses on long-horizon credit assignment, verifiable formal safety, continual adaptation, distribution-free uncertainty quantification, and closed-loop autonomous laboratories.

| Rank | ID | Problem | Discipline | Auto | Priority Score | Timeline |
|---:|---|---|---|---:|---:|---|
| 1 | [CS-031](#cs-031-test-time-compute-scaling-laws-and-compute-optimal-dynamic-allocation) | Test-Time Compute Scaling Laws and Compute-Optimal Dynamic Allocation | Computer Science | 5.0/5 | **4.60** | Near-term |
| 2 | [CS-008](#cs-008-subquadratic-sequence-modeling-expressiveness-vs-state-tracking-mathsftc0-ceiling) | Subquadratic Sequence Modeling Expressiveness vs. State-Tracking ($\mathsf{TC}^0$ Ceiling) | Computer Science | 5.0/5 | **4.50** | Near-term |
| 3 | [MAT-035](#mat-035-the-characterization-processing-structure-property-bottleneck-in-autonomous-self-driving-laboratories-sdls) | The Characterization & Processing-Structure-Property Bottleneck in Autonomous Self-Driving Laboratories (SDLs) | Materials Science | 5.0/5 | **4.22** | 3–6 years for thin-film &... |
| 4 | [RM-023](#rm-023-open-ended-autonomous-computational-research-loops-automated-scientific-peer-review) | Open-Ended Autonomous Computational Research Loops & Automated Scientific Peer Review | Cross-Disciplinary | 5.0/5 | **4.05** | 2025–2029 |
| 5 | [CS-038](#cs-038-catastrophic-forgetting-and-loss-of-plasticity-in-deep-continual-learning) | Catastrophic Forgetting and Loss of Plasticity in Deep Continual Learning | Computer Science | 5.0/5 | **3.95** | Medium-term |
| 6 | [CS-045](#cs-045-sample-efficient-out-of-distribution-generalization-and-compositional-extrapolation) | Sample-Efficient Out-of-Distribution Generalization and Compositional Extrapolation | Computer Science | 5.0/5 | **3.85** | Medium-term |
| 7 | [CS-039](#cs-039-grounded-causal-representation-learning-and-identifiability-in-world-models) | Grounded Causal Representation Learning and Identifiability in World Models | Computer Science | 5.0/5 | **3.80** | Medium-term |
| 8 | [MATH-045](#math-045-distribution-free-uncertainty-quantification-under-arbitrary-covariate-label-and-feedback-shifts) | Distribution-Free Uncertainty Quantification Under Arbitrary Covariate, Label, and Feedback Shifts | Mathematics | 5.0/5 | **3.80** | Near-term |
| 9 | [CS-040](#cs-040-long-horizon-hierarchical-planning-subgoal-discovery-and-credit-assignment) | Long-Horizon Hierarchical Planning, Subgoal Discovery, and Credit Assignment | Computer Science | 5.0/5 | **3.70** | Medium-term |
| 10 | [CS-014](#cs-014-online-learning-with-delayed-bandit-and-non-stationary-feedback-regret-bounds) | Online Learning with Delayed, Bandit, and Non-Stationary Feedback Regret Bounds | Computer Science | 5.0/5 | **3.60** | Near-term |
| 11 | [CS-043](#cs-043-scalable-oversight-and-alignment-verification-beyond-human-evaluation-capacity) | Scalable Oversight and Alignment Verification Beyond Human Evaluation Capacity | Computer Science | 5.0/5 | **3.55** | Medium-term |
| 12 | [CS-041](#cs-041-multi-agent-coordination-and-ppad-hardness-of-equilibrium-computation) | Multi-Agent Coordination and PPAD Hardness of Equilibrium Computation | Computer Science | 5.0/5 | **3.45** | Medium-term |
| 13 | [CS-027](#cs-027-scalable-formal-verification-of-large-neural-networks-and-learned-controllers) | Scalable Formal Verification of Large Neural Networks and Learned Controllers | Computer Science | 5.0/5 | **3.20** | Medium-term |
| 14 | [PHY-035](#phy-035-real-time-prediction-and-suppression-of-edge-localized-modes-elms-and-tokamak-disruptions) | Real-Time Prediction and Suppression of Edge-Localized Modes (ELMs) and Tokamak Disruptions | Physics | 4.8/5 | **3.95** | 2026–2030 |
| 15 | [MAT-007](#mat-007-copper-resistivity-collapse-electromigration-at-sub-10nm-beol-interconnect-pitches) | Copper Resistivity Collapse & Electromigration at Sub-10nm BEOL Interconnect Pitches | Materials Science | 4.5/5 | **4.35** | 2–5 years for full replac... |
| 16 | [MAT-012](#mat-012-high-aspect-ratio-501-mim-capacitor-dielectric-tunneling-leakage-pillar-collapse-in-hbmdram) | High-Aspect-Ratio (>50:1) MIM Capacitor Dielectric Tunneling Leakage & Pillar Collapse in HBM/DRAM | Materials Science | 4.5/5 | **4.30** | 2–5 years before forced t... |
| 17 | [MAT-009](#mat-009-cu-cu-hybrid-bonding-void-formation-cmp-dishing-warpage-at-sub-micron-pitches) | Cu-Cu Hybrid Bonding Void Formation, CMP Dishing & Warpage at Sub-Micron Pitches | Materials Science | 4.5/5 | **4.28** | 2–4 years for sub-1 $\mu$... |
| 18 | [MAT-034](#mat-034-the-synthesizability-kinetic-stability-gap-in-ai-driven-generative-materials-discovery-gnome-mattergen) | The Synthesizability & Kinetic Stability Gap in AI-Driven Generative Materials Discovery (GNoME / MatterGen) | Materials Science | 4.5/5 | **4.28** | 3–6 years for kinetics-aw... |
| 19 | [RM-024](#rm-024-amortized-sequential-bayesian-optimal-experimental-design-for-real-time-adaptive-science) | Amortized Sequential Bayesian Optimal Experimental Design for Real-Time Adaptive Science | Cross-Disciplinary | 4.5/5 | **4.22** | 2025–2029 |
| 20 | [MAT-008](#mat-008-subtractive-etch-airgap-dielectric-reliability-for-ruthenium-ru-and-molybdenum-mo-interconnects) | Subtractive Etch & Airgap Dielectric Reliability for Ruthenium (Ru) and Molybdenum (Mo) Interconnects | Materials Science | 4.5/5 | **4.15** | 1–3 years for sub-25nm pi... |
| 21 | [MAT-031](#mat-031-parasitic-nucleation-selectivity-breakdown-in-sub-5nm-area-selective-atomic-layer-deposition-as-ald) | Parasitic Nucleation & Selectivity Breakdown in Sub-5nm Area-Selective Atomic Layer Deposition (AS-ALD) | Materials Science | 4.5/5 | **4.15** | 2–5 years for $>10\text{ ... |
| 22 | [RM-018](#rm-018-bridging-computational-crystal-stability-prediction-and-physical-synthesizability-in-closed-loop-self-driving-labs) | Bridging Computational Crystal Stability Prediction and Physical Synthesizability in Closed-Loop Self-Driving Labs | Cross-Disciplinary | 4.5/5 | **4.12** | 2025–2029 |
| 23 | [RM-001](#rm-001-automated-informal-to-formal-mathematical-conjecture-proof-synthesis-at-research-scale) | Automated Informal-to-Formal Mathematical Conjecture & Proof Synthesis at Research Scale | Cross-Disciplinary | 4.5/5 | **4.05** | 2026–2030 |
| 24 | [MAT-033](#mat-033-isotropic-infinite-selectivity-damage-free-atomic-layer-etching-ale-for-cfets-500-layer-3d-nand) | Isotropic, Infinite-Selectivity, Damage-Free Atomic Layer Etching (ALE) for CFETs & 500-Layer 3D NAND | Materials Science | 4.5/5 | **4.05** | 2–5 years for CFET and 50... |
| 25 | [MAT-022](#mat-022-anneal-free-low-temperature-le-270circtextc-beol-deposition-of-ultra-low-loss-stoichiometric-textsi_3textn_4-waveguides) | Anneal-Free, Low-Temperature ($\le 270^\circ\text{C}$) BEOL Deposition of Ultra-Low-Loss Stoichiometric $\text{Si}_3\text{N}_4$ Waveguides | Materials Science | 4.5/5 | **4.00** | 2–4 years for BEOL photon... |

---

## 18. Top 25 Scientific Discovery Problems

Ranked by **Scientific Discovery (`Sci`)** with overall Priority Score as tiebreaker. Led by universal ML interatomic potentials, closed-loop self-driving labs, symbolic/causal law discovery, neural PDE/quantum-state solvers, and research-scale autoformalization.

| Rank | ID | Problem | Discipline | Sci | Priority Score | Timeline |
|---:|---|---|---|---:|---:|---|
| 1 | [CS-037](#cs-037-ai-driven-algorithm-and-kernel-discovery-self-improving-code-evolution) | AI-Driven Algorithm and Kernel Discovery (Self-Improving Code Evolution) | Computer Science | 5.0/5 | **4.50** | Near-term |
| 2 | [MAT-034](#mat-034-the-synthesizability-kinetic-stability-gap-in-ai-driven-generative-materials-discovery-gnome-mattergen) | The Synthesizability & Kinetic Stability Gap in AI-Driven Generative Materials Discovery (GNoME / MatterGen) | Materials Science | 5.0/5 | **4.28** | 3–6 years for kinetics-aw... |
| 3 | [RM-025](#rm-025-symmetry-preserving-symbolic-regression-causal-law-discovery-from-high-dimensional-physical-data) | Symmetry-Preserving Symbolic Regression & Causal Law Discovery from High-Dimensional Physical Data | Cross-Disciplinary | 5.0/5 | **4.22** | 2026–2031 |
| 4 | [MAT-035](#mat-035-the-characterization-processing-structure-property-bottleneck-in-autonomous-self-driving-laboratories-sdls) | The Characterization & Processing-Structure-Property Bottleneck in Autonomous Self-Driving Laboratories (SDLs) | Materials Science | 5.0/5 | **4.22** | 3–6 years for thin-film &... |
| 5 | [RM-011](#rm-011-universal-higher-order-equivariant-machine-learning-interatomic-potentials-across-the-periodic-table) | Universal Higher-Order Equivariant Machine Learning Interatomic Potentials Across the Periodic Table | Cross-Disciplinary | 5.0/5 | **4.22** | 2025–2028 |
| 6 | [RM-019](#rm-019-multi-objective-equivariant-diffusion-models-for-inverse-design-of-energy-quantum-materials) | Multi-Objective Equivariant Diffusion Models for Inverse Design of Energy & Quantum Materials | Cross-Disciplinary | 5.0/5 | **4.15** | 2025–2029 |
| 7 | [RM-018](#rm-018-bridging-computational-crystal-stability-prediction-and-physical-synthesizability-in-closed-loop-self-driving-labs) | Bridging Computational Crystal Stability Prediction and Physical Synthesizability in Closed-Loop Self-Driving Labs | Cross-Disciplinary | 5.0/5 | **4.12** | 2025–2029 |
| 8 | [CS-026](#cs-026-neural-symbolic-automated-theorem-proving-at-research-mathematics-scale) | Neural-Symbolic Automated Theorem Proving at Research-Mathematics Scale | Computer Science | 5.0/5 | **4.00** | Near-term |
| 9 | [MATH-041](#math-041-automated-translation-between-informal-mathematics-and-dependent-type-theory-autoformalization) | Automated Translation Between Informal Mathematics and Dependent Type Theory (Autoformalization) | Mathematics | 5.0/5 | **4.00** | Near-term |
| 10 | [RM-022](#rm-022-safe-closed-loop-llm-agents-for-autonomous-wet-lab-experimental-planning-execution) | Safe, Closed-Loop LLM Agents for Autonomous Wet-Lab Experimental Planning & Execution | Cross-Disciplinary | 5.0/5 | **3.98** | 2025–2029 |
| 11 | [MATH-026](#math-026-mathematical-guarantees-for-data-driven-turbulence-closure-models-under-galilean-invariance-and-realizability) | Mathematical Guarantees for Data-Driven Turbulence Closure Models Under Galilean Invariance and Realizability | Mathematics | 5.0/5 | **3.95** | 4–8 years |
| 12 | [RM-010](#rm-010-first-principles-neural-quantum-states-for-strongly-correlated-fermionic-systems-excited-states) | First-Principles Neural Quantum States for Strongly Correlated Fermionic Systems & Excited States | Cross-Disciplinary | 5.0/5 | **3.90** | 2026–2031 |
| 13 | [CS-039](#cs-039-grounded-causal-representation-learning-and-identifiability-in-world-models) | Grounded Causal Representation Learning and Identifiability in World Models | Computer Science | 5.0/5 | **3.80** | Medium-term |
| 14 | [MATH-034](#math-034-singular-learning-theory-exact-computation-of-the-real-log-canonical-threshold-rlct-in-deep-architectures) | Singular Learning Theory: Exact Computation of the Real Log Canonical Threshold (RLCT) in Deep Architectures | Mathematics | 5.0/5 | **3.65** | Near-term |
| 15 | [MATH-031](#math-031-universal-approximation-vs-sample-complexity-trade-offs-in-group-equivariant-neural-networks) | Universal Approximation vs. Sample Complexity Trade-Offs in Group-Equivariant Neural Networks | Mathematics | 5.0/5 | **3.55** | Near-term |
| 16 | [MAT-025](#mat-025-ambient-pressure-high-t_c-room-temperature-superconductor-stabilization-beyond-cuprates-high-pressure-hydrides) | Ambient-Pressure High-$T_c$ / Room-Temperature Superconductor Stabilization Beyond Cuprates & High-Pressure Hydrides | Materials Science | 5.0/5 | **3.53** | 10+ years |
| 17 | [NEURO-034](#neuro-034-neural-foundation-models-and-cross-species-single-spike-population-decoding) | Neural Foundation Models and Cross-Species, Single-Spike Population Decoding | Neuroscience | 4.8/5 | **3.98** | 2–4 years |
| 18 | [RM-024](#rm-024-amortized-sequential-bayesian-optimal-experimental-design-for-real-time-adaptive-science) | Amortized Sequential Bayesian Optimal Experimental Design for Real-Time Adaptive Science | Cross-Disciplinary | 4.5/5 | **4.22** | 2025–2029 |
| 19 | [PHY-001](#phy-001-real-time-fault-tolerant-decoding-of-high-rate-qldpc-codes-under-circuit-level-noise) | Real-Time Fault-Tolerant Decoding of High-Rate qLDPC Codes Under Circuit-Level Noise | Physics | 4.5/5 | **4.12** | 2027–2032 |
| 20 | [RM-001](#rm-001-automated-informal-to-formal-mathematical-conjecture-proof-synthesis-at-research-scale) | Automated Informal-to-Formal Mathematical Conjecture & Proof Synthesis at Research Scale | Cross-Disciplinary | 4.5/5 | **4.05** | 2026–2030 |
| 21 | [RM-023](#rm-023-open-ended-autonomous-computational-research-loops-automated-scientific-peer-review) | Open-Ended Autonomous Computational Research Loops & Automated Scientific Peer Review | Cross-Disciplinary | 4.5/5 | **4.05** | 2025–2029 |
| 22 | [RM-009](#rm-009-resolution-invariant-neural-operators-physics-informed-solvers-for-multi-scale-pdes) | Resolution-Invariant Neural Operators & Physics-Informed Solvers for Multi-Scale PDEs | Cross-Disciplinary | 4.5/5 | **4.03** | 2025–2029 |
| 23 | [RM-002](#rm-002-llm-driven-evolutionary-program-search-for-open-combinatorial-extremal-bounds) | LLM-Driven Evolutionary Program Search for Open Combinatorial & Extremal Bounds | Cross-Disciplinary | 4.5/5 | **3.98** | 2025–2029 |
| 24 | [MATH-023](#math-023-quantitative-sample-and-approximation-complexity-for-nonlinear-neural-operators-on-chaotic-pdes) | Quantitative Sample and Approximation Complexity for Nonlinear Neural Operators on Chaotic PDEs | Mathematics | 4.5/5 | **3.95** | 3–6 years |
| 25 | [RM-015](#rm-015-dendritic-burst-dependent-plasticity-multiplexed-credit-assignment-in-hierarchical-spiking-circuits) | Dendritic Burst-Dependent Plasticity & Multiplexed Credit Assignment in Hierarchical Spiking Circuits | Cross-Disciplinary | 4.5/5 | **3.92** | 2026–2032 |

---

## 19. Top 25 Recursive Multipliers

Ranked by **overall Priority Score** across all seven dimensions, identifying the 25 problems with the strongest cross-disciplinary positive feedback potential.

| Rank | ID | Problem | Discipline | Multi-Dim | Priority Score | Timeline |
|---:|---|---|---|---:|---:|---|
| 1 | [CS-031](#cs-031-test-time-compute-scaling-laws-and-compute-optimal-dynamic-allocation) | Test-Time Compute Scaling Laws and Compute-Optimal Dynamic Allocation | Computer Science | 4.60 | **4.60** | Near-term |
| 2 | [CS-008](#cs-008-subquadratic-sequence-modeling-expressiveness-vs-state-tracking-mathsftc0-ceiling) | Subquadratic Sequence Modeling Expressiveness vs. State-Tracking ($\mathsf{TC}^0$ Ceiling) | Computer Science | 4.50 | **4.50** | Near-term |
| 3 | [CS-037](#cs-037-ai-driven-algorithm-and-kernel-discovery-self-improving-code-evolution) | AI-Driven Algorithm and Kernel Discovery (Self-Improving Code Evolution) | Computer Science | 4.50 | **4.50** | Near-term |
| 4 | [CS-021](#cs-021-breaking-the-ai-memory-wall-compute-to-bandwidth-divergence) | Breaking the AI Memory Wall (Compute-to-Bandwidth Divergence) | Computer Science | 4.40 | **4.40** | Medium-term |
| 5 | [MAT-007](#mat-007-copper-resistivity-collapse-electromigration-at-sub-10nm-beol-interconnect-pitches) | Copper Resistivity Collapse & Electromigration at Sub-10nm BEOL Interconnect Pitches | Materials Science | 4.35 | **4.35** | 2–5 years for full replac... |
| 6 | [MAT-012](#mat-012-high-aspect-ratio-501-mim-capacitor-dielectric-tunneling-leakage-pillar-collapse-in-hbmdram) | High-Aspect-Ratio (>50:1) MIM Capacitor Dielectric Tunneling Leakage & Pillar Collapse in HBM/DRAM | Materials Science | 4.30 | **4.30** | 2–5 years before forced t... |
| 7 | [MAT-034](#mat-034-the-synthesizability-kinetic-stability-gap-in-ai-driven-generative-materials-discovery-gnome-mattergen) | The Synthesizability & Kinetic Stability Gap in AI-Driven Generative Materials Discovery (GNoME / MatterGen) | Materials Science | 4.28 | **4.28** | 3–6 years for kinetics-aw... |
| 8 | [MAT-009](#mat-009-cu-cu-hybrid-bonding-void-formation-cmp-dishing-warpage-at-sub-micron-pitches) | Cu-Cu Hybrid Bonding Void Formation, CMP Dishing & Warpage at Sub-Micron Pitches | Materials Science | 4.28 | **4.28** | 2–4 years for sub-1 $\mu$... |
| 9 | [MAT-013](#mat-013-capacitorless-4f2-2t0c-3d-dram-integration-using-vertical-channel-igzo-thin-film-transistors) | Capacitorless $4F^2$ 2T0C 3D DRAM Integration Using Vertical-Channel IGZO Thin-Film Transistors | Materials Science | 4.25 | **4.25** | 3–6 years to 3D DRAM / HB... |
| 10 | [CS-033](#cs-033-kv-cache-and-memory-bandwidth-limits-in-long-context-autoregressive-inference) | KV-Cache and Memory-Bandwidth Limits in Long-Context Autoregressive Inference | Computer Science | 4.25 | **4.25** | Near-term |
| 11 | [MAT-035](#mat-035-the-characterization-processing-structure-property-bottleneck-in-autonomous-self-driving-laboratories-sdls) | The Characterization & Processing-Structure-Property Bottleneck in Autonomous Self-Driving Laboratories (SDLs) | Materials Science | 4.22 | **4.22** | 3–6 years for thin-film &... |
| 12 | [RM-011](#rm-011-universal-higher-order-equivariant-machine-learning-interatomic-potentials-across-the-periodic-table) | Universal Higher-Order Equivariant Machine Learning Interatomic Potentials Across the Periodic Table | Cross-Disciplinary | 4.22 | **4.22** | 2025–2028 |
| 13 | [RM-024](#rm-024-amortized-sequential-bayesian-optimal-experimental-design-for-real-time-adaptive-science) | Amortized Sequential Bayesian Optimal Experimental Design for Real-Time Adaptive Science | Cross-Disciplinary | 4.22 | **4.22** | 2025–2029 |
| 14 | [RM-025](#rm-025-symmetry-preserving-symbolic-regression-causal-law-discovery-from-high-dimensional-physical-data) | Symmetry-Preserving Symbolic Regression & Causal Law Discovery from High-Dimensional Physical Data | Cross-Disciplinary | 4.22 | **4.22** | 2026–2031 |
| 15 | [CS-003](#cs-003-fine-grained-complexity-seth-and-subquadratic-attention-limits) | Fine-Grained Complexity (SETH) and Subquadratic Attention Limits | Computer Science | 4.20 | **4.20** | Near-term |
| 16 | [RM-020](#rm-020-monolithic-3d-integration-of-carbon-nanotube-logic-memristive-memory-for-sub-nanometer-interlayer-ai-hardware) | Monolithic 3D Integration of Carbon Nanotube Logic & Memristive Memory for Sub-Nanometer Interlayer AI Hardware | Cross-Disciplinary | 4.20 | **4.20** | 2026–2031 |
| 17 | [MAT-001](#mat-001-wafer-scale-defect-free-single-crystal-growth-of-2d-transition-metal-dichalcogenides-tmds) | Wafer-Scale Defect-Free Single-Crystal Growth of 2D Transition Metal Dichalcogenides (TMDs) | Materials Science | 4.17 | **4.17** | 3–7 years to foundry-grad... |
| 18 | [MAT-002](#mat-002-contact-resistance-fermi-level-pinning-at-2d-semiconductor-metal-interfaces) | Contact Resistance & Fermi-Level Pinning at 2D Semiconductor / Metal Interfaces | Materials Science | 4.17 | **4.17** | 2–5 years for CMOS-therma... |
| 19 | [MAT-020](#mat-020-heterogeneous-cmos-integration-bias-drift-in-thin-film-lithium-niobate-tfln-modulators) | Heterogeneous CMOS Integration & Bias Drift in Thin-Film Lithium Niobate (TFLN) Modulators | Materials Science | 4.17 | **4.17** | 2–5 years for volume CPO ... |
| 20 | [MAT-031](#mat-031-parasitic-nucleation-selectivity-breakdown-in-sub-5nm-area-selective-atomic-layer-deposition-as-ald) | Parasitic Nucleation & Selectivity Breakdown in Sub-5nm Area-Selective Atomic Layer Deposition (AS-ALD) | Materials Science | 4.15 | **4.15** | 2–5 years for $>10\text{ ... |
| 21 | [RM-019](#rm-019-multi-objective-equivariant-diffusion-models-for-inverse-design-of-energy-quantum-materials) | Multi-Objective Equivariant Diffusion Models for Inverse Design of Energy & Quantum Materials | Cross-Disciplinary | 4.15 | **4.15** | 2025–2029 |
| 22 | [MAT-008](#mat-008-subtractive-etch-airgap-dielectric-reliability-for-ruthenium-ru-and-molybdenum-mo-interconnects) | Subtractive Etch & Airgap Dielectric Reliability for Ruthenium (Ru) and Molybdenum (Mo) Interconnects | Materials Science | 4.15 | **4.15** | 1–3 years for sub-25nm pi... |
| 23 | [RM-003](#rm-003-reinforcement-learning-discovery-of-subquadratic-hardware-optimal-tensor-decomposition-algorithms) | Reinforcement-Learning Discovery of Subquadratic & Hardware-Optimal Tensor Decomposition Algorithms | Cross-Disciplinary | 4.15 | **4.15** | 2025–2030 |
| 24 | [RM-005](#rm-005-continuous-variable-thermodynamic-computing-for-native-probabilistic-ai-linear-algebra) | Continuous-Variable Thermodynamic Computing for Native Probabilistic AI & Linear Algebra | Cross-Disciplinary | 4.15 | **4.15** | 2026–2031 |
| 25 | [RM-006](#rm-006-scalable-end-to-end-in-situ-fully-forward-optical-training-for-photonic-neural-networks) | Scalable End-to-End In-Situ & Fully-Forward Optical Training for Photonic Neural Networks | Cross-Disciplinary | 4.15 | **4.15** | 2026–2031 |

---

## 20. Recursive Multiplier Feedback Loops

### Loop 1 — Algorithmic Acceleration
**Chain:** Better mathematics (`MATH-002`, `MATH-008`, `MATH-035`) $\rightarrow$ better optimization & sequence algorithms (`CS-008`, `CS-031`, `CS-037`) $\rightarrow$ lower computational complexity $\rightarrow$ faster iteration & more experiments $\rightarrow$ improved AI.
- **Existing Evidence:** Algorithmic progress (e.g., FlashAttention, Muon/SOAP preconditioning, test-time scaling) has historically matched or rivaled hardware scaling in effective compute gains.
- **Speculative Steps:** Whether AI-driven algorithm discovery (`CS-037`, `RM-003`) can autonomously discover *asymptotically* new algorithm classes rather than micro-optimizing kernels.
- **Bottlenecks:** Hardware-software co-design lag (new sparse/irregular algorithms often run slower on dense systolic tensor cores).
- **Qualitative Timescale:** Near-term (2027–2028) for kernel/optimizer loops; Medium-term (2029–2032) for new architectural paradigms.
- **Operationalizing Breakthrough:** Verified self-improving compiler/kernel synthesis (`CS-028`, `CS-037`) coupled with tractable scaling-law theory (`MATH-002`).

### Loop 2 — Hardware Acceleration
**Chain:** Better materials (`MAT-001`, `MAT-007`, `MAT-013`, `RM-020`) $\rightarrow$ better processors, interconnects & 3D memory $\rightarrow$ higher compute density per watt $\rightarrow$ larger physics/materials simulations (`RM-011`) $\rightarrow$ better AI hardware design.
- **Existing Evidence:** AI-accelerated EDA (chip placement, verification) and ML interatomic potentials (`RM-011`) are already deployed in industrial workflows.
- **Speculative Steps:** Autonomous discovery and *foundry-scale* qualification of entirely new semiconductor/memory materials within a single decade.
- **Bottlenecks:** The **synthesizability and characterization gap** (`MAT-034`, `MAT-035`) and multi-year fab qualification cycles.
- **Qualitative Timescale:** Medium-term (2029–2032) for packaging/interconnects (`MAT-009`, `MAT-010`); Long-term (2033–2040) for 2D/CNT monolithic 3D CMOS (`MAT-001`, `RM-020`).
- **Operationalizing Breakthrough:** Closing the characterization bottleneck in self-driving labs (`MAT-035`) and solving sub-10nm Ru/Mo/hybrid-bonding reliability (`MAT-008`, `MAT-009`).

### Loop 3 — Biological Intelligence
**Chain:** Better neuroscience (`NEURO-001`, `NEURO-008`, `NEURO-017`, `NEURO-022`) $\rightarrow$ improved local/continual learning architectures (`RM-014`, `RM-015`) $\rightarrow$ orders-of-magnitude more energy-efficient AI $\rightarrow$ better neural foundation models & connectome analysis (`NEURO-032`, `NEURO-034`) $\rightarrow$ deeper neuroscience.
- **Existing Evidence:** Neural foundation models (`NEURO-034`) and connectome-constrained models (`NEURO-032`) already accelerate experimental neuroscience; biological principles inspired attention, convolutions, and distributional RL (`NEURO-020`).
- **Speculative Steps:** Direct transfer of dendritic/three-factor plasticity (`NEURO-002`, `NEURO-003`) outperforming backpropagation at frontier scale on silicon.
- **Bottlenecks:** Silicon lacks biology's ultra-low-energy analog wetware and massive 3D local wiring; connectome-to-function indeterminacy (`NEURO-032`).
- **Qualitative Timescale:** Near-term (2027–2028) for AI accelerating neuroscience; Long-term (2033–2040) for bio-inspired local learning matching backprop at scale.
- **Operationalizing Breakthrough:** Co-designed volatile memristive/spiking hardware (`RM-016`) paired with scalable local credit assignment (`RM-014`).

### Loop 4 — Autonomous Scientific Discovery
**Chain:** Better AI agents (`CS-039`, `CS-040`, `MATH-045`) $\rightarrow$ automated hypothesis generation & Bayesian experimental design (`RM-024`) $\rightarrow$ closed-loop robotic experimentation (`RM-022`, `MAT-035`) $\rightarrow$ scientific breakthroughs $\rightarrow$ better AI.
- **Existing Evidence:** Early autonomous labs (A-Lab, Coscientist) and computational research loops (`RM-023`) demonstrate feasibility in bounded chemical/code domains.
- **Speculative Steps:** Open-ended paradigm shifts without human problem formulation or silent experimental hallucination.
- **Bottlenecks:** Physical wet-lab throughput, characterization ambiguity (`MAT-035`), and epistemic reliability under distribution shift (`MATH-045`).
- **Qualitative Timescale:** Near-term (2027–2028) in computational/simulation domains; Medium-term (2029–2032) in materials/chemistry synthesis.
- **Operationalizing Breakthrough:** Amortized sequential Bayesian OED (`RM-024`) integrated with robotic synthesis and automated XRD/STEM verification.

### Loop 5 — Energy Efficiency
**Chain:** Better physical computation (`PHY-013`, `PHY-017`, `RM-005`, `RM-006`) + cooling/storage (`MAT-026`, `MAT-028`) $\rightarrow$ lower joules per bit and higher grid capacity $\rightarrow$ more available compute $\rightarrow$ faster experimentation $\rightarrow$ improved algorithms and hardware.
- **Existing Evidence:** Optical interconnects, liquid cooling, and low-precision quantization (`CS-034`) already deliver substantial energy-per-token reductions.
- **Speculative Steps:** Sub-Landauer reversible CMOS or thermodynamic sampling units (`RM-005`, `RM-007`) displacing digital tensor cores for general-purpose AI.
- **Bottlenecks:** Analog noise accumulation, DAC/ADC conversion overhead in optical/memristive systems (`PHY-018`, `RM-006`), and thermal boundary resistance (`MAT-026`).
- **Qualitative Timescale:** Near-term (2027–2028) for optical I/O and advanced cooling; Medium-to-Long-term (2029–2040) for thermodynamic/photonic compute.
- **Operationalizing Breakthrough:** Scalable *in-situ* optical training (`RM-006`) and CMOS-compatible thin-film modulators (`MAT-020`).

### Loop 6 — Mathematical Reasoning
**Chain:** Better neural-symbolic theorem proving (`CS-026`, `RM-001`) + autoformalization (`MATH-041`) $\rightarrow$ automated mathematical discovery (`RM-002`) $\rightarrow$ verified algorithms, proofs & physical theories $\rightarrow$ zero-hallucination formal engineering (`CS-029`) $\rightarrow$ more capable AI.
- **Existing Evidence:** AlphaGeometry, AlphaProof, and LeanDojo proved IMO-level formal reasoning is tractable via RL + Lean 4.
- **Speculative Steps:** Autonomous invention of deep new mathematical concepts/theories at Fields-Medal research level.
- **Bottlenecks:** Semantic faithfulness in autoformalization (`MATH-041`) and scarcity of formalized research-level mathematical libraries.
- **Qualitative Timescale:** Near-term (2027–2028) for undergraduate/early-research formalization and verified systems code (`CS-029`); Medium-term (2029–2032) for assisted research-level proofs.
- **Operationalizing Breakthrough:** Bidirectional round-trip autoformalization with automated lemma extraction (`RM-001`).

---

## 21. Scientific Dependencies and Research Bottlenecks

Cross-referencing all 220 problems reveals five structural dependency clusters where progress in one problem gates progress in many others:

1. **The Verification & Faithfulness Bottleneck:** `CS-026`, `MATH-041`, and `RM-001` gate `CS-029` (verified systems code), `CS-043` (scalable oversight), and `RM-023` (autonomous computational research). Without machine-checkable semantic faithfulness, recursive self-improvement risks model collapse (`CS-036`) or specification gaming.
2. **The Physical Memory & Interconnect Bottleneck:** `CS-021` and `CS-033` (algorithmic/architectural memory wall) are physically coupled to `MAT-007` (Cu resistivity), `MAT-009` (hybrid bonding), `MAT-012`/`MAT-013` (HBM/3D DRAM), and `MAT-026` (3D thermal dissipation).
3. **The Expressivity–Efficiency Trade-Off:** `CS-003` (SETH attention lower bounds) and `CS-008` / `MATH-003` ($\mathsf{TC}^0$ ceiling of fixed-depth transformers) force a choice between quadratic attention, state-tracking recurrences, or adaptive test-time compute (`CS-031`, `CS-032`).
4. **The Simulation-to-Synthesis Gap:** `RM-011` (universal MLIPs) and `RM-019` (inverse materials design) can propose millions of candidates, but `MAT-034` (kinetic synthesizability) and `MAT-035` (automated characterization) bottleneck physical realization.
5. **The Local Credit Assignment Gap:** `NEURO-001`, `NEURO-002`, `NEURO-003`, `RM-014`, and `RM-015` all converge on the same core question: can local, three-factor or burst-dependent learning rules match global backpropagation without weight transport or full-graph activation storage?

---

## 22. Research Timeline and Emerging Opportunities Through 2027

> **Methodological Note:** We distinguish between predicting *active research progress* (high confidence based on current funding, benchmarks, and hardware roadmaps) and predicting *complete scientific resolution* (which cannot be guaranteed for foundational open problems).

| Horizon | Representative Problems | Why Progress Is Expected & Key Evidence | Remaining Bottlenecks & Progress Indicators |
|---|---|---|---|
| **Near-Term (2027–2028)** | `CS-031`, `CS-033`, `CS-037`, `CS-026`, `MATH-041`, `MATH-045`, `RM-001`, `RM-011`, `RM-024`, `MAT-009`, `NEURO-034` | Active RL/test-time scaling, Lean 4 `mathlib` growth, universal MLIP benchmarks, and 3D hybrid-bonding production ramps. | *Indicators:* Formalized graduate-level math proofs; sub-bit/KV-compressed inference without accuracy loss; >99% hybrid-bond yield at sub-micron pitch. |
| **Medium-Term (2029–2032)** | `CS-008`, `CS-038`, `MATH-002`, `MATH-035`, `PHY-001`, `PHY-017`, `MAT-001`, `MAT-013`, `MAT-020`, `MAT-035`, `RM-005`, `RM-006`, `RM-018` | Early fault-tolerant qLDPC prototypes (`Nature` 2024), 2D Czochralski wafer growth (`Nature Materials` 2025), and optical/thermodynamic accelerators. | *Indicators:* Real-time <1 µs qLDPC decoding; foundry-compatible 2D TMD FET arrays; closed-loop A-Lab synthesis exceeding 80% target yield. |
| **Long-Term (2033–2040)** | `CS-002`, `CS-022`, `MATH-022`, `PHY-009`, `PHY-013`, `MAT-005`, `MAT-025`, `NEURO-001`, `NEURO-032`, `RM-014`, `RM-020` | Requires multi-generation fab retooling (monolithic 3D CNT/2D), sub-Landauer reversible hardware, or whole-brain dynamic modeling. | *Indicators:* Local learning matching backprop at >10B-parameter scale; monolithic 3D logic-on-memory processors in commercial AI clusters. |
| **Fundamental Unknown** | `CS-001` (P vs NP), `CS-004` ($\text{ACC}^0$ circuit bounds), `MATH-040` (Frege/EF lower bounds), `MATH-044` (Tarski $\mathbb{R}_{\exp}$), `NEURO-035` (Consciousness) | Deep structural barriers (relativization, natural proofs, Schanuel's conjecture, hard problem of consciousness) with no known proof roadmap. | *Indicators:* Discovery of non-naturalizing proof techniques or new mathematical frameworks bypassing known barriers. |

---

## 23. Research Limitations and Uncertainty

1. **Incompleteness:** No finite catalogue of 220 problems can exhaust all open questions across six vast disciplines. Selection prioritized problems with identifiable, defensible links to computation, intelligence, energy, or scientific discovery.
2. **Preprint vs. Peer-Reviewed Uncertainty:** Several fast-moving 2025–2026 results (e.g., $\omega < 2.371177$, recent test-time scaling and AI-scientist studies) exist as preprints and remain subject to peer-review revision.
3. **Editorial Scoring Subjectivity:** The Priority Score (`1.00–5.00`) reflects structured editorial judgment, not an empirical forecast. Different weights (e.g., prioritizing near-term energy over long-term capability) will shift rankings.
4. **Hardware–Algorithm Co-Evolution:** Future AI paradigms could bypass some bottlenecks listed here (e.g., if non-transformer architectures eliminate KV-cache limits) while exposing entirely new bottlenecks.

---

## 24. Complete References and Further Reading

Every problem entry (`CS-001` through `RM-025`) contains verified primary references with authors, titles, venues/repositories, publication years, and direct URLs/DOIs in its **Key references** subsection. Foundational cross-cutting anchors spanning the catalogue include:

- **Algorithms & Complexity:** Williams et al. (SODA 2024/2025) on matrix multiplication; Alman & Song (NeurIPS 2023) on fine-grained attention complexity; Merrill & Sabharwal (ICLR 2024 / TACL 2023) on transformer $\mathsf{TC}^0$ limits; Kwon et al. (SOSP 2023) on PagedAttention.
- **Mathematics & Learning Theory:** Bartlett et al. (*PNAS* 2020) on benign overfitting; Watanabe (2009) & Lau et al. (2023) on Singular Learning Theory; Wu et al. (NeurIPS 2022) on autoformalization; Bongers et al. (*Annals of Statistics* 2021) on cyclic SCMs; Barber et al. (*Annals of Statistics* 2023) on conformal prediction beyond exchangeability.
- **Physics & Quantum/Thermodynamic Computing:** Bravyi et al. (*Nature* 2024) on bivariate bicycle qLDPC codes; Landauer (1961) & Wolpert (2019) on thermodynamics of computation; Wright et al. (*Nature* 2022) & McMahon (*Nature Reviews Physics* 2023) on physical/optical neural networks.
- **Materials Science & Autonomous Labs:** *Nature Materials* (2025) on 2D Czochralski $\text{MoS}_2$; Merchant et al. (*Nature* 2023) on GNoME; Szymanski et al. (*Nature* 2023) on A-Lab; Zeni et al. (*Nature* 2025) on MatterGen.
- **Neuroscience:** Lillicrap et al. (*Nature Reviews Neuroscience* 2020) on backpropagation and the brain; Payeur et al. (*Nature Neuroscience* 2021) on dendritic burst plasticity; Levy & Calvert (*PNAS* 2021) on brain metabolic budgets; Whittington et al. (*Cell* 2020) on Tolman-Eichenbaum machines; Dorkenwald et al. (*Nature* 2024) on the *Drosophila* connectome.
- **Cross-Disciplinary AI for Science:** Trinh et al. (*Nature* 2024) on AlphaGeometry; Fawzi et al. (*Nature* 2022) on AlphaTensor; Romera-Paredes et al. (*Nature* 2024) on FunSearch; Batatia et al. (NeurIPS 2022) on MACE; Foster et al. (ICML 2021) on Deep Adaptive Design.

---

## 25. Conclusion

The next era of artificial intelligence will not be determined solely by scaling existing recipes. As this catalogue of **220** open problems demonstrates, the deepest bottlenecks—and the highest-leverage recursive multipliers—sit at the interfaces between **formal verification and reasoning**, **subquadratic state-tracking and test-time compute**, **the physical memory and interconnect wall**, **thermodynamic and photonic computation**, **atomic-scale materials synthesis**, and **biological credit assignment and memory consolidation**.

Resolving even a small fraction of these foundational problems could shift the trajectory of AI from brute-force statistical scaling toward energy-efficient, formally reliable, continually learning, and scientifically generative intelligence. This repository is structured as a living reference to track those breakthroughs through 2027 and beyond.
