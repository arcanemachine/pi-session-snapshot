# pi-session-snapshot

<p align="center">
  <img src="https://raw.githubusercontent.com/arcanemachine/pi-session-snapshot/main/logo.jpg" alt="pi-session-snapshot logo" width="250" />
</p>

A [Pi](https://pi.dev) extension to save and restore reusable checkpoints of a session. Save a session once, such as after onboarding Pi to a codebase, and restore it as many times as you like without repeating that context.

> Like this extension? See [my other Pi extensions](https://github.com/arcanemachine/pi-projects).

## Features

- **Save checkpoints:** Keep the current conversation under a short name.
- **Start from them again and again:** Loading one starts a new session. The snapshot and your current session stay untouched.
- **Menu or direct commands:** Manage snapshots from `/snapshot`, or run subcommands directly.
- **Start Pi from a checkpoint:** Launch fresh Pi sessions from any snapshot with `pi --fork`.
- **Optional agent access:** Let the agent save or load snapshots by itself. Both are off by default.

## Installation

```bash
pi install npm:@arcanemachine/pi-session-snapshot
```

Run `/reload` in Pi (or restart it). Requires Pi 0.99.2+.

## Quick start

No settings are needed. In any conversation, save a checkpoint:

```text
/snapshot save baseline
```

This saves the current conversation, without other `/tree` branches, to `~/.pi/agent/pi-session-snapshot/baseline.jsonl`. Restore it anytime:

```text
/snapshot load baseline
```

Pi forks a new normal session in your current working directory and switches to it. The session you were in stays as it is, and `/resume` brings you back to it. The snapshot doesn't change either, so you can load it as often as you like.

## Usage

### Manage snapshots interactively

```text
/snapshot
```

Opens a menu to save, load, list, or delete snapshots. Overwriting or deleting asks for confirmation with **No** selected by default.

### Start Pi from a snapshot

```bash
pi --fork ~/.pi/agent/pi-session-snapshot/baseline.jsonl
```

This uses Pi's own `--fork`, so you can add other flags, such as `--model`.

### Let the agent save or restore snapshots

```text
/snapshot agent save allow
/snapshot agent restore allow
/snapshot agent status
```

The extension provides `snapshot_save` and `snapshot_restore` tools, both denied by default. Permissions set by command last for the current Pi process, not across restarts. Use `reset` to return to your configured defaults.

The agent saves when it is done with its work, and **can replace a snapshot without asking you**. Loading one stops the agent at once and switches you to the new session. There, it can go on with a message that it wrote before.

### Commands

| Command                                                     | Action                                                     |
| ----------------------------------------------------------- | ---------------------------------------------------------- |
| `/snapshot`                                                 | Open the interactive menu                                  |
| `/snapshot save [name] [--force\|-f]`                       | Save the active path (`--force` overwrites without asking) |
| `/snapshot load [name]`                                     | Fork a new session from a snapshot and switch to it        |
| `/snapshot list`                                            | List saved snapshots and their storage directory           |
| `/snapshot delete [name] [--force\|-f]`                     | Delete a snapshot (`--force` skips confirmation)           |
| `/snapshot agent status`                                    | Show current agent tool permissions                        |
| `/snapshot agent [save\|restore\|all] [allow\|deny\|reset]` | Override agent permissions for this Pi process             |

## Configuration

Set persistent agent defaults under `pi-session-snapshot` in `~/.pi/agent/settings.json` (or `<project>/.pi/settings.json` in a trusted project), then `/reload`:

```json
{
  "pi-session-snapshot": {
    "agentSaveToolAllowed": true,
    "agentRestoreToolAllowed": false
  }
}
```

- `agentSaveToolAllowed` (default `false`): Allow the agent to save snapshots.
- `agentRestoreToolAllowed` (default `false`): Allow the agent to restore snapshots.

## Limitations

- **Conversation only:** A snapshot does not save your files or running processes. If the code has changed since, the agent still remembers the old version until it reads it again.
- **Needs a saved session:** With `--no-session`, or before the first message, there is nothing to save.
- **Sensitive data:** Snapshots are saved as plain JSONL files in `~/.pi/agent/pi-session-snapshot/` and can contain prompts and tool output. Protect them like normal session files.
