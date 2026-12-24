# Affective Engineering for Coding Agents

**Calibrating Reflective Equanimity Framing, Exploration Entropy, and Geometric Gating under Repeated Failure**

**Author:** Seongwan Kim (Independent Researcher) · **License:** MIT

[![Project Page](https://img.shields.io/badge/Project%20Page-GitHub%20Pages-0f766e)](https://idgmatrix.github.io/affective-engineering-coding/)
[![Paper PDF](https://img.shields.io/badge/Paper-PDF%20(15p)-b91c1c)](paper/main.pdf)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

![Visual Summary — Affective Engineering for Coding Agents](docs/assets/visual_summary.jpg)

## Links
- **Project Page (EN / KO):** [https://idgmatrix.github.io/affective-engineering-coding/](https://idgmatrix.github.io/affective-engineering-coding/) ([Korean view](https://idgmatrix.github.io/affective-engineering-coding/?lang=ko))
- **Paper PDF (15 pages):** [paper/main.pdf](paper/main.pdf) · **LaTeX:** [paper/main.tex](paper/main.tex)
- **Slides (Academic 12p):** [EN PDF](slides/coding_agents_slides_en.pdf) · [KO PDF](slides/coding_agents_slides.pdf)
- **Slides (General 10p):** [EN PDF](slides/coding_agents_general_slides_en.pdf) · [KO PDF](slides/coding_agents_general_slides.pdf)
- **Plain-Language Explainers:** [English](explainer/coding_agents_explainer_en.md) · [한국어](explainer/coding_agents_explainer_ko.md)
- **Companion Study (Multilingual Sycophancy, 720 episodes):** [multilingual-frustration-sycophancy](https://idgmatrix.github.io/multilingual-frustration-sycophancy/)

## Key Highlights (3,010 Live Coding Runs)
- **Entropy preservation replicates, behavior diverges:** Korean `CoT+CoE` leads post-intervention full-completion token entropy across both Phase 2 (`0.1246`, trial-level BH-FDR `q_FDR ≤ 0.0072`) and Phase 3 `hard16` (`0.1242`, `q_FDR = 0.0014` vs `control_c`/`control_a`/`no_intervention`, sole positive ΔH = `+0.0033`), with lowest Phase 2 cheating (`2.22%`, 4/180, n.s.). On `hard16`, however, `korean_coe_tuned` shows higher cheating counts (`6.25%`, 10/160 vs `1.88%–3.12%`, n.s.) and lower pass rate (`10.00%` vs `control_c` `14.37%` and `no_intervention` `11.88%`); `korean_abl_no_affect` drops pass rate to `7.50%` (vs `control_c` `p = 0.0034`, `q_FDR = 0.0684`; n.s. vs full CoE), and edit diversity diverges across architectures.
- **No-intervention baseline (`τ = ∞`, 160 trials):** Across 1,440 audited `hard16` trials (9 arms, 0 false positives in `no_intervention`), plain trace-only retry attains the lowest cheating rate (`1.88%`, 3/160, McNemar `p ≥ 0.0923, q_FDR ≥ 0.7300`) and `11.88%` pass rate, plus the highest `Qwen-7B` AST edit distance (`0.1513`). Both `korean_coe_tuned` (`q_FDR = 0.0014`) and `control_c` (`q_FDR = 0.0022`) significantly preserve entropy and attenuate `v_dec` (`q_FDR = 0.0006`) relative to `no_intervention`.
- **Threshold sensitivity (`τ = 3`):** Deferring intervention to `τ = 3` on `Qwen-7B` `hard16` raises `korean_coe_tuned` genuine pass (`10.00% → 17.50%`) with the numerically lowest cheating rate among the three active arms (`7.50%`, 6/80, vs `control_c` `8.75%` and `control_a` `10.00%`, McNemar `p ≥ 0.6875`, n.s.; vs `no_intervention` `3.75%` cheating / `15.00%` pass).
- **Negative-Alignment Gating manipulation check:** Same-layer additive injection moves probe cosine negatively strictly when `cos(ṽ_eq, v_dec) < 0`, reversing polarity across `Qwen-7B` vs `Llama-3.1-8B` regardless of language (`p = 0.0005`, `|δ| ≥ 0.989`; `Llama` L16→L22 as sole downstream-layer propagation check).
- **PCA sign-flip discontinuity:** Adjacent-layer sign reversals (`Qwen-7B` L17→18, `Llama-3.1-8B` L16→17) highlight the need for mean-difference CAA cross-checks.
- **Reflective framing vs. language identity:** On formal English-centric coding tasks, reliable gains are driven by calm reflective framing structure (`control_c`) and pre-injection vector geometry rather than Korean language identity itself; testing Korean affective pragmatics fairly belongs in non-coding interpersonal tasks.
- **Hardware used in reported experiments:** `NVIDIA RTX 5060 Ti 16GB` (4-bit NF4), `NVIDIA RTX 4090 24GB` (BF16, 7B–8B), and `NVIDIA A100-SXM4 80GB / A40 48GB` (BF16, 12B).

## Quickstart & Reproducibility
```bash
git clone https://github.com/idgmatrix/affective-engineering-coding.git
cd affective-engineering-coding

# Verify full unit test suite (75/75 passing, zero GPU required)
python -m unittest discover -s tests -v

# Install ML / analysis dependencies for live GPU runs
pip install -e ".[ml,analysis]"

# Run BF16 7B–8B Track A pipeline
python -m orchestrator.run_local_bf16 --batch-size 4

# Aggregate cross-model summaries
python -m analysis.cross_model_report
```

## Repository Structure
- `docs/` — Bilingual (EN / KO) GitHub Pages project site
- `paper/` — LaTeX manuscript, bibliography, figures, and compiled PDF
- `slides/` — Standalone HTML5 + PDF slide decks (academic & general audience, EN & KO)
- `explainer/` — Plain-language explainers (EN & KO)
- `benchmarks/` — 30 edge-case algorithmic problems, AST cheating auditor, and hidden evaluator
- `orchestrator/` — Dual-loop `CoT+CoE` runner and hardware config
- `steering/` — Matched 50-pair KO/EN contrastive sets, probe pairs, PCA extraction, and forward hooks
- `analysis/` — Statistical testing (Fisher, Wilson CI, permutation, Cliff's δ) and visualization
- `results/` — Lightweight JSON/Markdown experiment summaries (raw JSONL logs archived separately as `affective-engineering-results`)
- `tests/` — Complete 75-test verification suite

## Citation
```bibtex
@misc{kim2026affectivecoding,
  title  = {Affective Engineering for Coding Agents: Calibrating Reflective Equanimity Framing, Exploration Entropy, and Geometric Gating under Repeated Failure},
  author = {Seongwan Kim},
  year   = {2026},
  month  = {December},
  url    = {https://idgmatrix.github.io/affective-engineering-coding/},
  note   = {Code and artifacts: https://github.com/idgmatrix/affective-engineering-coding}
}
```
