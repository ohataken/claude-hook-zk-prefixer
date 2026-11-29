# claude-hook-zk-prefixer

my little Claude Code hook for Obsidian.

Reads a Claude Code hook payload from stdin and saves it into an Obsidian vault
as a markdown note, named after the current time — the way Obsidian's
`zk-prefixer` core plugin names the notes it creates.

## installation

available on homebrew tap.

```sh
brew tap ohataken/claude-hook-zk-prefixer https://github.com/ohataken/claude-hook-zk-prefixer
brew trust ohataken/claude-hook-zk-prefixer
brew install claude-hook-zk-prefixer
```

## usage

```sh
OBSIDIAN_VAULT_PATH=/path/to/vault claude-hook-zk-prefixer session_start '%Y-%m-%dT%H%M%S%3f'
```

stdin is parsed as the payload of the given hook event and its fields are
written as YAML frontmatter to `<vault>/<formatted time>.md` at the vault top
level, so Obsidian shows them as note properties.

```markdown
---
session_id: 491fe83a-d410-4d20-a532-4dcb0b3bbd4e
transcript_path: "/path/to/transcript.jsonl"
cwd: "/path/to/project"
claude_config_dir: "/path/to/.claude"
hook_event_name: SessionStart
source: startup
timestamp: 2026-10-26T12:34:56
---
```

`claude_config_dir` is the value of the `CLAUDE_CONFIG_DIR` environment
variable, an empty string if unset. `timestamp` is the time the hook ran.
`session_end` writes `reason` in place of `source`. Any other field in the
payload is left out.

`user_prompt_submit` writes the common fields and `prompt_id` as frontmatter and
the prompt as the note body.

```markdown
---
session_id: 491fe83a-d410-4d20-a532-4dcb0b3bbd4e
transcript_path: "/path/to/transcript.jsonl"
cwd: "/path/to/project"
claude_config_dir: "/path/to/.claude"
hook_event_name: UserPromptSubmit
prompt_id: 0f4b8a3e-6c2d-4e1a-9b7f-2d5c8e1a3b6f
timestamp: 2026-10-26T12:34:56
---

the prompt as typed
```

`stop` writes Claude's last response, `last_assistant_message`, as the note
body in the same way.

### environment variables

| variable | description |
|---|---|
| `OBSIDIAN_VAULT_PATH` | path to the Obsidian vault. required |
| `CLAUDE_CONFIG_DIR` | written as `claude_config_dir` in the frontmatter. optional |

### arguments

| argument | description |
|---|---|
| hook event | `session_start`, `session_end`, `user_prompt_submit` or `stop`, the hook event the payload comes from. required |
| format | note name format. defaults to `%Y%m%d%H%M` |

The format is [chrono](https://docs.rs/chrono/latest/chrono/format/strftime/index.html)
strftime, not the moment.js tokens Obsidian uses. Translate what `zk-prefixer`
has in its settings:

| zk-prefixer | this tool |
|---|---|
| `YYYYMMDDHHmm` | `%Y%m%d%H%M` |
| `YYYY-MM-DDTHHmmss` | `%Y-%m-%dT%H%M%S` |
| `YYYY-MM-DDTHHmmssSSS` | `%Y-%m-%dT%H%M%S%3f` |
| `YYYY-MM-DD` | `%Y-%m-%d` |

A moment.js format passed as is produces a literal file name, so every note
would overwrite the previous one.

A note with the same name is overwritten. `user_prompt_submit` and `stop` fire
on every turn and several sessions can run at once, so use a format down to the
millisecond such as `%Y-%m-%dT%H%M%S%3f`.

### .claude/settings.json examples

#### per session

The light setup. A note is saved when a session starts and when it ends, so
the vault grows by only two notes per session.

```json
{
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "OBSIDIAN_VAULT_PATH=/path/to/vault claude-hook-zk-prefixer session_start '%Y-%m-%dT%H%M%S%3f'"
          }
        ]
      }
    ],
    "SessionEnd": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "OBSIDIAN_VAULT_PATH=/path/to/vault claude-hook-zk-prefixer session_end '%Y-%m-%dT%H%M%S%3f'"
          }
        ]
      }
    ]
  }
}
```

#### per turn

A note is saved for every prompt you submit and every response Claude
finishes, so the vault grows by two notes per turn, far faster than the setup
above.

```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "OBSIDIAN_VAULT_PATH=/path/to/vault claude-hook-zk-prefixer user_prompt_submit '%Y-%m-%dT%H%M%S%3f'"
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "OBSIDIAN_VAULT_PATH=/path/to/vault claude-hook-zk-prefixer stop '%Y-%m-%dT%H%M%S%3f'"
          }
        ]
      }
    ]
  }
}
```

To save both, put all four hooks in the same `hooks` object.
