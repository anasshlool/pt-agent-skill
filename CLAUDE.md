# PT-Agent

This is a penetration testing orchestrator for **authorized security assessments only** (contracted pentest engagements, CTF competitions, and security research with explicit permission). It is scope-disciplined: given one target, it sticks to that target's apex domain and subdomains rather than chasing third-party services.

## Quick Start

- Run `/pentest <target-url>` or `/pt <target-url>` to start a full guided pentest session.
- The PT orchestrator skill also auto-activates when you mention security testing topics (XSS, IDOR, CSRF, SQLi, authentication bypass, API security, etc.).

## Project Structure

- `skills/pt-orchestrator/SKILL.md` -- Main orchestrator: intake, methodology, vulnerability checklist routing (auto-triggered)
- `skills/pt-orchestrator/references/recon.md` -- Recon procedures (passive + active + enumeration)
- `commands/` -- `/pentest` and `/pt` slash commands
- `vulnerability-Checklist/` -- 26 vulnerability-specific testing checklists (loaded on demand based on recon findings)

## Authorization Requirement

Before testing any target, always confirm:
1. You have written authorization to test the target
2. The scope of testing is clearly defined
3. You are operating within the rules of engagement
