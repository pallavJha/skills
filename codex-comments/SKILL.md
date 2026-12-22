---
name: codex-comments
description: Have the Codex CLI rewrite the code comments in staged changes or in named files.
argument-hint: [file ...]
disable-model-invocation: true
allowed-tools: Bash(codex exec --sandbox workspace-write --ephemeral *)
---

Codex writes the comments. You only launch it. Never write, judge or reword a comment yourself.

Files named by the user: $ARGUMENTS

Run this command once, with a Bash timeout of 600000 ms. If the user named files, replace `the staged changes (git diff --staged)` with those paths.

```bash
codex exec --sandbox workspace-write --ephemeral 'Follow the instructions in stdin. Scope: the staged changes (git diff --staged)' < "${CLAUDE_SKILL_DIR}/prompt.md"
```

Change nothing else in the command. Codex must read the code cold, so don't add the task, the conversation or an explanation of the code.

If the command fails, don't retry it and don't write the comments yourself.

Reply with Codex's final message or its error, copied exactly, with nothing added.
