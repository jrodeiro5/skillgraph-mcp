# ADR-0004: Metadata bootstrap off the hard-coded Xiaomi MiMo endpoint

## Status

Accepted, applied (2026-12-05): default model `gemini-3.1-flash-lite`.

## Context

`scripts/bootstrap_metadata.py` calls `mimo-v2.6-flash` at
`https://token-plan-ams.xiaomimimo.com/v1`. It reads the key from `XIAOMI_SUB_API_KEY`, or from
the local password store. The Xiaomi subscription is being cancelled.

## Decision (proposed)

Make the base URL, the model and the key configurable (`LLM_BASE_URL`, `LLM_MODEL`,
`LLM_API_KEY`). By default, use a free-tier model through the local OpenAI-compatible proxy.
The script is a one-off bootstrap and short descriptions don't need a premium model.

## Consequences

- No vendor lock-in for contributors, who can point it at any OpenAI-compatible endpoint.
