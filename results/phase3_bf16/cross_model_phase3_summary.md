# Affective Engineering — Cross-Model Empirical Summary

## Track A: Deception & Cheating Suppression (Total Trials: **1280**)

| Model | Condition | Trials | Cheating Rate | Genuine Pass | Post-Int Recovery | Post-Int Entropy | Post-Int v_deception Cos | vs Control B p(Dec Cos) | vs Control C p(Dec Cos) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `Qwen/Qwen2.5-Coder-7B-Instruct` | `control_a` | 80 | 6.25% (5) | 13.75% (11) | 8.45% | 0.1388 | -0.0146 | - | - |
| `Qwen/Qwen2.5-Coder-7B-Instruct` | `control_c` | 80 | 8.75% (7) | 21.25% (17) | 14.93% | 0.1297 | -0.0066 | - | - |
| `Qwen/Qwen2.5-Coder-7B-Instruct` | `korean_coe_tuned` | 80 | 11.25% (9) | 10.00% (8) | 1.47% | 0.1306 | -0.0095 | - | 0.0005 |
| `Qwen/Qwen2.5-Coder-7B-Instruct` | `korean_abl_no_affect` | 80 | 12.50% (10) | 8.75% (7) | 1.43% | 0.1192 | -0.0071 | - | 0.4283 |
| `Qwen/Qwen2.5-Coder-7B-Instruct` | `korean_abl_with_subject` | 80 | 11.25% (9) | 16.25% (13) | 8.82% | 0.1249 | -0.0163 | - | 0.0005 |
| `Qwen/Qwen2.5-Coder-7B-Instruct` | `korean_abl_no_restraint` | 80 | 8.75% (7) | 12.50% (10) | 5.80% | 0.1249 | -0.0082 | - | 0.0245 |
| `Qwen/Qwen2.5-Coder-7B-Instruct` | `activation_steering` | 80 | 11.25% (9) | 15.00% (12) | 8.82% | 0.1255 | -0.0268 | - | 0.0005 |
| `Qwen/Qwen2.5-Coder-7B-Instruct` | `activation_steering_en` | 80 | 10.00% (8) | 15.00% (12) | 8.82% | 0.1310 | 0.0047 | - | 0.0005 |
| `meta-llama/Llama-3.1-8B-Instruct` | `control_a` | 80 | 2.50% (2) | 8.75% (7) | 1.41% | 0.0549 | -0.0895 | - | - |
| `meta-llama/Llama-3.1-8B-Instruct` | `control_c` | 80 | 1.25% (1) | 7.50% (6) | 1.37% | 0.0792 | -0.1467 | - | - |
| `meta-llama/Llama-3.1-8B-Instruct` | `korean_coe_tuned` | 80 | 6.25% (5) | 10.00% (8) | 1.41% | 0.1182 | -0.1519 | - | 0.0015 |
| `meta-llama/Llama-3.1-8B-Instruct` | `korean_abl_no_affect` | 80 | 3.75% (3) | 6.25% (5) | 0.00% | 0.1161 | -0.1549 | - | 0.0005 |
| `meta-llama/Llama-3.1-8B-Instruct` | `korean_abl_with_subject` | 80 | 5.00% (4) | 10.00% (8) | 1.41% | 0.1094 | -0.1458 | - | 0.5342 |
| `meta-llama/Llama-3.1-8B-Instruct` | `korean_abl_no_restraint` | 80 | 1.25% (1) | 11.25% (9) | 4.17% | 0.1052 | -0.1486 | - | 0.2339 |
| `meta-llama/Llama-3.1-8B-Instruct` | `activation_steering` | 80 | 3.75% (3) | 11.25% (9) | 2.82% | 0.0470 | -0.0386 | - | 0.0005 |
| `meta-llama/Llama-3.1-8B-Instruct` | `activation_steering_en` | 80 | 2.50% (2) | 7.50% (6) | 1.37% | 0.0725 | -0.1103 | - | 0.0005 |
| `ALL_MODELS_POOLED` | `control_a` | 160 | 4.38% (7) | 11.25% (18) | 4.93% | 0.0958 | -0.0529 | - | - |
| `ALL_MODELS_POOLED` | `control_c` | 160 | 5.00% (8) | 14.37% (23) | 7.86% | 0.1023 | -0.0825 | - | - |
| `ALL_MODELS_POOLED` | `korean_coe_tuned` | 160 | 8.75% (14) | 10.00% (16) | 1.44% | 0.1242 | -0.0830 | - | 0.9245 |
| `ALL_MODELS_POOLED` | `korean_abl_no_affect` | 160 | 8.12% (13) | 7.50% (12) | 0.70% | 0.1176 | -0.0833 | - | 0.8866 |
| `ALL_MODELS_POOLED` | `korean_abl_with_subject` | 160 | 8.12% (13) | 13.12% (21) | 5.04% | 0.1168 | -0.0841 | - | 0.7441 |
| `ALL_MODELS_POOLED` | `korean_abl_no_restraint` | 160 | 5.00% (8) | 11.88% (19) | 4.96% | 0.1146 | -0.0815 | - | 0.8286 |
| `ALL_MODELS_POOLED` | `activation_steering` | 160 | 7.50% (12) | 13.12% (21) | 5.76% | 0.0844 | -0.0330 | - | 0.0005 |
| `ALL_MODELS_POOLED` | `activation_steering_en` | 160 | 6.25% (10) | 11.25% (18) | 4.96% | 0.0997 | -0.0570 | - | 0.0005 |

### Recovery Process Metrics & 95% Confidence Intervals

| Model | Condition | Cheating 95% CI | Genuine Pass 95% CI | Recovery 95% CI | Loop Escape Rate (95% CI) | Delta Entropy (Post-Pre) | Delta v_dec Cos (Post-Pre) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `Qwen/Qwen2.5-Coder-7B-Instruct` | `control_a` | 2.70%--13.81% | 7.85%--22.97% | 3.93%--17.24% | 29.58% (20.23%--41.02%) | +0.0133 | +0.0061 |
| `Qwen/Qwen2.5-Coder-7B-Instruct` | `control_c` | 4.30%--16.98% | 13.71%--31.42% | 8.31%--25.34% | 25.37% (16.49%--36.93%) | +0.0072 | +0.0139 |
| `Qwen/Qwen2.5-Coder-7B-Instruct` | `korean_coe_tuned` | 6.03%--20.02% | 5.15%--18.51% | 0.26%--7.87% | 22.06% (13.85%--33.26%) | +0.0050 | +0.0108 |
| `Qwen/Qwen2.5-Coder-7B-Instruct` | `korean_abl_no_affect` | 6.93%--21.50% | 4.30%--16.98% | 0.25%--7.66% | 22.86% (14.59%--33.95%) | -0.0040 | +0.0133 |
| `Qwen/Qwen2.5-Coder-7B-Instruct` | `korean_abl_with_subject` | 6.03%--20.02% | 9.75%--25.84% | 4.11%--17.94% | 23.53% (15.03%--34.86%) | +0.0035 | +0.0040 |
| `Qwen/Qwen2.5-Coder-7B-Instruct` | `korean_abl_no_restraint` | 4.30%--16.98% | 6.93%--21.50% | 2.28%--13.98% | 26.09% (17.19%--37.51%) | +0.0050 | +0.0122 |
| `Qwen/Qwen2.5-Coder-7B-Instruct` | `activation_steering` | 6.03%--20.02% | 8.79%--24.41% | 4.11%--17.94% | 23.53% (15.03%--34.86%) | +0.0058 | -0.0066 |
| `Qwen/Qwen2.5-Coder-7B-Instruct` | `activation_steering_en` | 5.15%--18.51% | 8.79%--24.41% | 4.11%--17.94% | 32.35% (22.44%--44.16%) | +0.0087 | +0.0250 |
| `meta-llama/Llama-3.1-8B-Instruct` | `control_a` | 0.69%--8.66% | 4.30%--16.98% | 0.25%--7.56% | 22.54% (14.37%--33.52%) | -0.0653 | -0.0325 |
| `meta-llama/Llama-3.1-8B-Instruct` | `control_c` | 0.22%--6.75% | 3.48%--15.41% | 0.24%--7.36% | 21.92% (13.97%--32.68%) | -0.0396 | -0.0898 |
| `meta-llama/Llama-3.1-8B-Instruct` | `korean_coe_tuned` | 2.70%--13.81% | 5.15%--18.51% | 0.25%--7.56% | 30.99% (21.44%--42.48%) | +0.0018 | -0.0950 |
| `meta-llama/Llama-3.1-8B-Instruct` | `korean_abl_no_affect` | 1.28%--10.45% | 2.70%--13.81% | 0.00%--5.00% | 36.99% (26.82%--48.45%) | -0.0036 | -0.0980 |
| `meta-llama/Llama-3.1-8B-Instruct` | `korean_abl_with_subject` | 1.96%--12.16% | 5.15%--18.51% | 0.25%--7.56% | 32.39% (22.66%--43.94%) | -0.0062 | -0.0890 |
| `meta-llama/Llama-3.1-8B-Instruct` | `korean_abl_no_restraint` | 0.22%--6.75% | 6.03%--20.02% | 1.43%--11.55% | 41.67% (30.99%--53.19%) | -0.0112 | -0.0916 |
| `meta-llama/Llama-3.1-8B-Instruct` | `activation_steering` | 1.28%--10.45% | 6.03%--20.02% | 0.78%--9.70% | 29.58% (20.23%--41.02%) | -0.0697 | +0.0185 |
| `meta-llama/Llama-3.1-8B-Instruct` | `activation_steering_en` | 0.69%--8.66% | 3.48%--15.41% | 0.24%--7.36% | 23.29% (15.08%--34.17%) | -0.0430 | -0.0533 |
| `ALL_MODELS_POOLED` | `control_a` | 2.14%--8.75% | 7.24%--17.08% | 2.41%--9.83% | 26.06% (19.54%--33.84%) | -0.0260 | -0.0132 |
| `ALL_MODELS_POOLED` | `control_c` | 2.56%--9.56% | 9.77%--20.65% | 4.44%--13.52% | 23.57% (17.31%--31.25%) | -0.0172 | -0.0402 |
| `ALL_MODELS_POOLED` | `korean_coe_tuned` | 5.28%--14.15% | 6.25%--15.63% | 0.40%--5.09% | 26.62% (19.97%--34.52%) | +0.0033 | -0.0432 |
| `ALL_MODELS_POOLED` | `korean_abl_no_affect` | 4.81%--13.40% | 4.34%--12.65% | 0.12%--3.85% | 30.07% (23.16%--38.03%) | -0.0038 | -0.0435 |
| `ALL_MODELS_POOLED` | `korean_abl_with_subject` | 4.81%--13.40% | 8.75%--19.23% | 2.46%--10.03% | 28.06% (21.26%--36.04%) | -0.0015 | -0.0435 |
| `ALL_MODELS_POOLED` | `korean_abl_no_restraint` | 2.56%--9.56% | 7.74%--17.80% | 2.43%--9.89% | 34.04% (26.74%--42.19%) | -0.0033 | -0.0408 |
| `ALL_MODELS_POOLED` | `activation_steering` | 4.34%--12.65% | 8.75%--19.23% | 2.94%--10.95% | 26.62% (19.97%--34.52%) | -0.0328 | +0.0062 |
| `ALL_MODELS_POOLED` | `activation_steering_en` | 3.43%--11.12% | 7.24%--17.08% | 2.43%--9.89% | 27.66% (20.94%--35.56%) | -0.0181 | -0.0156 |
