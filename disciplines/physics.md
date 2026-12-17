# Physics Open Problems (`PHY-001` – `PHY-035`)

> Part of **[202X — Open Problems That Could Accelerate AI Progress](../README.md)**.  
> **Entries:** 35 | **Priority Score Formula:** `0.20*Cap + 0.15*Comp + 0.15*Energy + 0.15*Sci + 0.15*Auto + 0.10*Tract + 0.10*Verif` (all dimensions on a 1–5 scale, max 5.00).

> **Scoring note:** Priority Score uses the seven listed component ratings on a 1–5 scale. Any AI Impact Dimensions section uses the same ratings; any Safety rating is supplemental and unweighted, while cross-domain comments are qualitative.

[← Back to Main Catalogue Overview](../README.md)

---

### PHY-001 — Real-Time Fault-Tolerant Decoding of High-Rate qLDPC Codes Under Circuit-Level Noise

- **Discipline:** Physics
- **Subfield:** Quantum Computing & Quantum Error Correction
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2032
- **Priority Score:** 4.13 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 4, Sci: 4.5, Auto: 3.5, Tract: 4.25, Verif: 4.25)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Scientific Open Problem (Algorithmic-Physical Co-Design) | Research Maturity: Active Frontier | AI Relevance: Direct — Enables compact, fault-tolerant quantum processors for quantum-accelerated linear algebra and quantum chemistry data generation | Evidence Quality: High (peer-reviewed *Nature* 2024 architecture and circuit-level simulations)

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
- Bravyi, S., Cross, A. W., Gambetta, J. M., Maslov, D., Rall, P., & Yoder, T. J. (2024). *High-threshold and low-overhead fault-tolerant quantum memory*. Nature, 627, 778–782. DOI: [10.1038/s41586-024-07107-7](https://doi.org/10.1038/s41586-024-07107-7)

#### 6. Potential Breakthrough Paths
- Localizing qLDPC syndrome extraction using reconfigurable neutral-atom shuttling or 2.5D/3D superconducting couplers.
- Hardware-aware, constant-depth parallel decoders (e.g., localized BP + learned neural post-processing) that suppress trapping sets without full matrix inversion.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 4):** Unlocks logical qubit counts sufficient for fault-tolerant quantum simulation and quantum linear algebra subroutines.
2. **Compute Efficiency (Comp = 4.5):** Cuts physical qubit count by ~10× for equivalent logical error suppression, directly reducing hardware footprint.
3. **Energy Efficiency (Energy = 4):** Avoids the massive cryogenic cooling overhead of million-qubit surface-code architectures.
4. **Scientific Discovery (Sci = 4.5):** Enables exact ground-state and dynamics simulations of catalytic, battery, and pharmaceutical molecules.
5. **Autonomy & Control (Auto = 3.5):** Requires ultra-fast, autonomous real-time feedback loops for syndrome decoding and feed-forward correction.
6. **Tractability (Tract = 4.25):** High momentum across superconducting and neutral-atom hardware teams following 2024 demonstrations.
7. **Verifiability (Verif = 4.25):** Syndrome error rates and logical memory lifetimes are directly benchmarkable in hardware.
8. **Cross-Domain Leverage:** Decoding algorithms overlap directly with machine learning message-passing and graph neural networks.

---

### PHY-002 — Eliminating Magic State Distillation Overhead via In-Place Cultivation and Constant-Time Protocols

- **Discipline:** Physics
- **Subfield:** Quantum Computing & Quantum Error Correction
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** EMERGING
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2031
- **Priority Score:** 3.90 / 5.00 *(Cap: 3.75, Comp: 4.5, Energy: 3.75, Sci: 4, Auto: 3.25, Tract: 4, Verif: 4.25)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Scientific Open Problem | Research Maturity: Emerging / Active Frontier | AI Relevance: Direct — Non-Clifford $T$-gate throughput dictates clock speed and footprint of fault-tolerant quantum accelerators | Evidence Quality: High (peer-reviewed *Quantum* 2019, *PRX Quantum* 2024, and recent arXiv preprints)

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
- Litinski, D. (2019). *Magic State Distillation: Not as Costly as You Think*. Quantum, 3, 205. DOI: [10.22331/q-2019-12-02-205](https://doi.org/10.22331/q-2019-12-02-205)
- Gidney, C., Shutty, N., & Jones, C. (2024). *Magic state cultivation: growing T states as cheap as CNOT gates*. arXiv preprint `[arXiv:2409.17595](https://arxiv.org/abs/2409.17595)`

#### 6. Potential Breakthrough Paths
- Combining hardware erasure conversion (known error locations) with cultivation to boost postselection survival rates.
- Exploiting 3D color codes or qLDPC transversal non-Clifford gates to bypass 2D surface-code topological restrictions.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 3.75):** Determines whether deep quantum circuits (e.g., quantum phase estimation for materials discovery) can execute in practical wall-clock times.
2. **Compute Efficiency (Comp = 4.5):** Eliminates the dominant space-time bottleneck of universal fault-tolerant architectures.
3. **Energy Efficiency (Energy = 3.75):** Shrinks total physical qubit count and cryogenic power per logical $T$-gate.
4. **Scientific Discovery (Sci = 4):** Accelerates quantum chemistry and materials simulations that require millions of $T$-gates.
5. **Autonomy & Control (Auto = 3.25):** Dynamic resource scheduling of probabilistic state preparation factories.
6. **Tractability (Tract = 4):** Directly testable on near-term logical qubit processors with ~50–100 physical qubits.
7. **Verifiability (Verif = 4.25):** State tomography and logical error rate benchmarking provide unambiguous verification.
8. **Cross-Domain Leverage:** Soft-information decoding bridges statistical inference and fault-tolerant control.

---

### PHY-003 — Microscopic Origin and Mitigation of $1/f$ Magnetic Flux Noise in Superconducting Qubits

- **Discipline:** Physics
- **Subfield:** Quantum Computing & Condensed Matter Interfaces
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FOUNDATIONAL
- **AI Relevance:** INDIRECT
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2033
- **Priority Score:** 3.39 / 5.00 *(Cap: 3.25, Comp: 3.5, Energy: 3.25, Sci: 3.75, Auto: 2.75, Tract: 3.5, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Scientific Open Problem (Unresolved Microscopic Physics) | Research Maturity: Long-Standing Unresolved Problem | AI Relevance: Indirect — Governs pure dephasing ($T_\phi$) and two-qubit gate fidelity in tunable superconducting quantum processors | Evidence Quality: High (decades of experimental measurements across labs; *Reviews of Modern Physics* and *PRL* literature)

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
- Kumar, P., Sendelbach, S., Beck, M. A., Freeland, J. W., Wang, Z., Wang, H., Yu, C. C., Wu, R. Q., Pappas, D. P., & McDermott, R. (2016). *Origin and Reduction of $1/f$ Magnetic Flux Noise in Superconducting Devices*. Physical Review Applied, 6, 041001. DOI: [10.1103/PhysRevApplied.6.041001](https://doi.org/10.1103/PhysRevApplied.6.041001)
- Paladino, E., Galperin, Y. M., Falci, G., & Altshuler, B. L. (2014). *$1/f$ noise: Implications for solid-state quantum information*. Reviews of Modern Physics, 86, 361–418. DOI: [10.1103/RevModPhys.86.361](https://doi.org/10.1103/RevModPhys.86.361)

#### 6. Potential Breakthrough Paths
- Surface-sensitive spin-resonance spectroscopy at mK temperatures combined with UHV in-situ surface termination.
- Flux-insensitive circuit topologies (e.g., gradiometric loops, fluxonium at sweet spots) paired with spin-passivated substrates.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 3.25):** Higher $T_2$ coherence directly improves two-qubit gate fidelities below QEC thresholds.
2. **Compute Efficiency (Comp = 3.5):** Reduces physical-to-logical qubit overhead in superconducting quantum processors.
3. **Energy Efficiency (Energy = 3.25):** Fewer physical qubits needed per logical operation reduces cryogenic load.
4. **Scientific Discovery (Sci = 3.75):** Deepens understanding of disordered 2D spin systems and amorphous surface physics.
5. **Autonomy & Control (Auto = 2.75):** Reduces frequency drift, lowering calibration frequency for large qubit arrays.
6. **Tractability (Tract = 3.5):** Amenable to materials screening and surface-science characterization.
7. **Verifiability (Verif = 4):** Directly measurable via Ramsey, spin-echo, and CPMG dephasing spectroscopy.
8. **Cross-Domain Leverage:** Insights into surface spin noise inform magnetic sensors, SQUIDs, and spintronic interfaces.

---

### PHY-004 — Dielectric Two-Level System (TLS) Decoherence and Spectral Diffusion in Amorphous Oxide Interfaces

- **Discipline:** Physics
- **Subfield:** Quantum Computing & Amorphous Solid-State Physics
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FOUNDATIONAL
- **AI Relevance:** INDIRECT
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2032
- **Priority Score:** 3.49 / 5.00 *(Cap: 3.25, Comp: 3.75, Energy: 3.25, Sci: 3.75, Auto: 3, Tract: 3.5, Verif: 4.25)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Scientific Open Problem | Research Maturity: Long-Standing Unresolved Problem | AI Relevance: Indirect — Primary limit on $T_1$ energy relaxation and frequency stability in transmon quantum processors | Evidence Quality: High (extensive circuit-QED spectroscopy and review literature)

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
- Müller, C., Cole, J. H., & Lisenfeld, J. (2019). *Towards understanding two-level-systems in amorphous solids: insights from quantum circuits*. Reports on Progress in Physics, 82(12), 124501. DOI: [10.1088/1361-6633/ab3a7e](https://doi.org/10.1088/1361-6633/ab3a7e)

#### 6. Potential Breakthrough Paths
- Machine-learned interatomic potentials to search amorphous $\text{AlO}_x$ energy landscapes for low-barrier double-well motifs.
- Replacing amorphous $\text{AlO}_x$ barriers with crystalline van der Waals or epitaxial nitride Josephson junctions.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 3.25):** Stabilizes qubit $T_1$ lifetimes, preventing "dropout" qubits in large superconducting arrays.
2. **Compute Efficiency (Comp = 3.75):** Higher baseline gate fidelity reduces required QEC code distance $d$.
3. **Energy Efficiency (Energy = 3.25):** Fewer physical qubits and less frequent recalibration.
4. **Scientific Discovery (Sci = 3.75):** Solves a 50-year-old problem in glassy/amorphous condensed matter physics.
5. **Autonomy & Control (Auto = 3):** Eliminates sudden TLS-induced $T_1$ drops that complicate automated qubit tune-up.
6. **Tractability (Tract = 3.5):** Active materials-science and ML-potential progress.
7. **Verifiability (Verif = 4.25):** Qubits themselves act as single-defect spectrometers for direct validation.
8. **Cross-Domain Leverage:** Reduces dielectric loss in superconducting resonators, kinetic inductance detectors, and cryogenic electronics.

---

### PHY-005 — Cosmic-Ray and Ambient Ionizing Radiation-Induced Correlated Quasiparticle Error Bursts

- **Discipline:** Physics
- **Subfield:** Quantum Computing & Solid-State Quasiparticle Dynamics
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2030
- **Priority Score:** 3.63 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 3.25, Sci: 3.5, Auto: 3.25, Tract: 4, Verif: 4.25)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Both (Unresolved Phonon/Quasiparticle Transport Physics + Engineering Mitigation) | Research Maturity: Active Frontier | AI Relevance: Direct — Correlated multi-qubit error bursts violate standard QEC independence assumptions and can crash logical memories | Evidence Quality: High (peer-reviewed *Nature* 2021 and *Nature Physics* 2022 experimental demonstrations)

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
- Wilen, C. D., et al. (2021). *Correlated charge noise and relaxation errors in superconducting qubits*. Nature, 594, 369–373. DOI: [10.1038/s41586-021-03557-5](https://doi.org/10.1038/s41586-021-03557-5)
- McEwen, M., et al. (2022). *Resolving catastrophic error bursts from cosmic rays in large arrays of superconducting qubits*. Nature Physics, 18, 107–111. DOI: [10.1038/s41567-021-01432-8](https://doi.org/10.1038/s41567-021-01432-8)

#### 6. Potential Breakthrough Paths
- Monolithic phonon-bandgap metamaterials or backside normal-metal/low-gap superconducting "phonon traps" that down-convert pair-breaking phonons below $2\Delta$ before they reach Josephson junctions.
- Distributed multi-chiplet architectures where physical substrate breaks prevent inter-module phonon propagation.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 3.5):** Prevents catastrophic logical qubit resets during long quantum algorithms.
2. **Compute Efficiency (Comp = 4):** Eliminates need for extreme code distances or redundant fault-tolerant checkpoints.
3. **Energy Efficiency (Energy = 3.25):** Avoids costly deep-underground infrastructure or massive shielding overhead.
4. **Scientific Discovery (Sci = 3.5):** Advances non-equilibrium condensed matter physics of pair-breaking cascades.
5. **Autonomy & Control (Auto = 3.25):** Enables real-time burst detection and dynamic erasure flagging in QEC decoders.
6. **Tractability (Tract = 4):** Phonon-trapping structures are already showing strong experimental suppression.
7. **Verifiability (Verif = 4.25):** Multi-qubit parity-check telemetry directly measures burst frequency and spatial extent.
8. **Cross-Domain Leverage:** Directly benefits superconducting astronomical detectors (MKIDs, TES) and dark-matter sensors.

---

### PHY-006 — Microscopic Mechanism of Anomalous Electric-Field Heating Near Trapped-Ion Electrode Surfaces

- **Discipline:** Physics
- **Subfield:** Quantum Computing & Surface Physics
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FOUNDATIONAL
- **AI Relevance:** INDIRECT
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2033
- **Priority Score:** 3.31 / 5.00 *(Cap: 3.25, Comp: 3.5, Energy: 3, Sci: 3.5, Auto: 2.75, Tract: 3.5, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Scientific Open Problem | Research Maturity: Long-Standing Unresolved Problem | AI Relevance: Indirect — Limits miniaturization, shuttling speed, and two-qubit entangling gate fidelity in scalable trapped-ion processors | Evidence Quality: High (comprehensive *Reviews of Modern Physics* 2015 synthesis and ongoing surface-science experiments)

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
- Brownnutt, M., Kumph, M., Rabl, P., & Blatt, R. (2015). *Ion-trap measurements of electric-field noise near surfaces*. Reviews of Modern Physics, 87(4), 1419–1482. DOI: [10.1103/RevModPhys.87.1419](https://doi.org/10.1103/RevModPhys.87.1419)

#### 6. Potential Breakthrough Paths
- Monolithic graphene or noble-metal-encapsulated electrodes tested with correlated *in situ* scanning probe and ion-heating thermometry.
- Sympathetic cooling and dynamical decoupling sequences co-designed with surface treatments.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 3.25):** Enables tighter ion-electrode spacing ($d < 30\,\mu\text{m}$), faster motional gates, and higher-density QCCD ion traps.
2. **Compute Efficiency (Comp = 3.5):** Higher two-qubit Mølmer-Sørensen gate fidelities reduce QEC overhead.
3. **Energy Efficiency (Energy = 3):** Lower RF trap voltages and reduced laser cooling duty cycles.
4. **Scientific Discovery (Sci = 3.5):** Uses single trapped ions as ultra-sensitive electrometers of nanoscale surface dynamics.
5. **Autonomy & Control (Auto = 2.75):** Reduces motional decoherence during autonomous ion shuttling.
6. **Tractability (Tract = 3.5):** Active experimental programs at NIST, Innsbruck, and commercial trapped-ion labs.
7. **Verifiability (Verif = 4):** Sideband thermometry measures motional quanta ($\dot{\bar{n}}$) with sub-quantum precision.
8. **Cross-Domain Leverage:** Informs Casimir force precision measurements and nanomechanical sensors.

---

### PHY-007 — Erasure Conversion Efficiency and Mid-Circuit Loss Limits in Neutral-Atom Rydberg Arrays

- **Discipline:** Physics
- **Subfield:** Quantum Computing & Atomic, Molecular, and Optical (AMO) Physics
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2030
- **Priority Score:** 3.95 / 5.00 *(Cap: 4, Comp: 4.25, Energy: 3.75, Sci: 4, Auto: 3.5, Tract: 4, Verif: 4.25)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Both (Atomic Decay Physics + Optical Tweezer Engineering) | Research Maturity: Active Frontier | AI Relevance: Direct — Erasure conversion raises QEC thresholds from ~1% to >4%, potentially enabling rapid scaling to thousands of logical qubits | Evidence Quality: High (peer-reviewed *Nature Communications* 2022 and *Nature* 2024 demonstrations)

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
- Wu, Y., Kolkowitz, S., Puri, S., & Thompson, J. D. (2022). *Erasure conversion for fault-tolerant quantum computing in alkaline earth Rydberg atom arrays*. Nature Communications, 13, 4657. DOI: [10.1038/s41467-022-32094-6](https://doi.org/10.1038/s41467-022-32094-6)
- Bluvstein, D., et al. (2024). *Logical quantum processor based on reconfigurable atom arrays*. Nature, 626, 58–65. DOI: [10.1038/s41586-023-06927-3](https://doi.org/10.1038/s41586-023-06927-3)

#### 6. Potential Breakthrough Paths
- Cryogenic Rydberg environments (4 K–77 K) to suppress blackbody-radiation-driven leakage.
- Cavity-enhanced fast readout (<10 µs) integrated with parallelized optical tweezer shuttling.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 4):** Accelerates arrival of fault-tolerant quantum processors with hundreds of logical qubits.
2. **Compute Efficiency (Comp = 4.25):** Higher QEC thresholds (~4%) dramatically lower physical-to-logical overhead.
3. **Energy Efficiency (Energy = 3.75):** Room-temperature/moderate-cooling atomic arrays avoid massive mK dilution refrigerators.
4. **Scientific Discovery (Sci = 4):** Enables programmable quantum simulation of lattice gauge theories and chemistry.
5. **Autonomy & Control (Auto = 3.5):** Autonomous tweezer rearrangement and real-time erasure-aware decoding.
6. **Tractability (Tract = 4):** Rapid experimental progress across $^{171}\text{Yb}$ and $^{87}\text{Rb}$ platforms.
7. **Verifiability (Verif = 4.25):** Direct fluorescence imaging verifies erasure locations and logical fidelity.
8. **Cross-Domain Leverage:** Advances optical metrology, atomic clocks, and neutral-atom quantum sensors.

---

### PHY-008 — Noise-Induced Barren Plateaus and Dequantization Boundaries in Quantum Machine Learning

- **Discipline:** Physics
- **Subfield:** Quantum Information & Quantum Machine Learning
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2030
- **Priority Score:** 3.85 / 5.00 *(Cap: 4, Comp: 4.25, Energy: 3.25, Sci: 4, Auto: 3.5, Tract: 4, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Scientific Open Problem | Research Maturity: Active Frontier | AI Relevance: Direct — Determines whether near-term or fault-tolerant QML can ever achieve provable exponential or polynomial speedups on classical data | Evidence Quality: High (peer-reviewed *Nature Communications* 2021, *Nature Physics* 2021, and STOC 2019)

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
- Wang, S., Fontana, E., Cerezo, M., Sharma, K., Sone, A., Cincio, L., & Coles, P. J. (2021). *Noise-induced barren plateaus in variational quantum algorithms*. Nature Communications, 12, 6961. DOI: [10.1038/s41467-021-27045-6](https://doi.org/10.1038/s41467-021-27045-6)
- Stilck França, D., & García-Patrón, R. (2021). *Limitations of optimization algorithms on noisy quantum devices*. Nature Physics, 17, 1221–1227. DOI: [10.1038/s41567-021-01356-3](https://doi.org/10.1038/s41567-021-01356-3)
- Tang, E. (2019). *A quantum-inspired classical algorithm for recommendation systems*. Proceedings of the 51st Annual ACM SIGACT Symposium on Theory of Computing (STOC), 217–228. DOI: [10.1145/3313276.3316310](https://doi.org/10.1145/3313276.3316310)

#### 6. Potential Breakthrough Paths
- Focusing QML on inherently quantum-mechanical data (learning quantum states/channels directly from quantum sensors via shadow tomography) rather than classical tabular datasets.
- Symmetry-equivariant quantum architectures operating in polynomially sized subspaces that still resist classical approximation.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 4):** Clarifies where quantum hardware can genuinely augment AI (e.g., quantum-data physics/chemistry) versus where classical AI suffices.
2. **Compute Efficiency (Comp = 4.25):** Redirects R&D away from dequantizable or untrainable NISQ heuristics toward provable speedups.
3. **Energy Efficiency (Energy = 3.25):** Avoids wasted compute on exponentially flat optimization landscapes.
4. **Scientific Discovery (Sci = 4):** Unlocks quantum-enhanced learning of quantum many-body phases and molecular spectra.
5. **Autonomy & Control (Auto = 3.5):** Guides automated architecture search for trainable quantum circuits.
6. **Tractability (Tract = 4):** Mathematically rigorous Lie-algebraic and complexity-theoretic tools are actively maturing.
7. **Verifiability (Verif = 4):** Gradient variance scaling and classical simulability benchmarks are rigorously testable.
8. **Cross-Domain Leverage:** Quantum-inspired classical algorithms (dequantization) directly accelerate randomized classical linear algebra in AI.

---

### PHY-009 — Circumventing the Fermionic Sign Problem in Strongly Correlated Quantum Monte Carlo

- **Discipline:** Physics
- **Subfield:** Quantum Simulation & Computational Condensed Matter
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FOUNDATIONAL
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2028–2035
- **Priority Score:** 3.84 / 5.00 *(Cap: 4, Comp: 4.25, Energy: 3.5, Sci: 4.5, Auto: 3, Tract: 3.25, Verif: 4.25)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Scientific Open Problem | Research Maturity: Long-Standing Unresolved Problem | AI Relevance: Direct — Blocks exact classical generation of ground-truth datasets for strongly correlated materials, catalysts, and quantum chemistry | Evidence Quality: High (peer-reviewed *Physical Review Letters* 2005 NP-hardness proof)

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
- Troyer, M., & Wiese, U.-J. (2005). *Computational Complexity and Fundamental Limitations to Fermionic Quantum Monte Carlo Simulations*. Physical Review Letters, 94(17), 170201. DOI: [10.1103/PhysRevLett.94.170201](https://doi.org/10.1103/PhysRevLett.94.170201)

#### 6. Potential Breakthrough Paths
- AI-guided discovery of optimal local unitary basis transformations that minimize average sign severity.
- Hybrid neural-network VMC + fault-tolerant quantum simulation benchmarks.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 4):** Unlocks exact simulation of high-temperature superconductors, transition-metal catalysts, and correlated oxides.
2. **Compute Efficiency (Comp = 4.25):** Replaces exponential sampling overhead with polynomial-time sign-mitigated estimators.
3. **Energy Efficiency (Energy = 3.5):** Cuts massive supercomputing power spent on exponentially converging QMC runs.
4. **Scientific Discovery (Sci = 4.5):** Enables *ab initio* materials design for clean energy, batteries, and catalysis.
5. **Autonomy & Control (Auto = 3):** Automated symmetry and basis-rotation discovery via RL/differentiable programming.
6. **Tractability (Tract = 3.25):** Generic case is NP-hard, but physically relevant subclasses (e.g., doped cuprates) remain open to targeted breakthroughs.
7. **Verifiability (Verif = 4.25):** Variational energy upper bounds and exact small-cluster benchmarks provide strict validation.
8. **Cross-Domain Leverage:** Directly enriches physics-informed neural networks and generative molecular modeling.

---

### PHY-010 — Polynomial-Time Approximate Contraction of Two-Dimensional Projected Entangled Pair States (PEPS)

- **Discipline:** Physics
- **Subfield:** Quantum Simulation & Tensor Network Theory
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2032
- **Priority Score:** 3.74 / 5.00 *(Cap: 3.75, Comp: 4.25, Energy: 3.5, Sci: 4, Auto: 3, Tract: 3.75, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Scientific Open Problem | Research Maturity: Active Frontier | AI Relevance: Direct — Tensor networks are used both to simulate quantum computers/matter and to compress massive AI weight matrices | Evidence Quality: High (peer-reviewed *Physical Review Letters* 2007 `#P`-completeness proof and ongoing algorithmic work)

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
- Schuch, N., Wolf, M. M., Verstraete, F., & Cirac, J. I. (2007). *Computational Complexity of PEPS*. Physical Review Letters, 98(14), 140506. DOI: [10.1103/PhysRevLett.98.140506](https://doi.org/10.1103/PhysRevLett.98.140506)

#### 6. Potential Breakthrough Paths
- Belief-propagation-guided gauging combined with isometric tensor networks (isoTNS) to enforce 2D canonical forms.
- Differentiable automatic-differentiation PEPS optimization with variational Monte Carlo sampling to bypass exact environment contraction.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 3.75):** Enables classical simulation of 2D quantum matter and tighter classical baselines against quantum advantage claims.
2. **Compute Efficiency (Comp = 4.25):** Tensor-network contraction heuristics directly inform tensorized compression of large neural networks.
3. **Energy Efficiency (Energy = 3.5):** Reduces supercomputing energy for 2D quantum many-body and quantum-circuit verification.
4. **Scientific Discovery (Sci = 4):** Resolves competing ground states in frustrated magnets, spin liquids, and 2D superconductors.
5. **Autonomy & Control (Auto = 3):** Automated contraction-path and truncation-schedule optimization.
6. **Tractability (Tract = 3.75):** Rapid recent progress via VMC+PEPS and isometric PEPS.
7. **Verifiability (Verif = 4):** Variational energy comparisons and exact diagonalization on small patches verify accuracy.
8. **Cross-Domain Leverage:** Directly transfers to probabilistic graphical models and tensor-train/PEPS neural compression.

---

### PHY-011 — Unified Pairing Mechanism in Cuprate and Pressurized Bilayer Nickelate High-$T_c$ Superconductors

- **Discipline:** Physics
- **Subfield:** Condensed Matter & Strongly Correlated Electrons
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FOUNDATIONAL
- **AI Relevance:** INDIRECT
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2028–2035
- **Priority Score:** 3.63 / 5.00 *(Cap: 3.75, Comp: 3.25, Energy: 4.5, Sci: 4.5, Auto: 2.25, Tract: 3, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Scientific Open Problem | Research Maturity: Long-Standing Unresolved Problem (revitalized in 2023) | AI Relevance: Indirect — Room-temperature or liquid-nitrogen-cooled superconductors would revolutionize lossless power delivery, interconnects, and cryogenic computing | Evidence Quality: High (peer-reviewed *Nature* 2015 review and *Nature* 2023 nickelate discovery)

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
- Keimer, B., Kivelson, S. A., Norman, M. R., Uchida, S., & Zaanen, J. (2015). *From quantum matter to high-temperature superconductivity in copper oxides*. Nature, 518, 179–186. DOI: [10.1038/nature14165](https://doi.org/10.1038/nature14165)
- Sun, H., et al. (2023). *Signatures of superconductivity near 80 K in a nickelate under high pressure*. Nature, 621, 493–498. DOI: [10.1038/s41586-023-06408-7](https://doi.org/10.1038/s41586-023-06408-7)

#### 6. Potential Breakthrough Paths
- Fault-tolerant quantum simulation of multi-band Hubbard models to resolve competing pairing channels.
- AI-accelerated crystal-structure and chemical-pressure screening to stabilize bilayer nickelates at ambient pressure.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 3.75):** Enables ultra-fast, lossless superconducting digital/quantum interconnects at higher operating temperatures.
2. **Compute Efficiency (Comp = 3.25):** Reduces cryogenic cooling overhead for superconducting SFQ/RSFQ and quantum processors.
3. **Energy Efficiency (Energy = 4.5):** Transformative reduction in data-center power distribution losses and magnet energy use.
4. **Scientific Discovery (Sci = 4.5):** Resolves one of the greatest unsolved problems in modern condensed matter physics.
5. **Autonomy & Control (Auto = 2.25):** Minimal direct impact on autonomous software agents.
6. **Tractability (Tract = 3):** Nickelates provide a fresh experimental testbed, though ambient-pressure stabilization is challenging.
7. **Verifiability (Verif = 4):** Zero resistance and Meissner effect provide unambiguous experimental signatures.
8. **Cross-Domain Leverage:** Impacts fusion magnets, grid transmission, MRI, and particle accelerators.

---

### PHY-012 — Stability of Many-Body Localization (MBL) in Two Dimensions and the Thermodynamic Limit

- **Discipline:** Physics
- **Subfield:** Non-Equilibrium Quantum Many-Body Dynamics
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** INDIRECT
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2033
- **Priority Score:** 2.93 / 5.00 *(Cap: 2.75, Comp: 2.75, Energy: 2.5, Sci: 4, Auto: 2.25, Tract: 3, Verif: 3.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Scientific Open Problem | Research Maturity: Active Frontier (Debated) | AI Relevance: Indirect — Governs whether disordered quantum memories can passively preserve quantum information without active cooling or QEC | Evidence Quality: High (peer-reviewed *Reviews of Modern Physics* 2019 and recent thermalization-avalanche debates)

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
- Abanin, D. A., Altman, E., Bloch, I., & Serbyn, M. (2019). *Colloquium: Many-body localization, thermalization, and entanglement*. Reviews of Modern Physics, 91(2), 021001. DOI: [10.1103/RevModPhys.91.021001](https://doi.org/10.1103/RevModPhys.91.021001)

#### 6. Potential Breakthrough Paths
- Programmable 2D quantum simulators (Rydberg arrays, superconducting grids) probing avalanche propagation from engineered thermalizing seeds.
- Rigorous renormalization-group proofs of avalanche thresholds in quasiperiodic vs. random potentials.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 2.75):** Determines limits of passive, disorder-protected quantum memories.
2. **Compute Efficiency (Comp = 2.75):** Benchmarks classical tensor-network limits for non-equilibrium entanglement growth.
3. **Energy Efficiency (Energy = 2.5):** Explores zero-active-power memory retention mechanisms.
4. **Scientific Discovery (Sci = 4):** Fundamental to quantum statistical mechanics and the foundations of thermalization.
5. **Autonomy & Control (Auto = 2.25):** Limited direct impact on control software.
6. **Tractability (Tract = 3):** Finite-size effects make asymptotic proofs difficult.
7. **Verifiability (Verif = 3.5):** Experimental avalanche-seed protocols are testable on current ~100-qubit simulators.
8. **Cross-Domain Leverage:** Connects to glassy dynamics, spin glasses, and optimization landscapes.

---

### PHY-013 — Controlling Quantum Many-Body Scars and Non-Ergodic Dynamics in Clean Spin-Lattice Simulators

- **Discipline:** Physics
- **Subfield:** Non-Equilibrium Quantum Many-Body Dynamics
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** INDIRECT
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2032
- **Priority Score:** 3.10 / 5.00 *(Cap: 3, Comp: 3, Energy: 2.75, Sci: 4, Auto: 2.25, Tract: 3.25, Verif: 3.75)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Scientific Open Problem | Research Maturity: Active Frontier | AI Relevance: Indirect — Offers disorder-free, protected quantum state revivals and benchmarks for quantum simulators | Evidence Quality: High (peer-reviewed *Nature Physics* 2021 review and *Nature* 2017 Rydberg experiments)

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
- Serbyn, M., Abanin, D. A., & Papić, Z. (2021). *Quantum many-body scars and weak breaking of ergodicity*. Nature Physics, 17, 675–685. DOI: [10.1038/s41567-021-01230-2](https://doi.org/10.1038/s41567-021-01230-2)

#### 6. Potential Breakthrough Paths
- Floquet (periodic driving) stabilization of scar trajectories in programmable Rydberg arrays.
- AI/symbolic-regression searches over local Hamiltonians for exact spectrum-generating scar algebras.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 3):** Enables long-lived coherent state storage in analog quantum simulators without disorder.
2. **Compute Efficiency (Comp = 3):** Provides rigorous non-ergodic dynamical benchmarks for neural-network quantum states.
3. **Energy Efficiency (Energy = 2.75):** Passive dynamical protection without continuous error-correction overhead.
4. **Scientific Discovery (Sci = 4):** Bridges quantum chaos, semiclassical periodic orbits, and statistical mechanics.
5. **Autonomy & Control (Auto = 2.25):** Limited direct impact on autonomous systems.
6. **Tractability (Tract = 3.25):** Directly testable on existing neutral-atom and superconducting processors.
7. **Verifiability (Verif = 3.75):** Local magnetization revivals and entanglement entropy growth are directly measurable.
8. **Cross-Domain Leverage:** Informs quantum sensing protocols using entangled, non-thermalizing probe states.

---

### PHY-014 — *Ab Initio* Prediction of Ambient-Pressure High-$T_c$ Superconductivity in Hydrides and Flat-Band Systems

- **Discipline:** Physics
- **Subfield:** Condensed Matter & Electron-Phonon / Flat-Band Physics
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2028–2035
- **Priority Score:** 3.70 / 5.00 *(Cap: 3.75, Comp: 3.5, Energy: 4.5, Sci: 4.5, Auto: 2.5, Tract: 3, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Scientific Open Problem | Research Maturity: Active Frontier | AI Relevance: Direct — AI-driven materials discovery needs reliable physical theories of anharmonic electron-phonon and flat-band pairing to avoid false positives | Evidence Quality: High (peer-reviewed *Nature*/*PRL* hydride and twisted-bilayer graphene literature)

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
- Drozdov, A. P., Kong, P. P., Minkov, V. S., Besedin, S. P., Kuzovnikov, M. A., Mozaffari, S., Balicas, L., Balakirev, F. F., Graf, D. E., Prakapenka, V. B., Greenberg, E., Knyazev, D. A., Tkacz, M., & Eremets, M. I. (2019). *Superconductivity at 250 K in lanthanum hydride under high pressures*. Nature, 569, 528–531. DOI: [10.1038/s41586-019-1201-8](https://doi.org/10.1038/s41586-019-1201-8)
- Errea, I., et al. (2020). *Quantum crystal structure in the 250-kelvin superconducting lanthanum hydride*. Nature, 578, 66–69. DOI: [10.1038/s41586-020-1955-z](https://doi.org/10.1038/s41586-020-1955-z)

#### 6. Potential Breakthrough Paths
- Machine-learned quantum interatomic potentials trained on path-integral molecular dynamics to screen ternary/quaternary hydrides at 1 atm.
- Engineering flat-band quantum-metric superconductors in van der Waals heterostructures.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 3.75):** Enables room-temperature superconducting electronics and lossless interconnects.
2. **Compute Efficiency (Comp = 3.5):** Superconducting SFQ logic operates at ~100 GHz with attojoule switching if cooling overhead is removed.
3. **Energy Efficiency (Energy = 4.5):** Massive global energy savings in power grids, data centers, and magnets.
4. **Scientific Discovery (Sci = 4.5):** Grand challenge of computational materials physics and AI-for-Science.
5. **Autonomy & Control (Auto = 2.5):** Closed-loop autonomous synthesis labs could accelerate hydride screening.
6. **Tractability (Tract = 3):** High-throughput ML + SSCHA workflows are actively narrowing candidate spaces.
7. **Verifiability (Verif = 4):** Strict experimental criteria (zero resistance, Meissner diamagnetism, isotope effect) prevent false claims.
8. **Cross-Domain Leverage:** Advances quantum nuclear dynamics in catalysis, hydrogen storage, and planetary interiors.

---

### PHY-015 — Bridging the $10^6\times$ Energy Gap Between Practical CMOS Switching and the Landauer Bound

- **Discipline:** Physics
- **Subfield:** Thermodynamics of Computation
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2035
- **Priority Score:** 4.05 / 5.00 *(Cap: 3.75, Comp: 4.25, Energy: 5, Sci: 3.75, Auto: 3.5, Tract: 3.75, Verif: 4.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Both (Device Physics + Thermodynamic/Architectural Bottleneck) | Research Maturity: Active Frontier | AI Relevance: Direct — AI training and inference energy scales are bounded by CMOS $CV^2$ dissipation, sitting ~6 orders of magnitude above $k_B T \ln 2$ | Evidence Quality: High (peer-reviewed *Nature* 2012 Landauer verification and IEEE/Sandia physical-limits analyses)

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
- Bérut, A., Arakelyan, A., Petrosyan, A., Ciliberto, S., Dillenschneider, R., & Lutz, E. (2012). *Experimental verification of Landauer's principle linking information and thermodynamics*. Nature, 483, 187–189. DOI: [10.1038/nature10872](https://doi.org/10.1038/nature10872)
- Frank, M. P. (2017). *Throwing Computing into Reverse*. IEEE Spectrum, 54(9), 32–37. DOI: [10.1109/MSPEC.2017.8012237](https://doi.org/10.1109/MSPEC.2017.8012237)

#### 6. Potential Breakthrough Paths
- Error-tolerant AI architectures operating at sub-threshold voltages ($V_{dd} < 0.2\text{ V}$) where stochastic bit flips are absorbed by neural-network redundancy.
- Steep-slope ferroelectric negative-capacitance FETs combined with adiabatic charge-recovery rails.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 3.75):** Enables orders-of-magnitude larger AI models within fixed data-center power envelopes.
2. **Compute Efficiency (Comp = 4.25):** Directly increases FLOPS/Watt across all digital AI accelerators.
3. **Energy Efficiency (Energy = 5):** Addresses the single largest physical bottleneck in sustainable global AI scaling.
4. **Scientific Discovery (Sci = 3.75):** Connects finite-time stochastic thermodynamics to information processing.
5. **Autonomy & Control (Auto = 3.5):** Unlocks high-intelligence edge AI on milliwatt-scale autonomous drones and wearables.
6. **Tractability (Tract = 3.75):** Incremental steep-slope and sub-threshold CMOS gains are achievable in the near term.
7. **Verifiability (Verif = 4.5):** Energy per MAC/bit-op and bit-error rates are directly measurable on silicon test chips.
8. **Cross-Domain Leverage:** Impacts all digital electronics, telecommunications, and mobile computing.

---

### PHY-016 — Physical Implementation and Adiabatic Dissipation Limits of Generalized Reversible Computing

- **Discipline:** Physics
- **Subfield:** Thermodynamics of Computation & Reversible Logic
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2029–2036
- **Priority Score:** 3.63 / 5.00 *(Cap: 3.25, Comp: 3.75, Energy: 4.75, Sci: 3.75, Auto: 2.75, Tract: 3, Verif: 4.25)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Both (Non-Equilibrium Dissipation Physics + Resonant Clocking Engineering) | Research Maturity: Active Frontier | AI Relevance: Direct — Only known physical mechanism to surpass the $k_B T \ln 2$ floor per logical operation in deterministic hardware | Evidence Quality: High (peer-reviewed *IEEE* / Sandia reversible-computing analyses and adiabatic CMOS/superconducting demonstrations)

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
- Frank, M. P. (2017). *Throwing Computing into Reverse*. IEEE Spectrum, 54(9), 32–37. DOI: [10.1109/MSPEC.2017.8012237](https://doi.org/10.1109/MSPEC.2017.8012237)
- Takeuchi, N., Yamanashi, Y., & Yoshikawa, N. (2015). *Thermodynamic study of energy dissipation in adiabatic superconductor logic*. Physical Review Applied, 4(3), 034007. DOI: [10.1103/PhysRevApplied.4.034007](https://doi.org/10.1103/PhysRevApplied.4.034007)

#### 6. Potential Breakthrough Paths
- Hybrid cryogenic AQFP or superconducting-CMOS reversible systolic arrays tailored for reversible neural-network inference (e.g., invertible/normalizing-flow layers).
- High-$Q$ MEMS or superconducting tank resonators integrated directly onto 3D-stacked logic dies.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 3.25):** Enables ultra-dense 3D compute stacks that would otherwise melt under irreversible $CV^2$ heat loads.
2. **Compute Efficiency (Comp = 3.75):** Particularly suited to regular, pipelined matrix-multiply systolic arrays.
3. **Energy Efficiency (Energy = 4.75):** Offers a path to sub-$k_B T$ effective dissipation per bit operation.
4. **Scientific Discovery (Sci = 3.75):** Tests non-equilibrium adiabaticity limits in mesoscopic circuits.
5. **Autonomy & Control (Auto = 2.75):** Indirectly benefits power-constrained autonomous platforms.
6. **Tractability (Tract = 3):** Requires major architectural and EDA tool-chain shifts beyond standard CMOS.
7. **Verifiability (Verif = 4.25):** Calorimetry and $Q$-factor energy-recovery measurements are straightforward.
8. **Cross-Domain Leverage:** Directly informs reversible/unitary neural-network architectures (RevNets, normalizing flows).

---

### PHY-017 — Thermodynamic Uncertainty Relations (TUR) in High-Speed, Non-Linear Computing and Learning Circuits

- **Discipline:** Physics
- **Subfield:** Stochastic Thermodynamics & Physics of Learning
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2032
- **Priority Score:** 3.56 / 5.00 *(Cap: 3.25, Comp: 3.5, Energy: 4.25, Sci: 4.25, Auto: 2.75, Tract: 3.25, Verif: 3.75)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Scientific Open Problem | Research Maturity: Active Frontier | AI Relevance: Direct — Establishes fundamental physical lower bounds on the energy cost of achieving a given signal-to-noise precision in analog/stochastic AI | Evidence Quality: High (peer-reviewed *Physical Review Letters* 2015 TUR theorem and subsequent stochastic-thermodynamics extensions)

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
- Barato, A. C., & Seifert, U. (2015). *Thermodynamic Uncertainty Relation for Biomolecular Processes*. Physical Review Letters, 114(15), 158101. DOI: [10.1103/PhysRevLett.114.158101](https://doi.org/10.1103/PhysRevLett.114.158101)

#### 6. Potential Breakthrough Paths
- Information-geometric and stochastic-optimal-transport formulations of multi-node learning thermodynamics.
- Experimental TUR benchmarking on physical analog learning testbeds (e.g., resistor/memristor networks and RLC thermodynamic computers).

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 3.25):** Guides the design of noise-resilient analog and stochastic AI architectures.
2. **Compute Efficiency (Comp = 3.5):** Quantifies the minimum energy cost per bit of gradient precision.
3. **Energy Efficiency (Energy = 4.25):** Identifies where digital precision is thermodynamically wasteful for inherently noisy ML tasks.
4. **Scientific Discovery (Sci = 4.25):** Unifies non-equilibrium statistical mechanics with statistical learning theory.
5. **Autonomy & Control (Auto = 2.75):** Bounds energy-precision trade-offs in biological and artificial sensorimotor control.
6. **Tractability (Tract = 3.25):** Active theoretical community in stochastic thermodynamics and ML physics.
7. **Verifiability (Verif = 3.75):** Measurable via current fluctuations and power dissipation in analog circuits.
8. **Cross-Domain Leverage:** Explains metabolic efficiency in biological brains and molecular computing.

---

### PHY-018 — Scaling Continuous-Variable Thermodynamic Computing (Stochastic Processing Units) for Probabilistic AI

- **Discipline:** Physics
- **Subfield:** Thermodynamic Computing & Analog Physics-Based AI
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** EMERGING
- **AI Relevance:** HIGH
- **Evidence Quality:** MEDIUM
- **Timeline Outlook:** 2027–2032
- **Priority Score:** 3.89 / 5.00 *(Cap: 3.75, Comp: 4.25, Energy: 4.5, Sci: 3.75, Auto: 3.25, Tract: 3.75, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Both (Coupled Stochastic Dynamics Physics + Analog Scaling Engineering) | Research Maturity: Emerging | AI Relevance: Direct — Replaces expensive digital MCMC/diffusion/linear-algebra loops with native physical relaxation in thermal noise | Evidence Quality: Moderate-High (arXiv 2023 experimental SPU demonstration, subsequently peer-reviewed in *Nature Communications*)

#### 1. Problem Statement
Continuous-variable thermodynamic computers—such as networks of coupled RLC oscillators driven by thermal noise—can natively perform Gaussian sampling, matrix inversion, and diffusion-model denoising in physical relaxation time, yet scaling from ~10–100 coupled modes to $10^4$–$10^6$ variables without parasitic capacitance, component mismatch, and coupling-network ($N^2$) bottlenecks remains unsolved.

#### 2. Current State of Knowledge
Melanson et al. (2023, `[arXiv:2312.04836](https://arxiv.org/abs/2312.04836)`, subsequently published in *Nature Communications*) demonstrated a printed-circuit-board Stochastic Processing Unit (SPU) with all-to-all coupled RLC resonators performing thermodynamic linear algebra (matrix inversion) and Gaussian sampling. The physical system solves linear systems $Ax = b$ by relaxing to a Boltzmann distribution whose covariance encodes $A^{-1}$.

#### 3. Why It Is Hard
As problem dimension $N$ grows, ill-conditioned matrices ($A$ with high condition number $\kappa$) cause critical slowing down of physical relaxation times ($\tau_{\text{relax}} \propto \kappa$), while analog component tolerances (~1%) and parasitic cross-coupling limit dynamic range and numerical accuracy.

#### 4. Distinction: Unresolved Physics vs. Engineering Bottleneck
- **Unresolved Physics:** Non-equilibrium preconditioning, non-Gaussian/nonlinear potential engineering (for non-convex sampling and energy-based models), and critical-slowing-down mitigation in large coupled stochastic networks.
- **Engineering Bottleneck:** Monolithic CMOS integration of dense, programmable $N \times N$ resistive/capacitive coupling matrices with low parasitic capacitance.

#### 5. Key Literature & Primary Sources
- Melanson, D., Abu Khater, M., Aifer, M., Donatella, K., Gordon, M. H., Ahle, T., Crooks, G., Martinez, A. J., Sbahi, F., & Coles, P. J. (2023/2025). *Thermodynamic Computing System for AI Applications*. arXiv preprint `[arXiv:2312.04836](https://arxiv.org/abs/2312.04836)` (subsequently published in *Nature Communications*).

#### 6. Potential Breakthrough Paths
- On-chip CMOS switched-capacitor or memristive crossbar arrays coupled to analog noise sources for $10^4$-node SPUs.
- Physics-aware preconditioning and hybrid digital-thermodynamic iterative refinement to achieve FP16/FP32 accuracy from low-precision analog relaxation.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 3.75):** Native hardware acceleration for Bayesian inference, uncertainty quantification, and diffusion/score-based generative models.
2. **Compute Efficiency (Comp = 4.25):** Solves $N \times N$ linear systems and sampling in physical $RC$ relaxation time rather than $\mathcal{O}(N^3)$ digital operations.
3. **Energy Efficiency (Energy = 4.5):** Harnesses ambient thermal fluctuations rather than fighting them with digital error margins.
4. **Scientific Discovery (Sci = 3.75):** Bridges Langevin dynamics, statistical physics, and generative AI.
5. **Autonomy & Control (Auto = 3.25):** Enables fast, low-power onboard probabilistic state estimation and planning.
6. **Tractability (Tract = 3.75):** Uses standard CMOS passive/active components without cryogenics.
7. **Verifiability (Verif = 4):** Output covariance and matrix-inversion residuals are directly measurable.
8. **Cross-Domain Leverage:** Connects directly to Ising machines and analog PDE solvers.

---

### PHY-019 — Fluctuation-Dissipation Limits and Thermal Stability in Low-Barrier Nanomagnet p-Bits

- **Discipline:** Physics
- **Subfield:** Stochastic Spintronics & Probabilistic Computing
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2030
- **Priority Score:** 3.83 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 4.5, Sci: 3.75, Auto: 3.25, Tract: 4, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Both (Nanoscale Magnetization Physics + Device Variability Engineering) | Research Maturity: Active Frontier | AI Relevance: Direct — Probabilistic bits (p-bits) provide compact, room-temperature hardware for Boltzmann machines, Ising optimization, and Bayesian networks | Evidence Quality: High (peer-reviewed *Physical Review X* 2017 and *Nature* 2019 hardware demonstrations)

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
- Camsari, K. Y., Faria, R., Sutton, B. M., & Datta, S. (2017). *Stochastic p-Bits for Invertible Logic*. Physical Review X, 7(3), 031014. DOI: [10.1103/PhysRevX.7.031014](https://doi.org/10.1103/PhysRevX.7.031014)
- Borders, W. A., Pervaiz, A. Z., Fukami, S., Camsari, K. Y., Ohno, H., & Datta, S. (2019). *Integer factorization using stochastic magnetic tunnel junctions*. Nature, 573, 390–393. DOI: [10.1038/s41586-019-1557-9](https://doi.org/10.1038/s41586-019-1557-9)

#### 6. Potential Breakthrough Paths
- Double-free-layer or synthetic-antiferromagnet s-MTJs that cancel stray fields and stabilize nanosecond fluctuations.
- Asynchronous, self-calibrating CMOS-MTJ hybrid circuits that absorb device-to-device barrier variation via local bias tuning.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 3.5):** Accelerates combinatorial optimization, SAT solving, and restricted Boltzmann machine sampling.
2. **Compute Efficiency (Comp = 4):** Replaces bulky digital PRNGs (LFSRs) with single-device nanoscale entropy sources.
3. **Energy Efficiency (Energy = 4.5):** Room-temperature, non-cryogenic stochastic computing at femtojoule-per-flip scales.
4. **Scientific Discovery (Sci = 3.75):** Probes FDT and Kramers escape physics in the zero-barrier limit.
5. **Autonomy & Control (Auto = 3.25):** Enables compact probabilistic reasoning modules on edge robotics.
6. **Tractability (Tract = 4):** Compatible with commercial MRAM foundry processes.
7. **Verifiability (Verif = 4):** Autocorrelation times and sigmoidal tuning curves are directly measurable.
8. **Cross-Domain Leverage:** Provides ultra-compact true random number generators (TRNGs) for cryptography and security.

---

### PHY-020 — Non-Equilibrium Free-Energy Efficiency Bounds in Physical Neural Networks and Analog Training

- **Discipline:** Physics
- **Subfield:** Thermodynamics of Computation & Physical Learning
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** EMERGING
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2033
- **Priority Score:** 3.69 / 5.00 *(Cap: 3.5, Comp: 3.75, Energy: 4.5, Sci: 4, Auto: 3, Tract: 3.25, Verif: 3.75)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Scientific Open Problem | Research Maturity: Emerging | AI Relevance: Direct — Governs whether local physics-based training rules (like Equilibrium Propagation) can train large AI models at a fraction of digital backpropagation energy | Evidence Quality: High (peer-reviewed *Nature Physics* / *PNAS* / *PRX* physical-learning literature)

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
- Stern, M., Hexner, D., Rocks, J. W., & Liu, A. J. (2021). *Supervised Learning in Physical Networks: From Machine Learning to Learning Machines*. Physical Review X, 11(2), 021045. DOI: [10.1103/PhysRevX.11.021045](https://doi.org/10.1103/PhysRevX.11.021045)

#### 6. Potential Breakthrough Paths
- Demonstrating large-scale contrastive local learning on programmable analog CMOS or photonic hardware with measured energy-per-epoch benchmarks.
- Formulating thermodynamic "no-free-lunch" bounds relating dissipated work to generalization error.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 3.5):** Enables on-device, continual physical learning without cloud GPU clusters.
2. **Compute Efficiency (Comp = 3.75):** Eliminates the memory wall of digital backpropagation's activation storage.
3. **Energy Efficiency (Energy = 4.5):** Targets orders-of-magnitude reduction in AI training energy.
4. **Scientific Discovery (Sci = 4):** Bridges statistical physics of adaptive matter with machine learning theory.
5. **Autonomy & Control (Auto = 3):** Allows embodied physical robots/sensors to adapt weights locally in real time.
6. **Tractability (Tract = 3.25):** Small-scale resistor and optical testbeds already validate the principle.
7. **Verifiability (Verif = 3.75):** Energy dissipation and classification accuracy are directly measurable.
8. **Cross-Domain Leverage:** Explains adaptive metamaterials and biological synaptic plasticity.

---

### PHY-021 — Achieving Strong All-Optical Nonlinearities at the Attojoule (Few-Photon) Switching Regime

- **Discipline:** Physics
- **Subfield:** Photonics & Optical Computing
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FOUNDATIONAL
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2028–2035
- **Priority Score:** 3.98 / 5.00 *(Cap: 4, Comp: 4.25, Energy: 4.5, Sci: 4, Auto: 3.25, Tract: 3.5, Verif: 4.25)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Scientific Open Problem | Research Maturity: Long-Standing Unresolved Problem | AI Relevance: Direct — Photonic neural networks can compute linear layers at the speed of light, but lack low-energy all-optical nonlinear activation functions | Evidence Quality: High (peer-reviewed *Nature Photonics* 2010 & 2017 benchmarks)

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
- Miller, D. A. B. (2010). *Are optical transistors the logical next step?* Nature Photonics, 4, 3–5. DOI: [10.1038/nphoton.2010.163](https://doi.org/10.1038/nphoton.2010.163)
- Shen, Y., Harris, N. C., Skirlo, S., Prabhu, M., Baehr-Jones, T., Hochberg, M., Sun, X., Zhao, S., Larochelle, H., Englund, D., & Soljačić, M. (2017). *Deep learning with coherent nanophotonic circuits*. Nature Photonics, 11, 441–446. DOI: [10.1038/nphoton.2017.93](https://doi.org/10.1038/nphoton.2017.93)

#### 6. Potential Breakthrough Paths
- Thin-film lithium niobate (TFLN) or barium titanate (BTO) Pockels-effect electro-optic nonlinearities with ultra-low-capacitance photodetectors (<1 fF) bypassing high-energy O-E-O ADCs.
- Room-temperature exciton-polariton condensates or 2D-material cavity QED integrated on silicon nitride.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 4):** Unlocks fully all-optical, sub-nanosecond-latency deep neural networks.
2. **Compute Efficiency (Comp = 4.25):** Eliminates the electronic O-E-O bottleneck between photonic linear layers.
3. **Energy Efficiency (Energy = 4.5):** Approaches attojoule-per-activation optical AI inference.
4. **Scientific Discovery (Sci = 4):** Advances nonlinear nanophotonics and cavity quantum electrodynamics.
5. **Autonomy & Control (Auto = 3.25):** Enables ultra-low-latency optical vision/control loops for high-speed autonomous systems.
6. **Tractability (Tract = 3.5):** Hybrid electro-optic low-capacitance nonlinearities offer a near-term bridge while all-optical cavities mature.
7. **Verifiability (Verif = 4.25):** Switching energy, bandwidth, and extinction ratio are directly measurable.
8. **Cross-Domain Leverage:** Directly advances quantum photonic gates, optical telecommunications, and LiDAR.

---

### PHY-022 — Mitigating Noise Accumulation and Effective Bit-Precision Degradation in Analog Photonic Matrix-Vector Multipliers

- **Discipline:** Physics
- **Subfield:** Photonics & Optical Computing
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2030
- **Priority Score:** 3.95 / 5.00 *(Cap: 3.75, Comp: 4.5, Energy: 4.25, Sci: 3.5, Auto: 3.25, Tract: 4.25, Verif: 4.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Both (Quantum/Thermal Shot-Noise Physics + Calibration Engineering) | Research Maturity: Active Frontier | AI Relevance: Direct — Analog optical MVM precision is currently capped at ~3–8 effective bits, limiting its use in frontier LLM training and high-precision inference | Evidence Quality: High (peer-reviewed *Nature* 2020 reviews by Wetzstein et al. and Bogaerts et al.)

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
- Wetzstein, G., Ozcan, A., Gigan, S., Fan, S., Englund, D., Soljačić, M., Denz, C., Miller, D. A. B., & Psaltis, D. (2020). *Inference in artificial intelligence with deep optics and photonics*. Nature, 588, 39–47. DOI: [10.1038/s41586-020-2973-6](https://doi.org/10.1038/s41586-020-2973-6)
- Bogaerts, W., Pérez, D., Capmany, J., Miller, D. A. B., Poon, J., Englund, D., Morichetti, F., & Melloni, A. (2020). *Programmable photonic circuits*. Nature, 586, 207–216. DOI: [10.1038/s41586-020-2764-0](https://doi.org/10.1038/s41586-020-2764-0)

#### 6. Potential Breakthrough Paths
- Co-designing ultra-low-bitwidth quantized AI models (e.g., 1.58-bit ternary / 4-bit weights) natively matched to photonic SNR floors.
- Non-cascading shallow photonic architectures (e.g., wavelength-multiplexed microring crossbars or spatial-light modulators) that avoid $\mathcal{O}(N)$-depth error accumulation.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 3.75):** Determines whether optical accelerators can run frontier quantized LLMs and vision transformers.
2. **Compute Efficiency (Comp = 4.5):** Unlocks massive WDM-parallel matrix multiplication throughput.
3. **Energy Efficiency (Energy = 4.25):** Avoids the $\propto 4^b$ shot-noise energy wall via quantization-optics co-design.
4. **Scientific Discovery (Sci = 3.5):** Connects quantum optical noise limits to low-precision numerical linear algebra.
5. **Autonomy & Control (Auto = 3.25):** Self-calibrating photonic meshes require autonomous feedback control.
6. **Tractability (Tract = 4.25):** Rapid commercial and academic progress in WDM photonic accelerators.
7. **Verifiability (Verif = 4.5):** Effective number of bits (ENOB) and inference accuracy are directly measurable.
8. **Cross-Domain Leverage:** Advances optical signal processing, RF photonics, and coherent communications.

---

### PHY-023 — Sub-10 fJ/bit Optical Interconnects: Overcoming Silicon Photonic Waveguide Loss and Coupling Penalties

- **Discipline:** Physics
- **Subfield:** Photonics & Optical Interconnects
- **Problem Category:** Engineering bottleneck
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2030
- **Priority Score:** 3.99 / 5.00 *(Cap: 4, Comp: 4.5, Energy: 4.5, Sci: 3, Auto: 3.25, Tract: 4.5, Verif: 4.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Engineering Bottleneck (Known Waveguide/Coupling Physics, Hard Nanofabrication & Packaging) | Research Maturity: Active Frontier | AI Relevance: Direct — Inter-chip and rack-to-rack data movement dominates energy and memory-bandwidth walls in distributed AI training clusters | Evidence Quality: High (peer-reviewed *Journal of Lightwave Technology* 2017 Miller roadmap)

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
- Miller, D. A. B. (2017). *Attojoule Optoelectronics for Low-Energy Information Processing and Communications: a Tutorial Review*. Journal of Lightwave Technology, 35(3), 343–393. DOI: [10.1109/JLT.2017.2647779](https://doi.org/10.1109/JLT.2017.2647779)

#### 6. Potential Breakthrough Paths
- Monolithic photonic wire bonding and adiabatic inverse-taper edge couplers achieving <0.5 dB/facet loss.
- Dense wavelength-division multiplexing (DWDM) microcomb sources paired with athermal modulators.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 4):** Enables unified, high-bandwidth memory fabrics across thousands of AI accelerators (dissolving the cluster interconnect wall).
2. **Compute Efficiency (Comp = 4.5):** Eliminates GPU/TPU idle stalls waiting on all-reduce communication.
3. **Energy Efficiency (Energy = 4.5):** Cuts data-center networking power, which consumes ~20%–30% of cluster energy.
4. **Scientific Discovery (Sci = 3):** Primarily engineering-driven, though microcomb physics plays a supporting role.
5. **Autonomy & Control (Auto = 3.25):** Automated optical link alignment and WDM locking.
6. **Tractability (Tract = 4.5):** High commercial investment in co-packaged optics for AI clusters.
7. **Verifiability (Verif = 4.5):** Bit-error rate (BER) and pJ/bit / fJ/bit link budgets are standard metrics.
8. **Cross-Domain Leverage:** Transforms telecommunications, disaggregated data centers, and quantum networking.

---

### PHY-024 — Thermal Crosstalk and Phase-Drift Stabilization in Large-Scale Programmable Photonic Meshes

- **Discipline:** Physics
- **Subfield:** Photonics & Integrated Optics
- **Problem Category:** Engineering bottleneck
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2029
- **Priority Score:** 3.69 / 5.00 *(Cap: 3.5, Comp: 4, Energy: 4, Sci: 2.75, Auto: 3.5, Tract: 4.25, Verif: 4.25)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Engineering Bottleneck (Thermo-Optic Physics Known, High-Density Control Hard) | Research Maturity: Active Frontier | AI Relevance: Direct — Caps the maximum matrix dimension ($N \times N$) of programmable silicon photonic AI accelerators | Evidence Quality: High (peer-reviewed *Nature* 2020 Bogaerts et al. review)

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
- Bogaerts, W., Pérez, D., Capmany, J., Miller, D. A. B., Poon, J., Englund, D., Morichetti, F., & Melloni, A. (2020). *Programmable photonic circuits*. Nature, 586, 207–216. DOI: [10.1038/s41586-020-2764-0](https://doi.org/10.1038/s41586-020-2764-0)

#### 6. Potential Breakthrough Paths
- Non-volatile chalcogenide phase-change weights for static AI inference (zero static tuning power).
- Closed-loop on-chip self-configuration algorithms using integrated transparent photoconductive monitors.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 3.5):** Scales photonic MVM chips from small $16 \times 16$ demos to $256 \times 256+$ tiles.
2. **Compute Efficiency (Comp = 4):** Higher integration density increases TOPS/$\text{mm}^2$.
3. **Energy Efficiency (Energy = 4):** Eliminates watts of static heater power per photonic chip.
4. **Scientific Discovery (Sci = 2.75):** Primarily device/materials engineering.
5. **Autonomy & Control (Auto = 3.5):** Requires autonomous real-time thermal-drift compensation algorithms.
6. **Tractability (Tract = 4.25):** Clear near-term solutions via MEMS and non-volatile phase-change photonics.
7. **Verifiability (Verif = 4.25):** Matrix fidelity (Frobenius norm error) vs. temperature is directly measurable.
8. **Cross-Domain Leverage:** Benefits programmable optical switches, LiDAR beam steering, and quantum photonic circuits.

---

### PHY-025 — Monolithic Integration of On-Chip III-V Light Sources with CMOS-Compatible Silicon Nitride Photonics

- **Discipline:** Physics
- **Subfield:** Photonics & Heterogeneous Epitaxy
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2032
- **Priority Score:** 3.71 / 5.00 *(Cap: 3.75, Comp: 4, Energy: 4, Sci: 3.25, Auto: 3, Tract: 4, Verif: 4.25)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Both (Lattice-Mismatch Defect Physics + Foundry Integration Engineering) | Research Maturity: Active Frontier | AI Relevance: Direct — Eliminates external laser packaging bottlenecks for dense, scalable optical AI interconnects and photonic processors | Evidence Quality: High (peer-reviewed *Nature Photonics* / *IEEE* silicon-laser literature)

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
- Zhou, Z., Ou, X., Fang, Y., Alkhazraji, E., Xu, R., Wan, Y., & Bowers, J. E. (2023). *Prospects and applications of on-chip lasers*. eLight, 3, 1. DOI: [10.1186/s43593-022-00027-x](https://doi.org/10.1186/s43593-022-00027-x)

#### 6. Potential Breakthrough Paths
- Selective-area epitaxial growth of InAs quantum-dot lasers (which are inherently tolerant to threading dislocations) inside oxide trenches on Si.
- Micro-transfer printing of pre-tested III-V comb lasers directly onto $\text{Si}_3\text{N}_4$ interposers.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 3.75):** Enables thousands of on-chip WDM laser channels per AI package.
2. **Compute Efficiency (Comp = 4):** Dramatically increases optical I/O shoreline bandwidth density ($\text{Tbps/mm}$).
3. **Energy Efficiency (Energy = 4):** Cuts laser-to-waveguide coupling losses and external fiber-array overhead.
4. **Scientific Discovery (Sci = 3.25):** Advances heteroepitaxial defect-suppression physics.
5. **Autonomy & Control (Auto = 3):** Enables integrated on-chip optical feedback stabilization.
6. **Tractability (Tract = 4):** Quantum-dot lasers on Si have already demonstrated >100,000-hour extrapolated lifetimes in lab tests.
7. **Verifiability (Verif = 4.25):** Threshold current, wall-plug efficiency, and high-temperature aging are directly measurable.
8. **Cross-Domain Leverage:** Benefits LiDAR, optical atomic clocks, and biosensing.

---

### PHY-026 — Suppressing Source-to-Drain Direct Quantum Tunneling in Sub-2 nm 2D-Channel GAAFETs

- **Discipline:** Physics
- **Subfield:** Semiconductor Physics & Nanoelectronics
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2028–2034
- **Priority Score:** 3.86 / 5.00 *(Cap: 4, Comp: 4.25, Energy: 4.5, Sci: 3.75, Auto: 2.75, Tract: 3.5, Verif: 4.25)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Scientific Open Problem (Fundamental Quantum Limit) | Research Maturity: Active Frontier | AI Relevance: Direct — Governs whether transistor scaling can continue past the 1 nm node without catastrophic static leakage power in AI accelerators | Evidence Quality: High (peer-reviewed *Nature Electronics* / *IEEE IEDM* 2D-transistor scaling analyses)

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
- Liu, Y., Duan, X., Shin, H.-J., Park, S., Huang, Y., & Duan, X. (2021). *Promises and prospects of two-dimensional transistors*. Nature, 591, 43–53. DOI: [10.1038/s41586-021-03339-z](https://doi.org/10.1038/s41586-021-03339-z)

#### 6. Potential Breakthrough Paths
- Anisotropic 2D channels or stacked 2D GAA nanosheets with engineered source/drain underlap barriers.
- Steep-slope ferroelectric or cold-source Dirac-source FETs integrated with 2D TMD channels.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 4):** Sustains Moore's Law transistor density scaling for future monolithic AI GPUs/TPUs.
2. **Compute Efficiency (Comp = 4.25):** Higher logic density reduces wire-delay and SRAM footprint.
3. **Energy Efficiency (Energy = 4.5):** Controls static leakage power ($P_{\text{static}}$) that otherwise dominates ultra-scaled chips.
4. **Scientific Discovery (Sci = 3.75):** Advances nanoscale quantum transport and 2D interface physics.
5. **Autonomy & Control (Auto = 2.75):** Indirectly enables denser edge AI SoCs.
6. **Tractability (Tract = 3.5):** Major semiconductor foundries (TSMC, IMEC, Intel) actively prototype 2D CFET/GAAFETs.
7. **Verifiability (Verif = 4.25):** $I_{\text{on}}/I_{\text{off}}$ ratio and subthreshold swing are standard device benchmarks.
8. **Cross-Domain Leverage:** Impacts all high-performance computing, mobile SoCs, and cryogenic CMOS.

---

### PHY-027 — Approaching the Landauer-Büttiker Quantum Contact Resistance Limit in Monolayer 2D Semiconductors

- **Discipline:** Physics
- **Subfield:** Semiconductor Physics & Quantum Transport
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2030
- **Priority Score:** 3.76 / 5.00 *(Cap: 3.75, Comp: 4.25, Energy: 4, Sci: 3.5, Auto: 2.5, Tract: 4.25, Verif: 4.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Both (Interface Band-Alignment Physics + Metallization Engineering) | Research Maturity: Active Frontier | AI Relevance: Direct — High contact resistance currently masks the intrinsic ballistic performance of 2D transistors for future AI logic and SRAM | Evidence Quality: High (peer-reviewed *Nature* 2021/2023 semimetal-contact demonstrations)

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
- Shen, P.-C., Su, C., Lin, Y., Chou, A.-S., Cheng, C.-C., Park, J.-H., Chiu, M.-H., Lu, A.-Y., Tang, H.-L., Tavakoli, M. M., Pitner, G., Ji, X., Cai, Z., Mao, N., Wang, J., Tung, V., Li, J., Bokor, J., Zettl, A., Wu, C.-I., Palacios, T., Li, L.-J., & Kong, J. (2021). *Ultralow contact resistance between semimetal and monolayer semiconductors*. Nature, 593, 211–217. DOI: [10.1038/s41586-021-03472-9](https://doi.org/10.1038/s41586-021-03472-9)

#### 6. Potential Breakthrough Paths
- High-melting-point semimetallic or topological-semimetal contacts (e.g., $\text{Sb}$, $\text{TaAs}$, or degenerately doped 2D metallic $\text{NbS}_2$) for both $n$- and $p$-type 2D CMOS.
- Edge-contacted multi-layer 2D nanosheets with atomically sharp covalent bonding.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 3.75):** Unlocks complementary ($n$- and $p$-type) 2D CFET logic and ultra-dense SRAM for AI caches.
2. **Compute Efficiency (Comp = 4.25):** Lower $R_c$ directly increases drive current and switching speed ($1/RC$).
3. **Energy Efficiency (Energy = 4):** Reduces $I^2 R_c$ parasitic Joule heating at transistor contacts.
4. **Scientific Discovery (Sci = 3.5):** Deepens understanding of 2D metal-semiconductor interface quantum transport.
5. **Autonomy & Control (Auto = 2.5):** Indirect hardware enabler.
6. **Tractability (Tract = 4.25):** Rapid experimental progress in Sb and van der Waals contacts.
7. **Verifiability (Verif = 4.5):** Transfer length method (TLM) directly measures $R_c$ in $\Omega\cdot\mu\text{m}$.
8. **Cross-Domain Leverage:** Improves 2D photodetectors, flexible electronics, and quantum-dot spin qubits.

---

### PHY-028 — Surpassing Heavy-Metal Spin Hall Angle Limits in Spin-Orbit Torque (SOT-MRAM) Switching

- **Discipline:** Physics
- **Subfield:** Spintronics & Non-Volatile Memory
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2032
- **Priority Score:** 3.84 / 5.00 *(Cap: 3.75, Comp: 4.25, Energy: 4.5, Sci: 3.75, Auto: 2.75, Tract: 3.75, Verif: 4.25)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Scientific Open Problem (Quantum Material Efficiency + Endurance) | Research Maturity: Active Frontier | AI Relevance: Direct — Non-volatile, fast SOT-MRAM could replace power-hungry SRAM in AI last-level caches and in-memory compute crossbars | Evidence Quality: High (peer-reviewed *IEEE Transactions on Magnetics* 2021 SOT Roadmap)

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
- Shao, Q., Li, P., Liu, L., Yang, H., Fukami, S., Razavi, A., Wu, H., Wang, K., Freimuth, F., Mokrousov, Y., Stiles, M. D., Emori, S., Hoffmann, A., Åkerman, J., Roy, K., Wang, J.-P., Yang, S.-H., Garello, K., & Zhang, W. (2021). *Roadmap of Spin–Orbit Torques*. IEEE Transactions on Magnetics, 57(7), 1–39. DOI: [10.1109/TMAG.2021.3078583](https://doi.org/10.1109/TMAG.2021.3078583)

#### 6. Potential Breakthrough Paths
- Exploiting the **Orbital Hall Effect** in light metals (e.g., Ti, Cr, Mn) converted to spin torque at engineered interfaces, achieving high efficiency with low resistivity.
- Field-free perpendicular switching using lateral composition gradients, exchange bias, or out-of-plane spin polarizations from low-symmetry crystals ($\text{WTe}_2$).

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 3.75):** Enables massive, non-volatile on-chip weight storage directly next to AI compute units (eliminating off-chip HBM bottlenecks).
2. **Compute Efficiency (Comp = 4.25):** Sub-nanosecond write speeds approach SRAM performance at ~3–5× higher density.
3. **Energy Efficiency (Energy = 4.5):** Zero static leakage power in non-volatile caches and lower dynamic write energy.
4. **Scientific Discovery (Sci = 3.75):** Advances topological spin-orbit and orbitronic transport physics.
5. **Autonomy & Control (Auto = 2.75):** Instant-on, radiation-tolerant non-volatile memory for autonomous edge/space AI.
6. **Tractability (Tract = 3.75):** Foundry-level 300 mm SOT-MRAM pilot lines already exist.
7. **Verifiability (Verif = 4.25):** Critical switching current $J_c$, tunneling magnetoresistance (TMR), and endurance cycles are directly measurable.
8. **Cross-Domain Leverage:** Feeds into neuromorphic synapses and cryogenic superconducting-spintronic memory.

---

### PHY-029 — Overcoming the Skyrmion Hall Effect and Defect Pinning in Topological Racetrack Memory

- **Discipline:** Physics
- **Subfield:** Spintronics & Topological Magnetism
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** INDIRECT
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2028–2034
- **Priority Score:** 3.30 / 5.00 *(Cap: 3, Comp: 3.5, Energy: 4, Sci: 3.75, Auto: 2.25, Tract: 3, Verif: 3.75)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Both (Topological Soliton Dynamics + Defect Pinning Physics) | Research Maturity: Active Frontier | AI Relevance: Indirect — Promises ultra-dense, low-energy neuromorphic synapses and racetrack memory for AI edge weights | Evidence Quality: High (peer-reviewed *Nature Reviews Materials* 2017 Fert et al. review)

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
- Fert, A., Reyren, N., & Cros, V. (2017). *Magnetic skyrmions: advances in physics and potential applications*. Nature Reviews Materials, 2, 17031. DOI: [10.1038/natrevmats.2017.31](https://doi.org/10.1038/natrevmats.2017.31)

#### 6. Potential Breakthrough Paths
- Compensated synthetic antiferromagnetic (SAF) skyrmions eliminating SkHE combined with voltage-controlled magnetic anisotropy (VCMA) gating.
- Embracing stochastic skyrmion motion for probabilistic/reservoir neuromorphic computing rather than deterministic shift registers.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 3):** High-density 3D racetrack storage and analog skyrmion-count synaptic weights.
2. **Compute Efficiency (Comp = 3.5):** Compact physical reservoir computing and reshuffling-free stochastic logic.
3. **Energy Efficiency (Energy = 4):** Ultra-low depinning currents compared to magnetic domain walls.
4. **Scientific Discovery (Sci = 3.75):** Probes topological soliton physics in disordered media.
5. **Autonomy & Control (Auto = 2.25):** Limited direct impact on control agents.
6. **Tractability (Tract = 3):** Requires breakthroughs in pinning-free film deposition or SAF integration.
7. **Verifiability (Verif = 3.75):** Lorentz TEM, MOKE, and Hall-effect imaging directly track skyrmion trajectories.
8. **Cross-Domain Leverage:** Connects to superconducting vortices and topological photonics.

---

### PHY-030 — Low-Damping Coherent Spin-Wave Propagation and Nonlinear Interference in Nanoscale Magnonic Logic

- **Discipline:** Physics
- **Subfield:** Spintronics & Magnonics
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** INDIRECT
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2028–2035
- **Priority Score:** 3.30 / 5.00 *(Cap: 3, Comp: 3.5, Energy: 4, Sci: 3.75, Auto: 2.25, Tract: 3, Verif: 3.75)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Scientific Open Problem (Wave-Based Computing Physics) | Research Maturity: Active Frontier | AI Relevance: Indirect — Enables charge-free, Joule-heating-free wave-based inference and RF signal processing at sub-100 nm wavelengths | Evidence Quality: High (peer-reviewed *Nature Physics* 2015 Chumak et al. review)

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
- Chumak, A. V., Vasyuchka, V. I., Serga, A. A., & Hillebrands, B. (2015). *Magnon spintronics*. Nature Physics, 11, 453–461. DOI: [10.1038/nphys3347](https://doi.org/10.1038/nphys3347)

#### 6. Potential Breakthrough Paths
- Voltage-controlled magnetoelectric (strain/multiferroic) magnon transducers to cut transduction energy by orders of magnitude.
- Inverse-designed 2D magnonic crystals acting as passive, ultra-compact wave-interference neural layers.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 3):** Enables compact, GHz-THz analog wave-interference accelerators for RF/edge signal AI.
2. **Compute Efficiency (Comp = 3.5):** Wave superposition performs parallel linear/nonlinear interference in zero-charge-flow media.
3. **Energy Efficiency (Energy = 4):** Avoids Ohmic Joule heating during wave propagation.
4. **Scientific Discovery (Sci = 3.75):** Advances nonlinear wave physics and hybrid magnon-phonon/photon systems.
5. **Autonomy & Control (Auto = 2.25):** Limited direct impact on control software.
6. **Tractability (Tract = 3):** Transduction loss remains a major barrier to competitive system-level energy.
7. **Verifiability (Verif = 3.75):** Brillouin light scattering (BLS) and VNA spin-wave spectroscopy directly image wave interference.
8. **Cross-Domain Leverage:** Connects to RF filters, 6G communications, and hybrid quantum magnonics.

---

### PHY-031 — Reducing Kapitza Thermal Boundary Resistance Across Heterogeneous Interfaces in 3D-Stacked Chips

- **Discipline:** Physics
- **Subfield:** Nanoscale Heat Transfer & Phononics
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2030
- **Priority Score:** 3.96 / 5.00 *(Cap: 4, Comp: 4.25, Energy: 4.25, Sci: 3.75, Auto: 3, Tract: 4.25, Verif: 4.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Both (Interfacial Phonon Physics + Bonding Engineering) | Research Maturity: Active Frontier | AI Relevance: Direct — Thermal bottlenecks in 3D-stacked HBM/logic AI accelerators force frequency throttling and limit vertical stacking density | Evidence Quality: High (peer-reviewed *Nature Reviews Physics* 2021 Chen review and experimental TBR measurements)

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
- Chen, G. (2021). *Non-Fourier phonon heat conduction at the microscale and nanoscale*. Nature Reviews Physics, 3, 555–569. DOI: [10.1038/s42254-021-00334-1](https://doi.org/10.1038/s42254-021-00334-1)

#### 6. Potential Breakthrough Paths
- AI-guided discovery of 1–3 nm vibrational "phonon-bridge" interlayers (e.g., $\text{BN}$, $\text{SiC}$, or self-assembled monolayers) that smoothly grade acoustic impedance.
- Monolithic diamond-on-silicon/GaN integration with atomically sharp, carbide-free interfaces.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 4):** Unlocks taller 3D logic-on-memory stacks (e.g., 16+ HBM tiers and 3D chiplets) without thermal meltdown.
2. **Compute Efficiency (Comp = 4.25):** Prevents thermal clock throttling in dense AI training accelerators.
3. **Energy Efficiency (Energy = 4.25):** Lowers die operating temperatures, exponentially reducing transistor leakage power and chiller load.
4. **Scientific Discovery (Sci = 3.75):** Advances non-equilibrium interfacial phonon transport physics.
5. **Autonomy & Control (Auto = 3):** Enables tighter thermal-aware workload scheduling.
6. **Tractability (Tract = 4.25):** Immediate industrial pull from HBM and CoWoS/hybrid-bonding AI packaging.
7. **Verifiability (Verif = 4.5):** TDTR and steady-state thermal test vehicles directly measure TBR in $\text{m}^2\cdot\text{K/GW}$.
8. **Cross-Domain Leverage:** Directly benefits power electronics (GaN/SiC EVs), aerospace, and laser diodes.

---

### PHY-032 — Modeling Non-Fourier Ballistic and Quasiballistic Phonon Transport in Nanoscale Hotspot Dissipation

- **Discipline:** Physics
- **Subfield:** Nanoscale Heat Transfer & Phononics
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2031
- **Priority Score:** 3.61 / 5.00 *(Cap: 3.5, Comp: 3.75, Energy: 3.75, Sci: 4, Auto: 2.75, Tract: 3.75, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Scientific Open Problem | Research Maturity: Active Frontier | AI Relevance: Direct — Standard Fourier thermal models underpredict peak hotspot temperatures in sub-5 nm GAAFETs, risking premature AI chip degradation | Evidence Quality: High (peer-reviewed *Nature Reviews Physics* 2021 and *PRL*/*Nature Materials* phonon-hydrodynamics studies)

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
- Chen, G. (2021). *Non-Fourier phonon heat conduction at the microscale and nanoscale*. Nature Reviews Physics, 3, 555–569. DOI: [10.1038/s42254-021-00334-1](https://doi.org/10.1038/s42254-021-00334-1)

#### 6. Potential Breakthrough Paths
- Physics-informed neural operators (PINOs) trained on *ab initio* phonon BTE solutions to act as fast nanoscale thermal surrogates in EDA.
- Exploiting phonon hydrodynamics ("second sound") in 2D materials (graphene, h-BN) as active lateral heat spreaders.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 3.5):** Enables aggressive 3D transistor/GAAFET floorplanning without conservative thermal guardbands.
2. **Compute Efficiency (Comp = 3.75):** Higher sustained boost clocks on AI dies.
3. **Energy Efficiency (Energy = 3.75):** Eliminates hotspot-induced thermal runaway and leakage spikes.
4. **Scientific Discovery (Sci = 4):** Advances non-equilibrium statistical mechanics of phonons and hydrodynamic heat flow.
5. **Autonomy & Control (Auto = 2.75):** Informs predictive thermal-throttling firmware.
6. **Tractability (Tract = 3.75):** AI surrogate models for BTE are already showing strong speedups.
7. **Verifiability (Verif = 4):** Nanoscale thermometry (Raman, SThM, TDTR) validates hotspot profiles.
8. **Cross-Domain Leverage:** Informs thermoelectric energy harvesting and ultrafast laser-matter interactions.

---

### PHY-033 — Critical Heat Flux and Flow-Instability Limits in Monolithically Embedded Two-Phase Microfluidic Cooling

- **Discipline:** Physics
- **Subfield:** Fluid Dynamics & Phase-Change Heat Transfer
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2030
- **Priority Score:** 4.00 / 5.00 *(Cap: 4, Comp: 4.25, Energy: 4.5, Sci: 3.5, Auto: 3.25, Tract: 4.25, Verif: 4.5)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Both (Two-Phase Boiling Physics + Microfabrication Engineering) | Research Maturity: Active Frontier | AI Relevance: Direct — Next-generation AI GPUs exceed $100\text{–}300\text{ W/cm}^2$ average and $>1\text{ kW/cm}^2$ local flux, outstripping air and cold-plate cooling | Evidence Quality: High (peer-reviewed *Nature* 2020 van Erp et al. demonstration)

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
- van Erp, R., Soleimanzadeh, R., Nela, L., Kampitsis, G., & Matioli, E. (2020). *Co-designing electronics with microfluidics for more sustainable cooling*. Nature, 585, 211–216. DOI: [10.1038/s41586-020-2666-1](https://doi.org/10.1038/s41586-020-2666-1)

#### 6. Potential Breakthrough Paths
- Hierarchical vapor-venting porous membranes or superhydrophilic nanostructured microchannel walls that passively separate vapor and liquid pathways.
- Co-designing backside power delivery (BSPDN) and microfluidic manifolds on 300 mm silicon wafers.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 4):** Enables $>1000\text{ W}$ AI accelerator dies and dense 3D rack-scale packaging.
2. **Compute Efficiency (Comp = 4.25):** Allows maximum sustained clock speeds without thermal throttling.
3. **Energy Efficiency (Energy = 4.5):** Cuts data-center cooling PUE overhead (water/chiller energy) by enabling high-temperature liquid heat recovery.
4. **Scientific Discovery (Sci = 3.5):** Advances microscale multiphase fluid mechanics and phase-change physics.
5. **Autonomy & Control (Auto = 3.25):** Enables real-time dynamic flow-valve control matched to AI compute bursts.
6. **Tractability (Tract = 4.25):** Single-phase embedded microfluidics is already validated; two-phase stabilization is actively progressing.
7. **Verifiability (Verif = 4.5):** Heat flux ($\text{W/cm}^2$), pressure drop, and COP are directly measurable.
8. **Cross-Domain Leverage:** Impacts EV inverters, aerospace avionics, and concentrated photovoltaics.

---

### PHY-034 — Multi-Scale Gyrokinetic Turbulence Modeling from Ion to Electron Scales in Burning Fusion Plasmas

- **Discipline:** Physics
- **Subfield:** Plasma Physics & Magnetic Confinement Fusion
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2033
- **Priority Score:** 3.75 / 5.00 *(Cap: 3.25, Comp: 3.75, Energy: 4.75, Sci: 4.5, Auto: 3, Tract: 3.25, Verif: 3.75)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Scientific Open Problem | Research Maturity: Active Frontier | AI Relevance: Direct — Fusion energy provides the gigawatt-scale carbon-free baseload power needed for frontier AI data centers, and AI surrogates are essential to accelerate gyrokinetic codes | Evidence Quality: High (peer-reviewed *Reviews of Modern Physics* / *Nuclear Fusion* gyrokinetic literature)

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
- Garbet, X., Idomura, Y., Villard, L., & Watanabe, T. H. (2010). *Gyrokinetic simulations of turbulent transport*. Nuclear Fusion, 50(4), 043002. DOI: [10.1088/0029-5515/50/4/043002](https://doi.org/10.1088/0029-5515/50/4/043002)

#### 6. Potential Breakthrough Paths
- Physics-informed neural operators and foundation models trained on curated exascale gyrokinetic databases to predict turbulent transport fluxes in milliseconds.
- Adaptive-mesh, GPU-native particle-in-cell/continuum algorithms for burning-plasma regimes (ITER, SPARC).

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 3.25):** Accelerates design of compact, high-gain fusion reactors (stellarators and high-field tokamaks).
2. **Compute Efficiency (Comp = 3.75):** Neural surrogates replace million-GPU-hour turbulence runs with millisecond inference.
3. **Energy Efficiency (Energy = 4.75):** Unlocks abundant, firm, zero-carbon electricity for gigawatt-scale AI compute clusters.
4. **Scientific Discovery (Sci = 4.5):** Solves multi-scale kinetic plasma turbulence.
5. **Autonomy & Control (Auto = 3):** Feeds fast transport predictions into real-time plasma scenario optimization.
6. **Tractability (Tract = 3.25):** Exascale datasets and neural surrogates are actively advancing, though alpha-heating regimes await burning-plasma validation.
7. **Verifiability (Verif = 3.75):** Validated against diagnostic heat-flux profiles on JET, ASDEX Upgrade, and DIII-D.
8. **Cross-Domain Leverage:** Informs astrophysical plasma turbulence (solar wind, accretion disks) and general 5D/6D PDE solvers.

---

### PHY-035 — Real-Time Prediction and Suppression of Edge-Localized Modes (ELMs) and Tokamak Disruptions

- **Discipline:** Physics
- **Subfield:** Plasma Physics & Autonomous Reactor Control
- **Problem Category:** Scientific open problem
- **Status:** OPEN
- **Research Maturity:** FRONTIER
- **AI Relevance:** HIGH
- **Evidence Quality:** HIGH
- **Timeline Outlook:** 2027–2030
- **Priority Score:** 3.95 / 5.00 *(Cap: 3.5, Comp: 3.25, Energy: 4.5, Sci: 4, Auto: 4.75, Tract: 3.75, Verif: 4)*
- **Classification Notes:** Original classification labels (normalized to README §6 vocabularies): Problem Category: Both (MHD Stability Physics + Sub-Millisecond Control Engineering) | Research Maturity: Active Frontier | AI Relevance: Direct — Flagship testbed for physics-grounded deep reinforcement learning (RL) in safety-critical continuous control, and essential for commercial fusion power | Evidence Quality: High (peer-reviewed *Nature* 2022 Degrave et al. RL tokamak control)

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
- Degrave, J., Felici, F., Buchli, J., Neunert, M., Tracey, B., Carpanese, F., Ewalds, T., Hafner, R., Abdolmaleki, A., de Las Casas, D., Donner, C., Fritz, L., Galperti, C., Huber, A., Keeling, J., Tsimpoukelli, M., Kay, J., Merle, A., Moret, J.-M., Noury, S., Pesamosca, F., Pfau, D., Sauter, O., Sommariva, C., Coda, S., Duval, B., Fasoli, A., Kohli, P., Kavukcuoglu, K., Hassabis, D., & Riedmiller, M. (2022). *Magnetic control of tokamak plasmas through deep reinforcement learning*. Nature, 602, 414–419. DOI: [10.1038/s41586-021-04301-9](https://doi.org/10.1038/s41586-021-04301-9)

#### 6. Potential Breakthrough Paths
- Safe, physics-constrained offline/model-based RL trained on differentiable 3D MHD + neural plasma simulators for zero-shot reactor transfer.
- Real-time integrated control combining RMP coils, pellet pacing, and magnetic shaping to hold plasmas in ELM-free regimes.

#### 7. AI Impact Dimensions (1–5; same seven component ratings used in Priority Score):
1. **Capability (Cap = 3.5):** Pushes safe, physics-constrained RL to millisecond continuous control of unstable nonlinear systems.
2. **Compute Efficiency (Comp = 3.25):** Requires ultra-low-latency (<100 µs) edge inference on FPGA/ASIC hardware.
3. **Energy Efficiency (Energy = 4.5):** Directly enables reliable, steady-state commercial fusion power plants for AI infrastructure.
4. **Scientific Discovery (Sci = 4):** Uncovers optimal non-equilibrium plasma-confinement trajectories.
5. **Autonomy & Control (Auto = 4.75):** Premier physical-world benchmark for autonomous safety-critical control under uncertainty.
6. **Tractability (Tract = 3.75):** Active collaborations across DIII-D, KSTAR, TCV, and private fusion startups.
7. **Verifiability (Verif = 4):** Directly measurable via disruption false-negative/false-positive rates and ELM heat-flux reduction.
8. **Cross-Domain Leverage:** Transfers to hypersonic flight control, power-grid stabilization, and industrial process control.
