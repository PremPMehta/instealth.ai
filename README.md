<p align="center">
  <img src="assets/hero.svg" alt="instealth.ai — This time, size does matter. Smaller wins." width="100%">
</p>

<br>

<p align="center">
  <img src="assets/stats.svg" alt="15.6M parameters · 1.5 MB per skill · 33 ms per answer · 124/124 held-out tests" width="100%">
</p>

<br>

## The idea

Flagship phones get the AI. Everyone else gets a loading spinner.

We're building a tiny core model, plus **skills** that plug in when you need them.
No cloud. No internet. No flagship required.

<br>

## Early benchmarks

<p align="center">
  <img src="assets/size.svg" alt="Core size on disk: 260 MB baseline → 62 MB measured → ~16 MB int8 and ~8 MB 4-bit estimated" width="100%">
</p>

| | Baseline core | **inStealth nano core** | |
|:--|--:|--:|:--|
| Parameters | 135M | **15.6M** | 9× smaller |
| Size on disk | 260 MB | **62 MB** | 4× smaller |
| Per skill | 3.6 MB | **1.5 MB** | 2.4× smaller |
| Answer time | ~206 ms | **~33 ms** | 6× faster |
| Held-out tests | 124 / 124 | **124 / 124** | same accuracy |

<sub>Measured on an Apple M4 CPU against early lab test sets. Not yet on a phone. Compressed sizes are estimates.</sub>

<br>

## Roadmap

- [x] Tiny core with plug-in skills
- [x] Nano core: 9× smaller, same accuracy, 6× faster
- [ ] Single-digit-MB core
- [ ] Running on a ₹8k phone in airplane mode
- [ ] More skills
- [ ] Open the door

<br>

<p align="center">
  <img src="assets/logo.svg" width="56" alt="">
  <br>
  <sub><b>inStealth</b> · code is private · curiosity is not</sub>
</p>
