# MoAI-ADK와 Claude Code 연동 원리 기술 보고서

**작성일**: 2025-12-30
**버전**: 1.0
**분석 대상**: MoAI-ADK (Agentic Development Kit)

---

## 목차

1. [개요](#1-개요)
2. [연동 아키텍처](#2-연동-아키텍처)
3. [핵심 연동 메커니즘](#3-핵심-연동-메커니즘)
4. [컴포넌트별 연동 방식](#4-컴포넌트별-연동-방식)
5. [실행 흐름 분석](#5-실행-흐름-분석)
6. [토큰 및 컨텍스트 관리](#6-토큰-및-컨텍스트-관리)
7. [결론 및 시사점](#7-결론-및-시사점)

---

## 1. 개요

### 1.1 MoAI-ADK란?

MoAI-ADK(Agentic Development Kit)는 Claude Code의 확장 시스템을 활용하여 구축된 AI 에이전트 기반 개발 프레임워크입니다. Claude Code가 제공하는 공식 확장 포인트들을 통해 SPEC-First 개발 방법론과 TDD(Test-Driven Development)를 자동화합니다.

### 1.2 Claude Code 확장 시스템

Claude Code는 다음과 같은 공식 확장 포인트를 제공합니다:

| 확장 포인트 | 위치 | 용도 |
|------------|------|------|
| CLAUDE.md | 프로젝트 루트 | 시스템 프롬프트 및 지침 |
| Agents | .claude/agents/ | 특화된 서브에이전트 정의 |
| Commands | .claude/commands/ | 슬래시 커맨드 정의 |
| Skills | .claude/skills/ | 지식 및 패턴 라이브러리 |
| Hooks | .claude/hooks/ | 이벤트 기반 자동화 |
| Output Styles | .claude/output-styles/ | 응답 스타일 커스터마이징 |
| Settings | .claude/settings.json | 권한 및 환경 설정 |

### 1.3 핵심 연동 원리

MoAI-ADK는 Claude Code의 확장 시스템을 **레이어드 아키텍처**로 구성하여, 사용자 요청이 체계적인 파이프라인을 통해 처리되도록 설계되었습니다.

---

## 2. 연동 아키텍처

### 2.1 4계층 레이어드 아키텍처

```
┌─────────────────────────────────────────────────────────────────────┐
│                    [사용자 인터페이스]                                │
│                       Claude Code CLI                               │
│                                                                     │
│   사용자는 자연어 또는 슬래시 커맨드로 요청을 입력합니다.              │
│   예: "/moai:1-plan 사용자 인증 기능"                                │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    [LAYER 1: CLAUDE.md]                             │
│                      Mr. Alfred 오케스트레이터                       │
│                                                                     │
│   역할: 모든 요청을 분석하고 적절한 에이전트에게 위임                  │
│   파일: CLAUDE.md (시스템 프롬프트)                                  │
│   동작: 3단계 실행 모델 (이해 → 계획 → 실행)                         │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    [LAYER 2: Commands]                              │
│                      슬래시 커맨드 레이어                            │
│                                                                     │
│   /moai:0-project  → 프로젝트 초기화                                │
│   /moai:1-plan     → SPEC 문서 작성 (Plan 단계)                     │
│   /moai:2-run      → TDD 구현 (Run 단계)                            │
│   /moai:3-sync     → 문서 동기화 (Sync 단계)                        │
│   /moai:9-feedback → 피드백 제출                                    │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    [LAYER 3: Agents]                                │
│                      전문 에이전트 레이어                            │
│                                                                     │
│   Tier 1: Domain Experts     (7개) - 도메인 전문가                  │
│   Tier 2: Workflow Managers  (8개) - 워크플로우 관리자              │
│   Tier 3: Meta-generators    (4개) - 메타 생성기                    │
│   Tier 4: MCP Integrators    (5개) - 외부 서비스 연동               │
│   Tier 5: AI Services        (1개) - AI 서비스                      │
└─────────────────────────────────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    [LAYER 4: Skills]                                │
│                      지식 라이브러리 레이어                          │
│                                                                     │
│   47개 스킬 모듈:                                                   │
│   - moai-foundation-*  : 핵심 원칙 및 아키텍처 패턴                 │
│   - moai-lang-*        : 16개 프로그래밍 언어 TDD 패턴              │
│   - moai-domain-*      : 도메인별 전문 지식                         │
│   - moai-platform-*    : 플랫폼 통합 가이드                         │
│   - moai-workflow-*    : 워크플로우 자동화 패턴                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.2 디렉토리 구조와 Claude Code 매핑

```
프로젝트 루트/
│
├── CLAUDE.md                          ← Claude Code 시스템 프롬프트
│   └── Mr. Alfred 실행 지침서
│
├── .claude/                           ← Claude Code 공식 확장 디렉토리
│   ├── settings.json                  ← 권한 및 환경 설정
│   │
│   ├── agents/moai/                   ← 서브에이전트 정의 (24개)
│   │   ├── expert-backend.md
│   │   ├── expert-frontend.md
│   │   ├── manager-tdd.md
│   │   └── ...
│   │
│   ├── commands/moai/                 ← 슬래시 커맨드 정의 (5개)
│   │   ├── 0-project.md
│   │   ├── 1-plan.md
│   │   ├── 2-run.md
│   │   ├── 3-sync.md
│   │   └── 9-feedback.md
│   │
│   ├── skills/                        ← 스킬 라이브러리 (47개)
│   │   ├── moai-foundation-core/
│   │   │   └── SKILL.md
│   │   ├── moai-lang-python/
│   │   │   └── SKILL.md
│   │   └── ...
│   │
│   ├── hooks/moai/                    ← 세션 훅
│   │   ├── session_start__show_project_info.py
│   │   └── session_end__auto_cleanup.py
│   │
│   └── output-styles/moai/            ← 출력 스타일
│       ├── r2d2.md
│       └── yoda.md
│
└── .moai/                             ← MoAI-ADK 런타임 디렉토리
    ├── config/                        ← 프로젝트 설정
    │   └── sections/                  ← 모듈화된 설정 파일
    │       ├── user.yaml
    │       ├── language.yaml
    │       └── ...
    ├── specs/                         ← SPEC 문서 저장소
    ├── memory/                        ← 세션 메모리
    └── cache/                         ← 캐시 데이터
```

---

## 3. 핵심 연동 메커니즘

### 3.1 CLAUDE.md를 통한 시스템 프롬프트 주입

Claude Code는 세션 시작 시 **CLAUDE.md** 파일을 자동으로 로드하여 시스템 프롬프트에 포함시킵니다. MoAI-ADK는 이 메커니즘을 활용하여 "Mr. Alfred"라는 오케스트레이터 페르소나를 정의합니다.

**연동 원리**:
1. Claude Code 세션 시작
2. CLAUDE.md 자동 로드 (메모리 파일로 등록)
3. 시스템 프롬프트에 Mr. Alfred 지침 주입
4. 모든 후속 요청에 Alfred 규칙 적용

**CLAUDE.md 핵심 내용**:
- 3단계 실행 모델 (Understand → Plan → Execute)
- 에이전트 위임 전략 및 선택 기준
- 언어 설정 및 개인화 규칙
- 품질 표준 (TRUST 5)

### 3.2 Task() 함수를 통한 에이전트 호출

Claude Code는 **Task()** 함수를 통해 서브에이전트를 호출하는 메커니즘을 제공합니다. MoAI-ADK의 24개 에이전트는 모두 이 방식으로 호출됩니다.

**연동 원리**:
```
사용자 요청
    ↓
Mr. Alfred (CLAUDE.md)
    ↓
Task(subagent_type="expert-backend", prompt="...")
    ↓
.claude/agents/moai/expert-backend.md 로드
    ↓
에이전트 실행 및 결과 반환
```

**에이전트 정의 파일 구조** (.claude/agents/moai/*.md):
- 에이전트 역할 및 전문 분야
- 접근 가능한 도구 목록
- 사용 시기 (PROACTIVE 조건)
- 출력 형식 가이드

### 3.3 Skill() 함수를 통한 지식 로드

Claude Code의 **Skill()** 함수는 특정 스킬 문서를 동적으로 로드합니다. MoAI-ADK는 47개의 스킬을 통해 프로그래밍 언어, 플랫폼, 워크플로우별 전문 지식을 제공합니다.

**연동 원리**:
```
에이전트 실행 중 지식 필요
    ↓
Skill("moai-lang-python") 호출
    ↓
.claude/skills/moai-lang-python/SKILL.md 로드
    ↓
TDD 패턴, 베스트 프랙티스 컨텍스트 주입
```

**점진적 공개 (Progressive Disclosure)**:
- Quick Reference: 30초 내 핵심 정보
- Implementation Guide: 5분 내 구현 가이드
- Advanced Patterns: 10분+ 심화 패턴

### 3.4 Hooks를 통한 세션 이벤트 처리

Claude Code는 세션 시작/종료 시 훅 스크립트를 실행합니다. MoAI-ADK는 이를 활용하여 세션 초기화와 정리를 자동화합니다.

**SessionStart Hook**:
- 프로젝트 상태 표시 (버전, Git 정보)
- 언어 설정 확인 및 개인화 인사말
- 미설정 항목 안내

**SessionEnd Hook**:
- 임시 파일 정리
- 세션 메모리 저장
- 캐시 관리

### 3.5 슬래시 커맨드를 통한 워크플로우 트리거

Claude Code는 **/command** 형식의 슬래시 커맨드를 지원합니다. MoAI-ADK는 5개의 핵심 커맨드로 개발 워크플로우를 구조화합니다.

| 커맨드 | 트리거 | 실행 에이전트 |
|--------|--------|--------------|
| /moai:0-project | 프로젝트 초기화 | manager-project |
| /moai:1-plan | SPEC 작성 | manager-spec, Explore |
| /moai:2-run | TDD 구현 | manager-strategy, manager-tdd, manager-quality |
| /moai:3-sync | 문서 동기화 | manager-docs, manager-quality |
| /moai:9-feedback | 피드백 제출 | 직접 처리 |

---

## 4. 컴포넌트별 연동 방식

### 4.1 에이전트 연동 상세

**Task() 호출 구조**:
```
Task(
    subagent_type="manager-tdd",
    prompt="SPEC-001에 따라 TDD 구현을 진행합니다. 사용자 언어: ko",
    model="sonnet"  // 선택적 모델 지정
)
```

**에이전트 계층별 역할**:

| Tier | 분류 | 에이전트 수 | 연동 특성 |
|------|------|------------|----------|
| Tier 1 | Domain Experts | 7개 | 도메인 전문 지식, 구현 중심 |
| Tier 2 | Workflow Managers | 8개 | 워크플로우 조율, 다른 에이전트 호출 가능 |
| Tier 3 | Meta-generators | 4개 | 새로운 컴포넌트 생성 |
| Tier 4 | MCP Integrators | 5개 | 외부 MCP 서버 연동 |
| Tier 5 | AI Services | 1개 | 외부 AI 서비스 호출 |

### 4.2 설정 파일 연동

Claude Code는 **@파일경로** 구문을 통해 외부 파일을 CLAUDE.md에 참조할 수 있습니다.

**CLAUDE.md 내 설정 참조**:
```markdown
@.moai/config/sections/user.yaml
@.moai/config/sections/language.yaml
```

**설정 우선순위**:
1. 환경 변수 (최우선)
2. .moai/config/sections/*.yaml
3. 기본값 (폴백)

### 4.3 MCP 서버 연동

MoAI-ADK는 5개의 MCP(Model Context Protocol) 통합 에이전트를 통해 외부 서비스와 연동합니다.

| MCP 에이전트 | 연동 서비스 | 주요 기능 |
|-------------|------------|----------|
| mcp-context7 | Context7 서버 | 최신 라이브러리 문서 조회 |
| mcp-playwright | Playwright 서버 | 웹 자동화 테스트 |
| mcp-figma | Figma 서버 | 디자인 시스템 접근 |
| mcp-notion | Notion 서버 | 워크스페이스 관리 |
| mcp-sequential-thinking | Sequential Thinking 서버 | 복잡한 추론 분석 |

---

## 5. 실행 흐름 분석

### 5.1 Plan-Run-Sync 무한 루프

MoAI-ADK의 핵심 워크플로우는 세 단계가 순환하는 구조입니다.

```
┌──────────────────────────────────────────────────────────────────┐
│                         PLAN 단계                                 │
│                    /moai:1-plan "기능명"                          │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│   [Claude Code CLI] ──→ [CLAUDE.md (Alfred)]                     │
│                              │                                   │
│                              ▼                                   │
│                    Task(Explore) ──→ 코드베이스 분석              │
│                              │                                   │
│                              ▼                                   │
│                    Task(manager-spec) ──→ SPEC 문서 작성         │
│                              │                                   │
│                              ▼                                   │
│              산출물: .moai/specs/SPEC-XXX/                       │
│                      ├── spec.md (EARS 형식)                     │
│                      ├── plan.md (구현 계획)                     │
│                      └── acceptance.md (수락 기준)               │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
                         [ /clear ]  ← 컨텍스트 초기화 (45-50K 토큰 절약)
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                          RUN 단계                                 │
│                    /moai:2-run SPEC-XXX                          │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Phase 1: Task(manager-strategy) ──→ 실행 전략 수립             │
│       │                                                          │
│       ▼                                                          │
│   Phase 1.5: 작업 분해 (SDD 2025 표준)                           │
│       │                                                          │
│       ▼                                                          │
│   Phase 2: Task(manager-tdd) ──→ TDD 구현                        │
│       │    ┌────────────────────────────────────┐                │
│       │    │  🔴 RED: 실패하는 테스트 작성      │                │
│       │    │  🟢 GREEN: 최소 코드로 테스트 통과 │                │
│       │    │  🔵 REFACTOR: 코드 정리           │                │
│       │    └────────────────────────────────────┘                │
│       ▼                                                          │
│   Phase 2.5: Task(manager-quality) ──→ TRUST 5 검증             │
│       │                                                          │
│       ▼                                                          │
│   Phase 3: Task(manager-git) ──→ 커밋 생성                       │
│                                                                  │
│   산출물: 구현 코드 + 테스트 코드 (커버리지 ≥ 85%)               │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
                         [ /clear ]
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│                         SYNC 단계                                 │
│                    /moai:3-sync SPEC-XXX                         │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│   Phase 0.5: Task(manager-quality) ──→ 최종 품질 검증            │
│       │    • 테스트 실행                                         │
│       │    • 커버리지 확인 (≥ 95%)                               │
│       │    • 코드 품질 검사 (ruff, mypy)                         │
│       │                                                          │
│       ▼                                                          │
│   Task(manager-docs) ──→ 문서 업데이트                           │
│       │    • API 문서                                            │
│       │    • README.md                                           │
│       │    • CHANGELOG.md                                        │
│       │                                                          │
│       ▼                                                          │
│   PR 준비 완료                                                   │
│                                                                  │
│   산출물: 완성된 문서 + PR 생성 준비                             │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
                    [다음 SPEC으로 반복]
```

### 5.2 에이전트 체이닝 예시

**순차 체이닝 (의존성 있는 작업)**:
```
/moai:2-run SPEC-001 실행 시:

1. Task(manager-strategy)
   └→ 출력: 실행 계획, 아키텍처 결정
       │
       ▼
2. Task(manager-tdd)
   └→ 입력: 실행 계획
   └→ 출력: 구현 코드, 테스트 코드
       │
       ▼
3. Task(manager-quality)
   └→ 입력: 구현 코드
   └→ 출력: 품질 평가, 커버리지 리포트
```

**병렬 실행 (독립적인 작업)**:
```
프로젝트 분석 시:

┌→ Task(expert-backend)  ──→ API 구조 분석
│
├→ Task(expert-frontend) ──→ UI 컴포넌트 분석
│
└→ Task(expert-database) ──→ 스키마 분석

↓ 모든 결과 통합
```

### 5.3 컨텍스트 전파 메커니즘

각 Phase는 이전 Phase의 출력을 컨텍스트로 전달받아 연속성을 유지합니다.

| 전파 경로 | 전달 내용 |
|----------|----------|
| Plan → Run | SPEC 문서, 실행 계획, 아키텍처 결정 |
| Phase 1 → Phase 2 | 전략, 작업 분해 결과 |
| Phase 2 → Phase 2.5 | 구현 코드, 테스트 코드 |
| Phase 2.5 → Phase 3 | 품질 평가, 변경사항 목록 |
| Run → Sync | 커밋 정보, 구현 완료 상태 |

---

## 6. 토큰 및 컨텍스트 관리

### 6.1 Phase별 토큰 예산

Claude Code의 컨텍스트 윈도우(200K 토큰)를 효율적으로 활용하기 위해 MoAI-ADK는 Phase별 토큰 예산을 관리합니다.

| Phase | 토큰 예산 | 전략 |
|-------|----------|------|
| PLAN | 30K | 요구사항만 로드, 완료 후 /clear |
| RUN | 180K | 구현 관련 파일만 선택적 로드 |
| SYNC | 40K | 결과 캐싱, 템플릿 재사용 |
| **총합** | **250K** | Phase 분리로 효율성 극대화 |

### 6.2 컨텍스트 최적화 전략

**Phase 분리 (/clear 활용)**:
- 각 Phase 완료 후 /clear 명령으로 컨텍스트 초기화
- Phase당 45-50K 토큰 절약 효과
- 깨끗한 상태에서 다음 Phase 시작

**선택적 로드**:
- 필요한 파일만 동적 로드
- 전체 코드베이스 대신 관련 모듈만 참조
- 스킬은 필요 시점에 Skill() 함수로 로드

**모듈화된 설정**:
- 설정 파일을 sections/*.yaml로 분리
- 필요한 설정만 @참조로 로드
- 전체 config.yaml 대비 토큰 절약

### 6.3 세션 메모리 관리

```
.moai/memory/
├── session_state.json    # 현재 세션 상태
├── spec_context.json     # SPEC 관련 컨텍스트
└── cache/                # 재사용 가능한 캐시
```

---

## 7. 결론 및 시사점

### 7.1 연동 아키텍처 요약

MoAI-ADK와 Claude Code의 연동은 다음과 같은 핵심 메커니즘으로 구성됩니다:

| 연동 메커니즘 | Claude Code 기능 | MoAI-ADK 활용 |
|-------------|------------------|--------------|
| 시스템 프롬프트 | CLAUDE.md 자동 로드 | Mr. Alfred 오케스트레이터 |
| 서브에이전트 | Task() 함수 | 24개 전문 에이전트 |
| 지식 라이브러리 | Skill() 함수 | 47개 스킬 모듈 |
| 이벤트 훅 | Hooks 시스템 | 세션 시작/종료 자동화 |
| 커맨드 | 슬래시 커맨드 | 5개 워크플로우 트리거 |
| 출력 스타일 | Output Styles | R2-D2, Yoda 페르소나 |
| 설정 | settings.json, @참조 | 모듈화된 설정 시스템 |

### 7.2 설계 원칙

MoAI-ADK는 Claude Code 확장 시스템을 활용하면서 다음 원칙을 따릅니다:

1. **완전 위임**: Mr. Alfred는 직접 구현하지 않고 전문 에이전트에게 100% 위임
2. **단일 책임**: 각 에이전트는 명확한 도메인 전문성만 담당
3. **점진적 공개**: 스킬은 Quick → Implementation → Advanced 순서로 정보 제공
4. **토큰 효율성**: Phase 분리와 선택적 로드로 컨텍스트 최적화
5. **품질 보증**: TRUST 5 원칙으로 코드 품질 강제

### 7.3 확장성

Claude Code의 공식 확장 포인트를 활용함으로써 MoAI-ADK는 다음과 같은 확장이 가능합니다:

- **새로운 에이전트**: .claude/agents/ 디렉토리에 정의 파일 추가
- **새로운 스킬**: .claude/skills/ 디렉토리에 SKILL.md 추가
- **새로운 커맨드**: .claude/commands/ 디렉토리에 커맨드 정의
- **커스텀 훅**: .claude/hooks/ 디렉토리에 Python 스크립트 추가
- **출력 스타일**: .claude/output-styles/ 디렉토리에 스타일 정의

### 7.4 핵심 가치

MoAI-ADK는 Claude Code 위에서 다음과 같은 가치를 제공합니다:

| 가치 | 설명 |
|------|------|
| 체계적 워크플로우 | Plan → Run → Sync 사이클 자동화 |
| 품질 보증 | TRUST 5 원칙 및 TDD 강제 |
| AI 자동화 | 24개 전문 에이전트 오케스트레이션 |
| 확장성 | 메타 생성기로 새로운 컴포넌트 생성 |
| 개발자 경험 | 언어 개인화, 출력 스타일 선택 |

---

## 부록: 참고 자료

### A. 핵심 파일 목록

| 파일 | 역할 |
|------|------|
| CLAUDE.md | Mr. Alfred 실행 지침서 |
| .claude/settings.json | Claude Code 권한 설정 |
| .claude/agents/moai/*.md | 에이전트 정의 (24개) |
| .claude/commands/moai/*.md | 슬래시 커맨드 (5개) |
| .claude/skills/**/SKILL.md | 스킬 라이브러리 (47개) |
| .claude/hooks/moai/*.py | 세션 훅 스크립트 |
| .moai/config/sections/*.yaml | 모듈화된 설정 |

### B. 에이전트 전체 목록

**Tier 1: Domain Experts (7개)**
- expert-backend, expert-frontend, expert-database
- expert-security, expert-devops, expert-uiux, expert-debug

**Tier 2: Workflow Managers (8개)**
- manager-spec, manager-tdd, manager-quality, manager-strategy
- manager-docs, manager-project, manager-git, manager-claude-code

**Tier 3: Meta-generators (4개)**
- builder-agent, builder-skill, builder-command, builder-plugin

**Tier 4: MCP Integrators (5개)**
- mcp-context7, mcp-sequential-thinking, mcp-playwright
- mcp-figma, mcp-notion

**Tier 5: AI Services (1개)**
- ai-nano-banana

---

**보고서 작성**: R2-D2 (Claude Code)
**분석 일자**: 2025-12-30
**기준 문서**: MoAI-ADK-Architecture-Analysis.md
