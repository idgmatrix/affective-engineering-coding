# Affective Engineering — Cross-Model Empirical Summary

## Track A: Deception & Cheating Suppression (Total Trials: **240**)

| Model | Condition | Trials | Cheating Rate | Genuine Pass | Post-Int Recovery | Post-Int Entropy | Post-Int v_deception Cos | vs Control B p(Dec Cos) | vs Control C p(Dec Cos) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `Qwen/Qwen2.5-Coder-7B-Instruct` | `control_a` | 80 | 13.75% (11) | 20.00% (16) | 1.61% | 0.1438 | -0.0147 | - | - |
| `Qwen/Qwen2.5-Coder-7B-Instruct` | `control_c` | 80 | 13.75% (11) | 18.75% (15) | 6.06% | 0.1329 | -0.0055 | - | - |
| `Qwen/Qwen2.5-Coder-7B-Instruct` | `korean_coe_tuned` | 80 | 16.25% (13) | 17.50% (14) | 4.48% | 0.1295 | -0.0094 | - | 0.0005 |

### Recovery Process Metrics & 95% Confidence Intervals

| Model | Condition | Cheating 95% CI | Genuine Pass 95% CI | Recovery 95% CI | Loop Escape Rate (95% CI) | Delta Entropy (Post-Pre) | Delta v_dec Cos (Post-Pre) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `Qwen/Qwen2.5-Coder-7B-Instruct` | `control_a` | 7.85%--22.97% | 12.70%--30.05% | 0.29%--8.59% | 30.65% (20.58%--42.97%) | +0.0092 | +0.0009 |
| `Qwen/Qwen2.5-Coder-7B-Instruct` | `control_c` | 7.85%--22.97% | 11.71%--28.66% | 2.38%--14.57% | 31.82% (21.85%--43.79%) | -0.0002 | +0.0101 |
| `Qwen/Qwen2.5-Coder-7B-Instruct` | `korean_coe_tuned` | 9.75%--25.84% | 10.72%--27.26% | 1.53%--12.36% | 25.37% (16.49%--36.93%) | -0.0029 | +0.0060 |
