# Privacy

skill-generator is a set of Markdown instructions that your own agent tool
(Claude Code, Codex, Cursor, Devin and others) reads and follows. It has no
server, no account, no analytics and no telemetry.

## What the plugin collects

Nothing. The plugin contains no code that runs on its own and makes no
network requests. The author receives no data about you, your prompts, your
files or how you use the skill.

## What happens to your data when you use it

- The skill tells your agent to read and write files in the folders you point
  it at: skill folders, a workspace folder for test runs, and their outputs.
  Those files stay wherever your agent tool keeps them.
- The skill tells your agent never to read, copy or package credential files
  (`secrets/`, `.env*`, `*.key`, `*.pem`).
- Your prompts and the files your agent reads are processed by the agent tool
  and the model provider you use, under their privacy policies, not this one.
  This is the same as for any other work you do in that tool.

## The repository

The standalone validator in `tools/` runs locally, reads only the skill folder
you pass to it and sends nothing anywhere.

If you open an issue or a pull request, GitHub handles that data under
GitHub's privacy statement. Do not paste secrets, private skills or customer
data into issues.

## Changes and contact

Changes to this page are recorded in the repository history. Questions go to
the issue tracker: https://github.com/evrentan/skill-generator/issues
