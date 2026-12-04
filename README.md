# ai-agent-instructions

Template instructions for AI agents (Claude). Fill in the placeholders before use. This repository keeps the versions of these instructions.

## Objective

- Problem: Keep my AI agent rules in one place, with versions and a change history. Give other people a template that they can fill in and use.
- Minimal result: One instructions template, a list of placeholders, and setup steps that work.
- Out of scope: other AI agents, automation (scripts, CI, installers), and translations.

## Contents

| File | Content |
|------|---------|
| `claude-instructions.md` | The instructions template. Fill in the placeholders, then copy the text into the agent settings. |
| `CHANGELOG.md` | Changes for each version. Newest at the top. |
| `LICENSE` | MIT license. |

## Setup

1. Open `claude-instructions.md`.
2. Copy all text into a private local file outside this repository.
3. If you use only one language, change the line `- {{LANGUAGE}}. {{SECOND_LANGUAGE}} only on request. ...` to `- {{LANGUAGE}}.`
4. Replace each placeholder with your value. See "Placeholders".
5. Make sure that no `{{...}}` text remains.
6. Paste the text into the personal preferences in the Claude settings.
7. For Claude Code, save the same text as `~/.claude/CLAUDE.md`.

Keep your private file. At each new version, compare it with the new template and copy the changes. Do not copy the instructions into other repositories.

## Placeholders

| Placeholder | Meaning | Example |
|-------------|---------|---------|
| `{{USER_CONTEXT}}` | Who you are, your knowledge level, and your typical topics. One or two sentences. | `Software developer with solid experience: web services, databases.` |
| `{{LANGUAGE}}` | The default language for all answers. ASD-STE100 applies to English. For other languages, the agent applies the same basic rules. | `British English` |
| `{{SECOND_LANGUAGE}}` | A second language that you use on request. | `Spanish` |
| `{{CURRENCY}}` | The currency for prices. Use an ISO 4217 code or a symbol. | `USD` |
| `{{COUNTRY}}` | The country for product availability. | `United States` |
| `{{CODE_LICENSE}}` | The license of your own code. Use an SPDX ID. | `Apache-2.0` |
| `{{CHECK_WORD}}` | A short, unusual word. Use it to check the active version. Choose your own word. | `Quokka` |

## Check the active version

1. Start a new chat.
2. Send only your check word (`{{CHECK_WORD}}`).
3. Make sure that the reply has the same version as the title line of `claude-instructions.md`.

If the reply is different, the agent uses an old version or does not use the instructions.

## Change the instructions

1. Edit `claude-instructions.md`.
2. Set the new version number in the title line.
3. Set the same version number in the check word reply.
4. Add an entry to `CHANGELOG.md`.
5. Commit the change.
6. Add the tag `vX.Y.Z` to the commit.
7. Copy the changes into your private file. Then paste it into the settings again.

## Version scheme

This repository uses [Semantic Versioning 2.0.0](https://semver.org/).

| Part | Increase when you |
|------|-------------------|
| MAJOR | Remove a rule, make a rule less strict, or change the meaning of a rule. |
| MINOR | Add a rule or make a rule stricter. |
| PATCH | Correct wording, spelling, or format. The meaning does not change. |

## Tests

There are no automatic tests. Use the check word procedure to verify the active version.

## License

MIT. See `LICENSE`.

## AI disclosure

This content was generated with AI support (Claude, Anthropic) and subsequently checked and, where necessary, revised by a human.
All AI output is a draft. Examine it before use.
