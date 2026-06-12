# DCX 에이전트 시스템 빌드 청사진 — 모델 A

> **이 문서는 무엇인가** — DCX가 합의한 모든 아키텍처 결정을 단계별 실행 지시서로 집약한 것. 위에서 아래로 순서대로 실행하며, 각 Phase는 이전 Phase가 안정화된 후 진행한다.
>
> **다섯 가지 핵심 원칙**
> 1. 빌드 하네스(터미널) 안정화가 먼저, 그다음 서비스, 그다음 Slack 봇 — **한 번에 다 짓지 않는다.**
> 2. 런타임은 Claude Code/Agent SDK에 베팅. Hermes는 *위에 얹는다*, 대체가 아니다.
> 3. 기능의 home은 항상 서비스/API. SKILL.md·Slack·UI는 그걸 부르는 얇은 어댑터.
> 4. 메모리는 두 층 — 행동 규율(CLAUDE.md/git) ≠ 운영 상태(Notion/DB). 절대 섞지 않는다.
> 5. 실패에서 Harness를 쌓는다. 구조를 처음부터 다 짓지 말고, 첫 회전에서 *느낀* 고통을 굳힌다.

---

## 0. 전체 아키텍처 한눈에

```
┌───────────────────────── Phase 3: Slack 봇 ──────────────────────────┐
│  Hermes (VPS) — 메모리·크론·메시징·라우팅                                │
│   └─ ACP delegate_task ─▶ Claude Code (Phase 1 하네스 호출)               │
│   └─ HTTP API ─▶ 서비스 코어 (Phase 2)                                  │
└──────────────────────────────────────────────────────────────────────┘
                          ▲ (Phase 2 안정 후)
┌───────────────────────── Phase 2: 서비스 코어 ───────────────────────┐
│  단일 진실원천. 기능은 여기 산다.                                          │
│  크롤·키워드 발산/수렴·페르소나·dcx product / cvc product                              │
│  3개 어댑터가 호출: 프로덕트 UI · Slack 봇 · SKILL.md                       │
└──────────────────────────────────────────────────────────────────────┘
                          ▲ (Phase 1 안정 후)
┌───────────────────────── Phase 1: 빌드 하네스 ──────────────────────┐
│  Claude Code 터미널 + superpowers fork + gstack 일부 차용                 │
│  기획부(gstack) → design-doc.md → 개발부(superpowers SDD) → PR              │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Phase 0 — 사전 결정 ✓ 확정

| 항목 | 결정 내용 | 비고 |
|------|----------|------|
| **첫 wedge 영역** | dcx product의 키워드 발산·수렴 파트 | 5~6회전 거쳐 완성 |
| **첫 회전 task** | **네이버 블로그 키워드 발산 서비스 한 개** | 단일 소스, 결정적, 1~3일 완주 |
| **행동 메모리 위치** | repo 루트의 `CLAUDE.md` + `.claude/rules/` | git 버전관리, 메인 ~500토큰 |
| **운영 상태 위치** | Notion DB | 산출물·결정 로그 |
| **회사 코드 컨벤션** | 6개로 시작 (Discoveries 승격으로 확장) | reviewer 프롬프트에 박을 것 |
| **Discoveries 승격 Owner** | **배윤호** · 알림은 전원 · 주간 30분 | 결정권 단독 |
| **자동 머지 정책** | 분기 자동 + 위험 변경 게이트 | §1.6 참조 |
| **위험 변경 정책** | **자동 머지 멈춤 → Slack 게이트 승인 → 봇 머지** | 권한자: 배윤호 |

### 회전 로드맵 (dcx product 키워드 영역)

| 회전 | Task | 검증 포인트 |
|------|------|-----------|
| 1 | 네이버 블로그 발산 서비스 | one-service 원칙, TDD, 외부 호출 표준 |
| 2 | 카페 발산 서비스 추가 | 패턴 재사용, Discoveries 누적 검증 |
| 3 | 뉴스 발산 추가 | |
| 4 | 사전 기반 발산 추가 | 외부 의존 없는 다른 패턴 |
| 5 | 키워드 수렴 서비스 한 개 (단일 알고리즘) | 비결정적 — 골든셋 검증 도입 |
| 6 | 발산 → 수렴 오케스트레이션 | Slack 봇 §3.5 B-1의 토대 |

**Phase 2(서비스 코어)는 이 6회전이 끝나는 시점에 자연스럽게 부분 완성된다.** 즉 회전 1~6 = Phase 1 안정화 + Phase 2 첫 6개 서비스 동시 진행.

### 시작 시점 컨벤션 6개

```
1. one-service 원칙
   기능 로직은 서비스에. 어댑터(SKILL.md·Slack·UI)는 호출만.
   reviewer가 reject 기준으로 사용.

2. 메모리 두 층 분리
   행동 규율은 git (CLAUDE.md/rules), 운영 상태는 Notion DB.
   교차 금지 (CLAUDE.md에 데이터 X, Notion에 코딩 규율 X).

3. TDD 분기
   결정적 코드(크롤·API·UI) → TDD 강제 (red-green-refactor)
   비결정적 생성 로직(키워드 발산·페르소나) → 골든셋 스냅샷 검증

4. PR 단위 작게
   한 PR = 한 논리 단위. 여러 변경 묶지 않음.
   분기 자동 머지의 안전 전제.

5. 외부 호출 표준
   크롤링·검색·외부 API는 retry + timeout + backoff 명시.
   기본 try/except 금지. 구조화된 retry(지수 백오프, 최대 3회).
   타임아웃 명시(기본 30s, 명시적 오버라이드 가능).

6. 구조화 로깅 + PII 마스킹
   로그는 JSON 형식.
   마스킹 대상: 크롤 URL의 사용자 식별 가능 부분, API 키/토큰,
   응답 본문의 이메일·전화번호·이름 패턴.
   키워드 task = 사용자 후기 수집 = PII 가능성 실재.
```

회사 특유 컨벤션(파일 구조·네이밍·언어 선호)은 §1.7 첫 회전 돌리면서 Discoveries로 자연 발견된다 → §1.8에서 굳힘.

### Discoveries 승격 — Owner 모델

| 역할 | 책임 |
|------|------|
| **Owner = 배윤호** | 매주 30분 검토. 승격 결정권. PR로 커밋 |
| **알림 수신자 (전원)** | 매 회전 후 Discoveries 요약 받음. 댓글 가능 |

"전원 책임 = 무책임" 패턴 회피 — 이름 박힌 1명이 결정한다.

### 위험 변경 = Slack 게이트 (자동 머지 멈춤)

위험 변경 정의 (reviewer 프롬프트에 박는다):
- DB 스키마 마이그레이션
- 인증/권한 로직
- 결제·정산 경로
- 외부 API 계약 변경
- (추가는 Discoveries 승격으로)

게이트 처리 흐름:
```
PR 생성
  ↓
reviewer가 위험 변경 감지 → 라벨 needs-human-approval 부착
  ↓
자동 머지 큐에서 멈춤 (게이트 대기 상태)
  ↓
Slack 채널 #dcx-pr-review에 알림 + 승인 버튼
  ↓
배윤호가 Slack에서 승인 (또는 PR 리뷰 후 명령어)
  ↓
봇이 자동 머지 수행
  ↓
미승인 7일 경과 → 자동 만료, 작성자에게 통지
```

**일반 변경**(위험 라벨 없음)은 CI 통과 즉시 자동 머지, Slack 알림 없음.

---

## Phase 1 — 빌드 하네스 (터미널, Claude Code)

> **이 Phase의 산출물** — 개발자가 터미널에서 `claude` 명령으로 띄워, 작은 기능 하나를 기획→PR까지 자동으로 굴릴 수 있는 상태.
>
> **소요 추정** — 1~2주. 첫 회전(§1.7) 후 §1.8에서 굳히는 반복 포함.

### 1.1 superpowers fork

- [ ] `obra/superpowers` 또는 회사 GitHub에 mirror 후 fork
- [ ] 회사 repo에 plugin으로 설치
- [ ] 동작 확인: 빈 프로젝트에서 `/brainstorm-with-superpowers` → SDD 루프 끝까지 도는지

### 1.2 gstack에서 일부 차용

가져올 skill **3개만**:

- [ ] `/office-hours` — 문제 날카롭게, wedge 정의
- [ ] `/plan-ceo-review` — 스코프 압박 테스트
- [ ] (선택) `/plan-design-review` — 디자인 차원이 핵심이면

**가져오지 않을 것** — gstack의 dispatcher·역할 라우팅 (superpowers와 충돌). 한 스프린트짜리 팀엔 oversized.

### 1.3 접합점 — brainstorming 우회

> 이게 가장 자주 빠뜨리는 단계. **이거 안 하면 기획을 두 번 한다.**

superpowers dispatcher의 라우팅을 한 줄 수정:

```
기존:  "코드 만들 것 같으면" → brainstorming 발화
변경:  "design-doc.md가 이미 존재하면" → brainstorming 건너뛰고 writing-plans로 직행
       "design-doc.md가 없으면"        → gstack /office-hours로 라우팅
```

- [ ] dispatcher SKILL.md 수정
- [ ] 테스트: design-doc 있을 때 brainstorming 안 도는지 확인
- [ ] 테스트: design-doc 없을 때 gstack로 가는지 확인

### 1.4 핸드오프 계약 — 경로·포맷 일치

> 접합점 실패의 90%는 여기서 난다.

gstack 산출 포맷 = superpowers 입력 포맷, **한 글자까지 맞춘다.**

- [ ] gstack `/office-hours`가 `design-doc.md`를 저장하는 경로 확인
- [ ] 그 문서의 섹션 구조 명시 (스펙 / 스코프 / 제약 / 수용 기준)
- [ ] superpowers `writing-plans` SKILL.md를 수정해 그 경로·포맷 읽도록 매핑
- [ ] 검증: design-doc → plan 자동 생성 1회 수동 테스트

**계약이 헐거우면** writing-plans가 design-doc 무시하고 자기가 다시 기획한다 → 기획 중복 재발.

### 1.5 컨트롤러 프롬프트 커스터마이징

SDD의 핵심 프롬프트 3개에 회사 컨벤션을 박는다.

| 프롬프트 파일 | 박을 내용 |
|---------------|----------|
| `implementer-prompt` | 코딩 컨벤션, 파일 구조, 네이밍 |
| `spec-reviewer-prompt` | 수용 기준 해석 기준 |
| `code-quality-reviewer-prompt` | 아키텍처 원칙 (예: **one-service 원칙** — 코어 로직을 컨텍스트에서 재구현 말고 서비스 호출로) |

- [ ] Phase 0에서 정한 회사 컨벤션 3~5개를 reviewer 프롬프트에 박기
- [ ] one-service 원칙 명시 — code-quality-reviewer가 검증
- [ ] TDD 분기 정책 명시:
  - 결정적 코드(크롤·API·UI): TDD 강제 (red-green-refactor)
  - 비결정적 생성 로직(키워드 발산·페르소나): 골든셋·스냅샷 검증

### 1.6 자동 머지 안전망 — 분기 자동 + Slack 게이트

> Phase 0에서 "분기 자동 + 위험 변경 게이트" 확정.

**기본 인프라:**
- [ ] **브랜치 보호 규칙** — `main` 직접 푸시 금지
- [ ] **CI 1급 게이트** — 타입체크·테스트·린트·E2E·보안 스캔. 통과해야 머지
- [ ] **머지 큐 도구** — GitHub merge queue
- [ ] **자동 롤백 트리거** — 헬스체크 실패 → revert PR 자동 생성
- [ ] **봇 머지 권한 계정** — 감사 로그 활성화

**위험 변경 게이트:**
- [ ] reviewer 프롬프트에 라벨 룰 추가 — "DB 마이그·인증/권한·결제·외부 API 계약에 닿으면 `needs-human-approval` 라벨 부착"
- [ ] **Slack 채널 `#dcx-pr-review` 생성** — 배윤호 + 직원 전원 참여
- [ ] **Slack 게이트 봇 설치** — `needs-human-approval` 라벨 감지 → 채널에 PR 알림 + 승인 버튼 (GitHub-Slack 통합 또는 자체 봇)
- [ ] **승인 권한자 = 배윤호** — 봇 설정에 박기
- [ ] **승인 액션 → 자동 머지 트리거** — 승인 후 봇이 머지
- [ ] **TTL 정책** — 7일 미승인 PR은 자동 만료, 작성자에게 통지
- [ ] **Slack발 빌드 제외 정책** — Slack에서 띄운 빌드는 자동 머지 게이트도 통과 못 함 (prompt injection 표면)

**일반 변경 흐름** (위험 라벨 없음):
```
PR 생성 → CI 통과 → 봇이 자동 머지 (Slack 알림 없음)
```

**위험 변경 흐름** (게이트):
```
PR 생성 → reviewer가 needs-human-approval 라벨 → 머지 큐 멈춤
       → Slack #dcx-pr-review 알림 + 승인 버튼
       → 배윤호 승인 → 봇이 머지
       (또는 7일 경과 → 자동 만료)
```

### 1.7 첫 회전 — 작은 task 하나 끝까지

> **이게 Phase 1의 진짜 목적이다.** 구조 세팅이 아니라 한 번 굴려보기.

- [ ] Phase 0에서 정한 작은 task 1개 골라 `claude` 띄움
- [ ] gstack /office-hours → /plan-ceo-review → design-doc.md
- [ ] superpowers writing-plans → SDD 루프 → PR
- [ ] PR 사람 리뷰 후 머지

**관찰할 것** (다음 단계 §1.8 입력):
- 어디서 끊겼나
- 어느 컨벤션이 빠져 있어 reviewer가 못 잡았나
- 어느 함정을 fresh subagent가 재발견했나
- 핸드오프 포맷 어디가 안 맞았나

### 1.8 굳히기 — Project Discoveries 승격

> "실패에서 Harness를 쌓는다"의 구체적 메커니즘.

- [ ] 첫 회전에서 발견한 반복 패턴을 custom skill 또는 CLAUDE.md rule로 승격
- [ ] 일회성은 버린다 — 반복되는 것만
- [ ] 승격된 규율을 git commit ("harness: add X rule from session N discovery")
- [ ] 두 번째 task로 같은 루프 반복 → §1.7로 돌아가 §1.8 다시

이 §1.7 ↔ §1.8 사이클이 Phase 1의 본질이다. 5~10번 돌면 하네스가 너희 회사 모양으로 굳는다.

---

## Phase 2 — 서비스 코어

> **이 Phase의 산출물** — dcx product / cvc product의 *기능*들이 서비스/API로 존재. 어디서도(UI·Slack·SKILL.md) 같은 코어를 호출 가능한 상태.
>
> **소요 추정** — 기능 수에 비례. 한 기능당 1~3일 (Phase 1 하네스로 빌드).

### 2.1 one-service 원칙 — 기능의 home은 서비스다

모든 기능은 다음 형태로 존재:

```
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│ 프로덕트 UI  │  │ Slack 봇     │  │ SKILL.md     │
└──────┬───────┘  └──────┬───────┘  └──────┬───────┘
       └──────────┬──────┴──────────┬──────┘
                  ▼                 ▼
         ┌──────────────────────────────────┐
         │  서비스 코어 (HTTP API)           │
         │  단일 진실원천 — 기능은 여기 산다  │
         └──────────────────────────────────┘
```

- [ ] 모든 기능에 대해 **API 먼저 정의** — UI·Slack 어댑터는 그 후
- [ ] reviewer 프롬프트에 검증 — "기능 로직이 어댑터(SKILL.md 본문, Slack 핸들러, UI 컴포넌트)에 들어 있지 않은가? 들어 있으면 reject"

### 2.2 dcx product / cvc product 기능 분류

판단 루프 유무로 갈라:

| 기능 | 분류 | 구현 |
|------|------|------|
| 크롤링 | 결정적 절차 | 서비스 + 스크립트. Agent 아님 |
| 키워드 발산 (웹/사전/트렌드) | 검색·수집은 결정적 | 서비스 (내부에서 3개 소스 병렬) |
| 키워드 수렴 | 임베딩·클러스터링은 결정적 | 서비스. 단 "어느 클러스터가 의미 있나" 판단이 반복되면 작은 Agent 루프 추가 |
| 페르소나 발산 | 종합·판단 | 서비스 + Agent 루프 (가장 Agent다운 후보) |

- [ ] 기능별로 분류 결정
- [ ] 각 기능을 Phase 1 하네스로 빌드 (한 번에 하나씩)
- [ ] 운영 산출물은 Notion DB / 자체 DB에 저장 — *행동 메모리 CLAUDE.md에 절대 안 섞음*

### 2.3 SKILL.md 어댑터 (Hermes·Claude Code 공용)

> 같은 SKILL.md를 두 substrate가 공유한다. agentskills.io 표준 덕분.

- [ ] 각 서비스에 대응하는 SKILL.md 작성 — 예: `/trend-search-instagram`
- [ ] 형태: 얇은 어댑터 (서비스 API 호출만 — 비즈니스 로직 절대 X)
- [ ] 저장 위치:
  - 프로젝트 로컬: `.claude/skills/` (Phase 1 하네스가 사용)
  - VPS 공유: `~/.hermes/skills/managed/` (Phase 3에서 Hermes가 사용)
- [ ] 두 위치 간 동기화 정책 — git submodule 또는 CI로 복사

---

## Phase 3 — Slack 봇 (Hermes ACP, 모델 A)

> **이 Phase의 산출물** — Slack에서 멘션·슬래시로 두 경로(빌드 / 런타임) 모두 작동.
>
> **전제** — Phase 1·2 안정화 완료. **반드시 순서 지킬 것.**
>
> **소요 추정** — 1~2주.

### 3.1 Hermes 중앙 호스팅

- [ ] VPS 또는 클라우드 VM에 Hermes 설치 (Docker 권장)
- [ ] `~/.hermes/`를 **팀 공유 디렉토리**로 — 노트북별 격리 회피
- [ ] HERMES_HOME 환경변수로 위치 명시
- [ ] Slack OAuth 연결 (Hermes 번들 skill 사용)

### 3.2 ACP 오케스트레이터 설치

- [ ] `hermes-acp-orchestrator` skill 설치 (production-tested)
- [ ] Claude Code를 ACP 자식 에이전트로 등록
- [ ] safety control 설정:
  - `external_timeout_seconds: 900`
  - `external_max_output_chars: 24000`
- [ ] 테스트: Hermes에서 `delegate_task(agent="claude-code", goal="...")` 작동 확인

### 3.3 자가 진화 격리 디렉토리 정책

> Hermes Curator가 회사 규율을 자동 수정하지 못하게 차단.

```
~/.hermes/skills/
├── managed/     ← Phase 2의 회사 SKILL.md. Curator 금지.
├── curated/     ← Hermes Curator가 자율 큐레이션 가능 영역
└── archive/     ← Curator가 프루닝한 것 보관
```

- [ ] Curator 설정에 `managed/` 디렉토리 화이트리스트 제외
- [ ] 매주 Curator 작업 결과 사람이 검토 — `managed/` 침범 안 했는지
- [ ] superpowers·gstack은 Hermes에 안 깐다. Claude Code 쪽에만 (모델 A의 본래 정신)

### 3.4 Notion MCP 단방향 미러링

> 방향성이 핵심. **Hermes → Notion 단방향만.** 양방향 절대 금지.

- [ ] Notion MCP 연결 (Hermes 측)
- [ ] 미러링 대상 정의:
  - `~/.hermes/MEMORY.md` → Notion 페이지 "봇 메모리"
  - `~/.hermes/skills/managed/` → Notion DB "회사 규율" (읽기 전용 노출)
  - 세션 산출물 → Notion DB "프로젝트 산출물" (이미 Phase 2에서 쓰는 DB)
- [ ] 미러링 주기: cron으로 1일 1회 (또는 변경 트리거)
- [ ] **팀이 Notion에서 편집 금지** — 편집은 Hermes와의 대화로만

### 3.5 두 경로 라우팅

#### 경로 A — 새 기능 추가 (헤드리스 빌드)

```
사용자 멘션: "@dcx-bot 이 기능 만들어줘"
    ↓
Hermes 라우터 — "빌드 의도" 감지
    ↓
delegate_task(agent="claude-code", goal=...)
    ↓ ACP
Claude Code (Phase 1 하네스) — gstack → superpowers SDD → PR
    ↓
Hermes가 진행상황을 Slack 스레드에 스트리밍
    ↓
PR 링크 반환. 사람이 머지 (또는 §1.6 자동 머지, Slack발은 제외)
```

- [ ] Hermes 라우터에 "빌드 의도" 감지 룰 — 키워드: "만들어줘", "구현", "기능", "수정해줘"
- [ ] ACP 호출 시 working_directory 명시 (Claude Code가 CLAUDE.md 잘못 읽지 않게)
- [ ] 진행상황 스트리밍 — Hermes가 ACP stdout을 Slack 스레드로 중계
- [ ] PR 자동 머지 정책에서 **Slack발 빌드는 제외** (§1.6 정책 재강조)

#### 경로 B — 기존 기능 사용 (런타임)

복잡 요청 vs 단순 호출로 분기:

**B-1. 복잡 요청 (자유형) — Hermes 오케스트레이션**

```
"@dcx-bot 이 주제로 키워드 발산하고 수렴까지 한 뒤 페르소나 3개 뽑아줘"
    ↓
Hermes — 계획 수립, 서비스 호출 체인
    ↓ HTTP API
서비스 코어: diverge → converge → persona
    ↓
산출물 → Notion DB
Slack 스레드에 결과·링크
```

- [ ] Hermes가 서비스 코어 API를 호출하는 MCP 또는 HTTP tool 등록
- [ ] **봇은 서비스 호출만, 로직 재구현 금지** — code-quality-reviewer가 검증
- [ ] 운영 상태는 Notion DB에 기록 (대화 컨텍스트는 Hermes 메모리)

**B-2. 단순 호출 (이름 붙은) — 슬래시 빠른 경로**

```
"/trend-search-instagram 도시락 주제"
    ↓
슬래시 핸들러 — Hermes 우회, 서비스 직접 호출
    ↓ HTTP API
서비스 코어 직접 호출
    ↓
결과 반환
```

- [ ] 슬래시 명령 핸들러를 별도로 (Hermes 거치지 않음 — 결정적·빠름·저렴)
- [ ] 등록: `/keyword-diverge`, `/keyword-converge`, `/trend-search-instagram`, `/persona-generate` 등
- [ ] 단순 호출에 LLM 추론 끼우지 않음 — 그게 빠른 경로의 본질

### 3.6 보안

> Slack 입력은 untrusted. 에이전트가 툴 권한을 쥐고 있으니 injection 표면이 실재.

- [ ] **allowedTools 최소화** — Hermes의 도구 권한을 *진짜 필요한 것*만 허용
- [ ] Slack 메시지 출처 검증 — 외부 채널·DM 정책
- [ ] ACP 호출도 같은 원칙: `--allowedTools 'Read,Edit'` 등 최소 권한
- [ ] Slack발 빌드는 자동 머지 절대 제외 (§1.6 재확인)
- [ ] 봇 머지 권한 계정의 감사 로그 활성화

---

## 메모리·상태 관리 — 두 층 분리 (Phase 전체 공통)

이 표가 source of truth다. 어디에 뭐가 사는지 헷갈리면 여기로 돌아온다.

| 종류 | 위치 | 라이프사이클 | 누가 편집 | 동기화 |
|------|------|-------------|----------|--------|
| **행동 규율 (코딩 컨벤션)** | repo `CLAUDE.md`, `.claude/rules/`, `.claude/skills/` | 영구, git 버전 | 사람 (PR 리뷰) | git 자체 |
| **회사 SKILL.md (서비스 어댑터)** | repo `.claude/skills/` + VPS `~/.hermes/skills/managed/` | 영구, git 버전 | 사람 (PR 리뷰) | git → VPS (CI) |
| **봇 운영 메모리 (대화·작업 컨텍스트)** | VPS `~/.hermes/MEMORY.md`, `state.db` | Hermes 자가 큐레이션 | Hermes (대화로 사람 지시) | Notion 단방향 미러링 |
| **자가 큐레이션 skill** | VPS `~/.hermes/skills/curated/` | Hermes Curator | Hermes | Notion 단방향 미러링 |
| **프로젝트 산출물** | Notion DB / 자체 DB | 영구 | 사람 + 서비스 | n/a (이게 source) |
| **세션 휘발 메모리 (Project Discoveries)** | 세션 중 메모리 | 세션 종료 시 휘발 | Claude Code (자동 누적) | §1.8 승격 루프로 영구화 |

**절대 규칙:**
- ❌ 행동 규율을 Notion에 두지 않는다 (팀 동기화·롤백 불가)
- ❌ 운영 산출물을 CLAUDE.md에 두지 않는다 (컨텍스트 비대화)
- ❌ Notion → Hermes 역방향 동기화 안 한다 (자가 큐레이션이 덮어씀)
- ❌ Hermes Curator가 `managed/`를 건드리지 못하게 (회사 규율 보호)

---

## 운영·관찰성

### 로그·감사

- [ ] PR 생성: GitHub 자체 + reviewer subagent 보고
- [ ] ACP 호출: Hermes `~/.hermes/logs/subagent-timeout-*.log`
- [ ] Slack 스레드: Hermes가 자동 보관 (운영 메모리)
- [ ] 자동 머지: 봇 계정 감사 로그
- [ ] 자가 큐레이션: Curator 작업 결과 주간 검토

### 비용

- [ ] Claude Code 빌드 호출 비용 — 모델 티어링이 핵심 (싼 모델 우선)
- [ ] Hermes 호출 비용 — 별도 추적 (per-task 모델 미지원이라 글로벌 config로만 제어)
- [ ] VPS 운영비
- [ ] Notion / DB 비용

### Substrate 따라가기

> 둘 다 빠르게 진화. 운영 부담 인지.

- [ ] Claude Code 업데이트 정책 (월 1회 확인)
- [ ] Hermes 업데이트 정책 (2주 1회 — 활발한 프로젝트라 더 잦음)
- [ ] superpowers fork 동기화 정책 (upstream 변경 머지 주기)

---

## 단계별 체크리스트 (요약)

### Phase 0 — 사전 결정 ✓ 전체 확정
- [x] 첫 wedge 영역 — **dcx product 키워드 발산·수렴 파트** (6회전)
- [x] 첫 회전 task — **네이버 블로그 키워드 발산 서비스 한 개**
- [x] 행동 메모리 위치 — repo `CLAUDE.md` + `.claude/rules/`
- [x] 운영 상태 위치 — Notion DB
- [x] 회사 코드 컨벤션 6개 — one-service / 메모리 두 층 / TDD 분기 / PR 단위 / 외부 호출 표준 / 구조화 로깅
- [x] Discoveries 승격 Owner — **배윤호**
- [x] 자동 머지 정책 — 분기 자동 + 위험 변경 Slack 게이트
- [x] 위험 변경 게이트 권한자 — **배윤호**

### Phase 1 — 빌드 하네스 (~1~2주, 회전 반복)
- [ ] §1.1 superpowers fork
- [ ] §1.2 gstack 3개 차용
- [ ] §1.3 brainstorming 우회
- [ ] §1.4 핸드오프 계약
- [ ] §1.5 reviewer 프롬프트 커스터마이징
- [ ] §1.6 자동 머지 안전망 (선택)
- [ ] §1.7 첫 회전 — 작은 task 하나
- [ ] §1.8 굳히기 → §1.7 반복 (5~10회)

### Phase 2 — 서비스 코어 (~기능 수 × 1~3일)
- [ ] §2.1 one-service 원칙 검증 (reviewer 프롬프트)
- [ ] §2.2 기능 분류 및 빌드 (Phase 1 하네스 사용)
- [ ] §2.3 SKILL.md 어댑터 작성

### Phase 3 — Slack 봇 (~1~2주)
- [ ] §3.1 Hermes VPS 호스팅
- [ ] §3.2 ACP 오케스트레이터
- [ ] §3.3 자가 진화 격리 디렉토리
- [ ] §3.4 Notion 단방향 미러링
- [ ] §3.5 두 경로 라우팅
- [ ] §3.6 보안 점검

---

## 안 하기로 한 것 (명시적 비결정)

기록 — 나중에 다시 논의될 때 근거가 된다.

- ❌ **Paperclip 도입** — 오케스트레이션이 런타임에 흡수되는 중, 서드파티 레이어 수명이 짧음. CS/Marketing/Ops 조직 에이전트는 미루기로 했으므로 Paperclip의 sweet spot이 아직 없음.
- ❌ **gstack 풀스택** — 1스프린트 팀엔 oversized. 기획부만 차용.
- ❌ **Hermes 자체 SDD (모델 B)** — flat subagent depth, per-task 모델 미지원, 자가 진화 위험. superpowers 그대로가 안 살아남음.
- ❌ **Notion → Hermes 양방향** — 자가 큐레이션이 사람 편집 덮어씀.
- ❌ **자가 큐레이션의 `managed/` 침범** — 회사 규율은 사람 큐레이션만.
- ❌ **빌드 하네스 안 거치고 Phase 3 먼저** — substrate 두 개 동시 디버깅 지옥.
- ❌ **자가 진화 + Curator를 회사 컨벤션에 적용** — 정면 충돌.

---

## 다음 액션 — 이번 주

Phase 0 전체 확정. 바로 Phase 1 착수 가능.

1. **Phase 1.1~1.5 세팅** (1~3일)
   - superpowers fork
   - gstack `/office-hours` + `/plan-ceo-review` 차용
   - brainstorming 우회 한 줄 수정
   - 핸드오프 계약 (design-doc.md 경로·포맷)
   - reviewer 프롬프트에 **컨벤션 6개** + **위험 변경 라벨 룰** 박기
2. **Phase 1.6 자동 머지 + 게이트 인프라**
   - 브랜치 보호 + CI 1급 게이트 + 머지 큐
   - Slack `#dcx-pr-review` 채널 생성 (배윤호 + 직원 전원)
   - Slack 게이트 봇 설치 (승인 권한자 = 배윤호)
   - 봇 머지 권한 계정 + 감사 로그
3. **Phase 1.7 첫 회전 — 네이버 블로그 키워드 발산 서비스**
   - gstack /office-hours → design-doc.md
   - /plan-ceo-review → 스코프 확정
   - superpowers writing-plans → SDD 루프 → PR
   - PR 자동 머지 (위험 변경이면 Slack 게이트 → 배윤호 승인)
4. **Phase 1.8 굳히기** → 회전 2(카페 발산)로 반복

**회전 1~6이 끝나면 dcx product 키워드 영역이 부분 완성 + 하네스 5번 굳혀진 상태.** Phase 2·3은 그 이후 착수.
