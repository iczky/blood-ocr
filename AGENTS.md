# AGENTS.md — blood-ocr

Guide for AI coding agents working on **blood-ocr** using **Blood (`v0.0.25`)**.

## 1. Purpose & Philosophy
- Build a **pure-Blood** OCR engine (no Python runtime, no heavy C++, zero `unsafe` where possible) inspired by **PP-OCRv6 tiny (`1.5M`) / small (`7.7M`)**.
- **Repository Language Policy:** Keep all documentation, comments, commit messages, and PRs in **English**.
- Prioritize **numerical correctness first** (verify outputs layer by layer against a Python/NumPy reference) before optimizing for speed.

## 2. Blood Language Conventions (`v0.0.25`)
- **Toolchain pin:** Target **Blood `0.0.25`**.
- **Namespaces, no `module` header:** Use `namespace blood_ocr` and full paths (`std.text.trim`, `std.sys.Stdio.write_out`).
- **Strict capabilities:**
  - All math, tensor, preprocessing, neural layer, and CTC decoding modules must remain pure **`caps: []`**.
  - Only CLI entrypoints may declare **`caps: [.Fs, .Stdio]`**.
- **Zero `unsafe` & Zero FFI** by default. If SIMD or a C bridge is ever added, isolate it behind a separate module verified against the pure-Blood reference.

## 3. Fast Agent Workflow
```sh
export PATH="$HOME/.blood/bin:$PATH"

# Incremental type & ownership check
blood check --json

# Run unit tests
blood test

# Release build
blood build --release -o target/blood-ocr
```

## 4. Numerical Verification & Benchmarking Rules
- Every new operator (`conv2d`, `batchnorm`, `relu`, `hardswish`, `ctc_decode`) must ship with a **unit test** using small reference inputs and explicit float tolerance (e.g., `|got - ref| < 1e-4` for `f32`).
- Every benchmark report must record:
  1. **Latency** (ms/image or ms/page)
  2. **Peak RSS** (MB, full process tree)
  3. **Accuracy** (CER / WER on real scanned text such as `kuhp_uu_1_2023.pdf`).
- Never commit large model weight files (`.onnx`, `.pdparams`, `.gguf`, `.bin`) or raw PDFs to Git — keep them gitignored and provide download/export scripts under `bench/` or `docs/`.

## 5. Pre-Commit Checklist
- [ ] `blood check` and `blood test` pass 100%.
- [ ] No large binary weights or secrets in `git status`.
- [ ] Commits authored with the repository owner's Git identity (never a bot/agent).
