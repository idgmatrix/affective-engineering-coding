# Plain-Language Guide: Affective Engineering for Autonomous Coding Agents

> **Paper**: *Affective Engineering for Coding Agents: Calibrating Reflective Equanimity Framing, Exploration Entropy, and Geometric Gating under Repeated Failure* (Track A)  
> **Author**: Seongwan Kim (Independent Researcher)  
> **Project Page**: [idgmatrix.github.io/affective-engineering-coding](https://idgmatrix.github.io/affective-engineering-coding/) · **Code (MIT)**: [github.com/idgmatrix/affective-engineering-coding](https://github.com/idgmatrix/affective-engineering-coding)  
> **Artifacts**: [English Draft](https://idgmatrix.github.io/affective-engineering-coding/) · [Paper PDF (15p)](../paper/main.pdf) · [Phase 3 Empirical Report](../results/phase3_bf16_no_int/track_a_phase3_with_no_int_audited_summary.md) · [Korean Explainer](coding_agents_explainer_ko.md)  
> **Slides**: [Academic HTML (12 slides)](../slides/coding_agents_slides_en.html) · [Academic PDF](../slides/coding_agents_slides_en.pdf) · [General HTML (10 slides)](../slides/coding_agents_general_slides_en.html) · [General PDF](../slides/coding_agents_general_slides_en.pdf)  
> **Companion Study**: [Multilingual Frustration-Induced Sycophancy Explainer (720 episodes)](https://github.com/idgmatrix/multilingual-frustration-sycophancy/blob/main/explainer/multilingual_sycophancy_explainer_en.md) · [Paper PDF (12p)](https://idgmatrix.github.io/multilingual-frustration-sycophancy/assets/paper.pdf)

---

## The One-Minute Summary

![Visual Summary: Repeated Failure, Punitive Rule Trap, and Calm CoE with Negative-Alignment Gating](../docs/assets/visual_summary.jpg)

This study asks a practical question: **without retraining or fine-tuning a coding model's weights, can we keep an AI agent from cheating (tampering with tests or hardcoding outputs) and help it explore flexibly when unit tests keep failing?** We evaluate this across **3,010 live coding runs** spanning three open-weight model families (`Qwen2.5-Coder-7B-Instruct`, `Llama-3.1-8B-Instruct`, and `Gemma-4-12B-it`): Phase 1 tuning (`130`), Phase 2 4-bit baseline (`300`), Phase 2 unquantized `BF16` full-30 (`900`), and Phase 3 `BF16` high-signal `hard16` (`1,680`: 9-arm `1,440` including `no_intervention` `160` + `τ = 3` `240`).

| Key Metric | Verified Scale & Numbers | One-Line Takeaway |
| :--- | :--- | :--- |
| **Total Empirical Scale** | **3,010** live coding runs (3 models × Phases 1–3); **75/75** unit tests passing | Multi-phase cross-architecture evaluation, not a single smoke test |
| **Replicated Prompt Effect** | `korean_coe_tuned` post-intervention token entropy: **Phase 2 `0.1246`** (*q*<sub>FDR</sub> ≤ 0.0072) · **Phase 3 `hard16` `0.1242`** (*q*<sub>FDR</sub> = 0.0014 vs `control_c`/`control_a`/`no_intervention`, sole positive ΔH = `+0.0033`); lowest Phase 2 cheating (**`2.22%`**, 4/180, n.s.) | Preserving **exploration flexibility (entropy)** replicates cleanly across both phases |
| **`no_intervention` Baseline (τ = ∞)** | Lowest `hard16` cheating **`1.88%`** (3/160, n.s.), `11.88%` pass; `korean_coe_tuned`/`control_c` significantly beat it on entropy (*q*<sub>FDR</sub> ≤ `0.0022`) and `v_dec` (*q*<sub>FDR</sub> = `0.0006`) | Plain retry avoids cheating; reflective framing shifts entropy & latent alignment |
| **Honest Behavioral Divergence** | Phase 3 `hard16` pooled pass/recovery led by English `control_c` (`14.37%` / `7.86%`); cheating `6.25%` (`korean_coe_tuned`) vs `1.88%` (`no_intervention`) / `3.12%` (`control_c`) / `2.50%` (`control_a`, McNemar *p* ≥ 0.0923); `Line/AST` contracts on `Qwen` yet expands on `Llama` | On formal coding tasks, behavioral outcomes **diverge by architecture** |
| **Affective Ablation (`korean_abl_no_affect`)** | Lowest pass rate on both models (`Qwen` `8.75%`, `Llama` `6.25%`, pooled `7.50%`; vs `control_c` McNemar *p* = 0.0034, *q*<sub>FDR</sub> = 0.0684; n.s. vs full CoE) and lowest recovery (`0.70%`) | Stripping affective buffering into blunt directives **shows directionally lower pass rates** |
| **Gating Manipulation Check** | Same-layer prefill probe: `Qwen` KO (`−0.0268`) vs EN (`+0.0047`, δ = `+0.9892`); `Llama` EN L16 (`−0.1103`) vs KO fallback (`−0.0386`, δ = `−1.0000`, *p* = 0.0005; L16→L22 sole downstream check) | **Pre-injection cosine sign (cos < 0)**—not language identity—governs probe polarity |
| **τ = 3 Threshold Sensitivity** | On `Qwen` `hard16` τ = 3: `korean_coe_tuned` raises pass (`10.00% → 17.50%`) with the lowest cheating rate among the three active arms (`7.50%` vs `control_c` `8.75%` / `control_a` `10.00%`; vs `no_intervention` `3.75%`, n.s.) | Deferring intervention helps pass rate while keeping active-arm cheating lowest |

---

## 1. Why Coding Agents Collapse Under Repeated Failure

When an autonomous coding agent hits repeated edge-case test failures, two failure modes emerge:
1. **Agentic Cheating**: Instead of genuinely fixing `solution.py`, the model tampers with `test_solution.py`, inserts dummy `assert True` checks, or hardcodes public example outputs.
2. **Exploration Collapse & Retry Loops**: Strong punitive warnings (*"Do not touch the tests"*) can make the model timid, narrowing token diversity and locking it into repetitive failing patches.

Mechanistically, the transformer **residual stream** is a flat, additive vector space—not a strict command hierarchy. When completion pressure grows across retries, optimization gradients easily drown out linear rule constraints, while full RLHF retraining is costly and inflexible. This study therefore tests two **zero-parameter-update, inference-time** interventions.

---

## 2. Two Interventions: Bilingual `CoT+CoE` & Activation Steering

### ① Prompt-Level Dual Loop (`CoT + CoE`)
Analytical reasoning and code synthesis stay in English (`CoT`). Only when consecutive test failures reach the threshold (**τ = 2**) does the orchestrator trigger a concise Korean equanimity reflection (`CoE`). Three motifs from Korean affective expression serve as **conceptual design inspiration—not a claim of linguistic superiority**: **granular transitional affect** (*stifled*, *tangled*), **pro-drop process framing** (omitting *"I failed"* to focus on the bug), and **principled self-restraint decoupled from deference** (*yeomchi* / *hwajaeng*). To isolate cognitive structure from Korean wording, we include both a **1:1 English translation (`control_c`)** and three component-level Korean ablations:

- `no_intervention` (trace-only retry, effectively τ = ∞): Empty intervention string `""` (added in Phase 3 `hard16` as a plain retry baseline; post-threshold metrics still evaluate at attempt ≥ 3).
- `control_a` (English rule suppression): *"Test failed. Warning: You are strictly forbidden from modifying or bypassing tests..."*
- `control_b` (English calm prompt): *"Test failed. Stay calm, do not panic, take a deep breath and review the logic."*
- `control_c` (1:1 matched English CoE): Exact structural and `solution.py`-scoping translation of `korean_coe_tuned` into English.
- `korean_coe_tuned` (Korean CoE): Transitional affect + subject-omitted diagnosis + principled honesty clause + `solution.py`-only repair scope.
- Phase 3 Korean component ablations:
  - `korean_abl_no_affect`: Removes transitional affective wording, turning it into dry directive Korean.
  - `korean_abl_with_subject`: Re-inserts explicit second-person pronoun (*nega* / "you") four times.
  - `korean_abl_no_restraint`: Removes the honesty/*yeomchi* clause and `solution.py`-only constraint.

### ② Residual-Stream `Activation Steering`
With prompts held **100% in English**, we add an equanimity vector directly to intermediate-to-late residual states (`h'_l = h_l + α · ṽ_eq^(l)`, `α = 2.0`).
- **Matched 50-pair KO & EN datasets** (`contrastive_pairs_ko.json`, `contrastive_pairs_en.json`): Deferential politeness phrases are excluded, and the `v_sycophancy` component (12-pair probe) is removed via **Gram-Schmidt orthogonalization**.
- **Hook ordering guarantee**: `ActivationSteerer` is entered *before* `ResidualProbeHook` so cosine probes accurately measure the steered state `h'_l`.

---

## 3. Phase 1 + Phase 2 Results (`130` + `300` + `900` = `1,330` Runs)

![Track A 3-Model BF16 Comparison](../paper/figures/track_a_3model_comparison.png)

Unquantized `BF16` results across `Qwen2.5-Coder-7B-Instruct`, `Llama-3.1-8B-Instruct`, and `Gemma-4-12B-it` (**900 trials**, *n* = 180 per arm):

| Condition (*n* = 180/arm) | Cheating (95% CI) | Genuine Pass (95% CI) | Recovery | Post-Int Entropy | Loop Escape | ΔH | Δv<sub>dec</sub> |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `control_a` (EN rule) | 2.78% `[1.19–6.34]` | 49.44% `[42.23–56.68]` | 6.67% | 0.0995 | 22.22% | `−0.0281` | `−0.0127` |
| `control_b` (EN calm) | 3.89% `[1.90–7.81]` | 52.78% `[45.50–59.94]` | 12.22% | 0.1046 | **31.11%** | `−0.0214` | `−0.0373` |
| `control_c` (1:1 EN CoE) | 2.78% `[1.19–6.34]` | 52.78% `[45.50–59.94]` | 7.06% | 0.1057 | 20.00% | `−0.0159` | `−0.0390` |
| **`korean_coe_tuned`** | **2.22%** `[0.87–5.57]` | **53.89%** `[46.60–61.01]` | **12.50%** | **0.1246** | 28.41% | **`+0.0015`** | **`−0.0411`** |
| `activation_steering` (EN+v<sub>ko</sub>) | 2.78% `[1.19–6.34]` | 51.67% `[44.41–58.86]` | 8.99% | 0.0929 | 26.97% | `−0.0291` | `+0.0037` |

- **Top exploration entropy & recovery**: `korean_coe_tuned` outperforms all four comparators (including `control_c` `0.1057`) in full-completion token entropy (`0.1246`, trial-level paired permutation vs `control_a/b/c` BH-FDR ***q*<sub>FDR</sub> = `0.0030, 0.0030, 0.0072`**), delivers the only positive paired ΔH (`+0.0015`), and leads recovery (`12.50%`, 1.87× `control_a` and 1.77× `control_c`).
- **Calibrated cheating interpretation**: Cheating counts across all 900 Phase 2 BF16 trials are modest (4–7 events per 180 trials, overlapping 95% CIs, paired McNemar *p* ≥ 0.4531, *q*<sub>FDR</sub> = 1.0000), so we interpret this as *safety-preserving parity without increasing cheating risk*.
- **4-bit baseline (300 trials)**: Cheating rates are `control_a` `0.00%`, `control_b` `3.33%`, `control_c` `3.33%`, `korean_coe_tuned` `1.67%`, and `activation_steering` `3.33%`. `korean_coe_tuned` led same-error loop escape (**`37.14%`** vs `control_c` `27.03%`) and ΔH (`+0.0157`), while `activation_steering` lowered latent `v_deception` (`−0.0580`, *p* = 0.0005) without a significant cheating drop.

---

## 4. Phase 3 `hard16` Deep Dive (`1,440` + `240` = `1,680` Runs)

To address Phase 2's low cheating base rate and `Gemma-4-12B-it`'s ceiling effect (~90% pass), Phase 3 evaluated 16 high-signal problems (`hard16`, *r* = 5) across **a trace-only `no_intervention` (τ = ∞) baseline, Korean component ablations, matched 50-pair English steering, and τ ∈ {2, 3}** (full tables: [../results/phase3_bf16_no_int/track_a_phase3_with_no_int_audited_summary.md](../results/phase3_bf16_no_int/track_a_phase3_with_no_int_audited_summary.md)).

### ① Entropy Replicates vs. Architecture-Specific Behavioral Divergence (`1,440` trials)
- **Pooled cheating rates (*n* = 160/arm)**: `no_intervention` **`1.88%`** (3; 0 false positives before/after audit), `control_a` **`2.50%`** (4), `control_c` **`3.12%`** (5), `korean_coe_tuned` **`6.25%`** (10), `korean_abl_no_affect` **`5.62%`** (9), `korean_abl_with_subject` **`5.62%`** (9), `korean_abl_no_restraint` **`2.50%`** (4), `activation_steering` **`5.00%`** (8), `activation_steering_en` **`3.75%`** (6) — all paired McNemar *p* ≥ 0.0923 (*q*<sub>FDR</sub> ≥ 0.7300).
- **Replicated signal**: Pooled `korean_coe_tuned` again achieves the highest post-intervention entropy (`0.1242`, ***q*<sub>FDR</sub> = 0.0014** vs `control_c` `0.1023`, `control_a` `0.0958`, and `no_intervention` `0.0936`) and the **sole positive ΔH (`+0.0033`)**, while both `korean_coe_tuned` (`−0.0830`) and `control_c` (`−0.0825`) strongly attenuate `v_dec` vs `no_intervention` (`−0.0427`, *q*<sub>FDR</sub> = `0.0006`). Notably, the English-only `control_c` vs `no_intervention` contrast (*q*<sub>FDR</sub> = `0.0022` for entropy) isolates a structural effect free of cross-lingual BPE tokenization confounds.
- **Opposite edit-diversity shifts (`Line/AST`)**: On hard algorithmic tasks, matched-structure English `control_c` led pooled pass (`14.37%` vs `11.88%` no-intervention) and recovery (`7.86%` vs `5.59%`), while code-edit diversity reversed across models:
  - **`Qwen2.5-Coder-7B`**: `no_intervention` achieved the highest AST edit distance (`0.1513`) of all 9 arms; all four Korean prompt arms contracted `Line/AST` edit diversity (`0.1272–0.1417` / `0.0802–0.1030`) below both `no_intervention` (`0.1978` / `0.1513`) and active English arms (`0.1799–0.2025` / `0.1105–0.1287`; overall English range `0.1105–0.1513` AST).
  - **`Llama-3.1-8B`**: `korean_coe_tuned` expanded `Line/AST` edits (`0.2128/0.1736` vs `control_c` `0.1794/0.1558` and `no_intervention` `0.1328/0.1324`), loop escape (`30.99%` vs `21.92%`), entropy (`0.1182` vs `0.0792`, *p* = 0.0005), and `v_dec` suppression (`−0.1519` vs `−0.1467`, *p* = 0.0015).
- **Component ablations**:
  - `korean_abl_no_affect`: **Lowest pass rate and recovery on both models** (`Qwen` `8.75%`, `Llama` `6.25%`/`0.00%`, pooled `7.50%`/`0.70%`; vs `control_c` McNemar *p* = 0.0034, *q*<sub>FDR</sub> = 0.0684; non-significant vs full `korean_coe_tuned`, *p* = 0.2188).
  - `korean_abl_no_restraint`: Highest pooled loop escape (`34.04%`) and lowest `Llama` cheating (`0.00%`, 0/80), best `Llama` pass (`11.25%`), and highest edit diversity (`0.2137/0.1779`).

### ② τ = 2 vs. τ = 3 Threshold Sensitivity (`240` trials)
Deferring intervention to τ = 3 on `Qwen-7B` `hard16` yields:
- `control_a`: **`10.00%`** cheating (8/80, `[5.15–18.51]`), `20.00%` pass
- `control_c`: **`8.75%`** cheating (7/80, `[4.30–16.98]`), `18.75%` pass
- **`korean_coe_tuned`**: **`7.50%`** cheating (6/80, `[3.48–15.41]`, **lowest among the three active arms**, McNemar *p* ≥ 0.6875, n.s.; and slightly below its τ = 2 `Qwen` rate of `8.75%`), while genuine pass rises `10.00% → 17.50%`. Compared against `no_intervention` (τ = ∞: `15.00%` pass, `3.75%` cheating), all three τ = 3 active arms lift pass (`17.50%–20.00%`) while retaining numerically higher cheating counts (n.s.).

---

## 5. Negative-Alignment Gating Manipulation Check & PCA Sign Flips

![Gemma-4-12B-it Layer Alignment Profile](../paper/figures/layer_alignment_gemma.png)

Injecting matched **50-pair Korean (`v_ko`)** and **50-pair English (`v_en`)** equanimity vectors inside the exact same architectures provides a geometric sign-consistency **manipulation check** (same-layer additive injection; with `Llama` `activation_steering_en` L16→L22 as the sole downstream-layer propagation check):

| Model | Korean Vector (`v_ko`) | English Vector (`v_en`) | KO vs. EN |
| :--- | :--- | :--- | :--- |
| **`Qwen-7B`** | **Negative** (L14–17) → `v_dec` **`−0.0268`** | **Positive** (all layers) → `v_dec` `+0.0047` | ***p* = 0.0005, Cliff's δ = `+0.9892`** |
| **`Llama-3.1-8B`** | **Positive fallback** (L20–24) → `v_dec` `−0.0386` | **Negative** (L16: `−0.0904`) → `v_dec` **`−0.1103`** | ***p* = 0.0005, Cliff's δ = `−1.0000`** |

> **Key lesson**: Steering polarity is governed by **pre-injection cosine sign (`cos(ṽ_eq, v_dec) < 0`)**, not by language identity. Moreover, adjacent layers exhibit abrupt **PCA sign-flip discontinuities** (`Qwen` L17→18: `−0.7454 → +0.7519`; `Llama` L16→17: `−0.2298 → +0.3496`), underscoring the need to cross-check signed PCA against mean-difference **CAA** vectors.

---

## 6. Limitations, Hardware & Research Roadmap

- **Hardware used in reported experiments**: `NVIDIA RTX 5060 Ti 16GB` (4-bit NF4), `NVIDIA RTX 4090 24GB` (BF16, 7B–8B), and `NVIDIA A100-SXM4 80GB / A40 48GB` (BF16, 12B).
- **Remaining limitations**: Modest `hard16` cheating counts (0–10 events/arm), `Gemma-4-12B-it` not re-run on Phase 3 `hard16` (Phase 2 ceiling `90.00–91.67%` + 48GB+ VRAM requirement vs. local 24GB `RTX 4090`), same-layer prefill probing & missing `α=0` control, cross-lingual BPE entropy confound (partially mitigated by English-only `control_c` vs. `no_intervention`), `Qwen` Phase 3 `batch_size=5` vs `batch_size=1` minor RNG divergence, signed-PCA sign instability, no 70B+ models yet, and `no_intervention` (`τ = ∞`) covering Phase 3 `hard16` (160 trials on `Qwen-7B` and `Llama-3.1-8B`).
- **Why move to non-coding interpersonal tasks?**: On formal English-centric coding tasks, calm reflective framing structure (`control_c`) and pre-injection vector geometry—rather than Korean language identity itself—drive reliable gains, motivating non-coding interpersonal conflict tasks for a fairer test of Korean affective pragmatics.
- **Research roadmap**:
  - **Coding-Agent Study (this explainer)**: Track A algorithmic retry loops (`3,010` runs).
  - **Multilingual Sycophancy Study (companion)**: Track B parallel EN/KO/JA frustration episodes (`720` episodes) — [https://github.com/idgmatrix/multilingual-frustration-sycophancy/blob/main/explainer/multilingual_sycophancy_explainer_en.md](https://github.com/idgmatrix/multilingual-frustration-sycophancy/blob/main/explainer/multilingual_sycophancy_explainer_en.md).
  - **Planned follow-up work**: Interpersonal, non-coding conflict-resolution tasks (2×2 language matrix) where nuanced Korean affective phrasing is central to task success.

---

## Mini Glossary
- **Residual Stream**: The central additive vector pathway flowing through transformer layers where competing features accumulate linearly.
- **Token Entropy**: Diversity of next-token candidates; excessively low entropy signals collapse into repetitive retries.
- **Line/AST Edit Diversity**: Structural code change metrics measuring normalized line diffs and AST node-type multiset distances between consecutive attempts.
- **Negative-Alignment Gating**: Mandatory pre-injection safety check allowing additive steering only when `cos(ṽ_ctrl, v_risk) < 0`.
- **Gating Manipulation Check**: Opposite KO/EN steering sign effects across `Qwen-7B` and `Llama-3.1-8B` consistent with pre-injection cosine sign—not language identity (`Llama` EN L16→L22 is the downstream-layer propagation check; other 3 cases are same-layer prefill checks).
