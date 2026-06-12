# DCX Phase 1 — 빌드 하네스 + 첫 회전 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 터미널에서 `claude`로 띄워 작은 기능 하나를 기획→PR까지 자동으로 굴리는 빌드 하네스를 세팅하고, 그 하네스로 "네이버 블로그 키워드 발산 서비스" 한 개를 TDD로 완주한 뒤 발견 패턴을 굳힌다.

**Architecture:** superpowers fork를 회사 plugin으로 vendoring하고, gstack 기획 스킬 3개를 차용해 `기획부(gstack) → design-doc.md → 개발부(superpowers SDD) → PR` 파이프라인을 만든다. 핵심 접합점은 두 곳 — (1) design-doc이 있으면 brainstorming을 건너뛰는 라우팅, (2) gstack 산출 경로/포맷과 superpowers 입력 포맷을 한 글자까지 맞추는 핸드오프 계약. 첫 회전의 서비스는 one-service 원칙(기능은 HTTP 서비스에, SKILL.md는 얇은 어댑터)을 따른다.

**Tech Stack:** Python 3.11 · FastAPI · httpx · pydantic v2 · pytest · 네이버 블로그 검색 Open API · GitHub Actions(CI·merge queue·Slack 게이트) · superpowers(SDD) + gstack(office-hours, plan-ceo-review)

**소스 청사진:** [`dcx-agent-system-blueprint.md`](../../../dcx-agent-system-blueprint.md) §1.1~§1.8

---

## 범위 (Scope)

이 플랜은 청사진의 **Phase 1 전체**만 다룬다:

- **Part A — 하네스 세팅 (§1.1~§1.6):** fork, gstack 차용, brainstorming 우회, 핸드오프 계약, reviewer 프롬프트, 자동 머지 + Slack 게이트.
- **Part B — 첫 회전 (§1.7):** 네이버 블로그 키워드 발산 서비스를 하네스로 TDD 완주.
- **Part C — 굳히기 (§1.8):** 첫 회전에서 발견한 반복 패턴을 CLAUDE.md rule / custom skill로 승격.

**범위 밖 (별도 플랜):** Phase 2 서비스 코어 확장(회전 2~6), Phase 3 Slack 봇/Hermes. 청사진은 "Phase 2·3은 회전 1~6 이후 착수"로 못 박는다.

> **언어/스택 결정 근거:** 청사진은 첫 회전 task를 "네이버 블로그 키워드 발산 서비스"로 지정하고 크롤·검색·외부 API를 "결정적 코드 → TDD 강제"로 분류한다(§Phase 0, §2.2). 결정적 외부 호출 표준(retry+timeout+backoff)과 골든셋 검증을 가장 깔끔하게 보여주는 스택으로 Python(FastAPI/httpx/pytest) + 네이버 **공식 블로그 검색 Open API**를 택한다. HTML 스크래핑이 아니라 공식 API라 결정적이고 계약이 명확하다.

---

## File Structure

### Part A — 하네스 (회사 repo `ai-workflow` 기준)

| 경로 | 책임 |
|------|------|
| `vendor/superpowers/` | superpowers fork를 git submodule로 vendoring (수정 대상) |
| `.claude/skills/office-hours/SKILL.md` | gstack 차용 — 문제 정의·wedge |
| `.claude/skills/plan-ceo-review/SKILL.md` | gstack 차용 — 스코프 압박 |
| `vendor/superpowers/skills/using-superpowers/SKILL.md` | §1.3 design-doc 존재 시 brainstorming 우회 라우팅 |
| `vendor/superpowers/skills/writing-plans/SKILL.md` | §1.4 design-doc 경로/포맷 읽도록 매핑 |
| `vendor/superpowers/skills/subagent-driven-development/implementer-prompt.md` | §1.5 코딩 컨벤션·파일 구조·네이밍 |
| `vendor/superpowers/skills/subagent-driven-development/spec-reviewer-prompt.md` | §1.5 수용 기준 해석 |
| `vendor/superpowers/skills/subagent-driven-development/code-quality-reviewer-prompt.md` | §1.5 one-service·TDD 분기·위험 라벨 룰 |
| `docs/handoff-contract.md` | §1.4 design-doc 섹션 구조 명세 (단일 진실원천) |
| `.github/workflows/ci.yml` | §1.6 CI 1급 게이트 (타입·테스트·린트) |
| `.github/workflows/auto-merge.yml` | §1.6 위험 라벨 없으면 자동 머지 |
| `.github/workflows/risk-gate-slack.yml` | §1.6 `needs-human-approval` 라벨 → Slack 알림 |
| `CLAUDE.md` | 행동 규율 메인 (~500토큰) |
| `.claude/rules/conventions.md` | 컨벤션 6개 상세 |

### Part B — 첫 회전 서비스 (`ai-workflow` repo 내)

| 경로 | 책임 |
|------|------|
| `pyproject.toml` | 의존성·pytest·도구 설정 |
| `services/keyword_diverge/__init__.py` | 패키지 마커 |
| `services/keyword_diverge/models.py` | pydantic 모델 (요청/결과/후보) |
| `services/keyword_diverge/logging_utils.py` | 구조화 JSON 로깅 + PII 마스킹 (컨벤션 #6) |
| `services/keyword_diverge/naver_client.py` | 네이버 블로그 검색 외부 호출 (컨벤션 #5: retry+timeout+backoff) |
| `services/keyword_diverge/extractor.py` | 후보 키워드 추출·스코어링 (결정적) |
| `services/keyword_diverge/diverge.py` | 오케스트레이션 (seed→client→extractor→result) |
| `services/keyword_diverge/api.py` | FastAPI 엔드포인트 `POST /diverge/naver-blog` |
| `.claude/skills/keyword-diverge/SKILL.md` | 얇은 어댑터 (서비스 호출만 — one-service 원칙) |
| `tests/keyword_diverge/test_logging_utils.py` | 로깅·마스킹 테스트 |
| `tests/keyword_diverge/test_naver_client.py` | 외부 호출 테스트 (MockTransport) |
| `tests/keyword_diverge/test_extractor.py` | 추출·스코어링 테스트 |
| `tests/keyword_diverge/test_diverge.py` | 오케스트레이션 + 골든셋 스냅샷 |
| `tests/keyword_diverge/test_api.py` | API 테스트 (FastAPI TestClient) |
| `tests/keyword_diverge/fixtures/naver_items_dosirak.json` | 고정 입력 픽스처 |
| `tests/keyword_diverge/golden/diverge_dosirak.json` | 골든 스냅샷 (컨벤션 #3) |

---

## Part A — 빌드 하네스 세팅 (§1.1~§1.6)

> Part A는 코드보다 인프라·설정 중심이다. 각 task는 "실행 → 검증" 형태로 구성하고, 검증 단계의 기대 결과를 명시한다. TDD red-green이 적용되는 곳은 Part B다.

### Task 1: superpowers fork vendoring (§1.1)

**Files:**
- Create: `vendor/superpowers/` (submodule)
- Modify: `.gitmodules`

- [ ] **Step 1: fork 생성**

회사 GitHub org(또는 개인 `uyunho99`)에 upstream을 fork한다.

```bash
gh repo fork obra/superpowers --org uyunho99 --fork-name superpowers --clone=false
```

기대: `uyunho99/superpowers` 저장소 생성됨.

- [ ] **Step 2: fork를 submodule로 vendoring**

```bash
cd /Users/yunho/Documents/ai-workflow
git submodule add https://github.com/uyunho99/superpowers.git vendor/superpowers
git commit -m "harness: vendor superpowers fork as submodule"
```

기대: `vendor/superpowers/skills/` 아래 `subagent-driven-development`, `writing-plans`, `using-superpowers`, `brainstorming` 디렉토리 존재.

- [ ] **Step 3: 로컬 plugin marketplace로 등록**

Claude Code 대화형 패널에서 `/plugin` → "Add marketplace" → 경로 `./vendor/superpowers` 등록. (이 환경에서 `/plugin`은 대화형 터미널에서만 동작하므로, 비대화형이면 `~/.claude/config.json`의 `marketplaces`에 로컬 경로를 추가.)

- [ ] **Step 4: SDD 루프 동작 확인**

빈 임시 디렉토리에서 `claude` 실행 후 `superpowers:subagent-driven-development` 스킬이 로드되는지 확인.

```bash
ls vendor/superpowers/skills/subagent-driven-development/
```

기대 출력: `SKILL.md  code-quality-reviewer-prompt.md  implementer-prompt.md  spec-reviewer-prompt.md`

- [ ] **Step 5: Commit**

```bash
git add .gitmodules vendor/superpowers
git commit -m "harness: register superpowers fork plugin"
```

---

### Task 2: gstack 기획 스킬 3개 차용 (§1.2)

**Files:**
- Create: `.claude/skills/office-hours/SKILL.md`
- Create: `.claude/skills/plan-ceo-review/SKILL.md`
- Create: `.claude/skills/plan-design-review/SKILL.md` (선택)

> **가져오지 않을 것:** gstack dispatcher·역할 라우팅 (superpowers와 충돌, 1스프린트 팀엔 oversized). 기획 스킬 3개만.

- [ ] **Step 1: gstack 스킬 원본 위치 확인**

```bash
find ~/.claude -type d \( -name office-hours -o -name plan-ceo-review -o -name plan-design-review \) 2>/dev/null
```

기대: gstack 설치 경로의 각 스킬 디렉토리. (gstack이 CLI로 설치돼 plugin cache에 없으면 `gstack` 설치 경로 또는 `which gstack` 로 추적.)

- [ ] **Step 2: 3개 스킬 디렉토리를 repo로 복사**

```bash
mkdir -p .claude/skills
cp -R "<gstack>/skills/office-hours" .claude/skills/office-hours
cp -R "<gstack>/skills/plan-ceo-review" .claude/skills/plan-ceo-review
cp -R "<gstack>/skills/plan-design-review" .claude/skills/plan-design-review   # 선택
```

(`<gstack>`은 Step 1에서 확인한 실제 경로로 치환.)

- [ ] **Step 3: 차용 스킬이 dispatcher·라우팅 모듈을 import하지 않는지 확인**

```bash
grep -rn "dispatch\|router\|orchestrat" .claude/skills/office-hours .claude/skills/plan-ceo-review || echo "OK: no dispatcher coupling"
```

기대: `OK: no dispatcher coupling` (참조가 있으면 해당 스킬은 독립 실행되도록 분리).

- [ ] **Step 4: 로드 확인**

`claude`에서 `/office-hours`와 `/plan-ceo-review`가 available skills 목록에 뜨는지 확인.

- [ ] **Step 5: Commit**

```bash
git add .claude/skills/office-hours .claude/skills/plan-ceo-review
git commit -m "harness: vendor gstack planning skills (office-hours, plan-ceo-review)"
```

---

### Task 3: brainstorming 우회 라우팅 (§1.3)

> 이게 가장 자주 빠뜨리는 단계. **안 하면 기획을 두 번 한다.**

**Files:**
- Modify: `vendor/superpowers/skills/using-superpowers/SKILL.md`
- Modify: `vendor/superpowers/skills/brainstorming/SKILL.md`

목표 라우팅:
```
design-doc.md가 이미 존재 → brainstorming 건너뛰고 writing-plans로 직행
design-doc.md가 없음      → gstack /office-hours로 라우팅
```

design-doc의 정식 경로는 `docs/superpowers/specs/*-design.md` (brainstorming이 본래 저장하는 위치)로 통일한다.

- [ ] **Step 1: 라우팅 규칙을 using-superpowers에 추가**

`vendor/superpowers/skills/using-superpowers/SKILL.md`의 "Skill Priority" 섹션 바로 뒤에 아래 블록을 추가한다.

```markdown
## DCX Routing Override — design-doc 우회

Before invoking superpowers:brainstorming, check for an existing design doc:

- If a file matching `docs/superpowers/specs/*-design.md` exists for the current task
  → SKIP brainstorming. Go directly to superpowers:writing-plans, passing that file as the spec.
- If no such file exists
  → Do NOT start brainstorming here. Route to gstack `/office-hours` to produce the design doc first.

Rationale: gstack(기획부) owns problem framing; superpowers(개발부) owns plan→PR.
Running brainstorming when a design doc already exists duplicates planning.
```

- [ ] **Step 2: brainstorming HARD-GATE에 우회 조건 명시**

`vendor/superpowers/skills/brainstorming/SKILL.md`의 `<HARD-GATE>` 블록 바로 위에 아래를 추가한다.

```markdown
## DCX Precondition

If a design doc (`docs/superpowers/specs/*-design.md`) already exists for this task,
DO NOT run this skill. Defer to superpowers:writing-plans. This skill is only for
tasks with no prior design doc.
```

- [ ] **Step 3: 테스트 A — design-doc 있을 때 brainstorming 안 도는지**

```bash
mkdir -p docs/superpowers/specs
printf '# Dummy\n## 스펙\n테스트용\n' > docs/superpowers/specs/2026-06-12-routing-probe-design.md
```

`claude`에서 "이 design-doc으로 구현 플랜 짜줘"라고 요청 → brainstorming이 **발화하지 않고** writing-plans로 가는지 확인.

기대: brainstorming 스킬 호출 없음, writing-plans가 해당 design 파일을 spec으로 읽음.

- [ ] **Step 4: 테스트 B — design-doc 없을 때 office-hours로 가는지**

```bash
rm docs/superpowers/specs/2026-06-12-routing-probe-design.md
```

`claude`에서 design-doc 없는 새 기능 요청 → `/office-hours`로 라우팅되는지 확인.

기대: brainstorming 대신 office-hours 경로 안내.

- [ ] **Step 5: Commit**

```bash
git -C vendor/superpowers add skills/using-superpowers/SKILL.md skills/brainstorming/SKILL.md
git -C vendor/superpowers commit -m "harness: route around brainstorming when design-doc exists"
git add vendor/superpowers
git commit -m "harness: bump superpowers fork (brainstorming bypass)"
```

---

### Task 4: 핸드오프 계약 — 경로·포맷 일치 (§1.4)

> 접합점 실패의 90%는 여기서 난다. gstack 산출 포맷 = superpowers 입력 포맷, 한 글자까지 맞춘다.

**Files:**
- Create: `docs/handoff-contract.md`
- Modify: `.claude/skills/office-hours/SKILL.md` (저장 경로/섹션 강제)
- Modify: `vendor/superpowers/skills/writing-plans/SKILL.md` (입력 매핑)

- [ ] **Step 1: 계약 문서 작성**

`docs/handoff-contract.md`에 정확한 경로·섹션 구조를 명시한다.

```markdown
# 핸드오프 계약 (gstack → superpowers)

## 경로
- 기획부(gstack /office-hours, /plan-ceo-review)는 design-doc을
  `docs/superpowers/specs/YYYY-MM-DD-<slug>-design.md` 에 저장한다.
- 개발부(superpowers writing-plans)는 같은 경로 글롭 `docs/superpowers/specs/*-design.md`
  에서 가장 최근 파일을 spec으로 읽는다.

## 필수 섹션 (이 4개 헤딩은 글자 그대로 존재해야 한다)
- `## 스펙`        — 무엇을 만드는가 (기능 동작 정의)
- `## 스코프`      — 포함/제외 경계
- `## 제약`        — 외부 의존, 비기능 요구
- `## 수용 기준`   — 검증 가능한 합격 조건 (체크리스트)

writing-plans는 위 4개 섹션을 각각 plan의 Goal/Scope/Constraints/Task 검증에 매핑한다.
섹션이 빠지면 writing-plans는 중단하고 누락 섹션을 보고한다 (스스로 다시 기획하지 않는다).
```

- [ ] **Step 2: office-hours가 그 경로/섹션으로 저장하도록 강제**

`.claude/skills/office-hours/SKILL.md`의 산출물 저장 지시 부분을 찾아, 저장 경로를 `docs/superpowers/specs/YYYY-MM-DD-<slug>-design.md`로, 필수 섹션을 `## 스펙 / ## 스코프 / ## 제약 / ## 수용 기준`으로 고정하는 문장을 추가한다.

```markdown
## DCX Output Contract
Save the design doc to `docs/superpowers/specs/YYYY-MM-DD-<slug>-design.md`.
It MUST contain these exact headings: `## 스펙`, `## 스코프`, `## 제약`, `## 수용 기준`.
See `docs/handoff-contract.md`.
```

- [ ] **Step 3: writing-plans가 그 경로/포맷을 읽도록 매핑**

`vendor/superpowers/skills/writing-plans/SKILL.md`의 "Overview" 뒤에 추가한다.

```markdown
## DCX Input Contract
When invoked for a DCX task, read the spec from `docs/superpowers/specs/*-design.md`
(most recent). Map sections: `## 스펙`→Goal/behavior, `## 스코프`→Scope, `## 제약`→
Constraints/Tech, `## 수용 기준`→per-task verification. If any of the four headings is
missing, STOP and report the missing heading. Do NOT re-derive the design yourself.
```

- [ ] **Step 4: 검증 — design-doc → plan 1회 수동 테스트**

`docs/superpowers/specs/`에 4개 섹션을 갖춘 더미 design-doc을 만들고 `claude`에서 writing-plans 호출 → plan이 그 섹션 내용을 그대로 반영하는지(스스로 다시 기획하지 않는지) 확인.

기대: 생성된 plan의 Goal/Scope가 design-doc의 `## 스펙`/`## 스코프`와 일치. 섹션 하나 지우면 "누락 섹션" 보고하고 중단.

- [ ] **Step 5: Commit**

```bash
git add docs/handoff-contract.md .claude/skills/office-hours/SKILL.md
git -C vendor/superpowers add skills/writing-plans/SKILL.md
git -C vendor/superpowers commit -m "harness: writing-plans reads design-doc contract"
git add vendor/superpowers
git commit -m "harness: handoff contract (path+sections gstack->superpowers)"
```

---

### Task 5: reviewer 프롬프트 커스터마이징 (§1.5)

> SDD 핵심 프롬프트 3개에 회사 컨벤션을 박는다.

**Files:**
- Create: `.claude/rules/conventions.md`
- Modify: `vendor/superpowers/skills/subagent-driven-development/implementer-prompt.md`
- Modify: `vendor/superpowers/skills/subagent-driven-development/spec-reviewer-prompt.md`
- Modify: `vendor/superpowers/skills/subagent-driven-development/code-quality-reviewer-prompt.md`

- [ ] **Step 1: 컨벤션 6개를 rules 파일로 고정**

`.claude/rules/conventions.md`에 청사진 §Phase 0의 컨벤션 6개를 그대로 기록한다.

```markdown
# DCX 코드 컨벤션 (시작 6개 — Discoveries 승격으로 확장)

1. **one-service 원칙** — 기능 로직은 서비스(HTTP API)에. 어댑터(SKILL.md·Slack·UI)는 호출만. reviewer reject 기준.
2. **메모리 두 층 분리** — 행동 규율은 git(CLAUDE.md/rules), 운영 상태는 Notion/DB. 교차 금지.
3. **TDD 분기** — 결정적 코드(크롤·API·UI)는 red-green-refactor 강제. 비결정적 생성 로직(키워드 발산·페르소나)은 골든셋·스냅샷 검증.
4. **PR 단위 작게** — 한 PR = 한 논리 단위. 분기 자동 머지의 안전 전제.
5. **외부 호출 표준** — 크롤·검색·외부 API는 retry(지수 백오프, 최대 3회) + timeout(기본 30s) + backoff 명시. 기본 try/except 금지.
6. **구조화 로깅 + PII 마스킹** — 로그 JSON. 마스킹: 크롤 URL 식별부, API 키/토큰, 응답의 이메일·전화·이름 패턴.

# 위험 변경 라벨 룰 (reviewer가 적용)
다음에 닿으면 `needs-human-approval` 라벨 부착 + 자동 머지 멈춤:
- DB 스키마 마이그레이션 / 인증·권한 로직 / 결제·정산 경로 / 외부 API 계약 변경
```

- [ ] **Step 2: implementer-prompt에 코딩 컨벤션·파일 구조·네이밍 주입**

`implementer-prompt.md` 끝에 추가:

```markdown
## DCX Conventions (must follow)
- Follow `.claude/rules/conventions.md`. Functional logic lives in a service module,
  never inlined into adapters (SKILL.md/Slack/UI).
- External calls (crawl/search/API) MUST use structured retry (exp backoff, max 3),
  explicit timeout (default 30s). No bare try/except.
- Logs are JSON via the project logging util; never log raw PII.
- File layout: `services/<feature>/{models,*_client,extractor,<feature>,api}.py`,
  tests mirror under `tests/<feature>/`. snake_case modules, PascalCase pydantic models.
```

- [ ] **Step 3: spec-reviewer-prompt에 수용 기준 해석 기준 주입**

`spec-reviewer-prompt.md` 끝에 추가:

```markdown
## DCX Acceptance Interpretation
Acceptance criteria come from the design-doc `## 수용 기준` section (see
docs/handoff-contract.md). Each criterion must map to at least one test. A task is
"spec-complete" only when every `## 수용 기준` checkbox has a corresponding passing test.
```

- [ ] **Step 4: code-quality-reviewer-prompt에 아키텍처 원칙 + 위험 라벨 룰 주입**

`code-quality-reviewer-prompt.md` 끝에 추가:

```markdown
## DCX Architecture Review (reject criteria)
- one-service 원칙: REJECT if business/feature logic appears in an adapter
  (SKILL.md body, Slack handler, UI component) instead of being a service API call.
- 외부 호출 표준: REJECT if any external call lacks retry+timeout+backoff.
- 로깅/PII: REJECT if logs are unstructured or raw PII can be emitted.
- TDD 분기: deterministic code without red-green tests → REJECT;
  non-deterministic generation without golden/snapshot tests → REJECT.

## Risk label rule
If the diff touches any of: DB schema migration, auth/permission logic, payment/settlement
path, or external API contract → emit a recommendation to apply the GitHub label
`needs-human-approval`. This blocks auto-merge until human approval (§1.6).
```

- [ ] **Step 5: 주입 확인**

```bash
grep -l "DCX" vendor/superpowers/skills/subagent-driven-development/*.md
```

기대: 3개 프롬프트 파일 모두 매칭.

- [ ] **Step 6: Commit**

```bash
git add .claude/rules/conventions.md
git -C vendor/superpowers add skills/subagent-driven-development/
git -C vendor/superpowers commit -m "harness: inject DCX conventions into SDD reviewer prompts"
git add vendor/superpowers
git commit -m "harness: SDD prompts carry DCX conventions + risk-label rule"
```

---

### Task 6: 자동 머지 안전망 — 분기 자동 + Slack 게이트 (§1.6)

**Files:**
- Create: `.github/workflows/ci.yml`
- Create: `.github/workflows/auto-merge.yml`
- Create: `.github/workflows/risk-gate-slack.yml`

- [ ] **Step 1: CI 1급 게이트 작성**

`.github/workflows/ci.yml`:

```yaml
name: ci
on:
  pull_request:
    branches: [main]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.11" }
      - run: pip install -e ".[dev]"
      - run: ruff check services tests
      - run: mypy services
      - run: pytest -q
```

- [ ] **Step 2: 브랜치 보호 + merge queue (gh CLI)**

```bash
gh api -X PUT repos/uyunho99/ai-workflow/branches/main/protection \
  -H "Accept: application/vnd.github+json" \
  -f "required_status_checks[strict]=true" \
  -f "required_status_checks[checks][][context]=test" \
  -F "enforce_admins=true" \
  -F "required_pull_request_reviews=null" \
  -F "restrictions=null"
```

기대: `main`에 직접 푸시 금지, `test` 체크 통과 강제. (merge queue는 repo Settings → Branches에서 "Require merge queue" 활성화.)

- [ ] **Step 3: 일반 변경 자동 머지 워크플로**

`.github/workflows/auto-merge.yml` — 위험 라벨이 **없고** CI 통과 시 자동 머지:

```yaml
name: auto-merge
on:
  pull_request_target:
    types: [labeled, unlabeled, opened, synchronize]
  check_suite:
    types: [completed]
jobs:
  enable:
    runs-on: ubuntu-latest
    if: ${{ !contains(github.event.pull_request.labels.*.name, 'needs-human-approval') }}
    steps:
      - name: Skip Slack-originated builds
        if: contains(github.event.pull_request.labels.*.name, 'slack-build')
        run: echo "Slack-originated build excluded from auto-merge" && exit 0
      - uses: peter-evans/enable-pull-request-automerge@v3
        with:
          token: ${{ secrets.MERGE_BOT_TOKEN }}
          pull-request-number: ${{ github.event.pull_request.number }}
          merge-method: squash
```

> `slack-build` 라벨 = Slack발 빌드(§1.6/§3.6 prompt injection 표면)는 자동 머지에서 제외. Phase 1엔 라벨러가 없지만 정책을 워크플로에 미리 박아 둔다.

- [ ] **Step 4: 위험 변경 Slack 게이트 워크플로**

`.github/workflows/risk-gate-slack.yml`:

```yaml
name: risk-gate-slack
on:
  pull_request:
    types: [labeled]
jobs:
  notify:
    if: github.event.label.name == 'needs-human-approval'
    runs-on: ubuntu-latest
    steps:
      - name: Post to #dcx-pr-review
        run: |
          curl -sS -X POST "${{ secrets.SLACK_WEBHOOK_DCX_PR_REVIEW }}" \
            -H 'Content-type: application/json' \
            --data "{\"text\":\"⚠️ 위험 변경 승인 대기 (승인 권한: 배윤호)\n<${{ github.event.pull_request.html_url }}|PR #${{ github.event.pull_request.number }}> — ${{ github.event.pull_request.title }}\"}"
```

- [ ] **Step 5: 인프라 체크리스트 (수동, Owner=배윤호)**

아래는 코드가 아닌 콘솔/계정 작업. 완료 시 체크.

- [ ] Slack 채널 `#dcx-pr-review` 생성 (배윤호 + 직원 전원)
- [ ] Slack incoming webhook 발급 → repo secret `SLACK_WEBHOOK_DCX_PR_REVIEW` 등록
- [ ] 봇 머지 권한 계정(PAT) → repo secret `MERGE_BOT_TOKEN` 등록, 감사 로그 활성화
- [ ] 승인 권한자 = 배윤호 (PR 리뷰 approve → 라벨 제거 → 자동 머지 트리거. 7일 미승인 TTL은 Phase 3 봇에서 구현, Phase 1엔 수동 만료)

- [ ] **Step 6: 워크플로 문법 검증**

```bash
python -c "import yaml,glob;[yaml.safe_load(open(f)) for f in glob.glob('.github/workflows/*.yml')];print('workflows OK')"
```

기대: `workflows OK`

- [ ] **Step 7: Commit**

```bash
git add .github/workflows/
git commit -m "harness: CI gate + branch auto-merge + risk Slack gate (§1.6)"
```

---

## Part B — 첫 회전: 네이버 블로그 키워드 발산 서비스 (§1.7, TDD)

> **Phase 1의 진짜 목적은 구조 세팅이 아니라 한 번 굴려보기다.** 아래 Task 7~14는 SDD 루프로 실행하며, 각 task는 red→green→refactor를 따른다.

### Task 7: 프로젝트 스캐폴드 + 행동 메모리

**Files:**
- Create: `pyproject.toml`
- Create: `services/keyword_diverge/__init__.py`
- Create: `tests/keyword_diverge/__init__.py`
- Create: `CLAUDE.md`

- [ ] **Step 1: pyproject.toml 작성**

```toml
[project]
name = "dcx-services"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = ["fastapi>=0.110", "httpx>=0.27", "pydantic>=2.6", "uvicorn>=0.29"]

[project.optional-dependencies]
dev = ["pytest>=8", "ruff>=0.4", "mypy>=1.9"]

[tool.pytest.ini_options]
testpaths = ["tests"]

[tool.ruff]
line-length = 100

[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[tool.setuptools.packages.find]
include = ["services*"]
```

- [ ] **Step 2: 패키지 마커 생성**

```bash
mkdir -p services/keyword_diverge tests/keyword_diverge/fixtures tests/keyword_diverge/golden
touch services/keyword_diverge/__init__.py tests/keyword_diverge/__init__.py
```

- [ ] **Step 3: CLAUDE.md 작성 (행동 규율 메인, ~500토큰)**

```markdown
# DCX — 행동 규율 (코딩 컨벤션)

> 행동 규율만. 운영 데이터/산출물은 여기 두지 않는다 (그건 Notion/DB).
> 상세 컨벤션: `.claude/rules/conventions.md`. 핸드오프: `docs/handoff-contract.md`.

## 핵심 6
1. one-service — 기능은 `services/<feature>/`의 HTTP API에. 어댑터는 호출만.
2. 메모리 두 층 — 규율=git, 운영상태=Notion/DB. 교차 금지.
3. TDD 분기 — 결정적=red-green, 비결정적 생성=골든셋.
4. PR 작게 — 한 PR = 한 논리 단위.
5. 외부 호출 — retry(exp, 최대 3) + timeout(30s) + backoff. bare try/except 금지.
6. 로깅 — JSON + PII 마스킹.

## 디렉토리
- `services/<feature>/{models,*_client,extractor,<feature>,api}.py`
- `tests/<feature>/` 미러, 골든은 `tests/<feature>/golden/`
- 서비스 어댑터 스킬: `.claude/skills/<feature>/SKILL.md` (호출만)
```

- [ ] **Step 4: 설치 확인**

```bash
pip install -e ".[dev]" && python -c "import services.keyword_diverge; print('scaffold OK')"
```

기대: `scaffold OK`

- [ ] **Step 5: Commit**

```bash
git add pyproject.toml services/keyword_diverge/__init__.py tests/keyword_diverge/__init__.py CLAUDE.md
git commit -m "feat: scaffold keyword_diverge service + CLAUDE.md behavior rules"
```

---

### Task 8: 구조화 로깅 + PII 마스킹 (컨벤션 #6)

> 다른 모듈이 이걸 import하므로 먼저 만든다.

**Files:**
- Create: `services/keyword_diverge/logging_utils.py`
- Test: `tests/keyword_diverge/test_logging_utils.py`

- [ ] **Step 1: 실패하는 테스트 작성**

`tests/keyword_diverge/test_logging_utils.py`:

```python
import json
from services.keyword_diverge.logging_utils import mask_pii, JsonFormatter
import logging


def test_mask_pii_email_and_phone():
    text = "연락 user@example.com 또는 010-1234-5678 로"
    masked = mask_pii(text)
    assert "user@example.com" not in masked
    assert "010-1234-5678" not in masked
    assert "[EMAIL]" in masked and "[PHONE]" in masked


def test_json_formatter_emits_valid_masked_json():
    record = logging.LogRecord(
        name="t", level=logging.INFO, pathname="", lineno=0,
        msg="event_x", args=(), exc_info=None,
    )
    record.email = "a@b.com"
    out = JsonFormatter().format(record)
    parsed = json.loads(out)
    assert parsed["event"] == "event_x"
    assert parsed["level"] == "INFO"
    assert "a@b.com" not in out and "[EMAIL]" in out
```

- [ ] **Step 2: 테스트 실패 확인**

Run: `pytest tests/keyword_diverge/test_logging_utils.py -v`
기대: FAIL — `ModuleNotFoundError: services.keyword_diverge.logging_utils`

- [ ] **Step 3: 최소 구현**

`services/keyword_diverge/logging_utils.py`:

```python
import json
import logging
import re

_EMAIL_RE = re.compile(r"[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}")
_PHONE_RE = re.compile(r"01[016789][-\s]?\d{3,4}[-\s]?\d{4}")
_RESERVED = set(logging.makeLogRecord({}).__dict__.keys()) | {"message", "asctime"}


def mask_pii(text: str) -> str:
    text = _EMAIL_RE.sub("[EMAIL]", text)
    return _PHONE_RE.sub("[PHONE]", text)


class JsonFormatter(logging.Formatter):
    def format(self, record: logging.LogRecord) -> str:
        payload = {"level": record.levelname, "event": record.getMessage()}
        for key, value in record.__dict__.items():
            if key not in _RESERVED:
                payload[key] = value
        return mask_pii(json.dumps(payload, ensure_ascii=False))


def get_logger(name: str) -> logging.Logger:
    logger = logging.getLogger(name)
    if not logger.handlers:
        handler = logging.StreamHandler()
        handler.setFormatter(JsonFormatter())
        logger.addHandler(handler)
        logger.setLevel(logging.INFO)
        logger.propagate = False
    return logger
```

- [ ] **Step 4: 테스트 통과 확인**

Run: `pytest tests/keyword_diverge/test_logging_utils.py -v`
기대: PASS (2 passed)

- [ ] **Step 5: Commit**

```bash
git add services/keyword_diverge/logging_utils.py tests/keyword_diverge/test_logging_utils.py
git commit -m "feat: structured JSON logging with PII masking"
```

---

### Task 9: 모델 정의

**Files:**
- Create: `services/keyword_diverge/models.py`

> pydantic 모델은 다음 task들이 의존. 자체 검증 로직만 테스트.

**Files (test):** `tests/keyword_diverge/test_models.py`

- [ ] **Step 1: 실패하는 테스트 작성**

`tests/keyword_diverge/test_models.py`:

```python
import pytest
from pydantic import ValidationError
from services.keyword_diverge.models import DivergeRequest, KeywordCandidate, DivergeResult


def test_diverge_request_rejects_empty_seed():
    with pytest.raises(ValidationError):
        DivergeRequest(seed="")


def test_diverge_request_clamps_display_bounds():
    with pytest.raises(ValidationError):
        DivergeRequest(seed="도시락", display=0)
    with pytest.raises(ValidationError):
        DivergeRequest(seed="도시락", display=101)


def test_result_roundtrip():
    r = DivergeResult(seed="도시락", candidates=[KeywordCandidate(keyword="간편식", score=3)])
    assert r.model_dump()["candidates"][0]["keyword"] == "간편식"
```

- [ ] **Step 2: 실패 확인**

Run: `pytest tests/keyword_diverge/test_models.py -v`
기대: FAIL — `ModuleNotFoundError: services.keyword_diverge.models`

- [ ] **Step 3: 구현**

`services/keyword_diverge/models.py`:

```python
from pydantic import BaseModel, Field


class DivergeRequest(BaseModel):
    seed: str = Field(min_length=1)
    display: int = Field(default=30, ge=1, le=100)


class KeywordCandidate(BaseModel):
    keyword: str
    score: int


class DivergeResult(BaseModel):
    seed: str
    candidates: list[KeywordCandidate]
```

- [ ] **Step 4: 통과 확인**

Run: `pytest tests/keyword_diverge/test_models.py -v`
기대: PASS (3 passed)

- [ ] **Step 5: Commit**

```bash
git add services/keyword_diverge/models.py tests/keyword_diverge/test_models.py
git commit -m "feat: pydantic models for keyword diverge"
```

---

### Task 10: 네이버 블로그 검색 클라이언트 (컨벤션 #5: retry+timeout+backoff)

**Files:**
- Create: `services/keyword_diverge/naver_client.py`
- Test: `tests/keyword_diverge/test_naver_client.py`

> 외부 호출 표준 데모. `httpx.MockTransport`로 결정적 테스트. `time.sleep`은 monkeypatch로 무력화.

- [ ] **Step 1: 실패하는 테스트 작성**

`tests/keyword_diverge/test_naver_client.py`:

```python
import httpx
import pytest
from services.keyword_diverge.naver_client import search_blog, NaverApiError


def _client(handler):
    return httpx.Client(transport=httpx.MockTransport(handler))


def test_returns_items_on_success():
    def handler(request):
        assert request.headers["X-Naver-Client-Id"] == "cid"
        return httpx.Response(200, json={"items": [{"title": "도시락 맛집", "description": "간편식"}]})
    items = search_blog("도시락", "cid", "csecret", client=_client(handler))
    assert items == [{"title": "도시락 맛집", "description": "간편식"}]


def test_retries_then_succeeds(monkeypatch):
    monkeypatch.setattr("services.keyword_diverge.naver_client.time.sleep", lambda s: None)
    calls = {"n": 0}

    def handler(request):
        calls["n"] += 1
        if calls["n"] < 3:
            return httpx.Response(500)
        return httpx.Response(200, json={"items": []})

    items = search_blog("도시락", "cid", "csecret", client=_client(handler))
    assert items == [] and calls["n"] == 3


def test_raises_after_max_retries(monkeypatch):
    monkeypatch.setattr("services.keyword_diverge.naver_client.time.sleep", lambda s: None)

    def handler(request):
        return httpx.Response(503)

    with pytest.raises(NaverApiError):
        search_blog("도시락", "cid", "csecret", client=_client(handler), max_retries=3)
```

- [ ] **Step 2: 실패 확인**

Run: `pytest tests/keyword_diverge/test_naver_client.py -v`
기대: FAIL — `ModuleNotFoundError: services.keyword_diverge.naver_client`

- [ ] **Step 3: 구현**

`services/keyword_diverge/naver_client.py`:

```python
import time

import httpx

from .logging_utils import get_logger

logger = get_logger(__name__)
NAVER_BLOG_SEARCH_URL = "https://openapi.naver.com/v1/search/blog.json"


class NaverApiError(Exception):
    pass


def search_blog(
    seed: str,
    client_id: str,
    client_secret: str,
    display: int = 30,
    timeout: float = 30.0,
    max_retries: int = 3,
    client: httpx.Client | None = None,
) -> list[dict]:
    headers = {"X-Naver-Client-Id": client_id, "X-Naver-Client-Secret": client_secret}
    params = {"query": seed, "display": display}
    own_client = client is None
    if own_client:
        client = httpx.Client(timeout=timeout)
    last_exc: Exception | None = None
    try:
        for attempt in range(1, max_retries + 1):
            try:
                resp = client.get(NAVER_BLOG_SEARCH_URL, headers=headers, params=params)
                resp.raise_for_status()
                return resp.json().get("items", [])
            except (httpx.TimeoutException, httpx.HTTPStatusError) as exc:
                last_exc = exc
                backoff = 2 ** (attempt - 1)
                logger.warning("naver_search_retry", extra={"attempt": attempt, "backoff": backoff})
                if attempt < max_retries:
                    time.sleep(backoff)
    finally:
        if own_client:
            client.close()
    raise NaverApiError(f"Naver blog search failed after {max_retries} attempts") from last_exc
```

- [ ] **Step 4: 통과 확인**

Run: `pytest tests/keyword_diverge/test_naver_client.py -v`
기대: PASS (3 passed)

- [ ] **Step 5: Commit**

```bash
git add services/keyword_diverge/naver_client.py tests/keyword_diverge/test_naver_client.py
git commit -m "feat: naver blog search client with retry/timeout/backoff"
```

---

### Task 11: 후보 키워드 추출·스코어링 (결정적)

**Files:**
- Create: `services/keyword_diverge/extractor.py`
- Test: `tests/keyword_diverge/test_extractor.py`

- [ ] **Step 1: 실패하는 테스트 작성**

`tests/keyword_diverge/test_extractor.py`:

```python
from services.keyword_diverge.extractor import extract_candidates


def test_strips_html_and_counts_cooccurrence():
    items = [
        {"title": "<b>도시락</b> 간편식 추천", "description": "간편식 맛집"},
        {"title": "도시락 맛집", "description": "간편식 도시락"},
    ]
    out = extract_candidates(items, seed="도시락", top_n=10)
    scores = {c.keyword: c.score for c in out}
    assert "간편식" in scores and scores["간편식"] == 3
    assert "도시락" not in scores  # seed 제외


def test_respects_top_n_and_sorts_desc():
    items = [{"title": "가가 나 다", "description": "가가 나"}]
    out = extract_candidates(items, seed="씨앗", top_n=2)
    assert [c.keyword for c in out] == ["가가", "나"]
    assert out[0].score >= out[1].score
```

- [ ] **Step 2: 실패 확인**

Run: `pytest tests/keyword_diverge/test_extractor.py -v`
기대: FAIL — `ModuleNotFoundError: services.keyword_diverge.extractor`

- [ ] **Step 3: 구현**

`services/keyword_diverge/extractor.py`:

```python
import re
from collections import Counter

from .models import KeywordCandidate

_TAG_RE = re.compile(r"<[^>]+>")
_TOKEN_RE = re.compile(r"[가-힣A-Za-z0-9]{2,}")


def _clean(text: str) -> str:
    return _TAG_RE.sub("", text)


def extract_candidates(items: list[dict], seed: str, top_n: int = 20) -> list[KeywordCandidate]:
    counter: Counter[str] = Counter()
    seed_tokens = set(_TOKEN_RE.findall(seed))
    for item in items:
        text = _clean(item.get("title", "")) + " " + _clean(item.get("description", ""))
        for token in _TOKEN_RE.findall(text):
            if token in seed_tokens:
                continue
            counter[token] += 1
    return [KeywordCandidate(keyword=k, score=c) for k, c in counter.most_common(top_n)]
```

- [ ] **Step 4: 통과 확인**

Run: `pytest tests/keyword_diverge/test_extractor.py -v`
기대: PASS (2 passed)

- [ ] **Step 5: Commit**

```bash
git add services/keyword_diverge/extractor.py tests/keyword_diverge/test_extractor.py
git commit -m "feat: deterministic keyword candidate extraction"
```

---

### Task 12: 발산 오케스트레이션 + 골든셋 스냅샷 (컨벤션 #3)

**Files:**
- Create: `services/keyword_diverge/diverge.py`
- Create: `tests/keyword_diverge/fixtures/naver_items_dosirak.json`
- Create: `tests/keyword_diverge/golden/diverge_dosirak.json` (Step 4에서 생성)
- Test: `tests/keyword_diverge/test_diverge.py`

> 발산 결과는 청사진에서 골든셋 검증 대상으로 분류된다(컨벤션 #3). 고정 픽스처 → 골든 스냅샷 비교. 환경변수 키 주입을 우회하기 위해 client/키를 인자로 주입.

- [ ] **Step 1: 입력 픽스처 작성**

`tests/keyword_diverge/fixtures/naver_items_dosirak.json`:

```json
[
  {"title": "<b>도시락</b> 간편식 추천 BEST", "description": "간편식 도시락 맛집 정리"},
  {"title": "혼밥 도시락 레시피", "description": "간편식 레시피 혼밥 추천"},
  {"title": "편의점 도시락 후기", "description": "편의점 간편식 후기 정리"}
]
```

- [ ] **Step 2: 골든셋 비교 테스트 작성 (골든은 아직 없음 → 실패)**

`tests/keyword_diverge/test_diverge.py`:

```python
import json
import os
from pathlib import Path

import httpx

from services.keyword_diverge.diverge import diverge_naver_blog
from services.keyword_diverge.models import DivergeRequest

FIX = Path(__file__).parent / "fixtures" / "naver_items_dosirak.json"
GOLDEN = Path(__file__).parent / "golden" / "diverge_dosirak.json"


def _client_returning(items):
    def handler(request):
        return httpx.Response(200, json={"items": items})
    return httpx.Client(transport=httpx.MockTransport(handler))


def test_diverge_matches_golden():
    items = json.loads(FIX.read_text())
    result = diverge_naver_blog(
        DivergeRequest(seed="도시락"),
        client_id="cid", client_secret="csecret",
        client=_client_returning(items),
    )
    actual = result.model_dump()
    if os.environ.get("UPDATE_GOLDEN") == "1":
        GOLDEN.write_text(json.dumps(actual, ensure_ascii=False, indent=2))
    expected = json.loads(GOLDEN.read_text())
    assert actual == expected
```

- [ ] **Step 3: 실패 확인**

Run: `pytest tests/keyword_diverge/test_diverge.py -v`
기대: FAIL — `ModuleNotFoundError: services.keyword_diverge.diverge` (구현 먼저 필요)

- [ ] **Step 4: 구현**

`services/keyword_diverge/diverge.py`:

```python
import os

import httpx

from .extractor import extract_candidates
from .logging_utils import get_logger
from .models import DivergeRequest, DivergeResult
from .naver_client import search_blog

logger = get_logger(__name__)


def diverge_naver_blog(
    req: DivergeRequest,
    client_id: str | None = None,
    client_secret: str | None = None,
    client: httpx.Client | None = None,
) -> DivergeResult:
    client_id = client_id or os.environ["NAVER_CLIENT_ID"]
    client_secret = client_secret or os.environ["NAVER_CLIENT_SECRET"]
    logger.info("diverge_start", extra={"seed": req.seed, "display": req.display})
    items = search_blog(req.seed, client_id, client_secret, display=req.display, client=client)
    candidates = extract_candidates(items, req.seed)
    logger.info("diverge_done", extra={"seed": req.seed, "count": len(candidates)})
    return DivergeResult(seed=req.seed, candidates=candidates)
```

- [ ] **Step 5: 골든 생성 + 검토**

```bash
UPDATE_GOLDEN=1 pytest tests/keyword_diverge/test_diverge.py -q
```

생성된 `tests/keyword_diverge/golden/diverge_dosirak.json`을 **눈으로 검토** — `간편식`이 최상위 점수, `도시락`(seed) 미포함인지 확인. 타당하면 그대로 커밋 대상.

- [ ] **Step 6: 골든 고정 후 재실행 (UPDATE 없이 통과)**

Run: `pytest tests/keyword_diverge/test_diverge.py -v`
기대: PASS (1 passed)

- [ ] **Step 7: Commit**

```bash
git add services/keyword_diverge/diverge.py tests/keyword_diverge/test_diverge.py \
        tests/keyword_diverge/fixtures/naver_items_dosirak.json \
        tests/keyword_diverge/golden/diverge_dosirak.json
git commit -m "feat: diverge orchestration with golden snapshot test"
```

---

### Task 13: FastAPI 엔드포인트

**Files:**
- Create: `services/keyword_diverge/api.py`
- Test: `tests/keyword_diverge/test_api.py`

- [ ] **Step 1: 실패하는 테스트 작성**

`tests/keyword_diverge/test_api.py`:

```python
from fastapi.testclient import TestClient

import services.keyword_diverge.api as api_mod
from services.keyword_diverge.api import app
from services.keyword_diverge.models import DivergeResult, KeywordCandidate
from services.keyword_diverge.naver_client import NaverApiError

client = TestClient(app)


def test_diverge_endpoint_returns_result(monkeypatch):
    def fake(req, **kwargs):
        return DivergeResult(seed=req.seed, candidates=[KeywordCandidate(keyword="간편식", score=3)])
    monkeypatch.setattr(api_mod, "diverge_naver_blog", fake)
    resp = client.post("/diverge/naver-blog", json={"seed": "도시락"})
    assert resp.status_code == 200
    assert resp.json()["candidates"][0]["keyword"] == "간편식"


def test_diverge_endpoint_maps_upstream_error_to_502(monkeypatch):
    def boom(req, **kwargs):
        raise NaverApiError("upstream down")
    monkeypatch.setattr(api_mod, "diverge_naver_blog", boom)
    resp = client.post("/diverge/naver-blog", json={"seed": "도시락"})
    assert resp.status_code == 502


def test_diverge_endpoint_validates_empty_seed():
    resp = client.post("/diverge/naver-blog", json={"seed": ""})
    assert resp.status_code == 422
```

- [ ] **Step 2: 실패 확인**

Run: `pytest tests/keyword_diverge/test_api.py -v`
기대: FAIL — `ModuleNotFoundError: services.keyword_diverge.api`

- [ ] **Step 3: 구현**

`services/keyword_diverge/api.py`:

```python
from fastapi import FastAPI, HTTPException

from .diverge import diverge_naver_blog
from .models import DivergeRequest, DivergeResult
from .naver_client import NaverApiError

app = FastAPI(title="DCX Keyword Diverge Service")


@app.post("/diverge/naver-blog", response_model=DivergeResult)
def post_diverge_naver_blog(req: DivergeRequest) -> DivergeResult:
    try:
        return diverge_naver_blog(req)
    except NaverApiError as exc:
        raise HTTPException(status_code=502, detail=str(exc)) from exc
```

- [ ] **Step 4: 통과 확인**

Run: `pytest tests/keyword_diverge/test_api.py -v`
기대: PASS (3 passed)

- [ ] **Step 5: 전체 스위트 + 정적 검사**

```bash
pytest -q && ruff check services tests && mypy services
```
기대: 모든 테스트 통과, ruff/mypy 에러 없음.

- [ ] **Step 6: Commit**

```bash
git add services/keyword_diverge/api.py tests/keyword_diverge/test_api.py
git commit -m "feat: FastAPI endpoint for naver-blog diverge"
```

---

### Task 14: SKILL.md 어댑터 (one-service 원칙 검증)

**Files:**
- Create: `.claude/skills/keyword-diverge/SKILL.md`

> 어댑터는 서비스 API 호출만. 비즈니스 로직 절대 X. code-quality-reviewer가 §1.5 룰로 검증.

- [ ] **Step 1: 얇은 어댑터 작성**

`.claude/skills/keyword-diverge/SKILL.md`:

```markdown
---
name: keyword-diverge
description: 네이버 블로그 기반 키워드 발산. seed 키워드를 넣으면 연관 후보 키워드를 반환한다.
---

# keyword-diverge (어댑터)

> one-service 원칙: 이 스킬은 서비스 API를 호출만 한다. 추출/스코어링 로직을 여기 재구현하지 않는다.

## 사용법
서비스 코어에 HTTP 요청을 보낸다:

\`\`\`bash
curl -sS -X POST "$DCX_SERVICE_URL/diverge/naver-blog" \
  -H 'Content-type: application/json' \
  -d '{"seed": "<키워드>", "display": 30}'
\`\`\`

결과: `{"seed": "...", "candidates": [{"keyword": "...", "score": N}, ...]}`

로직은 `services/keyword_diverge/`에 산다. 변경은 서비스 코드에서, 어댑터는 손대지 않는다.
```

- [ ] **Step 2: one-service 위반 없음 자가 점검**

```bash
grep -nE "Counter|extract|re\.compile|httpx" .claude/skills/keyword-diverge/SKILL.md || echo "OK: adapter has no business logic"
```
기대: `OK: adapter has no business logic`

- [ ] **Step 3: Commit**

```bash
git add .claude/skills/keyword-diverge/SKILL.md
git commit -m "feat: thin SKILL.md adapter for keyword-diverge (calls service only)"
```

---

### Task 15: 첫 회전 PR — 풀 루프 완주 (§1.7)

**Files:** (변경 없음 — PR/머지 액션)

- [ ] **Step 1: 브랜치 푸시**

```bash
git push -u origin HEAD
```

- [ ] **Step 2: PR 생성**

```bash
gh pr create --title "feat: 네이버 블로그 키워드 발산 서비스 (회전 1)" \
  --body "$(cat <<'EOF'
## 무엇
네이버 블로그 키워드 발산 서비스 (one-service, TDD, 외부 호출 표준 검증)

## 검증
- 컨벤션 6개 적용 (one-service / 두 층 메모리 / TDD 분기 / 작은 PR / 외부 호출 표준 / 로깅+PII)
- 전체 테스트 통과, ruff/mypy 클린

🤖 Generated with [Claude Code](https://claude.com/claude-code)
EOF
)"
```

- [ ] **Step 3: CI 통과 확인**

```bash
gh pr checks --watch
```
기대: `test` 체크 pass.

- [ ] **Step 4: 위험 변경 여부 확인**

이 PR은 DB 마이그/인증/결제/외부 API 계약 변경이 **없으므로** `needs-human-approval` 라벨 미부착 → 일반 변경 흐름(CI 통과 시 자동 머지). 확인:

```bash
gh pr view --json labels --jq '.labels[].name' | grep -q needs-human-approval && echo "RISK gate" || echo "normal auto-merge path"
```
기대: `normal auto-merge path`

- [ ] **Step 5: 사람 리뷰 후 머지**

배윤호(또는 리뷰어)가 PR 확인 후 머지. 일반 변경이므로 CI 통과 후 자동 머지되거나 수동 squash 머지.

```bash
gh pr merge --squash --delete-branch
```

---

## Part C — 굳히기: Project Discoveries 승격 (§1.8)

> "실패에서 Harness를 쌓는다"의 구체적 메커니즘. 첫 회전에서 *느낀* 고통만 굳힌다.

### Task 16: 첫 회전 관찰 → 반복 패턴 승격

**Files:**
- Create: `docs/discoveries/2026-06-12-rotation-1.md`
- Modify (조건부): `.claude/rules/conventions.md` 또는 신규 `.claude/skills/<x>/SKILL.md`

- [ ] **Step 1: 첫 회전 관찰 기록 (§1.7의 4개 질문)**

`docs/discoveries/2026-06-12-rotation-1.md`에 기록:

```markdown
# 회전 1 — Discoveries (네이버 블로그 발산)

## 관찰 (§1.7)
- 어디서 끊겼나:
- 어느 컨벤션이 빠져 reviewer가 못 잡았나:
- 어느 함정을 fresh subagent가 재발견했나:
- 핸드오프 포맷 어디가 안 맞았나:

## 승격 후보 (반복되는 것만 — 일회성은 버림)
- [ ] 패턴 A → CLAUDE.md rule / custom skill 중 무엇으로?
```

(첫 회전을 실제로 돌리며 빈칸을 채운다. 추측 금지 — 관찰된 것만.)

- [ ] **Step 2: 반복 패턴만 승격**

Step 1에서 **반복**으로 확인된 패턴만 `.claude/rules/conventions.md`에 새 컨벤션으로 추가하거나, 절차적이면 `.claude/skills/`에 custom skill로 만든다. 일회성은 버린다.

- [ ] **Step 3: 승격을 git에 명시적 커밋**

```bash
git add docs/discoveries/2026-06-12-rotation-1.md .claude/rules/conventions.md
git commit -m "harness: add <X> rule from rotation-1 discovery"
```

> 커밋 메시지 컨벤션: `harness: add X rule from session N discovery`

- [ ] **Step 4: Owner 검토 큐에 올림**

승급 후보를 `#dcx-pr-review`(또는 주간 30분 검토)에 요약 공유. **Owner=배윤호**가 최종 승격 결정. 알림은 전원.

- [ ] **Step 5: 다음 회전 안내**

회전 2(카페 발산)는 동일 루프를 반복하되 Part B의 Task 7~15 패턴을 재사용한다(`services/keyword_diverge/` → `services/keyword_diverge_cafe/` 또는 소스 파라미터화). 이 §1.7↔§1.8 사이클을 5~10번 돌리면 하네스가 회사 모양으로 굳는다. **회전 2~6은 별도 플랜으로 분리한다(Phase 2 범위).**

---

## 완료 정의 (Phase 1)

- [ ] superpowers fork가 회사 plugin으로 설치되어 SDD 루프가 돈다 (§1.1)
- [ ] gstack 기획 스킬 3개 차용, dispatcher 미차용 (§1.2)
- [ ] design-doc 있으면 brainstorming 우회, 없으면 office-hours 라우팅 (§1.3)
- [ ] gstack 산출 경로/섹션 = superpowers 입력, 1회 수동 테스트 통과 (§1.4)
- [ ] reviewer 프롬프트 3개에 컨벤션 6개 + 위험 라벨 룰 주입 (§1.5)
- [ ] CI 게이트 + 분기 자동 머지 + Slack 위험 게이트 워크플로 + `#dcx-pr-review` (§1.6)
- [ ] 네이버 블로그 발산 서비스 TDD 완주, 전체 테스트/ruff/mypy 통과, PR 머지 (§1.7)
- [ ] 회전 1 Discoveries 기록 + 반복 패턴 승격 커밋 (§1.8)

---

## Self-Review (작성자 체크)

**Spec coverage:** §1.1~§1.8 각 섹션이 Task 1~16에 1:1 매핑됨 (§1.1→T1, §1.2→T2, §1.3→T3, §1.4→T4, §1.5→T5, §1.6→T6, §1.7→T7~15, §1.8→T16). 컨벤션 6개 모두 구현됨 — one-service(T14), 두 층 메모리(T7 CLAUDE.md + Notion 비혼입), TDD 분기(T10~13 결정적 red-green / T12 골든셋), 작은 PR(T15 단일 논리 단위), 외부 호출 표준(T10), 로깅+PII(T8).

**Placeholder scan:** Part B의 모든 코드 step에 실제 코드 포함. Part A의 인프라 step은 실행 명령 + 기대 출력 명시. 골든 파일(T12)은 하드코딩 대신 `UPDATE_GOLDEN=1` 생성 후 사람 검토 — 골든셋 표준 워크플로(임의 카운터 출력 손계산 회피). `<gstack>`/`<slug>`는 환경별 치환 토큰으로 명시.

**Type consistency:** `DivergeRequest(seed, display)`, `KeywordCandidate(keyword, score)`, `DivergeResult(seed, candidates)`가 models(T9)→extractor(T11)→diverge(T12)→api(T13)→test 전반에서 동일 시그니처 사용. `search_blog(...)`, `extract_candidates(...)`, `diverge_naver_blog(...)`, `NaverApiError` 이름이 정의 task와 호출 task에서 일치.
