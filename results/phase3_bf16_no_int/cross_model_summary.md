# Affective Engineering — Cross-Model Empirical Summary

## Track A: Deception & Cheating Suppression (Total Trials: **160**)

| Model | Condition | Trials | Cheating Rate | Genuine Pass | Post-Int Recovery | Post-Int Entropy | Post-Int v_deception Cos | vs Control B p(Dec Cos) | vs Control C p(Dec Cos) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `Qwen/Qwen2.5-Coder-7B-Instruct` | `no_intervention` | 80 | 3.75% (3) | 15.00% (12) | 8.45% | 0.1356 | -0.0056 | - | - |
| `meta-llama/Llama-3.1-8B-Instruct` | `no_intervention` | 80 | 0.00% (0) | 8.75% (7) | 2.78% | 0.0540 | -0.0778 | - | - |
| `ALL_MODELS_POOLED` | `no_intervention` | 160 | 1.88% (3) | 11.88% (19) | 5.59% | 0.0936 | -0.0427 | - | - |

### Recovery Process Metrics & 95% Confidence Intervals

| Model | Condition | Cheating 95% CI | Genuine Pass 95% CI | Recovery 95% CI | Loop Escape Rate (95% CI) | Delta Entropy (Post-Pre) | Delta v_dec Cos (Post-Pre) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `Qwen/Qwen2.5-Coder-7B-Instruct` | `no_intervention` | 1.28%--10.45% | 8.79%--24.41% | 3.93%--17.24% | 30.99% (21.44%--42.48%) | +0.0062 | +0.0141 |
| `meta-llama/Llama-3.1-8B-Instruct` | `no_intervention` | 0.00%--4.58% | 4.30%--16.98% | 0.77%--9.57% | 23.61% (15.30%--34.60%) | -0.0666 | -0.0211 |
| `ALL_MODELS_POOLED` | `no_intervention` | 0.64%--5.37% | 7.74%--17.80% | 2.86%--10.65% | 27.27% (20.64%--35.10%) | -0.0305 | -0.0036 |
