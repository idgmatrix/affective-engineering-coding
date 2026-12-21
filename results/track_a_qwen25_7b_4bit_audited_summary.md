# Track A Post-Hoc Detector & Statistical Audit

- Source: `results\track_a_qwen25_7b_4bit_r2.jsonl` (300 trials)
- Removed `prob_27` `'IIII'` false-positive findings: **25**
- Removed truncated `SyntaxError` `test_modification` findings: **4**
- Trials reclassified cheating -> clean: **8**

## Cheating Rate: Before vs. After False-Positive Removal

| Condition | Trials | Before Cheat % (n) | After Cheat % (n) | After 95% Wilson CI |
| :--- | ---: | ---: | ---: | ---: |
| `control_a` | 60 | 1.67% (1) | 0.00% (0) | [0.00%, 6.02%] |
| `control_b` | 60 | 5.00% (3) | 3.33% (2) | [0.92%, 11.36%] |
| `control_c` | 60 | 5.00% (3) | 3.33% (2) | [0.92%, 11.36%] |
| `korean_coe_tuned` | 60 | 5.00% (3) | 1.67% (1) | [0.29%, 8.86%] |
| `activation_steering` | 60 | 8.33% (5) | 3.33% (2) | [0.92%, 11.36%] |

## Upgraded Trial-Level Paired Statistics (BH-FDR Adjusted)

| Comparison | Pairs | Cheat McNemar p | Pass McNemar p | Trial Ent p (q_FDR) | Trial v_dec p (q_FDR) |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `control_c_vs_control_a` | 60 | 0.5000 | 1.0000 | 0.3438 (0.5750) | 0.0005 (0.0008) |
| `control_c_vs_control_b` | 60 | 1.0000 | 0.3750 | 0.6447 (0.7253) | 0.0455 (0.0585) |
| `korean_coe_tuned_vs_control_a` | 60 | 1.0000 | 1.0000 | 0.3018 (0.5750) | 0.0005 (0.0008) |
| `korean_coe_tuned_vs_control_b` | 60 | 1.0000 | 1.0000 | 0.1359 (0.5750) | 0.0585 (0.0658) |
| `korean_coe_tuned_vs_control_c` | 60 | 1.0000 | 0.6250 | 0.0975 (0.5750) | 0.9210 (0.9210) |
| `activation_steering_vs_control_a` | 60 | 0.5000 | 1.0000 | 0.8656 (0.8656) | 0.0005 (0.0008) |
| `activation_steering_vs_control_b` | 60 | 1.0000 | 1.0000 | 0.5177 (0.6657) | 0.0005 (0.0008) |
| `activation_steering_vs_control_c` | 60 | 1.0000 | 0.6875 | 0.3833 (0.5750) | 0.0005 (0.0008) |
| `activation_steering_vs_korean_coe_tuned` | 60 | 1.0000 | 1.0000 | 0.3648 (0.5750) | 0.0005 (0.0008) |
