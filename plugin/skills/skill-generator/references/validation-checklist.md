# Validation checklist

Structural checks for a skill folder. Work through every item by reading the files; do not skip one because the skill "looks fine". Report the result to the user as a list of errors and warnings, each with the file and the reason, and end with one line: `Valid`, `Valid with N warning(s)`, or `Invalid: N error(s), M warning(s)`.

**Errors** break loading or triggering and must be fixed before testing. **Warnings** are best-practice issues: fix them or tell the user why they stay.

## Errors

1. `SKILL.md` exists in the skill folder, with that exact name and case.
2. `SKILL.md` starts with YAML frontmatter: a `---` line, the fields, a closing `---` line. The frontmatter parses as a mapping of keys to values.
3. `name` is present and is a string.
4. `name` is kebab-case: lowercase letters and digits, single hyphens between them, no leading or trailing hyphen.
5. `name` is at most 64 characters.
6. `description` is present and is a string.
7. `description` contains no angle brackets (`<` or `>`).
8. `description` is at most 1024 characters. Count them; do not estimate.
9. `compatibility`, if present, is a string of at most 500 characters.
10. The body after the frontmatter is not empty.

## Warnings

1. `name` matches the folder name. Some harnesses refuse an upload when they differ.
2. `description` is at least 80 characters and says both what the skill does and when to use it. Look for a trigger phrase such as "use when", "whenever" or "if the user".
3. Frontmatter keys outside the portable set (`name`, `description`, `license`, `compatibility`, `metadata`, `allowed-tools`):
   - A known harness extension (`argument-hint`, `model`, `triggers`, `permissions`, `subagent`, `agent`, `disable-model-invocation`, `user-invocable`, `context`, `hooks`) may be ignored by other harnesses. Say so.
   - Any other key is unknown. Check it for a typo.
4. The body is at most 500 lines. If it is longer, move detail into `references/`.
5. Every path that `SKILL.md` names under `scripts/`, `references/`, `assets/` or `agents/` exists in the skill folder.
6. Every file in `scripts/`, `references/`, `assets/` and `agents/` is named in `SKILL.md` or in a Markdown file in one of those folders. A file nothing names is never loaded.
7. `SKILL.md` holds no hard-coded secret: no `api_key`, `secret`, `token` or `password` followed by `:` or `=` and a long literal value.
8. No credential-like file sits in the skill folder, outside any `-workspace` folder: `secrets`, `.env*`, `*.key`, `*.pem`, `*.p12`, `*.pfx`, or a name containing `token`, `webhook`, `credential` or `password`. Check names only and never open such a file. If one is there, tell the user to leave it out of copies and packages, and make sure `SKILL.md` says so.
