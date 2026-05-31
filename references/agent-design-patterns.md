# Antigravity 에이전트 팀 디자인 패턴

Antigravity CLI 환경에서 `define_subagent`와 `invoke_subagent` 도구를 조합하여 견고하고 효율적인 멀티-에이전트 협업 체계를 구축하는 6가지 디자인 패턴 가이드라인입니다.

> [!NOTE]
> **디렉토리 컨텍스트 명확화 (Global vs Local references)**
> * **글로벌 references (`antigravity-harness/references/agent-design-patterns.md`)**: 하네스 아키텍처 관점에서의 멀티-에이전트 협업 패턴론, 상태 직렬화 공통 규약, 보안 권한 매핑 표준을 정의합니다.
> * **로컬 references (`.antigravity/skills/{skill-name}/references/domain-rules.md`)**: 특정 개별 스킬 도메인 영역에 속하는 전용 협업 토론 규칙, 예외 케이스 처리 등을 정의하여 컨텍스트 효율을 최적화합니다.

---

## 1. Antigravity 협업 도구 기초

Antigravity CLI 환경에서 에이전트 협업을 디자인할 때는 다음 3가지 도구를 기반으로 설계합니다:

1. **`define_subagent` (선언)**:
   * 에이전트의 유형(`name`), 역할(`description`), 행동 지침(`system_prompt`), 그리고 **공식 도구 권한**(`enable_write_tools`, `enable_mcp_tools`, `enable_subagent_tools`)을 지정하여 런타임에 등록합니다. (축약형 표기는 엄금합니다)
2. **`invoke_subagent` (스폰)**:
   * 정의된 에이전트 유형(`TypeName`)을 기반으로 독립된 인스턴스를 실행합니다. (반환 구조: `{ conversationID: string, status: string }` 바인딩)
   * `Workspace` 옵션을 활용하여 파일 격리 수준을 결정합니다.
     - `inherit`: 부모 작업 공간을 공유하여 직접 파일 읽기/쓰기를 통해 협업.
     - `branch` / `share`: 독립적인 테스트 브랜치나 병렬 개발 격리 시 사용.
3. **`send_message` (통신)**:
   * 스폰된 서브 에이전트와 메인 오케스트레이터 간에 비동기적으로 메시지를 주고받아 상태 및 데이터를 교환합니다.
4. **`manage_task` (정리)**:
   * 스폰된 서브 에이전트 자원 종료 시 `manage_task(Action: "kill", TaskId: conversationID)`를 활용하여 리소스를 완벽히 클린업합니다.

---

## 2. 6대 아키텍처 패턴 구현 가이드 (상태 직렬화 규약 준수)

비동기 백그라운드 런타임에서는 Reactive Wakeup을 기다려 대기 상태로 들어갈 때 **로컬 메모리 변수(태스크 ID, 완료 카운터 등)가 소멸**합니다. 따라서 모든 패턴은 진행 정보를 **`_workspace/state.json`**에 필수 직렬화(Serialization)하여 관리해야 합니다.

### ① 파이프라인 (Pipeline) — 순차 의존 작업
작업이 단계별로 강하게 의존하여 순차적으로 진행되는 흐름입니다.

```
[오케스트레이터] 
  │ ── invoke_subagent(analyst) ──▶ 결과 획득 (state.json에 ID 기록 후 Idle)
  │ ── [Reactive Wakeup] ──▶ state.json 로드 후 invoke_subagent(builder) ──▶ 결과 획득
  ▼
[최종 산출물 생성]
```
* **구현 방식**:
  1. `analyst` 서브 에이전트를 `invoke_subagent`로 호출하고, 발급받은 `conversationID`를 `state.json`에 기록한 뒤 즉시 유휴 상태에 진입합니다.
  2. `analyst` 완료 메시지 수신으로 Reactive Wakeup 시, `state.json`을 읽어 분석 결과 경로(`_workspace/01_analysis.md`)를 확보한 후 `builder` 서브 에이전트를 스폰합니다. (사용한 analyst는 `manage_task`로 즉시 소멸 처리)

### ② 팬아웃/팬인 (Fan-out/Fan-in) — 비동기 병렬 처리
여러 독립적인 전문가 에이전트를 한 번에 동시 실행하여 결과를 수집하고 통합합니다.

```
                  ┌─ invoke_subagent(worker_A) ─▶ send_message(완료) ─┐
[오케스트레이터] ┼─ invoke_subagent(worker_B) ─▶ send_message(완료) ─┼─▶ [Reactive Wakeup마다 state.json 갱신]
                  └─ invoke_subagent(worker_C) ─▶ send_message(완료) ─┘
```
* **구현 방식**:
  1. `invoke_subagent`를 연달아 비동기 호출하여 병렬 작동시킵니다.
  2. 모든 스폰된 `conversationID` 목록과 `completed_count: 0`을 `state.json`에 직렬화 저장하고 프로세스를 즉시 종료합니다.
  3. 완료 메시지가 도착할 때마다 Reactive Wakeup이 활성화되며, `state.json`을 읽어 완료된 에이전트를 `manage_task`로 정리하고 `completed_count`를 1씩 증분하여 다시 `state.json`에 저장합니다.
  4. `completed_count`가 총 에이전트 수에 도달하면 최종 취합 및 결과 통합을 진행합니다.

### ③ 전문가 풀 (Expert Pool) — 동적 라우팅
입력된 태스크의 성격에 따라 최적의 하부 전문가 에이전트를 동적으로 선택하여 호출합니다.
* **구현 방식**:
  1. `define_subagent`로 여러 하부 전문가 타입을 등록해 둡니다.
  2. 라우터 역할을 하는 분석 에이전트가 입력을 분석하여 필요한 에이전트 유형을 판별하고, 이 분류 결과를 `state.json` 내 `target_expert` 필드에 영속화합니다.
  3. Reactive Wakeup 시 `target_expert`를 불러와 해당 전문가를 `invoke_subagent`로 동적 스폰하여 해결해 나갑니다.

### ④ 생성-검증 (Producer-Reviewer) — 루프 기반 품질 보증
산출물을 만드는 에이전트와 이를 철저히 감사하는 에이전트가 쌍으로 동작하며 높은 신뢰성을 보장합니다.
* **구현 방식**:
  1. `producer`를 스폰해 초안을 작성합니다. (진행 차수 `loop_count: 1`을 `state.json`에 기록)
  2. `reviewer`를 스폰하여 초안을 검사하고 피드백을 생성합니다. (사용한 producer는 `manage_task`로 kill)
  3. 검증 실패 시, `state.json`의 `loop_count`를 갱신하고 피드백을 `send_message`에 담아 `producer`를 재호출(최대 2~3회 제한)하여 지속해서 수정을 보완해 나갑니다.

### ⑤ 감독자 (Supervisor) — 동적 작업 목록 관리
중앙의 감독자 에이전트가 전체 진행 상태 및 작업 큐를 파일에 파싱해 관리하며 여러 워커 에이전트의 스케줄링을 제어합니다.
* **구현 방식**:
  * 메인 오케스트레이터가 감독자 역할을 수행합니다.
  * 마이그레이션하거나 변환할 전체 대상 파일 목록을 `state.json` 내 `queue` 배열에 관리합니다.
  * 워커가 완료를 보고할 때마다 Reactive Wakeup하여 `state.json`에서 `queue.shift()`로 새 파일을 꺼내 `send_message`로 분배하고 상태를 업데이트합니다. (완료된 워커 중 유휴 상태가 된 자원은 즉시 `manage_task` 처리)

### ⑥ 계층적 위임 (Hierarchical Delegation) — 재귀적 위임
문제 규모가 매우 클 때, 상위 에이전트가 하부 에이전트를 스폰하고, 하부 에이전트가 또 자신의 서브 에이전트를 정의 및 호출하는 계층 구조를 만듭니다.
* **구현 방식**:
  * Antigravity CLI의 강력한 기능인 **`enable_subagent_tools: true`** 설정을 활용합니다.
  * `define_subagent` 호출 시 `enable_subagent_tools` 권한을 켜주면, 해당 서브 에이전트도 내부적으로 `define_subagent`와 `invoke_subagent`를 사용하여 하부 에이전트를 재귀적으로 조직할 수 있게 됩니다.
  * 하위 실무 그룹 역시 자신들만의 `state.json` 격리 상태를 영속화하여 Reactive Wakeup 계층이 서로 교착되지 않도록 보호해야 합니다.
  * *주의*: 너무 깊은 계층(3단계 이상)은 컨텍스트 손실이 클 수 있으므로 2단계 구조를 권장합니다.

---

## 3. 에이전트 권한 분리 원칙 (Security & Boundary)

Antigravity 하네스는 에이전트를 설계할 때 역할에 맞는 **최소 권한 원칙**을 엄격하게 적용하여 안전한 환경을 유지합니다:

1. **읽기 전용 에이전트(코드 분석/리서치)**:
   * `enable_write_tools: false`, `enable_mcp_tools: true`, `enable_subagent_tools: false`
   * 실수로 원본 코드베이스가 훼손되거나 덮어씌워지는 사고를 완벽하게 차단합니다.
2. **구현 및 빌드 에이전트**:
   * `enable_write_tools: true`, `enable_mcp_tools: true`, `enable_subagent_tools: false`
   * 코드를 수정하고 파일에 기록할 수 있는 권한을 제공합니다.
3. **계층적 총괄 에이전트**:
   * `enable_subagent_tools: true`
   * 하위 실무진을 직접 조직할 수 있는 강력한 위임 권한을 부여합니다. (총괄 역시 오용 방지를 위해 구현이 불필요하면 `enable_write_tools: false` 상태로 보관합니다)
