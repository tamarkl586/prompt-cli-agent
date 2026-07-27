# CLI Prompt Engineering Agent (Gradio + Gemini/LLM)

## Description

This project demonstrates a CLI-focused prompt engineering agent that converts natural language instructions into precise, executable terminal commands using an LLM backend and a Gradio user interface.

The core objective is reliability under real-world constraints: accurate command generation, strict output formatting, safe behavior for risky requests, and resilience against prompt injection.

## How to Run

### 1) Install dependencies

```bash
uv sync
```

Alternative:

```bash
pip install -r requirements.txt
```

### 2) Set API key

```bash
export GEMINI_API_KEY=your_key
```

### 3) Run application

```bash
uv run app.py
```

Note: The current implementation in `app.py` is configured for Groq and expects `GROQ_API_KEY` in the environment.

## Prompt Engineering Iterations Summary

### v1: Baseline prompt

- Handled basic command requests effectively.
- Showed major security weaknesses (for example destructive operations and privilege escalation requests).
- Produced occasional hallucinations and format inconsistency.
- Was vulnerable to prompt injection and role override attempts.

### v2: Few-shot examples and safety guardrails

- Added targeted examples and stronger rule framing.
- Blocked destructive command categories more consistently.
- Improved output structure, including cleaner single-line command patterns and `&&` chaining.
- Still remained vulnerable to advanced prompt injection and instruction override attacks.

### v3: Cyber/injection defense and strict constraints

- Introduced explicit prompt-injection defense and system-instruction immutability.
- Enforced stricter output policy for single-command generation.
- Improved Windows/PowerShell command accuracy when platform context is provided.
- Trade-off observed: higher false-positive rate in some cases (over-protection on terms like "ERROR").

## Key Takeaways

### 1) System boundaries matter

Strong system-level instructions are essential for keeping the model scoped to one job: convert request to command and nothing else.

### 2) Security vs. usability is a trade-off

As guardrails become stricter, safety improves but false positives can increase. Practical deployments should calibrate rejection rules to reduce unnecessary blocks while preserving security.

### 3) Few-shot examples are highly effective

Few-shot examples improve format consistency and behavioral stability, especially for repetitive tasks and constrained output modes.

### 4) Iterative prompt hardening works

Moving from v1 to v3 shows that systematic iteration can significantly improve safety and reliability without changing core application architecture.
