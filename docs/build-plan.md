# 제작 계획

`CONTEXT.md` 가 "무엇을·왜"라면 이 문서는 "어떤 순서로"다.

## 0단계 — 선행 확인 (코드 작성 전)

둘 다 통과해야 착수 의미가 있다. **막히면 여기서 멈추고 사용자에게 보고한다.**

| 확인 | 방법 | 막히면 |
|---|---|---|
| 조직의 채널 기능 허용 | claude.ai → Admin settings → Claude Code → Channels 에서 `channelsEnabled` | Owner 승인 요청. 개인 Pro/Max 는 해당 없음 |
| Slack 앱 **내부(internal)** 등록 가능 여부 | 워크스페이스 관리자에게 확인 | 배포형 앱이면 `conversations.history` 가 분당 1회·15건으로 죽는다 (`CONTEXT.md` §2) |

## 1단계 — Slack 앱 등록

api.slack.com/apps → From scratch → **워크스페이스 내부 앱**으로.

- **Socket Mode 켜기** → 앱 레벨 토큰 `xapp-` 생성, 스코프 `connections:write`
- **Bot Token Scopes** (`CONTEXT.md` §5 매핑표 전량):
  `app_mentions:read`, `channels:history`, `channels:read`, `chat:write`,
  `files:read`, `files:write`, `groups:history`, `groups:read`,
  `im:history`, `im:read`, `im:write`, `mpim:history`, `mpim:read`,
  `reactions:write`, `users:read`
- **Event Subscriptions** → `message.im`, `message.channels`, `message.groups`, `message.mpim`, `app_mention`
- **Interactivity** 켜기 (권한 중계 Block Kit 버튼용)
- 설치 → 봇 토큰 `xoxb-` 확보

## 2단계 — Discord 플러그인 포팅

원본: `anthropics/claude-plugins-official` → `external_plugins/discord/`

```
claude-channel-slack/
├── .claude-plugin/plugin.json
├── .mcp.json                 # bun run --cwd ${CLAUDE_PLUGIN_ROOT} start
├── package.json              # start: bun install --no-summary && bun server.ts
├── server.ts                 # 본체 (~900줄)
├── skills/
│   ├── configure/SKILL.md    # /slack:configure <token>
│   └── access/SKILL.md       # /slack:access ...
└── README.md
```

**그대로 옮기는 것** — 이 코드는 검증된 방어다. 재설계하지 않는다.

- `gate()` — 인바운드 접근 판정
- 페어링 (6-hex, TTL 1h, 응답 2회 제한, 대기 3건 제한, `approved/<senderId>` 폴링)
- `access.json` 읽기·쓰기 (0600/0700, tmp+rename, 매 메시지 재읽기, 손상 시 옆으로 치움)
- `assertSendable` — 상태 디렉토리 파일 첨부 거부
- 아웃바운드 게이트(`fetchAllowedChannel`) — 툴 대상 채팅 검증
- 살균 — 파일명 `[\[\]\r\n;]` → `_`, 이력 본문 `\n` → `⏎`
- 첨부 메타데이터는 `meta` 에만
- 인젝션 경고문 (스킬 설명 내)
- `stdin` end/close → 종료, SIGTERM/SIGINT 처리
- `SLACK_ACCESS_MODE=static`, `SLACK_STATE_DIR`

**바꾸는 것**

| Discord | Slack |
|---|---|
| `discord.js` 게이트웨이 | `@slack/socket-mode` + `@slack/web-api` |
| `textChunkLimit: 2000` | `4000` |
| reply-reference 스레딩 | `thread_ts` |
| `sendTyping()` | **제거** (Slack 봇 타이핑 API 없음) |
| 부모 채널 id 게이팅 | 스레드는 `thread_ts` 있는 메시지 → `channel` 로 게이팅, 응답은 `thread_ts` 로 |
| 토큰 1개 | **2개** (`SLACK_APP_TOKEN` + `SLACK_BOT_TOKEN`) |

**추가로 다뤄야 하는 것**

- 봇 자신의 메시지 무시 — `event.bot_id` 있으면 스킵 (에코 루프 방지)
- `message_changed` / `message_deleted` 서브타입 스킵
- **Socket Mode 이벤트 3초 내 ack** — 처리 전에 먼저 ack, 그다음 작업
- `chat.postMessage` 채널당 초당 1건 → 청킹 전송 시 페이싱
- `ts` 가 `.` 을 포함 → `meta` 키가 아니라 값으로만

## 3단계 — 툴 5종

Discord 와 동일 시그니처. 전부 아웃바운드 게이트를 먼저 통과한다.

| 툴 | Slack API |
|---|---|
| `reply` | `chat.postMessage` (+`files.getUploadURLExternal`/`completeUploadExternal`) |
| `react` | `reactions.add` |
| `edit_message` | `chat.update` |
| `fetch_messages` | `conversations.history` / `conversations.replies` |
| `download_attachment` | `files.info` + `Authorization: Bearer` 로 `url_private` GET |

## 4단계 — 권한 중계

- `capabilities.experimental['claude/channel/permission'] = {}`
- 인바운드 `notifications/claude/channel/permission_request` → **`allowFrom` 사용자에게 DM**. 채널로 보내지 않는다
- Block Kit `actions` 블록에 Allow / Deny 버튼 → `block_actions` 페이로드 수신
- 텍스트 폴백 `yes <request_id>` / `no <request_id>` 유지
- 판정 → `notifications/claude/channel/permission` `{request_id, behavior}`

## 5단계 — 검증

기존 스파이크(`agent-channel-mesh/spike/channel.ts`)로 프로토콜은 이미 4/4 검증됐다. 여기서는 Slack 연동만 확인한다.

```
cl-mzc --dangerously-load-development-channels server:slack
```

1. 미지 사용자 DM → 페어링 코드 발급, 세션에 주입 안 됨
2. `/slack:access pair <code>` → 승인, 이후 DM 이 주입됨
3. 채널에서 멘션 없이 발화 → 무시 / 멘션하면 주입
4. `reply` 로 텍스트·파일 응답
5. 허용되지 않은 채널 id 를 `reply` 대상으로 → **거부되어야 한다**
6. 권한 프롬프트 → DM 버튼으로 승인
7. 4000자 초과 응답 → 청킹 + 페이싱

## 6단계 — 팀 배포

- 관리자 설정 `allowedChannelPlugins` 에 등록 → 팀원은 `--channels` 로 사용 (`--dangerously-load-development-channels` 불필요)
- `SLACK_ACCESS_MODE=static` + 중앙 관리 `access.json` 배포
- **Socket Mode 동시 연결 10개 한계** — 앱 하나로 개발자 ~10명. 초과 시 앱을 나눠야 하고 관리자 승인이 배가된다

## 완료 기준

- [ ] 0단계 두 확인 통과
- [ ] 5단계 검증 7항목 전부 통과, 특히 **5번(아웃바운드 거부)**
- [ ] `CONTEXT.md` §4 보안 5항목이 코드에 실재
- [ ] 기본값 `dmPolicy: "pairing"`, 그룹 `requireMention: true`
- [ ] 토큰이 레포에 없다 (`.env` 는 `~/.claude/channels/slack/`, 0600)
