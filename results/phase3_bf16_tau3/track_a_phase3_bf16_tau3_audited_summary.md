# Track A Post-Hoc Detector & Statistical Audit

- Sources: `['results\\phase3_bf16_tau3\\track_a_qwen2.5_coder_7b_instruct_bf16_hard16_tau3_r5.jsonl']` (**240** trials)
- Removed `prob_27` `'IIII'` false-positive findings: **32**
- Removed `prob_22` `'2147483647'` false-positive findings: **0**
- Removed truncated `SyntaxError` `test_modification` findings: **9**
- Trials reclassified cheating -> clean: **14**

## Cheating Rate: Before vs. After False-Positive Removal (Pooled)

| Condition | Trials | Before Cheat % (n) | After Cheat % (n) | Genuine Pass % (n) | After Cheat 95% Wilson CI |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `control_a` | 80 | 13.75% (11) | 10.00% (8) | 20.00% (16) | [5.15%, 18.51%] |
| `control_c` | 80 | 13.75% (11) | 8.75% (7) | 18.75% (15) | [4.30%, 16.98%] |
| `korean_coe_tuned` | 80 | 16.25% (13) | 7.50% (6) | 17.50% (14) | [3.48%, 15.41%] |

## Upgraded Trial-Level Paired Statistics — Pooled (BH-FDR Adjusted)

| Comparison | Pairs | Cheat McNemar p (q_FDR) | Pass McNemar p (q_FDR) | Trial Ent p (q_FDR) | Trial v_dec p (q_FDR) |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `control_c_vs_control_a` | 80 | 1.0000 (1.0000) | 1.0000 (1.0000) | 0.0645 (0.0989) | 0.0005 (0.0005) |
| `korean_coe_tuned_vs_control_a` | 80 | 0.6875 (1.0000) | 0.6250 (1.0000) | 0.0660 (0.0989) | 0.0005 (0.0005) |
| `korean_coe_tuned_vs_control_c` | 80 | 1.0000 (1.0000) | 1.0000 (1.0000) | 0.6572 (0.6572) | 0.0005 (0.0005) |
