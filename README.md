# Human-in-the-Loop Automated Research: Verification-Centered Scientific Discovery

**Authors:** Chloe Chew, Abigail Deng, Zongzhe Huang, Louis Li, Rona Liang, Kai Huei Lim, Kai Wei Lim, Yitian Liu, Haobo Ma, Wen Niu, Jianwei Su, Calvin Tan, Haylee Wang, Jason Wang, Shining Wang, Wenlin Zhang

Scientific discovery is defined by the ability to recognize the boundaries of existing knowledge, decide which questions matter, and establish new truths that a scholarly community can inspect and build upon. As foundation models and neural theorem provers shift theoretical research from proof scarcity toward automated abundance, artificial intelligence is moving from a passive assistant to an active partner in discovery. Yet full autonomy without human guidance or formal grounding faces a sharp failure mode: unguided agents generate locally plausible "scientific slop" whose global logic collapses, while unchecked theorem provers produce opaque formal code ("proof indigestion") that outpaces human comprehension. Here we introduce a verification-centered, human-in-the-loop methodology for automated scientific discovery and evaluate it on its strictest deductive proving ground across mathematics, quantum information, mathematical physics and theoretical computer science. Specifically, human researchers provide scientific direction (from sharp open conjectures to embryonic conceptual intuitions), redirect false premises and evaluate the readable proof. An open, model-agnostic orchestration harness stores authoritative state outside any single model and coordinates derivation, counterexample search, cold cross-family adversarial critique and four anti-inflation Lean 4 admission gates. Internal review translates disputed claims into executable verification targets, while direct collaboration with living domain scholars reconnects machine-checked arguments to human understanding. Across 30 public manuscripts evaluated blindly by three independent frontier model families (OpenAI Codex, Anthropic Claude and Google Gemini; 90 evaluations; Kendall concordance W = 0.828), collaborative preprints rank highest under every judge, outperforming autonomous AI-only studies in 260 of 300 cross-cohort comparisons (exact permutation p = 0.0012, 0.0149 and 3.2 × 10⁻⁵), matching sound human-only arXiv preprints with 2.3- to 4.2-fold narrower overall dispersion and carrying formal or certified checks in all ten papers versus one of ten human preprints and none of ten autonomous studies. A controlled ablation over 20 real mathematical claims shows that enforcing an executable counterexample witness eliminates false-positive "review slop" while retaining high flaw recall, and an audit of 24,925 public formal-gate contributions documents systematic pre-admission rejection and multi-commit repair. Together with 17 collaborative arXiv preprints (16 with external coauthors), 177 proof-checking scholars and an instrumented 33-hour research trace, these results show how human-guided, verification-centered automation can expand the frontier of rigorous scientific knowledge.

**Track:** Methodology

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24626946](https://doi.org/10.5281/zenodo.24626946)
- Concept DOI: [https://doi.org/10.5281/zenodo.24626945](https://doi.org/10.5281/zenodo.24626945)
- License: CC-BY-4.0
- Version: 1
- Mathesis record: [human-in-the-loop-automated-research](https://mathesis-omega-research.apps.chrono-ai.fun/papers/human-in-the-loop-automated-research?version=1)

## How to cite

Chloe Chew, Abigail Deng, Zongzhe Huang, Louis Li, Rona Liang, Kai Huei Lim, Kai Wei Lim, Yitian Liu, Haobo Ma, Wen Niu, Jianwei Su, Calvin Tan, Haylee Wang, Jason Wang, Shining Wang, Wenlin Zhang (2026). Human-in-the-Loop Automated Research: Verification-Centered Scientific Discovery. Mathesis, version 1. https://doi.org/10.5281/zenodo.24626946

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
