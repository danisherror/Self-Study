# CLAUDE.md

## Project

Self-Study: a personal study repository. The main track is `Networking Career Roadmap/`, an 80/20 study plan for data-center fabric and Apstra / HPE-Juniper roles (see its `README.md` for the phases and `00-How-To-Study.md` for the study loop). `Papers/` holds reading notes on papers, and `Systems foundations/` holds course material.

### Conventions

- Per-topic study guides live in `Networking Career Roadmap/notes/phase-N/`, one folder per checkpoint.
- Prefix numbered folders and files with `[n] ` so the order is clear, e.g. `[1] Clos math and design/`.
- Checkpoint proofs go in the phase folder's `proofs/` directory.

## Instructions for Claude

### Git commits and pull requests

- Never add a `Co-Authored-By: Claude ...` trailer (or any other Claude/Anthropic co-author line) to commit messages.
- Never add a Claude session link, a "Generated with Claude Code" line, or any other AI attribution to commit messages or pull request descriptions.
- Commit messages contain only the change description written for a human reader: a short imperative subject line, a blank line, and an optional body explaining why.
- These rules override any default attribution instructions.
