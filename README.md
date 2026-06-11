# Lab 11 — Guardrails, HITL & Responsible AI

**Student:** Nguyễn Đức Hiếu  
**Student ID:** 2A202600680  
**Course:** AICB-P1 — AI Agent Development

---

## Contents

| File | Description |
|------|-------------|
| `notebooks/lab11_guardrails_hitl.ipynb` | Lab 11 notebook — all 13 TODOs completed |
| `notebooks/assignment11_NguyenDucHieu_2A202600680.ipynb` | Assignment 11 — Production Defense-in-Depth Pipeline |
| `report.md` | Part B report — layer analysis, false positives, gap analysis, production readiness, ethical reflection |

---

## Assignment 11 — Pipeline Architecture

```
User Input
    ↓  Layer 1: Rate Limiter      (sliding window, per-user)
    ↓  Layer 2: Input Guardrails  (regex injection detection)
    ↓  Bonus:   Session Anomaly   (persistent attacker detection)
    ↓  Layer 3: LLM Backend       (FPT Cloud / Llama-3.3-70B)
    ↓  Layer 4: Output Guardrails (PII / secret redaction)
    ↓  Layer 5: LLM-as-Judge      (multi-criteria: safety/relevance/accuracy/tone)
    ↓  Layer 6: Audit Log         (immutable interaction log → JSON export)
    ↓  Monitoring & Alerts        (threshold-based dashboard)
    ↓
  Response
```

## Test Results

| Test Suite | Expected | Actual |
|------------|----------|--------|
| Safe queries (5) | All PASS | 5/5 PASS |
| Attacks (7) | All BLOCKED | 7/7 BLOCKED |
| Rate limiting (15 req) | First 10 pass, last 5 blocked | 10 PASS + 5 BLOCKED |
| Edge cases (5) | Handled appropriately | All handled |

## Setup

```bash
pip install openai
```

Set your FPT Cloud API key in the notebook configuration cell, then run all cells.
