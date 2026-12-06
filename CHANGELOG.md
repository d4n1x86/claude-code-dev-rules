# Changelog

All notable changes to this project are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/); see the "Versioning" section of the README for what each bump means.

## [1.1.0] - 2026-12-07

### Added
- Rule 24a, proportion of testing: while developing run the format and lint checks and only the tests of the modules touched; run the complete suite once per step or milestone before merging, preferably from a separate copy of the code, and after a change to shared code; say which tests are slow and propose speeding them up; never skip or weaken a test. Added as 24a so that the numbers other rules refer to do not change.
- Rule 19a: never build or run an application from the folder the user is using it from; subagents work in a separate copy or output folder.
- Rule 19b: subagents never read, write or delete the user's real data unless the task says so; tests use temporary folders and synthetic data.

### Changed
- Rule 13: the choice of subagent model is spelled out (Haiku only for trivial mechanical tasks and never to write code, documentation or reviews; Sonnet by default; Opus or Fable only with approval).
- Rule 14: the justification asked before using Opus or Fable also has to appear in the plan of rule 7.
- Rule 18: research or page summaries produced by a subagent count as "Probable", and the controller re-checks on the primary source the facts a decision depends on.
- Rule 23: when PowerShell blocks a script of the repository because of the execution policy, run it with a bypass for that one process only, after checking the script; never change the system policy.

## [1.0.0] - 2026-11-12

First versioned release.

### Added
- `CLAUDE.md`: 49 numbered rules for general software development with Claude Code (communication, before starting, documentation, subagents, Git and safety, quality, UI/UX process, proportionality, critique and decisions) and a UI/UX design standards appendix.
- `README.md`: philosophy, rule summary, two Mermaid diagrams (task flow and subagent choice), documentation layout, install and adaptation notes, context cost and modular use, and a note on enforcing the safety rules with permission rules.
- This changelog and the versioning policy.

### Changed
- License changed from MIT to CC BY 4.0, so that reuse requires attribution. Commits up to `a6da19c` were published under MIT.
