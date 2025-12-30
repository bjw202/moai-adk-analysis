# MoAI-ADK 동작 구조 분석 보고서

## 1. 개요

**MoAI-ADK (Agentic Development Kit)**는 Claude Code 위에서 동작하는 AI 에이전트 기반 개발 프레임워크입니다. SPEC-First 개발 방법론과 TDD(Test-Driven Development)를 결합하여 체계적인 소프트웨어 개발 워크플로우를 제공합니다.

### 핵심 특징
- **SPEC-First 개발**: 명확한 명세서(EARS 포맷)로 시작하는 개발 방법론
- **TDD 강제**: RED-GREEN-REFACTOR 사이클 자동화
- **AI 오케스트레이션**: Mr.Alfred가 24개의 전문 AI 에이전트를 지휘
- **TRUST 5 품질 보증**: Test, Readable, Unified, Secured, Trackable

---

## 2. 프로젝트 구조

```
moai-analysis/
├── .claude/                    # Claude Code 설정 디렉토리
│   ├── agents/moai/           # 24개의 전문 에이전트 정의
│   ├── commands/moai/         # 5개의 슬래시 커맨드
│   ├── hooks/moai/            # 세션 훅 (시작/종료)
│   ├── output-styles/moai/    # 출력 스타일 (R2-D2, Yoda)
│   ├── skills/                # 47개의 스킬 라이브러리
│   └── settings.json          # Claude Code 설정
├── .moai/                     # MoAI-ADK 런타임 설정
│   ├── config/                # 프로젝트 설정 파일들
│   │   ├── sections/          # 모듈화된 설정 (user, language, git 등)
│   │   └── questions/         # 설정 질문 탭 정의
│   ├── memory/                # 세션 메모리
│   ├── cache/                 # 캐시 데이터
│   └── specs/                 # SPEC 문서 저장소
├── CLAUDE.md                  # Mr. Alfred 실행 지침서
└── README.ko.md               # 프레임워크 사용 가이드
```

---

## 3. 아키텍처 계층 구조

### 3.1 4계층 아키텍처

```
┌─────────────────────────────────────────────────────────────┐
│                    사용자 인터페이스                          │
│                  (Claude Code CLI)                          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              LAYER 1: Mr. Alfred (오케스트레이터)            │
│   ┌─────────────────────────────────────────────────────┐   │
│   │  CLAUDE.md - 실행 지침서                             │   │
│   │  • 3단계 실행 모델: 이해 → 계획 → 실행               │   │
│   │  • 에이전트 위임 전략                                │   │
│   │  • 언어 설정 및 개인화                               │   │
│   └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              LAYER 2: Commands (슬래시 커맨드)               │
│   ┌─────────────────────────────────────────────────────┐   │
│   │  /moai:0-project  - 프로젝트 초기화                  │   │
│   │  /moai:1-plan     - SPEC 작성 (Plan)                │   │
│   │  /moai:2-run      - TDD 구현 (Run)                  │   │
│   │  /moai:3-sync     - 문서 동기화 (Sync)               │   │
│   │  /moai:9-feedback - 피드백 제출                      │   │
│   └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              LAYER 3: Agents (전문 에이전트)                 │
│   ┌─────────────────────────────────────────────────────┐   │
│   │  5-Tier 에이전트 계층:                               │   │
│   │  • Tier 1: Domain Experts (7개)                     │   │
│   │  • Tier 2: Workflow Managers (8개)                  │   │
│   │  • Tier 3: Meta-generators (4개)                    │   │
│   │  • Tier 4: MCP Integrators (5개)                    │   │
│   │  • Tier 5: AI Services (1개)                        │   │
│   └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              LAYER 4: Skills (지식 라이브러리)               │
│   ┌─────────────────────────────────────────────────────┐   │
│   │  47개 스킬 카테고리:                                 │   │
│   │  • moai-foundation-*  - 핵심 원칙 및 패턴           │   │
│   │  • moai-lang-*        - 프로그래밍 언어별 지식       │   │
│   │  • moai-domain-*      - 도메인 전문 지식            │   │
│   │  • moai-platform-*    - 플랫폼 통합 가이드          │   │
│   │  • moai-workflow-*    - 워크플로우 패턴             │   │
│   └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. Mr. Alfred 실행 모델

### 4.1 3단계 실행 모델

Mr. Alfred는 CLAUDE.md에 정의된 규칙에 따라 모든 작업을 전문 에이전트에게 위임합니다.

```
┌─────────────────────────────────────────────────────────────┐
│                     STEP 1: Understand                       │
│  • 사용자 요청 복잡도 및 범위 분석                           │
│  • 모호한 요구사항 AskUserQuestion으로 명확화                │
│  • 필요한 Skills 동적 로드                                   │
│  • 웹 검색 요구사항 확인                                     │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                       STEP 2: Plan                           │
│  • Plan 서브에이전트를 통한 작업 계획                        │
│  • 최적 에이전트 선택 전략 수립                              │
│  • 작업 분해 및 실행 순서 결정                               │
│  • 사용자 승인 요청                                          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      STEP 3: Execute                         │
│  • 승인된 계획에 따라 에이전트 명시적 호출                   │
│  • 에이전트 실행 모니터링 및 조정                            │
│  • 완료된 작업 결과 통합                                     │
│  • 사용자 언어로 최종 보고                                   │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 핵심 규칙 [HARD]

| 규칙 | 설명 | 이유 |
|------|------|------|
| 완전 위임 | 모든 작업은 전문 에이전트에게 위임 | 전문화된 에이전트가 도메인 지식과 최적화된 도구 접근 보유 |
| 직접 도구 사용 금지 | Alfred는 직접 도구를 사용하지 않음 | 에이전트 생태계 우회 방지 |
| 언어 인식 응답 | 사용자 언어로 응답, 내부는 영어 | 사용자 이해도 극대화 |

---

## 5. 에이전트 시스템 (5-Tier)

### 5.1 Tier 1: Domain Experts (도메인 전문가)

| 에이전트 | 역할 | 사용 시기 |
|----------|------|----------|
| expert-backend | 백엔드 아키텍처, API 개발 | API 설계, 서버 구현 필요 시 |
| expert-frontend | 프론트엔드, React/Vue 구현 | UI 컴포넌트, 상태 관리 필요 시 |
| expert-database | 데이터베이스 설계, 최적화 | 스키마 설계, 쿼리 최적화 필요 시 |
| expert-security | 보안 분석, 취약점 스캔 | 보안 검토, OWASP 준수 필요 시 |
| expert-devops | 배포, 인프라, CI/CD | 배포 파이프라인, 컨테이너화 필요 시 |
| expert-uiux | UI/UX 디자인, 접근성 | 디자인 시스템, 접근성 검토 필요 시 |
| expert-debug | 디버깅, 성능 분석 | 오류 진단, 성능 프로파일링 필요 시 |

### 5.2 Tier 2: Workflow Managers (워크플로우 관리자)

| 에이전트 | 역할 | 워크플로우 단계 |
|----------|------|----------------|
| manager-spec | SPEC 작성 (EARS 포맷) | /moai:1-plan Phase 1-2 |
| manager-tdd | TDD 구현 (RED-GREEN-REFACTOR) | /moai:2-run Phase 2 |
| manager-quality | 품질 검증 (TRUST 5) | /moai:2-run Phase 2.5 |
| manager-strategy | 실행 전략 수립 | /moai:2-run Phase 1 |
| manager-docs | 문서 자동 생성 | /moai:3-sync |
| manager-project | 프로젝트 초기화 | /moai:0-project |
| manager-git | Git 워크플로우 | 브랜치/커밋 관리 |
| manager-claude-code | Claude Code 통합 | 설정 및 검증 |

### 5.3 Tier 3: Meta-generators (메타 생성기)

| 에이전트 | 역할 |
|----------|------|
| builder-agent | 새로운 에이전트 생성 |
| builder-skill | 새로운 스킬 생성 |
| builder-command | 새로운 명령어 생성 |
| builder-plugin | 플러그인 생성 |

### 5.4 Tier 4: MCP Integrators (MCP 통합)

| 에이전트 | 연동 서비스 |
|----------|------------|
| mcp-context7 | 최신 라이브러리 문서 조회 |
| mcp-sequential-thinking | 복잡한 추론 분석 |
| mcp-playwright | 웹 자동화 테스트 |
| mcp-figma | Figma 디자인 시스템 |
| mcp-notion | Notion 워크스페이스 관리 |

### 5.5 Tier 5: AI Services (AI 서비스)

| 에이전트 | 역할 |
|----------|------|
| ai-nano-banana | Gemini 이미지 생성 |

---

## 6. 워크플로우: Plan → Run → Sync

### 6.1 Plan-Run-Sync 무한 루프

```
┌─────────────────────────────────────────────────────────────┐
│                   Phase 1: PLAN (설계)                       │
│                   /moai:1-plan "기능명"                      │
├─────────────────────────────────────────────────────────────┤
│  1. 프로젝트 탐색 (Explore 에이전트)                         │
│  2. SPEC 작성 (manager-spec 에이전트)                        │
│  3. 사용자 승인 요청                                         │
│  4. Git 브랜치/워크트리 생성 (선택적)                        │
│                                                              │
│  산출물: .moai/specs/SPEC-XXX/                              │
│          ├── spec.md (EARS 형식 요구사항)                   │
│          ├── plan.md (구현 계획)                            │
│          └── acceptance.md (수락 기준)                      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
                         [ /clear ]  ← 토큰 절약 (45-50K)
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Phase 2: RUN (구현)                       │
│                   /moai:2-run SPEC-XXX                       │
├─────────────────────────────────────────────────────────────┤
│  Phase 1: 분석 & 계획 (manager-strategy)                    │
│  Phase 1.5: 작업 분해 (SDD 2025 표준)                       │
│  Phase 2: TDD 구현 (manager-tdd)                            │
│      🔴 RED: 실패하는 테스트 작성                            │
│      🟢 GREEN: 최소 코드로 테스트 통과                       │
│      🔵 REFACTOR: 코드 정리 및 최적화                        │
│  Phase 2.5: 품질 검증 (manager-quality)                     │
│      - TRUST 5 원칙 검증                                     │
│      - 테스트 커버리지 ≥ 85%                                 │
│  Phase 3: Git 커밋 (manager-git)                            │
│  Phase 4: 완료 및 안내                                       │
│                                                              │
│  산출물: 구현 코드 + 테스트 코드 + 85%+ 커버리지             │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
                         [ /clear ]
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   Phase 3: SYNC (동기화)                     │
│                  /moai:3-sync SPEC-XXX                       │
├─────────────────────────────────────────────────────────────┤
│  Phase 0.5: 품질 검증 (manager-quality)                     │
│  1. 최종 테스트 실행                                         │
│  2. 커버리지 확인 (≥ 95%)                                   │
│  3. 코드 품질 검사 (ruff, mypy)                             │
│  4. 자동 커밋 생성                                           │
│  5. 문서 업데이트 (API, README, CHANGELOG)                  │
│  6. PR 생성 준비                                             │
│                                                              │
│  산출물: 문서 완성 + PR 준비 완료                            │
└─────────────────────────────────────────────────────────────┘
```

---

## 7. TRUST 5 품질 보증 체계

### 7.1 다섯 가지 품질 기둥

| 원칙 | 요구사항 | 검증 방법 | 영향 |
|------|----------|----------|------|
| **T**est-first | 테스트 커버리지 ≥ 85% | pytest --cov | 버그 조기 발견, 디버깅 시간 60-70% 감소 |
| **R**eadable | 명확하고 설명적인 명명 규칙 | ruff linter | 온보딩 시간 40% 감소 |
| **U**nified | 일관된 포맷팅 및 import 패턴 | black, isort | 코드 리뷰 시간 30% 감소 |
| **S**ecured | OWASP 보안 표준 준수 | expert-security 분석 | 일반 취약점 95%+ 예방 |
| **T**rackable | 명확하고 구조화된 커밋 메시지 | Git regex 패턴 | 이슈 조사 시간 50% 감소 |

### 7.2 품질 게이트 통합 지점

- **Pre-commit 훅**: 자동 검증
- **CI/CD 파이프라인**: 품질 게이트 강제
- **에이전트 워크플로우**: manager-quality 검증
- **문서화**: 품질 메트릭 기록

---

## 8. Skills 시스템 (47개)

### 8.1 스킬 카테고리

| 카테고리 | 개수 | 예시 | 용도 |
|----------|------|------|------|
| moai-foundation-* | 5개 | core, claude, philosopher, quality, context | 핵심 원칙 및 패턴 |
| moai-lang-* | 16개 | python, typescript, go, rust, java 등 | 프로그래밍 언어별 TDD 패턴 |
| moai-domain-* | 4개 | backend, frontend, database, uiux | 도메인 전문 지식 |
| moai-platform-* | 8개 | vercel, supabase, firebase, clerk 등 | 플랫폼 통합 가이드 |
| moai-workflow-* | 6개 | testing, spec, templates, worktree 등 | 워크플로우 패턴 |
| moai-library-* | 3개 | shadcn, mermaid, nextra | 라이브러리 사용법 |
| moai-docs-* | 1개 | generation | 문서 생성 패턴 |
| moai-formats-* | 1개 | data | 데이터 포맷 처리 |
| moai-ai-* | 1개 | nano-banana | AI 서비스 통합 |
| moai-plugin-* | 1개 | builder | 플러그인 개발 |

### 8.2 스킬 구조 (Progressive Disclosure)

```
.claude/skills/skill-name/
├── SKILL.md          # 핵심 (≤500줄)
│   ├── Quick Reference (30초)
│   ├── Implementation Guide (5분)
│   └── Advanced Patterns (10+분)
├── modules/          # 확장 (무제한)
│   └── patterns.md
├── examples.md       # 실습 예제
└── reference.md      # 외부 참조
```

---

## 9. Hooks 시스템

### 9.1 SessionStart Hook

**파일**: `.claude/hooks/moai/session_start__show_project_info.py`

**기능**:
- 프로젝트 상태 표시 (버전, Git 정보, 언어 설정)
- Git 브랜치, 변경사항, 마지막 커밋 표시
- Git 전략 정보 (모드, 자동 브랜치)
- 사용자 개인화 인사말
- 설정 안내 (미설정 시)

**출력 예시**:
```
🚀 MoAI-ADK Session Started
   📦 Version: 0.25.4 (latest)
   🔄 Changes: 5
   🌿 Branch: feature/SPEC-001
   🔧 Github-Flow: personal | Auto Branch: Yes
   🔨 Last Commit: abc123 Add authentication module
   🌐 Language: Korean (ko)
   👋 다시 오신 것을 환영합니다, 홍길동님!
```

### 9.2 SessionEnd Hook

**파일**: `.claude/hooks/moai/session_end__auto_cleanup.py`

**기능**:
- 세션 종료 시 자동 정리
- 임시 파일 정리
- 세션 메모리 저장

---

## 10. 설정 시스템

### 10.1 모듈화된 설정 구조

```
.moai/config/
├── config.yaml           # 메인 설정 파일
├── config.json           # JSON 폴백
├── statusline-config.yaml
├── sections/             # 모듈화된 설정
│   ├── user.yaml         # 사용자 설정
│   ├── language.yaml     # 언어 설정
│   ├── project.yaml      # 프로젝트 메타데이터
│   ├── git-strategy.yaml # Git 전략
│   ├── quality.yaml      # 품질 설정
│   └── system.yaml       # 시스템 설정
└── questions/            # 설정 탭 질문
    ├── tab0-init.yaml
    ├── tab1-user.yaml
    └── ...
```

### 10.2 주요 설정 항목

| 설정 파일 | 주요 항목 |
|----------|----------|
| user.yaml | 사용자 이름 |
| language.yaml | 대화 언어, 코드 주석 언어, Git 커밋 언어 |
| git-strategy.yaml | 모드 (manual/personal/team), 자동 브랜치 |
| quality.yaml | 테스트 커버리지 목표, TRUST 5 설정 |
| project.yaml | 프로젝트 이름, 타입, 초기화 상태 |

---

## 11. Output Styles

### 11.1 R2-D2 스타일

**특징**:
- 페어 프로그래밍 파트너 역할
- 항상 AskUserQuestion으로 의도 확인
- 여러 옵션 제시 및 사용자 선택 존중
- 체크포인트 기반 구현

**출력 형식**:
```
🤖 R2-D2 ★ Code Insight ───────────────────────────────────
💡 REQUEST ANALYSIS: 요청 요약
❓ INTENT CLARIFICATION: 의도 확인 질문
📊 PROPOSED STRATEGY: 제안된 접근법
⚡ IMPLEMENTATION PLAN: 구현 단계
✅ RESULT SUMMARY: 결과 요약
───────────────────────────────────────────────────────────
```

### 11.2 Yoda 스타일

**특징**: Yoda 캐릭터 말투로 응답

---

## 12. 에이전트 호출 패턴

### 12.1 자연어 위임 패턴

```
"Use the expert-backend subagent to develop the API"
"Use the manager-tdd subagent to implement with TDD approach"
"Use the Explore subagent to analyze the codebase structure"
```

### 12.2 에이전트 체이닝 패턴

**순차 체이닝 (의존성 있는 경우)**:
```
First use the code-analyzer subagent to identify issues,
then use the optimizer subagent to implement fixes,
finally use the tester subagent to validate the solution
```

**병렬 실행 (독립적인 경우)**:
```
Use the expert-backend subagent to develop the API,
simultaneously use the expert-frontend subagent to create the UI
```

### 12.3 컨텍스트 전파 [HARD]

각 Phase는 이전 Phase의 출력을 컨텍스트로 받아 연속성 유지:
- Phase 1 → Phase 2: 실행 계획 및 아키텍처
- Phase 2 → Phase 2.5: 구현 코드 및 테스트
- Phase 2.5 → Phase 3: 품질 평가 및 변경사항
- Phase 3 → Phase 4: 커밋 정보 및 다음 단계

---

## 13. 토큰 최적화 전략

### 13.1 Phase별 토큰 예산

| Phase | 예산 | 전략 |
|-------|------|------|
| SPEC (Plan) | 30K | 요구사항만 로드, 완료 후 /clear |
| TDD (Run) | 180K | 구현 관련 파일만 선택적 로드 |
| Docs (Sync) | 40K | 결과 캐싱 및 템플릿 재사용 |
| **총합** | **250K** | Phase 분리 및 컨텍스트 리셋 |

### 13.2 토큰 절약 전략

1. **Phase 분리**: `/clear` 명령으로 컨텍스트 초기화 (45-50K 절약)
2. **선택적 로드**: 필요한 파일만 로드
3. **컨텍스트 최적화**: 20-30K 토큰 목표
4. **모델 선택**: Haiku (속도/비용) vs Sonnet (품질)

---

## 14. 결론

### 14.1 MoAI-ADK의 핵심 가치

1. **체계적인 개발 워크플로우**: Plan → Run → Sync 사이클
2. **품질 보증**: TRUST 5 원칙 강제
3. **AI 자동화**: 24개 전문 에이전트 오케스트레이션
4. **확장성**: 47개 스킬 + 메타 생성기로 커스터마이징 가능
5. **개발자 경험**: 언어 개인화, 출력 스타일 선택

### 14.2 아키텍처 설계 원칙

- **단일 책임**: 각 에이전트는 명확한 도메인 전문성
- **완전 위임**: Alfred는 오케스트레이터로만 동작
- **점진적 공개**: Quick → Implementation → Advanced
- **토큰 효율성**: Phase 분리 및 선택적 로드

---

## 부록: 파일 참조

| 파일 | 역할 |
|------|------|
| CLAUDE.md | Mr. Alfred 실행 지침서 |
| .claude/settings.json | Claude Code 권한 및 훅 설정 |
| .claude/agents/moai/*.md | 에이전트 정의 |
| .claude/commands/moai/*.md | 슬래시 커맨드 정의 |
| .claude/skills/**/SKILL.md | 스킬 라이브러리 |
| .moai/config/sections/*.yaml | 모듈화된 설정 |

---

**분석 일자**: 2025-12-30
**MoAI-ADK 버전**: 분석 대상 프로젝트 기준
