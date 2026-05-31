---
name: antigravity-harness
description: "Antigravity CLI 환경에서 최적화된 하네스를 구성합니다. 전문 서브 에이전트를 define_subagent로 정의하고 이들을 invoke_subagent로 소환해 협업시키는 아키텍처 구축 메타 스킬. (1) 'Antigravity 하네스 구성해줘' 요청 시, (2) 'Gemini 에이전트 팀 설계해줘' 요청 시, (3) 신규 도메인에 대한 서브 에이전트 조율 체계를 구축하고자 할 때 사용."
---

# Antigravity Harness — Subagent Team & Skill Architect

Antigravity CLI의 에이전트 스폰 메커니즘(`define_subagent`, `invoke_subagent`)과 비동기 통신 시스템(`send_message`)을 활용하여, 특정 도메인에 특화된 서브 에이전트 팀과 이들이 사용할 스킬을 자동 설계·생성하는 메타 스킬입니다.

**핵심 원칙:**
1. 서브 에이전트 정의 사양(`.antigravity/agents/`)과 스킬(`.antigravity/skills/`)을 생성합니다.
2. **동적 서브 에이전트 정의(`define_subagent`) 및 호출(`invoke_subagent`)을 기본 실행 모드로 사용합니다.**
3. **CLAUDE.md에 하네스 포인터를 등록합니다.** — 새 세션에서 오케스트레이터가 올바르게 트리거되도록 최소한의 규칙을 등록합니다.
4. **Reactive Wakeup 모델을 활용합니다.** — 루프를 돌며 대기(Polling)하지 않고, 메시지 수신 이벤트를 통해 비동기적으로 깨어나 작동하도록 조율 흐름을 구성합니다.

---

## 실행 워크플로우

### Phase 0: 현황 감사
하네스 스킬이 트리거되면 먼저 기존 하네스 현황을 확인합니다.
1. `프로젝트/.antigravity/agents/`, `프로젝트/.antigravity/skills/`, `프로젝트/CLAUDE.md`를 읽습니다.
2. 신규 구축인지, 기존 하네스의 확장/수정인지 분기하여 필요한 단계만 실행 계획으로 수립합니다.

### Phase 1: 도메인 분석
1. 사용자 요청에서 핵심 도메인을 파악하고, 작업의 병렬성 및 의존 관계를 식별합니다.
2. 프로젝트 코드베이스(기술 스택, 모듈 구조)를 파악하고, 에이전트들이 접근해야 할 디렉토리 및 도구 권한 범위를 결정합니다.

### Phase 2: 팀 아키텍처 설계
Antigravity CLI는 `define_subagent`로 서브 에이전트의 유형을 선언한 뒤, `invoke_subagent`로 동적/비동기 인스턴스를 스폰하는 구조를 갖습니다.

* **동적 에이전트 스폰 모드 (기본)**: 2개 이상의 에이전트가 조율될 때 권장됩니다. 오케스트레이터가 `define_subagent`로 각 역할을 사전 선언하고, 워크플로우 진행 상황에 맞춰 `invoke_subagent`로 스폰합니다.
* **작업공간(Workspace) 격리 전략**:
  - `inherit` (기본): 부모 에이전트의 작업 환경을 그대로 물려받습니다.
  - `branch`: 완전히 격리되어 테스트하거나 다른 브랜치에서 병렬 개발을 수행할 때 사용합니다.
  - `share`: 독립적으로 브랜치를 제어하되, 하나의 작업 디렉토리를 Git worktree 방식으로 공유하여 병렬 연산을 수행합니다.

### Phase 3: 서브 에이전트 사양 및 스킬 Front Matter 표준 설계
각 에이전트 및 스킬 정의 시, Antigravity CLI 엔진의 올바른 해석을 위해 **Front Matter 명세를 분리하여 작성**합니다.

* **서브 에이전트 정의 (`프로젝트/.antigravity/agents/{name}.md`)**:
  반드시 YAML Front Matter에 공식 명칭의 도구 권한(`enable_write_tools`, `enable_mcp_tools`, `enable_subagent_tools`)을 필수 포함해야 합니다.
  ```markdown
  ---
  name: analyst
  description: "요구사항 분석 및 기술 스택 감사 전문가"
  enable_write_tools: false        # 파일 쓰기 및 명령어 실행 허용 여부
  enable_mcp_tools: true          # 외부 MCP 도구 사용 허용 여부
  enable_subagent_tools: false     # 하부 서브 에이전트 스폰(define/invoke) 권한 여부
  ---
  # Analyst Agent
  (이하 System Prompt 및 페르소나 정의...)
  ```

* **스킬 정의 (`프로젝트/.antigravity/skills/{name}/SKILL.md`)**:
  스킬은 절차적 지침을 제공하므로 도구 권한 필드가 필요 없으며, `name`과 `description` 필드만으로 간결하게 구성합니다.
  ```markdown
  ---
  name: code-review
  description: "코드베이스의 스타일 가이드, 보안 취약점을 감사하는 전문가용 스킬."
  ---
  # Code Review Skill
  (이하 Progressive Disclosure에 따른 핵심 작업 절차 기재...)
  ```

### Phase 4: 스킬 생성
에이전트들이 참고할 절차적 지식을 `프로젝트/.antigravity/skills/{name}/SKILL.md`에 작성합니다.
* **Progressive Disclosure**: 스킬 본문은 500줄 이내로 간결히 유지하고, 구체적인 도메인 지식이나 스크립트는 로컬 `references/` 및 `scripts/`로 분리하여 필요할 때만 불러오도록 구성합니다. 로컬 `references/`와 하네스 팩토리 글로벌 `references/`를 엄격히 분별하여 배치합니다.

### Phase 5: 통합 및 오케스트레이션 (Antigravity 네이티브 및 상태 직렬화 프로토콜)
오케스트레이터 스킬은 전체 서브 에이전트의 정의, 호출 및 비동기 상태 전환 흐름을 조율하는 최상위 조정 스킬입니다.

* **동적 파일 파싱 & `define_subagent`**:
  에이전트 명세를 스크립트에 하드코딩하지 않고, `.antigravity/agents/{name}.md` 파일을 `read_file`로 먼저 읽어들인 후 Front Matter의 도구 권한 정보와 마크다운 바디(System Prompt)를 동적으로 파싱하여 `define_subagent`에 인젝션하는 흐름으로 구현합니다.
* **`invoke_subagent` 흐름**: 작업 흐름에 따라 순차 또는 병렬로 에이전트를 스폰하며, 반환 구조 `{ conversationID: string, status: string }`를 정확히 바인딩합니다.
* **`send_message` 흐름**: 에이전트 스폰 시 반환받은 `conversationID`를 수신처(Recipient)로 지정하여 비동기 메시지를 주고받습니다.
* **Reactive Wakeup & 상태 직렬화(State Serialization) 프로토콜 (필수)**:
  * **메모리 소멸 모순 해결**: 오케스트레이터는 비동기 백그라운드 구동 모델을 사용하므로, 에이전트들이 작업하는 동안 일시 유휴(Idle) 상태가 되어 프로세스가 종료됩니다. 이때 로컬 변수(카운터, 대기 중인 ID 목록 등)가 완전히 소멸됩니다.
  * **직렬화 규약**: 비동기 호출을 전송한 직후, 오케스트레이터는 현재 진행 단계(`current_phase`), 완수된 개수(`completed_count`), 스폰된 인스턴스 ID 목록(`active_agents`) 등의 상태 데이터를 **`_workspace/state.json`** 파일에 JSON 포맷으로 영속화해야 합니다.
  * **역직렬화(Wakeup 진입점)**: Reactive Wakeup 메시지에 의해 깨어났을 때, 오케스트레이터는 진입점 초입에서 즉시 `_workspace/state.json`을 읽어 이전 상태를 메모리에 복구한 뒤 수신 메시지와 통합하여 다음 분기 처리를 수행합니다.
* **`manage_task` 자원 정리**:
  모든 서브 에이전트의 작업이 종료되면, `manage_task` 도구를 호출하고 `TaskId` 매개변수에 `conversationID`를 매핑하고 Action을 `"kill"`로 설정하여 좀비 인스턴스 리소스를 완벽히 제거합니다.

### Phase 6: 검증 및 테스트
* 모든 `define_subagent` 명세가 Antigravity 도구 스펙 및 공식 필드명에 일치하는지 확인합니다.
* 비동기 런타임 상에서 Reactive Wakeup 시 `_workspace/state.json`이 누락 없이 동기화되고 복구되는지 드라이런 테스트를 거쳐 교착 상태를 예방합니다.
* `CLAUDE.md`에 Antigravity 하네스를 실행하기 위한 트리거 규칙과 포인터를 등록합니다.

---

## 산출물 체크리스트

- [ ] `프로젝트/.antigravity/agents/` — **서브 에이전트 정의 파일 및 Front Matter 생성**
- [ ] `프로젝트/.antigravity/skills/` — 에이전트용 스킬 파일들 (SKILL.md + references/)
- [ ] Antigravity 오케스트레이터 스킬 1개 (`define_subagent`, `invoke_subagent`, `send_message` 도구 명시)
- [ ] 비동기 Reactive Wakeup 모델 준수 (폴링 루프 배제)
- [ ] `CLAUDE.md` 하네스 포인터 등록 (Antigravity 트리거 전용)
