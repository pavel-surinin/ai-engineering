# Saving tokens in Claude Code

Everything read or printed is resent on every later turn, and every enabled tool and skill takes up context. These settings and rules reduce both. No savings have been measured here, so treat them as practices, not benchmarks.

## 1. Agent rules

Add to `AGENTS.md` (with `@AGENTS.md` in `CLAUDE.md`):

```md
## Keep context small

Everything read or printed is resent on every later turn. These are defaults: accuracy comes first, so read more whenever you need it.

- **Read in full a file you are going to change substantially.** For a file you only consult, search first, then read the relevant range. Search for other call sites and existing helpers before adding code.
- **Limit long output, not evidence.** On a failure, or when output is cut off or saved to a file, read the parts you need before acting on it.
- **Large JSON and schemas:** print the keys first, then the parts you need.
- **Cut long lines when searching docs.** Markdown paragraphs are single lines: `grep -n … | cut -c1-200`.
- **Do not chain unrelated commands** into one output.
- **Edit files with the Edit tool.** When a script is really needed, write it with `cat >` (never `cat >>`) into the session's scratch folder, not `$TMPDIR`: a leftover file of the same name there can run old edits.
```

## 2. Quiet checks

Give the agent one command that prints one line per step, and the log tail only on failure.

```sh
#!/bin/sh
# scripts/check.sh
cd "$(dirname "$0")/.." || exit 1
log=$(mktemp)
step() { name=$1; shift; if "$@" >"$log" 2>&1; then echo "ok   $name"; else echo "FAIL $name"; tail -40 "$log"; rm -f "$log"; exit 1; fi; }
step typecheck npm run typecheck
step build npm run build
rm -f "$log"
```

Then tell the agent about it in `AGENTS.md`:

```md
- **After every change run `npm run check`.** It prints one `ok`/`FAIL` line per step and only the tail of the log on failure. Do not read build output otherwise, and do not re-run steps separately to inspect logs.
- Run tests as `npm test 2>&1 | tail -5`, and look further only at a failing test's output.
- To commit, chain check, test and commit. `pipefail` is required: without it `tail` hides a failing test run.
  `set -o pipefail; npm run check && npm test 2>&1 | tail -5 && git commit -m "<message>"`
```

## 3. Quiet hooks

Hook output can reach the context, so filter out the "nothing happened" line. In `.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write|MultiEdit|Bash",
        "hooks": [
          {
            "type": "command",
            "command": "node \"$CLAUDE_PROJECT_DIR/scripts/sync.mjs\" | grep -v ' 0 updated, 0 failed' || true",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

The `|| true` also hides the script's own failures, so the script must report them in its output.

## 4. Turn off what the project does not use

In `.claude/settings.local.json` (or `settings.json` to share it with the team):

```json
{
  "permissions": {
    "deny": ["Artifact", "mcp__<server-name>"]
  },
  "skillOverrides": {
    "<skill-name>": "off"
  },
  "enabledPlugins": {
    "<plugin>@<marketplace>": false
  },
  "enabledMcpjsonServers": []
}
```

- A bare tool or MCP server name in `deny` [removes it from Claude's context](https://code.claude.com/docs/en/permissions). A scoped rule such as `Bash(rm *)` only blocks matching calls.
- `skillOverrides` [does not affect skills from marketplace plugins](https://code.claude.com/docs/en/skills); manage those with `/plugin`.
- Check the result in a new session with `/context`. Entries for some app-provided skills and MCP server instructions can remain.

A personal skill you rarely use can also be moved from `~/.claude/skills/` to a folder Claude does not load, such as `~/.claude/skills-disabled/`.

## 5. Compact earlier

In `~/.claude/settings.json`, so a long session is summarised before it grows very large:

```json
{
  "modelSettings": {
    "claude-sonnet-5-6": {
      "autoCompactWindow": 300000
    }
  }
}
```
