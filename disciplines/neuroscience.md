# Neuroscience Open Problems (`NEURO-001` – `NEURO-035`)

> Part of **[202X — Open Problems That Could Accelerate AI Progress](../README.md)**.  
> **Entries:** 35 | **Priority Score Formula:** `0.20*Cap + 0.15*Comp + 0.15*Energy + 0.15*Sci + 0.15*Auto + 0.10*Tract + 0.10*Verif` (all dimensions on a 1–5 scale, max 5.00).

> **Scoring note:** Priority Score uses the seven listed component ratings on a 1–5 scale. Any AI Impact Dimensions section uses the same ratings; any Safety rating is supplemental and unweighted, while cross-domain comments are qualitative.

[← Back to Main Catalogue Overview](../README.md)

---

### NEURO-001 — Biological Credit Assignment and the Weight Transport Problem

- **Discipline:** Neuroscience
- **Subfield:** Synaptic Plasticity & Theoretical Neuroscience
- **Problem Category:** Scientific open problem
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** EMERGING
- **AI Relevance:** VERY HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–7 years for definitive cortical mechanism
- **Priority Score:** 3.96 / 5.00 *(Cap: 3.75, Comp: 4, Energy: 4.5, Sci: 4.25, Auto: 3.5, Tract: 3.75, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Algorithmic / Circuit-Level Learning Mechanism | Research Maturity: Hypothesis-Rich / Partial Circuit Models | AI Relevance: Very High (Local, Asynchronous, Hardware-Friendly Deep Learning) | Evidence Quality: High (Theoretical proofs + emerging cortical circuit evidence)

#### 1. Core Problem Statement
In artificial neural networks, backpropagation solves spatial credit assignment across deep hierarchies by transporting the exact transpose ($W^T$) of forward synaptic weights to backward error pathways. In mammalian cortex, feedforward and feedback projections use physically separate axonal and synaptic populations, with no known biological mechanism to copy exact synaptic weights between distinct neurons—the "weight transport problem." How biological circuits assign credit across many cortical layers using only locally available signals remains unresolved.

#### 2. Current State of Knowledge & Key Literature
- **Lillicrap et al. (2020)**, *[Backpropagation and the brain](https://scholar.google.com/scholar?q=Backpropagation%20and%20the%20brain)*, *Nature Reviews Neuroscience* 21, 335–346 — Synthesizes why exact weight transport is biologically implausible and reviews local alternatives including feedback alignment, target propagation, and equilibrium propagation.
- **Lillicrap et al. (2016)**, *[Random synaptic feedback weights support error backpropagation for deep learning](https://scholar.google.com/scholar?q=Random%20synaptic%20feedback%20weights%20support%20error%20backpropagation%20for%20deep%20learning)*, *Nature Communications* 7, 13276 — Showed that fixed random feedback matrices can align forward weights in shallow/moderate networks, though scaling to ImageNet-level tasks degrades.
- **Akrout et al. (2019)**, *[Deep learning without weight transport](https://scholar.google.com/scholar?q=Deep%20learning%20without%20weight%20transport)*, *NeurIPS* — Demonstrated weight mirroring and Kolen-Pollack algorithms that approximate $W^T$ locally without explicit weight copying.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3.75
- **Compute/Data Efficiency (Comp):** 4
- **Energy/Hardware Efficiency (Energy):** 4.5
- **Scientific Discovery (Sci):** 4.25
- **Autonomy/Embodied Control (Auto):** 3.5
- **Tractability (Tract):** 3.75
- **Verifiability (Verif):** 4
- **Safety/Alignment/Interpretability (Safety):** 3.25

---

### NEURO-002 — Dendritic Computation and Burst-Dependent Credit Assignment

- **Discipline:** Neuroscience
- **Subfield:** Cellular & Computational Neuroscience
- **Problem Category:** Scientific open problem
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2–5 years
- **Priority Score:** 3.81 / 5.00 *(Cap: 3.5, Comp: 3.75, Energy: 4, Sci: 4.25, Auto: 3.75, Tract: 3.75, Verif: 3.75)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Subcellular Computation & Plasticity | Research Maturity: Strong Biophysical Models / Partial In Vivo Validation | AI Relevance: High (Multiplexed Forward/Error Signaling) | Evidence Quality: High (Peer-reviewed Nature Neuroscience & modeling studies)

#### 1. Core Problem Statement
Cortical pyramidal neurons possess electrotonically compartmentalized basal dendrites (receiving feedforward sensory input) and apical tuft dendrites (receiving top-down contextual/feedback input). How single neurons multiplex forward inference and top-down credit-assignment signals simultaneously—without corrupting ongoing perception—remains an open mechanistic and computational problem.

#### 2. Current State of Knowledge & Key Literature
- **Payeur, Guerguiev, Zenke, Richards, & Naud (2021)**, *[Burst-dependent synaptic plasticity can coordinate learning in hierarchical circuits](https://scholar.google.com/scholar?q=Burst-dependent%20synaptic%20plasticity%20can%20coordinate%20learning%20in%20hierarchical%20circuits)*, *Nature Neuroscience* 24(7), 1010–1019 — Proposed that high-frequency somatic spike bursts triggered by apical dendritic plateau potentials serve as a multiplexed channel for top-down error signals, enabling deep credit assignment without separate backward passes.
- **Larkum (2013)**, *[A cellular mechanism for cortical associations: an organizing principle for the cerebral cortex](https://scholar.google.com/scholar?q=A%20cellular%20mechanism%20for%20cortical%20associations%3A%20an%20organizing%20principle%20for%20the%20cerebral%20cortex)*, *Trends in Neurosciences* 36(3), 141–151 — Established BAC firing (backpropagation-activated calcium spike firing) as a coincidence detector between apical and basal inputs.
- **Sacramento et al. (2018)**, *[Dendritic cortical microcircuits approximate the backpropagation algorithm](https://scholar.google.com/scholar?q=Dendritic%20cortical%20microcircuits%20approximate%20the%20backpropagation%20algorithm)*, *NeurIPS* — Formulated dendritic predictive-coding microcircuits using somatostatin/VIP interneurons.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3.5
- **Compute/Data Efficiency (Comp):** 3.75
- **Energy/Hardware Efficiency (Energy):** 4
- **Scientific Discovery (Sci):** 4.25
- **Autonomy/Embodied Control (Auto):** 3.75
- **Tractability (Tract):** 3.75
- **Verifiability (Verif):** 3.75
- **Safety/Alignment/Interpretability (Safety):** 3

---

### NEURO-003 — Three-Factor Hebbian and Neuromodulated Plasticity Rules

- **Discipline:** Neuroscience
- **Subfield:** Synaptic Plasticity & Reinforcement Learning
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–6 years
- **Priority Score:** 3.91 / 5.00 *(Cap: 3.75, Comp: 4, Energy: 4.25, Sci: 3.75, Auto: 4.25, Tract: 3.75, Verif: 3.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Temporal Credit Assignment | Research Maturity: Well-Established Concept / Active Molecular & Circuit Dissection | AI Relevance: High (Sample-Efficient Online RL & Continual Adaptation) | Evidence Quality: High (Peer-reviewed physiological & theoretical work)

#### 1. Core Problem Statement
Classical two-factor Hebbian plasticity (pre- and postsynaptic co-activity) cannot incorporate behavioral outcomes (reward, punishment, surprise) that arrive hundreds of milliseconds to seconds later. While three-factor rules combine local **eligibility traces** with delayed global **neuromodulators** (dopamine, acetylcholine, norepinephrine), how multiple overlapping eligibility traces with distinct molecular timescales interact with spatially heterogeneous neuromodulator release to scale to high-dimensional behavior remains unclear.

#### 2. Current State of Knowledge & Key Literature
- **Frémaux & Gerstner (2016)**, *[Neuromodulated spike-timing-dependent plasticity, and theory of three-factor learning rules](https://scholar.google.com/scholar?q=Neuromodulated%20spike-timing-dependent%20plasticity%2C%20and%20theory%20of%20three-factor%20learning%20rules)*, *Frontiers in Neural Circuits* 9:85 — Formalized neo-Hebbian three-factor plasticity and eligibility traces as biological analogues of TD($\lambda$).
- **Gerstner, Lehmann, Liakoni, Corneil, & Brea (2018)**, *[Eligibility traces and plasticity on behavioral time scales: experimental support of neoHebbian three-factor learning rules](https://scholar.google.com/scholar?q=Eligibility%20traces%20and%20plasticity%20on%20behavioral%20time%20scales%3A%20experimental%20support%20of%20neoHebbian%20three-factor%20learning%20rules)*, *Frontiers in Neural Circuits* 12:53 — Synthesized experimental evidence (e.g., Yagishita et al. in striatum) showing seconds-long synaptic eligibility windows gated by dopamine.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3.75
- **Compute/Data Efficiency (Comp):** 4
- **Energy/Hardware Efficiency (Energy):** 4.25
- **Scientific Discovery (Sci):** 3.75
- **Autonomy/Embodied Control (Auto):** 4.25
- **Tractability (Tract):** 3.75
- **Verifiability (Verif):** 3.5
- **Safety/Alignment/Interpretability (Safety):** 3.25

---

### NEURO-004 — Behavioral Timescale Synaptic Plasticity (BTSP) and One-Shot Learning

- **Discipline:** Neuroscience
- **Subfield:** Hippocampal Physiology & Learning Theory
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2–5 years
- **Priority Score:** 3.80 / 5.00 *(Cap: 3.75, Comp: 4.25, Energy: 3.75, Sci: 3.75, Auto: 3.75, Tract: 3.75, Verif: 3.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: One-Shot / Few-Shot Plasticity | Research Maturity: Strong Experimental Discovery in CA1 / Early Computational Modeling | AI Relevance: High (Rapid One-Shot Binding Without Destructive Interference) | Evidence Quality: High (Science 2017 & follow-up studies)

#### 1. Core Problem Statement
Unlike millisecond-scale STDP requiring many repetitions, **Behavioral Timescale Synaptic Plasticity (BTSP)** modifies hippocampal CA1 synapses across an asymmetric, seconds-long window around a dendritic plateau potential, enabling single-trial place-field formation. Whether BTSP operates as a general principle in neocortex—and how a system using seconds-wide one-shot plasticity avoids catastrophic interference across experiences—remains an open problem.

#### 2. Current State of Knowledge & Key Literature
- **Bittner, Milstein, Grienberger, Romani, & Magee (2017)**, *[Behavioral time scale synaptic plasticity underlies CA1 place fields](https://scholar.google.com/scholar?q=Behavioral%20time%20scale%20synaptic%20plasticity%20underlies%20CA1%20place%20fields)*, *Science* 357(6355), 1033–1036 (DOI: [10.1126/science.aan3846](https://doi.org/10.1126/science.aan3846)) — Discovered that dendritic plateau potentials induce rapid, bidirectional weight changes over seconds-long behavioral timescales.
- **Milstein et al. (2021)**, *[Bidirectional synaptic plasticity rapidly modifies hippocampal representations](https://scholar.google.com/scholar?q=Bidirectional%20synaptic%20plasticity%20rapidly%20modifies%20hippocampal%20representations)*, *eLife* 10:e73046 — Showed BTSP can both potentiate and depress synapses depending on prior synaptic weight, preventing saturation.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3.75
- **Compute/Data Efficiency (Comp):** 4.25
- **Energy/Hardware Efficiency (Energy):** 3.75
- **Scientific Discovery (Sci):** 3.75
- **Autonomy/Embodied Control (Auto):** 3.75
- **Tractability (Tract):** 3.75
- **Verifiability (Verif):** 3.5
- **Safety/Alignment/Interpretability (Safety):** 3

---

### NEURO-005 — Structural Plasticity, Spine Turnover, and Dynamic Sparse Wiring

- **Discipline:** Neuroscience
- **Subfield:** Synaptic & Structural Plasticity
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** EMERGING
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–6 years
- **Priority Score:** 3.59 / 5.00 *(Cap: 3.25, Comp: 4, Energy: 4.25, Sci: 3.5, Auto: 3, Tract: 3.75, Verif: 3.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Network Topology & Sparse Optimization | Research Maturity: Rich In Vivo Imaging Data / Early Algorithmic Analogues | AI Relevance: Medium-High (Dynamic Sparse Training & Hardware-Efficient Pruning) | Evidence Quality: High (Longitudinal two-photon microscopy)

#### 1. Core Problem Statement
Unlike standard ANNs that optimize fixed dense weight matrices (or prune once post-training), the mammalian brain operates at extreme sparsity (<1–5% local connectivity) while continuously forming and eliminating dendritic spines (synaptogenesis and pruning) throughout life. How local activity, metabolic cost, and learning signals coordinate structural rewiring to discover optimal sparse topologies without global gradient access is poorly understood.

#### 2. Current State of Knowledge & Key Literature
- **Holtmaat & Svoboda (2009)**, *[Experience-dependent structural synaptic plasticity in the mammalian brain](https://scholar.google.com/scholar?q=Experience-dependent%20structural%20synaptic%20plasticity%20in%20the%20mammalian%20brain)*, *Nature Reviews Neuroscience* 10, 647–658 — Established how sensory experience drives rapid spine formation and selective stabilization.
- **Mocanu et al. (2018)**, *[Scalable training of artificial neural networks with adaptive sparse connectivity inspired by network science](https://scholar.google.com/scholar?q=Scalable%20training%20of%20artificial%20neural%20networks%20with%20adaptive%20sparse%20connectivity%20inspired%20by%20network%20science)*, *Nature Communications* 9, 2383 (SET algorithm) — Showed dynamic prune-and-regrow training can match dense networks at a fraction of parameters.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3.25
- **Compute/Data Efficiency (Comp):** 4
- **Energy/Hardware Efficiency (Energy):** 4.25
- **Scientific Discovery (Sci):** 3.5
- **Autonomy/Embodied Control (Auto):** 3
- **Tractability (Tract):** 3.75
- **Verifiability (Verif):** 3.5
- **Safety/Alignment/Interpretability (Safety):** 3

---

### NEURO-006 — Dale’s Law, Excitation-Inhibition (E/I) Balance, and Homeostatic Stability

- **Discipline:** Neuroscience
- **Subfield:** Circuit Dynamics & Plasticity
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–5 years
- **Priority Score:** 3.55 / 5.00 *(Cap: 3, Comp: 3.5, Energy: 3.75, Sci: 3.75, Auto: 3.5, Tract: 4, Verif: 3.75)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Stability-Plasticity Tradeoff | Research Maturity: Well-Characterized Phenomenon / Active Theoretical Synthesis | AI Relevance: Medium-High (Stable Recurrent Training & Continual Adaptation) | Evidence Quality: High (Experimental & computational literature)

#### 1. Core Problem Statement
Biological neurons obey Dale’s Law (a neuron is strictly excitatory or inhibitory) and maintain tight excitation-inhibition (E/I) balance via fast inhibitory plasticity and slow homeostatic synaptic scaling. How cortical circuits coordinate rapid Hebbian plasticity with slow homeostatic mechanisms to prevent runaway excitation or silent collapse—without erasing newly learned representations—remains an open problem.

#### 2. Current State of Knowledge & Key Literature
- **Turrigiano (2012)**, *[Homeostatic synaptic plasticity: local and global mechanisms for stabilizing neuronal function](https://scholar.google.com/scholar?q=Homeostatic%20synaptic%20plasticity%3A%20local%20and%20global%20mechanisms%20for%20stabilizing%20neuronal%20function)*, *Cold Spring Harbor Perspectives in Biology* 4(1):a005736 — Detailed synaptic scaling and intrinsic excitability regulation.
- **Vogels et al. (2011)**, *[Inhibitory plasticity balances excitation and inhibition in sensory pathways and memory networks](https://scholar.google.com/scholar?q=Inhibitory%20plasticity%20balances%20excitation%20and%20inhibition%20in%20sensory%20pathways%20and%20memory%20networks)*, *Science* 334(6062), 1569–1573 — Showed inhibitory STDP can self-organize E/I balance and gate memory expression.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3
- **Compute/Data Efficiency (Comp):** 3.5
- **Energy/Hardware Efficiency (Energy):** 3.75
- **Scientific Discovery (Sci):** 3.75
- **Autonomy/Embodied Control (Auto):** 3.5
- **Tractability (Tract):** 4
- **Verifiability (Verif):** 3.75
- **Safety/Alignment/Interpretability (Safety):** 3.25

---

### NEURO-007 — Astrocytic and Tripartite Synapse Modulation of Computation

- **Discipline:** Neuroscience
- **Subfield:** Neuro-Glial Interactions & Systems Neuroscience
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** EMERGING
- **AI Relevance:** MODERATE
- **Evidence Quality:** MEDIUM
- **Timeline Outlook:** 5–10 years
- **Priority Score:** 3.25 / 5.00 *(Cap: 3, Comp: 3.25, Energy: 3.25, Sci: 4, Auto: 3, Tract: 3, Verif: 3.25)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Non-Neuronal Computation & Metaplasticity | Research Maturity: Early Computational Formalization / Active Experimental Discovery | AI Relevance: Medium (Multi-Timescale Context & Memory Stabilization) | Evidence Quality: Moderate-High (Growing physiological & modeling evidence)

#### 1. Core Problem Statement
Classical neuroscience and AI treat neurons as the sole computational units, ignoring astrocytes—glial cells that ensheathe hundreds of thousands of synapses ("tripartite synapses") and integrate local activity via slow intracellular $\text{Ca}^{2+}$ waves. Whether astrocytes perform essential, non-redundant computations (such as slow temporal buffering, metaplasticity, or regional gain control) that neuron-only architectures cannot easily replicate remains open.

#### 2. Current State of Knowledge & Key Literature
- **Kozachkov, Slotine, & Krotov (2023)** / **Neuron-Astrocyte modeling (EBRAINS/NEST)** — Recent computational frameworks formalize astrocytic calcium dynamics as slow-timescale state variables providing higher-order interactions and stabilizing recurrent circuits.
- **Santello, Toni, & Volterra (2019)**, *[Astrocyte function from information processing to cognition and cognitive impairment](https://scholar.google.com/scholar?q=Astrocyte%20function%20from%20information%20processing%20to%20cognition%20and%20cognitive%20impairment)*, *Nature Neuroscience* 22, 154–166 — Reviewed how astrocytic gliotransmission modulates synaptic plasticity and contextual memory.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3
- **Compute/Data Efficiency (Comp):** 3.25
- **Energy/Hardware Efficiency (Energy):** 3.25
- **Scientific Discovery (Sci):** 4
- **Autonomy/Embodied Control (Auto):** 3
- **Tractability (Tract):** 3
- **Verifiability (Verif):** 3.25
- **Safety/Alignment/Interpretability (Safety):** 2.75

---

### NEURO-008 — Systems Consolidation and Hippocampal-Neocortical Replay

- **Discipline:** Neuroscience
- **Subfield:** Memory Systems & Sleep Physiology
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** VERY HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–6 years
- **Priority Score:** 4.04 / 5.00 *(Cap: 4.25, Comp: 4.25, Energy: 3.75, Sci: 4, Auto: 4.25, Tract: 3.75, Verif: 3.75)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Continual Learning & Generative Consolidation | Research Maturity: Strong Theoretical Framework (CLS) / Active Circuit Dissection | AI Relevance: Very High (Solving Catastrophic Forgetting & Generative Replay) | Evidence Quality: High (Peer-reviewed Nature, Neuron, TICS)

#### 1. Core Problem Statement
Mammalian brains rapidly encode episodic experiences in the hippocampus and gradually consolidate structured knowledge into neocortex via sleep-dependent sharp-wave ripples and replay, without suffering catastrophic forgetting of old skills. How the brain selects *which* experiences to replay, compresses and interleaves them with prior neocortical schemas, and avoids overwriting old knowledge during offline consolidation remains unresolved.

#### 2. Current State of Knowledge & Key Literature
- **Kumaran, Hassabis, & McClelland (2016)**, *[What learning systems do intelligent agents need? Complementary learning systems theory updated](https://scholar.google.com/scholar?q=What%20learning%20systems%20do%20intelligent%20agents%20need%3F%20Complementary%20learning%20systems%20theory%20updated)*, *Trends in Cognitive Sciences* 20(7), 512–534 — Updated CLS theory to show replay is prioritized by reward, novelty, and goal relevance rather than uniform passive transfer.
- **McClelland, McNaughton, & O'Reilly (1995)**, *[Why there are complementary learning systems in the hippocampus and neocortex](https://scholar.google.com/scholar?q=Why%20there%20are%20complementary%20learning%20systems%20in%20the%20hippocampus%20and%20neocortex)*, *Psychological Review* 102(3), 419–457 — Foundational dual-system architecture explaining interleaved learning.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 4.25
- **Compute/Data Efficiency (Comp):** 4.25
- **Energy/Hardware Efficiency (Energy):** 3.75
- **Scientific Discovery (Sci):** 4
- **Autonomy/Embodied Control (Auto):** 4.25
- **Tractability (Tract):** 3.75
- **Verifiability (Verif):** 3.75
- **Safety/Alignment/Interpretability (Safety):** 3.5

---

### NEURO-009 — Activity-Silent vs. Persistent Attractor Working Memory

- **Discipline:** Neuroscience
- **Subfield:** Cognitive & Computational Neuroscience
- **Problem Category:** Scientific open problem
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2–5 years
- **Priority Score:** 3.76 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 4.5, Sci: 3.75, Auto: 3.5, Tract: 3.75, Verif: 3.25)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Short-Term Memory & Energy Efficiency | Research Maturity: Competing Models with Empirical Support for Both | AI Relevance: High (Energy-Efficient Context & Latent State Maintenance) | Evidence Quality: High (Peer-reviewed TICS, Nature Neuroscience)

#### 1. Core Problem Statement
Working memory was classically modeled as persistent, elevated firing in prefrontal attractor networks. However, neural recordings frequently show silent delay periods where stored items can still be decoded via external "impulse" perturbations ("activity-silent" working memory), likely mediated by short-term synaptic facilitation (e.g., residual presynaptic calcium). How the brain dynamically arbitrates between metabolically expensive persistent firing and low-power activity-silent synaptic traces—and how silent traces are protected from interference—remains open.

#### 2. Current State of Knowledge & Key Literature
- **Stokes (2015)**, *['Activity-silent' working memory in prefrontal cortex: a dynamic coding framework](https://scholar.google.com/scholar?q=%27Activity-silent%27%20working%20memory%20in%20prefrontal%20cortex%3A%20a%20dynamic%20coding%20framework)*, *Trends in Cognitive Sciences* 19(7), 394–405 — Proposed dynamic coding and latent short-term synaptic states as energy-saving alternatives to continuous persistent firing.
- **Mongillo, Barak, & Tsodyks (2008)**, *[Synaptic theory of working memory](https://scholar.google.com/scholar?q=Synaptic%20theory%20of%20working%20memory)*, *Science* 319(5869), 1543–1546 — Formalized calcium-mediated short-term synaptic facilitation for working memory maintenance.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3.5
- **Compute/Data Efficiency (Comp):** 4
- **Energy/Hardware Efficiency (Energy):** 4.5
- **Scientific Discovery (Sci):** 3.75
- **Autonomy/Embodied Control (Auto):** 3.5
- **Tractability (Tract):** 3.75
- **Verifiability (Verif):** 3.25
- **Safety/Alignment/Interpretability (Safety):** 3.25

---

### NEURO-010 — Engram Allocation, Co-Allocation, and Interference-Free Memory Linking

- **Discipline:** Neuroscience
- **Subfield:** Molecular & Systems Memory
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–6 years
- **Priority Score:** 3.76 / 5.00 *(Cap: 3.75, Comp: 4, Energy: 3.75, Sci: 3.75, Auto: 3.75, Tract: 3.5, Verif: 3.75)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Continual Learning & Modularity | Research Maturity: Strong Experimental Manipulation (Optogenetics) / Emerging Theory | AI Relevance: High (Modular Parameter Allocation & Continual Learning) | Evidence Quality: High (Science 2020 & peer-reviewed engram literature)

#### 1. Core Problem Statement
When an animal forms a new memory, only a sparse subset of neurons is recruited into the memory **engram**, driven by competitive intrinsic excitability (e.g., CREB levels). Memories formed close in time co-allocate to overlapping engrams (linking them), whereas temporally separated memories allocate to distinct ensembles. How the brain scales this competitive allocation across a lifetime of thousands of memories without running out of neurons or causing cross-engram interference remains unresolved.

#### 2. Current State of Knowledge & Key Literature
- **Josselyn & Tonegawa (2020)**, *[Memory engrams: Recalling the past and imagining the future](https://scholar.google.com/scholar?q=Memory%20engrams%3A%20Recalling%20the%20past%20and%20imagining%20the%20future)*, *Science* 367(6473), eaaw4325 (DOI: [10.1126/science.aaw4325](https://doi.org/10.1126/science.aaw4325)) — Synthesized how excitability-based competition allocates engrams, supports memory linking, and enables constructive recall.
- **Rashid et al. (2016)**, *[Competition between engrams influences fear memory formation and recall](https://scholar.google.com/scholar?q=Competition%20between%20engrams%20influences%20fear%20memory%20formation%20and%20recall)*, *Science* 353(6297), 383–387 — Demonstrated temporal windows of excitability-driven co-allocation vs. separation.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3.75
- **Compute/Data Efficiency (Comp):** 4
- **Energy/Hardware Efficiency (Energy):** 3.75
- **Scientific Discovery (Sci):** 3.75
- **Autonomy/Embodied Control (Auto):** 3.75
- **Tractability (Tract):** 3.5
- **Verifiability (Verif):** 3.75
- **Safety/Alignment/Interpretability (Safety):** 3.5

---

### NEURO-011 — Representational Drift and Stable Readout Under Changing Codes

- **Discipline:** Neuroscience
- **Subfield:** Systems & Computational Neuroscience
- **Problem Category:** Scientific open problem
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–6 years
- **Priority Score:** 3.58 / 5.00 *(Cap: 3.25, Comp: 3.5, Energy: 3.25, Sci: 4, Auto: 3.75, Tract: 3.75, Verif: 3.75)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Plasticity-Stability & Invariant Readout | Research Maturity: Replicated Across Regions / Competing Mechanistic Theories | AI Relevance: Medium-High (Robustness to Parameter Perturbation & Continual Adaptation) | Evidence Quality: High (Current Opinion in Neurobiology, Nature Neuroscience)

#### 1. Core Problem Statement
Longitudinal recordings show that single-neuron tuning to stimuli, space, and actions gradually reorganizes over days and weeks—**representational drift**—even when behavior remains completely stable. How downstream circuits maintain invariant behavioral readouts while upstream neural codes continuously drift, and whether drift is an unavoidable consequence of ongoing plasticity/noise or an active computational mechanism for continual learning, remains unknown.

#### 2. Current State of Knowledge & Key Literature
- **Driscoll, Duncker, & Harvey (2022)**, *[Representational drift: Emerging theories for continual learning and experimental future directions](https://scholar.google.com/scholar?q=Representational%20drift%3A%20Emerging%20theories%20for%20continual%20learning%20and%20experimental%20future%20directions)*, *Current Opinion in Neurobiology* 76, 102609 — Reviewed evidence ruling out recording artifacts and proposed theories linking drift to continual learning, time-stamping, and null-space redundancy.
- **Gallego, Perich, Chowdhury, Solla, & Miller (2020)**, *[Long-term stability of cortical population dynamics underlying consistent behavior](https://scholar.google.com/scholar?q=Long-term%20stability%20of%20cortical%20population%20dynamics%20underlying%20consistent%20behavior)*, *Nature Neuroscience* 23, 260–270 — Showed that despite single-unit drift, low-dimensional latent neural manifolds remain remarkably stable over years.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3.25
- **Compute/Data Efficiency (Comp):** 3.5
- **Energy/Hardware Efficiency (Energy):** 3.25
- **Scientific Discovery (Sci):** 4
- **Autonomy/Embodied Control (Auto):** 3.75
- **Tractability (Tract):** 3.75
- **Verifiability (Verif):** 3.75
- **Safety/Alignment/Interpretability (Safety):** 3.25

---

### NEURO-012 — Episodic-to-Semantic Abstraction and Schema Formation

- **Discipline:** Neuroscience
- **Subfield:** Memory Systems & Cognitive Neuroscience
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** EMERGING
- **AI Relevance:** VERY HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 4–8 years
- **Priority Score:** 3.94 / 5.00 *(Cap: 4.25, Comp: 4.25, Energy: 3.5, Sci: 4, Auto: 4, Tract: 3.5, Verif: 3.75)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Abstraction & Generalization | Research Maturity: Behavioral & Imaging Evidence / Early Circuit Models | AI Relevance: Very High (Sample-Efficient Abstraction from Raw Experience) | Evidence Quality: High

#### 1. Core Problem Statement
Humans rapidly extract abstract, reusable **schemas** (relational rules and causal structures) from just a few episodic experiences, and then use those schemas to accelerate subsequent learning. How neocortical circuits transform specific hippocampal episodes into compositional, schema-level abstractions—and how existing schemas gate rapid assimilation of new facts—remains a major open problem.

#### 2. Current State of Knowledge & Key Literature
- **Tse et al. (2007)**, *[Schemas and memory consolidation](https://scholar.google.com/scholar?q=Schemas%20and%20memory%20consolidation)*, *Science* 316(5821), 76–82 — Showed that when a cortical schema is established, new paired associates consolidate into neocortex within 48 hours instead of weeks.
- **Gilboa & Marlatte (2017)**, *[Neurobiology of schemas and schema-mediated memory](https://scholar.google.com/scholar?q=Neurobiology%20of%20schemas%20and%20schema-mediated%20memory)*, *Trends in Cognitive Sciences* 21(8), 618–631 — Mapped ventromedial prefrontal cortex (vmPFC) and hippocampal interactions in schema instantiation and conflict resolution.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 4.25
- **Compute/Data Efficiency (Comp):** 4.25
- **Energy/Hardware Efficiency (Energy):** 3.5
- **Scientific Discovery (Sci):** 4
- **Autonomy/Embodied Control (Auto):** 4
- **Tractability (Tract):** 3.5
- **Verifiability (Verif):** 3.75
- **Safety/Alignment/Interpretability (Safety):** 3.75

---

### NEURO-013 — Canonical Predictive Coding Microcircuits in Neocortex

- **Discipline:** Neuroscience
- **Subfield:** Cortical Microcircuits & Sensory Processing
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** VERY HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–6 years
- **Priority Score:** 3.95 / 5.00 *(Cap: 4, Comp: 3.75, Energy: 4, Sci: 4.25, Auto: 4, Tract: 3.75, Verif: 3.75)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Hierarchical Inference & Error-Driven Computation | Research Maturity: Strong Conceptual Model / Active Cell-Type Dissection | AI Relevance: Very High (Local Hierarchical Inference & Generative World Models) | Evidence Quality: High (Neuron 2018 & L2/3 mismatch experiments)

#### 1. Core Problem Statement
Predictive coding posits that higher cortical areas transmit predictions top-down while lower areas transmit prediction errors bottom-up, minimizing surprise locally. While mismatches between motor expectations and sensory feedback have been observed in V1 layer 2/3, whether neocortex universally implements a canonical predictive-coding microcircuit—and how positive vs. negative prediction error neurons are wired across layers L2/3, L5, and L6—remains unresolved.

#### 2. Current State of Knowledge & Key Literature
- **Keller & Mrsic-Flogel (2018)**, *[Predictive Processing: A Canonical Cortical Computation](https://scholar.google.com/scholar?q=Predictive%20Processing%3A%20A%20Canonical%20Cortical%20Computation)*, *Neuron* 100(2), 424–435 — Formulated testable circuit motifs separating representation neurons from positive and negative prediction-error neurons across cortical layers.
- **Rao & Ballard (1999)**, *[Predictive coding in the visual cortex: a functional interpretation of some extra-classical receptive-field effects](https://scholar.google.com/scholar?q=Predictive%20coding%20in%20the%20visual%20cortex%3A%20a%20functional%20interpretation%20of%20some%20extra-classical%20receptive-field%20effects)*, *Nature Neuroscience* 2, 79–87 — Foundational hierarchical predictive coding model explaining end-stopping.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 4
- **Compute/Data Efficiency (Comp):** 3.75
- **Energy/Hardware Efficiency (Energy):** 4
- **Scientific Discovery (Sci):** 4.25
- **Autonomy/Embodied Control (Auto):** 4
- **Tractability (Tract):** 3.75
- **Verifiability (Verif):** 3.75
- **Safety/Alignment/Interpretability (Safety):** 3.75

---

### NEURO-014 — Sparse and Efficient Coding Under Overcomplete Dictionaries

- **Discipline:** Neuroscience
- **Subfield:** Sensory Coding & Information Theory
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2–5 years
- **Priority Score:** 3.76 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 4.25, Sci: 3.75, Auto: 3.25, Tract: 4, Verif: 3.75)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Representation Efficiency & Compression | Research Maturity: Foundational Theory in V1 / Unclear in Association Cortex | AI Relevance: High (Sparse Autoencoders, Mechanistic Interpretability & Compute Sparsity) | Evidence Quality: High (Nature 1996, Barlow 1961)

#### 1. Core Problem Statement
Early sensory cortex transforms dense, redundant inputs into highly overcomplete yet sparsely active representations (only ~1–5% of neurons fire per stimulus). While Olshausen & Field showed sparse coding reproduces V1 simple-cell receptive fields, how hierarchical brains maintain sparse, disentangled, yet metabolically cheap codes across deep association cortices—where representations must support nonlinear relational reasoning—remains an open problem.

#### 2. Current State of Knowledge & Key Literature
- **Olshausen & Field (1996)**, *[Emergence of simple-cell receptive field properties by learning a sparse code for natural images](https://scholar.google.com/scholar?q=Emergence%20of%20simple-cell%20receptive%20field%20properties%20by%20learning%20a%20sparse%20code%20for%20natural%20images)*, *Nature* 381, 607–609 — Demonstrated unsupervised sparse dictionary learning yields Gabor-like V1 filters.
- **Barlow (1961)**, *[Possible principles underlying the transformations of sensory messages](https://scholar.google.com/scholar?q=Possible%20principles%20underlying%20the%20transformations%20of%20sensory%20messages)*, *Sensory Communication* — Formulated the efficient coding / redundancy reduction hypothesis.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3.5
- **Compute/Data Efficiency (Comp):** 4
- **Energy/Hardware Efficiency (Energy):** 4.25
- **Scientific Discovery (Sci):** 3.75
- **Autonomy/Embodied Control (Auto):** 3.25
- **Tractability (Tract):** 4
- **Verifiability (Verif):** 3.75
- **Safety/Alignment/Interpretability (Safety):** 4.5

---

### NEURO-015 — Spike-Timing vs. Rate Coding and Multiplexed Temporal Codes

- **Discipline:** Neuroscience
- **Subfield:** Neural Coding & Electrophysiology
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–6 years
- **Priority Score:** 3.56 / 5.00 *(Cap: 3, Comp: 3.5, Energy: 4.5, Sci: 3.75, Auto: 3.5, Tract: 3.5, Verif: 3.25)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Information Representation & Event-Based Signaling | Research Maturity: Extensive Experimental Evidence for Both / Unified Theory Lacking | AI Relevance: Medium-High (Event-Based Neuromorphic Computing & Latency Reduction) | Evidence Quality: High

#### 1. Core Problem Statement
Whether cortical neurons primarily communicate via mean firing rates (rate coding) or precise millisecond spike timing, phase-of-firing, and rank-order latencies (temporal coding) remains unresolved across brain regions. Understanding when and how the brain multiplexes rate and spike-timing channels—and how downstream circuits decode sub-millisecond timing amid biological noise—is critical for event-based computing.

#### 2. Current State of Knowledge & Key Literature
- **Brette (2015)**, *[Philosophy of the spike: rate-based vs. spike-based theories of the brain](https://scholar.google.com/scholar?q=Philosophy%20of%20the%20spike%3A%20rate-based%20vs.%20spike-based%20theories%20of%20the%20brain)*, *Frontiers in Systems Neuroscience* 9:151 — Critically analyzed the assumptions and experimental tests distinguishing rate from spike-timing codes.
- **VanRullen, Guyonneau, & Thorpe (2005)**, *[Spike times make sense](https://scholar.google.com/scholar?q=Spike%20times%20make%20sense)*, *Trends in Neurosciences* 28(1), 1–4 — Showed first-spike latency codes enable ultra-fast (~100 ms) visual categorization.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3
- **Compute/Data Efficiency (Comp):** 3.5
- **Energy/Hardware Efficiency (Energy):** 4.5
- **Scientific Discovery (Sci):** 3.75
- **Autonomy/Embodied Control (Auto):** 3.5
- **Tractability (Tract):** 3.5
- **Verifiability (Verif):** 3.25
- **Safety/Alignment/Interpretability (Safety):** 3

---

### NEURO-016 — Nonlinear Mixed Selectivity and High-Dimensional Cognitive Geometry

- **Discipline:** Neuroscience
- **Subfield:** Cognitive & Systems Neuroscience
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2–5 years
- **Priority Score:** 3.76 / 5.00 *(Cap: 3.75, Comp: 3.75, Energy: 3.25, Sci: 4, Auto: 3.75, Tract: 4, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Representational Geometry & Compositionality | Research Maturity: Well-Established Phenomenon / Active Geometry & Readout Theory | AI Relevance: High (Superposition, Polysemanticity & Linear Readout Expressivity) | Evidence Quality: High (Nature 2013, Neuron 2024)

#### 1. Core Problem Statement
Prefrontal and associative cortical neurons exhibit **nonlinear mixed selectivity**—responding to idiosyncratic nonlinear conjunctions of task variables rather than pure, disentangled features. While this expands representational dimensionality so simple linear readouts can implement arbitrary task rules, it also risks overfitting and poor out-of-distribution generalization. How the brain balances high-dimensional mixed selectivity (for flexibility) against low-dimensional abstraction (for generalization) remains open.

#### 2. Current State of Knowledge & Key Literature
- **Rigotti, Barak, Warden, Wang, Daw, Miller, & Fusi (2013)**, *[The importance of mixed selectivity in complex cognitive tasks](https://scholar.google.com/scholar?q=The%20importance%20of%20mixed%20selectivity%20in%20complex%20cognitive%20tasks)*, *Nature* 497, 585–590 — Proved nonlinear mixed selectivity maximizes linear separability of task combinations and collapses on error trials.
- **Tye, Miller, Taschbach, Benna, Rigotti, & Fusi (2024)**, *[Mixed selectivity: Cellular computations for complexity](https://scholar.google.com/scholar?q=Mixed%20selectivity%3A%20Cellular%20computations%20for%20complexity)*, *Neuron* 112(14), 2289–2303 — Synthesized cellular mechanisms and geometric tradeoffs between disentangled vs. high-dimensional representations.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3.75
- **Compute/Data Efficiency (Comp):** 3.75
- **Energy/Hardware Efficiency (Energy):** 3.25
- **Scientific Discovery (Sci):** 4
- **Autonomy/Embodied Control (Auto):** 3.75
- **Tractability (Tract):** 4
- **Verifiability (Verif):** 4
- **Safety/Alignment/Interpretability (Safety):** 4.25

---

### NEURO-017 — Metabolic Constraints, Communication-vs-Computation Costs, and ~20W Brain Efficiency

- **Discipline:** Neuroscience
- **Subfield:** Neuroenergetics & Systems Neuroscience
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** EMERGING
- **AI Relevance:** VERY HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–7 years
- **Priority Score:** 4.06 / 5.00 *(Cap: 3.5, Comp: 4.25, Energy: 5, Sci: 4, Auto: 4, Tract: 3.75, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Energy-Optimal Architecture & Communication Compression | Research Maturity: Quantitative Energy Audits Available / Algorithmic Translation Early | AI Relevance: Very High (Breaking the Interconnect & Energy Wall in AI Hardware) | Evidence Quality: High (PNAS 2021, Attwell & Laughlin 2001)

#### 1. Core Problem Statement
The human brain performs general intelligence on ~20 watts. Metabolic audits reveal that **communication** (axonal action potentials and synaptic transmission) consumes ~35x more ATP than local intracellular **computation** in human cortex—mirroring modern AI clusters where data movement across HBM and interconnects dominates energy over FLOPs. How neural circuits co-optimize coding, wiring topology, quantization, and sparsity under severe communication-energy constraints remains incompletely understood.

#### 2. Current State of Knowledge & Key Literature
- **Levy & Calvert (2021)**, *[Communication consumes 35 times more energy than computation in the human cortex, but both costs are needed to predict synapse number](https://scholar.google.com/scholar?q=Communication%20consumes%2035%20times%20more%20energy%20than%20computation%20in%20the%20human%20cortex%2C%20but%20both%20costs%20are%20needed%20to%20predict%20synapse%20number)*, *PNAS* 118(18):e2008173118 — Quantified the 35:1 communication-to-computation ATP ratio and showed energy optimization predicts cortical synapse counts.
- **Attwell & Laughlin (2001)**, *[An energy budget for signaling in the grey matter of the brain](https://scholar.google.com/scholar?q=An%20energy%20budget%20for%20signaling%20in%20the%20grey%20matter%20of%20the%20brain)*, *Journal of Cerebral Blood Flow & Metabolism* 21(10), 1133–1145 — Foundational cellular ATP budget.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3.5
- **Compute/Data Efficiency (Comp):** 4.25
- **Energy/Hardware Efficiency (Energy):** 5
- **Scientific Discovery (Sci):** 4
- **Autonomy/Embodied Control (Auto):** 4
- **Tractability (Tract):** 3.75
- **Verifiability (Verif):** 4
- **Safety/Alignment/Interpretability (Safety):** 3

---

### NEURO-018 — Low-Dimensional Neural Manifolds and Cross-Subject Latent Dynamics

- **Discipline:** Neuroscience
- **Subfield:** Motor & Systems Neuroscience
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2–4 years
- **Priority Score:** 3.76 / 5.00 *(Cap: 3.5, Comp: 3.75, Energy: 3.5, Sci: 4, Auto: 4, Tract: 4, Verif: 3.75)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Dynamical Systems & Population Latent Representations | Research Maturity: Strong Empirical Support / Active Foundation-Model Translation | AI Relevance: High (Brain Foundation Models, BCI Decoding & Modular Latent Spaces) | Evidence Quality: High (Neuron 2017, Nature Neuroscience 2020)

#### 1. Core Problem Statement
Although cortical regions contain millions of neurons, task-related population activity is consistently constrained to low-dimensional **neural manifolds** spanned by correlated neural modes. How the brain structures these manifolds to permit rapid skill learning *within* the existing manifold while resisting learning *outside* it—and whether universal canonical manifold geometries exist across individuals and species—remains an open question.

#### 2. Current State of Knowledge & Key Literature
- **Gallego, Perich, Miller, & Solla (2017)**, *[Neural manifolds for the control of movement](https://scholar.google.com/scholar?q=Neural%20manifolds%20for%20the%20control%20of%20movement)*, *Neuron* 94(5), 978–984 — Conceptualized motor cortex control via low-dimensional neural modes.
- **Sadtler et al. (2014)**, *[Neural constraints on learning](https://scholar.google.com/scholar?q=Neural%20constraints%20on%20learning)*, *Nature* 512, 423–426 — Showed via BCI experiments that animals rapidly learn perturbations within the intrinsic manifold but struggle with out-of-manifold mappings.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3.5
- **Compute/Data Efficiency (Comp):** 3.75
- **Energy/Hardware Efficiency (Energy):** 3.5
- **Scientific Discovery (Sci):** 4
- **Autonomy/Embodied Control (Auto):** 4
- **Tractability (Tract):** 4
- **Verifiability (Verif):** 3.75
- **Safety/Alignment/Interpretability (Safety):** 3.5

---

### NEURO-019 — Prefrontal-Basal Ganglia Gating of Working Memory and Action Selection

- **Discipline:** Neuroscience
- **Subfield:** Cognitive Control & Subcortical Circuits
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–6 years
- **Priority Score:** 3.85 / 5.00 *(Cap: 4, Comp: 3.75, Energy: 3.75, Sci: 3.75, Auto: 4.25, Tract: 3.75, Verif: 3.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Executive Control & Dynamic Routing | Research Maturity: Strong Computational Models (PBWM) / Active Circuit Testing | AI Relevance: High (Selective Memory Updating, Hierarchical Control & Tool Use) | Evidence Quality: High (Neural Computation 2006 & Basal Ganglia physiology)

#### 1. Core Problem Statement
To solve complex sequential tasks without a central "homunculus," the brain must selectively decide *what* enters working memory, *when* to maintain it against distractors, and *when* to clear or output it. The Prefrontal-Basal Ganglia Working Memory (PBWM) framework proposes that striatal Go/NoGo pathways learn to gate prefrontal stripes via dopamine reinforcement learning, yet how multiple nested corticostriatal loops coordinate hierarchical subgoals at scale remains unresolved.

#### 2. Current State of Knowledge & Key Literature
- **O'Reilly & Frank (2006)**, *[Making working memory work: A computational model of learning in the prefrontal cortex and basal ganglia](https://scholar.google.com/scholar?q=Making%20working%20memory%20work%3A%20A%20computational%20model%20of%20learning%20in%20the%20prefrontal%20cortex%20and%20basal%20ganglia)*, *Neural Computation* 18(2), 283–328 — Formalized the PBWM actor-critic gating model without a homunculus.
- **Frank, Loughry, & O'Reilly (2001)**, *[Interactions between frontal cortex and basal ganglia in working memory: a computational model](https://scholar.google.com/scholar?q=Interactions%20between%20frontal%20cortex%20and%20basal%20ganglia%20in%20working%20memory%3A%20a%20computational%20model)*, *Cognitive, Affective, & Behavioral Neuroscience* 1, 137–160 — Early basal ganglia gating model.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 4
- **Compute/Data Efficiency (Comp):** 3.75
- **Energy/Hardware Efficiency (Energy):** 3.75
- **Scientific Discovery (Sci):** 3.75
- **Autonomy/Embodied Control (Auto):** 4.25
- **Tractability (Tract):** 3.75
- **Verifiability (Verif):** 3.5
- **Safety/Alignment/Interpretability (Safety):** 3.75

---

### NEURO-020 — Distributional Reinforcement Learning and Dopaminergic Risk Coding

- **Discipline:** Neuroscience
- **Subfield:** Decision Neuroscience & Computational RL
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2–5 years
- **Priority Score:** 3.78 / 5.00 *(Cap: 3.75, Comp: 3.75, Energy: 3.25, Sci: 4, Auto: 4, Tract: 4, Verif: 3.75)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Value Representation & Risk-Sensitive Decision Making | Research Maturity: Landmark Empirical Discovery (Nature 2020) / Active Follow-up | AI Relevance: High (Risk-Aware RL & Multi-Objective Value Learning) | Evidence Quality: Very High (Nature 2020)

#### 1. Core Problem Statement
Classical RL and neuroscience assumed midbrain dopamine neurons broadcast a single scalar Reward Prediction Error (RPE) reflecting the *expected mean* reward. Dabney et al. (2020) discovered that individual VTA dopamine neurons instead encode distinct **quantiles** of the full reward probability distribution (distributional RL). How downstream striatal circuits read out, integrate, and act upon this full reward distribution—and how distributional coding interacts with risk sensitivity and exploration—remains open.

#### 2. Current State of Knowledge & Key Literature
- **Dabney, Kurth-Nelson, Uchida, Starkweather, Hassabis, Munos, & Botvinick (2020)**, *[A distributional code for value in dopamine-based reinforcement learning](https://scholar.google.com/scholar?q=A%20distributional%20code%20for%20value%20in%20dopamine-based%20reinforcement%20learning)*, *Nature* 577, 671–675 — Demonstrated asymmetric optimistic/pessimistic scaling across VTA dopamine neurons matching expectile/quantile distributional RL.
- **Bellemare, Dabney, & Munos (2017)**, *[A distributional perspective on reinforcement learning](https://scholar.google.com/scholar?q=A%20distributional%20perspective%20on%20reinforcement%20learning)*, *ICML* — Introduced C51 distributional RL in AI.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3.75
- **Compute/Data Efficiency (Comp):** 3.75
- **Energy/Hardware Efficiency (Energy):** 3.25
- **Scientific Discovery (Sci):** 4
- **Autonomy/Embodied Control (Auto):** 4
- **Tractability (Tract):** 4
- **Verifiability (Verif):** 3.75
- **Safety/Alignment/Interpretability (Safety):** 4

---

### NEURO-021 — Neuromodulatory Control of Uncertainty, Exploration-Exploitation, and Meta-Learning

- **Discipline:** Neuroscience
- **Subfield:** Neuromodulation & Computational Psychiatry
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** VERY HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–6 years
- **Priority Score:** 3.93 / 5.00 *(Cap: 4, Comp: 4, Energy: 3.75, Sci: 4, Auto: 4.25, Tract: 3.75, Verif: 3.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Meta-Learning & Adaptive Gain Control | Research Maturity: Influential Normative Theories / Active Circuit Dissection | AI Relevance: Very High (Adaptive Learning Rates, Exploration & Context-Switch Detection) | Evidence Quality: High (Neuron 2005, Annual Review of Neuroscience 2005)

#### 1. Core Problem Statement
To survive in non-stationary environments, brains must dynamically tune learning rates, sensory gain, and the exploration-exploitation tradeoff. Normative models propose that **norepinephrine** (LC-NE) signals *unexpected uncertainty* (context switches) and regulates tonic exploration vs. phasic exploitation, while **acetylcholine** (ACh) signals *expected uncertainty* (cue unreliability). How these interacting neuromodulators—alongside serotonin and dopamine—coordinate global meta-learning across cortex without destabilizing prior knowledge remains unresolved.

#### 2. Current State of Knowledge & Key Literature
- **Yu & Dayan (2005)**, *[Uncertainty, neuromodulation, and attention](https://scholar.google.com/scholar?q=Uncertainty%2C%20neuromodulation%2C%20and%20attention)*, *Neuron* 46(4), 681–692 — Formalized Bayesian dissociation between ACh (expected uncertainty) and NE (unexpected uncertainty / neural interrupt).
- **Aston-Jones & Cohen (2005)**, *[An integrative theory of locus coeruleus-norepinephrine function: adaptive gain and optimal performance](https://scholar.google.com/scholar?q=An%20integrative%20theory%20of%20locus%20coeruleus-norepinephrine%20function%3A%20adaptive%20gain%20and%20optimal%20performance)*, *Annual Review of Neuroscience* 28, 403–450 — Proposed phasic LC-NE drives exploitation while tonic LC-NE drives exploration.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 4
- **Compute/Data Efficiency (Comp):** 4
- **Energy/Hardware Efficiency (Energy):** 3.75
- **Scientific Discovery (Sci):** 4
- **Autonomy/Embodied Control (Auto):** 4.25
- **Tractability (Tract):** 3.75
- **Verifiability (Verif):** 3.5
- **Safety/Alignment/Interpretability (Safety):** 3.5

---

### NEURO-022 — Tolman-Eichenbaum Relational Maps and Structural Generalization

- **Discipline:** Neuroscience
- **Subfield:** Hippocampal-Entorhinal Systems & Cognitive Maps
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** VERY HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–6 years
- **Priority Score:** 4.00 / 5.00 *(Cap: 4.25, Comp: 4.25, Energy: 3.5, Sci: 4, Auto: 4.25, Tract: 3.75, Verif: 3.75)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Relational Reasoning & World Modeling | Research Maturity: Strong Computational & Empirical Synthesis (Cell 2020) | AI Relevance: Very High (Zero-Shot Structural Generalization & Abstract World Models) | Evidence Quality: Very High (Cell 2020)

#### 1. Core Problem Statement
The hippocampal-entorhinal formation supports both spatial navigation (place cells, grid cells) and abstract non-spatial relational reasoning (social hierarchies, conceptual spaces). The Tolman-Eichenbaum Machine (TEM) proposes that medial entorhinal cortex (MEC) encodes factorized structural/transition bases while hippocampus binds structure to sensory observations. How this factorized relational machinery scales to arbitrary, deeply nested, or continuous real-world causal graphs remains an open problem.

#### 2. Current State of Knowledge & Key Literature
- **Whittington, Muller, Mark, Chen, Barry, Burgess, & Behrens (2020)**, *[The Tolman-Eichenbaum Machine: Unifying space and relational memory through generalization in the hippocampal formation](https://scholar.google.com/scholar?q=The%20Tolman-Eichenbaum%20Machine%3A%20Unifying%20space%20and%20relational%20memory%20through%20generalization%20in%20the%20hippocampal%20formation)*, *Cell* 183(5), 1249–1263 — Unified spatial and non-spatial generalization via factorized structural-sensory binding; emergent grid, border, and place cells.
- **Behrens et al. (2018)**, *[What is a cognitive map? Organizing knowledge for flexible behavior](https://scholar.google.com/scholar?q=What%20is%20a%20cognitive%20map%3F%20Organizing%20knowledge%20for%20flexible%20behavior)*, *Neuron* 100(2), 490–509 — Reviewed how cognitive maps generalize across domains.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 4.25
- **Compute/Data Efficiency (Comp):** 4.25
- **Energy/Hardware Efficiency (Energy):** 3.5
- **Scientific Discovery (Sci):** 4
- **Autonomy/Embodied Control (Auto):** 4.25
- **Tractability (Tract):** 3.75
- **Verifiability (Verif):** 3.75
- **Safety/Alignment/Interpretability (Safety):** 3.75

---

### NEURO-023 — Thalamic (Pulvinar / Mediodorsal) Routing and Cortico-Cortical Gating

- **Discipline:** Neuroscience
- **Subfield:** Thalamocortical Systems & Attention
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–6 years
- **Priority Score:** 3.73 / 5.00 *(Cap: 3.75, Comp: 3.75, Energy: 3.75, Sci: 3.75, Auto: 3.75, Tract: 3.75, Verif: 3.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Dynamic Information Routing | Research Maturity: Strong Causal Evidence in Primates/Rodents / Under-Explored in AI | AI Relevance: High (Dynamic Sparse Routing & Context-Dependent Attention) | Evidence Quality: High (Science 2012, Nature Neuroscience 2017/2018)

#### 1. Core Problem Statement
Higher-order thalamic nuclei—such as the pulvinar and mediodorsal (MD) thalamus—do not merely relay sensory inputs; they sit in dense reciprocal loops with cortex, acting as a dynamic "switchboard" that synchronizes cortical areas and gates information transmission based on behavioral goals. How transthalamic routing complements direct cortico-cortical connections—and whether an analogous low-dimensional "routing hub" improves artificial architectures—remains open.

#### 2. Current State of Knowledge & Key Literature
- **Saalmann, Pinsk, Wang, Li, & Kastner (2012)**, *[The pulvinar regulates information transmission between cortical areas based on attention demands](https://scholar.google.com/scholar?q=The%20pulvinar%20regulates%20information%20transmission%20between%20cortical%20areas%20based%20on%20attention%20demands)*, *Science* 337(6095), 753–756 — Showed pulvinar synchronizes V4 and TEO in alpha/beta bands to route attended information.
- **Halassa & Kastner (2017)**, *[Thalamic functions in distributed cognitive control](https://scholar.google.com/scholar?q=Thalamic%20functions%20in%20distributed%20cognitive%20control)*, *Nature Neuroscience* 20, 1669–1679 — Synthesized how MD thalamus and pulvinar provide gain control and flexible switching across cortical ensembles.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3.75
- **Compute/Data Efficiency (Comp):** 3.75
- **Energy/Hardware Efficiency (Energy):** 3.75
- **Scientific Discovery (Sci):** 3.75
- **Autonomy/Embodied Control (Auto):** 3.75
- **Tractability (Tract):** 3.75
- **Verifiability (Verif):** 3.5
- **Safety/Alignment/Interpretability (Safety):** 3.5

---

### NEURO-024 — Active Inference, Expected Free Energy, and Unified Perception-Action

- **Discipline:** Neuroscience
- **Subfield:** Theoretical & Computational Neuroscience
- **Problem Category:** Scientific open problem
- **Status:** ACTIVE RESEARCH
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** HIGH
- **Evidence Quality:** MEDIUM
- **Timeline Outlook:** 4–8 years
- **Priority Score:** 3.68 / 5.00 *(Cap: 3.75, Comp: 3.75, Energy: 3.25, Sci: 3.75, Auto: 4.25, Tract: 3.5, Verif: 3.25)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Unified Objective Functions for Embodied Agents | Research Maturity: Mature Mathematical Formalism / Early Deep-RL Scaling | AI Relevance: High (Principled Exploration-Exploitation & Epistemic Curiosity) | Evidence Quality: Moderate-High (Extensive theoretical literature; mixed empirical specificity)

#### 1. Core Problem Statement
Active inference proposes that perception, learning, and action all emerge from a single objective: minimizing **variational free energy** (for inference) and **expected free energy** (for planning), naturally unifying pragmatic reward-seeking with epistemic information-gain (curiosity). Whether the brain literally computes expected free energy—and whether active inference can scale beyond low-dimensional POMDPs to high-dimensional robotics and open-ended environments—remains an open challenge.

#### 2. Current State of Knowledge & Key Literature
- **Friston, FitzGerald, Rigoli, Schwartenbeck, & Pezzulo (2017)**, *[Active inference: A process theory](https://scholar.google.com/scholar?q=Active%20inference%3A%20A%20process%20theory)*, *Neural Computation* 29(1), 1–49 — Mapped variational free-energy minimization onto neuronal message passing and dopaminergic/cholinergic dynamics.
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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3.75
- **Compute/Data Efficiency (Comp):** 3.75
- **Energy/Hardware Efficiency (Energy):** 3.25
- **Scientific Discovery (Sci):** 3.75
- **Autonomy/Embodied Control (Auto):** 4.25
- **Tractability (Tract):** 3.5
- **Verifiability (Verif):** 3.25
- **Safety/Alignment/Interpretability (Safety):** 3.75

---

### NEURO-025 — Hierarchical Reinforcement Learning, Options, and Rostro-Caudal Prefrontal Gradients

- **Discipline:** Neuroscience
- **Subfield:** Decision Neuroscience & Executive Control
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** VERY HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–7 years
- **Priority Score:** 3.96 / 5.00 *(Cap: 4.25, Comp: 4, Energy: 3.5, Sci: 3.75, Auto: 4.5, Tract: 3.75, Verif: 3.75)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Temporal Abstraction & Hierarchical Planning | Research Maturity: Influential Conceptual Mapping / Early Circuit Mechanisms | AI Relevance: Very High (Long-Horizon Agentic Planning & Reusable Subroutines) | Evidence Quality: High (Cognition 2009 & neuroimaging/electrophysiology)

#### 1. Core Problem Statement
Animals effortlessly decompose multi-step goals into reusable, temporally extended subroutines ("options" in Hierarchical RL), organized along a rostro-caudal gradient in prefrontal cortex (more abstract goals anteriorly, concrete motor plans posteriorly). How the brain autonomously *discovers* useful subgoals/options from unstructured experience—and learns option-level credit assignment across nested timescales—remains an open problem in both neuroscience and AI.

#### 2. Current State of Knowledge & Key Literature
- **Botvinick, Niv, & Barto (2009)**, *[Hierarchically organized behavior and its neural foundations: A reinforcement-learning perspective](https://scholar.google.com/scholar?q=Hierarchically%20organized%20behavior%20and%20its%20neural%20foundations%3A%20A%20reinforcement-learning%20perspective)*, *Cognition* 113(3), 262–280 — Mapped the RL options framework onto prefrontal-striatal hierarchies and dopaminergic subgoal RPEs.
- **Badre & Nee (2018)**, *[Frontal cortex and the hierarchical control of behavior](https://scholar.google.com/scholar?q=Frontal%20cortex%20and%20the%20hierarchical%20control%20of%20behavior)*, *Trends in Cognitive Sciences* 22(2), 170–188 — Refined the functional organization of rostro-caudal prefrontal abstraction.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 4.25
- **Compute/Data Efficiency (Comp):** 4
- **Energy/Hardware Efficiency (Energy):** 3.5
- **Scientific Discovery (Sci):** 3.75
- **Autonomy/Embodied Control (Auto):** 4.5
- **Tractability (Tract):** 3.75
- **Verifiability (Verif):** 3.75
- **Safety/Alignment/Interpretability (Safety):** 3.75

---

### NEURO-026 — Successor Representations and Predictive Cognitive Maps

- **Discipline:** Neuroscience
- **Subfield:** Hippocampal Systems & Reinforcement Learning
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2–5 years
- **Priority Score:** 3.89 / 5.00 *(Cap: 3.75, Comp: 4, Energy: 3.75, Sci: 3.75, Auto: 4.25, Tract: 4, Verif: 3.75)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Model-Based / Model-Free Hybrid Planning | Research Maturity: Strong Empirical & Computational Support (Nature Neuroscience 2017) | AI Relevance: High (Fast Re-Planning Under Shifting Goals & Latent Transition Maps) | Evidence Quality: High (Dayan 1993, Stachenfeld et al. 2017)

#### 1. Core Problem Statement
Pure model-free RL is fast but inflexible when rewards change; pure model-based tree search is flexible but computationally prohibitive over long horizons. The **Successor Representation (SR)** bridges both by caching expected discounted future state occupancies ($M = (I - \gamma T)^{-1}$), allowing instant value recomputation via $V = M R$ when rewards shift. How hippocampal-entorhinal circuits learn, compress, and generalize SRs across continuous, high-dimensional state spaces—and combine them with full model-based replay when transition structure itself changes—remains open.

#### 2. Current State of Knowledge & Key Literature
- **Stachenfeld, Botvinick, & Gershman (2017)**, *[The hippocampus as a predictive map](https://scholar.google.com/scholar?q=The%20hippocampus%20as%20a%20predictive%20map)*, *Nature Neuroscience* 20, 845–853 — Showed hippocampal place fields exhibit asymmetric skewing and clustering around bottlenecks predicted by the Successor Representation.
- **Dayan (1993)**, *[Improving generalization for temporal difference learning: the successor representation](https://scholar.google.com/scholar?q=Improving%20generalization%20for%20temporal%20difference%20learning%3A%20the%20successor%20representation)*, *Neural Computation* 5(4), 613–624 — Introduced the SR formalism.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3.75
- **Compute/Data Efficiency (Comp):** 4
- **Energy/Hardware Efficiency (Energy):** 3.75
- **Scientific Discovery (Sci):** 3.75
- **Autonomy/Embodied Control (Auto):** 4.25
- **Tractability (Tract):** 4
- **Verifiability (Verif):** 3.75
- **Safety/Alignment/Interpretability (Safety):** 3.5

---

### NEURO-027 — Efference Copy, Internal Forward Models, and Cerebellar-Cortical Prediction

- **Discipline:** Neuroscience
- **Subfield:** Sensorimotor Control & Cerebellar Physiology
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–6 years
- **Priority Score:** 3.81 / 5.00 *(Cap: 3.5, Comp: 3.75, Energy: 3.75, Sci: 3.75, Auto: 4.5, Tract: 3.75, Verif: 3.75)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Predictive State Estimation & Embodied Control | Research Maturity: Classic Motor Theory / Emerging Cognitive Evidence | AI Relevance: High (Low-Latency Robotics Control & World-Model State Estimation) | Evidence Quality: High (Nature Reviews Neuroscience 2008/2011, Nature 2017)

#### 1. Core Problem Statement
Biological sensory feedback is slow (tens to hundreds of milliseconds), yet animals execute rapid, fluid movements and distinguish self-generated sensations from external events using **efference copies** routed into **internal forward models** (primarily in the cerebellum). Recently, cerebellar circuits have been shown to encode cognitive and reward expectations as well. How cerebro-cerebellar loops implement general-purpose, ultra-fast forward models for both motor control and abstract cognitive state transitions remains an open problem.

#### 2. Current State of Knowledge & Key Literature
- **Wolpert, Diedrichsen, & Flanagan (2011)**, *[Principles of sensorimotor learning](https://scholar.google.com/scholar?q=Principles%20of%20sensorimotor%20learning)*, *Nature Reviews Neuroscience* 12, 739–751 — Synthesized forward/inverse internal models, sensory prediction errors, and state estimation.
- **Crapse & Sommer (2008)**, *[Corollary discharge across the animal kingdom](https://scholar.google.com/scholar?q=Corollary%20discharge%20across%20the%20animal%20kingdom)*, *Nature Reviews Neuroscience* 9, 587–600 — Mapped corollary discharge circuits across species.
- **Wagner, Kim, Savall, Schnitzer, & Luo (2017)**, *[Cerebellar granule cells encode the expectation of reward](https://scholar.google.com/scholar?q=Cerebellar%20granule%20cells%20encode%20the%20expectation%20of%20reward)*, *Nature* 544, 96–100; **Wagner & Luo (2020)**, *Trends in Neurosciences* — Extended cerebellar predictive coding into cognitive domains.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3.5
- **Compute/Data Efficiency (Comp):** 3.75
- **Energy/Hardware Efficiency (Energy):** 3.75
- **Scientific Discovery (Sci):** 3.75
- **Autonomy/Embodied Control (Auto):** 4.5
- **Tractability (Tract):** 3.75
- **Verifiability (Verif):** 3.75
- **Safety/Alignment/Interpretability (Safety):** 3.25

---

### NEURO-028 — Developmental Critical Periods, Molecular Brakes, and Staged Curriculum Plasticity

- **Discipline:** Neuroscience
- **Subfield:** Developmental Neurobiology
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–7 years
- **Priority Score:** 3.58 / 5.00 *(Cap: 3.25, Comp: 3.75, Energy: 3.25, Sci: 4, Auto: 3.5, Tract: 3.75, Verif: 3.75)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Curriculum Learning & Plasticity Scheduling | Research Maturity: Well-Characterized Cellular Triggers/Brakes / Early AI Analogues | AI Relevance: Medium-High (Staged Pretraining-to-Fine-Tuning & Plasticity Decay) | Evidence Quality: High (Nature Reviews Neuroscience 2005)

#### 1. Core Problem Statement
Developing brains open **critical periods** of heightened structural plasticity—triggered by maturation of fast-spiking parvalbumin ($PV^+$) inhibitory interneurons—and subsequently close them using structural "brakes" like perineuronal nets (PNNs) and myelin-associated inhibitors, locking in foundational sensory/language representations while permitting restricted adult plasticity. Why biological intelligence requires sequential critical periods rather than uniform lifelong plasticity—and how staged plasticity schedules might prevent early overfitting or late-stage forgetting in AI—remains open.

#### 2. Current State of Knowledge & Key Literature
- **Hensch (2005)**, *[Critical period plasticity in local cortical circuits](https://scholar.google.com/scholar?q=Critical%20period%20plasticity%20in%20local%20cortical%20circuits)*, *Nature Reviews Neuroscience* 6, 877–888 — Established E/I balance ($PV^+$ maturation) as the trigger and PNNs as structural brakes for critical periods.
- **Achille, Rovere, & Soatto (2019)**, *[Critical learning periods in deep networks](https://scholar.google.com/scholar?q=Critical%20learning%20periods%20in%20deep%20networks)*, *ICLR* — Showed deep CNNs exhibit analogous "critical periods" where early sensory deficits permanently impair final performance.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3.25
- **Compute/Data Efficiency (Comp):** 3.75
- **Energy/Hardware Efficiency (Energy):** 3.25
- **Scientific Discovery (Sci):** 4
- **Autonomy/Embodied Control (Auto):** 3.5
- **Tractability (Tract):** 3.75
- **Verifiability (Verif):** 3.75
- **Safety/Alignment/Interpretability (Safety):** 3.25

---

### NEURO-029 — The Genomic Bottleneck: Innate Wiring Priors vs. Experience-Driven Learning

- **Discipline:** Neuroscience
- **Subfield:** Evolutionary & Developmental Neurobiology
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** VERY HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 4–8 years
- **Priority Score:** 3.98 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 3.75, Sci: 4, Auto: 4.25, Tract: 3.5, Verif: 3.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Inductive Biases & Neural Architecture Compression | Research Maturity: Influential Theoretical Critique (Nature Communications 2019) / Active Modeling | AI Relevance: Very High (Few-Shot Generalization & Compressed Architectural Priors) | Evidence Quality: High (Nature Communications 2019 + developmental neurobiology)

#### 1. Core Problem Statement
Animals exhibit complex, adaptive behaviors almost immediately after birth (precocial locomotion, innate avoidance, rapid few-shot learning) despite the genome (~$10^9$ bits) being orders of magnitude too small to specify ~$10^{14}$ individual synaptic weights. Zador (2019) termed this the **genomic bottleneck**: evolution must compress wiring rules and inductive biases into compact developmental programs that self-assemble functional circuits. What mathematical form these compressed wiring rules take—and how to discover analogous developmental priors for AI—remains an open frontier.

#### 2. Current State of Knowledge & Key Literature
- **Zador (2019)**, *[A critique of pure learning and what artificial neural networks can learn from animal brains](https://scholar.google.com/scholar?q=A%20critique%20of%20pure%20learning%20and%20what%20artificial%20neural%20networks%20can%20learn%20from%20animal%20brains)*, *Nature Communications* 10, 3770 — Argued that animal rapid learning depends on evolutionarily encoded wiring rules compressed through the genomic bottleneck rather than *tabula rasa* unsupervised learning.
- **Koulakov, Shuvaev, Lachi, & Zador (2021)**, *[Encoding innate ability through a genomic bottleneck](https://scholar.google.com/scholar?q=Encoding%20innate%20ability%20through%20a%20genomic%20bottleneck)*, *bioRxiv* / *PNAS* (preprint-to-paper line) — Formalized low-rank/bilinear developmental weight compression.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 4
- **Compute/Data Efficiency (Comp):** 4.5
- **Energy/Hardware Efficiency (Energy):** 3.75
- **Scientific Discovery (Sci):** 4
- **Autonomy/Embodied Control (Auto):** 4.25
- **Tractability (Tract):** 3.5
- **Verifiability (Verif):** 3.5
- **Safety/Alignment/Interpretability (Safety):** 3.5

---

### NEURO-030 — Multimodal Sensory Binding and Communication Through Coherence

- **Discipline:** Neuroscience
- **Subfield:** Sensory Integration & Oscillatory Dynamics
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–7 years
- **Priority Score:** 3.55 / 5.00 *(Cap: 3.5, Comp: 3.5, Energy: 3.5, Sci: 3.75, Auto: 3.75, Tract: 3.5, Verif: 3.25)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Dynamic Feature Binding & Cross-Modal Alignment | Research Maturity: Decades of Empirical Correlates / Causal Sufficiency Contested | AI Relevance: Medium-High (Dynamic Compositional Binding Without Quadratic Cross-Attention) | Evidence Quality: High (Neuron 2015, Nature Reviews Neuroscience 2001)

#### 1. Core Problem Statement
The brain processes visual, auditory, tactile, and semantic features in anatomically segregated areas, yet integrates them into unified, compositional objects without confounding simultaneous items ("the binding problem"). Whether this relies primarily on **oscillatory synchrony / Communication Through Coherence (CTC)** (gamma/beta phase-locking), spatial/feature attention, or high-dimensional conjunctive coding—and how distributed dynamic binding operates without exploding parameter count—remains unresolved.

#### 2. Current State of Knowledge & Key Literature
- **Fries (2015)**, *[Rhythms for cognition: communication through coherence](https://scholar.google.com/scholar?q=Rhythms%20for%20cognition%3A%20communication%20through%20coherence)*, *Neuron* 88(1), 220–235 — Proposed rhythmic excitability windows synchronize sender and receiver populations to route and bind distributed information.
- **Engel, Fries, & Singer (2001)**, *[Dynamic predictions: oscillations and synchrony in top-down processing](https://scholar.google.com/scholar?q=Dynamic%20predictions%3A%20oscillations%20and%20synchrony%20in%20top-down%20processing)*, *Nature Reviews Neuroscience* 2, 704–716 — Reviewed temporal binding-by-synchrony.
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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3.5
- **Compute/Data Efficiency (Comp):** 3.5
- **Energy/Hardware Efficiency (Energy):** 3.5
- **Scientific Discovery (Sci):** 3.75
- **Autonomy/Embodied Control (Auto):** 3.75
- **Tractability (Tract):** 3.5
- **Verifiability (Verif):** 3.25
- **Safety/Alignment/Interpretability (Safety):** 3.5

---

### NEURO-031 — Neural Criticality and Homeostatic Tuning to the Edge of Chaos

- **Discipline:** Neuroscience
- **Subfield:** Theoretical & Systems Neuroscience
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** MODERATE
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–6 years
- **Priority Score:** 3.49 / 5.00 *(Cap: 3.25, Comp: 3.5, Energy: 3.5, Sci: 4, Auto: 3.25, Tract: 3.5, Verif: 3.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Dynamical Regimes & Information Transmission | Research Maturity: Strong In Vivo Evidence (Neuron 2019) / Causal Necessity Debated | AI Relevance: Medium (Self-Tuning Recurrent Stability & Maximal Dynamic Range) | Evidence Quality: High (J. Neurosci 2003, Neuron 2019)

#### 1. Core Problem Statement
Cortical networks exhibit power-law **neuronal avalanches** characteristic of systems poised near a critical phase transition ("edge of chaos"), and Ma et al. (2019) demonstrated that living cortex actively homeostatically re-tunes itself back to criticality after sensory perturbation—independently of mean firing rates. Why criticality is actively defended as a homeostatic setpoint, what exact computational quantities it optimizes in behaving animals, and how to build self-tuning critical dynamics into deep recurrent AI remain open.

#### 2. Current State of Knowledge & Key Literature
- **Ma, Turrigiano, Wessel, & Hengen (2019)**, *[Cortical circuit dynamics are homeostatically tuned to criticality in vivo](https://scholar.google.com/scholar?q=Cortical%20circuit%20dynamics%20are%20homeostatically%20tuned%20to%20criticality%20in%20vivo)*, *Neuron* 104(4), 655–664 — Proved criticality is an actively regulated homeostatic setpoint in freely behaving rodents.
- **Beggs & Plenz (2003)**, *[Neuronal avalanches in neocortical circuits](https://scholar.google.com/scholar?q=Neuronal%20avalanches%20in%20neocortical%20circuits)*, *Journal of Neuroscience* 23(35), 11167–11177 — First experimental observation of power-law neuronal avalanches in cortex.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3.25
- **Compute/Data Efficiency (Comp):** 3.5
- **Energy/Hardware Efficiency (Energy):** 3.5
- **Scientific Discovery (Sci):** 4
- **Autonomy/Embodied Control (Auto):** 3.25
- **Tractability (Tract):** 3.5
- **Verifiability (Verif):** 3.5
- **Safety/Alignment/Interpretability (Safety):** 3

---

### NEURO-032 — Connectome-to-Function Indeterminacy: Neuromodulation and Dynamics on Fixed Anatomy

- **Discipline:** Neuroscience
- **Subfield:** Connectomics & Circuit Dynamics
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** ESTABLISHED
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–7 years
- **Priority Score:** 3.81 / 5.00 *(Cap: 3.5, Comp: 3.75, Energy: 4, Sci: 4.5, Auto: 3.5, Tract: 3.75, Verif: 3.75)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Structure-Function Mapping & Multifunctional Circuits | Research Maturity: Classic Invertebrate Proof (Bargmann & Marder 2013) + Whole-Brain *Drosophila* Connectome (2024) | AI Relevance: High (Dynamic Weight/State Modulation on Fixed Hardware Topology) | Evidence Quality: Very High (Nature Methods 2013, Nature 2024)

#### 1. Core Problem Statement
With the completion of the whole-brain adult *Drosophila* connectome (~140,000 neurons, >50M synapses; FlyWire, 2024), neuroscience faces **connectome-to-function indeterminacy**: a static wiring diagram alone cannot uniquely predict circuit dynamics or behavior because neuromodulators, extrasynaptic signaling, and intrinsic membrane properties dynamically reconfigure the same physical anatomy into multiple distinct functional circuits. Determining what minimal physiological/modulatory annotations are needed alongside a connectome to predict whole-brain computation remains open.

#### 2. Current State of Knowledge & Key Literature
- **Bargmann & Marder (2013)**, *[From the connectome to brain function](https://scholar.google.com/scholar?q=From%20the%20connectome%20to%20brain%20function)*, *Nature Methods* 10, 483–490 (DOI: [10.1038/nmeth.2451](https://doi.org/10.1038/nmeth.2451)) — Demonstrated in *C. elegans* and crustacean STG that identical wiring diagrams produce radically different outputs under neuromodulation.
- **Dorkenwald et al. & Schlegel et al. (2024)**, *[Neuronal wiring diagram of an adult brain](https://scholar.google.com/scholar?q=Neuronal%20wiring%20diagram%20of%20an%20adult%20brain)* & *[Whole-brain annotation and multi-connectome cell typing of Drosophila](https://scholar.google.com/scholar?q=Whole-brain%20annotation%20and%20multi-connectome%20cell%20typing%20of%20Drosophila)*, *Nature* 634 — Delivered the complete adult *Drosophila* brain connectome (FlyWire).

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3.5
- **Compute/Data Efficiency (Comp):** 3.75
- **Energy/Hardware Efficiency (Energy):** 4
- **Scientific Discovery (Sci):** 4.5
- **Autonomy/Embodied Control (Auto):** 3.5
- **Tractability (Tract):** 3.75
- **Verifiability (Verif):** 3.75
- **Safety/Alignment/Interpretability (Safety):** 3.5

---

### NEURO-033 — Biophysical Detail vs. Abstract Functional Models: Finding the Minimal Computational Abstraction

- **Discipline:** Neuroscience
- **Subfield:** Multi-Scale Computational Neuroscience
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FOUNDATIONAL
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 3–6 years
- **Priority Score:** 3.65 / 5.00 *(Cap: 3.25, Comp: 3.75, Energy: 3.75, Sci: 4.25, Auto: 3.25, Tract: 3.75, Verif: 3.75)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Abstraction Level & Surrogate Modeling | Research Maturity: Long-Standing Methodological Divide / Active ML Surrogate Bridging | AI Relevance: Medium-High (Identifying Which Biological Details Actually Matter for Intelligence) | Evidence Quality: High (Dayan & Abbott; Blue Brain / Allen Institute modeling)

#### 1. Core Problem Statement
Computational neuroscience is split between ultra-detailed biophysical simulations (multi-compartment Hodgkin-Huxley morphologies with dozens of ion channels) and abstract point-neuron/rate models. We still lack a principled theory specifying *which* biophysical details (e.g., dendritic nonlinearities, short-term plasticity, neuromodulatory timescales) are computationally essential for intelligence versus which are evolutionary/metabolic implementation artifacts of wetware.

#### 2. Current State of Knowledge & Key Literature
- **Dayan & Abbott (2001)**, *Theoretical Neuroscience*, MIT Press — Established abstract/analytical modeling principles.
- **Markram et al. (2015)**, *[Reconstruction and simulation of neocortical microcircuitry](https://scholar.google.com/scholar?q=Reconstruction%20and%20simulation%20of%20neocortical%20microcircuitry)*, *Cell* 163(2), 456–492 — Demonstrated bottom-up biophysical reconstruction of a rat somatosensory microcircuit.
- **Beniaguev, Segev, & London (2021)**, *[Single cortical neurons as deep artificial neural networks](https://scholar.google.com/scholar?q=Single%20cortical%20neurons%20as%20deep%20artificial%20neural%20networks)*, *Neuron* 109(17), 2727–2739 — Showed a single biophysically detailed L5 pyramidal neuron requires a 5–8 layer deep temporal CNN to approximate its I/O function.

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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3.25
- **Compute/Data Efficiency (Comp):** 3.75
- **Energy/Hardware Efficiency (Energy):** 3.75
- **Scientific Discovery (Sci):** 4.25
- **Autonomy/Embodied Control (Auto):** 3.25
- **Tractability (Tract):** 3.75
- **Verifiability (Verif):** 3.75
- **Safety/Alignment/Interpretability (Safety):** 3.25

---

### NEURO-034 — Neural Foundation Models and Cross-Species, Single-Spike Population Decoding

- **Discipline:** Neuroscience
- **Subfield:** NeuroAI & Neural Data Science
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** EMERGING
- **AI Relevance:** VERY HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2–4 years
- **Priority Score:** 3.98 / 5.00 *(Cap: 3.75, Comp: 4, Energy: 3.25, Sci: 4.75, Auto: 4, Tract: 4.25, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Scientific Foundation Models & Cross-Subject Generalization | Research Maturity: Early Breakouts (POYO-1, NDT2/3) / Scaling & Causal Validation Ongoing | AI Relevance: Very High (Bidirectional Brain-AI Interfaces & Closed-Loop Scientific Discovery) | Evidence Quality: High (NeurIPS 2023 + arXiv/open-review 2023–2024 preprints)

#### 1. Core Problem Statement
Unlike text or images, neural recordings vary wildly across sessions, subjects, species, recording modalities (Neuropixels, calcium imaging, iEEG), and unaligned neuron identities. Building unified **neural foundation models** that tokenize single spikes or population states across thousands of heterogeneous sessions to discover universal principles of neural dynamics—and enable zero-shot BCI decoding and closed-loop causal perturbation—remains an open challenge.

#### 2. Current State of Knowledge & Key Literature
- **Azabou, Arora, Ganesh, ... Dyer, Richards, Perich, & Lajoie (2023)**, *[A Unified, Scalable Framework for Neural Population Decoding](https://scholar.google.com/scholar?q=A%20Unified%2C%20Scalable%20Framework%20for%20Neural%20Population%20Decoding)* (POYO-1), *NeurIPS 2023* — Introduced spike-level tokenization and Perceiver-IO latent cross-attention across unaligned multi-session primate recordings.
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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3.75
- **Compute/Data Efficiency (Comp):** 4
- **Energy/Hardware Efficiency (Energy):** 3.25
- **Scientific Discovery (Sci):** 4.75
- **Autonomy/Embodied Control (Auto):** 4
- **Tractability (Tract):** 4.25
- **Verifiability (Verif):** 4
- **Safety/Alignment/Interpretability (Safety):** 3.5

---

### NEURO-035 — Global Neuronal Workspace, Conscious Access, and Executive Broadcast

- **Discipline:** Neuroscience
- **Subfield:** Cognitive Neuroscience & Consciousness Science
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** Fundamental unknown (empirical adversarial tests: 5–10 years)
- **Priority Score:** 3.65 / 5.00 *(Cap: 3.5, Comp: 3.5, Energy: 3.25, Sci: 4.5, Auto: 3.75, Tract: 3.5, Verif: 3.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Global Information Routing & Metacognitive Access | Research Maturity: Formalized Competing Theories (GNWT vs. IIT) / Active Empirical Testing | AI Relevance: High (Global Workspace Bottlenecks, Metacognition & AI Safety/Sentience Assessment) | Evidence Quality: Very High (Nature 2025 adversarial collaboration)

#### 1. Core Problem Statement
How distributed unconscious parallel processors in the brain give rise to unified **conscious access**—allowing information to be flexibly reported, held in working memory, and used for deliberate reasoning—remains unresolved. **Global Neuronal Workspace Theory (GNWT)** posits a prefrontal-parietal nonlinear "ignition" and broadcast bottleneck, whereas **Integrated Information Theory (IIT)** posits posterior cortical integrated structure ($\Phi$). Recent adversarial testing (Cogitate Consortium, *Nature* 2025) challenged key predictions of *both* theories, leaving the true computational architecture of conscious access open.

#### 2. Current State of Knowledge & Key Literature
- **Cogitate Consortium (Melloni, Mudrik, Pitts, et al., 2025)**, *[Adversarial testing of global neuronal workspace and integrated information theories of consciousness](https://scholar.google.com/scholar?q=Adversarial%20testing%20of%20global%20neuronal%20workspace%20and%20integrated%20information%20theories%20of%20consciousness)*, *Nature* 642(8066), 133–142 — Preregistered multi-lab fMRI/MEG/iEEG study ($n=256$); challenged IIT's sustained posterior synchronization and GNWT's prefrontal offset ignition and full content representation.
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

#### 9. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
- **Capability Gain (Cap):** 3.5
- **Compute/Data Efficiency (Comp):** 3.5
- **Energy/Hardware Efficiency (Energy):** 3.25
- **Scientific Discovery (Sci):** 4.5
- **Autonomy/Embodied Control (Auto):** 3.75
- **Tractability (Tract):** 3.5
- **Verifiability (Verif):** 3.5
- **Safety/Alignment/Interpretability (Safety):** 4.5
