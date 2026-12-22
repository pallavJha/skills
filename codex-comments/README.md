# codex-comments

Claude Code skill that has the [Codex CLI](https://developers.openai.com/codex/cli) rewrite code comments. Codex starts a fresh session and sees none of the Claude conversation, so each comment has to make sense to someone reading the code cold.

## Setup

Install Codex and run `codex login`, then link the skill:

```bash
# all projects
ln -s /path/to/skills/codex-comments ~/.claude/skills/codex-comments

# single project
cp -r codex-comments your-project/.claude/skills/codex-comments
```

## Usage

```bash
/codex-comments                # staged changes
/codex-comments src/auth.ts    # specific file
```

It runs only when you type the command. Claude never starts it on its own.

Codex edits the files directly. It is told to change only comments, but nothing enforces that, so stage your changes first and check `git diff` afterwards.

## Rules

`prompt.md` holds the instructions for Codex and a copy of the comment rules from [code-review](../code-review): R1–R8, GO14, JS15–JS18 and JS30. If you change one of those rules there, change it here too.
