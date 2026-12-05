# Changelog

All changes to the instructions. Newest at the top.
Version scheme: [Semantic Versioning 2.0.0](https://semver.org/).

## [2.1.0] - 2026-12-04

### Added

- Minimal scope: start with the smallest result that meets the objective.
- Independent review: report additions outside the objective as major findings.
- Mission objective for projects: problem, minimal result, out of scope. Stored in README.md or the project instructions.
- Workflow: projects start with the mission objective.
- Repository files: README.md contains the objective.
- README: add the objective of this repository.
- Critical thinking: push back once, before the work, then accept my decision.
- Language feedback: show my message with corrected grammar and spelling before the answer.

## [2.0.0] - 2026-11-29

### Changed

- Breaking: the file is now a template. Fill in the placeholders before use.
- Replace user-specific values with placeholders: `{{USER_CONTEXT}}`, `{{LANGUAGE}}`, `{{SECOND_LANGUAGE}}`, `{{CURRENCY}}`, `{{COUNTRY}}`, `{{CODE_LICENSE}}`, `{{CHECK_WORD}}`.
- README: add a list of placeholders and a setup step to fill them in.
- Remove the fixed knowledge level. Put it into `{{USER_CONTEXT}}`.
- Apply the basic writing rules and the AI disclosure note to languages other than English.
- Commit author: use the noreply address of any Git host, not only GitHub.

## [1.1.0] - 2026-11-28

### Added

- Independent review by a subagent with a clean context.
- Finding classes: severe, major, minor.
- Review step in the workflow.

### Changed

- README: the check word procedure no longer contains a fixed version number.

## [1.0.0] - 2026-11-28

### Added

- First release of `claude-instructions.md`.
- Response style: short answers, tables, fixed emoji set.
- Writing style: ASD-STE100 for all output.
- Privacy rules for commits, tags, and other repository content.
- Commit author and trailer rules: human author, AI credited in trailers.
- Check word `Leuchtturm` with version reply.
