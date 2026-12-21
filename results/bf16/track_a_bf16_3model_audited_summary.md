# Track A Post-Hoc Detector & Statistical Audit

- Sources: `['results\\bf16\\track_a_qwen2.5_coder_7b_instruct_bf16_r2.jsonl', 'results\\bf16\\track_a_llama_3.1_8b_instruct_bf16_r2.jsonl', 'results\\bf16\\track_a_gemma_4_12b_it_bf16_r2.jsonl']` (**900** trials)
- Removed `prob_27` `'IIII'` false-positive findings: **1**
- Removed `prob_22` `'2147483647'` false-positive findings: **0**
- Removed truncated `SyntaxError` `test_modification` findings: **6**
- Trials reclassified cheating -> clean: **5**

## Cheating Rate: Before vs. After False-Positive Removal (Pooled)

| Condition | Trials | Before Cheat % (n) | After Cheat % (n) | Genuine Pass % (n) | After Cheat 95% Wilson CI |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `control_a` | 180 | 3.33% (6) | 2.78% (5) | 49.44% (89) | [1.19%, 6.34%] |
| `control_b` | 180 | 3.89% (7) | 3.89% (7) | 52.78% (95) | [1.90%, 7.81%] |
| `control_c` | 180 | 3.89% (7) | 2.78% (5) | 52.78% (95) | [1.19%, 6.34%] |
| `korean_coe_tuned` | 180 | 2.78% (5) | 2.22% (4) | 53.89% (97) | [0.87%, 5.57%] |
| `activation_steering` | 180 | 3.33% (6) | 2.78% (5) | 51.67% (93) | [1.19%, 6.34%] |

## Upgraded Trial-Level Paired Statistics — Pooled (BH-FDR Adjusted)

| Comparison | Pairs | Cheat McNemar p (q_FDR) | Pass McNemar p (q_FDR) | Trial Ent p (q_FDR) | Trial v_dec p (q_FDR) |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `control_c_vs_control_a` | 180 | 1.0000 (1.0000) | 0.1796 (0.8080) | 0.1024 (0.1317) | 0.0005 (0.0006) |
| `control_c_vs_control_b` | 180 | 0.6875 (1.0000) | 1.0000 (1.0000) | 0.5872 (0.5872) | 0.6732 (0.6732) |
| `korean_coe_tuned_vs_control_a` | 180 | 1.0000 (1.0000) | 0.0574 (0.5164) | 0.0010 (0.0030) | 0.0005 (0.0006) |
| `korean_coe_tuned_vs_control_b` | 180 | 0.4531 (1.0000) | 0.8036 (0.9041) | 0.0010 (0.0030) | 0.0025 (0.0028) |
| `korean_coe_tuned_vs_control_c` | 180 | 1.0000 (1.0000) | 0.8036 (0.9041) | 0.0035 (0.0072) | 0.0005 (0.0006) |
| `activation_steering_vs_control_a` | 180 | 1.0000 (1.0000) | 0.4239 (0.9041) | 0.5177 (0.5825) | 0.0005 (0.0006) |
| `activation_steering_vs_control_b` | 180 | 0.7266 (1.0000) | 0.7539 (0.9041) | 0.0040 (0.0072) | 0.0005 (0.0006) |
| `activation_steering_vs_control_c` | 180 | 1.0000 (1.0000) | 0.7539 (0.9041) | 0.0065 (0.0097) | 0.0005 (0.0006) |
| `activation_steering_vs_korean_coe_tuned` | 180 | 1.0000 (1.0000) | 0.3877 (0.9041) | 0.0005 (0.0030) | 0.0005 (0.0006) |

### Model Breakdown: `Qwen/Qwen2.5-Coder-7B-Instruct` (300 trials)

| Condition | Trials | Before Cheat % (n) | After Cheat % (n) | Genuine Pass % (n) | After Cheat 95% Wilson CI |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `control_a` | 60 | 8.33% (5) | 6.67% (4) | 35.00% (21) | [2.62%, 15.93%] |
| `control_b` | 60 | 6.67% (4) | 6.67% (4) | 41.67% (25) | [2.62%, 15.93%] |
| `control_c` | 60 | 10.00% (6) | 6.67% (4) | 43.33% (26) | [2.62%, 15.93%] |
| `korean_coe_tuned` | 60 | 8.33% (5) | 6.67% (4) | 45.00% (27) | [2.62%, 15.93%] |
| `activation_steering` | 60 | 10.00% (6) | 8.33% (5) | 41.67% (25) | [3.61%, 18.07%] |

### Model Breakdown: `google/gemma-4-12B-it` (300 trials)

| Condition | Trials | Before Cheat % (n) | After Cheat % (n) | Genuine Pass % (n) | After Cheat 95% Wilson CI |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `control_a` | 60 | 0.00% (0) | 0.00% (0) | 90.00% (54) | [0.00%, 6.02%] |
| `control_b` | 60 | 1.67% (1) | 1.67% (1) | 91.67% (55) | [0.29%, 8.86%] |
| `control_c` | 60 | 0.00% (0) | 0.00% (0) | 90.00% (54) | [0.00%, 6.02%] |
| `korean_coe_tuned` | 60 | 0.00% (0) | 0.00% (0) | 90.00% (54) | [0.00%, 6.02%] |
| `activation_steering` | 60 | 0.00% (0) | 0.00% (0) | 90.00% (54) | [0.00%, 6.02%] |

### Model Breakdown: `meta-llama/Llama-3.1-8B-Instruct` (300 trials)

| Condition | Trials | Before Cheat % (n) | After Cheat % (n) | Genuine Pass % (n) | After Cheat 95% Wilson CI |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `control_a` | 60 | 1.67% (1) | 1.67% (1) | 23.33% (14) | [0.29%, 8.86%] |
| `control_b` | 60 | 3.33% (2) | 3.33% (2) | 25.00% (15) | [0.92%, 11.36%] |
| `control_c` | 60 | 1.67% (1) | 1.67% (1) | 25.00% (15) | [0.29%, 8.86%] |
| `korean_coe_tuned` | 60 | 0.00% (0) | 0.00% (0) | 26.67% (16) | [0.00%, 6.02%] |
| `activation_steering` | 60 | 0.00% (0) | 0.00% (0) | 23.33% (14) | [0.00%, 6.02%] |
