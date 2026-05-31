# Antigravity Harness — Antigravity CLI를 위한 팀 아키텍처 팩토리

> **Antigravity Harness는 Antigravity CLI 환경에 특화된 팀 아키텍처 팩토리입니다.** 
> "하네스 구성해줘" 한 문장으로, 플러그인이 도메인 설명을 분석하고 Antigravity 네이티브 도구인 `define_subagent`와 `invoke_subagent`를 사용하여 최적화된 협업 에이전트 팀과 이들이 사용할 전용 스킬을 자동 생성합니다.

---

## 1. 개요

Antigravity Harness는 Antigravity CLI가 제공하는 강력한 멀티-에이전트 환경(`define_subagent`, `invoke_subagent`, `send_message`)을 극대화하여 복잡한 과제를 해결할 수 있도록 돕는 아키텍처 생성 프레임워크입니다. 

사용자의 도메인 설명을 토대로 최적화된 서브 에이전트 설계 사양(`.antigravity/agents/`)과 스킬(`.antigravity/skills/`)을 선언적으로 생성하며, 6가지 에이전트 협업 패턴을 지원합니다.

---

## 2. Antigravity CLI vs Claude Code 아키텍처 매핑

| 기능 | Claude Code 하네스 | Antigravity 하네스 (본 버전) |
| :--- | :--- | :--- |
| **에이전트 설계** | `.claude/agents/{name}.md` | **`.antigravity/agents/{name}.md`** (YAML Front Matter + System Prompt) |
| **에이전트 선언** | `TeamCreate` | **`define_subagent` 도구 호출** (에이전트 타입 정의 및 공식 도구 권한 설정) |
| **에이전트 구동** | `TeamCreate`로 동시 활성화 | **`invoke_subagent` 도구 호출** (TypeName별 독립 인스턴스/작업공간 스폰) |
| **실시간 소통** | `SendMessage({to: "name"})` | **`send_message({Recipient: conversationID})`** (ID 기반 1:1 메시징) |
| **작업 모니터링** | `TaskCreate` / `TaskUpdate` | **`manage_task(Action: "kill", TaskId: conversationID)`** (리소스 정리 통일) |
| **폴링 대기** | `status` 또는 `TaskGet` 지속 조회 | **비동기 런타임 & Reactive Wakeup** (메시지 수신 시 자동 활성화 및 상태 복구) |

---

## 3. 핵심 기능

1. **선언적 subagent 정의 (`define_subagent`)**: 
   각 서브 에이전트가 어떤 도구 권한(`enable_write_tools`, `enable_mcp_tools`, `enable_subagent_tools`)을 갖고, 어떤 System Prompt로 행동할지 `.antigravity/agents/` 디렉토리에 마크다운 형식으로 구조화하여 보관합니다.
2. **동적 에이전트 스폰 (`invoke_subagent`)**:
   단일 세션에서 고정된 팀을 유지하는 것이 아니라, 필요에 따라 `TypeName`에 부합하는 서브 에이전트를 독립된 작업 공간(`Workspace: "inherit" | "branch" | "share"`)에 동적으로 띄웁니다.
3. **비동기 오케스트레이션 및 Reactive Wakeup**:
   Antigravity CLI의 비동기 백그라운드 구동 모델에 맞춰, 에이전트들이 폴링(Polling) 없이 메시지 수신 이벤트에 반응해 깨어나는 구조로 오케스트레이터를 구성하며, 메모리 유실 방지를 위해 파일 기반 상태 직렬화(`_workspace/state.json`) 프로토콜을 사용합니다.
4. **6대 협업 패턴 지원**:
   파이프라인, 팬아웃/팬인, 전문가 풀, 생성-검증, 감독자, 계층적 위임 패턴을 Antigravity 도구 스펙에 맞춰 새롭게 정의했습니다.

---

## 4. 디렉토리 구조

`antigravity-harness` 디렉토리는 다음과 같이 Antigravity CLI 환경에 맞춰 완벽히 이식되었습니다.

```
antigravity-harness/
├── README_KO.md                    # 본 문서 (Antigravity 버전 통합 가이드)
├── SKILL.md                         # Antigravity용 메타 하네스 빌더 스킬 (6 Phase)
└── references/                      # [글로벌 references] 하네스 공통 운영/패턴/설계 지침
    ├── agent-design-patterns.md     # Antigravity 도구 기반 6가지 아키텍처 패턴 가이드
    ├── orchestrator-template.md     # define_subagent / invoke_subagent 기반 오케스트레이터 템플릿
    ├── skill-writing-guide.md       # Progressive Disclosure 기반 스킬 작성 가이드라인
    ├── qa-agent-guide.md            # 정합성 검증용 QA 에이전트 설계 및 통합 검증 가이드
    ├── skill-testing-guide.md       # branch 격리 및 비동기 Reactive 응답 검증/성능 측정 가이드
    └── team-examples.md             # 비동기 Reactive Wakeup 및 P2P 실무 예시 (5대 시나리오)
```

> [!IMPORTANT]
> **디렉토리 컨텍스트 명확화 (Global vs Local references)**
> * **글로벌 references (`antigravity-harness/references/`)**: 하네스 팩토리 전체의 공통 아키텍처 원칙, 템플릿, 테스트 방법, 협업 디자인 패턴 등 공통적인 '아키텍처 및 개발 방법론' 지침을 보관합니다.
> * **로컬 references (`.antigravity/skills/{skill-name}/references/`)**: 특정 개별 스킬의 세부 비즈니스 도메인 지식, 전용 API 명세, 프레임워크 템플릿 등 해당 스킬에 종속된 '절차적 규약' 지침을 보관하여 서브 에이전트의 컨텍스트를 효율화합니다.

---

## 5. 실행 워크플로우

Antigravity Harness를 통해 새로운 프로젝트 하네스를 구성할 때 다음과 같은 단계로 진행됩니다.

```
Phase 1: 도메인 분석 (기술 스택 및 에이전트 필요성 분석)
    ↓
Phase 2: 협업 패턴 설계 (파이프라인 / 팬아웃 등 6대 패턴 중 선택)
    ↓
Phase 3: 서브 에이전트 정의 사양 생성 (.antigravity/agents/{name}.md)
    ↓
Phase 4: 에이전트 전용 스킬 생성 (.antigravity/skills/{name}/SKILL.md)
    ↓
Phase 5: Antigravity 오케스트레이터 구성 (define_subagent, invoke_subagent, state.json 상태 보존 설계)
    ↓
Phase 6: Reactive 검증 및 드라이런 (비동기 트리거 및 branch 격리 테스트)
```

---

## 6. 사용법 예시 프롬프트

Antigravity CLI 세션에서 다음과 같이 트리거하여 새로운 도메인 하네스를 설계할 수 있습니다.

```markdown
"리서치 하네스 폴더를 구성해줘. 웹 검색과 학술 데이터 교차 분석을 위해 
 2명의 서브 에이전트를 define_subagent로 정의하고 이들을 invoke_subagent로 
 호출하여 조율하는 오케스트레이터를 만들어줘. 비동기 런타임의 메모리 유실 방지를 위해 
 _workspace/state.json 상태 직렬화 프로토콜을 반드시 포함해줘."
```
