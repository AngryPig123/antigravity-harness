# Antigravity 하네스 스킬 테스트 & 반복 개선 가이드

이 가이드는 Antigravity CLI 환경에서 개발한 에이전트 스킬의 품질을 검증하고, 독립적인 격리 검증 방법론 및 비동기 Reactive 메시징 구조를 체계적으로 평가하며 반복적으로 개선하기 위한 설계 표준을 제시합니다.

---

## 목차

1. [테스트 아키텍처 개요](#1-테스트-아키텍처-개요)
2. [실제적 테스트 프롬프트 디자인](#2-실제적-테스트-프롬프트-디자인)
3. [Workspace: "branch" 격리 검증 방법론](#3-workspace-branch-격리-검증-방법론)
4. [비동기 Reactive 메시징 응답 검증 기법](#4-비동기-reactive-메시징-응답-검증-기법)
5. [With-Skill vs Baseline 비교 및 성능 측정](#5-with-skill-vs-baseline-비교-및-성능-측정)
6. [정량적 평가: Assertion 기반 채점 및 Grader 설계](#6-정량적-평가-assertion-기반-채점-및-grader-설계)
7. [Description 트리거 검증 프로토콜](#7-description-트리거-검증-프로토콜)
8. [테스트 워크스페이스 디렉토리 표준](#8-테스트-워크스페이스-디렉토리-표준)

---

## 1. 테스트 아키텍처 개요

스킬 검증은 구현 결과가 단순 작동하는지를 넘어, 성능(비용/시간)과 품질(정확도) 측면에서 의미 있는 개선이 이루어졌는지 **정량적·정성적 지표**로 평가하는 과정입니다.

```
[테스트 계획 수립] 
       ▼
[Workspace: "branch" 격리 환경 구성] ──▶ 마스터 브랜치 및 파일 훼손 원천 차단
       ▼
[invoke_subagent 병렬 실행] ───────────▶ With-Skill vs Baseline 동시 구동
       ▼
[Reactive Wakeup 비동기 검증] ─────────▶ send_message의 형식, 시점, 데이터 무결성 체크
       ▼
[정량/정성 평가 (Grader 에이전트)] ───▶ Assertion 채점 및 블라인드 비교
       ▼
[피드백 피팅 및 스킬 개선]
```

---

## 2. 실제적 테스트 프롬프트 디자인

스킬을 올바르게 테스트하기 위해서는 에이전트가 인위적인 키워드에만 동작하지 않고, 실제 사용자가 입력할 법한 자연스럽고 구체적인 맥락을 입력값으로 받아야 합니다.

* **구체성 확보**: "데이터 가공해줘" 같은 추상적 명령이 아니라, 구체적인 파일명, 대상 데이터 필드, 예외적 정렬 조건 등을 섞어 씁니다.
* **오타 및 휴먼 팩터**: 자연스러운 휴먼 오타나 명칭 생략, 구어체 표현을 1~2개 포함하여 에이전트의 견고한 언어 이해력을 평가합니다.
* **엣지 케이스 포함**: 아주 용량이 큰 파일, 데이터 누락이 포함된 비정형 텍스트, 다른 유관 스킬과 트리거 조건이 겹칠 수 있는 경계 영역의 입력을 다양하게 포함합니다.

---

## 3. Workspace: "branch" 격리 검증 방법론

Antigravity CLI 환경에서 스킬을 테스트할 때, 현재 진행 중인 마스터(또는 주력) 개발 브랜치나 원본 워크스페이스 환경을 보호하기 위해 **`Workspace: "branch"` 격리 방식**을 활용합니다.

```
[메인 작업 공간 (Master)]
       │
       └── invoke_subagent(Workspace: "branch")
               │
               ├── 격리된 임시 Git 브랜치 및 Sandbox Workspace 생성
               ├── 테스트 대상 파일 쓰기 / 파괴적 툴 명령어 안전하게 수행
               ├── 빌드 및 통합 테스트 스크립트 실행
               │
               └── [검증 통과 여부 평가]
                       ├── 성공: 메인 작업 공간에 병합 또는 최종 산출물 수집
                       └── 실패: 임시 브랜치 폐기 (마스터 코드 오염 위험도 0%)
```

### 3-1. 격리 검증의 핵심 장점
1. **코드베이스 안전성 보장**: 테스트 에이전트가 `enable_write_tools: true` 상태에서 파괴적이거나 실험적인 수정(예: 마이그레이션 툴 실행, 강제 포맷팅)을 진행하더라도, 메인 작업 공간의 소스코드는 조금도 오염되지 않습니다.
2. **동시 병렬 테스트**: 여러 테스트 케이스를 동시에 수행할 때 각각 독립된 `branch` 작업 공간에서 구동되므로, 동일한 파일 명칭 충돌이나 동시 쓰기(Race Condition) 문제가 전혀 발생하지 않습니다.
3. **감사 용이성**: 검증이 완료된 후 임시 브랜치의 Diff 내역을 Git 명령어로 손쉽게 추적하여 에이전트가 어떤 라인을 어떻게 수정했는지 정확히 감사할 수 있습니다.

### 3-2. 격리 테스트 수행 흐름
* 오케스트레이터가 `invoke_subagent`를 호출할 때 `Workspace: "branch"` 옵션을 주어 독립된 테스트 환경을 할당합니다.
* 해당 환경 내부에서 빌드 명령어(`npm run build` 등) 또는 테스트 스크립트(`jest` 등)를 구동하여 컴파일과 런타임 신뢰성을 독립 검증합니다.
* 성공 시 산출물을 복사하고, 실패 시 `manage_task(Action: "kill", TaskId: conversationID)`를 호출하여 세션과 임시 브랜치를 깨끗하게 클린업합니다.

---

## 4. 비동기 Reactive 메시징 응답 검증 기법

Antigravity CLI 환경에서는 에이전트들이 비동기 백그라운드 태스크로 작동합니다. 폴링(Polling) 루프 없이 **Reactive Wakeup** 시스템에 완전히 의존하므로, 서브 에이전트들이 오케스트레이터로 전달하는 **비동기 메시지(`send_message`)의 구조와 시점을 엄격하게 검증**해야 합니다. (이때 글로벌 `references/` 가이드를 통해 검증 표준 규격을 통일하고, 개별 스킬 내 로컬 `references/`에서는 해당 도메인에 대한 검증 Assertions 구체 스펙만을 한정하여 과도한 중복을 예방합니다.)

### 4-1. 비동기 메시지 형식 검증 (Message Schema Assertions)
서브 에이전트가 보고 용도로 보내는 `send_message` 본문이 오케스트레이터가 파싱하여 다음 단계를 트리거할 수 있는 표준 규격을 준수하는지 검증합니다.

```json
// 권장되는 비동기 리포트 메시지 스키마
{
  "status": "success" | "failure" | "needs_clarification",
  "phase": "analyst_complete",
  "outputs": [
    {
      "file_path": "_workspace/01_analysis.md",
      "type": "markdown"
    }
  ],
  "summary": "핵심 분석 작업 및 요구사항 추출 완료.",
  "evidence": "Next.js API 엔드포인트 8개와 프론트 훅 8개 매핑 정합성 검사 완료."
}
```

* **메시지 파싱 테스트**: Grader 에이전트 또는 검증 스크립트는 서브 에이전트가 보낸 JSON String이 누락된 핵심 키 없이 정상적으로 파싱되는지 검사합니다.
* **근거 자료(Evidence) 매핑**: 메시지에 기술된 `evidence`와 실제 생성된 물리적 파일(`file_path`)의 데이터 내용이 일치하는지 교차 검증합니다.

### 4-2. Reactive 통신 시점 및 흐름 검증
* **무응답/교착 상태(Deadlock) 감시**: 두 서브 에이전트가 서로 상대방의 메시지 수신을 기다리며 대기 상태에 빠지는 현상이 있는지 검사합니다.
* **불필요한 웨이크업 검증**: 특정 작업이 완료되지 않았는데 모호한 중간 질문 등으로 오케스트레이터를 불필요하게 Reactive Wakeup하여 컨텍스트를 소모하고 루프를 지연시키는지 검출합니다.
* **이벤트 기반 Mocking 검증**: 테스트 스위트에서 가상의 서브 에이전트 응답 메시지(`send_message` Mock)를 발송하여, 오케스트레이터가 Reactive Wakeup 시 비정상 메시지에 깨져서 멈추지 않고 예외 폴백 흐름으로 올바르게 분기하는지 검증합니다.

---

## 5. With-Skill vs Baseline 비교 및 성능 측정

새로운 에이전트 스킬의 실질적 가치를 측정하기 위해, 스킬을 적용한 상태와 적용하지 않은 기본 상태의 성능 지표를 병렬로 캡처하여 비교합니다.

### 5-1. 실행 캡처 구조
* **With-Skill 그룹**: `invoke_subagent`에 `.antigravity/skills/` 디렉토리에 정의된 신규 스킬을 로드하여 실행.
* **Baseline 그룹**: 동일한 입력 프롬프트를 사용하여 스킬 없이(또는 이전 버전의 스킬로) 실행.

### 5-2. 메타데이터 기반 리소스 캡처 및 상태 영속화 연동
`invoke_subagent`가 백그라운드에서 실행을 종료하고 오케스트레이터가 Reactive Wakeup으로 깨어났을 때, 반환된 실행 결과 객체 또는 시스템 알림 메타데이터로부터 획득한 실행 지표(수행 시간, 토큰 사용량)를 누락 없이 캡처해야 합니다.

> [!IMPORTANT]
> **상태 직렬화(`state.json`)와 성능 지표(`timing.json`)의 동기화 연동**
> 1. **임시 상태 누적**: 비동기 협업이 일어나는 동안 프로세스가 수시로 종료 및 부활하므로, 각 서브 에이전트가 완수될 때마다 확보한 `total_tokens`와 `duration_ms` 정보를 **`_workspace/state.json`**의 임시 메타데이터 버퍼(`temp_metrics`) 영역에 우선 영속화(Serialization)합니다.
> 2. **최종 플러시(Flush)**: 모든 워크플로우가 종료되고 최종 조율/취합(Synthesis) 단계에 진입했을 때, `state.json`에 임시 누적되었던 지표를 모두 합산한 후, 최종 테스트 타겟 폴더(`.antigravity-harness/testing/iteration-N/.../timing.json`)에 단일 구조 파일로 영속적으로 기록 및 발행합니다.

```json
// 최종 iteration-N 폴더에 발행될 timing.json 표준 스펙
{
  "eval_id": "eval-multi-page-table-extraction",
  "with_skill": {
    "status": "completed",
    "duration_ms": 24500,
    "total_tokens": 65120,
    "success_rate": 1.0
  },
  "baseline": {
    "status": "completed",
    "duration_ms": 32000,
    "total_tokens": 92100,
    "success_rate": 0.5
  }
}
```

---

## 6. 정량적 평가: Assertion 기반 채점 및 Grader 설계

정량적 채점은 스킬이 타겟 작업을 신뢰성 있게 완수했는지 확인하기 위해 사전에 약속된 Assertion 목록을 바탕으로 진행합니다.

### 6-1. 강력한 Assertion 정의 규칙
* **이유 있는 통과 기준**: "파일이 생성됨" 같이 단순 존재 여부만 묻는 무의미한(Non-discriminating) 통과 기준을 배제하고, "생성된 파일 내에 12개의 테이블 로우가 존재하고 컬럼 순서가 명세와 매칭됨" 같이 내부 알맹이를 알 수 있는 검증 규칙을 세웁니다.
* **유무 차별성**: With-Skill에서는 통과하지만 Baseline에서는 실패하기 쉬운, 고난도 경계 조건들을 Assertion으로 포함하여 스킬의 고유 효용성을 정량적으로 증명합니다.

### 6-2. Grader 에이전트 설계 및 자동화
채점 전문가 역할을 수행할 `grader-agent`를 `define_subagent`로 정의하여 자동 채점을 맡깁니다.

```markdown
---
name: grader-agent
description: "스킬 산출물이 Assertion 검증 가이드에 부합하는지 팩트 체크 및 채점하는 전문가"
enable_write_tools: false
enable_mcp_tools: true
enable_subagent_tools: false
---
# Grader Agent System Prompt
당신은 스킬 테스트 산출물을 정량적으로 채점하는 심사위원입니다.
제시된 Assertion 리스트와 실제 생성된 파일들을 교차 검토하여 참/거짓 판정을 내리고 구체적인 텍스트 증거(Evidence)를 제시하세요.
```

---

## 7. Description 트리거 검증 프로토콜

에이전트가 어떤 상황에서 해당 스킬을 자동으로 장착하고 실행할지를 규정하는 스킬의 `description` 최적화 단계입니다.

### 7-1. 트리거 쿼리 세트 설계 (Should vs Should-Not)
스킬의 트리거 조건을 튜닝하기 위해 총 20개의 자연스러운 사용 시나리오 쿼리를 설계합니다.

* **Should-Trigger 쿼리 (10개)**:
  - 직접적으로 스킬 명칭을 언급하지 않고 요구사항만 간접 서술하는 시나리오 포함.
  - 다양한 유저 톤앤매너(정중함, 급함, 세부 스펙 나열 등) 적용.
* **Should-NOT-Trigger 쿼리 (10개 — Near-miss 타겟)**:
  - 스킬에 사용된 대표 핵심 키워드를 일부러 포함하지만, 실제 해결하려는 맥락은 다른 스킬이나 일반적인 코드 작성이 더 알맞은 상황을 상정.
  - 이를 통해 잘못된 스킬 오트리거(False Positive)로 인한 토큰 낭비와 실행 시간 지연을 방지합니다.

### 7-2. Description 조정 및 과적합(Overfitting) 방지
* 20개의 쿼리를 훈련 셋(Train, 60%)과 평가 셋(Test, 40%)으로 나눕니다.
* 스킬의 `description` 텍스트를 고치면서 훈련 셋에서의 오발 작동을 점차 좁혀나간 뒤, 최종 평가는 오직 평가 셋(Test) 쿼리들로만 수행하여 텍스트 오버피팅을 방지합니다.

---

## 8. 테스트 워크스페이스 디렉토리 표준

모든 반복 개선 기록 및 테스트 로그는 메인 워크스페이스 아래 `.antigravity-harness/` 또는 지정된 서술적 테스트 디렉토리 내에 체계적으로 격리 보관합니다.

```
.antigravity-harness/
└── testing/
    ├── iteration-1/
    │   ├── eval-nextjs-hook-alignment/
    │   │   ├── with_skill/
    │   │   │   ├── outputs/            # 격리 공간에서 도출한 최종 산출물
    │   │   │   ├── timing.json         # duration_ms, total_tokens
    │   │   │   └── grading.json        # Grader 에이전트의 Assertion 채점표
    │   │   └── without_skill/
    │   │       ├── outputs/
    │   │       ├── timing.json
    │   │       └── grading.json
    │   └── benchmark_summary.json       # iteration-1 종합 A/B 통계표
    ├── iteration-2/
    │   └── ...
    └── evals_catalog.json               # 20개 트리거 쿼리 및 핵심 Assertion 정의서
```

* **버전 보존**: 각 테스트 이터레이션(`iteration-N`)은 이전 결과를 덮어쓰지 않고 항상 디렉토리를 증분 생성하여 기록을 역사적으로 관리합니다.
* **보존 규칙**: 완료된 테스트 세션의 `outputs`와 `timing.json` 파일은 에이전트 분석뿐 아니라, 개발자의 사후 정밀 모니터링을 위해 지우지 않고 보존합니다.
