# Progress Log

## Status
Environment set up. No application code yet.

## Done
- [x] Repo created (MIT license, Python .gitignore)
- [x] Python 3.12 virtual environment (.venv, git-ignored)
- [x] VS Code + Claude Code configured
- [x] CLAUDE.md and progress log added

## Next
- [ ] Get VirusTotal and AbuseIPDB API keys
- [ ] Part 1: folder structure, config via .env, sample alerts, IP + hash enrichment

## Build plan
1. **Part 1:** project structure, `.env` config, sample alerts (phishing, brute force,
   malware, suspicious login), IP + hash enrichment with rate-limit handling, first tests
2. **Part 2:** MITRE ATT&CK mapping and severity scoring with reasoning
3. **Part 3:** LLM-written triage summaries with recommended next steps
4. **Part 4:** CLI polish, test coverage, recruiter-ready README
5. **Later:** web dashboard, SOAR-style actions, Splunk/Sentinel-style sample data

## Decisions
- **License: MIT.** Permissive and widely recognized; makes the public code legally reusable.
- **Git hash algorithm: SHA-1.** SHA-256 repos are still in preview with limited tool support.
- **Progress log lives in the repo.** One source of truth, version-controlled, readable by
  Claude Code (via CLAUDE.md import) and by reviewers.