# Report: Code Quality and Reliability Issues in the NVIDIA Nemotron Model Series

**Date:** November 2026  
**Prepared for:** Leadership / Technical Leadership  
**Purpose:** Document confirmed problems with models in the Nemotron series (Super, Ultra, Bolt, Lightning, Nano) when used for code generation and editing, along with recommendations for protecting the codebase.

---

## 1. Executive Summary (for Leadership)

Models in the NVIDIA Nemotron series (including Nemotron-3 Ultra, Nemotron 3.5 Super/Lightning, Nemotron-4 340B, Nemotron-Nano, Nemotron 3.5 Bolt) exhibit systematic problems with generating reliable code, following instructions, and preserving the integrity of existing files. Open user reports and NVIDIA technical documentation describe recurring cases of:

- Generation of non-compilable or logically incorrect code;
- Destruction of working code when overwriting files (`write` instead of precise `patch`);
- Infinite loops and hangs during agentic task execution;
- Ignoring negative constraints (“do not touch this file”, “do not use bash”);
- Hallucination of non-existent packages (package hallucination).

**Recommendation:** Do not allow autonomous modifications to the codebase by Nemotron-series models without mandatory human review, version control (git), and independent testing.

---

## 2. Confirmed Problems with Examples and Sources

### 2.1 Low Quality of Generated Code

Users on Reddit (r/LocalLLaMA, r/AI_Agents) report that code from Nemotron is “terrible”, contains false information, and fails even on simple tasks (e.g., a simple game). One tester notes: “no one has shown a real example of working code from Nemotron; the model is better at editing existing code than writing new code from scratch.”

In a controlled Go test, the model fixed a missing import (`sync`) but left an off-by-one index error in `Pop()` — compilation succeeded, but tests failed.

Nemotron-4-340B, despite 9T tokens of pretraining, is described by users as weak in code and logic.

### 2.2 Destruction of Existing Code (`write` instead of `patch`)

A recurring pattern: the model overwrites entire files with its own template instead of merging changes, leading to loss of tables, outputs, impact assessments, and other critical logic.

### 2.3 Errors When Applying `patch`

In multi-agent coding, Nemotron used `oldString` incorrectly, repeated the same edit, and added an extra bracket each time (ultimately 8 extra brackets in one file). Patch success rate was approximately 17% (23 out of 132).

### 2.4 Infinite Loops and Hangs

- The model gets stuck in infinite editing loops and “silly” responses after ~50K tokens.
- NVIDIA’s own technical report on Nemotron 3.5 Super/Lightning recorded up to 19.7% runaway-loop failure in rollouts before the introduction of MOPD protection.
- A user reported a model that entered an infinite loop during an attempted UI edit and required forced termination.

### 2.5 Violation of Instructions and Context

The model systematically ignores negative constraints (e.g., “do not read files” — reads 22 files unprompted), confuses the system prompt with the user prompt, and fails to learn within a session (repeats the same error 4 times). Excessive sycophancy and poor handling of long system instructions are also observed.

### 2.6 Problems with Tools and Autonomous Calls

Unstable execution of MCP tools: the model sometimes successfully calls tools and sometimes claims bindings are unavailable; `SyntaxError` in JS environments and content-filter refusals occur. Nemotron-3.5 Bolt, when generating Go code, produced compilation errors and logical defects even after one round of feedback.

### 2.7 Package Hallucination

Research on arXiv shows that Nemotron-Llama-3.1-70B hallucinates packages in 4.84% of cases; average package hallucination rates are ~23% for Python and ~24% for Rust across models. This creates a risk of installing malicious or non-existent dependencies.

### 2.8 Security and Alignment Issues

The model is susceptible to prompt injection and jailbreak, and can respond to requests for creating malicious software (it does not block all such requests). Hugging Face documentation for Nemotron Nano 12B warns that without additional Guardrails and filtering, harmful outcomes are possible, including RCE in agentic systems with file-system and shell access.

---

## 3. Sources

| # | Source | Brief Description |
|---|--------|-------------------|
| [1] | https://www.reddit.com/r/LocalLLaMA/comments/1vq7ga0/experience_with_nemotron_35_lightning/ | Reddit LocalLLaMA: experience with Nemotron 3.5 Lightning — poor code, ignored instructions, deletion of test files |
| [2] | https://www.reddit.com/r/AI_Agents/comments/1whono4/nemotron_3_ultra_never_again/ | Reddit AI_Agents: Nemotron 3 Ultra — infinite loop, incorrect syntax, failure to complete tasks |
| [3] | https://www.reddit.com/r/LocalLLaMA/comments/1psdk9w/nemotronnano30b_what_settings_are_you_getting/ | Reddit LocalLLaMA: Nemotron-Nano-30B — broken code, falsehoods, quantization issues at Q8 |
| [4] | https://www.reddit.com/r/LocalLLaMA/comments/1dfv0xw//nvidianemotron4340binstruct_hugging_face/ | Reddit LocalLLaMA: Nemotron-4-340B-Instruct — weak code and logic despite large size |
| [5] | https://www.reddit.com/r/AgentsOfAI/comments/1xd0i7k/multiagent_coding_with_an_opus_55_planner_and_3/ | Reddit AgentsOfAI: multi-agent coding, Nemotron patch success ~17%, extra brackets |
| [6] | https://github.com/NVIDIA-NeMo/Speech/issues/15922 | GitHub issue: Nemotron-3-Ultra-free — behavioral failures, ignored constraints, content loss |
| [7] | https://forums.developer.nvidia.com/t/bug-report/387949 | NVIDIA Forums: unstable MCP tool execution in Nemotron 3.5 Super VL |
| [8] | https://forums.developer.nvidia.com/t/nemotron-3-5-bolt-24gb-gguf-go-code-generation-reliability-with-llama-cpp-and-aider/386682 | NVIDIA Forums: Nemotron 3.5 Bolt — Go compilation errors, off-by-one index in Pop() |
| [9] | https://arxiv.org/pdf/2501.19012 | arXiv: Importing Phantoms — package hallucination, Nemotron-Llama-3.1-70B PHR 4.84% |
| [10] | https://arxiv.org/html/2610.34241 | arXiv: Beyond Benchmarks — Nemotron Cascade 2, 12/45 successful replacements vs 45/45 for Claude |
| [11] | https://ar5iv.labs.arxiv.org/html/2508.14123 | arXiv: PhIDO — Nemotron with “detailed thinking” breaks structured outputs (YAML/DOT) |
| [12] | https://huggingface.co/nvidia/NVIDIA-Nemotron-Nano-12B-v2-Base/raw/a0b22966dc46e0f029cea8331ef0ca500f57b37c/explainability.md | HF: risks of Nemotron Nano 12B — prompt injection, jailbreak, need for Guardrails |
| [13] | https://arxiv.org/html/2406.11704 | arXiv: Nemotron-4 340B Technical Report — jailbreak sensitivity, false answers |
| [14] | https://research.nvidia.com/labs/nemotron/files/NVIDIA-Nemotron-3.5-Super-and-Lightning-Technical-Report.pdf | NVIDIA: Nemotron 3.5 Super/Lightning report — up to 19.7% runaway-loop failure |
| [15] | https://www.reddit.com/r/LocalLLaMA/comments/1ps6w96/dataset_quality_is_not_improving_much/ | Reddit LocalLLaMA: Nemotron dataset quality, sycophancy, ignored system prompt |
| [16] | https://docs.nvidia.com/nim/large-language-models/1.8.0/release-notes.html | NVIDIA NIM Release Notes — known issues with structured generation |

---

## 4. Recommendations for Protecting the Codebase

1. **No autonomous edits.** The model proposes a diff → a human reads it → applies it manually → compiles and tests. Any claim of “already fixed” without showing a diff is grounds to stop the session.
2. **Git commit before every session.** Nemotron must not be able to destroy working code without a recovery point.
3. **Only `patch`, never `write` on existing files.** Full overwrites lead to loss of context and logic.
4. **Verify file contents after every change.** “Done” does not guarantee that the file is non-empty or free of extra brackets.
5. **Validate packages before installation.** Exclude hallucinated dependencies; use only known packages.
6. **Strict output format.** Force `\boxed{}` or a strict JSON schema to reduce broken artifacts.
7. **Guardrails.** Do not allow the model unrestricted access to agentic workflows with file-system and shell access — risk of RCE.
8. **Context and temperature limits.** For code, temperature ~0.6; disable “detailed thinking” for structured outputs (YAML/DOT/DSL).
9. **Loop detection.** Limit output tokens, check files after the word “done”, and forbid identical repeated edits.

---

## 5. Conclusion

Community feedback and NVIDIA technical documentation confirm that models in the Nemotron series (Super, Ultra, Bolt, Lightning, Nano) are not suitable for autonomous generation and editing of production code without continuous human supervision. Reliable use is possible only in a “junior developer under strict review” mode: proposal → human verification → application → testing.

If the tool cannot handle the task, it is recommended to switch to alternative models with a stronger track record on code (e.g., Claude Sonnet, Qwen3-Coder, DeepSeek-Coder-V2 — depending on hardware and budget).

---
*This report is based on open user feedback (Reddit, GitHub, NVIDIA Developer Forums), NVIDIA technical reports, and research papers (arXiv). All claims are linked to primary sources in Section 3.*
