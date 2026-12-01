# CLAUDE.md

Instructions for Claude Code when working in this repository.

## Project
AI Alert-Triage Agent: a Python tool that ingests SIEM-style security alerts,
enriches indicators (IPs, domains, URLs, file hashes) with threat intel
(VirusTotal, AbuseIPDB), maps activity to MITRE ATT&CK, scores severity with
clear reasoning, and uses an LLM to write analyst-ready triage summaries.

This is a portfolio project for SOC analyst / security automation roles.
The author must be able to explain every line in a technical interview.

## How to work with me
- Teach as we build: explain the WHY behind design decisions in plain language.
- Work in small, runnable steps. End each step with a suggested git commit message.
- Ask before making large changes. Prefer showing a plan first for multi-file work.
- Be honest if something is overkill or not how real teams do it.

## Code standards
- Python 3.12, type hints everywhere, docstrings on public functions.
- Use the `logging` module, not print, for diagnostics.
- Handle errors explicitly (network failures, bad input, API errors).
- Basic tests with pytest for every module.
- Keep dependencies in requirements.txt.

## Security rules (non-negotiable)
- Never hard-code secrets. Load API keys from `.env` via environment variables.
- `.env` must stay in `.gitignore`; provide a `.env.example` with placeholder values.
- Validate all input (alert files, IPs, hashes, URLs) before using it.
- Respect API rate limits (VirusTotal free tier is very limited); back off and retry.
- Never send real secrets or sensitive data to external services in tests.

## Environment
- Windows, Command Prompt
- Activate venv: `.venv\Scripts\activate`
- Install deps: `pip install -r requirements.txt`
- Run tests: `pytest`

## Current status and plan
@docs/PROGRESS.md
