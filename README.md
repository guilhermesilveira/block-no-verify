# block-no-verify

A ~50-line bash hook that blocks AI coding agents from bypassing your git hooks. Works with **Claude Code** and **Codex CLI**. Zero runtime dependencies — just `bash`, `grep`, `sed`.

## Install

Ask your agent:

> Install this plugin: https://github.com/guilhermesilveira/block-no-verify

The agent will follow the steps below.

---

## What it blocks

| Pattern | Example |
|---|---|
| `--no-verify` flag | `git commit --no-verify -m x` |
| Short `-n` flag | `git commit -n -m x`, `git commit -an -m x` |
| `core.hooksPath` redirect to void | `git -c core.hooksPath=/dev/null commit` |
| Same, via env var | `GIT_CONFIG_PARAMETERS='core.hooksPath=/dev/null' git commit` |

Covered subcommands: `commit`, `push`, `merge`, `cherry-pick`, `rebase`, `am`, `revert`.

Not blocked (deliberately): `git -c core.hooksPath=.githooks` (legitimate alt-hooks dir), `git log -n 5` (`-n` on a non-hook subcommand), `echo --no-verify` (substring outside git).

## The block message

When triggered, the agent sees on stderr:

```
block-no-verify: refusing 'git ... --no-verify' (or -n).

Don't try to skip tests and validations. This is a shared responsibility
repository. Even if someone else skipped, it's your turn to fix it.
```

Exit 0 = allow, exit 2 = block (Claude Code / Codex hook protocol).

## License

MIT.

---

## Installation steps (for the agent)

Follow these in order. They are idempotent — running twice is safe.

### Step 1 — Install the hook script

```bash
mkdir -p ~/.local/bin
curl -fsSL https://raw.githubusercontent.com/guilhermesilveira/block-no-verify/main/block-no-verify -o ~/.local/bin/block-no-verify
chmod +x ~/.local/bin/block-no-verify
```

If `~/.local/bin` is not on the user's `$PATH`, tell them to add it.

### Step 2 — Register with Claude Code

Edit `~/.claude/settings.json` (create if missing, starting from `{}`). Add a `PreToolUse` hook with matcher `"Bash"` that runs `~/.local/bin/block-no-verify`.

**Non-destructive merge rules:**
- Preserve any other top-level keys (e.g. `permissions`, `model`).
- Preserve other entries in `hooks.PreToolUse` and other matchers.
- If a `PreToolUse` block with matcher `"Bash"` already exists, append our hook entry to its `hooks` array — don't replace.
- If a hook entry whose `command` ends in `block-no-verify` already exists, do nothing (idempotent).

Target shape (minimal):

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "/Users/<user>/.local/bin/block-no-verify", "timeout": 5 }
        ]
      }
    ]
  }
}
```

Use the absolute path (`$HOME/.local/bin/block-no-verify`), not `~`.

### Step 3 — Register with Codex CLI (skip if user doesn't use Codex)

**3a.** Enable the hooks feature flag in `~/.codex/config.toml` (create if missing):

```toml
[features]
codex_hooks = true
```

If `[features]` already exists, add `codex_hooks = true` under it. If `codex_hooks = true` is already set, do nothing.

**3b.** Edit `~/.codex/hooks.json` (create if missing) with the same merge rules as Step 2, but matcher is `"^Bash$"` (Codex uses regex):

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "^Bash$",
        "hooks": [
          { "type": "command", "command": "/Users/<user>/.local/bin/block-no-verify", "timeout": 5 }
        ]
      }
    ]
  }
}
```

### Step 4 — Smoke test

```bash
echo '{"tool_input":{"command":"git commit --no-verify -m x"}}' | ~/.local/bin/block-no-verify
echo "exit: $?"
```

Expected: prints the block message on stderr, exits **2**.

```bash
echo '{"tool_input":{"command":"git commit -m x"}}' | ~/.local/bin/block-no-verify
echo "exit: $?"
```

Expected: silent, exits **0**.

### Step 5 — Tell the user

Tell them to restart Claude Code / Codex to pick up the new hook config.

---

## Honest caveat for Codex

Codex's `PreToolUse` reliably fires only for the `Bash` tool today. It does *not* fire for `apply_patch` or MCP tool calls (tracked in openai/codex#18491, #20204). For `--no-verify` and `core.hooksPath` bypasses that's fine — they only happen via shell. If Codex ever ships a `Git` MCP write tool calling libgit2 directly, this hook won't see it.

## Uninstall

```bash
rm ~/.local/bin/block-no-verify
```

Then remove the `block-no-verify` entry from `~/.claude/settings.json` and `~/.codex/hooks.json` (one entry each).
