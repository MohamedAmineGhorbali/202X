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
22. [Research Timeline and Emerging Opportunities (2027–2040)](#22-research-timeline-and-emerging-opportunities-20272040)
23. [Research Limitations and Uncertainty](#23-research-limitations-and-uncertainty)
24. [Selected References and Further Reading](#24-selected-references-and-further-reading)
25. [Conclusion](#25-conclusion)

---

## 1. Project Title and Introduction

**202X — Open Problems That Could Accelerate AI Progress** is an editorial, literature-anchored research catalogue of **220** selected open questions, active research problems, engineering bottlenecks, and speculative opportunities spanning **Computer Science** (45), **Mathematics** (45), **Physics** (35), **Materials Science** (35), **Neuroscience** (35), and **Cross-Disciplinary Interfaces** (25).

Contemporary artificial intelligence progress has relied heavily on scaling empirical recipes—larger transformer architectures, larger pretraining corpora, and larger clusters of silicon accelerators. As frontier systems confront physical, energetic, algorithmic, and epistemic bottlenecks (such as the compute-to-memory-bandwidth wall, data-center power limits, circuit-complexity bounds for specific fixed-depth, finite-precision model classes (including $\mathsf{TC}^0$ results), hallucination in unverified reasoning, and catastrophic forgetting), further leaps increasingly depend on **resolving foundational open problems outside standard ML engineering**.

To keep this main repository page fast and fully rendered within GitHub's ~500 KiB Markdown display limit, the 220 full problem dossiers are organized into six discipline files under [`disciplines/`](disciplines/), while this `README.md` provides the complete synthesis, methodology, cross-links, Top-25 prioritization studies, and recursive-multiplier analysis.

---

## 2. Vision and Central Hypothesis

### The Recursive Multiplier Hypothesis

This project investigates the hypothesis that **solving specific foundational scientific and engineering problems acts as a recursive multiplier for AI progress**—meaning a breakthrough in one discipline improves a foundational capability (e.g., algorithmic complexity, energy per operation, hardware density, or formal verification) in a way that accelerates subsequent breakthroughs across other disciplines.

### Critical Evaluation of the Hypothesis

We do **not** treat the recursive multiplier hypothesis as automatically true. Throughout this catalogue, every claimed multiplier is subjected to critical scrutiny:

1. **Asymptotic vs. Practical Separation:** Even if the recent 2026 preprints claiming $\omega \le 9/4$ (October upper bound) and a matching lower bound in the formal arithmetic-circuit model (November) hold up under peer review, asymptotic matrix multiplication algorithms carry large constant factors and do not automatically translate into faster GPU kernels at practical tensor dimensions.
2. **Biological Analogy vs. Computational Mechanism:** A neurobiological mechanism (such as spike-timing-dependent plasticity or sleep replay) may be an adaptation to wetware metabolic constraints rather than a computationally superior algorithm on silicon.
3. **Lab Demonstration vs. Foundry Yield:** A materials breakthrough (such as centimeter-scale 2D $\text{MoS}_2$ or a novel memristor) may fail CMOS thermal-budget, variability, or defect-density requirements at 300 mm wafer scale.
4. **Verification Bottleneck:** Even if AI generates hypotheses rapidly (e.g., millions of candidate crystal structures via GNoME), physical synthesis and characterization (e.g., A-Lab) remain rate-limiting unless closed-loop experimental bottlenecks are solved concurrently.

Accordingly, each entry separates **direct**, **indirect**, and **speculative** mechanisms of AI acceleration.

---

## 3. Executive Summary

| Discipline File | ID Range | Count | Mean Priority Score (/ 5.00) | Top-Ranked Entry |
|---|---|---:|---:|---|
| **[Computer Science](disciplines/computer-science.md)** | `CS-001 – CS-045` | 45 | 3.58 | [CS-031](disciplines/computer-science.md#cs-031--test-time-compute-scaling-laws-and-compute-optimal-dynamic-allocation) (4.60) |
| **[Mathematics](disciplines/mathematics.md)** | `MATH-001 – MATH-045` | 45 | 3.50 | [MATH-041](disciplines/mathematics.md#math-041--automated-translation-between-informal-mathematics-and-dependent-type-theory-autoformalization) (4.00) |
| **[Physics](disciplines/physics.md)** | `PHY-001 – PHY-035` | 35 | 3.71 | [PHY-001](disciplines/physics.md#phy-001--real-time-fault-tolerant-decoding-of-high-rate-qldpc-codes-under-circuit-level-noise) (4.13) |
| **[Materials Science](disciplines/materials-science.md)** | `MAT-001 – MAT-035` | 35 | 3.96 | [MAT-007](disciplines/materials-science.md#mat-007--copper-resistivity-collapse--electromigration-at-sub-10nm-beol-interconnect-pitches) (4.35) |
| **[Neuroscience](disciplines/neuroscience.md)** | `NEURO-001 – NEURO-035` | 35 | 3.77 | [NEURO-017](disciplines/neuroscience.md#neuro-017--metabolic-constraints-communication-vs-computation-costs-and-20w-brain-efficiency) (4.06) |
| **[Cross-Disciplinary](disciplines/cross-disciplinary.md)** | `RM-001 – RM-025` | 25 | 3.99 | [RM-011](disciplines/cross-disciplinary.md#rm-011--universal-higher-order-equivariant-machine-learning-interatomic-potentials-across-the-periodic-table), [RM-024](disciplines/cross-disciplinary.md#rm-024--amortized-sequential-bayesian-optimal-experimental-design-for-real-time-adaptive-science), [RM-025](disciplines/cross-disciplinary.md#rm-025--symmetry-preserving-symbolic-regression--causal-law-discovery-from-high-dimensional-physical-data) (4.23) |
| **Total Catalogue** | `CS-001` – `RM-025` | **220** | **3.72** | **`CS-031` (4.60 / 5.00)** |

### Key Takeaways

1. **The Memory & Interconnect Wall Dominates Near-Term Hardware:** Across `CS-021`, `CS-033`, `MAT-007`, `MAT-009`, `MAT-012`, `MAT-013`, and `RM-020`, moving data—not arithmetic FLOPs—is the primary bottleneck in both silicon compute and biological brains (`NEURO-017`).
2. **Test-Time Compute & Subquadratic State-Tracking Define the Algorithmic Frontier:** Overcoming the $\mathsf{TC}^0$ upper bound of fixed-depth transformers (`CS-008`, `MATH-003`) via adaptive test-time compute (`CS-031`, `CS-032`) and formal verification (`CS-026`, `MATH-041`, `RM-001`) offers the highest near-term capability leverage.
3. **Closed-Loop Autonomous Science Requires Solving Physical Synthesis:** Computational discovery has outpaced physical validation (`MAT-034`, `MAT-035`, `RM-018`). Solving amortized experimental design (`RM-024`), universal interatomic potentials (`RM-011`), and automated characterization is required to close the loop.

---

## 4. How to Use the Catalogue

- **Researchers & Principal Investigators:** Browse the six discipline catalogues in [`disciplines/`](disciplines/) for selected questions and bottlenecks with cited literature anchors and proposed evaluation criteria.
- **AI Engineers & Architects:** Use Sections 14–16 (Top 25 Capability, Compute, Energy) to trace which hardware, materials, and algorithmic bottlenecks constrain current scaling laws.
- **Research Funders & Labs:** Use Sections 19–22 (Recursive Multipliers, Feedback Loops, Dependencies, and Timeline) to identify high-leverage cross-disciplinary bottlenecks where coordinated funding unlocks downstream fields.
- **Navigation:** Every dossier has a unique ID (`CS-001`–`RM-025`). Top-25 tables link to dossier anchors. The catalogue mixes formal open questions, active empirical research, engineering bottlenecks, and speculative opportunities; these categories should not be read as equivalent kinds of “open problem.”

---

## 5. Research Methodology

1. **Editorial literature synthesis:** Entries draw on research papers, reviews, preprints, official benchmarks, and problem collections across the six disciplines. This is a curated catalogue, not a systematic review or exhaustive survey.
2. **Evidence labels:** Peer-reviewed work, preprints, and engineering demonstrations should be identified separately. A cited result supports only the claim it directly establishes; links and publication metadata are provided where available. Some exact-title links open scholarly search results rather than publisher records; treat these as discovery aids, not as authoritative bibliographic metadata. Missing or incomplete references remain a maintenance task, so inclusion here should not be read as independent validation of every claim.
3. **Status and deduplication:** Entries distinguish mathematical open questions, empirical research questions, engineering bottlenecks, and speculative opportunities. Related entries may overlap by design; they are not claimed to be fully independent.
4. **Scoring:** The seven component ratings and Priority Score use a shared 1–5 scale and the stated weights. Scores are editorial judgments. A separate Safety or cross-domain note is qualitative and is not part of the weighted score.

---

## 6. Scientific Classification System

Every problem is classified along four axes, strictly separating **scientific status** from **research activity** and **problem category**:

- **Problem Category:** *Mathematical open problem*, *Scientific open problem*, *Engineering bottleneck*, *Algorithmic limitation*, *Research opportunity*, or *Speculative opportunity*.
- **Scientific Status:** `OPEN`, `PARTIALLY SOLVED`, `SPECIAL CASES SOLVED`, `ACTIVE RESEARCH`, `ENGINEERING BOTTLENECK`, or `SPECULATIVE`.
- **Research Maturity:** `FOUNDATIONAL`, `ESTABLISHED`, `EMERGING`, or `FRONTIER`.
- **AI Relevance & Evidence Quality:** Editorial assessments (`CRITICAL`, `VERY HIGH`, `HIGH`, `MODERATE`, `INDIRECT`, `UNCERTAIN`) and evidence strength (`HIGH`, `MEDIUM`, `LOW`).

**Normalization note:** Every dossier header now uses only the vocabularies above. Where an entry originally carried a longer free-form label (for example a descriptive maturity or relevance phrase), the original wording is preserved in that dossier's `Classification Notes` line. The mapping onto the controlled vocabulary is an editorial judgment, so treat the normalized labels as coarse categories and the preserved wording as the finer detail.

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

All seven ratings, including those repeated in the dossier impact profiles, are on the same 1–5 scale. Any Safety rating is supplemental and unweighted; cross-domain comments are qualitative and do not enter the formula. The scores are editorial comparisons, not measured forecasts.

> **Comparability caveat:** Component ratings were assigned per discipline file and are not calibrated against each other. Computer Science ratings are whole numbers, while other files use half- and quarter-steps, and mean ratings differ by discipline (roughly 3.5 for Mathematics and Computer Science up to about 4.0 for Materials Science and Cross-Disciplinary). The Top-25 tables therefore over-represent the disciplines with higher or finer-grained ratings (Neuroscience and Physics together fill only 7 of the 150 table rows); read them as discipline-internal signals as much as cross-discipline rankings.
>
> **Disclaimer:** This Priority Score is an *editorial prioritization tool* designed to surface high-leverage problems, not a scientifically validated prediction model.

---

## 8. Computer Science Open Problems (`CS-001` – `CS-045`)

**45 entries** covering Computational Complexity (`CS-001`–`CS-007`), Algorithms & Data Structures (`CS-008`–`CS-015`), Distributed & Parallel Computing (`CS-016`–`CS-020`), Computer Architecture & Memory Hierarchy (`CS-021`–`CS-025`), Programming Languages, Verification & Synthesis (`CS-026`–`CS-030`), AI Training & Inference Efficiency (`CS-031`–`CS-037`), and Continual Learning, Architectures & Agency (`CS-038`–`CS-045`).

→ **[Open the Computer Science Catalogue (`disciplines/computer-science.md`)](disciplines/computer-science.md)**

---

## 9. Mathematics Open Problems (`MATH-001` – `MATH-045`)

**45 entries** covering Learning Theory & Foundation Models (`MATH-001`–`MATH-007`), Non-Convex & Bilevel Optimization (`MATH-008`–`MATH-015`), High-Dimensional Probability, RMT & Information Theory (`MATH-016`–`MATH-021`), Numerical Analysis, PDEs & Bayesian Computation (`MATH-022`–`MATH-030`), Representation Theory, Topology & Algebraic Geometry (`MATH-031`–`MATH-035`), Graph Theory & Combinatorics (`MATH-036`–`MATH-039`), and Logic, Type Theory & Automated Reasoning (`MATH-040`–`MATH-045`).

→ **[Open the Mathematics Catalogue (`disciplines/mathematics.md`)](disciplines/mathematics.md)**

---

## 10. Physics Open Problems (`PHY-001` – `PHY-035`)

**35 entries** covering Quantum Computing & Quantum Information (`PHY-001`–`PHY-008`), Quantum Simulation, Condensed Matter & Many-Body Dynamics (`PHY-009`–`PHY-014`), Thermodynamics of Computation, Reversible & Thermodynamic Computing (`PHY-015`–`PHY-020`), Photonics & Optical Computing (`PHY-021`–`PHY-025`), Semiconductor Physics, Spintronics & Magnetism (`PHY-026`–`PHY-030`), and Nanoscale Heat Transfer, Phase-Change Cooling & Plasma/Fusion Physics (`PHY-031`–`PHY-035`).

→ **[Open the Physics Catalogue (`disciplines/physics.md`)](disciplines/physics.md)**

---

## 11. Materials Science Open Problems (`MAT-001` – `MAT-035`)

**35 entries** covering Beyond-Silicon & 2D Semiconductors (`MAT-001`–`MAT-006`), Interconnects, Packaging & HBM/DRAM (`MAT-007`–`MAT-013`), Neuromorphic & Non-Volatile Memory (`MAT-014`–`MAT-018`), Quantum, Photonic & Superconducting Materials (`MAT-019`–`MAT-025`), Thermal Management & Energy Storage (`MAT-026`–`MAT-030`), and Atomic-Scale Manufacturing & AI-Driven Materials Discovery (`MAT-031`–`MAT-035`).

→ **[Open the Materials Science Catalogue (`disciplines/materials-science.md`)](disciplines/materials-science.md)**

---

## 12. Neuroscience Open Problems (`NEURO-001` – `NEURO-035`)

**35 entries** covering Synaptic Plasticity & Biological Credit Assignment (`NEURO-001`–`NEURO-007`), Memory Formation, Consolidation & Working Memory (`NEURO-008`–`NEURO-012`), Neural Coding, Dynamics & Energy Efficiency (`NEURO-013`–`NEURO-018`), Attention, Executive Function & Decision-Making (`NEURO-019`–`NEURO-026`), Sensorimotor & Developmental Intelligence (`NEURO-027`–`NEURO-031`), and Whole-Brain Connectomics, Modeling & Consciousness (`NEURO-032`–`NEURO-035`).

→ **[Open the Neuroscience Catalogue (`disciplines/neuroscience.md`)](disciplines/neuroscience.md)**

---

## 13. Cross-Disciplinary Open Problems (`RM-001` – `RM-025`)

**25 entries** spanning Mathematics × CS (`RM-001`–`RM-004`), Physics × CS (`RM-005`–`RM-009`), Physics × Materials Science (`RM-010`–`RM-013`), Neuroscience × Math/CS (`RM-014`–`RM-017`), Materials Science × AI (`RM-018`–`RM-021`), and AI × Autonomous Scientific Discovery (`RM-022`–`RM-025`).

→ **[Open the Cross-Disciplinary Catalogue (`disciplines/cross-disciplinary.md`)](disciplines/cross-disciplinary.md)**

---

## 14. Top 25 AI Capability Problems

Ranked strictly by `(Cap, Priority Score, Core Sum, ID)`; ties on every listed key are broken by ID in **descending** order (the higher ID ranks first). Dominated by test-time compute allocation, subquadratic state-tracking beyond $\mathsf{TC}^0$, continual learning without plasticity loss, formal theorem proving, and causal world models.

| Rank | ID | Problem | Discipline | Cap | Priority Score | Timeline |
|---:|---|---|---|---:|---:|---|
| 1 | [CS-031](disciplines/computer-science.md#cs-031--test-time-compute-scaling-laws-and-compute-optimal-dynamic-allocation) | Test-Time Compute Scaling Laws and Compute-Optimal Dynamic Allocation | Computer Science | 5/5 | **4.60** | Near-term |
| 2 | [CS-037](disciplines/computer-science.md#cs-037--ai-driven-algorithm-and-kernel-discovery-self-improving-code-evolution) | AI-Driven Algorithm and Kernel Discovery (Self-Improving Code Evolution) | Computer Science | 5/5 | **4.50** | Near-term |
| 3 | [CS-008](disciplines/computer-science.md#cs-008--subquadratic-sequence-modeling-expressiveness-vs-state-tracking-mathsftc0-ceiling) | Subquadratic Sequence Modeling Expressiveness vs. State-Tracking ($\mathsf{TC}^0$ Ceiling) | Computer Science | 5/5 | **4.50** | Near-term |
| 4 | [CS-021](disciplines/computer-science.md#cs-021--breaking-the-ai-memory-wall-compute-to-bandwidth-divergence) | Breaking the AI Memory Wall (Compute-to-Bandwidth Divergence) | Computer Science | 5/5 | **4.40** | Medium-term |
| 5 | [CS-003](disciplines/computer-science.md#cs-003--fine-grained-complexity-seth-and-subquadratic-attention-limits) | Fine-Grained Complexity (SETH) and Subquadratic Attention Limits | Computer Science | 5/5 | **4.20** | Near-term |
| 6 | [MATH-041](disciplines/mathematics.md#math-041--automated-translation-between-informal-mathematics-and-dependent-type-theory-autoformalization) | Automated Translation Between Informal Mathematics and Dependent Type Theory (Autoformalization) | Mathematics | 5/5 | **4.00** | Near-term |
| 7 | [CS-026](disciplines/computer-science.md#cs-026--neural-symbolic-automated-theorem-proving-at-research-mathematics-scale) | Neural-Symbolic Automated Theorem Proving at Research-Mathematics Scale | Computer Science | 5/5 | **4.00** | Near-term |
| 8 | [CS-038](disciplines/computer-science.md#cs-038--catastrophic-forgetting-and-loss-of-plasticity-in-deep-continual-learning) | Catastrophic Forgetting and Loss of Plasticity in Deep Continual Learning | Computer Science | 5/5 | **3.95** | Medium-term |
| 9 | [CS-045](disciplines/computer-science.md#cs-045--sample-efficient-out-of-distribution-generalization-and-compositional-extrapolation) | Sample-Efficient Out-of-Distribution Generalization and Compositional Extrapolation | Computer Science | 5/5 | **3.85** | Medium-term |
| 10 | [CS-039](disciplines/computer-science.md#cs-039--grounded-causal-representation-learning-and-identifiability-in-world-models) | Grounded Causal Representation Learning and Identifiability in World Models | Computer Science | 5/5 | **3.80** | Medium-term |
| 11 | [CS-036](disciplines/computer-science.md#cs-036--model-collapse-under-recursive-synthetic-data-training--data-provenance) | Model Collapse Under Recursive Synthetic Data Training & Data Provenance | Computer Science | 5/5 | **3.75** | Near-term |
| 12 | [CS-040](disciplines/computer-science.md#cs-040--long-horizon-hierarchical-planning-subgoal-discovery-and-credit-assignment) | Long-Horizon Hierarchical Planning, Subgoal Discovery, and Credit Assignment | Computer Science | 5/5 | **3.70** | Medium-term |
| 13 | [CS-001](disciplines/computer-science.md#cs-001--p-vs-np-and-the-limits-of-efficient-search-and-verification) | P vs NP and the Limits of Efficient Search and Verification | Computer Science | 5/5 | **3.00** | Fundamental unknown |
| 14 | [MAT-007](disciplines/materials-science.md#mat-007--copper-resistivity-collapse--electromigration-at-sub-10nm-beol-interconnect-pitches) | Copper Resistivity Collapse & Electromigration at Sub-10nm BEOL Interconnect Pitches | Materials Science | 4.5/5 | **4.35** | 2–5 years |
| 15 | [MAT-012](disciplines/materials-science.md#mat-012--high-aspect-ratio-501-mim-capacitor-dielectric-tunneling-leakage--pillar-collapse-in-hbmdram) | High-Aspect-Ratio (>50:1) MIM Capacitor Dielectric Tunneling Leakage & Pillar Collapse in HBM/DRAM | Materials Science | 4.5/5 | **4.30** | 2–5 years |
| 16 | [MAT-009](disciplines/materials-science.md#mat-009--cu-cu-hybrid-bonding-void-formation-cmp-dishing--warpage-at-sub-micron-pitches) | Cu-Cu Hybrid Bonding Void Formation, CMP Dishing & Warpage at Sub-Micron Pitches | Materials Science | 4.5/5 | **4.28** | 2–4 years |
| 17 | [MAT-013](disciplines/materials-science.md#mat-013--capacitorless-4f2-2t0c-3d-dram-integration-using-vertical-channel-igzo-thin-film-transistors) | Capacitorless $4F^2$ 2T0C 3D DRAM Integration Using Vertical-Channel IGZO Thin-Film Transistors | Materials Science | 4.5/5 | **4.25** | 3–6 years |
| 18 | [RM-025](disciplines/cross-disciplinary.md#rm-025--symmetry-preserving-symbolic-regression--causal-law-discovery-from-high-dimensional-physical-data) | Symmetry-Preserving Symbolic Regression & Causal Law Discovery from High-Dimensional Physical Data | Cross-Disciplinary | 4.5/5 | **4.23** | 2027–2031 |
| 19 | [MAT-020](disciplines/materials-science.md#mat-020--heterogeneous-cmos-integration--bias-drift-in-thin-film-lithium-niobate-tfln-modulators) | Heterogeneous CMOS Integration & Bias Drift in Thin-Film Lithium Niobate (TFLN) Modulators | Materials Science | 4.5/5 | **4.18** | 2–5 years |
| 20 | [MAT-002](disciplines/materials-science.md#mat-002--contact-resistance--fermi-level-pinning-at-2d-semiconductor--metal-interfaces) | Contact Resistance & Fermi-Level Pinning at 2D Semiconductor / Metal Interfaces | Materials Science | 4.5/5 | **4.18** | 2–5 years |
| 21 | [MAT-001](disciplines/materials-science.md#mat-001--wafer-scale-defect-free-single-crystal-growth-of-2d-transition-metal-dichalcogenides-tmds) | Wafer-Scale Defect-Free Single-Crystal Growth of 2D Transition Metal Dichalcogenides (TMDs) | Materials Science | 4.5/5 | **4.18** | 3–7 years |
| 22 | [MAT-003](disciplines/materials-science.md#mat-003--high-kappa-gate-dielectric-integration--interface-trap-suppression-d_it-on-2d-channels) | High-$\kappa$ Gate Dielectric Integration & Interface Trap Suppression ($D_{it}$) on 2D Channels | Materials Science | 4.5/5 | **4.10** | 3–6 years |
| 23 | [RM-023](disciplines/cross-disciplinary.md#rm-023--open-ended-autonomous-computational-research-loops--automated-scientific-peer-review) | Open-Ended Autonomous Computational Research Loops & Automated Scientific Peer Review | Cross-Disciplinary | 4.5/5 | **4.05** | 2027–2029 |
| 24 | [RM-001](disciplines/cross-disciplinary.md#rm-001--automated-informal-to-formal-mathematical-conjecture--proof-synthesis-at-research-scale) | Automated Informal-to-Formal Mathematical Conjecture & Proof Synthesis at Research Scale | Cross-Disciplinary | 4.5/5 | **4.05** | 2027–2030 |
| 25 | [MATH-010](disciplines/mathematics.md#math-010--global-convergence-of-policy-gradient-methods-under-nonlinear-function-approximation-and-partial-observability) | Global Convergence of Policy Gradient Methods Under Nonlinear Function Approximation and Partial Observability | Mathematics | 4.5/5 | **3.93** | 3–6 years |

---

## 15. Top 25 Computational Efficiency Problems

Ranked strictly by `(Comp, Priority Score, Core Sum, ID)`; ties on every listed key are broken by ID in **descending** order (the higher ID ranks first). Highlights the compute-to-memory-bandwidth wall, KV-cache bottlenecks, subquadratic sequence architectures, AI-driven kernel synthesis, and photonic/3D hardware integration.

| Rank | ID | Problem | Discipline | Comp | Priority Score | Timeline |
|---:|---|---|---|---:|---:|---|
| 1 | [CS-031](disciplines/computer-science.md#cs-031--test-time-compute-scaling-laws-and-compute-optimal-dynamic-allocation) | Test-Time Compute Scaling Laws and Compute-Optimal Dynamic Allocation | Computer Science | 5/5 | **4.60** | Near-term |
| 2 | [CS-037](disciplines/computer-science.md#cs-037--ai-driven-algorithm-and-kernel-discovery-self-improving-code-evolution) | AI-Driven Algorithm and Kernel Discovery (Self-Improving Code Evolution) | Computer Science | 5/5 | **4.50** | Near-term |
| 3 | [CS-008](disciplines/computer-science.md#cs-008--subquadratic-sequence-modeling-expressiveness-vs-state-tracking-mathsftc0-ceiling) | Subquadratic Sequence Modeling Expressiveness vs. State-Tracking ($\mathsf{TC}^0$ Ceiling) | Computer Science | 5/5 | **4.50** | Near-term |
| 4 | [CS-021](disciplines/computer-science.md#cs-021--breaking-the-ai-memory-wall-compute-to-bandwidth-divergence) | Breaking the AI Memory Wall (Compute-to-Bandwidth Divergence) | Computer Science | 5/5 | **4.40** | Medium-term |
| 5 | [CS-033](disciplines/computer-science.md#cs-033--kv-cache-and-memory-bandwidth-limits-in-long-context-autoregressive-inference) | KV-Cache and Memory-Bandwidth Limits in Long-Context Autoregressive Inference | Computer Science | 5/5 | **4.25** | Near-term |
| 6 | [RM-020](disciplines/cross-disciplinary.md#rm-020--monolithic-3d-integration-of-carbon-nanotube-logic--memristive-memory-for-sub-nanometer-interlayer-ai-hardware) | Monolithic 3D Integration of Carbon Nanotube Logic & Memristive Memory for Sub-Nanometer Interlayer AI Hardware | Cross-Disciplinary | 5/5 | **4.20** | 2027–2031 |
| 7 | [CS-003](disciplines/computer-science.md#cs-003--fine-grained-complexity-seth-and-subquadratic-attention-limits) | Fine-Grained Complexity (SETH) and Subquadratic Attention Limits | Computer Science | 5/5 | **4.20** | Near-term |
| 8 | [RM-003](disciplines/cross-disciplinary.md#rm-003--reinforcement-learning-discovery-of-subquadratic--hardware-optimal-tensor-decomposition-algorithms) | Reinforcement-Learning Discovery of Subquadratic & Hardware-Optimal Tensor Decomposition Algorithms | Cross-Disciplinary | 5/5 | **4.15** | 2027–2030 |
| 9 | [CS-032](disciplines/computer-science.md#cs-032--adaptive-computation-latent-reasoning-and-learned-halting-criteria) | Adaptive Computation, Latent Reasoning, and Learned Halting Criteria | Computer Science | 5/5 | **4.05** | Near-term |
| 10 | [CS-028](disciplines/computer-science.md#cs-028--multi-level-superoptimization-and-equivalence-checking-for-heterogeneous-ai-accelerators) | Multi-Level Superoptimization and Equivalence Checking for Heterogeneous AI Accelerators | Computer Science | 5/5 | **3.90** | Near-term |
| 11 | [CS-034](disciplines/computer-science.md#cs-034--theoretical-limits-of-sub-4-bit-and-158-bit-quantization--compression) | Theoretical Limits of Sub-4-Bit and 1.58-Bit Quantization & Compression | Computer Science | 5/5 | **3.80** | Near-term |
| 12 | [CS-035](disciplines/computer-science.md#cs-035--second-order-and-matrix-preconditioned-optimization-scaling-soap-muon) | Second-Order and Matrix-Preconditioned Optimization Scaling (SOAP, Muon) | Computer Science | 5/5 | **3.80** | Near-term |
| 13 | [CS-023](disciplines/computer-science.md#cs-023--systolic-array-and-spatial-dataflow-compilation-for-dynamicsparse-workloads) | Systolic Array and Spatial Dataflow Compilation for Dynamic/Sparse Workloads | Computer Science | 5/5 | **3.75** | Near-term |
| 14 | [CS-016](disciplines/computer-science.md#cs-016--communication-avoiding-distributed-training-across-geo-distributed-islands) | Communication-Avoiding Distributed Training Across Geo-Distributed Islands | Computer Science | 5/5 | **3.75** | Near-term |
| 15 | [CS-022](disciplines/computer-science.md#cs-022--programming-models-and-compilers-for-near-memory-and-processing-in-memory-pim) | Programming Models and Compilers for Near-Memory and Processing-in-Memory (PIM) | Computer Science | 5/5 | **3.60** | Medium-term |
| 16 | [MATH-035](disciplines/mathematics.md#math-035--information-geometry-and-natural-gradient-tractability-on-singular-neural-manifolds) | Information Geometry and Natural Gradient Tractability on Singular Neural Manifolds | Mathematics | 5/5 | **3.50** | Medium-term |
| 17 | [CS-020](disciplines/computer-science.md#cs-020--fine-grained-overlap-of-collectives-with-tensor-and-pipeline-parallelism) | Fine-Grained Overlap of Collectives with Tensor and Pipeline Parallelism | Computer Science | 5/5 | **3.45** | Near-term |
| 18 | [CS-024](disciplines/computer-science.md#cs-024--wafer-scale-and-3d-stacked-thermal-aware-interconnect-topology--routing) | Wafer-Scale and 3D-Stacked Thermal-Aware Interconnect Topology & Routing | Computer Science | 5/5 | **3.30** | Medium-term |
| 19 | [CS-002](disciplines/computer-science.md#cs-002--matrix-multiplication-exponent-omega-convergence-toward-2) | Matrix Multiplication Exponent ($\omega$) Convergence Toward 2 | Computer Science | 5/5 | **3.30** | Long-term |
| 20 | [MATH-033](disciplines/mathematics.md#math-033--exact-tensor-rank-and-border-rank-complexity-for-structured-multi-linear-operations) | Exact Tensor Rank and Border Rank Complexity for Structured Multi-Linear Operations | Mathematics | 5/5 | **3.25** | Long-term |
| 21 | [MAT-007](disciplines/materials-science.md#mat-007--copper-resistivity-collapse--electromigration-at-sub-10nm-beol-interconnect-pitches) | Copper Resistivity Collapse & Electromigration at Sub-10nm BEOL Interconnect Pitches | Materials Science | 4.5/5 | **4.35** | 2–5 years |
| 22 | [MAT-012](disciplines/materials-science.md#mat-012--high-aspect-ratio-501-mim-capacitor-dielectric-tunneling-leakage--pillar-collapse-in-hbmdram) | High-Aspect-Ratio (>50:1) MIM Capacitor Dielectric Tunneling Leakage & Pillar Collapse in HBM/DRAM | Materials Science | 4.5/5 | **4.30** | 2–5 years |
| 23 | [MAT-009](disciplines/materials-science.md#mat-009--cu-cu-hybrid-bonding-void-formation-cmp-dishing--warpage-at-sub-micron-pitches) | Cu-Cu Hybrid Bonding Void Formation, CMP Dishing & Warpage at Sub-Micron Pitches | Materials Science | 4.5/5 | **4.28** | 2–4 years |
| 24 | [MAT-013](disciplines/materials-science.md#mat-013--capacitorless-4f2-2t0c-3d-dram-integration-using-vertical-channel-igzo-thin-film-transistors) | Capacitorless $4F^2$ 2T0C 3D DRAM Integration Using Vertical-Channel IGZO Thin-Film Transistors | Materials Science | 4.5/5 | **4.25** | 3–6 years |
| 25 | [RM-024](disciplines/cross-disciplinary.md#rm-024--amortized-sequential-bayesian-optimal-experimental-design-for-real-time-adaptive-science) | Amortized Sequential Bayesian Optimal Experimental Design for Real-Time Adaptive Science | Cross-Disciplinary | 4.5/5 | **4.23** | 2027–2029 |

---

## 16. Top 25 Energy Efficiency Problems

Ranked strictly by `(Energy, Priority Score, Core Sum, ID)`; ties on every listed key are broken by ID in **descending** order (the higher ID ranks first). Centered on breaking the 35:1 communication-vs-compute energy asymmetry, thermodynamic/reversible computing, optical neural networks, sub-10nm interconnect resistivity, and solid-state energy storage.

| Rank | ID | Problem | Discipline | Energy | Priority Score | Timeline |
|---:|---|---|---|---:|---:|---|
| 1 | [CS-021](disciplines/computer-science.md#cs-021--breaking-the-ai-memory-wall-compute-to-bandwidth-divergence) | Breaking the AI Memory Wall (Compute-to-Bandwidth Divergence) | Computer Science | 5/5 | **4.40** | Medium-term |
| 2 | [CS-033](disciplines/computer-science.md#cs-033--kv-cache-and-memory-bandwidth-limits-in-long-context-autoregressive-inference) | KV-Cache and Memory-Bandwidth Limits in Long-Context Autoregressive Inference | Computer Science | 5/5 | **4.25** | Near-term |
| 3 | [RM-020](disciplines/cross-disciplinary.md#rm-020--monolithic-3d-integration-of-carbon-nanotube-logic--memristive-memory-for-sub-nanometer-interlayer-ai-hardware) | Monolithic 3D Integration of Carbon Nanotube Logic & Memristive Memory for Sub-Nanometer Interlayer AI Hardware | Cross-Disciplinary | 5/5 | **4.20** | 2027–2031 |
| 4 | [RM-006](disciplines/cross-disciplinary.md#rm-006--scalable-end-to-end-in-situ--fully-forward-optical-training-for-photonic-neural-networks) | Scalable End-to-End In-Situ & Fully-Forward Optical Training for Photonic Neural Networks | Cross-Disciplinary | 5/5 | **4.15** | 2027–2031 |
| 5 | [RM-005](disciplines/cross-disciplinary.md#rm-005--continuous-variable-thermodynamic-computing-for-native-probabilistic-ai--linear-algebra) | Continuous-Variable Thermodynamic Computing for Native Probabilistic AI & Linear Algebra | Cross-Disciplinary | 5/5 | **4.15** | 2027–2031 |
| 6 | [NEURO-017](disciplines/neuroscience.md#neuro-017--metabolic-constraints-communication-vs-computation-costs-and-20w-brain-efficiency) | Metabolic Constraints, Communication-vs-Computation Costs, and ~20W Brain Efficiency | Neuroscience | 5/5 | **4.06** | 3–7 years |
| 7 | [CS-032](disciplines/computer-science.md#cs-032--adaptive-computation-latent-reasoning-and-learned-halting-criteria) | Adaptive Computation, Latent Reasoning, and Learned Halting Criteria | Computer Science | 5/5 | **4.05** | Near-term |
| 8 | [PHY-015](disciplines/physics.md#phy-015--bridging-the-106times-energy-gap-between-practical-cmos-switching-and-the-landauer-bound) | Bridging the $10^6\times$ Energy Gap Between Practical CMOS Switching and the Landauer Bound | Physics | 5/5 | **4.05** | 2027–2035 |
| 9 | [RM-016](disciplines/cross-disciplinary.md#rm-016--algorithmhardware-co-design-of-volatile-memristive-spiking-neurons--temporal-coding) | Algorithm–Hardware Co-Design of Volatile Memristive Spiking Neurons & Temporal Coding | Cross-Disciplinary | 5/5 | **3.98** | 2027–2031 |
| 10 | [CS-028](disciplines/computer-science.md#cs-028--multi-level-superoptimization-and-equivalence-checking-for-heterogeneous-ai-accelerators) | Multi-Level Superoptimization and Equivalence Checking for Heterogeneous AI Accelerators | Computer Science | 5/5 | **3.90** | Near-term |
| 11 | [CS-034](disciplines/computer-science.md#cs-034--theoretical-limits-of-sub-4-bit-and-158-bit-quantization--compression) | Theoretical Limits of Sub-4-Bit and 1.58-Bit Quantization & Compression | Computer Science | 5/5 | **3.80** | Near-term |
| 12 | [RM-007](disciplines/cross-disciplinary.md#rm-007--adiabatic--reversible-logic-architectures-approaching-the-landauer-limit-for-ai-inference-and-training) | Adiabatic & Reversible Logic Architectures Approaching the Landauer Limit for AI Inference and Training | Cross-Disciplinary | 5/5 | **3.65** | 2028–2035 |
| 13 | [MAT-024](disciplines/materials-science.md#mat-024--high-angle-grain-boundary-critical-current-j_c-collapse-in-rebco-high-t_c-superconducting-tapes) | High-Angle Grain-Boundary Critical Current ($J_c$) Collapse in REBCO High-$T_c$ Superconducting Tapes | Materials Science | 5/5 | **3.63** | 3–7 years |
| 14 | [MAT-029](disciplines/materials-science.md#mat-029--high-voltage-structural-degradation--lattice-breathing-in-cobalt-free-sodium-ion-cathodes-for-ai-grid-storage) | High-Voltage Structural Degradation & Lattice Breathing in Cobalt-Free Sodium-Ion Cathodes for AI Grid Storage | Materials Science | 5/5 | **3.63** | 2–5 years |
| 15 | [CS-022](disciplines/computer-science.md#cs-022--programming-models-and-compilers-for-near-memory-and-processing-in-memory-pim) | Programming Models and Compilers for Near-Memory and Processing-in-Memory (PIM) | Computer Science | 5/5 | **3.60** | Medium-term |
| 16 | [MAT-025](disciplines/materials-science.md#mat-025--ambient-pressure-high-t_c--room-temperature-superconductor-stabilization-beyond-cuprates--high-pressure-hydrides) | Ambient-Pressure High-$T_c$ / Room-Temperature Superconductor Stabilization Beyond Cuprates & High-Pressure Hydrides | Materials Science | 5/5 | **3.53** | 10+ years |
| 17 | [CS-044](disciplines/computer-science.md#cs-044--neuromorphic-event-driven-algorithms-and-local-credit-assignment-beyond-bptt) | Neuromorphic Event-Driven Algorithms and Local Credit Assignment Beyond BPTT | Computer Science | 5/5 | **3.50** | Long-term |
| 18 | [MAT-030](disciplines/materials-science.md#mat-030--active-species-crossover--membrane-selectivity-conductivity-trade-off-in-organic-redox-flow-batteries) | Active-Species Crossover & Membrane Selectivity-Conductivity Trade-Off in Organic Redox Flow Batteries | Materials Science | 5/5 | **3.43** | 4–8 years |
| 19 | [PHY-034](disciplines/physics.md#phy-034--multi-scale-gyrokinetic-turbulence-modeling-from-ion-to-electron-scales-in-burning-fusion-plasmas) | Multi-Scale Gyrokinetic Turbulence Modeling from Ion to Electron Scales in Burning Fusion Plasmas | Physics | 4.75/5 | **3.75** | 2027–2033 |
| 20 | [PHY-016](disciplines/physics.md#phy-016--physical-implementation-and-adiabatic-dissipation-limits-of-generalized-reversible-computing) | Physical Implementation and Adiabatic Dissipation Limits of Generalized Reversible Computing | Physics | 4.75/5 | **3.63** | 2029–2036 |
| 21 | [MAT-007](disciplines/materials-science.md#mat-007--copper-resistivity-collapse--electromigration-at-sub-10nm-beol-interconnect-pitches) | Copper Resistivity Collapse & Electromigration at Sub-10nm BEOL Interconnect Pitches | Materials Science | 4.5/5 | **4.35** | 2–5 years |
| 22 | [MAT-012](disciplines/materials-science.md#mat-012--high-aspect-ratio-501-mim-capacitor-dielectric-tunneling-leakage--pillar-collapse-in-hbmdram) | High-Aspect-Ratio (>50:1) MIM Capacitor Dielectric Tunneling Leakage & Pillar Collapse in HBM/DRAM | Materials Science | 4.5/5 | **4.30** | 2–5 years |
| 23 | [MAT-013](disciplines/materials-science.md#mat-013--capacitorless-4f2-2t0c-3d-dram-integration-using-vertical-channel-igzo-thin-film-transistors) | Capacitorless $4F^2$ 2T0C 3D DRAM Integration Using Vertical-Channel IGZO Thin-Film Transistors | Materials Science | 4.5/5 | **4.25** | 3–6 years |
| 24 | [MAT-020](disciplines/materials-science.md#mat-020--heterogeneous-cmos-integration--bias-drift-in-thin-film-lithium-niobate-tfln-modulators) | Heterogeneous CMOS Integration & Bias Drift in Thin-Film Lithium Niobate (TFLN) Modulators | Materials Science | 4.5/5 | **4.18** | 2–5 years |
| 25 | [RM-003](disciplines/cross-disciplinary.md#rm-003--reinforcement-learning-discovery-of-subquadratic--hardware-optimal-tensor-decomposition-algorithms) | Reinforcement-Learning Discovery of Subquadratic & Hardware-Optimal Tensor Decomposition Algorithms | Cross-Disciplinary | 4.5/5 | **4.15** | 2027–2030 |

---

## 17. Top 25 Autonomy Problems

Ranked strictly by `(Auto, Priority Score, Core Sum, ID)`; ties on every listed key are broken by ID in **descending** order (the higher ID ranks first). Focuses on long-horizon credit assignment, verifiable formal safety, continual adaptation, distribution-free uncertainty quantification, and closed-loop autonomous laboratories.

| Rank | ID | Problem | Discipline | Auto | Priority Score | Timeline |
|---:|---|---|---|---:|---:|---|
| 1 | [CS-031](disciplines/computer-science.md#cs-031--test-time-compute-scaling-laws-and-compute-optimal-dynamic-allocation) | Test-Time Compute Scaling Laws and Compute-Optimal Dynamic Allocation | Computer Science | 5/5 | **4.60** | Near-term |
| 2 | [CS-008](disciplines/computer-science.md#cs-008--subquadratic-sequence-modeling-expressiveness-vs-state-tracking-mathsftc0-ceiling) | Subquadratic Sequence Modeling Expressiveness vs. State-Tracking ($\mathsf{TC}^0$ Ceiling) | Computer Science | 5/5 | **4.50** | Near-term |
| 3 | [MAT-035](disciplines/materials-science.md#mat-035--the-characterization--processing-structure-property-bottleneck-in-autonomous-self-driving-laboratories-sdls) | The Characterization & Processing-Structure-Property Bottleneck in Autonomous Self-Driving Laboratories (SDLs) | Materials Science | 5/5 | **4.23** | 3–6 years |
| 4 | [RM-023](disciplines/cross-disciplinary.md#rm-023--open-ended-autonomous-computational-research-loops--automated-scientific-peer-review) | Open-Ended Autonomous Computational Research Loops & Automated Scientific Peer Review | Cross-Disciplinary | 5/5 | **4.05** | 2027–2029 |
| 5 | [CS-038](disciplines/computer-science.md#cs-038--catastrophic-forgetting-and-loss-of-plasticity-in-deep-continual-learning) | Catastrophic Forgetting and Loss of Plasticity in Deep Continual Learning | Computer Science | 5/5 | **3.95** | Medium-term |
| 6 | [CS-045](disciplines/computer-science.md#cs-045--sample-efficient-out-of-distribution-generalization-and-compositional-extrapolation) | Sample-Efficient Out-of-Distribution Generalization and Compositional Extrapolation | Computer Science | 5/5 | **3.85** | Medium-term |
| 7 | [CS-039](disciplines/computer-science.md#cs-039--grounded-causal-representation-learning-and-identifiability-in-world-models) | Grounded Causal Representation Learning and Identifiability in World Models | Computer Science | 5/5 | **3.80** | Medium-term |
| 8 | [MATH-045](disciplines/mathematics.md#math-045--distribution-free-uncertainty-quantification-under-arbitrary-covariate-label-and-feedback-shifts) | Distribution-Free Uncertainty Quantification Under Arbitrary Covariate, Label, and Feedback Shifts | Mathematics | 5/5 | **3.80** | Near-term |
| 9 | [CS-040](disciplines/computer-science.md#cs-040--long-horizon-hierarchical-planning-subgoal-discovery-and-credit-assignment) | Long-Horizon Hierarchical Planning, Subgoal Discovery, and Credit Assignment | Computer Science | 5/5 | **3.70** | Medium-term |
| 10 | [CS-014](disciplines/computer-science.md#cs-014--online-learning-with-delayed-bandit-and-non-stationary-feedback-regret-bounds) | Online Learning with Delayed, Bandit, and Non-Stationary Feedback Regret Bounds | Computer Science | 5/5 | **3.60** | Near-term |
| 11 | [CS-043](disciplines/computer-science.md#cs-043--scalable-oversight-and-alignment-verification-beyond-human-evaluation-capacity) | Scalable Oversight and Alignment Verification Beyond Human Evaluation Capacity | Computer Science | 5/5 | **3.55** | Medium-term |
| 12 | [CS-041](disciplines/computer-science.md#cs-041--multi-agent-coordination-and-ppad-hardness-of-equilibrium-computation) | Multi-Agent Coordination and PPAD Hardness of Equilibrium Computation | Computer Science | 5/5 | **3.45** | Medium-term |
| 13 | [CS-027](disciplines/computer-science.md#cs-027--scalable-formal-verification-of-large-neural-networks-and-learned-controllers) | Scalable Formal Verification of Large Neural Networks and Learned Controllers | Computer Science | 5/5 | **3.20** | Medium-term |
| 14 | [PHY-035](disciplines/physics.md#phy-035--real-time-prediction-and-suppression-of-edge-localized-modes-elms-and-tokamak-disruptions) | Real-Time Prediction and Suppression of Edge-Localized Modes (ELMs) and Tokamak Disruptions | Physics | 4.75/5 | **3.95** | 2027–2030 |
| 15 | [MAT-007](disciplines/materials-science.md#mat-007--copper-resistivity-collapse--electromigration-at-sub-10nm-beol-interconnect-pitches) | Copper Resistivity Collapse & Electromigration at Sub-10nm BEOL Interconnect Pitches | Materials Science | 4.5/5 | **4.35** | 2–5 years |
| 16 | [MAT-012](disciplines/materials-science.md#mat-012--high-aspect-ratio-501-mim-capacitor-dielectric-tunneling-leakage--pillar-collapse-in-hbmdram) | High-Aspect-Ratio (>50:1) MIM Capacitor Dielectric Tunneling Leakage & Pillar Collapse in HBM/DRAM | Materials Science | 4.5/5 | **4.30** | 2–5 years |
| 17 | [MAT-034](disciplines/materials-science.md#mat-034--the-synthesizability--kinetic-stability-gap-in-ai-driven-generative-materials-discovery-gnome--mattergen) | The Synthesizability & Kinetic Stability Gap in AI-Driven Generative Materials Discovery (GNoME / MatterGen) | Materials Science | 4.5/5 | **4.28** | 3–6 years |
| 18 | [MAT-009](disciplines/materials-science.md#mat-009--cu-cu-hybrid-bonding-void-formation-cmp-dishing--warpage-at-sub-micron-pitches) | Cu-Cu Hybrid Bonding Void Formation, CMP Dishing & Warpage at Sub-Micron Pitches | Materials Science | 4.5/5 | **4.28** | 2–4 years |
| 19 | [RM-024](disciplines/cross-disciplinary.md#rm-024--amortized-sequential-bayesian-optimal-experimental-design-for-real-time-adaptive-science) | Amortized Sequential Bayesian Optimal Experimental Design for Real-Time Adaptive Science | Cross-Disciplinary | 4.5/5 | **4.23** | 2027–2029 |
| 20 | [MAT-031](disciplines/materials-science.md#mat-031--parasitic-nucleation--selectivity-breakdown-in-sub-5nm-area-selective-atomic-layer-deposition-as-ald) | Parasitic Nucleation & Selectivity Breakdown in Sub-5nm Area-Selective Atomic Layer Deposition (AS-ALD) | Materials Science | 4.5/5 | **4.15** | 2–5 years |
| 21 | [MAT-008](disciplines/materials-science.md#mat-008--subtractive-etch--airgap-dielectric-reliability-for-ruthenium-ru-and-molybdenum-mo-interconnects) | Subtractive Etch & Airgap Dielectric Reliability for Ruthenium (Ru) and Molybdenum (Mo) Interconnects | Materials Science | 4.5/5 | **4.15** | 1–3 years |
| 22 | [RM-018](disciplines/cross-disciplinary.md#rm-018--bridging-computational-crystal-stability-prediction-and-physical-synthesizability-in-closed-loop-self-driving-labs) | Bridging Computational Crystal Stability Prediction and Physical Synthesizability in Closed-Loop Self-Driving Labs | Cross-Disciplinary | 4.5/5 | **4.13** | 2027–2029 |
| 23 | [MAT-033](disciplines/materials-science.md#mat-033--isotropic-infinite-selectivity-damage-free-atomic-layer-etching-ale-for-cfets--500-layer-3d-nand) | Isotropic, Infinite-Selectivity, Damage-Free Atomic Layer Etching (ALE) for CFETs & 500-Layer 3D NAND | Materials Science | 4.5/5 | **4.05** | 2–5 years |
| 24 | [RM-001](disciplines/cross-disciplinary.md#rm-001--automated-informal-to-formal-mathematical-conjecture--proof-synthesis-at-research-scale) | Automated Informal-to-Formal Mathematical Conjecture & Proof Synthesis at Research Scale | Cross-Disciplinary | 4.5/5 | **4.05** | 2027–2030 |
| 25 | [MAT-022](disciplines/materials-science.md#mat-022--anneal-free-low-temperature-le-270circtextc-beol-deposition-of-ultra-low-loss-stoichiometric-textsi_3textn_4-waveguides) | Anneal-Free, Low-Temperature ($\le 270^\circ\text{C}$) BEOL Deposition of Ultra-Low-Loss Stoichiometric $\text{Si}_3\text{N}_4$ Waveguides | Materials Science | 4.5/5 | **4.00** | 2–4 years |

---

## 18. Top 25 Scientific Discovery Problems

Ranked strictly by `(Sci, Priority Score, Core Sum, ID)`; ties on every listed key are broken by ID in **descending** order (the higher ID ranks first). Led by universal ML interatomic potentials, closed-loop self-driving labs, symbolic/causal law discovery, neural PDE/quantum-state solvers, and research-scale autoformalization.

| Rank | ID | Problem | Discipline | Sci | Priority Score | Timeline |
|---:|---|---|---|---:|---:|---|
| 1 | [CS-037](disciplines/computer-science.md#cs-037--ai-driven-algorithm-and-kernel-discovery-self-improving-code-evolution) | AI-Driven Algorithm and Kernel Discovery (Self-Improving Code Evolution) | Computer Science | 5/5 | **4.50** | Near-term |
| 2 | [MAT-034](disciplines/materials-science.md#mat-034--the-synthesizability--kinetic-stability-gap-in-ai-driven-generative-materials-discovery-gnome--mattergen) | The Synthesizability & Kinetic Stability Gap in AI-Driven Generative Materials Discovery (GNoME / MatterGen) | Materials Science | 5/5 | **4.28** | 3–6 years |
| 3 | [RM-011](disciplines/cross-disciplinary.md#rm-011--universal-higher-order-equivariant-machine-learning-interatomic-potentials-across-the-periodic-table) | Universal Higher-Order Equivariant Machine Learning Interatomic Potentials Across the Periodic Table | Cross-Disciplinary | 5/5 | **4.23** | 2027–2028 |
| 4 | [MAT-035](disciplines/materials-science.md#mat-035--the-characterization--processing-structure-property-bottleneck-in-autonomous-self-driving-laboratories-sdls) | The Characterization & Processing-Structure-Property Bottleneck in Autonomous Self-Driving Laboratories (SDLs) | Materials Science | 5/5 | **4.23** | 3–6 years |
| 5 | [RM-025](disciplines/cross-disciplinary.md#rm-025--symmetry-preserving-symbolic-regression--causal-law-discovery-from-high-dimensional-physical-data) | Symmetry-Preserving Symbolic Regression & Causal Law Discovery from High-Dimensional Physical Data | Cross-Disciplinary | 5/5 | **4.23** | 2027–2031 |
| 6 | [RM-019](disciplines/cross-disciplinary.md#rm-019--multi-objective-equivariant-diffusion-models-for-inverse-design-of-energy--quantum-materials) | Multi-Objective Equivariant Diffusion Models for Inverse Design of Energy & Quantum Materials | Cross-Disciplinary | 5/5 | **4.15** | 2027–2029 |
| 7 | [RM-018](disciplines/cross-disciplinary.md#rm-018--bridging-computational-crystal-stability-prediction-and-physical-synthesizability-in-closed-loop-self-driving-labs) | Bridging Computational Crystal Stability Prediction and Physical Synthesizability in Closed-Loop Self-Driving Labs | Cross-Disciplinary | 5/5 | **4.13** | 2027–2029 |
| 8 | [MATH-041](disciplines/mathematics.md#math-041--automated-translation-between-informal-mathematics-and-dependent-type-theory-autoformalization) | Automated Translation Between Informal Mathematics and Dependent Type Theory (Autoformalization) | Mathematics | 5/5 | **4.00** | Near-term |
| 9 | [CS-026](disciplines/computer-science.md#cs-026--neural-symbolic-automated-theorem-proving-at-research-mathematics-scale) | Neural-Symbolic Automated Theorem Proving at Research-Mathematics Scale | Computer Science | 5/5 | **4.00** | Near-term |
| 10 | [RM-022](disciplines/cross-disciplinary.md#rm-022--safe-closed-loop-llm-agents-for-autonomous-wet-lab-experimental-planning--execution) | Safe, Closed-Loop LLM Agents for Autonomous Wet-Lab Experimental Planning & Execution | Cross-Disciplinary | 5/5 | **3.98** | 2027–2029 |
| 11 | [MATH-026](disciplines/mathematics.md#math-026--mathematical-guarantees-for-data-driven-turbulence-closure-models-under-galilean-invariance-and-realizability) | Mathematical Guarantees for Data-Driven Turbulence Closure Models Under Galilean Invariance and Realizability | Mathematics | 5/5 | **3.95** | 4–8 years |
| 12 | [RM-010](disciplines/cross-disciplinary.md#rm-010--first-principles-neural-quantum-states-for-strongly-correlated-fermionic-systems--excited-states) | First-Principles Neural Quantum States for Strongly Correlated Fermionic Systems & Excited States | Cross-Disciplinary | 5/5 | **3.90** | 2027–2031 |
| 13 | [CS-039](disciplines/computer-science.md#cs-039--grounded-causal-representation-learning-and-identifiability-in-world-models) | Grounded Causal Representation Learning and Identifiability in World Models | Computer Science | 5/5 | **3.80** | Medium-term |
| 14 | [MATH-034](disciplines/mathematics.md#math-034--singular-learning-theory-exact-computation-of-the-real-log-canonical-threshold-rlct-in-deep-architectures) | Singular Learning Theory: Exact Computation of the Real Log Canonical Threshold (RLCT) in Deep Architectures | Mathematics | 5/5 | **3.65** | Near-term |
| 15 | [MATH-031](disciplines/mathematics.md#math-031--universal-approximation-vs-sample-complexity-trade-offs-in-group-equivariant-neural-networks) | Universal Approximation vs. Sample Complexity Trade-Offs in Group-Equivariant Neural Networks | Mathematics | 5/5 | **3.55** | Near-term |
| 16 | [MAT-025](disciplines/materials-science.md#mat-025--ambient-pressure-high-t_c--room-temperature-superconductor-stabilization-beyond-cuprates--high-pressure-hydrides) | Ambient-Pressure High-$T_c$ / Room-Temperature Superconductor Stabilization Beyond Cuprates & High-Pressure Hydrides | Materials Science | 5/5 | **3.53** | 10+ years |
| 17 | [NEURO-034](disciplines/neuroscience.md#neuro-034--neural-foundation-models-and-cross-species-single-spike-population-decoding) | Neural Foundation Models and Cross-Species, Single-Spike Population Decoding | Neuroscience | 4.75/5 | **3.98** | 2–4 years |
| 18 | [RM-024](disciplines/cross-disciplinary.md#rm-024--amortized-sequential-bayesian-optimal-experimental-design-for-real-time-adaptive-science) | Amortized Sequential Bayesian Optimal Experimental Design for Real-Time Adaptive Science | Cross-Disciplinary | 4.5/5 | **4.23** | 2027–2029 |
| 19 | [PHY-001](disciplines/physics.md#phy-001--real-time-fault-tolerant-decoding-of-high-rate-qldpc-codes-under-circuit-level-noise) | Real-Time Fault-Tolerant Decoding of High-Rate qLDPC Codes Under Circuit-Level Noise | Physics | 4.5/5 | **4.13** | 2027–2032 |
| 20 | [RM-023](disciplines/cross-disciplinary.md#rm-023--open-ended-autonomous-computational-research-loops--automated-scientific-peer-review) | Open-Ended Autonomous Computational Research Loops & Automated Scientific Peer Review | Cross-Disciplinary | 4.5/5 | **4.05** | 2027–2029 |
| 21 | [RM-001](disciplines/cross-disciplinary.md#rm-001--automated-informal-to-formal-mathematical-conjecture--proof-synthesis-at-research-scale) | Automated Informal-to-Formal Mathematical Conjecture & Proof Synthesis at Research Scale | Cross-Disciplinary | 4.5/5 | **4.05** | 2027–2030 |
| 22 | [RM-009](disciplines/cross-disciplinary.md#rm-009--resolution-invariant-neural-operators--physics-informed-solvers-for-multi-scale-pdes) | Resolution-Invariant Neural Operators & Physics-Informed Solvers for Multi-Scale PDEs | Cross-Disciplinary | 4.5/5 | **4.03** | 2027–2029 |
| 23 | [RM-002](disciplines/cross-disciplinary.md#rm-002--llm-driven-evolutionary-program-search-for-open-combinatorial--extremal-bounds) | LLM-Driven Evolutionary Program Search for Open Combinatorial & Extremal Bounds | Cross-Disciplinary | 4.5/5 | **3.98** | 2027–2029 |
| 24 | [MATH-023](disciplines/mathematics.md#math-023--quantitative-sample-and-approximation-complexity-for-nonlinear-neural-operators-on-chaotic-pdes) | Quantitative Sample and Approximation Complexity for Nonlinear Neural Operators on Chaotic PDEs | Mathematics | 4.5/5 | **3.95** | 3–6 years |
| 25 | [RM-015](disciplines/cross-disciplinary.md#rm-015--dendritic-burst-dependent-plasticity--multiplexed-credit-assignment-in-hierarchical-spiking-circuits) | Dendritic Burst-Dependent Plasticity & Multiplexed Credit Assignment in Hierarchical Spiking Circuits | Cross-Disciplinary | 4.5/5 | **3.93** | 2027–2032 |

---

## 19. Top 25 Recursive Multipliers

Ranked strictly by `(Priority Score, Core Sum, High-Dim Count, ID)`; ties on every listed key are broken by ID in **descending** order (the higher ID ranks first). The **Core Breadth** column reports how many of the five core impact dimensions (`Cap, Comp, Energy, Sci, Auto`) score $\ge 4.0/5$ alongside their sum out of 25.

| Rank | ID | Problem | Discipline | Core Breadth | Priority Score | Timeline |
|---:|---|---|---|---:|---:|---|
| 1 | [CS-031](disciplines/computer-science.md#cs-031--test-time-compute-scaling-laws-and-compute-optimal-dynamic-allocation) | Test-Time Compute Scaling Laws and Compute-Optimal Dynamic Allocation | Computer Science | 5/5 (23.0/25) | **4.60** | Near-term |
| 2 | [CS-037](disciplines/computer-science.md#cs-037--ai-driven-algorithm-and-kernel-discovery-self-improving-code-evolution) | AI-Driven Algorithm and Kernel Discovery (Self-Improving Code Evolution) | Computer Science | 5/5 (23.0/25) | **4.50** | Near-term |
| 3 | [CS-008](disciplines/computer-science.md#cs-008--subquadratic-sequence-modeling-expressiveness-vs-state-tracking-mathsftc0-ceiling) | Subquadratic Sequence Modeling Expressiveness vs. State-Tracking ($\mathsf{TC}^0$ Ceiling) | Computer Science | 5/5 (23.0/25) | **4.50** | Near-term |
| 4 | [CS-021](disciplines/computer-science.md#cs-021--breaking-the-ai-memory-wall-compute-to-bandwidth-divergence) | Breaking the AI Memory Wall (Compute-to-Bandwidth Divergence) | Computer Science | 5/5 (23.0/25) | **4.40** | Medium-term |
| 5 | [MAT-007](disciplines/materials-science.md#mat-007--copper-resistivity-collapse--electromigration-at-sub-10nm-beol-interconnect-pitches) | Copper Resistivity Collapse & Electromigration at Sub-10nm BEOL Interconnect Pitches | Materials Science | 4/5 (21.5/25) | **4.35** | 2–5 years |
| 6 | [MAT-012](disciplines/materials-science.md#mat-012--high-aspect-ratio-501-mim-capacitor-dielectric-tunneling-leakage--pillar-collapse-in-hbmdram) | High-Aspect-Ratio (>50:1) MIM Capacitor Dielectric Tunneling Leakage & Pillar Collapse in HBM/DRAM | Materials Science | 4/5 (21.5/25) | **4.30** | 2–5 years |
| 7 | [MAT-034](disciplines/materials-science.md#mat-034--the-synthesizability--kinetic-stability-gap-in-ai-driven-generative-materials-discovery-gnome--mattergen) | The Synthesizability & Kinetic Stability Gap in AI-Driven Generative Materials Discovery (GNoME / MatterGen) | Materials Science | 5/5 (21.5/25) | **4.28** | 3–6 years |
| 8 | [MAT-009](disciplines/materials-science.md#mat-009--cu-cu-hybrid-bonding-void-formation-cmp-dishing--warpage-at-sub-micron-pitches) | Cu-Cu Hybrid Bonding Void Formation, CMP Dishing & Warpage at Sub-Micron Pitches | Materials Science | 4/5 (21.0/25) | **4.28** | 2–4 years |
| 9 | [MAT-013](disciplines/materials-science.md#mat-013--capacitorless-4f2-2t0c-3d-dram-integration-using-vertical-channel-igzo-thin-film-transistors) | Capacitorless $4F^2$ 2T0C 3D DRAM Integration Using Vertical-Channel IGZO Thin-Film Transistors | Materials Science | 5/5 (21.5/25) | **4.25** | 3–6 years |
| 10 | [CS-033](disciplines/computer-science.md#cs-033--kv-cache-and-memory-bandwidth-limits-in-long-context-autoregressive-inference) | KV-Cache and Memory-Bandwidth Limits in Long-Context Autoregressive Inference | Computer Science | 4/5 (21.0/25) | **4.25** | Near-term |
| 11 | [RM-024](disciplines/cross-disciplinary.md#rm-024--amortized-sequential-bayesian-optimal-experimental-design-for-real-time-adaptive-science) | Amortized Sequential Bayesian Optimal Experimental Design for Real-Time Adaptive Science | Cross-Disciplinary | 5/5 (21.5/25) | **4.23** | 2027–2029 |
| 12 | [RM-011](disciplines/cross-disciplinary.md#rm-011--universal-higher-order-equivariant-machine-learning-interatomic-potentials-across-the-periodic-table) | Universal Higher-Order Equivariant Machine Learning Interatomic Potentials Across the Periodic Table | Cross-Disciplinary | 5/5 (21.5/25) | **4.23** | 2027–2028 |
| 13 | [MAT-035](disciplines/materials-science.md#mat-035--the-characterization--processing-structure-property-bottleneck-in-autonomous-self-driving-laboratories-sdls) | The Characterization & Processing-Structure-Property Bottleneck in Autonomous Self-Driving Laboratories (SDLs) | Materials Science | 4/5 (21.5/25) | **4.23** | 3–6 years |
| 14 | [RM-025](disciplines/cross-disciplinary.md#rm-025--symmetry-preserving-symbolic-regression--causal-law-discovery-from-high-dimensional-physical-data) | Symmetry-Preserving Symbolic Regression & Causal Law Discovery from High-Dimensional Physical Data | Cross-Disciplinary | 4/5 (21.0/25) | **4.23** | 2027–2031 |
| 15 | [CS-003](disciplines/computer-science.md#cs-003--fine-grained-complexity-seth-and-subquadratic-attention-limits) | Fine-Grained Complexity (SETH) and Subquadratic Attention Limits | Computer Science | 4/5 (21.0/25) | **4.20** | Near-term |
| 16 | [RM-020](disciplines/cross-disciplinary.md#rm-020--monolithic-3d-integration-of-carbon-nanotube-logic--memristive-memory-for-sub-nanometer-interlayer-ai-hardware) | Monolithic 3D Integration of Carbon Nanotube Logic & Memristive Memory for Sub-Nanometer Interlayer AI Hardware | Cross-Disciplinary | 3/5 (21.0/25) | **4.20** | 2027–2031 |
| 17 | [MAT-002](disciplines/materials-science.md#mat-002--contact-resistance--fermi-level-pinning-at-2d-semiconductor--metal-interfaces) | Contact Resistance & Fermi-Level Pinning at 2D Semiconductor / Metal Interfaces | Materials Science | 5/5 (21.0/25) | **4.18** | 2–5 years |
| 18 | [MAT-001](disciplines/materials-science.md#mat-001--wafer-scale-defect-free-single-crystal-growth-of-2d-transition-metal-dichalcogenides-tmds) | Wafer-Scale Defect-Free Single-Crystal Growth of 2D Transition Metal Dichalcogenides (TMDs) | Materials Science | 5/5 (21.0/25) | **4.18** | 3–7 years |
| 19 | [MAT-020](disciplines/materials-science.md#mat-020--heterogeneous-cmos-integration--bias-drift-in-thin-film-lithium-niobate-tfln-modulators) | Heterogeneous CMOS Integration & Bias Drift in Thin-Film Lithium Niobate (TFLN) Modulators | Materials Science | 4/5 (21.0/25) | **4.18** | 2–5 years |
| 20 | [RM-019](disciplines/cross-disciplinary.md#rm-019--multi-objective-equivariant-diffusion-models-for-inverse-design-of-energy--quantum-materials) | Multi-Objective Equivariant Diffusion Models for Inverse Design of Energy & Quantum Materials | Cross-Disciplinary | 5/5 (21.0/25) | **4.15** | 2027–2029 |
| 21 | [MAT-031](disciplines/materials-science.md#mat-031--parasitic-nucleation--selectivity-breakdown-in-sub-5nm-area-selective-atomic-layer-deposition-as-ald) | Parasitic Nucleation & Selectivity Breakdown in Sub-5nm Area-Selective Atomic Layer Deposition (AS-ALD) | Materials Science | 5/5 (21.0/25) | **4.15** | 2–5 years |
| 22 | [RM-006](disciplines/cross-disciplinary.md#rm-006--scalable-end-to-end-in-situ--fully-forward-optical-training-for-photonic-neural-networks) | Scalable End-to-End In-Situ & Fully-Forward Optical Training for Photonic Neural Networks | Cross-Disciplinary | 4/5 (21.0/25) | **4.15** | 2027–2031 |
| 23 | [RM-005](disciplines/cross-disciplinary.md#rm-005--continuous-variable-thermodynamic-computing-for-native-probabilistic-ai--linear-algebra) | Continuous-Variable Thermodynamic Computing for Native Probabilistic AI & Linear Algebra | Cross-Disciplinary | 4/5 (21.0/25) | **4.15** | 2027–2031 |
| 24 | [RM-003](disciplines/cross-disciplinary.md#rm-003--reinforcement-learning-discovery-of-subquadratic--hardware-optimal-tensor-decomposition-algorithms) | Reinforcement-Learning Discovery of Subquadratic & Hardware-Optimal Tensor Decomposition Algorithms | Cross-Disciplinary | 4/5 (21.0/25) | **4.15** | 2027–2030 |
| 25 | [MAT-008](disciplines/materials-science.md#mat-008--subtractive-etch--airgap-dielectric-reliability-for-ruthenium-ru-and-molybdenum-mo-interconnects) | Subtractive Etch & Airgap Dielectric Reliability for Ruthenium (Ru) and Molybdenum (Mo) Interconnects | Materials Science | 4/5 (21.0/25) | **4.15** | 1–3 years |

---

## 20. Recursive Multiplier Feedback Loops

### Loop 1 — Algorithmic Acceleration
**Chain:** Better mathematics (`MATH-002`, `MATH-008`, `MATH-035`) $\rightarrow$ better optimization & sequence algorithms (`CS-008`, `CS-031`, `CS-037`) $\rightarrow$ lower computational complexity $\rightarrow$ faster iteration & more experiments $\rightarrow$ improved AI.
- **Existing Evidence:** Algorithmic progress (e.g., FlashAttention, Muon/SOAP preconditioning, test-time scaling) has historically rivaled hardware scaling in effective compute gains.
- **Speculative Steps:** Whether AI-driven algorithm discovery (`CS-037`, `RM-003`) can autonomously discover *practically* superior algorithms at frontier tensor sizes (note that even the recent late-2026 $\omega \le 9/4$ preprints remain purely asymptotic and await peer review; their Lean formalization covers only a narrower, division-free claim).
- **Bottlenecks:** Hardware-software co-design lag (irregular/sparse algorithms often underperform on dense systolic tensor cores).
- **Qualitative Timescale:** Near-term (2027–2028) for kernel/optimizer loops; Medium-term (2029–2032) for new architectural paradigms.
- **Operationalizing Breakthrough:** Verified self-improving compiler/kernel synthesis (`CS-028`, `CS-037`) coupled with tractable scaling-law theory (`MATH-002`).

### Loop 2 — Hardware Acceleration
**Chain:** Better materials (`MAT-001`, `MAT-007`, `MAT-013`, `RM-020`) $\rightarrow$ better processors, interconnects & 3D memory $\rightarrow$ higher compute density per watt $\rightarrow$ larger physics/materials simulations (`RM-011`) $\rightarrow$ better AI hardware design.
- **Existing Evidence:** AI-accelerated EDA and ML interatomic potentials (`RM-011`) are already deployed in industrial workflows.
- **Speculative Steps:** Autonomous discovery and *foundry-scale* qualification of entirely new semiconductor/memory materials within a single decade.
- **Bottlenecks:** The **synthesizability and characterization gap** (`MAT-034`, `MAT-035`) and multi-year fab qualification cycles.
- **Qualitative Timescale:** Medium-term (2029–2032) for packaging/interconnects (`MAT-009`, `MAT-010`); Medium-term (2029–2032) for 2D TMD wafer growth and monolithic 3D CNT/memristive prototypes (`MAT-001`, `RM-020`); Long-term (2033–2040) for their production-scale adoption.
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
**Chain:** Better physical computation (`PHY-015`, `PHY-017`, `RM-005`, `RM-006`) + cooling/storage (`MAT-026`, `MAT-028`) $\rightarrow$ lower joules per bit and higher grid capacity $\rightarrow$ more available compute $\rightarrow$ faster experimentation $\rightarrow$ improved algorithms and hardware.
- **Existing Evidence:** Optical interconnects, liquid cooling, and low-precision quantization (`CS-034`) already deliver substantial energy-per-token reductions.
- **Speculative Steps:** Sub-Landauer reversible CMOS or thermodynamic sampling units (`RM-005`, `RM-007`) displacing digital tensor cores for general-purpose AI.
- **Bottlenecks:** Analog noise accumulation, DAC/ADC conversion overhead in optical/memristive systems (`PHY-022`, `RM-006`), and thermal boundary resistance (`MAT-026`).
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
3. **The Expressivity–Efficiency Trade-Off:** `CS-003` (SETH attention lower bounds) and `CS-008` / `MATH-003` ($\mathsf{TC}^0$ upper-bound ceiling of fixed-depth transformers) force a choice between quadratic attention, state-tracking recurrences, or adaptive test-time compute (`CS-031`, `CS-032`).
4. **The Simulation-to-Synthesis Gap:** `RM-011` (universal MLIPs) and `RM-019` (inverse materials design) can propose millions of candidates, but `MAT-034` (kinetic synthesizability) and `MAT-035` (automated characterization) bottleneck physical realization.
5. **The Local Credit Assignment Gap:** `NEURO-001`, `NEURO-002`, `NEURO-003`, `RM-014`, and `RM-015` all converge on the same core question: can local, three-factor or burst-dependent learning rules match global backpropagation without weight transport or full-graph activation storage?

---

## 22. Research Timeline and Emerging Opportunities (2027–2040)

> **Scenario markers, not forecasts:** The dates, thresholds, and indicators below are editorial planning prompts. They are not community-agreed milestones, probability estimates, or validated predictions; interpret each against the named problem and relevant field benchmarks.

> **Methodological Note:** The horizons describe plausible timing for visible research progress, not dates for resolving the underlying scientific questions. Horizon assignments follow each dossier's `Timeline Outlook`; windows that began before 2027 have been clamped to start in 2027.

| Horizon | Representative Problems | Why Progress Is Expected & Key Evidence | Remaining Bottlenecks & Progress Indicators |
|---|---|---|---|
| **Near-Term (2027–2028)** | `CS-031`, `CS-033`, `CS-037`, `CS-008`, `CS-026`, `MATH-041`, `MATH-045`, `RM-001`, `RM-011`, `RM-024`, `MAT-009`, `NEURO-034` | Active RL/test-time scaling, Lean 4 `mathlib` growth, universal MLIP benchmarks, and 3D hybrid-bonding production ramps. | *Indicators:* Formalized graduate-level math proofs; sub-bit/KV-compressed inference without accuracy loss; >99% hybrid-bond yield at sub-micron pitch. |
| **Medium-Term (2029–2032)** | `CS-022`, `CS-038`, `MATH-002`, `MATH-035`, `PHY-001`, `PHY-018`, `MAT-001`, `MAT-013`, `MAT-020`, `MAT-035`, `RM-005`, `RM-006`, `RM-014`, `RM-018`, `RM-020` | Early fault-tolerant qLDPC prototypes (`Nature` 2024), 2D Czochralski wafer growth (`Nature Materials` 2025), optical/thermodynamic accelerators, and prototype-stage local-learning and monolithic 3D CNT/memristive hardware. | *Indicators:* Real-time <1 µs qLDPC decoding; foundry-compatible 2D TMD FET arrays; closed-loop A-Lab synthesis exceeding 80% target yield; local learning rules approaching backprop at mid scale; working monolithic 3D logic-on-memory test chips. |
| **Long-Term (2033–2040)** | `CS-002`, `MATH-022`, `PHY-009`, `PHY-016`, `MAT-005`, `MAT-025`, `NEURO-001`, `NEURO-032` | Requires multi-generation fab retooling (monolithic 3D CNT/2D), sub-Landauer reversible hardware, or whole-brain dynamic modeling. | *Indicators:* Local learning matching backprop at >10B-parameter scale; production-scale monolithic 3D logic-on-memory processors in commercial AI clusters. |
| **Fundamental Unknown** | `CS-001` (P vs NP), `CS-004` ($\text{ACC}^0$ circuit bounds), `MATH-040` (Frege/EF lower bounds), `MATH-044` (Tarski $\mathbb{R}_{\exp}$), `NEURO-035` (Consciousness) | Deep structural barriers (relativization, natural proofs, Schanuel's conjecture, hard problem of consciousness) with no known proof roadmap. | *Indicators:* Discovery of non-naturalizing proof techniques or new mathematical frameworks bypassing known barriers. |

---

## 23. Research Limitations and Uncertainty

1. **Incompleteness:** No finite catalogue of 220 problems can exhaust all open questions across six vast disciplines. Selection prioritized problems with identifiable, defensible links to computation, intelligence, energy, or scientific discovery.
2. **Preprint vs. Peer-Reviewed Uncertainty:** Several fast-moving 2026 results—most notably the August 2026 Dupont et al. $\omega < 2.371177$ preprint, the October 2026 $\omega < 2.37115924$ refinement, and the October 2026 OpenAI preprint claiming $\omega \le 9/4$ and the November 2026 follow-up claiming a matching lower bound for formal arithmetic circuits—have not yet completed comprehensive independent peer review.
3. **Editorial Scoring Subjectivity:** The Priority Score (`1.00–5.00`) reflects structured editorial judgment, not an empirical forecast. Different weights (e.g., prioritizing near-term energy over long-term capability) will shift rankings.
4. **Hardware–Algorithm Co-Evolution:** Future AI paradigms could bypass some bottlenecks listed here (e.g., if non-transformer architectures eliminate KV-cache limits) while exposing entirely new bottlenecks.

---

## 24. Selected References and Further Reading

Dossiers cite literature anchors with varying levels of detail; some references still need direct article, DOI, or repository links. The catalogue does not claim that every citation or scientific statement has been independently checked. The following cross-cutting sources are starting points for readers to verify key claims:

- **Algorithms & Complexity:** Alman et al. (SODA 2025, [arXiv:2404.16349](https://arxiv.org/abs/2404.16349)) & Dupont et al. ([arXiv:2608.16884](https://arxiv.org/abs/2608.16884)) on matrix multiplication, together with the OpenAI preprints (October 2 and November 24, 2026) claiming $\omega \le 9/4$ and a formal-circuit lower bound, and Pass (arXiv:2610.28627) on an elementary exposition of the upper bound (all unreviewed preprints); Alman & Song (NeurIPS 2023) on fine-grained attention complexity; Merrill & Sabharwal (TACL 2023 / ICLR 2024) on transformer $\mathsf{TC}^0$ upper bounds; Kwon et al. (SOSP 2023, [arXiv:2309.06180](https://arxiv.org/abs/2309.06180)) on PagedAttention.
- **Mathematics & Learning Theory:** Bartlett et al. (*PNAS* 2020) on benign overfitting; Watanabe (2009) & Lau et al. ([arXiv:2308.12108](https://arxiv.org/abs/2308.12108)) on Singular Learning Theory; Wu et al. (NeurIPS 2022, [arXiv:2205.12615](https://arxiv.org/abs/2205.12615)) on autoformalization; Bongers et al. (*Annals of Statistics* 2021, [arXiv:1611.06221](https://arxiv.org/abs/1611.06221)) on cyclic SCMs; Barber et al. (*Annals of Statistics* 2023, [arXiv:2202.13415](https://arxiv.org/abs/2202.13415)) on conformal prediction beyond exchangeability.
- **Physics & Quantum/Thermodynamic Computing:** Bravyi et al. (*Nature* 2024, [10.1038/s41586-024-07107-7](https://doi.org/10.1038/s41586-024-07107-7)) on bivariate bicycle qLDPC codes; Landauer (1961) & Wolpert (2019) on thermodynamics of computation; Wright et al. (*Nature* 2022) & McMahon (*Nature Reviews Physics* 2023) on physical/optical neural networks.
- **Materials Science & Autonomous Labs:** *Nature Materials* (2025) on 2D Czochralski $\text{MoS}_2$; Merchant et al. (*Nature* 2023) on GNoME; Szymanski et al. (*Nature* 2023) on A-Lab; Zeni et al. (*Nature* 2025) on MatterGen.
- **Neuroscience:** Lillicrap et al. (*Nature Reviews Neuroscience* 2020) on backpropagation and the brain; Payeur et al. (*Nature Neuroscience* 2021) on dendritic burst plasticity; Levy & Calvert (*PNAS* 2021) on brain metabolic budgets; Whittington et al. (*Cell* 2020) on Tolman-Eichenbaum machines; Dorkenwald et al. (*Nature* 2024) on the *Drosophila* connectome.
- **Cross-Disciplinary AI for Science:** Trinh et al. (*Nature* 2024) on AlphaGeometry; Fawzi et al. (*Nature* 2022) on AlphaTensor; Romera-Paredes et al. (*Nature* 2024) on FunSearch; Batatia et al. (NeurIPS 2022) on MACE; Foster et al. (ICML 2021) on Deep Adaptive Design.

---

## 25. Conclusion

The next era of artificial intelligence will not be determined solely by scaling existing recipes. As this catalogue of **220** open problems demonstrates, the deepest bottlenecks—and the highest-leverage recursive multipliers—sit at the interfaces between **formal verification and reasoning**, **subquadratic state-tracking and test-time compute**, **the physical memory and interconnect wall**, **thermodynamic and photonic computation**, **atomic-scale materials synthesis**, and **biological credit assignment and memory consolidation**.

Resolving even a small fraction of these foundational problems could shift the trajectory of AI from brute-force statistical scaling toward energy-efficient, formally reliable, continually learning, and scientifically generative intelligence. This repository is structured as a living reference to track those breakthroughs through 2027 and beyond.
