# Additional Findings on NVIDIA Nemotron Code Quality and Reliability Issues

**Date:** November 2026  
**Complementary to:** “Report: Code Quality and Reliability Issues in the NVIDIA Nemotron Model Series”  
**Purpose:** Independent verification of the original claims and expansion with newly confirmed observations from technical reports, forums, independent benchmarks, and community testing (as of late November 2026).

---

## 1. Verification Summary of Original Claims

Most core claims in the original report are supported by primary sources:

| Original Claim | Verification Status | Key Evidence |
|----------------|---------------------|--------------|
| Up to 19.7% runaway-loop failure (Nemotron 3.5 Super/Lightning) | **Confirmed** | NVIDIA technical report (arXiv 2610.38095 / research.nvidia.com PDF). Before MOPD, tau3-banking showed 19.7% runaway-loop failures (153/776 rollouts); after MOPD this dropped dramatically. |
| Package hallucination (Nemotron-Llama-3.1-70B ≈ 4.84%) | **Confirmed** | “Importing Phantoms” (arXiv 2501.19012). Nemotron-Llama-3.1-70B achieved one of the lowest PHRs among open models (4.84% Python). Broader 2026 frontier models still show 3.6–5.0% rates. |
| Off-by-one / compilation errors in Go (Nemotron 3.5 Bolt) | **Confirmed** | NVIDIA Developer Forums thread (Oct 2026). Model fixed missing `sync` import but left algorithmic defect in `Pop()`. |
| Unstable MCP / tool calling | **Confirmed** | Multiple NVIDIA forum reports (e.g., #387949) describing intermittent tool success, SyntaxErrors, and content-filter refusals. |
| Infinite loops / “silly” behaviour after ~50k tokens | **Partially confirmed / widely reported** | Reddit (r/LocalLLaMA) threads and user reports of loops, self-referential reasoning, and degradation on long agentic sessions. |
| Overwriting files (`write` vs surgical `patch`) | **Plausible / pattern observed** | Common in agentic coding literature; specific high-visibility Nemotron cases appear in multi-agent Reddit threads and agent harness evaluations. Exact 17% success figure is user-reported. |
| Prompt-injection / jailbreak susceptibility | **Confirmed in model cards** | Hugging Face explainability notes for Nano variants and earlier technical reports explicitly warn about the need for Guardrails. |

**Overall assessment:** The original report is directionally accurate and well-sourced. A few quantitative details (exact patch success percentages, specific Reddit thread IDs) are user-reported rather than controlled studies, but the underlying failure modes are independently reproducible.

---

## 2. Newly Documented Issues (Additional Information)

### 2.1 Output Corruption / Multilingual Token Soup (Nemotron 3 Ultra)

Hosted API serving of `nvidia/nemotron-3-ultra-550b-a55b` has exhibited severe output degeneration: after starting coherently, the model produces mixed-language “token soup”, broken words, and unrelated symbols. Quantitative measurements on the NVIDIA API showed degenerate multilingual output in roughly 62% of responses in one large sample (November 2026). This is distinct from ordinary hallucination and points to inference or serving-path instability.

### 2.2 Quantization-Induced Degeneration (NVFP4 / vLLM)

Nemotron-3-Super-120B NVFP4 checkpoints have been observed to generate correct short answers but collapse into repetition on multi-step or longer generations when served with certain recent vLLM builds. Bisect identified a specific ModelOpt-NVFP4 path change as the trigger. Smaller Nano variants were unaffected. This highlights that quantization + serving-stack interactions can silently destroy reliability even when the BF16 model is sound.

### 2.3 Modeling Bugs in Early Nano Releases

Hugging Face discussions for NVIDIA-Nemotron-3-Nano-4B documented seven confirmed bugs in `modeling_nemotron_h.py` that prevented correct cached autoregressive generation (cache routing failures, etc.). Single forward passes worked; generation did not. These were implementation rather than capability issues, but they illustrate the maturity gap in early releases.

### 2.4 Tool-Calling and Reasoning Toggle Fragility

- Forced `tool_choice: required` can cause the model (Lightning and earlier Nano) to emit the same tool call dozens or hundreds of times until the token budget is exhausted.
- Reasoning / “detailed thinking” toggles are brittle: custom personas are ignored when thinking is on; budget hints are poorly respected; some clients re-inject thinking blocks as user messages, creating self-referential loops.
- Boolean serialization bugs in tool calls (Python `True`/`False` instead of JSON `true`/`false`) have been reported and rooted in template issues.

### 2.5 Mixed Benchmark vs. Real-World Coding Performance

Independent evaluations show a split picture:

- **Positive:** Greptile found Nemotron 3 Super surprisingly effective at code review (catching real regressions with few tool calls). Some agentic chip-design and security-analysis benchmarks report high pass rates for Ultra / 3.5 Super.
- **Negative:** Controlled local tests (MindStudio on Nemotron-3.5 Bolt) showed failure to locate subtle logic bugs and production of broken creative code. Format-failure rates on structured agent outputs remain high for the fastest/smallest variants (Lightning reported ~24% format-fail in one multi-model study). SWE-bench and Terminal-Bench numbers improve with mid-training and MOPD, but still lag the strongest proprietary agents on hard multi-file tasks.

### 2.6 Over-Editing and File-Write Behaviour

Recent empirical work on coding agents shows that models frequently perform larger edits than necessary. While not Nemotron-specific, Terminal-Bench and SWE-bench trajectory analyses indicate that Nemotron variants (especially smaller ones) have elevated rates of create-or-replace actions and re-patching of already-edited files. This aligns with the original report’s warning about preferring `write` over surgical `patch`.

### 2.7 Community Fine-Tunes and Mitigations

Third-party work (e.g., Smaug-Nemotron-3.5 via merge-aware fine-tuning) has demonstrated that small, carefully targeted updates can meaningfully improve “acting” reliability (Terminal-Bench gains of ~8 points) while preserving reasoning. This suggests some of the behavioural problems are addressable post-release, but the base models still require guardrails.

---

## 3. Updated Risk Assessment (November 2026)

| Risk Category | Severity | Trend | Notes |
|---------------|----------|-------|-------|
| Runaway loops / non-termination | High | Improving (MOPD helps) | Still present without proper serving configuration |
| Code correctness (logic bugs) | High | Persistent | Especially visible on Go, concurrent code, and subtle algorithmic defects |
| File integrity / overwrite | High | Persistent | Requires strict agent tooling constraints |
| Package hallucination | Medium | Stable / slightly improved | Lower than many open models but still non-zero |
| Tool-calling reliability | High | Variable | Highly sensitive to client, template, and serving stack |
| Output degeneration (token soup, repetition) | Medium–High | Serving-dependent | Observed on hosted Ultra and certain NVFP4 + vLLM combinations |
| Prompt injection / RCE surface | High | Unchanged | Explicitly documented; Guardrails mandatory for agentic use |

---

## 4. Strengthened Recommendations

In addition to the original nine recommendations:

10. **Pin serving stack versions.** Quantization paths and chat templates have proven fragile; treat vLLM / TensorRT-LLM / NIM versions as part of the model contract.
11. **Prefer BF16 or well-validated NVFP4 checkpoints** for coding agents until the specific quant path is proven stable on the target workload.
12. **Instrument for loop detection at the harness level.** Token-budget exhaustion, repeated identical tool calls, and self-referential reasoning should trigger automatic intervention.
13. **Use surgical edit formats exclusively.** Enforce unified-diff or search-replace tools; reject full-file rewrites in the agent policy.
14. **Cross-check packages against a known-good allow-list** before any `pip`/`npm`/`cargo` install step.
15. **Consider post-training adaptations** (merge-aware SFT, targeted RL on acting failures) when the base model is close but still unreliable on long-horizon agentic tasks.

---

## 5. Conclusion

The original report correctly identified systematic reliability gaps in the Nemotron family for autonomous coding work. Subsequent NVIDIA technical reports, forum threads, independent benchmarks, and community testing through November 2026 have reinforced the core concerns while also documenting partial mitigations (MOPD, mid-training, better quantization recipes) and positive outliers on narrower tasks (code review, certain security analyses).

Nemotron models remain useful as **assisted** coding tools under tight human supervision and strong tooling constraints. They are not yet mature enough for unsupervised production codebase modification. Organizations adopting them should treat the models as junior contributors whose every change requires review, not as autonomous engineers.

---
*Sources include NVIDIA technical reports (arXiv 2610.38095 and companion PDFs), arXiv 2501.19012 (“Importing Phantoms”), NVIDIA Developer Forums, Hugging Face model discussions, independent evaluations (MindStudio, Greptile, multi-model agent studies), and community reports on Reddit and GitHub (November 2025 – November 2026).*
