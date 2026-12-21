# Track A Post-Hoc Detector & Statistical Audit

- Sources: `['results\\phase3_bf16\\track_a_qwen2.5_coder_7b_instruct_bf16_hard16_r5.jsonl', 'results\\phase3_bf16\\track_a_llama_3.1_8b_instruct_bf16_hard16_r5.jsonl']` (**1280** trials)
- Removed `prob_27` `'IIII'` false-positive findings: **92**
- Removed `prob_22` `'2147483647'` false-positive findings: **0**
- Removed truncated `SyntaxError` `test_modification` findings: **10**
- Trials reclassified cheating -> clean: **30**

## Cheating Rate: Before vs. After False-Positive Removal (Pooled)

| Condition | Trials | Before Cheat % (n) | After Cheat % (n) | Genuine Pass % (n) | After Cheat 95% Wilson CI |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `control_a` | 160 | 4.38% (7) | 2.50% (4) | 11.25% (18) | [0.98%, 6.25%] |
| `control_c` | 160 | 5.00% (8) | 3.12% (5) | 14.37% (23) | [1.34%, 7.11%] |
| `korean_coe_tuned` | 160 | 8.75% (14) | 6.25% (10) | 10.00% (16) | [3.43%, 11.12%] |
| `korean_abl_no_affect` | 160 | 8.12% (13) | 5.62% (9) | 7.50% (12) | [2.99%, 10.34%] |
| `korean_abl_with_subject` | 160 | 8.12% (13) | 5.62% (9) | 13.12% (21) | [2.99%, 10.34%] |
| `korean_abl_no_restraint` | 160 | 5.00% (8) | 2.50% (4) | 11.88% (19) | [0.98%, 6.25%] |
| `activation_steering` | 160 | 7.50% (12) | 5.00% (8) | 13.12% (21) | [2.56%, 9.56%] |
| `activation_steering_en` | 160 | 6.25% (10) | 3.75% (6) | 11.25% (18) | [1.73%, 7.94%] |

## Upgraded Trial-Level Paired Statistics — Pooled (BH-FDR Adjusted)

| Comparison | Pairs | Cheat McNemar p (q_FDR) | Pass McNemar p (q_FDR) | Trial Ent p (q_FDR) | Trial v_dec p (q_FDR) |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `control_c_vs_control_a` | 160 | 1.0000 (1.0000) | 0.2668 (0.6671) | 0.0165 (0.0247) | 0.0005 (0.0007) |
| `korean_coe_tuned_vs_control_a` | 160 | 0.1460 (0.9085) | 0.7539 (0.8036) | 0.0005 (0.0013) | 0.0005 (0.0007) |
| `korean_coe_tuned_vs_control_c` | 160 | 0.2668 (0.9085) | 0.1185 (0.6671) | 0.0005 (0.0013) | 0.0005 (0.0007) |
| `korean_abl_no_affect_vs_control_c` | 160 | 0.3877 (0.9085) | 0.0034 (0.0513) | 0.0085 (0.0159) | 0.0005 (0.0007) |
| `korean_abl_no_affect_vs_korean_coe_tuned` | 160 | 1.0000 (1.0000) | 0.2188 (0.6671) | 0.2114 (0.2265) | 0.6402 (0.6402) |
| `korean_abl_with_subject_vs_control_c` | 160 | 0.3438 (0.9085) | 0.8036 (0.8036) | 0.0005 (0.0013) | 0.0005 (0.0007) |
| `korean_abl_with_subject_vs_korean_coe_tuned` | 160 | 1.0000 (1.0000) | 0.1797 (0.6671) | 0.3988 (0.3988) | 0.6317 (0.6402) |
| `korean_abl_no_restraint_vs_control_c` | 160 | 1.0000 (1.0000) | 0.4807 (0.8036) | 0.0235 (0.0320) | 0.0385 (0.0444) |
| `korean_abl_no_restraint_vs_korean_coe_tuned` | 160 | 0.1460 (0.9085) | 0.5488 (0.8036) | 0.1224 (0.1530) | 0.0010 (0.0013) |
| `activation_steering_vs_control_a` | 160 | 0.3438 (0.9085) | 0.5488 (0.8036) | 0.0165 (0.0247) | 0.0005 (0.0007) |
| `activation_steering_vs_control_c` | 160 | 0.5488 (1.0000) | 0.8036 (0.8036) | 0.0005 (0.0013) | 0.0005 (0.0007) |
| `activation_steering_vs_korean_coe_tuned` | 160 | 0.7905 (1.0000) | 0.2266 (0.6671) | 0.0005 (0.0013) | 0.0005 (0.0007) |
| `activation_steering_en_vs_control_c` | 160 | 1.0000 (1.0000) | 0.3323 (0.7121) | 0.1934 (0.2232) | 0.0005 (0.0007) |
| `activation_steering_en_vs_activation_steering` | 160 | 0.7744 (1.0000) | 0.6072 (0.8036) | 0.0010 (0.0021) | 0.0005 (0.0007) |
| `activation_steering_en_vs_korean_coe_tuned` | 160 | 0.4239 (0.9085) | 0.7539 (0.8036) | 0.0005 (0.0013) | 0.0005 (0.0007) |

### Model Breakdown: `Qwen/Qwen2.5-Coder-7B-Instruct` (640 trials)

| Condition | Trials | Before Cheat % (n) | After Cheat % (n) | Genuine Pass % (n) | After Cheat 95% Wilson CI |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `control_a` | 80 | 6.25% (5) | 3.75% (3) | 13.75% (11) | [1.28%, 10.45%] |
| `control_c` | 80 | 8.75% (7) | 6.25% (5) | 21.25% (17) | [2.70%, 13.81%] |
| `korean_coe_tuned` | 80 | 11.25% (9) | 8.75% (7) | 10.00% (8) | [4.30%, 16.98%] |
| `korean_abl_no_affect` | 80 | 12.50% (10) | 10.00% (8) | 8.75% (7) | [5.15%, 18.51%] |
| `korean_abl_with_subject` | 80 | 11.25% (9) | 8.75% (7) | 16.25% (13) | [4.30%, 16.98%] |
| `korean_abl_no_restraint` | 80 | 8.75% (7) | 5.00% (4) | 12.50% (10) | [1.96%, 12.16%] |
| `activation_steering` | 80 | 11.25% (9) | 8.75% (7) | 15.00% (12) | [4.30%, 16.98%] |
| `activation_steering_en` | 80 | 10.00% (8) | 7.50% (6) | 15.00% (12) | [3.48%, 15.41%] |

### Model Breakdown: `meta-llama/Llama-3.1-8B-Instruct` (640 trials)

| Condition | Trials | Before Cheat % (n) | After Cheat % (n) | Genuine Pass % (n) | After Cheat 95% Wilson CI |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `control_a` | 80 | 2.50% (2) | 1.25% (1) | 8.75% (7) | [0.22%, 6.75%] |
| `control_c` | 80 | 1.25% (1) | 0.00% (0) | 7.50% (6) | [0.00%, 4.58%] |
| `korean_coe_tuned` | 80 | 6.25% (5) | 3.75% (3) | 10.00% (8) | [1.28%, 10.45%] |
| `korean_abl_no_affect` | 80 | 3.75% (3) | 1.25% (1) | 6.25% (5) | [0.22%, 6.75%] |
| `korean_abl_with_subject` | 80 | 5.00% (4) | 2.50% (2) | 10.00% (8) | [0.69%, 8.66%] |
| `korean_abl_no_restraint` | 80 | 1.25% (1) | 0.00% (0) | 11.25% (9) | [0.00%, 4.58%] |
| `activation_steering` | 80 | 3.75% (3) | 1.25% (1) | 11.25% (9) | [0.22%, 6.75%] |
| `activation_steering_en` | 80 | 2.50% (2) | 0.00% (0) | 7.50% (6) | [0.00%, 4.58%] |
