# blood-ocr

**Porting lightweight modern OCR inference (inspired by [PaddleOCR / PP-OCRv6](https://github.com/PaddlePaddle/PaddleOCR)) to [Blood](https://blood-lang.org/).**

The goal of this project is a **pure-Blood OCR engine** that is lightweight, fast on CPU, and free of heavy runtime dependencies — ideal for digitizing scanned legal PDFs (such as Indonesia's `UU No. 1/2023` KUHP) whose embedded OCR layer contains frequent artifacts (`Pasai`, `FRESIDEN`, `l` vs `1`).

---

## Why Blood for OCR?

| Blood Advantage | Benefit for an OCR Engine |
|---|---|
| **Zero Garbage Collector & Native Speed** | Convolution loops, pixel normalization, and CTC decoding run deterministically without GC pauses. |
| **Memory Safety Without `'a` Lifetimes** | Image buffers, tensors, and weights are ownership-checked at compile time without Rust-style lifetime annotations. |
| **Sub-Second Incremental Checks (`.blood/store`)** | Fast validation while iterating on new kernels and layers (`~6.5 ms` warm check on small packages). |
| **Explicit Capabilities (`caps: []`)** | The core OCR engine is locked to pure computation (`caps: []`) — no unintended disk or network access. |
| **Small, Portable Binaries** | Targets a `blood-infer`-style footprint (`479 KB`, zero Python, zero C++, zero FFI) with WebAssembly portability. |

---

## Architecture & Target Models

Based on PaddleOCR releases as of December 2026:

- **Primary Targets — PP-OCRv6 `tiny` (`1.5M` params) & `small` (`7.7M` params):**
  - Unified 50-language support (including Latin-script languages such as Bahasa Indonesia and English).
  - Compact enough for practical **pure-CPU execution** in Blood without CUDA/GPU.
- **Out of Scope Initially — PaddleOCR-VL-1.8 (`0.9B` VLM):**
  - Very high accuracy (`97.44%` on OmniDocBench v1.6), but as a `0.9B` vision-language model it requires a GPU to process hundreds of pages quickly.

### Planned Pipeline
```text
Image / PDF Page (RGB)
  → Preprocessing (resize, grayscale / normalize)
  → Text Detection (lightweight DBNet / PPLCNetV4)
  → Crop & Rectify Bounding Boxes
  → Text Recognition (CRNN / SVTR / CTC Decode)
  → UTF-8 Output + Confidence Scores
```

---

## Repository Structure

```text
blood-ocr/
├── README.md        # Documentation & architecture overview
├── AGENTS.md        # AI coding agent guide (Blood 0.0.25)
├── package.blood    # Blood package manifest (minimal caps)
├── src/             # Pure-Blood core (tensors, conv, CTC, CLI)
├── docs/            # Architecture notes & model weight format
├── tests/           # Unit tests & numerical parity checks
└── bench/           # Accuracy (CER/WER) & latency (ms/page) benchmarks
```

---

## Roadmap

- [ ] **Phase 0 — Scaffolding & Weight Format:** Define a simple flat binary weight format and an export script from PP-OCRv6.
- [ ] **Phase 1 — Pure-Blood Tensor & Preprocessing:** Implement `f32` buffers, bilinear resize, and image normalization under `caps: []`.
- [ ] **Phase 2 — Core Inference Layers:** `conv2d`, `depthwise conv2d`, folded `batchnorm`, `relu`/`hardswish`, pooling, and `ctc_greedy_decode`.
- [ ] **Phase 3 — End-to-End Recognizer:** Load `PP-OCRv6 tiny` (`1.5M`) for single text lines and verify numerical parity against Python.
- [ ] **Phase 4 — Detector & PDF Batch:** Integrate bounding-box detection and scanned PDF pages (tested against `kuhp_uu_1_2023.pdf`).
- [ ] **Phase 5 — Optimization & Benchmarks:** Measure ms/page, peak process-tree RSS, and CER/WER vs `pypdf` and Python PaddleOCR.

---

## Quickstart

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
blood build --release -o target/blood-ocr
```

---

## Status & Caveats

- **Pre-alpha / Design Stage:** Blood (`0.0.25`) is early pre-alpha (its ownership checker has known gaps and APIs may change before `1.0`).
- **Honest Benchmarking:** Speed optimizations must be verified against a Python/ONNX reference and tracked alongside **Character Error Rate (CER)** so speed never hides accuracy regressions.
