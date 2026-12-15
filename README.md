<p align="center">
  <img src="assets/hero.svg" alt="instealth.ai — This time, size does matter. Smaller wins." width="100%">
</p>

<br>

<p align="center">
  <img src="assets/stats.svg" alt="15.6M parameters · 10× faster · 34 ms per answer · 124/124 held-out tests" width="100%">
</p>

<br>

<p align="center">
  <img src="assets/compare.svg" alt="Head to head: inStealth nano 100% at 15.6M params vs Qwen3.5-0.8B 81%, LFM2.5-1.2B 67%, Gemma 3 270M 40%, LFM2.5-350M 36%" width="100%">
</p>

## Benchmarks

Same 124 held-out tests, same machine.

| Model | Released | Parameters | Accuracy | Time per answer |
|:--|:--|--:|--:|--:|
| **inStealth nano** | **2026** | **15.6M** | **124 / 124 · 100%** | **34 ms** |
| Alibaba Qwen3.5-0.8B | Feb 2026 | 752M | 100 / 124 · 81% | †  |
| Liquid AI LFM2.5-1.2B | Jan 2026 | 1.17B | 83 / 124 · 67% | † |
| Google Gemma 3 270M | Jul 2025 | 268M | 49 / 124 · 40% | 337 ms |
| Liquid AI LFM2.5-350M | Mar 2026 | 354M | 45 / 124 · 36% | 2.2 s* |

## The fair fight

Fair point: the models above weren't trained on our tasks. So we trained Google's Gemma 3 270M on our exact training data and ran both again, this time adding 499 messy, real-world-style inputs.

| | Parameters | Clean tests | Messy inputs | Time per answer |
|:--|--:|--:|--:|--:|
| **inStealth nano** | **15.6M** | **124 / 124 · 100%** | **426 / 499 · 85%** | **58 ms** |
| Gemma 3 270M, trained on our data | 268M | 124 / 124 · 100% | 365 / 499 · 73% | 471 ms |

On clean input they tie. On messy input we win by 12 points, at 17× smaller and 8× faster. One in seven messy inputs still trips us up; that's next.

<details>
<summary><b>How we tested</b></summary>

<br>

- **Tests:** 124 held-out tests across two structured tasks. Every answer must exactly match the expected output.
- **Fairness:** the other models got the same task instructions plus worked examples in every prompt. We didn't fine-tune them.
- **Hardware:** Apple M4 CPU, 4 threads, full precision, one answer at a time.
- **\*LFM2.5 timing:** its hybrid layers may run on a slower fallback path in this setup, so treat its time as an upper bound.
- **†Qwen3.5 and LFM2.5-1.2B** were scored on the Mac's GPU because their newer layer types ran too slowly on CPU here. Their accuracy counts; their speed isn't comparable, so it isn't shown. Qwen3.5-0.8B's 752M is the text model we loaded.
- **Fair fight:** Gemma 3 270M was fine-tuned with LoRA (2 epochs) on the same training data we used. Messy inputs mix slang, mixed-language phrasing, odd capitalisation and punctuation, and varied number and currency formats. Scores are for our full system as it runs. Both models ran on the same CPU with 2 threads, so these times differ from the table above.
- **Limits:** these are early lab tests on our own task sets, not a general benchmark.

</details>

<br>

<p align="center">
  <img src="assets/logo.svg" width="56" alt="">
  <br>
  <sub><b>inStealth</b> · code is private · curiosity is not</sub>
</p>
