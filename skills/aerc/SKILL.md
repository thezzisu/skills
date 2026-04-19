---
name: aerc
description: >
  Operate the aerc TUI email client interactively via tmux. Use this skill
  whenever the user wants to read, send, reply to, search, archive, or
  delete emails in aerc, open the aerc mail client, compose a new message,
  manage folders/accounts, or do anything involving aerc — even if they
  just say "check my email", "send an email", "open aerc", or "reply to that
  message". Requires the tmux skill.
---

# aerc Skill

aerc is a TUI (terminal-based) email client that requires an interactive TTY.
All interaction happens through tmux: launch aerc in a named session, send
keystrokes, and capture pane output to observe state.

## Session setup

```bash
SESSION=aerc
# Start if not already running
tmux has-session -t "$SESSION" 2>/dev/null || \
  tmux new-session -d -s "$SESSION" -- aerc

# Monitor commands (always print these for the user)
# tmux attach -t "$SESSION"
# tmux capture-pane -p -J -t "$SESSION":0.0 -S -200
```

After starting, wait ~2 s for aerc to initialise before sending commands.

## Capturing the screen

```bash
tmux capture-pane -p -J -t aerc:0.0 -S -100
```

Read the output to understand the current context (message list, viewer,
composer, command bar). Look for the status bar at the bottom and the tab
titles at the top.

## Sending keys

```bash
# Navigation
tmux send-keys -t aerc:0.0 j Enter          # move down one message
tmux send-keys -t aerc:0.0 k Enter          # move up
tmux send-keys -t aerc:0.0 Enter Enter      # open selected message

# Enter aerc command mode (press colon)
tmux send-keys -t aerc:0.0 :               # opens the command bar — DO NOT press Enter yet
# then send the command text + Enter:
tmux send-keys -t aerc:0.0 "reply -q" Enter
```

Always use literal sends (`-l`) for text that might contain special characters:
```bash
tmux send-keys -t aerc:0.0 -l -- ":compose" && \
  tmux send-keys -t aerc:0.0 Enter
```

## Common workflows

### Read email
1. Capture pane — verify you are in the message list.
2. Navigate with `j`/`k` (or `<Down>`/`<Up>`).
3. Press `Enter` to open a message.
4. In the viewer: `<Space>` / `b` to scroll; `q` to close.

### Compose new message
```
:compose
```
aerc opens your `$EDITOR` inside an embedded terminal tab. After editing,
save and quit the editor to reach the review screen, then:
```
:send
```

### Reply
```
:reply -q        (quote original)
:reply -aq       (reply-all, quoted)
```

### Forward
```
:forward
:forward -A      (include all attachments)
```

### Delete message
```
:delete
```

### Archive message
```
:archive flat
:archive year
:archive month
```

### Search / filter
```
:search <terms>
:filter -s <subject-term>
:filter -f <address>
:clear            (clear filter/search)
```

### Change folder
```
:cf INBOX
:cf Sent
:cf <folder-name>
```

### Mark messages
```
:mark -t          (toggle mark on selected)
:mark -a          (mark all)
:unmark -a
```
Marked messages are acted on by `:delete`, `:move`, `:copy`, etc.

### Move / copy
```
:mv <folder>
:cp <folder>
```

### Switch account
```
:switch-account <account-name>
:switch-account -n   (next)
:switch-account -p   (previous)
```

### Quit aerc
```
:quit
```

## Sending arbitrary commands via IPC

If aerc is already running, you can also pass commands directly without
touching the tmux pane:

```bash
aerc ":compose"
aerc "mailto:someone@example.com?subject=Hello"
```

Use this for scripted one-shot actions; use tmux send-keys for multi-step
interactive flows.

## Observing results

After each action, capture the pane and check for:
- Status bar messages (success / error)
- Changes in message list count or selected row
- New tabs (viewer, composer)

```bash
sleep 0.5
tmux capture-pane -p -J -t aerc:0.0 -S -50
```

## Key bindings reference (defaults)

| Context       | Key      | Action                      |
|---------------|----------|-----------------------------|
| Message list  | `j` / `k`| next / prev message         |
| Message list  | `Enter`  | open message                |
| Message list  | `d`      | delete                      |
| Message list  | `r`      | reply                       |
| Message list  | `R`      | reply-all                   |
| Message list  | `f`      | forward                     |
| Message list  | `c`      | compose                     |
| Message list  | `/`      | search                      |
| Message list  | `n`      | next search result          |
| Message viewer| `q`      | close                       |
| Message viewer| `Space`  | scroll down                 |
| Message viewer| `b`      | scroll up                   |
| Composer      | (editor) | edit body in `$EDITOR`      |
| Any           | `:`      | open command bar            |
| Any           | `q`      | quit / close tab            |

## Tips

- aerc is context-sensitive: the same key does different things in the
  message list vs viewer vs composer. Always capture the pane first to
  confirm the active context before sending keys.
- The embedded terminal (`:term`) uses `<c-x>` to enter command mode.
- After `:send`, aerc queues the message; watch the status bar for
  confirmation before closing.
- To reopen a postponed draft: navigate to the postpone folder and use
  `:recall`.
