# Revision checklist (EAAI submission)

Source: feedback from Annapurna J (co-author, VIT), chat export dated 29 June to 29 November 2026.
Target journal: Engineering Applications of Artificial Intelligence (EAAI).

## Status

| # | Requested change | Status in `main.tex` | Needs |
|---|------------------|----------------------|-------|
| 1 | Replace overclaims about arbitrage-free or consistent output | Partly done. Abstract and conclusion already say "no formal guarantee". "production-grade requirement" still in intro. | Text edit: remove "production-grade", tone down "consistent surface" wording. |
| 2 | Add an AI methodological contribution subsection | Done (`sec:ai-contribution`). | Review wording. |
| 3 | Add one full system architecture or framework figure | Done (`fig:framework`, TikZ). | None. |
| 4 | Strengthen reproducibility and code availability | Text present, but code is not yet in a usable form (notebook only). | Refactor notebook into a package and add scripts (see repo README). |
| 5 | Expand related work with AI-engineering and constraint-aware learning | Done (Sec. 1.5 and 2.2). | Check reference count. |
| 6 | Clarify SPY dataset source and reproducibility | Done (Sec. 4.5). | None. |
| 7 | Clarify whether inference time includes graph construction; explain or remove "convex projection" | Partly done (inference timing scope stated). The projection is still described in detail. | Decide whether to keep the projection and justify it. |
| 8 | Separate static and day-ahead result tables | Done (`tab:results`, `tab:dayahead`). | None. |
| 9 | Add practical implications section | Done (Sec. 4.10). | None. |
| 10 | Add GNN + PAVA experiment (if time permits) | Not done. | Experiment. |
| 11 | Add a projection-only baseline and pre-projection GNN results | Not done. | Experiment. |
| 12 | Add IV-removed ablation for input leakage | Not done. | Experiment. |
| 13 | Report end-to-end runtime, not only forward pass | Not done. Current table compares GNN forward pass with SVI/SABR full calibration. | Experiment (time graph build + inference + projection for GNN too). |
| 14 | Strengthen financial-engineering motivation in introduction (pricing stack, risk systems, surface repair, production constraints, reproducible public-data validation) | Partly done. | Text edit. |
| 15 | Clarify novelty against Ackerer et al. and Fengler | Partly done (intro paragraph on Fengler). Ackerer needs an explicit novelty paragraph. | Text edit. |
| 16 | Shorten the title to one of the proposed options | Not done. Current title is "Graph-Based Relational Learning for Reducing Arbitrage Violations in Implied Volatility Surfaces". | Decide title. |
| 17 | Expand references (journal feedback asked for at least 35 for the Computational Economics option) | Not needed for EAAI, but about 35 references in file. | Check count. |

## Known issues found while reviewing the manuscript

- `Section~\ref{sec:hardconstraint}` is referenced in the projection section, but no such label exists. Point it at the ArbConstrainedAttnGNN subsection (`\label` missing there too).
- The conclusion ends with a truncated sentence ("...intraday updates as an online learning extension that u"). Needs completing.
- Section 4.4 says "every static comparison" has p < 1e-29, but GNN vs SABR butterfly has p = 2.9e-2 in `tab:stats`.
- Section 4.2 says SVI is better "on individual low-volatility days", but the test period has no low-regime days.
- "a 34% degradation on each" in the ablation: 65.35/43.13 and 0.0550/0.0363 are both about 52% higher. The 34% is the reverse direction (43.13 is 34% lower than 65.35). State it consistently.
- Radial basis (thin-plate-spline) interpolation is cited to Graph WaveNet (`wu2019graph`), which is not the right reference.
- Day-ahead table names the model `ArbConstrainedGNN` in the DM table but `ArbConstrainedAttnGNN` elsewhere.
- The Kaggle AAPL URL says `2016-2020` while the title says `Q1 2016 to Q1 2023`. Check the link.
- Figures (`fig_arb_raw.png`, `fig_training_loss.png`, `fig_surface_3d.png`, `fig_regime_comparison.png`) are not in the repo yet. Add them under `paper/figures/` and update the paths, or the PDF will not compile.
