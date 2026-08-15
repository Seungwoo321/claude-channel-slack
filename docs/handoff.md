# 인계 문서 — 회사 세션 → 개인 세션

이 문서는 회사 config(`~/.claude-mzc`) 세션에서 진행한 작업을 개인 config(`~/.claude`) 세션이
이어받기 위한 것이다. `claude-channel-slack` 은 개인 오픈소스 프로젝트이므로 이후 작업·커밋·공개는
개인 신원(`Seungwoo321`)으로 진행한다.

## 무엇을 만드는가

공식 Discord 채널 플러그인(`anthropics/claude-plugins-official` → `external_plugins/discord`)을
Slack 으로 **1:1 포팅**한 Claude Code 채널 플러그인. 기능 대등이 목표이고 재설계는 하지 않는다.
검증된 보안 방어(gate / 페어링 / access.json / assertSendable / 아웃바운드 게이트 / 살균 / 인젝션
경고문)를 그대로 이식하고, 플랫폼 차이만 치환한다.

- 배경·조사·API 매핑·보안 요건 → [`CONTEXT.md`](../CONTEXT.md)
- 단계별 계획·완료 기준 → [`docs/build-plan.md`](./build-plan.md)
- 사용자 관점 설명 → [`README.md`](../README.md)

## 현재 상태

코드는 완성돼 있고 **커밋되지 않았다**(전부 untracked). `git init` 만 된 상태.

| 항목 | 상태 |
|---|---|
| `server.ts` (1,190줄) | 완성 — 툴 5종, 권한 중계, 게이트·페어링 계층 |
| `.claude-plugin/plugin.json` · `.mcp.json` · `package.json` · `tsconfig.json` | 완성 |
| `skills/configure/SKILL.md` · `skills/access/SKILL.md` | 완성 |
| `LICENSE`(Apache-2.0) · `NOTICE`(파생 고지) · `.gitignore` · `.npmrc` | 완성 |
| `README.md` | 완성 (185줄) |
| `bunx tsc --noEmit` | 에러 0 — M-1·M-2 수정 후 재확인함 |
| 토큰 부재 스모크 | **미검증** — exit 1 확인은 M-1·M-2 수정 전 값이다 |
| 독립 검증 (생산자≠검증자) | 완료 — BLOCKER 0 / MAJOR 2(수정함) / MINOR 7(후속). 아래 절 참조 |
| 실기기 Slack 검증 | **미실시** — 아래 "남은 일" 참조 |

`.gitignore` 에 `.env` 가 있어 토큰이 레포에 들어갈 위험은 없다. 토큰은
`~/.claude/channels/slack/.env` (chmod 600) 에 둔다.

## SDI 작업관리 상태

같은 머신의 SDI daemon 을 공유하므로 개인 세션에서도 그대로 보인다.

| 엔티티 | ID |
|---|---|
| 프로젝트 | `PROJ-01KZYXDN4CHJ6581G0VY06XKNX` (CCS) |
| 플랜 | `PLAN-01KZYXH5Y5G2FW7XD6ADBMBQWC` — CCS-1, active |
| 라운드 | `ROUND-01KZYXNPN81VA0J87Q0C78B8QY` — R1, active, forward-only |

- 요구사항 7건 (REQ-1 내부앱 전제 ~ REQ-7 채널 프로토콜)
- 시나리오 15건 전량 `confirmed` (SCN-1 페어링 발급 ~ SCN-14 페어링 상한, SCN-15 기동·토큰부재)
- 결정 3건 — DEC-1 SDI 채택·run-gate 생략 / DEC-2 1:1 포팅 원칙 / DEC-3 아래 참조
- 태스크 5건 — TASK-2·3·4·5 `done`(시나리오별 `passing@server.ts:줄범위` 증거), **TASK-1 `in_progress`**

### TASK-1 이 in_progress 인 이유 (DEC-3)

`TASK-01KZYXPNNPGEMDP79P125ACQV5` 는 requirement 만 연결된 채 생성돼 `parent_scenario_ids` 가
비어 있다. `sdi task complete` 는 parent scenario 당 1건의 evidence 를 요구하므로 done 전환이
불가능하다. 조사 결과 **사후 연결 경로가 존재하지 않는다**:

- `sdi task create --scenario` 는 생성 시점 전용
- `sdi task relate` 는 task↔task 관계 전용 (scenario 연결 아님)
- MCP `update_task_evidence` 도 동일하게 400
- 데몬 REST `/tasks/<id>` — GET 200, PATCH·PUT 모두 405

대체 태스크 생성(원본 cancel)은 실제로 완료한 일을 `cancelled` 로 기록하게 되어 이력이 사실과
어긋나므로 채택하지 않았다. export/import 주입은 게이트 우회에 준해 배제했다.
`SCN-01M01JK6E7SE6E2S9CM5Z5AF82`(SCN-15)는 confirmed 로 만들어 뒀으나 위 제약으로 **미연결**이다.

→ 실기기 검증 후 라운드 정리 시점에 함께 처리한다. "기존 태스크에 parent scenario 연결" 경로가
없다는 점은 `scenario-driven/sdi-plugin` 에 개선 이슈로 낼 후보다.

### 라운드 verdict 의 성격

R1 에는 시나리오 14건이 `passing` 으로 기록돼 있다. 그 증거는 **정적 코드 대조**(`server.ts:줄범위`)이고
런타임 검증이 아니다 — 실기기 Slack 검증 7항목은 미실시이며, 그 결과는 별도로 반영한다.

증거 앵커는 M-1·M-2 보안수정으로 밀린 뒤 현재 줄번호로 재기록됐다(DEC-4). SCN-15 만 미기록이며,
이는 DEC-3 의 미연결 제약과 같은 원인이다.

**앵커를 조회할 때는 `sdi round results` 를 본다.** `sdi task list` 의 `evidence_ref` 는 완료 선언
시점(1,123줄 스냅샷)의 불변 기록이라 현재 파일과 어긋나 있고, SDI 에 완료된 태스크의 evidence 를
갱신하는 경로가 없어 정정할 수 없다 — `sdi task` 에 reopen 계열 전이가 없고 데몬이
`INVALID_TRANSITION: task done -> done` 으로 거부한다(DEC-5). DEC-3 과 함께
`scenario-driven/sdi-plugin` 개선 이슈 후보다.

## 독립 검증 결과

독립 검증자가 원본 901줄 ↔ 포팅본 1,123줄 전량을 대조했다(원본은
`~/.claude/plugins/marketplaces/claude-plugins-official/external_plugins/discord/`).
`@slack/socket-mode@2.0.7` 의 이벤트 emit 경로와 `@slack/web-api@7.19.0` 의 타입까지 실검증했다.

**BLOCKER 없음.** CONTEXT.md §4 보안 5항목이 전부 코드에 실재하고, 원본 계약을 위반하거나 약화시킨
방어는 없다. 코드로 검증 가능한 build-plan 완료 기준(보안 5항목·기본값·토큰 미포함)은 전부 충족.

### MAJOR 2건 — 수정함

- **M-1 `server.ts:494` — `url_private` 인증 GET 에 호스트 검증·리다이렉트 제어 없음 (봇 토큰 유출)**
  Node/Bun `fetch` 는 기본 `redirect:'follow'` 이고 브라우저와 달리 크로스-오리진 리다이렉트에서
  `Authorization` 헤더를 제거하지 않는다. `url_private` 가 외부로 302 되면 `Bearer xoxb-…` 가 그대로
  전달된다. 원본 Discord(`server.ts:422`)는 `fetch(att.url)` 로 인증 헤더를 안 붙여 이 위험이 구조적으로
  없었다 — **포팅 고유 결함**. → 호스트 allowlist + 리다이렉트 제어로 수정.
- **M-2 `server.ts:282-300, 1003` — dedupe 캐시 축출로 중복 주입**
  `seenEvents` cap 500 은 프로세스 메모리. Slack 이 ack 미확인으로 재전송했을 때 그 사이 500건이
  넘게 흘렀으면 키가 축출돼 dedupe 를 통과 → 같은 메시지가 세션에 2회 주입 → 중복 작업(같은 커밋·배포
  2회). 원본엔 dedupe 자체가 없다(게이트웨이가 중복을 안 보냄) — 포팅에서 새로 만든 코드이고 500은
  근거 없는 임의값이었다. → 시간 윈도우 기반으로 수정.

### MINOR 7건 — 미수정 (후속 과제)

- **m-1 `server.ts:1043`** — Allow/Deny 클릭 시 "See more" 확장 본문이 사라진다. 권한 메시지는 `blocks`
  로 렌더되므로 `body.message.text` 는 짧은 fallback 뿐. 원본(801행)은 `interaction.message.content` 로
  보존된다. → `pendingPermissions` 에서 본문을 다시 읽어 복원하면 된다. UX 손실, 보안 영향 없음.
- **m-2 `server.ts:1019`** — 확장 본문 2,900자 절단(Slack section block 3,000자 한도 대응으로 타당)인데
  전체를 볼 경로가 없어, 잘린 `input_preview` 로 권한을 판단하게 된다.
- **m-3** — 원본 `client.on('error', …)`(740-742) 대응물이 없다. Socket Mode 런타임 오류가
  `unhandledRejection`(66행)으로만 잡혀 출처 식별이 어렵다.
- **m-4 `docs/build-plan.md:82`·`CONTEXT.md:133`** — `files.getUploadURLExternal` +
  `completeUploadExternal` 로 적혀 있으나 구현은 `web.filesUploadV2`(850행). SDK 가 내부적으로 그 둘을
  호출하는 래퍼라 **동작은 동일**, 문서 표기만 stale.
- **m-5 `docs/build-plan.md:86`** — `files.info` + 인증 GET 으로 적혀 있으나 구현은
  `conversations.replies` 로 메시지를 받아 `msg.files[].url_private` 를 직접 쓴다(915-924행). 호출 수가
  적어 구현이 더 낫고, 문서가 뒤처진 것이다.
- **m-6 `README.md:148`** — "Returns the sent message ts(s)" 인데 `filesUploadV2` 결과 ts 는 `sentIds`
  에 안 담긴다(841-866행). 텍스트 청크 ts 만 반환된다.
- **m-7 `server.ts:970, 1057`** — `void ack().catch(() => {})` 로 ack 전송 실패가 묻힌다. 3초 규약 자체는
  지켜지므로 기능 결함이 아니라 관측성 문제.

### 확인된 것 (문제 없음)

- **3초 ack 선행** — `void ack()` 가 events(1057)·interactive(970) 모두 **모든 await 앞**에 있다.
- **`file_share` 봇 자기주입 구멍 없음** — `event.bot_id`(1061) + `event.user === botUserId`(1062) 두 겹.
  `botUserId` 는 `auth.test()` 완료 후 `socket.start()` 이므로 부팅 경합도 없다.
- **페이싱** — 청크 간 `sleep(1000)`(833), 파일 업로드 앞에도(848). 실제 적용됨.
- **`ts` 는 meta 값으로만** — 키는 전부 `[A-Za-z0-9_]`.
- **원본 로직 보존** — `gate()` 판정 순서, 페어링 전 파라미터, access.json 처리,
  `PERMISSION_REPLY_RE`(문자 단위 동일), static 강등, 수명 처리, `isMentioned`, `chunk()`(문자 단위 동일)
  전부 원본과 일치. `recentSentIds` 키를 `${channel}:${ts}` 로 바꾼 것과 `fetch_messages` 의 `thread_ts`
  추가는 Slack 플랫폼 사실을 반영한 정당한 적응이며 방어를 약화시키지 않는다.
- **스킬·메타파일 정합** — 명령·상태 키·툴 시그니처가 코드와 일치. SDK 이벤트명·타입도 실검증됨.

**런타임 7항목은 검증 범위 밖이다** — 실제 Slack 워크스페이스 연결이 필요하다.

## 남은 일

### 1. 실기기 Slack 검증 (사용자 영역 — 토큰 필요)

선행: Slack 워크스페이스에 **내부(internal) 앱** 등록. 배포형 앱은 `conversations.history` 가
분당 1회·15건으로 제한된다(2025-05-29 이후). 팀/엔터프라이즈 Claude 플랜이면 Owner 가 Channels 를
켜야 한다(개인 Pro/Max 는 해당 없음). 앱 설정 절차는 `README.md` Quick Setup 1~3 단계(매니페스트 + 토큰 2개).

기동 명령은 `README.md` Quick Setup 5 단계를 따른다(`claude --channels plugin:slack@claude-channel-slack`).

`docs/build-plan.md` 5단계 7항목:

1. 미지 사용자 DM → 페어링 코드 발급, 세션에 주입 안 됨
2. `/slack:access pair <code>` → 승인, 이후 DM 이 주입됨
3. 채널에서 멘션 없이 발화 → 무시 / 멘션하면 주입
4. `reply` 로 텍스트·파일 응답
5. **허용되지 않은 채널 id 를 `reply` 대상으로 → 거부되어야 한다** (가장 중요)
6. 권한 프롬프트 → DM 버튼으로 승인
7. 4000자 초과 응답 → 청킹 + 페이싱

### 2. 커밋 · GitHub 공개

- 커밋 author 가 개인 메일인지 확인한다 (레포 로컬 `user.email`). 회사 메일이 박히면 안 된다.
- `gh` API 를 쓸 때는 `gh auth switch --user Seungwoo321` 로 신원을 맞춘다.
- run-gate 는 **사용자 지시로 생략**됐다 (DEC-1).
- 개인 프로젝트이므로 `/airpilot:commit`·`/push-plugin:push` 는 쓰지 않는다 (일반 git).

### 3. 선택 사항

`docs/build-plan.md` 7단계-6 — `slackapi/slack-mcp-plugin#22` 이슈에 의견 남기기. 사용자 결정 영역.

## 주의할 것

- **D21 위임 게이트**: SDI 가 활성인 세션에서는 메인 세션이 뮤테이션 Bash·Write 를 실행할 수 없다.
  파일 수정·git 명령은 서브에이전트로 위임하거나 사용자가 직접 실행한다. `sdi bypass` 우회는 금지.
- **토큰을 레포에 넣지 않는다.** `.env` 는 `~/.claude/channels/slack/` 에 chmod 600.
- 포팅 원칙은 재설계 금지(DEC-2). 원본 방어 로직을 임의로 "개선"하지 않는다.
