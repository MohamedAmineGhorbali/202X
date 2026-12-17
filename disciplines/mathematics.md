# Mathematics Open Problems (`MATH-001` – `MATH-045`)

> Part of **[202X — Open Problems That Could Accelerate AI Progress](../README.md)**.  
> **Entries:** 45 | **Priority Score Formula:** `0.20*Cap + 0.15*Comp + 0.15*Energy + 0.15*Sci + 0.15*Auto + 0.10*Tract + 0.10*Verif` (all dimensions on a 1–5 scale, max 5.00).

> **Scoring note:** Priority Score uses the seven listed component ratings on a 1–5 scale. Any AI Impact Dimensions section uses the same ratings; any Safety rating is supplemental and unweighted, while cross-domain comments are qualitative.

[← Back to Main Catalogue Overview](../README.md)

---

### MATH-001 — Benign Overfitting in Deep Nonlinear Feature-Learning Networks

- **Discipline:** Mathematics
- **Subfield:** Statistical Learning Theory & Overparameterized Models
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–7 years
- **Priority Score:** 3.53 / 5.00 *(Cap: 4, Comp: 3.5, Energy: 3, Sci: 4, Auto: 3, Tract: 3, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Generalization Theory | Research Maturity: Active Frontier | AI Relevance: Direct | Evidence Quality: High (peer-reviewed linear theory + extensive empirical/kernel follow-ups)

#### 1. Problem Statement
Establish necessary and sufficient mathematical conditions under which deep, nonlinear neural networks trained with gradient-based optimizers interpolate noisy training data (achieving zero training error) while simultaneously achieving vanishing excess test risk (benign overfitting) in genuine feature-learning (rich) regimes, rather than lazy/kernel regimes.

#### 2. Current State of Knowledge
In linear regression, Bartlett, Long, Lugosi, and Tsigler (*PNAS* 2020) characterized benign overfitting for minimum-$\ell_2$-norm interpolators via two notions of the effective rank of the data covariance matrix $\Sigma$: a large tail-eigenvalue sum to absorb label noise (variance condition) and small alignment of the true signal with those tail directions (bias condition). Subsequent work extended parts of this picture to random feature models, two-layer ReLU networks under near-orthogonal data, and Neural Tangent Kernel (NTK) regimes. However, a general characterization for multi-layer nonlinear networks undergoing active feature learning remains open.

#### 3. Why It Is Hard
- **Non-linearity and coupling:** Unlike linear or NTK models, feature-learning networks alter their effective data representation during training, coupling the covariance spectrum to the optimization trajectory.
- **Implicit bias dependence:** Benign vs. catastrophic overfitting depends delicately on the optimizer's implicit bias (SGD step size, batch noise, initialization scale), not just explicit norm minimization.
- **Classification vs. regression:** In classification, interpolating noisy labels interacts with max-margin geometry in ways that do not reduce to $\ell_2$-regression variance bounds.

#### 4. Key Literature & Anchors
- Bartlett, P. L., Long, P. M., Lugosi, G., & Tsigler, A. (2020). *Benign overfitting in linear regression*. PNAS, 117(48), 30063–30070. https://www.pnas.org/doi/10.1073/pnas.1907378117 ([arXiv:1906.11300](https://arxiv.org/abs/1906.11300))
- Frei, S., Chatterji, N. S., & Bartlett, P. L. (2022). *Benign overfitting without linearity: Neural network classifiers trained by gradient descent for noisy linear data*. COLT 2022.

#### 5. Why Solving It Accelerates AI
A predictive theory of benign overfitting in deep nonlinear networks would eliminate trial-and-error hyperparameter tuning for overparameterized models, clarify when memorization harms vs. spares generalization, and guide architecture/regularization choices for noisy real-world datasets.

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 4 — Enables principled design of architectures that generalize robustly under label noise and distribution shift.
- **Comp (Compute Efficiency):** 3.5 — Reduces wasted training runs searching for regularization/capacity sweet spots.
- **Energy (Energy Efficiency):** 3 — Cuts redundant hyperparameter sweeps.
- **Sci (Scientific Discovery):** 4 — Sharpens statistical guarantees for AI models trained on noisy experimental data.
- **Auto (Autonomy/Reasoning):** 3 — Improves reliability of self-supervised/noisy-label pipelines.
- **Tract (Tractability):** 3 — Linear/two-layer tools exist, but multi-layer feature learning is analytically hard.
- **Verif (Verifiability):** 4 — Yields testable spectral/rank predictions on real networks.

#### 7. Concrete Milestones Toward Resolution
1. Characterize benign overfitting for 2-layer nonlinear networks under general non-isotropic covariance and SGD.
2. Extend effective-rank conditions to deep networks with residual connections in the $\mu$P/rich feature-learning limit.
3. Prove tight separation between regimes where SGD induces benign vs. tempered/catastrophic overfitting.

#### 8. Failure Modes & Risks
Results may remain restricted to stylized Gaussian or near-orthogonal data models that fail to capture hierarchical natural language or vision distributions.

#### 9. Cross-Disciplinary Links
Links statistical learning theory, high-dimensional probability, random matrix theory, and optimization implicit bias.

---

### MATH-002 — First-Principles Derivation of Neural Scaling Laws Beyond Kernel Regimes

- **Discipline:** Mathematics
- **Subfield:** Statistical Learning Theory & Foundation Models
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2–5 years
- **Priority Score:** 3.88 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 4, Sci: 3.5, Auto: 3.5, Tract: 3, Verif: 4.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Scaling Theory | Research Maturity: Active Frontier | AI Relevance: Direct | Evidence Quality: High (peer-reviewed solvable models + empirical Chinchilla/Kaplan laws)

#### 1. Problem Statement
Derive empirical neural scaling laws ($L(N, D) \approx E + A N^{-\alpha} + B D^{-\beta}$) from first principles for deep, feature-learning architectures (such as Transformers trained on discrete/hierarchical data) rather than static random-feature or kernel approximations, and predict the exact exponents $\alpha, \beta$ and compute-optimal frontier from data structure.

#### 2. Current State of Knowledge
Bahri, Dyer, Kaplan, Lee, and Sharma (*PNAS* 2024; [arXiv:2102.06701](https://arxiv.org/abs/2102.06701)) classified scaling into variance-limited and resolution-limited regimes, linking exponents to intrinsic data manifold dimension $d$ and target smoothness $s$. Maloney, Roberts, and Sully ([arXiv:2210.16859](https://arxiv.org/abs/2210.16859), 2022) constructed a solvable random-feature model where power-law data covariance spectra ($\lambda_i \propto i^{-a}$) translate into power-law test loss scaling in dual $(N, D)$ limits. However, both frameworks rely on fixed-feature/kernel approximations and cannot explain why feature-learning models achieve steeper exponents or sudden capability jumps.

#### 3. Why It Is Hard
- **Dynamic representation learning:** Feature-learning networks reshape their internal kernel during training, invalidating static spectral assumptions.
- **Discrete hierarchical data:** Natural language and reasoning data exhibit compositional, tree-like, or Zipfian structures poorly modeled by smooth manifolds or Gaussian covariance matrices.
- **Emergent transitions:** Power-law loss curves mask sharp phase transitions on downstream reasoning tasks.

#### 4. Key Literature & Anchors
- Bahri, Y., Dyer, E., Kaplan, J., Lee, J., & Sharma, U. (2024). *Explaining neural scaling laws*. PNAS, 121(27), e2311878121. https://www.pnas.org/doi/10.1073/pnas.2311878121 ([arXiv:2102.06701](https://arxiv.org/abs/2102.06701))
- Maloney, A., Roberts, D. A., & Sully, J. (2022). *A solvable model of neural scaling laws*. arXiv preprint [arXiv:2210.16859](https://arxiv.org/abs/2210.16859).

#### 5. Why Solving It Accelerates AI
A rigorous theory of feature-learning scaling laws would allow labs to predict compute-optimal allocations, data-filtering gains, and architectural scaling exponents analytically before spending \$100M+ on frontier training runs.

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 4 — Guides architectural and data-curation choices that steepen scaling exponents.
- **Comp (Compute Efficiency):** 4.5 — Directly optimizes compute-optimal parameter/token allocation at frontier scale.
- **Energy (Energy Efficiency):** 4 — Prevents massive wasted pretraining runs.
- **Sci (Scientific Discovery):** 3.5 — Connects statistical mechanics and nonparametric statistics to foundation models.
- **Auto (Autonomy/Reasoning):** 3.5 — Predicts when reasoning capabilities emerge as a function of scale and data structure.
- **Tract (Tractability):** 3 — Solvable toy models exist; generalizing to deep Transformers is hard.
- **Verif (Verifiability):** 4.5 — Immediately testable against empirical scaling curves.

#### 7. Concrete Milestones Toward Resolution
1. Solve scaling exponents for 2-layer feature-learning networks on hierarchical/compositional synthetic distributions.
2. Incorporate optimization dynamics (learning rate schedules, batch size) into joint $(N, D, C)$ scaling derivations.
3. Establish theoretical conditions under which data-pruning or synthetic data breaks classical power-law bottlenecks.

#### 8. Failure Modes & Risks
Empirical scaling exponents may depend on idiosyncratic engineering details (tokenization, mixture weights) that resist clean universal mathematical laws.

#### 9. Cross-Disciplinary Links
Bridges statistical learning theory, random matrix theory, statistical mechanics, and foundation model engineering.

---

### MATH-003 — Exact Circuit-Complexity Characterization of Bounded-Precision Transformers

- **Discipline:** Mathematics
- **Subfield:** Theoretical Computer Science & Foundation Model Theory
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–6 years
- **Priority Score:** 3.73 / 5.00 *(Cap: 4.5, Comp: 3.5, Energy: 3, Sci: 3.5, Auto: 4.5, Tract: 2.5, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Expressivity & Complexity Bounds | Research Maturity: Active Frontier | AI Relevance: Direct | Evidence Quality: High (peer-reviewed TACL/ICLR theorems)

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
- Merrill, W., & Sabharwal, A. (2024). *The expressive power of transformers with chain of thought*. ICLR 2024. [arXiv:2310.07923](https://arxiv.org/abs/2310.07923).

#### 5. Why Solving It Accelerates AI
Clarifying the exact computational boundaries of attention vs. CoT/recurrence directly informs hybrid architectures (e.g., state-space + attention, looped Transformers) that overcome serial reasoning bottlenecks without sacrificing parallel training.

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 4.5 — Identifies architectural bottlenecks in multi-step algorithmic and formal reasoning.
- **Comp (Compute Efficiency):** 3.5 — Guides minimal CoT token budgets and hybrid recurrence designs.
- **Energy (Energy Efficiency):** 3 — Avoids brute-force CoT token generation where architectural state suffices.
- **Sci (Scientific Discovery):** 3.5 — Advances circuit complexity and formal language theory.
- **Auto (Autonomy/Reasoning):** 4.5 — Directly governs serial state-tracking required for autonomous planning and coding.
- **Tract (Tractability):** 2.5 — Conditional on $\mathsf{TC}^0 \subsetneq \mathsf{NC}^1$ for unconditional separations, though exact Transformer-vs-$\mathsf{TC}^0$ characterizations are tractable.
- **Verif (Verifiability):** 4 — Predictions are testable via synthetic state-tracking and formal-language benchmarks.

#### 7. Concrete Milestones Toward Resolution
1. Establish whether realistic softmax Transformers equal all of uniform $\mathsf{TC}^0$ or form a strict subclass.
2. Characterize exact CoT length vs. depth trade-offs for $\mathsf{NC}^1$ and $\mathsf{NL}$ tasks.
3. Prove learnability separations showing which $\mathsf{TC}^0$/CoT circuits are reachable by gradient descent.

#### 8. Failure Modes & Risks
Asymptotic circuit bounds may not bind at practical context lengths (e.g., $10^5$–$10^6$ tokens) where constant-depth circuits with large width emulate bounded-depth serial computation.

#### 9. Cross-Disciplinary Links
Connects circuit complexity, automata theory, formal verification, and foundation model architecture design.

---

### MATH-004 — Mathematical Theory of Non-Linear In-Context Learning and Mesa-Optimization Dynamics

- **Discipline:** Mathematics
- **Subfield:** Learning Theory & Transformer Dynamics
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** EMERGING
- **AI Relevance:** HIGH
- **Evidence Quality:** MEDIUM
- **Timeline Outlook:** 3–6 years
- **Priority Score:** 3.70 / 5.00 *(Cap: 4.5, Comp: 3.5, Energy: 3, Sci: 3.5, Auto: 4, Tract: 3, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Algorithmic Learning Theory | Research Maturity: Emerging / Active | AI Relevance: Direct | Evidence Quality: Moderate-High (ICML/NeurIPS theory on linear models; nonlinear case open)

#### 1. Problem Statement
Prove when and why pre-training a multi-layer nonlinear Transformer with gradient descent converges to weights that implement iterative optimization (mesa-optimization) or Bayes-optimal inference in-context for general nonlinear, compositional, and non-Gaussian task distributions.

#### 2. Current State of Knowledge
Garg, Tsipras, Liang, and Valiant (*NeurIPS* 2022) showed empirically that Transformers can learn linear and simple nonlinear function classes in-context at Bayes-optimal rates. Von Oswald et al. (*ICML* 2023) proved that a single linear self-attention layer can explicitly implement one step of gradient descent on linear regression, and subsequent works (e.g., Ahn et al. 2023) extended this to preconditioned GD. However, current proofs largely rely on linear attention, hand-constructed weights, or linear regression tasks; a general theory covering softmax attention, MLP layers, and pre-training optimization dynamics on nonlinear tasks is lacking.

#### 3. Why It Is Hard
- **Non-convex pre-training:** Explaining *why* pre-training gradient descent discovers an in-context optimizer rather than memorizing training tasks requires analyzing coupled multi-layer Transformer loss landscapes.
- **Unifying Bayesian & optimization views:** It remains unclear mathematically when ICL behaves as implicit Bayesian posterior averaging over a prior vs. active gradient-based mesa-optimization.
- **Nonlinear softmax coupling:** Softmax normalization introduces exponential non-linearities that break clean algebraic equivalence to linear GD steps.

#### 4. Key Literature & Anchors
- Garg, S., Tsipras, D., Liang, P., & Valiant, G. (2022). *What can transformers learn in-context? A case study of simple function classes*. NeurIPS 2022. [arXiv:2208.01066](https://arxiv.org/abs/2208.01066).
- von Oswald, J., Niklasson, E., Randazzo, E., Sacramento, J., Mordvintsev, A., Zhmoginov, A., & Vladymyrov, M. (2023). *Transformers learn in-context by gradient descent*. ICML 2023. [arXiv:2212.07677](https://arxiv.org/abs/2212.07677).

#### 5. Why Solving It Accelerates AI
Understanding the mathematical mechanism of ICL enables principled pre-training curricula, task-diversity design, and architectural modifications (e.g., looped/recursive attention) that dramatically improve few-shot adaptation without fine-tuning.

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 4.5 — Unlocks stronger few-shot and zero-shot generalization in foundation models.
- **Comp (Compute Efficiency):** 3.5 — Reduces need for expensive fine-tuning when ICL suffices.
- **Energy (Energy Efficiency):** 3 — Fewer fine-tuning runs needed for downstream adaptation.
- **Sci (Scientific Discovery):** 3.5 — Clarifies meta-learning and Bayesian inference in neural architectures.
- **Auto (Autonomy/Reasoning):** 4 — Improves reliability of agents adapting to novel environments in-context.
- **Tract (Tractability):** 3 — Linear-attention proofs provide templates, but softmax + MLPs add substantial difficulty.
- **Verif (Verifiability):** 4 — Mechanistic predictions can be probed directly in trained Transformers.

#### 7. Concrete Milestones Toward Resolution
1. Prove global convergence of pre-training GD to GD-implementing weights for 1–2 layer softmax Transformers on linear/ridge tasks.
2. Extend ICL-as-optimization theorems to nonlinear kernel/feature-learning function classes.
3. Establish a unified mathematical theorem characterizing the transition between Bayesian prior retrieval and active mesa-optimization.

#### 8. Failure Modes & Risks
Real LLM in-context learning may rely on heterogeneous mixtures of induction heads, retrieval, and approximate heuristics that do not cleanly reduce to a single optimization algorithm.

#### 9. Cross-Disciplinary Links
Connects meta-learning, Bayesian statistics, non-convex optimization, and mechanistic interpretability.

---

### MATH-005 — Phase-Transition Dynamics and Generalization Speed in Grokking

- **Discipline:** Mathematics
- **Subfield:** Optimization Dynamics & Statistical Physics of Learning
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2–5 years
- **Priority Score:** 3.58 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 3.5, Sci: 3.5, Auto: 3.5, Tract: 3, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Dynamical Systems & Generalization | Research Maturity: Active Frontier | AI Relevance: Direct | Evidence Quality: High (ICLR/NeurIPS papers + mechanistic reverse-engineering)

#### 1. Problem Statement
Formulate a rigorous, predictive dynamical-systems theory for *grokking*—predicting the exact critical time $t_{\text{grok}}$ and parameter/regularization phase boundaries at which a neural network transitions abruptly from memorization to generalization—for general multi-layer architectures beyond modular arithmetic.

#### 2. Current State of Knowledge
Power et al. ([arXiv:2201.02177](https://arxiv.org/abs/2201.02177), 2022) discovered delayed generalization ("grokking") on algorithmic datasets. Nanda et al. (*ICLR* 2023) reverse-engineered modular-addition networks to show a transition from memorization to Fourier-based trigonometric circuits. Liu et al. (*NeurIPS* 2022) proposed an effective physics-inspired theory ("Goldilocks zone"), and subsequent work framed grokking as a transition from lazy (NTK) to rich feature-learning dynamics. Yet rigorous, non-heuristic proofs predicting $t_{\text{grok}}$ and separating memorization vs. generalization manifolds in general architectures remain incomplete.

#### 3. Why It Is Hard
- **Multi-timescale non-convexity:** Grokking involves slow drift along zero-training-loss manifolds driven by subtle weight-decay or curvature pressures, spanning orders of magnitude in time.
- **Manifold competition:** Analyzing the competition between high-capacity memorizing basins and low-complexity generalizing basins requires global landscape geometry, not local Taylor expansions.

#### 4. Key Literature & Anchors
- Power, A., Burda, Y., Edwards, H., Babuschkin, I., & Misra, V. (2022). *Grokking: Generalization beyond overfitting on small algorithmic datasets*. arXiv preprint [arXiv:2201.02177](https://arxiv.org/abs/2201.02177).
- Liu, Z., Kitouni, O., Nolte, N. S., Michaud, E., Tegmark, M., & Williams, M. (2022). *Towards understanding grokking: An effective theory of representation learning*. NeurIPS 2022.
- Nanda, N., Chan, L., Lieberum, T., Smith, J., & Steinhardt, J. (2023). *Progress measures for grokking via mechanistic interpretability*. ICLR 2023. [arXiv:2301.05217](https://arxiv.org/abs/2301.05217).

#### 5. Why Solving It Accelerates AI
Understanding delayed phase transitions would allow practitioners to trigger generalization early (eliminating wasted compute on late-stage training) and detect when models are silently transitioning from memorization to structured algorithmic reasoning.

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 3.5 — Improves algorithmic and compositional generalization in reasoning models.
- **Comp (Compute Efficiency):** 4 — Eliminates orders of magnitude of wasted post-memorization training steps.
- **Energy (Energy Efficiency):** 3.5 — Shorter training schedules to reach generalization.
- **Sci (Scientific Discovery):** 3.5 — Bridges non-equilibrium statistical mechanics and deep learning.
- **Auto (Autonomy/Reasoning):** 3.5 — Clarifies how symbolic/algorithmic circuits emerge in neural weights.
- **Tract (Tractability):** 3 — Solvable in 2-layer homogeneous models; harder for Transformers.
- **Verif (Verifiability):** 4 — Directly measurable via progress metrics and transition-time predictions.

#### 7. Concrete Milestones Toward Resolution
1. Prove exact scaling laws for $t_{\text{grok}}$ as a function of weight decay, learning rate, and dataset size in 2-layer ReLU/quadratic networks.
2. Characterize progress measures (e.g., spectral/Fourier norms, RLCT drops) that provably precede generalization spikes.
3. Design principled optimizers or schedules that collapse $t_{\text{grok}}$ without sacrificing final accuracy.

#### 8. Failure Modes & Risks
Grokking may be an artifact of small algorithmic datasets and specific weight-decay regimes that plays a minor role in large-scale, non-repeating web pretraining.

#### 9. Cross-Disciplinary Links
Connects dynamical systems, statistical physics, singular learning theory, and mechanistic interpretability.

---

### MATH-006 — Sample Complexity and Minimax Optimality of Diffusion Models Without Smoothness or Log-Concavity

- **Discipline:** Mathematics
- **Subfield:** Statistical Learning Theory & Generative Modeling
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2–5 years
- **Priority Score:** 3.78 / 5.00 *(Cap: 4, Comp: 4, Energy: 3.5, Sci: 4, Auto: 3, Tract: 4, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Sample & Computational Complexity | Research Maturity: Active Frontier | AI Relevance: Direct | Evidence Quality: High (peer-reviewed ALT/ICLR/ICML papers)

#### 1. Problem Statement
Establish tight, dimension-free (or intrinsic-dimension-dependent) end-to-end sample and iteration complexity bounds for score-based diffusion models on general manifold-supported, non-smooth, and multimodal data distributions, jointly accounting for score estimation, neural approximation, and SDE/ODE discretization.

#### 2. Current State of Knowledge
Lee, Lu, and Tan (*ALT* 2023) and Chen, Lee, and Lu (*ICLR* 2023) proved polynomial-time sampling convergence for diffusion models assuming accurate $L^2$ score estimates without log-concavity. Oko, Akiyama, and Suzuki (*ICML* 2023) showed minimax optimality of diffusion models over Besov spaces and adaptation to low-dimensional linear/smooth subspaces. However, full end-to-end bounds that simultaneously avoid ambient dimension $d$ in *both* statistical score estimation and discretization for general curved manifolds, discrete/categorical data, or non-smooth densities remain open.

#### 3. Why It Is Hard
- **Score blow-up near $t \to 0$:** As the diffusion time approaches zero on manifold-supported data, the score function $\nabla \log p_t(x)$ diverges as $O(1/t)$, complicating both neural approximation and discretization error control.
- **Optimization vs. statistical error:** Current minimax bounds assume exact empirical risk minimization of the score-matching loss, ignoring non-convex SGD optimization error.

#### 4. Key Literature & Anchors
- Chen, H., Lee, H., & Lu, J. (2023). *Improved analysis of score-based generative modeling: User-friendly bounds under minimal smoothness assumptions*. ICML 2023 / [arXiv:2211.01916](https://arxiv.org/abs/2211.01916).
- Oko, K., Akiyama, S., & Suzuki, T. (2023). *Diffusion models are minimax optimal distribution estimators*. ICML 2023. https://proceedings.mlr.press/v202/oko23a.html
- Lee, H., Lu, J., & Tan, Y. (2023). *Convergence of score-based generative modeling for general data distributions*. ALT 2023.

#### 5. Why Solving It Accelerates AI
Tighter theoretical bounds for manifold-supported and discrete diffusion directly guide noise-schedule design, probability-flow ODE step-size schedules, and few-step distillation for image, video, molecular, and protein generation.

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 4 — Improves generative fidelity on structured scientific/multimodal manifolds.
- **Comp (Compute Efficiency):** 4 — Guides minimal sampling steps and optimal noise schedules.
- **Energy (Energy Efficiency):** 3.5 — Reduces inference compute of large diffusion/flow models.
- **Sci (Scientific Discovery):** 4 — Directly impacts molecular/protein/materials generative modeling.
- **Auto (Autonomy/Reasoning):** 3 — Supports generative world models and planning rollouts.
- **Tract (Tractability):** 4 — Strong recent progress in SDE/Besov analysis makes near-term closure realistic.
- **Verif (Verifiability):** 4 — Quantitative convergence rates are testable on synthetic manifold benchmarks.

#### 7. Concrete Milestones Toward Resolution
1. Prove intrinsic-dimension-only discretization and score-estimation bounds for general smooth curved Riemannian manifolds.
2. Extend minimax sample complexity guarantees to discrete/masked diffusion models (for text and biological sequences).
3. Incorporate non-convex optimization error of neural score networks into end-to-end bounds.

#### 8. Failure Modes & Risks
Worst-case minimax bounds over Besov classes may be overly pessimistic compared to structured natural data, limiting practical guidance.

#### 9. Cross-Disciplinary Links
Connects stochastic differential equations, nonparametric statistics, differential geometry, and generative AI.

---

### MATH-007 — Expressivity vs. Efficient Learnability Gaps in Cryptographic and Parity-Type Neural Functions

- **Discipline:** Mathematics
- **Subfield:** Learning Theory & Complexity
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 4–8 years
- **Priority Score:** 3.60 / 5.00 *(Cap: 4, Comp: 3.5, Energy: 3, Sci: 3.5, Auto: 4, Tract: 3, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Computational Learning Limits | Research Maturity: Established Foundation | AI Relevance: Direct | Evidence Quality: High (peer-reviewed ICML/COLT/STOC results)

#### 1. Problem Statement
Characterize precisely which function classes are both *expressible* by polynomial-size neural networks and *efficiently learnable* by gradient-based methods (SGD/Adam) vs. those separated by Statistical Query (SQ) or cryptographic hardness barriers, and identify natural structural priors on data distributions that collapse this gap.

#### 2. Current State of Knowledge
Shalev-Shwartz, Shamir, and Shammah (*ICML* 2017) demonstrated that simple parities and cryptographic-like functions, though easily represented by small neural networks, cause gradient-based learning to fail exponentially due to vanishing gradient variance (the SQ dimension barrier). Subsequent work (e.g., Abbe et al. on leap complexity / staircase functions) mapped out which sparse Boolean polynomials are learnable by SGD in polynomial time vs. requiring superpolynomial samples/steps. However, a complete characterization of the gradient-learnable frontier for multi-layer architectures and structured (non-uniform) input distributions remains open.

#### 3. Why It Is Hard
- **Algorithm-dependent hardness:** Standard SQ lower bounds apply to noisy/statistical-query algorithms, whereas mini-batch SGD on *fixed* datasets can sometimes exploit higher-order correlations or batch reuse to beat SQ bounds.
- **Distribution sensitivity:** Real-world data is far from uniform on the hypercube $\{ \pm 1 \}^d$, and characterizing structural data properties that bypass parity hardness is subtle.

#### 4. Key Literature & Anchors
- Shalev-Shwartz, S., Shamir, O., & Shammah, S. (2017). *Failures of gradient-based deep learning*. ICML 2017. https://proceedings.mlr.press/v70/shalev-shwartz17a.html
- Abbe, E., Boix-Adserà, E., & Misiakiewicz, T. (2023). *Sgd learning on neural networks: leap complexity and saddle-to-saddle dynamics*. COLT 2023. [arXiv:2302.11055](https://arxiv.org/abs/2302.11055).

#### 5. Why Solving It Accelerates AI
Understanding exactly when gradient descent hits cryptographic/SQ walls explains why neural networks fail on certain algorithmic, cryptographic, or formal-reasoning tasks—and tells us when architecture changes, curriculum learning, or intermediate supervision (e.g., scratchpads) are mathematically necessary.

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 4 — Reveals fundamental limits of end-to-end gradient training and how curricula/supervision bypass them.
- **Comp (Compute Efficiency):** 3.5 — Prevents wasted compute trying to brute-force unlearnable targets without intermediate supervision.
- **Energy (Energy Efficiency):** 3 — Saves compute on doomed training setups.
- **Sci (Scientific Discovery):** 3.5 — Clarifies learnability limits for inverse problems and symbolic laws.
- **Auto (Autonomy/Reasoning):** 4 — Directly explains why multi-step intermediate supervision (CoT/process rewards) is needed for hard reasoning.
- **Tract (Tractability):** 3 — Leap-complexity results show concrete progress, though general non-uniform distributions remain hard.
- **Verif (Verifiability):** 4 — Testable via synthetic parity/staircase and algorithmic benchmarks.

#### 7. Concrete Milestones Toward Resolution
1. Extend leap-complexity characterizations from 2-layer networks on uniform inputs to deep Transformers on structured/sequential inputs.
2. Separate the power of reused-batch SGD from single-pass SQ algorithms on realistic function classes.
3. Prove how curriculum/intermediate-token supervision provably reduces leap complexity to $O(1)$.

#### 8. Failure Modes & Risks
Average-case natural distributions may rarely exhibit worst-case parity/SQ pathologies, making the gap less predictive for natural language than for symbolic reasoning.

#### 9. Cross-Disciplinary Links
Bridges computational complexity, cryptography, statistical query learning, and curriculum learning.

---

### MATH-008 — Global Convergence of Edge-of-Stability Dynamics and Central Flows in Large-Step Gradient Descent

- **Discipline:** Mathematics
- **Subfield:** Optimization Theory & Dynamical Systems
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2–5 years
- **Priority Score:** 3.73 / 5.00 *(Cap: 3.5, Comp: 4.5, Energy: 4, Sci: 3.5, Auto: 2.5, Tract: 4, Verif: 4.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Non-Convex Optimization | Research Maturity: Active Frontier | AI Relevance: Direct | Evidence Quality: High (peer-reviewed ICLR papers)

#### 1. Problem Statement
Prove global convergence and implicit regularization guarantees for gradient descent (and Adam/momentum) operating in the *Edge of Stability* (EoS) regime ($\lambda_{\max}(\nabla^2 L) \approx 2/\eta$), where classical descent-lemma assumptions ($\eta < 2/L$) are violated.

#### 2. Current State of Knowledge
Cohen et al. (*ICLR* 2021) discovered that full-batch gradient descent on deep networks undergoes progressive sharpening until Hessian sharpness hits $2/\eta$, then hovers at $2/\eta$ while the loss decreases non-monotonically. Damian, Nichani, and Lee (*ICLR* 2023) explained this locally via *self-stabilization* using a cubic Taylor expansion: oscillations along the top Hessian eigenvector induce a third-order drift that reduces sharpness. Follow-up work introduced *central flows* (Cohen et al. 2024/2025) to track the time-averaged trajectory. However, global convergence rates, generalization effects, and extensions to stochastic mini-batch SGD and adaptive optimizers (Adam) remain open.

#### 3. Why It Is Hard
- **Failure of classical descent lemmas:** Standard optimization proofs require monotonic loss decrease per step, which fails completely at EoS.
- **Multi-timescale oscillations:** Dynamics combine fast period-2 oscillations along sharp directions with slow drift along flat valleys, requiring singular perturbation or averaging theory.
- **Adaptive preconditioning:** Adam/RMSProp dynamically rescale coordinates, creating a moving stability threshold.

#### 4. Key Literature & Anchors
- Cohen, J. M., Kaur, S., Li, Y., Kolter, J. Z., & Talwalkar, A. (2021). *Gradient descent on neural networks typically occurs at the edge of stability*. ICLR 2021. [arXiv:2103.00065](https://arxiv.org/abs/2103.00065).
- Damian, A., Nichani, E., & Lee, J. D. (2023). *Self-stabilization: The implicit bias of gradient descent at the edge of stability*. ICLR 2023. [arXiv:2209.15594](https://arxiv.org/abs/2209.15594).

#### 5. Why Solving It Accelerates AI
Large learning rates are empirically essential for fast training and flat-minima generalization. A rigorous EoS theory would enable principled learning-rate schedules and optimizers that harness self-stabilization without instability spikes in large-scale training.

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 3.5 — Improves optimizer stability and generalization at scale.
- **Comp (Compute Efficiency):** 4.5 — Enables maximally aggressive stable learning rates, speeding up convergence.
- **Energy (Energy Efficiency):** 4 — Directly reduces training wall-clock time and energy per run.
- **Sci (Scientific Discovery):** 3.5 — Advances non-smooth/large-step dynamical systems in optimization.
- **Auto (Autonomy/Reasoning):** 2.5 — Indirect via better foundation model training.
- **Tract (Tractability):** 4 — Self-stabilization and central flows provide strong analytical footholds.
- **Verif (Verifiability):** 4.5 — Sharpness and loss oscillations are directly observable in training logs.

#### 7. Concrete Milestones Toward Resolution
1. Prove global convergence of central-flow approximations for 2-layer and deep homogeneous networks.
2. Extend self-stabilization analysis to mini-batch SGD and momentum (heavy-ball/Nesterov).
3. Derive adaptive EoS stability conditions and implicit bias for AdamW.

#### 8. Failure Modes & Risks
In small-batch SGD, gradient noise may dominate deterministic EoS oscillations, making full-batch EoS mechanisms secondary in some regimes.

#### 9. Cross-Disciplinary Links
Connects numerical optimization, bifurcation/averaging theory in dynamical systems, and deep learning training stability.

---

### MATH-009 — Tractable Subclasses and Equilibria in Nonconvex-Nonconcave Min-Max Optimization

- **Discipline:** Mathematics
- **Subfield:** Optimization & Game Theory
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–7 years
- **Priority Score:** 3.60 / 5.00 *(Cap: 4, Comp: 3.5, Energy: 3, Sci: 3.5, Auto: 4, Tract: 3, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Computational Complexity & Optimization | Research Maturity: Active Frontier | AI Relevance: Direct | Evidence Quality: High (peer-reviewed STOC/ICML results)

#### 1. Problem Statement
Identify broad, practically relevant structural subclasses of nonconvex-nonconcave min-max optimization problems (and alternative local equilibrium concepts) that admit polynomial-time first-order convergence guarantees, bypassing the $\mathrm{PPAD}$-completeness and exponential query lower bounds of the general problem.

#### 2. Current State of Knowledge
Daskalakis, Skoulakis, and Zampetakis (*STOC* 2021) proved that finding an $\varepsilon$-approximate local min-max point of a smooth, constrained nonconvex-nonconcave objective is $\mathrm{PPAD}$-complete and requires exponentially many first-order oracle queries in the dimension $d$. This ruled out universal polynomial-time first-order algorithms for general adversarial games. Subsequent work explored restricted settings (Polyak-Łojasiewicz conditions, weak Minty variational inequalities, two-timescale GDA), yet most realistic deep-learning games (adversarial robustness, GANs, multi-agent RL) violate these restrictive conditions.

#### 3. Why It Is Hard
- **Cycling and chaos:** First-order gradient descent-ascent (GDA) exhibits limit cycles and chaotic attractors even in low-dimensional nonconvex-nonconcave games.
- **Hardness barrier:** Any general-purpose structural assumption must be weak enough to include neural-network games while strong enough to avoid $\mathrm{PPAD}$ reductions.

#### 4. Key Literature & Anchors
- Daskalakis, C., Skoulakis, S., & Zampetakis, M. (2021). *The complexity of constrained min-max optimization*. STOC 2021. [arXiv:2009.09623](https://arxiv.org/abs/2009.09623).
- Diakonikolas, J., Daskalakis, C., & Jordan, M. I. (2021). *Efficient methods for structured nonconvex-nonconcave min-max optimization*. AISTATS 2021.

#### 5. Why Solving It Accelerates AI
Min-max optimization underpins adversarial robustness, multi-agent RL, RLHF/game-theoretic alignment, and generative adversarial training. Identifying tractable game structures and stable algorithms directly eliminates training collapse and cycling.

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 4 — Stabilizes adversarial training, multi-agent self-play, and game-theoretic alignment.
- **Comp (Compute Efficiency):** 3.5 — Eliminates wasted compute from cycling/oscillating min-max runs.
- **Energy (Energy Efficiency):** 3 — Fewer failed/restarted adversarial training runs.
- **Sci (Scientific Discovery):** 3.5 — Advances variational inequalities and algorithmic game theory.
- **Auto (Autonomy/Reasoning):** 4 — Critical for multi-agent equilibria and robust autonomous decision-making.
- **Tract (Tractability):** 3 — General case is $\mathrm{PPAD}$-complete, so progress requires sharp structural characterizations.
- **Verif (Verifiability):** 4 — Convergence to local equilibria is verifiable on standard benchmarks.

#### 7. Concrete Milestones Toward Resolution
1. Characterize minimal interaction-dominance or curvature conditions satisfied by neural adversarial games.
2. Prove polynomial-time convergence for extragradient/optimistic methods under weaker Minty-like conditions.
3. Establish complexity classification of alternative solution concepts (e.g., Stackelberg/greedy adversarial equilibria).

#### 8. Failure Modes & Risks
Natural neural min-max objectives may inherently contain $\mathrm{PPAD}$-hard instances, meaning no clean structural condition captures practical training.

#### 9. Cross-Disciplinary Links
Bridges mathematical optimization, algorithmic game theory, complexity theory ($\mathrm{PPAD}$), and adversarial ML.

---

### MATH-010 — Global Convergence of Policy Gradient Methods Under Nonlinear Function Approximation and Partial Observability

- **Discipline:** Mathematics
- **Subfield:** Reinforcement Learning & Stochastic Control
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–6 years
- **Priority Score:** 3.93 / 5.00 *(Cap: 4.5, Comp: 4, Energy: 3.5, Sci: 3.5, Auto: 4.5, Tract: 3, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Optimization & Sample Complexity | Research Maturity: Active Frontier | AI Relevance: Direct | Evidence Quality: High (peer-reviewed JMLR/COLT foundations)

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

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 4.5 — Directly improves RL for reasoning models, robotics, and sequential control.
- **Comp (Compute Efficiency):** 4 — Reduces massive rollout sample complexity in RL post-training.
- **Energy (Energy Efficiency):** 3.5 — Fewer environment/rollout evaluations needed.
- **Sci (Scientific Discovery):** 3.5 — Advances stochastic control and sequential decision theory.
- **Auto (Autonomy/Reasoning):** 4.5 — Central to autonomous agents learning in partially observable worlds.
- **Tract (Tractability):** 3 — Linear/tabular tools exist; nonlinear + POMDP is substantially harder.
- **Verif (Verifiability):** 4 — Testable on controlled continuous-control and reasoning-RL benchmarks.

#### 7. Concrete Milestones Toward Resolution
1. Relax global concentrability assumptions via exploratory/optimistic policy-gradient bonuses in neural settings.
2. Prove polynomial convergence for NPG/actor-critic in observable/weakly-revealing POMDPs with recurrent/Transformer policies.
3. Quantify variance-reduction and KL-regularization effects (e.g., PPO/GRPO) on global convergence speed.

#### 8. Failure Modes & Risks
Worst-case POMDP lower bounds may force structural assumptions that are too narrow to describe open-ended language or robotics tasks.

#### 9. Cross-Disciplinary Links
Connects reinforcement learning theory, stochastic optimal control, non-convex optimization, and information-theoretic exploration.

---

### MATH-011 — Tight Complexity Bounds for Nonconvex-Strongly-Convex and Nonconvex-Nonconvex Bilevel Optimization

- **Discipline:** Mathematics
- **Subfield:** Mathematical Optimization
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2–5 years
- **Priority Score:** 3.60 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 3.5, Sci: 3, Auto: 3.5, Tract: 4, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Oracle Complexity & Algorithms | Research Maturity: Active Frontier | AI Relevance: Direct | Evidence Quality: High (peer-reviewed ICML/NeurIPS/arXiv papers)

#### 1. Problem Statement
Determine tight matching upper and lower oracle complexity bounds (with respect to condition number $\kappa$, accuracy $\varepsilon$, and problem dimension) for deterministic and stochastic bilevel optimization in both nonconvex-strongly-convex and nonconvex-nonconvex regimes, particularly using purely first-order oracles (without Hessian-vector products).

#### 2. Current State of Knowledge
Ji, Yang, and Liang (*ICML* 2021) established early non-asymptotic complexity bounds for bilevel optimization using hypergradient estimation. Kwon et al. (*ICML* 2023) introduced fully first-order stochastic bilevel methods avoiding second-order derivatives. More recently, Ji ([arXiv:2511.19656](https://arxiv.org/abs/2511.19656)) derived $\Omega(\kappa^{3/2}\varepsilon^{-2})$ lower bounds for nonconvex-strongly-convex bilevel optimization with first-order oracles. However, matching upper/lower bounds across stochastic, finite-sum, and nonconvex-nonconvex settings (where the lower-level problem has multiple minima or constraints) remain open.

#### 3. Why It Is Hard
- **Implicit differentiation:** Computing hypergradients requires inverting the lower-level Hessian $(\nabla_{yy}^2 g)^{-1}$, which introduces ill-conditioning ($\kappa$ amplification) and bias in stochastic settings.
- **Non-uniqueness in lower level:** When the lower-level objective is nonconvex, the solution set $S(x)$ is multi-valued, making the upper-level objective non-differentiable or discontinuous.

#### 4. Key Literature & Anchors
- Ji, K., Yang, J., & Liang, Y. (2021). *Bilevel optimization: Convergence analysis and enhanced design*. ICML 2021. https://proceedings.mlr.press/v139/ji21c.html
- Kwon, J., Kwon, D., Wright, S., & Nowak, R. D. (2023). *A fully first-order method for stochastic bilevel optimization*. ICML 2023. [arXiv:2301.10945](https://arxiv.org/abs/2301.10945).
- Ji, K. (2025). *Lower complexity bounds for nonconvex-strongly-convex bilevel optimization with first-order oracles*. [arXiv:2511.19656](https://arxiv.org/abs/2511.19656).

#### 5. Why Solving It Accelerates AI
Bilevel optimization is the mathematical core of hyperparameter optimization, meta-learning, neural architecture search, data-reweighting, and Stackelberg alignment/RLHF. Faster, Hessian-free algorithms with optimal $\kappa$-dependence directly cut training costs.

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 3.5 — Improves meta-learning, automated data curation, and hyperparameter adaptation.
- **Comp (Compute Efficiency):** 4 — Eliminates expensive Hessian-vector products and inner-loop iterations.
- **Energy (Energy Efficiency):** 3.5 — Cuts compute of nested optimization loops.
- **Sci (Scientific Discovery):** 3 — Advances variational analysis and hierarchical optimization.
- **Auto (Autonomy/Reasoning):** 3.5 — Enables self-tuning and automated meta-learning pipelines.
- **Tract (Tractability):** 4 — Active progress on both lower bounds and penalty/value-function methods.
- **Verif (Verifiability):** 4 — Complexity rates are directly measurable on synthetic and meta-learning benchmarks.

#### 7. Concrete Milestones Toward Resolution
1. Close the $\kappa$-dependence gap between fully first-order upper bounds and $\Omega(\kappa^{3/2}\varepsilon^{-2})$ lower bounds.
2. Establish tractable stationarity concepts and polynomial-time algorithms for constrained nonconvex-nonconvex bilevel problems.
3. Extend tight complexity bounds to decentralized and federated bilevel settings.

#### 8. Failure Modes & Risks
Penalty-based approximations to nonconvex-nonconvex bilevel problems may converge to spurious stationary points that do not correspond to true hierarchical optima.

#### 9. Cross-Disciplinary Links
Connects mathematical programming, variational analysis, meta-learning, and game theory.

---

### MATH-012 — Closing Stochastic Optimization Lower Bounds Beyond Mean-Squared Smoothness and Bounded Variance

- **Discipline:** Mathematics
- **Subfield:** Optimization Theory
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–6 years
- **Priority Score:** 3.35 / 5.00 *(Cap: 3, Comp: 4, Energy: 3.5, Sci: 3, Auto: 2.5, Tract: 4, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Oracle Complexity Lower Bounds | Research Maturity: Established Foundation | AI Relevance: Direct | Evidence Quality: High (peer-reviewed *Mathematical Programming* 2023)

#### 1. Problem Statement
Establish tight minimax oracle complexity lower bounds and matching optimal algorithms for non-convex stochastic optimization under realistic deep-learning noise models (heavy-tailed gradient noise, coordinate-wise adaptive clipping, and non-uniform smoothness $(L_0, L_1)$) rather than uniform Lipschitz gradients and bounded variance.

#### 2. Current State of Knowledge
Arjevani, Carmon, Duchi, Foster, Srebro, and Woodworth (*Mathematical Programming*, 2023; [arXiv:1912.02365](https://arxiv.org/abs/1912.02365)) proved tight lower bounds for finding $\varepsilon$-stationary points in smooth non-convex stochastic optimization: $\Omega(\varepsilon^{-4})$ under bounded variance (matching SGD) and $\Omega(\varepsilon^{-3})$ under mean-squared smoothness (matching variance-reduced methods like SPIDER/STORM). However, empirical deep learning gradients violate bounded variance (exhibiting heavy-tailed noise) and uniform $L$-smoothness (exhibiting $(L_0, L_1)$-smoothness where smoothness scales with gradient norm), leaving optimal complexity bounds under these realistic assumptions open.

#### 3. Why It Is Hard
- **Heavy-tailed noise:** When variance is infinite (bounded only by $p$-th moment for $p \in (1, 2]$), standard concentration fails and clipping/normalization becomes mandatory.
- **Gradient-dependent smoothness:** Under $(L_0, L_1)$-smoothness, step sizes must adapt dynamically to local gradient magnitudes, complicating zero-chain lower-bound constructions.

#### 4. Key Literature & Anchors
- Arjevani, Y., Carmon, Y., Duchi, J. C., Foster, D. J., Srebro, N., & Woodworth, B. (2023). *Lower bounds for non-convex stochastic optimization*. Mathematical Programming, 199, 165–214. https://arxiv.org/abs/1912.02365
- Zhang, J., He, T., Sra, S., & Jadbabaie, A. (2020). *Why gradient clipping accelerates training: A theoretical justification for adaptivity*. ICLR 2020.

#### 5. Why Solving It Accelerates AI
Tighter theory under heavy-tailed noise and $(L_0, L_1)$-smoothness explains why adaptive clipping and Adam outperform SGD on Transformers, directly guiding next-generation memory-efficient optimizers.

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 3 — Improves training stability for Transformers and RL with heavy-tailed gradients.
- **Comp (Compute Efficiency):** 4 — Optimizes sample/gradient efficiency under realistic noise.
- **Energy (Energy Efficiency):** 3.5 — Faster convergence with fewer gradient evaluations.
- **Sci (Scientific Discovery):** 3 — Advances stochastic approximation and information-based complexity.
- **Auto (Autonomy/Reasoning):** 2.5 — Indirect via better optimizer design.
- **Tract (Tractability):** 4 — Arjevani et al. zero-chain machinery provides a clear blueprint.
- **Verif (Verifiability):** 4 — Bounds are directly verifiable via empirical gradient-noise diagnostics.

#### 7. Concrete Milestones Toward Resolution
1. Prove tight $\varepsilon$-dependence lower bounds under $(L_0, L_1)$-smoothness and bounded $p$-th moment noise.
2. Characterize the exact oracle complexity advantage of coordinate-wise adaptive methods (Adam/SignSGD) over isotropic clipping under structured noise.
3. Unify high-probability (rather than expected) convergence lower bounds for heavy-tailed non-convex optimization.

#### 8. Failure Modes & Risks
Worst-case zero-chain adversarial functions may not reflect the benign Hessian/noise structure of neural network loss landscapes.

#### 9. Cross-Disciplinary Links
Connects mathematical optimization, heavy-tailed probability, and deep learning optimizer engineering.

---

### MATH-013 — Implicit Bias of Adaptive Optimizers (Adam/RMSProp) in Non-Linear Deep Architectures

- **Discipline:** Mathematics
- **Subfield:** Optimization & Learning Theory
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2–5 years
- **Priority Score:** 3.70 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 4, Sci: 3, Auto: 2.5, Tract: 3.5, Verif: 4.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Implicit Regularization | Research Maturity: Active Frontier | AI Relevance: Direct | Evidence Quality: High (peer-reviewed NeurIPS/ICLR/COLT works)

#### 1. Problem Statement
Characterize the exact implicit bias of adaptive gradient methods (Adam, AdamW, Lion, Muon) in non-linear deep networks—explaining mathematically what geometric norm or margin they maximize, why Adam outperforms SGD on Transformers, and when adaptive preconditioning helps or harms generalization.

#### 2. Current State of Knowledge
For linear classification on separable data, Soudry et al. (*JMLR* 2018) proved gradient descent converges to the $\ell_2$ max-margin separator, whereas Wang et al. (*NeurIPS* 2021/2022) and Zhang et al. showed Adam/SignGD converge toward $\ell_\infty$ max-margin solutions in linear/homogeneous models. Kunstner et al. (*ICLR* 2023/2024) demonstrated empirically and theoretically in simplified settings that Adam's advantage on language models stems from heavy-tailed class/feature imbalance rather than noise alone. Yet a rigorous implicit-bias characterization for non-linear, multi-layer attention networks remains open.

#### 3. Why It Is Hard
- **Non-conservative vector fields:** Adam's coordinate-wise normalization and exponential moving averages break gradient-flow structure, making Lyapunov analysis difficult.
- **Scale invariance:** LayerNorm and softmax create scale symmetries that interact non-trivially with decoupled weight decay (AdamW).

#### 4. Key Literature & Anchors
- Soudry, D., Hoffer, E., Nacson, M. S., Gunasekar, S., & Srebro, N. (2018). *The implicit bias of gradient descent on separable data*. JMLR, 19(70), 1–57.
- Kunstner, F., Chen, J., Lavington, J. W., & Schmidt, M. (2023). *Noise is not the main factor behind the gap between SGD and Adam on transformers, but sign descent might be*. ICLR 2023. [arXiv:2304.13960](https://arxiv.org/abs/2304.13960).

#### 5. Why Solving It Accelerates AI
Understanding Adam's implicit bias would enable principled design of memory-efficient optimizers (e.g., matrix-preconditioned or 1-bit/low-rank optimizers like Muon/GaLore) that preserve Transformer trainability at a fraction of optimizer-state memory.

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 4 — Improves generalization and stability of large-scale Transformer training.
- **Comp (Compute Efficiency):** 4.5 — Guides low-memory, faster-converging optimizer designs.
- **Energy (Energy Efficiency):** 4 — Reduces memory movement and training iterations.
- **Sci (Scientific Discovery):** 3 — Advances non-autonomous dynamical systems in optimization.
- **Auto (Autonomy/Reasoning):** 2.5 — Indirect via foundation model quality.
- **Tract (Tractability):** 3.5 — Linear/homogeneous analyses provide concrete stepping stones.
- **Verif (Verifiability):** 4.5 — Directly testable via optimizer ablations on language models.

#### 7. Concrete Milestones Toward Resolution
1. Derive continuous-time differential inclusions / ODEs for AdamW with LayerNorm symmetries.
2. Prove implicit margin/norm characterizations for 2-layer attention models under heavy-tailed token distributions.
3. Establish theoretical conditions under which matrix-level preconditioning strictly dominates diagonal preconditioning (Adam).

#### 8. Failure Modes & Risks
Implicit bias in finite-epoch pretraining (before interpolation) may differ fundamentally from asymptotic max-margin limits.

#### 9. Cross-Disciplinary Links
Connects dynamical systems, convex/non-convex duality, and large-scale deep learning systems.

---

### MATH-014 — Saddle-Point Escape Time in Deep Overparameterized Landscapes with Degenerate Hessians

- **Discipline:** Mathematics
- **Subfield:** Non-Convex Optimization
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–6 years
- **Priority Score:** 3.28 / 5.00 *(Cap: 3.5, Comp: 3.5, Energy: 3, Sci: 3.5, Auto: 2.5, Tract: 3, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Landscape Geometry & Escape Dynamics | Research Maturity: Active Frontier | AI Relevance: Direct | Evidence Quality: High (peer-reviewed JACM/ICML results)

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

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 3.5 — Prevents training stagnation near rank-deficient or zero-weight saddles.
- **Comp (Compute Efficiency):** 3.5 — Accelerates early-phase escape from flat plateaus.
- **Energy (Energy Efficiency):** 3 — Shorter plateau phases during training.
- **Sci (Scientific Discovery):** 3.5 — Advances Morse-Bott theory and high-order optimization.
- **Auto (Autonomy/Reasoning):** 2.5 — Indirect via better training reliability.
- **Tract (Tractability):** 3 — General case is NP-hard, requiring neural-specific algebraic structure.
- **Verif (Verifiability):** 4 — Escape times can be measured near known rank-deficient saddles.

#### 7. Concrete Milestones Toward Resolution
1. Classify all degenerate saddles arising from weight-space symmetries in deep linear and ReLU networks.
2. Prove polynomial-time escape from rank-deficient saddles under structured initialization or noise perturbations.
3. Quantify how skip connections and normalization layers eliminate non-strict saddles in the loss landscape.

#### 8. Failure Modes & Risks
Practical random initializations may avoid degenerate saddles almost surely, making worst-case escape bounds less relevant than initialization geometry.

#### 9. Cross-Disciplinary Links
Connects differential topology (Morse-Bott theory), algebraic geometry, and deep learning optimization.

---

### MATH-015 — Convergence Guarantees for Decentralized and Federated Non-Convex Optimization Under Heterogeneous Data

- **Discipline:** Mathematics
- **Subfield:** Distributed Optimization
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2–5 years
- **Priority Score:** 3.58 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 3.5, Sci: 3, Auto: 3, Tract: 4, Verif: 4.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Communication & Convergence Complexity | Research Maturity: Active Frontier | AI Relevance: Direct | Evidence Quality: High (peer-reviewed ICML/NeurIPS papers)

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

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 3.5 — Enables larger effective training clusters across distributed datacenters.
- **Comp (Compute Efficiency):** 4 — Cuts communication overhead and idle GPU wait time.
- **Energy (Energy Efficiency):** 3.5 — Reduces interconnect energy and enables geographically distributed renewable compute.
- **Sci (Scientific Discovery):** 3 — Advances distributed stochastic approximation.
- **Auto (Autonomy/Reasoning):** 3 — Supports federated/decentralized learning across autonomous edge agents.
- **Tract (Tractability):** 4 — Unified decentralized analysis frameworks are well-developed.
- **Verif (Verifiability):** 4.5 — Directly testable on distributed LLM pretraining benchmarks.

#### 7. Concrete Milestones Toward Resolution
1. Replace worst-case heterogeneity bounds with realistic Hessian/feature-similarity conditions for neural networks.
2. Prove convergence rates for infrequent-sync adaptive optimizers (Local AdamW / DiLoCo).
3. Establish matching communication-round lower bounds for non-convex heterogeneous decentralized learning.

#### 8. Failure Modes & Risks
In highly heterogeneous regimes, infrequent synchronization may still hit irreducible drift barriers without periodic shared-data mixing.

#### 9. Cross-Disciplinary Links
Connects distributed optimization, spectral graph theory, and large-scale ML systems.

---

### MATH-016 — Concentration of Measure for Heavy-Tailed and Temporally Dependent Data Streams in SGD

- **Discipline:** Mathematics
- **Subfield:** High-Dimensional Probability
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–6 years
- **Priority Score:** 3.33 / 5.00 *(Cap: 3.5, Comp: 3, Energy: 2.5, Sci: 3.5, Auto: 3.5, Tract: 3.5, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Concentration & Statistical Guarantees | Research Maturity: Active Frontier | AI Relevance: Direct | Evidence Quality: High (peer-reviewed probability & COLT/NeurIPS works)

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

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 3.5 — Improves stability of continual/online and RL learning from correlated streams.
- **Comp (Compute Efficiency):** 3 — Enables principled replay-buffer sizing and mixing-aware batching.
- **Energy (Energy Efficiency):** 2.5 — Minor indirect savings via better sample efficiency.
- **Sci (Scientific Discovery):** 3.5 — Advances high-dimensional probability and stochastic processes.
- **Auto (Autonomy/Reasoning):** 3.5 — Directly supports autonomous agents learning online from sequential trajectories.
- **Tract (Tractability):** 3.5 — Coupling and Marton-transportation tools offer clear paths forward.
- **Verif (Verifiability):** 4 — Bounds are testable on synthetic Markovian and heavy-tailed streams.

#### 7. Concrete Milestones Toward Resolution
1. Prove dimension-free matrix-Bernstein inequalities for heavy-tailed Markovian sequences with optimal mixing-time dependence.
2. Extend concentration bounds to policy-dependent (controlled) Markov chains in deep RL.
3. Derive minimax-optimal robust estimators (beyond naive clipping) for dependent heavy-tailed gradients.

#### 8. Failure Modes & Risks
Worst-case mixing-time dependencies may still be too pessimistic for practical sequences with long-range semantic correlations.

#### 9. Cross-Disciplinary Links
Connects probability theory, Markov chain mixing, robust statistics, and reinforcement learning.

---

### MATH-017 — Free Probability and Exact Spectral Universality of Trained Finite-Width Deep Weight Matrices

- **Discipline:** Mathematics
- **Subfield:** Random Matrix Theory & Free Probability
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–7 years
- **Priority Score:** 3.50 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 3.5, Sci: 4, Auto: 2.5, Tract: 3, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Spectral Theory of Deep Networks | Research Maturity: Active Frontier | AI Relevance: Direct | Evidence Quality: High (peer-reviewed NeurIPS/ICLR papers + RMT foundations)

#### 1. Problem Statement
Extend free probability and random matrix theory from *at-initialization* infinite-width neural network Jacobians to *trained, finite-width* deep architectures (including attention and residual blocks), deriving exact limiting singular-value and eigenvalue distributions of coupled weight-matrix products after gradient descent.

#### 2. Current State of Knowledge
Pennington, Schoenholz, and Ganguli (*NeurIPS* 2017; *AISTATS* 2018) applied free probability (built on Voiculescu and Speicher's non-commutative probability) to compute exact Jacobian singular-value spectra at initialization, establishing *dynamical isometry* conditions that enable training 10,000-layer networks. However, once training begins, weight matrices across layers become strongly correlated (violating asymptotic freeness), and finite-width fluctuations ($1/N$ corrections) alter the spectral edges.

#### 3. Why It Is Hard
- **Loss of asymptotic freeness:** Gradient updates correlate adjacent layer weight matrices $W_\ell$ and $W_{\ell+1}$ through shared error signals.
- **Non-linear activation coupling:** Pointwise nonlinearities and LayerNorm/softmax break exact algebraic subordination formulas during training.

#### 4. Key Literature & Anchors
- Pennington, J., Schoenholz, S., & Ganguli, S. (2017). *Resurrecting the sigmoid in deep learning through dynamical isometry: theory and practice*. NeurIPS 2017. [arXiv:1711.04735](https://arxiv.org/abs/1711.04735).
- Pennington, J., Schoenholz, S., & Ganguli, S. (2018). *The emergence of spectral universality in deep networks*. AISTATS 2018. [arXiv:1802.09979](https://arxiv.org/abs/1802.09979).
- Mingo, J. A., & Speicher, R. (2017). *Free Probability and Random Matrices*. Springer.

#### 5. Why Solving It Accelerates AI
Exact spectral tracking during training would enable zero-cost initialization, principled learning-rate/width scaling ($\mu$P extensions), and automated detection of rank collapse or gradient explosion in ultra-deep Transformers.

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 3.5 — Enables deeper, better-conditioned architectures without ad-hoc normalization hacks.
- **Comp (Compute Efficiency):** 4 — Eliminates wasted runs from gradient pathologies or rank collapse.
- **Energy (Energy Efficiency):** 3.5 — Fewer failed training runs at scale.
- **Sci (Scientific Discovery):** 4 — Advances non-commutative probability for correlated random matrices.
- **Auto (Autonomy/Reasoning):** 2.5 — Indirect via architectural trainability.
- **Tract (Tractability):** 3 — Initialization is solved; correlated trained matrices are much harder.
- **Verif (Verifiability):** 4 — Spectral predictions are directly measurable via SVD of trained weights.

#### 7. Concrete Milestones Toward Resolution
1. Develop "operator-valued" or traffic-freeness models for weakly correlated trained weight matrices.
2. Compute $1/N$ finite-width spectral edge corrections for deep residual and attention blocks.
3. Prove dynamical-isometry preservation laws under AdamW and LayerNorm.

#### 8. Failure Modes & Risks
Real trained weight matrices may develop low-rank spikes and structured outliers that dominate bulk free-probability behavior.

#### 9. Cross-Disciplinary Links
Connects operator algebras, free probability, random matrix theory, and deep network initialization/scaling.

---

### MATH-018 — Rigorous Statistical-Physics Derivation of Heavy-Tailed Self-Regularization in Trained DNNs

- **Discipline:** Mathematics
- **Subfield:** Random Matrix Theory & Statistical Mechanics
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–7 years
- **Priority Score:** 3.28 / 5.00 *(Cap: 3.5, Comp: 3.5, Energy: 3, Sci: 3.5, Auto: 2.5, Tract: 3, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Empirical Spectral Density Theory | Research Maturity: Active Frontier | AI Relevance: Direct | Evidence Quality: High (peer-reviewed *JMLR* 2021)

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

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 3.5 — Improves model quality diagnostics and layer-wise training/pruning decisions.
- **Comp (Compute Efficiency):** 3.5 — Enables data-free layer-wise compression and early stopping.
- **Energy (Energy Efficiency):** 3 — Cuts evaluation/validation compute and over-training.
- **Sci (Scientific Discovery):** 3.5 — Bridges heavy-tailed RMT and non-equilibrium learning dynamics.
- **Auto (Autonomy/Reasoning):** 2.5 — Indirect via model diagnostics.
- **Tract (Tractability):** 3 — Phenomenology is clear; dynamical proof from SGD is challenging.
- **Verif (Verifiability):** 4 — Power-law exponents are easily measured on open-weight models.

#### 7. Concrete Milestones Toward Resolution
1. Prove power-law ESD emergence in a solvable 2-layer or deep linear model trained with mini-batch SGD on power-law data.
2. Establish rigorous generalization bounds parameterized by the ESD tail exponent $\alpha$.
3. Characterize how batch size, learning rate, and weight decay shift the HT-RMT universality class.

#### 8. Failure Modes & Risks
Power-law ESDs in some layers may be a passive reflection of input data spectra rather than an active causal driver of generalization.

#### 9. Cross-Disciplinary Links
Connects heavy-tailed random matrix theory, statistical physics, and model compression/diagnostics.

---

### MATH-019 — Exact High-Dimensional Information Bottleneck Optimality and Deterministic Estimation in Deep Layers

- **Discipline:** Mathematics
- **Subfield:** Information Theory & Learning Theory
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** MEDIUM
- **Timeline Outlook:** 4–8 years
- **Priority Score:** 3.25 / 5.00 *(Cap: 3.5, Comp: 3.5, Energy: 3, Sci: 3.5, Auto: 3, Tract: 2.5, Verif: 3.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Information-Theoretic Limits | Research Maturity: Active Debate | AI Relevance: Direct | Evidence Quality: Moderate-High (peer-reviewed ICLR/Entropy/arXiv works)

#### 1. Problem Statement
Formulate a mathematically well-posed, estimator-independent generalization of the Information Bottleneck (IB) functional for deterministic continuous deep networks (where naive mutual information $I(X; T)$ is infinite or vacuous), and determine rigorously whether compression of irrelevant input information is necessary or sufficient for generalization.

#### 2. Current State of Knowledge
Tishby and Zaslavsky (2015) and Shwartz-Ziv and Tishby ([arXiv:1703.00810](https://arxiv.org/abs/1703.00810), 2017) proposed that SGD undergoes a fitting phase followed by an information-compression phase in the Information Plane $(I(X;T), I(T;Y))$. Saxe et al. (*ICLR* 2018) proved that in deterministic networks with continuous inputs, $I(X; T)$ is formally infinite (or constant up to discretization/binning artifacts) and that compression depends on bounded activations (tanh vs. ReLU). Variational and noisy-channel IB relaxations exist, but an exact, non-vacuous information-theoretic characterization of representation compression in deterministic deep networks remains open.

#### 3. Why It Is Hard
- **Infinite mutual information:** For any injective deterministic map $T = f(X)$ of a continuous random variable $X$, $I(X; T) = \infty$, making Shannon mutual information ill-defined without artificial noise or binning.
- **Generalization without compression:** Invertible networks (like normalizing flows or residual nets) can generalize well while preserving $100\%$ of input information, showing naive compression is not strictly necessary.

#### 4. Key Literature & Anchors
- Shwartz-Ziv, R., & Tishby, N. (2017). *Opening the black box of deep neural networks via information*. arXiv preprint [arXiv:1703.00810](https://arxiv.org/abs/1703.00810).
- Saxe, A. M., Bansal, Y., Dapello, J., Advani, M., Kolchinsky, A., Tracey, B. D., & Cox, D. D. (2018). *On the information bottleneck theory of deep learning*. ICLR 2018. https://openreview.net/forum?id=ry_WPG-A-

#### 5. Why Solving It Accelerates AI
A rigorous, computable IB formulation (e.g., via sliced/usable information or Kolmogorov/rate-distortion proxies) would provide principled representation-learning objectives for self-supervised learning, world models, and out-of-distribution robustness.

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 3.5 — Improves invariance and OOD robustness in learned representations.
- **Comp (Compute Efficiency):** 3.5 — Guides minimal sufficient representations for downstream tasks.
- **Energy (Energy Efficiency):** 3 — Smaller, compressed latent representations reduce memory/compute.
- **Sci (Scientific Discovery):** 3.5 — Clarifies foundations of Shannon vs. computational information in ML.
- **Auto (Autonomy/Reasoning):** 3 — Helps world models discard task-irrelevant environmental noise.
- **Tract (Tractability):** 2.5 — Requires replacing naive Shannon $I(X;T)$ with computationally bounded or geometric analogues.
- **Verif (Verifiability):** 3.5 — Testable via representation-probing and OOD benchmarks.

#### 7. Concrete Milestones Toward Resolution
1. Establish a consensus mathematically well-defined surrogate for $I(X;T)$ in deterministic networks (e.g., $\mathcal{V}$-information or sliced/rate-distortion bounds).
2. Prove generalization bounds directly in terms of this computable compression measure.
3. Reconcile invertible/residual architectures with information-compression principles.

#### 8. Failure Modes & Risks
Information-theoretic quantities may remain intractable to estimate reliably in $10^4$-dimensional Transformer hidden states.

#### 9. Cross-Disciplinary Links
Connects Shannon information theory, rate-distortion theory, and self-supervised representation learning.

---

### MATH-020 — Replica-Symmetry Breaking, Local Entropy, and Algorithmic Accessibility in Deep Non-Convex Landscapes

- **Discipline:** Mathematics
- **Subfield:** Statistical Mechanics & Spin Glass Theory
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 4–8 years
- **Priority Score:** 3.38 / 5.00 *(Cap: 3.5, Comp: 3.5, Energy: 3, Sci: 4, Auto: 3, Tract: 3, Verif: 3.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Landscape Geometry & Phase Transitions | Research Maturity: Active Frontier | AI Relevance: Direct | Evidence Quality: High (peer-reviewed *PNAS*/PRL/JSTAT works)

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

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 3.5 — Guides design of architectures/optimizers that reliably reach flat, generalizing basins.
- **Comp (Compute Efficiency):** 3.5 — Predicts exact sample/width thresholds separating easy vs. glassy regimes.
- **Energy (Energy Efficiency):** 3 — Avoids training in glassy parameter regimes.
- **Sci (Scientific Discovery):** 4 — Advances rigorous spin-glass mathematics and disordered systems.
- **Auto (Autonomy/Reasoning):** 3 — Indirect via better optimization reliability.
- **Tract (Tractability):** 3 — Committee-machine interpolation proofs are advancing, though deep networks remain hard.
- **Verif (Verifiability):** 3.5 — Algorithmic phase transitions can be tested on synthetic teacher-student models.

#### 7. Concrete Milestones Toward Resolution
1. Prove rigorous Parisi-type free energy and Franz-Parisi potential formulas for 2-layer committee machines.
2. Establish Overlap Gap Property (OGP) vs. local-entropy barriers for SGD in shallow neural networks.
3. Connect local-entropy basin geometry directly to Sharpness-Aware Minimization (SAM) convergence.

#### 8. Failure Modes & Risks
Mean-field i.i.d. Gaussian teacher-student assumptions may miss structured correlations in real datasets that smooth out glassy traps.

#### 9. Cross-Disciplinary Links
Connects spin-glass probability theory, statistical mechanics, and non-convex optimization.

---

### MATH-021 — Deterministic Coding Limits in Rate-Distortion-Perception Theory for Semantic Compression

- **Discipline:** Mathematics
- **Subfield:** Information Theory
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2–5 years
- **Priority Score:** 3.55 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 4, Sci: 3, Auto: 3, Tract: 3.5, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Rate-Distortion Limits | Research Maturity: Active Frontier | AI Relevance: Direct | Evidence Quality: High (peer-reviewed CVPR/IEEE TIT/NeurIPS works)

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

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 3.5 — Improves discrete/continuous tokenizers for multimodal and world models.
- **Comp (Compute Efficiency):** 4 — Enables tighter latent compression with fewer tokens per image/video.
- **Energy (Energy Efficiency):** 4 — Dramatically reduces data transmission and KV-cache/token storage energy.
- **Sci (Scientific Discovery):** 3 — Advances Shannon rate-distortion and optimal transport theory.
- **Auto (Autonomy/Reasoning):** 3 — Helps embodied agents compress high-bandwidth sensory streams.
- **Tract (Tractability):** 3.5 — Strong progress via Wasserstein/optimal-transport RDP formulations.
- **Verif (Verifiability):** 4 — Directly testable on neural image/video compression benchmarks.

#### 7. Concrete Milestones Toward Resolution
1. Prove tight one-shot and finite-blocklength RDP bounds for deterministic encoders/decoders.
2. Characterize universal representations that simultaneously achieve multiple $(D, P)$ operating points from a single bitstream.
3. Derive RDP limits under learned semantic/perceptual divergences (e.g., Wasserstein-2 in feature space).

#### 8. Failure Modes & Risks
Worst-case source models (e.g., Gaussian sources) may yield bounds that do not tightly predict compression ratios on highly structured natural video or text.

#### 9. Cross-Disciplinary Links
Connects Shannon information theory, optimal transport, generative modeling, and multimodal tokenization.

---

### MATH-022 — A Priori Polynomial-in-Dimension Error Bounds for Deep BSDE Solvers of Nonlinear Parabolic PDEs

- **Discipline:** Mathematics
- **Subfield:** Numerical Analysis & Stochastic PDEs
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–7 years
- **Priority Score:** 3.75 / 5.00 *(Cap: 4, Comp: 4, Energy: 3.5, Sci: 4.5, Auto: 3, Tract: 3, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Curse-of-Dimensionality & Error Bounds | Research Maturity: Active Frontier | AI Relevance: Direct | Evidence Quality: High (peer-reviewed *PNAS*/SIAM/FoCM works)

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

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 4 — Enables reliable high-dimensional scientific and control PDE solving.
- **Comp (Compute Efficiency):** 4 — Replaces exponential $O(\varepsilon^{-d})$ grids with polynomial $O(\text{poly}(d)\varepsilon^{-c})$ solvers.
- **Energy (Energy Efficiency):** 3.5 — Massive compute/energy savings over classical Monte Carlo or grid methods.
- **Sci (Scientific Discovery):** 4.5 — Directly unlocks high-dimensional physics, chemistry, and stochastic control problems.
- **Auto (Autonomy/Reasoning):** 3 — Supports high-dimensional continuous optimal control for robotics.
- **Tract (Tractability):** 3 — Approximation and *a posteriori* pieces exist; *a priori* optimization is the bottleneck.
- **Verif (Verifiability):** 4 — Testable on high-dimensional analytical-solution PDE benchmarks.

#### 7. Concrete Milestones Toward Resolution
1. Prove polynomial-in-$d$ generalization bounds for Deep BSDEs under finite Monte Carlo sample sizes.
2. Establish *a priori* optimization convergence for Deep BSDEs in overparameterized or mean-field regimes.
3. Extend quantitative convergence rates to fully nonlinear HJB equations and coupled FBSDEs.

#### 8. Failure Modes & Risks
General nonlinear PDEs without compositional or Barron-type solution structure may provably still suffer the curse of dimensionality.

#### 9. Cross-Disciplinary Links
Connects stochastic analysis, numerical PDEs, statistical learning theory, and scientific machine learning.

---

### MATH-023 — Quantitative Sample and Approximation Complexity for Nonlinear Neural Operators on Chaotic PDEs

- **Discipline:** Mathematics
- **Subfield:** Numerical Analysis & Operator Learning
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–6 years
- **Priority Score:** 3.95 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 4, Sci: 4.5, Auto: 3, Tract: 3.5, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Approximation & Generalization in Function Spaces | Research Maturity: Active Frontier | AI Relevance: Direct | Evidence Quality: High (peer-reviewed *JMLR* 2021/2023)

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

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 4 — Enables stable, physically faithful long-horizon neural PDE surrogates.
- **Comp (Compute Efficiency):** 4.5 — Replaces expensive CFD/climate simulations with fast operator inference.
- **Energy (Energy Efficiency):** 4 — Orders-of-magnitude energy reduction in scientific supercomputing.
- **Sci (Scientific Discovery):** 4.5 — Directly accelerates climate, fluid dynamics, and materials simulation.
- **Auto (Autonomy/Reasoning):** 3 — Enables real-time physical world models for engineering control.
- **Tract (Tractability):** 3.5 — Strong existing Banach-space framework from Kovachki, Lanthaler, Stuart.
- **Verif (Verifiability):** 4 — Testable via invariant-measure and energy-spectrum diagnostics on PDE benchmarks.

#### 7. Concrete Milestones Toward Resolution
1. Prove sample-complexity bounds for learning invariant measures (rather than finite-time trajectories) of dissipative chaotic PDEs.
2. Establish stability and conservation-law guarantees for autoregressive neural operator rollouts.
3. Derive optimal architectural trade-offs between spectral (FNO) and local/graph-based operators for shock-dominated hyperbolic PDEs.

#### 8. Failure Modes & Risks
In high-Reynolds turbulence or shock physics, universal operator bounds may require prohibitively many training trajectories without embedded physical conservation priors.

#### 9. Cross-Disciplinary Links
Connects functional analysis, ergodic theory, numerical PDEs, and AI for science.

---

### MATH-024 — Provable Preconditioning and Loss-Landscape Conditioning for Physics-Informed Neural Networks (PINNs) on Stiff/Convective PDEs

- **Discipline:** Mathematics
- **Subfield:** Scientific Machine Learning & Numerical PDEs
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2–5 years
- **Priority Score:** 3.68 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 3.5, Sci: 4.5, Auto: 2.5, Tract: 3.5, Verif: 4.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Optimization Conditioning | Research Maturity: Active Frontier | AI Relevance: Direct | Evidence Quality: High (peer-reviewed NeurIPS 2021 + extensive follow-ups)

#### 1. Problem Statement
Design mathematically provable preconditioning, loss-weighting, or weak-formulation schemes for Physics-Informed Neural Networks (PINNs) that guarantee polynomial-time convergence on stiff, convection-dominated, and multi-scale PDEs where standard soft-residual PINNs fail catastrophically.

#### 2. Current State of Knowledge
Krishnapriyan, Gholami, Zhe, Kirby, and Mahoney (*NeurIPS* 2021) demonstrated that PINN failures on convection, reaction-diffusion, and high-frequency PDEs are not expressivity limitations, but rather severe ill-conditioning of the soft PDE-residual loss landscape (conflicting gradients between boundary and interior terms). While heuristics such as curriculum regularization, sequence-to-sequence time marching, and NTK-guided loss weighting mitigate failures empirically, rigorous condition-number bounds and provably well-conditioned architectures for general stiff PDEs remain open.

#### 3. Why It Is Hard
- **Differential operator conditioning:** Including $\nabla^2 u$ or $\partial_t u + c \partial_x u$ inside a soft penalty squares the differential operator's singular values (turning condition number $\kappa$ into $\kappa^2$).
- **Spectral bias:** Neural networks learn low-frequency modes first, stalling on high-frequency boundary layers or sharp fronts.

#### 4. Key Literature & Anchors
- Krishnapriyan, A. S., Gholami, A., Zhe, S., Kirby, R., & Mahoney, M. W. (2021). *Characterizing possible failure modes in physics-informed neural networks*. NeurIPS 2021. [arXiv:2109.01050](https://arxiv.org/abs/2109.01050).
- Wang, S., Yu, X., & Perdikaris, P. (2022). *When and why PINNs fail to train: A neural tangent kernel perspective*. Journal of Computational Physics, 449, 110768.

#### 5. Why Solving It Accelerates AI
Fixing PINN conditioning turns mesh-free physics-constrained learning into a reliable, general-purpose solver for inverse problems, PDE-constrained design, and sparse sensor assimilation.

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 3.5 — Unlocks reliable inverse-problem solving for complex multi-scale physics.
- **Comp (Compute Efficiency):** 4 — Eliminates 100k+ wasted Adam/L-BFGS iterations on ill-conditioned residuals.
- **Energy (Energy Efficiency):** 3.5 — Faster convergence for scientific ML workloads.
- **Sci (Scientific Discovery):** 4.5 — Directly impacts computational physics, fluid mechanics, and inverse design.
- **Auto (Autonomy/Reasoning):** 2.5 — Indirect via automated engineering/physics design loops.
- **Tract (Tractability):** 3.5 — NTK conditioning and weak/variational formulations provide strong analytical levers.
- **Verif (Verifiability):** 4.5 — Immediately testable via condition numbers and residual errors on standard stiff PDEs.

#### 7. Concrete Milestones Toward Resolution
1. Prove condition-number reduction bounds for variational/weak-form PINNs and operator-preconditioned residuals.
2. Establish convergence guarantees for causal/time-marching PINN training on hyperbolic conservation laws.
3. Unify second-order (Gauss-Newton / natural gradient) preconditioning for differential residual losses.

#### 8. Failure Modes & Risks
For forward PDEs on low-dimensional domains, classical FEM/spectral solvers may remain faster even with optimal PINN preconditioning, confining PINNs' advantage to inverse and high-dimensional problems.

#### 9. Cross-Disciplinary Links
Connects numerical linear algebra (preconditioning), variational PDEs, and scientific machine learning.

---

### MATH-025 — Stability and Long-Time Error Propagation of Learned Differentiable Integrators for Stiff ODEs/PDEs

- **Discipline:** Mathematics
- **Subfield:** Numerical Analysis & Dynamical Systems
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** EMERGING
- **AI Relevance:** HIGH
- **Evidence Quality:** MEDIUM
- **Timeline Outlook:** 3–6 years
- **Priority Score:** 3.70 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 3.5, Sci: 4.5, Auto: 3, Tract: 3.5, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Numerical Stability & Geometric Integration | Research Maturity: Emerging / Active | AI Relevance: Direct | Evidence Quality: Moderate-High (peer-reviewed NeurIPS/ICLR/SIAM works)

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

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 3.5 — Enables stable long-horizon simulation of stiff physical and chemical systems.
- **Comp (Compute Efficiency):** 4 — Allows much larger stable time steps than classical explicit/implicit solvers.
- **Energy (Energy Efficiency):** 3.5 — Reduces supercomputing energy in molecular dynamics and chemical simulation.
- **Sci (Scientific Discovery):** 4.5 — Directly accelerates drug discovery, catalysis, and multi-scale physics.
- **Auto (Autonomy/Reasoning):** 3 — Supports continuous-time physical prediction in robotics/control.
- **Tract (Tractability):** 3.5 — Classical geometric integration theory provides a solid mathematical foundation.
- **Verif (Verifiability):** 4 — Stability and energy drift are directly testable on stiff benchmark ODEs.

#### 7. Concrete Milestones Toward Resolution
1. Characterize necessary and sufficient architectural constraints on learned vector fields to guarantee A-stability or contractivity.
2. Prove long-time backward-error-analysis (modified equation) bounds for learned hybrid integrators.
3. Develop memory-efficient implicit adjoint differentiation with guaranteed convergence on stiff Jacobians.

#### 8. Failure Modes & Risks
Enforcing strict stability/dissipativity constraints on neural networks may overly restrict expressivity on chaotic or multi-stable systems.

#### 9. Cross-Disciplinary Links
Connects geometric numerical integration, stiff ODE analysis, and continuous-time deep learning.

---

### MATH-026 — Mathematical Guarantees for Data-Driven Turbulence Closure Models Under Galilean Invariance and Realizability

- **Discipline:** Mathematics
- **Subfield:** Fluid Dynamics & Scientific Machine Learning
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 4–8 years
- **Priority Score:** 3.95 / 5.00 *(Cap: 4, Comp: 4, Energy: 4, Sci: 5, Auto: 3, Tract: 3, Verif: 4.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Closure Modeling & PDE Regularity | Research Maturity: Active Frontier | AI Relevance: Direct | Evidence Quality: High (peer-reviewed *Annu. Rev. Fluid Mech.* 2019 + JFM/JCP works)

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

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 4 — Enables generalizable, stable ML-augmented CFD across regimes.
- **Comp (Compute Efficiency):** 4 — Replaces $O(\text{Re}^3)$ DNS with coarse-grid LES/RANS + ML closure.
- **Energy (Energy Efficiency):** 4 — Massive supercomputing energy savings in aerospace, wind, and climate.
- **Sci (Scientific Discovery):** 5 — Solves one of the central bottlenecks in classical physics and engineering.
- **Auto (Autonomy/Reasoning):** 3 — Enables automated aerodynamic/fluid design loops.
- **Tract (Tractability):** 3 — Invariance and realizability constraints are tractable; general Re-extrapolation is hard.
- **Verif (Verifiability):** 4.5 — Directly testable against DNS/experimental wind-tunnel benchmarks.

#### 7. Concrete Milestones Toward Resolution
1. Prove *a posteriori* stability conditions (dissipativity/coercivity) for neural-network eddy-viscosity and tensor-basis closures.
2. Enforce exact Lumley-triangle realizability and Galilean invariance by architectural construction without accuracy loss.
3. Establish scaling-law generalization bounds across Reynolds numbers using dimensionless invariant features.

#### 8. Failure Modes & Risks
Universal closure models may not exist for massively separated or transitional flows where non-local history effects dominate.

#### 9. Cross-Disciplinary Links
Connects fluid mechanics, equivariant deep learning, numerical PDE stability, and uncertainty quantification.

---

### MATH-027 — Constructive Dimension-Independent Approximation of Solutions to High-Dimensional Hamilton-Jacobi-Bellman Equations

- **Discipline:** Mathematics
- **Subfield:** Optimal Control & Numerical PDEs
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–7 years
- **Priority Score:** 3.83 / 5.00 *(Cap: 4, Comp: 4, Energy: 3.5, Sci: 4, Auto: 4, Tract: 3, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Curse of Dimensionality | Research Maturity: Active Frontier | AI Relevance: Direct | Evidence Quality: High (peer-reviewed SIAM/PNAS/Communications works)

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

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 4 — Unlocks high-dimensional continuous optimal control and differential games.
- **Comp (Compute Efficiency):** 4 — Replaces exponential dynamic programming grids with polynomial neural solvers.
- **Energy (Energy Efficiency):** 3.5 — Enables optimal real-time control of energy grids and robotic actuators.
- **Sci (Scientific Discovery):** 4 — Advances viscosity-solution theory and high-dimensional approximation.
- **Auto (Autonomy/Reasoning):** 4 — Directly empowers autonomous planning in continuous state-action spaces.
- **Tract (Tractability):** 3 — Hopf-Lax formulas and tropical/max-plus neural representations offer promising paths.
- **Verif (Verifiability):** 4 — Testable on high-dimensional LQR and nonlinear benchmark control problems.

#### 7. Concrete Milestones Toward Resolution
1. Prove polynomial-in-$d$ ReLU/max-plus approximation bounds for viscosity solutions of convex HJB equations with kinks.
2. Establish sample-complexity guarantees for actor-critic / HJB-residual training along controlled trajectories.
3. Extend constructive bounds to high-dimensional Mean-Field Game (MFG) HJB–Fokker-Planck coupled systems.

#### 8. Failure Modes & Risks
Arbitrary non-convex HJB equations may still admit worst-case instances where viscosity-solution complexity scales exponentially in $d$.

#### 9. Cross-Disciplinary Links
Connects optimal control theory, viscosity solutions of PDEs, tropical/max-plus algebra, and reinforcement learning.

---

### MATH-028 — Non-Asymptotic Mixing Time Lower Bounds for Multimodal High-Dimensional Bayesian Posteriors

- **Discipline:** Mathematics
- **Subfield:** Probability & Computational Statistics
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–6 years
- **Priority Score:** 3.55 / 5.00 *(Cap: 3.5, Comp: 3.5, Energy: 3, Sci: 4, Auto: 3.5, Tract: 3.5, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Sampling Complexity Lower Bounds | Research Maturity: Active Frontier | AI Relevance: Direct | Evidence Quality: High (peer-reviewed COLT/JMLR/Annals of Probability works)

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

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 3.5 — Enables reliable uncertainty quantification and multi-modal posterior sampling.
- **Comp (Compute Efficiency):** 3.5 — Replaces brute-force MCMC burn-in with provably fast tempered/diffusion samplers.
- **Energy (Energy Efficiency):** 3 — Cuts redundant sampling steps in scientific/Bayesian inference.
- **Sci (Scientific Discovery):** 4 — Directly accelerates molecular dynamics, lattice QCD, and Bayesian inverse problems.
- **Auto (Autonomy/Reasoning):** 3.5 — Improves calibrated uncertainty in autonomous decision-making.
- **Tract (Tractability):** 3.5 — Functional inequalities and proximal-sampler reductions are advancing rapidly.
- **Verif (Verifiability):** 4 — Mixing rates and effective sample size are measurable on multimodal synthetic targets.

#### 7. Concrete Milestones Toward Resolution
1. Prove tight mixing-time bounds for parallel tempering and annealed Langevin dynamics on Gaussian mixtures with varying mode separations.
2. Characterize structural conditions on Bayesian posteriors under which diffusion-based proposal samplers break exponential barriers.
3. Establish query complexity lower bounds for sampling in Wasserstein distance under bounded Poincaré/isoperimetric constants.

#### 8. Failure Modes & Risks
Average-case Bayesian posteriors in neural networks may still be #P-hard in the worst case, limiting guarantees to restricted hierarchical models.

#### 9. Cross-Disciplinary Links
Connects probability theory (functional inequalities), statistical physics, Bayesian statistics, and generative diffusion.

---

### MATH-029 — Sharp Computational-Statistical Gaps in Sparse PCA and High-Dimensional Tensor PCA

- **Discipline:** Mathematics
- **Subfield:** High-Dimensional Statistics & Probability
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** INDIRECT
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 4–8 years
- **Priority Score:** 3.30 / 5.00 *(Cap: 3, Comp: 3.5, Energy: 3, Sci: 4, Auto: 2.5, Tract: 3.5, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Computational-Statistical Tradeoffs | Research Maturity: Established Foundation | AI Relevance: Indirect-to-Direct | Evidence Quality: High (peer-reviewed *Annals of Statistics*/COLT/STOC works)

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

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 3 — Defines fundamental limits of unsupervised structure recovery from noisy data.
- **Comp (Compute Efficiency):** 3.5 — Prevents futile search for polynomial-time algorithms below computational thresholds.
- **Energy (Energy Efficiency):** 3 — Guides optimal sample/SNR regimes for tensor/sparse methods.
- **Sci (Scientific Discovery):** 4 — Deeply impacts statistical inference, neuroscience, and genomics tensor analysis.
- **Auto (Autonomy/Reasoning):** 2.5 — Indirect via unsupervised representation learning.
- **Tract (Tractability):** 3.5 — Low-degree and SoS frameworks provide strong partial answers.
- **Verif (Verifiability):** 4 — Thresholds are sharply testable via synthetic planted-tensor experiments.

#### 7. Concrete Milestones Toward Resolution
1. Establish tighter average-case reductions from standard cryptographic/CSP assumptions to Tensor PCA.
2. Separate low-degree polynomial hardness from gradient-descent/Langevin hardness on spiked tensor models.
3. Characterize how structural priors (non-negativity, sparsity, smoothness) close the computational-statistical gap.

#### 8. Failure Modes & Risks
Average-case hardness conjectures may remain conditional on Planted Clique or random-CSP assumptions for decades.

#### 9. Cross-Disciplinary Links
Connects high-dimensional statistics, average-case complexity, sum-of-squares optimization, and multilinear algebra.

---

### MATH-030 — Mean-Field Limit and Finite-Width Fluctuation Corrections for Multi-Layer Feature Learning

- **Discipline:** Mathematics
- **Subfield:** Probability & Functional Analysis
- **Problem Category:** Mathematical open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–6 years
- **Priority Score:** 3.58 / 5.00 *(Cap: 4, Comp: 3.5, Energy: 3, Sci: 4, Auto: 3, Tract: 3.5, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Mean-Field & Scaling Limits | Research Maturity: Active Frontier | AI Relevance: Direct | Evidence Quality: High (peer-reviewed ICML/NeurIPS/Annals works)

#### 1. Problem Statement
Prove global convergence and $O(1/\sqrt{N})$ or $O(1/N)$ finite-width fluctuation bounds for the Maximal Update Parameterization ($\mu$P) / mean-field feature-learning limit of *multi-layer* ($L \ge 3$) neural networks and Transformers, rigorously characterizing when the infinite-width PDE/tensor-program limit predicts finite-width training dynamics.

#### 2. Current State of Knowledge
Chizat and Bach (*NeurIPS* 2018) and Mei, Montanari, and Nguyen (*PNAS* 2018) proved global convergence of 2-layer networks in the mean-field (Wasserstein gradient flow) limit. Yang and Hu (*ICML* 2021) introduced Tensor Programs and $\mu$P, demonstrating empirically that $\mu$P enables hyperparameter transfer across widths in deep Transformers. However, proving global convergence of multi-layer ($L \ge 3$) mean-field dynamics and bounding finite-width deviations over long training horizons $T$ remain open.

#### 3. Why It Is Hard
- **Non-convexity in measure space:** Unlike 2-layer mean-field limits (which are convex in the measure $\mu$ when regularized), $L \ge 3$ layer mean-field dynamics lose convexity and couple measures across layers.
- **Horizon growth of fluctuations:** Standard propagation-of-chaos bounds degrade exponentially in training time $T$ unless uniform-in-time contractivity holds.

#### 4. Key Literature & Anchors
- Yang, G., & Hu, E. J. (2021). *Tensor programs IV: Feature learning in infinite-width neural networks*. ICML 2021. [arXiv:2011.14522](https://arxiv.org/abs/2011.14522).
- Chizat, L., & Bach, F. (2018). *On the global convergence of gradient descent for over-parameterized models using optimal transport*. NeurIPS 2018.

#### 5. Why Solving It Accelerates AI
Rigorous multi-layer $\mu$P theory guarantees zero-shot hyperparameter transfer from small proxy models ($10^7$ params) to frontier models ($10^{11}+$ params), saving massive tuning compute.

#### 6. AI Impact Dimensions (1–5)
- **Cap (Capability):** 4 — Ensures reliable feature-learning behavior at frontier scale.
- **Comp (Compute Efficiency):** 3.5 — Directly enables zero-shot hyperparameter transfer across model widths/depths.
- **Energy (Energy Efficiency):** 3 — Eliminates large-scale grid searches.
- **Sci (Scientific Discovery):** 4 — Advances optimal transport, McKean-Vlasov PDEs, and propagation of chaos.
- **Auto (Autonomy/Reasoning):** 3 — Indirect via better foundation model scaling.
- **Tract (Tractability):** 3.5 — Tensor programs + McKean-Vlasov tools provide strong foundations.
- **Verif (Verifiability):** 4 — Finite-width vs. $\mu$P deviations are directly measurable in width-scaling sweeps.

#### 7. Concrete Milestones Toward Resolution
1. Prove uniform-in-time $O(1/\sqrt{N})$ propagation-of-chaos bounds for 2-layer and 3-layer mean-field networks.
2. Extend rigorous Tensor Program convergence proofs to depth-scaling ($\mu$P + depth) Transformer architectures.
3. Characterize when finite-width variance alters feature-learning trajectories compared to the infinite-width limit.

#### 8. Failure Modes & Risks
Practical finite-width models trained with large learning rates (at EoS) may deviate from continuous-time mean-field PDE predictions.

#### 9. Cross-Disciplinary Links
Connects optimal transport, McKean-Vlasov PDEs, random matrix theory, and foundation model scaling.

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
- M. M. Bronstein, J. Bruna, T. Cohen, and P. Veličković, "Geometric Deep Learning: Grids, Groups, Graphs, Geodesics, and Gauges," *arXiv preprint [arXiv:2104.13478](https://arxiv.org/abs/2104.13478)*, 2021. https://arxiv.org/abs/2104.13478
- S. Villar, D. W. Hogg, K. Storey-Fisher, W. Yao, and B. Blum-Smith, "Scalars are universal: Equivariant machine learning, structured like classical physics," *NeurIPS*, 2021. https://arxiv.org/abs/2106.06610

**9. Confidence and limitations**
High confidence in the representation-theoretic gap; practical impact depends on whether large-scale non-equivariant models (e.g., AlphaFold 3 style diffusion) continue to outperform strictly equivariant ones via scale.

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
- M. B. Botnan and M. Lesnick, "An Introduction to Multiparameter Persistence," *EMS Press (ICRA Proceedings)* / *[arXiv:2203.14289](https://arxiv.org/abs/2203.14289)*, 2022. https://arxiv.org/abs/2203.14289
- G. Carlsson and A. Zomorodian, "The Theory of Multidimensional Persistence," *Discrete & Computational Geometry*, 42(1):71–93, 2009. https://doi.org/10.1007/s00454-009-9176-0

**9. Confidence and limitations**
High confidence in the mathematical barrier; AI relevance is moderate because neural networks often learn topological proxies without explicit persistent homology.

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
- E. Lau, D. Murfet, and S. Wei, "Quantifying Degeneracy in Singular Models via the Learning Coefficient," *arXiv preprint [arXiv:2308.12108](https://arxiv.org/abs/2308.12108)*, 2023. https://arxiv.org/abs/2308.12108

**9. Confidence and limitations**
High confidence in the mathematical foundation; extending equilibrium Bayesian SLT results to non-equilibrium Adam/SGD training remains an active theoretical gap.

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
- Z. Azerbayev, B. Piotrowski, H. Schoelkopf, E. W. Ayers, D. Radev, and J. Avigad, "ProofNet: Autoformalizing and Formally Proving Undergraduate-Level Mathematics," *arXiv preprint [arXiv:2302.12433](https://arxiv.org/abs/2302.12433)*, 2023. https://arxiv.org/abs/2302.12433

**9. Confidence and limitations**
High confidence in both rapid near-term progress and the fundamental semantic-faithfulness gap; complete formalization of open research-level mathematics remains challenging.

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
Fong, Spivak, and Tuyéras (2019) modeled supervised learning as functors, while Cruttwell, Gavranović, Ghani, Wilson, and Zanasi (ESOP 2022 / [arXiv:2103.01931](https://arxiv.org/abs/2103.01931)) unified parameterized maps (`Para`), bidirectional lenses, and Cartesian Reverse Differential Categories to capture gradient-based learning categorically. However, extending these semantics cleanly to stochastic control flow, discontinuous/piecewise-smooth activations, non-Euclidean manifolds, and higher-order optimization (meta-learning) without losing compositional soundness remains open.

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
- O. Isac, Y. Zohar, C. Barrett, and G. Katz, "On the Equivalence of Neural Network Verification and Tarski's Exponential Function Problem," *arXiv preprint [arXiv:2307.01850](https://arxiv.org/abs/2307.01850)*, 2023. https://arxiv.org/abs/2307.01850

**9. Confidence and limitations**
High confidence in the formal equivalence; full decidability of $\mathbb{R}_{\exp}$ is a fundamental unknown, though $\delta$-complete practical verifiers can bypass exact decidability for bounded engineering tolerances.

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
