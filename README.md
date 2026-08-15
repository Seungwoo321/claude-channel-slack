# claude-channel-slack

Connect a Slack bot to your Claude Code with an MCP server — a **channel
plugin** on par with the official Telegram / Discord / iMessage channel
plugins.

DM the bot or mention it in a channel, and the message is injected into your
running Claude Code session. Claude replies on Slack, uploads files, adds
reactions, and relays permission prompts — so you don't have to keep
switching between the terminal and Slack.

**This is a single-user remote control, not a workspace assistant.** The bot
relays to *your* Claude Code session on *your* machine — anything it does
runs with your files and your permissions. Default DM policy is `pairing`;
lock it to yourself with `allowlist` once you're paired. Teammates who want
their own assistant need their own Slack app, not access to yours.

Ported 1:1 from the official Discord channel plugin
([anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official),
Apache-2.0 — see [NOTICE](./NOTICE)). The access-control layer (pairing,
allowlists, outbound gate) is kept intact; only the platform calls are
swapped.

## Prerequisites

- [Bun](https://bun.sh) — the MCP server runs on Bun. Install with
  `curl -fsSL https://bun.sh/install | bash`.
- **Register the Slack app as an internal (workspace) app.** Since
  2025-05-29, non-Marketplace distributed apps get `conversations.history`
  rate-limited to 1 request/min · 15 messages — and Socket Mode apps can't
  be listed on the Marketplace. Internal apps keep the original limits.
- On Team/Enterprise Claude plans, an Owner must enable Channels
  (claude.ai → Admin settings → Claude Code → Channels). Personal Pro/Max
  plans are unaffected.

## Quick Setup

> Default pairing flow for a single-user DM bot.

**1. Create the app from the manifest.**

Go to [api.slack.com/apps](https://api.slack.com/apps) → **Create New App**
→ **From a manifest** → pick your workspace → paste
[`docs/slack-app-manifest.yaml`](./docs/slack-app-manifest.yaml) → **Create**.

That grants the 15 bot scopes and 5 bot events the server calls, and turns
on Socket Mode and interactivity. Create it in your own workspace as an
internal app — see prerequisites.

<details>
<summary>Clicking through it by hand instead</summary>

**Socket Mode** → toggle on.

**OAuth & Permissions** → **Bot Token Scopes**:

`app_mentions:read`, `channels:history`, `channels:read`, `chat:write`,
`files:read`, `files:write`, `groups:history`, `groups:read`,
`im:history`, `im:read`, `im:write`, `mpim:history`, `mpim:read`,
`reactions:write`, `users:read`

**Event Subscriptions** → toggle on → **Subscribe to bot events**:
`message.im`, `message.channels`, `message.groups`, `message.mpim`,
`app_mention`.

**Interactivity & Shortcuts** → toggle on (permission-prompt buttons).

</details>

**2. Generate the app-level token.**

**Socket Mode** → **Generate an app-level token** with the
`connections:write` scope — this is your `xapp-` token.

**3. Install to the workspace.**

**Install App** → authorize. Copy the **Bot User OAuth Token** — this is
your `xoxb-` token.

**4. Install the plugin and save the tokens.**

In a Claude Code session:

```
/plugin marketplace add Seungwoo321/claude-channel-slack
/plugin install slack@claude-channel-slack
/slack:configure xapp-...
/slack:configure xoxb-...
```

Writes both tokens to `~/.claude/channels/slack/.env` (chmod 600). You can
also write that file by hand, or set the variables in your shell
environment — shell takes precedence.

> To run multiple bots on one machine (different tokens, separate
> allowlists), point `SLACK_STATE_DIR` at a different directory per
> instance.

**5. Relaunch with the channel flag.**

The server won't connect without this — exit your session and start a new
one:

```sh
claude --channels plugin:slack@claude-channel-slack
```

> Channel plugins outside the official marketplace need
> `--dangerously-load-development-channels`; team admins can allowlist via
> `allowedChannelPlugins` instead.

**6. Pair.**

With Claude Code running from the previous step, DM your bot on Slack — it
replies with a pairing code. In your Claude Code session:

```
/slack:access pair <code>
```

Your next DM reaches the assistant.

**7. Lock it down.**

Pairing is for capturing IDs. Once you're in, switch to `allowlist` so
strangers don't get pairing-code replies:

```
/slack:access policy allowlist
```

## Access control

All state lives in `~/.claude/channels/slack/access.json`, managed by the
`/slack:access` skill. The server re-reads it on every inbound message —
changes take effect without a restart.

| Command | Effect |
| --- | --- |
| `/slack:access` | Print current state: policy, allowlist, pending pairings, enabled channels. |
| `/slack:access pair a4f91c` | Approve a pairing code. |
| `/slack:access deny a4f91c` | Discard a pending code. |
| `/slack:access allow U0123ABCD` | Add a Slack member ID directly. |
| `/slack:access remove U0123ABCD` | Remove from the allowlist. |
| `/slack:access policy allowlist` | Set `dmPolicy`: `pairing`, `allowlist`, `disabled`. |
| `/slack:access group add C0123ABCD` | Enable a channel. Flags: `--no-mention`, `--allow id1,id2`. |
| `/slack:access group rm C0123ABCD` | Disable a channel. |
| `/slack:access set ackReaction eyes` | Set a config key: `ackReaction`, `replyToMode`, `textChunkLimit`, `chunkMode`, `mentionPatterns`. |

IDs: members are `U…`/`W…` (profile → ⋮ → Copy member ID), channels are
`C…`/`G…`, DM conversations are `D…`. Default DM policy is `pairing`;
channels are opt-in per channel ID with `requireMention: true` by default —
the bot responds only when @mentioned, replied to in a thread it started,
or matched by a `mentionPatterns` regex.

Slack channels can include many people — and Slack Connect can bring in
external-org users. Gating is per **user ID** for DMs and per opt-in
channel for groups; keep `requireMention` on and prefer `--allow` lists in
busy channels.

`SLACK_ACCESS_MODE=static` snapshots access at boot and never writes —
for centrally-managed team deployment (pairing downgrades to allowlist
with a warning).

## Tools exposed to the assistant

| Tool | Purpose |
| --- | --- |
| `reply` | Send to a conversation. Takes `chat_id` + `text`, optionally `reply_to` (message ts) for thread replies and `files` (absolute paths) — max 10 files, 25MB each. Auto-chunks at 4000 chars with 1 msg/sec pacing; files follow the first chunk. Returns the sent message ts(s). |
| `react` | Add an emoji reaction by message ts. Slack emoji **names** without colons (`thumbsup`, `eyes`). |
| `edit_message` | Edit a message the bot previously sent. Useful for "working…" → result progress updates. |
| `fetch_messages` | Pull recent history from a conversation (oldest-first, capped at 100). Pass `thread_ts` to read a thread's replies. Messages with attachments are marked `+Natt`. Slack search needs a user token the bot doesn't have, so this is the only lookback. |
| `download_attachment` | Download all attachments from a message by ts to `~/.claude/channels/slack/inbox/`. Returns file paths + metadata. |

All tools pass through the outbound gate: they can only target
conversations the inbound gate would deliver from.

## Attachments

Attachments are **not** auto-downloaded. The `<channel>` notification lists
each attachment's name, type, and size — the assistant calls
`download_attachment(chat_id, message_id)` when it actually wants the file.
Downloads land in `~/.claude/channels/slack/inbox/`.

## Limits

- **One app = one Claude Code session.** Slack sends each Socket Mode event
  to exactly one open connection and guarantees no distribution pattern, so
  sharing one app's tokens across machines splits messages randomly between
  them. The 10-connection limit is for graceful restarts, load balancing,
  and redundancy — not for serving 10 users. Each person needs their own
  Slack app.
- No bot typing indicator on Slack; the `ackReaction` is the "processing"
  signal.
- If no session is connected, Slack does not buffer events for the closed
  socket — messages sent while Claude Code is down are not injected later
  (use `fetch_messages` to catch up).

## Documents

| Document | Contents |
|---|---|
| [`CONTEXT.md`](./CONTEXT.md) | Research context — baseline vs official plugins, API mapping, security requirements, pitfalls |
| [`docs/slack-app-manifest.yaml`](./docs/slack-app-manifest.yaml) | Slack app manifest — scopes, bot events, Socket Mode, interactivity |
| [`docs/build-plan.md`](./docs/build-plan.md) | Build plan — stages, file layout, done criteria |

## License

Apache-2.0. Portions derived from anthropics/claude-plugins-official
(Discord channel plugin), Copyright Anthropic, PBC — see
[NOTICE](./NOTICE).
