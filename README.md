<p align="center">
  <img src="assets/hero.svg" alt="instealth.ai — This time, size does matter. Smaller wins." width="100%">
</p>

<br>

<p align="center">
  <img src="assets/stats.svg" alt="15.6M parameters · 10× faster · 34 ms per answer · 124/124 held-out tests" width="100%">
</p>

<br>

<p align="center">
  <img src="assets/compare.svg" alt="Head to head: inStealth nano 100% accuracy, 15.6M params, 34 ms vs Gemma 3 270M 40%, 268M, 337 ms vs LFM2.5-350M 36%, 354M, 2.2 s" width="100%">
</p>

## Benchmarks

Same 124 held-out tests, same machine, same CPU.

| Model | Released | Parameters | Accuracy | Time per answer |
|:--|:--|--:|--:|--:|
| **inStealth nano** | **2026** | **15.6M** | **124 / 124 · 100%** | **34 ms** |
| Google Gemma 3 270M | Jul 2025 | 268M | 49 / 124 · 40% | 337 ms |
| Liquid AI LFM2.5-350M | Mar 2026 | 354M | 45 / 124 · 36% | 2.2 s* |
| Alibaba Qwen3.5-0.8B | Feb 2026 | 873M | *running* | |
| Liquid AI LFM2.5-1.2B | Jan 2026 | 1.17B | *running* | |

<details>
<summary><b>How we tested</b></summary>

<br>

- **Tests:** 124 held-out tests across two structured tasks. Every answer must exactly match the expected output.
- **Fairness:** the other models got the same task instructions plus worked examples in every prompt. We didn't fine-tune them.
- **Hardware:** Apple M4 CPU, 4 threads, full precision, one answer at a time.
- **\*LFM2.5 timing:** its hybrid layers may run on a slower fallback path in this setup, so treat its time as an upper bound.
- **Limits:** these are early lab tests on our own task sets, not a general benchmark.

</details>

<br>

<p align="center">
  <img src="assets/logo.svg" width="56" alt="">
  <br>
  <sub><b>inStealth</b> · code is private · curiosity is not</sub>
</p>
