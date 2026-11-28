# ai-agent-instructions

Personal instructions for AI agents (Claude). This repository keeps the versions of these instructions.

## Contents

| File | Content |
|------|---------|
| `claude-instructions.md` | The instructions. Copy this text into the agent settings. |
| `CHANGELOG.md` | Changes for each version. Newest at the top. |
| `LICENSE` | MIT license. |

## Setup

1. Open `claude-instructions.md`.
2. Copy all text.
3. Paste the text into the personal preferences in the Claude settings.
4. For Claude Code, save the same text as `~/.claude/CLAUDE.md`.

Do not copy the instructions into other repositories.

## Check the active version

1. Start a new chat.
2. Send only the word `Leuchtturm`.
3. Make sure that the reply has the same version as the title line of `claude-instructions.md`.

If the reply is different, the agent uses an old version or does not use the instructions.

## Change the instructions

1. Edit `claude-instructions.md`.
2. Set the new version number in the title line.
3. Set the same version number in the check word reply.
4. Add an entry to `CHANGELOG.md`.
5. Commit the change.
6. Add the tag `vX.Y.Z` to the commit.
7. Do the setup steps again.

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
