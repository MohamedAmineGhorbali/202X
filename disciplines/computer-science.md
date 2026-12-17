# Computer Science Open Problems (`CS-001` – `CS-045`)

> Part of **[202X — Open Problems That Could Accelerate AI Progress](../README.md)**.  
> **Entries:** 45 | **Priority Score Formula:** `0.20*Cap + 0.15*Comp + 0.15*Energy + 0.15*Sci + 0.15*Auto + 0.10*Tract + 0.10*Verif` (all dimensions on a 1–5 scale, max 5.00).

> **Scoring note:** Priority Score uses the seven listed component ratings on a 1–5 scale. Any AI Impact Dimensions section uses the same ratings; any Safety rating is supplemental and unweighted, while cross-domain comments are qualitative.

[← Back to Main Catalogue Overview](../README.md)

---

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
Strassen (1969) showed $\omega < 2.81$. Using refined asymmetric variants of the laser method on Coppersmith–Winograd tensors, Alman, Duan, Williams, Xu, and Zhou (SODA 2025; [arXiv:2404.16349](https://arxiv.org/abs/2404.16349)) proved $\omega < 2.371339$. In August 2026, Dupont et al. (including Alman and Vassilevska Williams) improved this via ML-assisted and AlphaEvolve-refined optimization to $\omega < 2.371177$, followed in October 2026 by a structured-optimization refinement reporting $\omega < 2.37115924$. In October 2026, an OpenAI preprint claimed the upper bound $\omega_{\mathbb{C}} \le 9/4$; a November companion claimed a matching lower bound for formal arithmetic circuits over every field and presents the resulting exact exponent as its conclusion ([OpenAI release and Lean scope](https://github.com/openai/math/blob/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/README.md)). Keep the claims distinct: the upper-bound result, the lower-bound statement, and the computational model are separate claims. These preprints and formalizations are not the same status as peer-reviewed results, and their broad implications remain subject to independent expert review. The preprint upper bound also has an independent constructive exposition ([Pass, 2026](https://arxiv.org/abs/2610.28627)).

**3. Why is it unsolved?**
Existing tensor-rank and laser-method analyses hit structural barriers (such as the Ambainis–Filmus–Le Gall barrier) far above $\omega = 2$, and practical matrix multiplication algorithms with small hidden constants remain elusive even for modest $n$ (though AI search like AlphaTensor and AlphaEvolve found improved $4 \times 4$ complex schemes).

**4. Why does it matter for AI?**
Dense and batched matrix multiplication (GEMM) accounts for the overwhelming majority of FLOPs in Transformer training and inference. Even if asymptotic galactic algorithms do not immediately beat cuBLAS at $n \sim 4096$, discovering practically fast sub-cubic schemes or proving $\omega = 2$ via new algebraic structures could transform large-scale linear algebra.

**5. Potential breakthrough**
If the October–November 2026 OpenAI claims survive expert review, the asymptotic question changes shape: the best known upper bound would be $\omega \le 9/4$ rather than $2.371\ldots$, and the long-conjectured $\omega = 2$ would be ruled out within the formal arithmetic-circuit model (the lower-bound claim is model-specific, and the Lean formalization currently covers only a narrower, division-free claim). The remaining breakthrough would then be practical: a cache-friendly algorithm with small constant overhead that realizes a sub-cubic exponent near $2.25$ at GPU tensor sizes, plus independent verification of the preprints. Absent that verification, the prior target stands: breaking the Coppersmith–Winograd laser-method barrier via new tensor families or AI-guided algebraic search.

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
- J. Alman, R. Duan, V. Vassilevska Williams, Y. Xu, Z. Xu, and R. Zhou, "More Asymmetry Yields Faster Matrix Multiplication," *SODA 2025* ([arXiv:2404.16349](https://arxiv.org/abs/2404.16349)), 2025.
- A. Novikov et al., "AlphaEvolve: A coding agent for scientific and algorithmic discovery," *arXiv preprint* ([arXiv:2506.13131](https://arxiv.org/abs/2506.13131)), 2025.
- E. Dupont et al., "Improving the matrix multiplication exponent with modern optimization and AlphaEvolve," *arXiv preprint* ([arXiv:2608.16884](https://arxiv.org/abs/2608.16884)), August 2026 (refining to $\omega < 2.371177$).
- OpenAI, "The matrix multiplication exponent is nine fourths," *preprint and Lean formalization*, November 24, 2026 ([release and formalization scope](https://github.com/openai/math/blob/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/README.md)); authors claim an exact exponent and a lower bound in the stated formal arithmetic-circuit model. Treat the theorem and its model-level implications as claims pending broad independent expert review.

**9. Confidence and limitations**
High confidence in current bounds ($\omega < 2.371339$ peer-reviewed SODA 2025; $< 2.371177$ 2026 preprint). Practical impact on GPU-scale $n$ remains constrained by constant factors and memory bandwidth.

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
Alman and Song (NeurIPS 2023; [arXiv:2305.13048](https://arxiv.org/abs/2305.13048)) proved a sharp phase transition: if query/key entries are bounded by $B = o(\sqrt{\log n})$ (high temperature), attention can be approximated in $n^{1+o(1)}$ time via polynomial/kernel methods; if $B = \Theta(\sqrt{\log n})$ with $d = \Theta(\log n)$, truly subquadratic approximation is impossible assuming SETH. Subsequent fine-grained results map out arbitrary-temperature regimes and low-rank / constant-dimension ($d = O(1)$) special cases.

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
Uniform constant-depth threshold circuits ($\mathsf{TC}^0$) provide the tightest known formal complexity upper bound for fixed-depth, log-precision Transformers and linear state-space models (Merrill & Sabharwal, *TACL* 2023), while an exact matching lower-bound characterization remains open (`MATH-003`). Lower bounds against $\mathsf{TC}^0$ and $\mathsf{NC}^1$ directly quantify what functions shallow parallel neural architectures can and cannot compute.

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
Merrill, Petty, and Sabharwal (ICML 2024; [arXiv:2404.08819](https://arxiv.org/abs/2404.08819)) proved that standard linear/diagonal State-Space Models (S4, Mamba) and fixed-depth Transformers both lie inside uniform $\mathsf{TC}^0$, rendering them mathematically incapable of solving non-solvable group state-tracking tasks (like $S_5$ word problems) in a single pass. While input-dependent non-diagonal transition matrices (e.g., IDS4) or hybrid recurrent-attention architectures escape $\mathsf{TC}^0$, they either incur higher per-step matrix-multiplication costs or lose parallel scan efficiency.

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
Synthesized by Mitzenmacher and Vassilvitskii (2020; [arXiv:2006.09123](https://arxiv.org/abs/2006.09123)), learning-augmented algorithms have achieved strong bounds for caching, ski rental, bipartite matching, and learned Bloom filters/indexes. However, multi-dimensional online optimization, dynamic graph algorithms with predictions, and algorithms that account for *prediction inference cost* and *distribution shift* remain active open fronts.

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
DiLoCo (Douillard et al., 2023; [arXiv:2311.08105](https://arxiv.org/abs/2311.08105)) demonstrated that running hundreds of local AdamW steps per cluster "island" with an outer Nesterov momentum step reduces communication by $500\times$ on C4 without losing perplexity at sub-billion/billion-parameter scales. Follow-up work (OpenDiLoCo, Streaming DiLoCo, DeMo) extends this to multi-billion-parameter runs and gradient compression, yet theoretical convergence guarantees for non-convex Transformer pretraining at frontier scale ($10^{25}+$ FLOPs) remain incomplete.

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
Gholami et al. (IEEE Micro 2024; [arXiv:2403.14123](https://arxiv.org/abs/2403.14123)) quantified how autoregressive LLM decoding is severely memory-bandwidth bound, leaving $>90\%$ of GPU tensor-core FLOPs idle during single-batch generation. Techniques like FlashAttention, PagedAttention (vLLM), GQA/MLA, and speculative decoding (Leviathan et al., ICML 2023) mitigate the wall algorithmically, while HBM3e/HBM4 and SRAM-heavy wafer-scale chips push physical bandwidth, yet the fundamental arithmetic-intensity gap continues to widen.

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
AlphaProof (DeepMind, *Nature* 2025) achieved IMO silver-medal-level formal reasoning in Lean 4 via RL + Gemini, and open models like DeepSeek-Prover-V2 (2025; [arXiv:2504.21801](https://arxiv.org/abs/2504.21801)) reached 88.9% on MiniF2F-test via subgoal decomposition RL. However, research mathematics requires inventing new definitions, navigating huge library dependencies (Mathlib), and bridging informal intuition with rigid type-theoretic tactics—where current provers still struggle.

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
Mirage (Wu et al., OSDI 2025; [arXiv:2405.05751](https://arxiv.org/abs/2405.05751)) introduced $\mu$Graphs to jointly superoptimize across kernel, thread-block, and thread levels with abstraction-based pruning and probabilistic equivalence verification, achieving up to $3.5\times$ speedups over existing frameworks. Yet scaling superoptimization to diverse non-NVIDIA accelerators (TPUs, AMD, custom ASICs), dynamic shapes, and floating-point precision tolerance remains open.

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
Snell et al. (2024; [arXiv:2408.03314](https://arxiv.org/abs/2408.03314)) demonstrated that compute-optimal test-time allocation (matching search vs. iterative revision to prompt difficulty via process reward models) improves efficiency by $>4\times$ over Best-of-$N$ and allows a smaller model to outperform a $14\times$ larger model at matched FLOPs. Yet general laws predicting when test-time compute saturates—especially on open-ended, non-verifiable tasks without ground-truth unit tests or formal checkers—remain open.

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
PagedAttention / vLLM (Kwon et al., SOSP 2023; [arXiv:2309.06180](https://arxiv.org/abs/2309.06180)) eliminated external/internal fragmentation waste, while GQA, DeepSeek's Multi-Head Latent Attention (MLA), KV-cache quantization (INT4/FP4), and sparse eviction (H2O) cut KV size by $4\times$–$16\times$. Yet at 1M+ tokens and large batch sizes, reading the KV cache from HBM on every decode step still dominates latency and energy.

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
BitNet b1.58 (Ma et al., 2024; [arXiv:2402.17764](https://arxiv.org/abs/2402.17764)) showed that ternary $\{-1, 0, +1\}$ LLMs trained from scratch can match FP16 Llama-style models at 3B–7B+ scale, replacing FP16 multiplications with integer additions. Meanwhile, post-training 2-bit/3-bit vector quantization (QuIP#, AQLM) preserves perplexity at 70B scale, yet extreme sub-4-bit quantization still degrades fragile multi-step reasoning and outlier-sensitive activations unless model width/tokens are compensated.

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
AdamW has dominated LLM pretraining for years despite treating structured 2D weight matrices as flat vectors. In 2024, SOAP (Vyas, Morwani et al., [arXiv:2409.11321](https://arxiv.org/abs/2409.11321)) stabilized Shampoo by running Adam in Shampoo's eigenbasis, and Muon (Jordan, 2024) used Newton–Schulz matrix orthogonalization on hidden layers, achieving substantial step and wall-clock speedups on small-to-medium LLMs. Scaling these methods cleanly across distributed tensor/FSDP shards and MoE layers at frontier scale is actively being tested.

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
FunSearch (Romera-Paredes et al., *Nature* 2024) and AlphaEvolve (Novikov et al., 2025; [arXiv:2506.13131](https://arxiv.org/abs/2506.13131)) demonstrated that pairing LLMs with evolutionary evaluators discovers state-of-the-art combinatorial constructions, improved $4 \times 4$ complex matrix multiplication (48 multiplications), and optimized Google datacenter scheduling and TPU/training kernels. However, current evolutionary search remains limited by evaluator speed, local optima in code space, and difficulty inventing multi-file architectural abstractions.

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
Standard RLHF fails when human raters cannot spot subtle bugs, fabricated citations, or reward-hacking flaws. Bowman et al. (2022; [arXiv:2211.03540](https://arxiv.org/abs/2211.03540)) formalized scalable oversight benchmarks, and protocols such as AI Debate (Irving et al., 2018), Recursive Reward Modeling, and Weak-to-Strong Generalization (Burns et al., 2023) show partial gains. Yet empirical evidence that debate or recursive decomposition reliably catches worst-case deceptive or subtle errors in open-ended domains remains inconclusive.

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
