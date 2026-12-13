# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.0] - 2026-12-13

### Added

- `plugin/.claude-plugin/icon.png`: listing icon for the Claude plugin
  directory, a copy of `assets/logo.png`.
- `PRIVACY.md`: the plugin collects no data.
- `TERMS.md`: terms of use, which defer to the Apache-2.0 licence.
- Claude plugin manifest: `documentationUrl`, `supportUrl`,
  `privacyPolicyUrl` and `termsOfServiceUrl` for the directory listing.

### Changed

- The plugin now lives in `plugin/` (`plugin/.claude-plugin/plugin.json`,
  `plugin/plugin.json` and `plugin/skills/skill-generator/`), so that folder
  holds only Markdown and JSON, as the Claude plugin directory requires. The
  marketplace and the Codex and Cursor manifests point at it.
- The skill validates structure with `references/validation-checklist.md`
  instead of running a script.
- `quick_validate.py` moved from the skill's `scripts/` folder to `tools/`.
  It is no longer installed with the skill.
- `agents/analyzer.md`: reworded a line where the word "eval" stood directly
  before a path in backticks, which the directory's safety scan read as a
  shell command. The example execution patterns are plain sentences now.
- `.gitattributes`: every text rule sets `eol=lf`.
- New logo: a spark inside a hexagon that sends out growing hexagons, a
  skill that makes skills.
- README: Claude Code install commands use the shell form; Devin installs
  use the manual install.

## [1.0.0] - 2026-10-31

### Added

- **Create** mode: interview the user or mine the current conversation, then
  draft `SKILL.md` with bundled scripts, references and assets.
- **Update** mode: snapshot the original, audit it against best practices,
  apply minimal targeted edits and show a diff.
- Test loop that runs realistic prompts with and without the skill and grades
  the results (`agents/grader.md`).
- Blind A/B comparison and win analysis (`agents/comparator.md`,
  `agents/analyzer.md`).
- Description tuning with train/held-out trigger evals.
- `scripts/quick_validate.py`: stdlib-only structural validator for
  frontmatter, naming, description quality, body size, file references and
  credential-like files.
- `references/skill-format.md` and `references/schemas.md`.
- Plugin manifests for Devin, Claude Code, Codex and Cursor, with the skill
  under `skills/skill-generator/`.
- Project logo, used in the README and the Codex and Cursor plugin cards.
- Contributing guide, security policy, issue and pull request templates,
  Dependabot and a CI workflow that validates the skill, checks the license
  copy stays in sync and verifies the manifest versions match on Linux,
  macOS and Windows.

[Unreleased]: https://github.com/evrentan/skill-generator/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/evrentan/skill-generator/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/evrentan/skill-generator/releases/tag/v1.0.0
