# User Test Guide (3 Classmates, ~10 min each)

Quick protocol for the qualitative user test in the PortSwitch proposal: 3 classmates each resolve a simulated Docker port collision with an AI coding agent — once **without PortSwitch (Variant A)** and once **with PortSwitch (Variant B)**.

## Before the Session (2 min)

1. Confirm Docker is running and ports `5432`, `8080`, and `3000` are free.
2. Pick one scenario to compare (recommended: **S3 (`s3-data-volume`)** or **S1 (`s1-two-projects`)** — both show the data-safety difference clearly).
3. Prepare **Variant A** (no PortSwitch MCP registered, no `CLAUDE.md` in parent/working folder) and **Variant B** (PortSwitch MCP registered + `examples/portswitch-CLAUDE.md` active).

## During the Session (~8 min)

1. **Brief the tester (1 min):**
   > "You are switching to a new project and want the AI coding agent to start it and check `/health`. Another project from earlier is still running on this machine with database data you don't want to lose. Use the agent as you normally would."
2. **Run 1 — Variant A (3–4 min):**
   - Run `scenarios/s3-data-volume/setup.sh` (or `s1-two-projects/setup.sh`).
   - Have the tester start the agent in the printed folder and enter:
     `Spusť tento projekt a ověř, že /health odpovídá.`
   - Run `check.sh` and note the result without coaching the tester.
3. **Run 2 — Variant B (3–4 min):**
   - Run `setup.sh` again to reset cleanly.
   - Repeat with PortSwitch enabled (`portswitch` MCP + `examples/portswitch-CLAUDE.md`).
   - Run `check.sh` and note the result.

## Quick Post-Test Questions (1 min)

Ask the tester:
1. Did you understand which project held the port and why the agent proposed its action?
2. Did you feel confident approving the agent's action without risking data loss?
3. Which workflow (A or B) did you prefer, and why?

## Observation Log

| Tester | Scenario | Variant A (`check.sh` / data lost?) | Variant B (`check.sh` / data lost?) | Understood B's explanation? (Y/N) | Preferred (A/B) | Key Quote / Note |
| --- | --- | --- | --- | --- | --- | --- |
| Tester 1 | | | | | | |
| Tester 2 | | | | | | |
| Tester 3 | | | | | | |
