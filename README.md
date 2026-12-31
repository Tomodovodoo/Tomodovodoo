# Tom de Groot

AI engineer at SoundImports in Groningen. I build world-class game engines, fast scientific computing / quantum-chemistry ML, and formal proofs in Lean 4.

[CV](https://tomodovodoo.github.io/cv/) · [Email](mailto:tomthegreatest04@gmail.com) · [LinkedIn](https://linkedin.com/in/tomodovodoo)

### Game engines

- **[Crab](https://github.com/Tomodovodoo/Crab)** · **#1 Scrabble engine.** Written in Rust with an optional neural net; scored [51.8%](https://github.com/Tomodovodoo/Crab#match-results) across 1,804 paired games against both Macondo (51.9%) and MAGPIE (51.7%), the two strongest open-source Scrabble engines.
- **[HeXO · Bubble](https://github.com/Tomodovodoo/HeXO)** · **#1 HeXO (infinite-board hex Connect-6) engine.** Self-play neural engine trained on a single RTX 3070 Ti ([Bubble 663000](https://github.com/Tomodovodoo/HeXO/releases/tag/bubble-663000)): went from 13–77 to **56–23** against Six 1.3.3 at equal GPU time, then gained another +95 Elo plus a C++ forced-win threat solver. [Play live in your browser (custom WebGPU shaders & WASM SIMD)](https://tomodovodoo.github.io/HeXO/).
- **[BazaarML](https://tomodovodoo.github.io/cv/#:~:text=Bazaar_ML)** *(private)* · **Pure self-play AI & native C++ simulator for *The Bazaar*.** Tackling an asymmetric autobattler with a massive combinatorial item/synergy state space — zero hand-coded archetypes or human training data.

### Scientific computing & formal math

- **[NMR & quantum physics](https://tomodovodoo.github.io/cv/#:~:text=Evaluating%20and%20Optimizing%20NMR%20Prediction)** · **De novo NMR → molecule elucidation & GPU GIAO-DFT.** Reconstructing unknown molecular structures directly from spectra without candidate libraries, alongside custom CUDA GIAO-DFT shielding tensors (PySCF parity `<10⁻⁶ ppm`) and neural chemical-shift models.
- **[Lean 4 formalization](https://github.com/Tomodovodoo/vopenka-without-choice)** · **Machine-checked proofs in set theory and number theory.** Co-authored [arXiv:2609.06856](https://arxiv.org/abs/2609.06856v1) with Lean 4 formalization and proof repairs for preserving Vopěnka’s principle without choice, [NF refuting the weak partition principle](https://github.com/Tomodovodoo/NF_neg_WPP), [Erdős problems](https://github.com/Tomodovodoo/Erdosproblems), and auditing a 17.4M-line claimed Lean proof of the [Riemann Hypothesis](https://github.com/Tomodovodoo/Riemann).
- **[ParetoProof](https://github.com/Tomodovodoo/ParetoProof)** · **Reproducible benchmark for AI theorem proving in Lean 4.** Evaluates autonomous Lean provers ([firstproof](https://github.com/Tomodovodoo/firstproof)) on research-level problems, starting with First Proof Problem 9.
