# Antigravity Harness 로컬 사전 테스트 가이드라인 (TEST_GUIDE)

본 가이드는 `agy plugin install` 명령을 실행해 Antigravity CLI의 정식 전역 플러그인으로 등록하기 전에, **로컬 샌드박스 환경에서 스킬(`SKILL.md`) 및 오케스트레이터 템플릿의 무결성과 비동기 상태 직렬화(`state.json`) 작동 여부를 안전하게 가상 모의 테스트(Simulation)하는 방법**을 규정합니다.

---

## 1. 사전 테스트의 필요성
Antigravity CLI는 비동기 백그라운드 구동 모델을 사용하므로, 플러그인으로 전역 등록된 이후 런타임 에러가 발생하면 디버깅이 까다롭습니다. 
따라서 로컬 폴더 상에서 **가상의 작업 공간(`_sandbox_workspace/`)**을 개설하여 에이전트들의 선언 및 상태 직렬화 복구가 온전하게 작동하는지 사전 모의 테스트를 수행하는 것이 필수적입니다.

---

## 2. 3단계 로컬 모의 테스트 시나리오

### 1단계: 정적 규격 검증 (Lint & Spec Check)
본 패키지의 Front Matter와 도구 권한 변수명이 완전하게 통일되어 있는지 정적으로 확인합니다.

* **체크리스트**:
  1. [.antigravity/agents/](file:///Users/hyeungukno/Documents/harness_with_rev/harness/antigravity-harness/SKILL.md#L38-L49) 하위 에이전트 명세에 공식 도구명(`enable_write_tools`, `enable_mcp_tools`, `enable_subagent_tools`)이 명시되어 있는가? (축약형 엄금)
  2. 스킬 본문(`SKILL.md`)에는 도구 권한 Front Matter가 완전히 배제되어 있는가?
  3. 모든 자원 클린업이 `manage_task(Action: "kill", TaskId: conversationID)` 형태로 설계되어 있는가?

---

### 2단계: 로컬 샌드박스 가상 구동 테스트 (Simulation)
현재의 메인 에이전트(나)를 활용하여, 하네스 오케스트레이터의 자바스크립트 런타임 제어 흐름이 오류 없이 동작하는지 가상 샌드박스 영역에서 구동해 봅니다.

* **테스트 준비 작업**:
  1. 프로젝트 루트 경로에 `_sandbox_workspace/` 디렉토리를 임시 생성합니다.
  2. 가상의 입력 파일 `_sandbox_workspace/00_input.txt`를 생성하고 간단한 개발 분석 주제(예: "간단한 Python 계산기 프로그램")를 적어둡니다.

* **모의 실행 프롬프트 (메인 에이전트에게 지시)**:
  메인 에이전트에게 샌드박스 실행 제어 흐름을 직접 타게 하여 스폰 과정의 에러 유무를 확인합니다:
  ```markdown
  "현재 작업 공간의 `antigravity-harness/references/orchestrator-template.md`에 있는 
   자바스크립트 코어 스크립트 템플릿을 분석해줘. 그리고 `_sandbox_workspace/` 폴더를 
   기준으로 `loadAgentDefinition` 함수가 `.antigravity/agents/` 디렉토리(여기서는 테스트용 
   에이전트 md 파일들을 로컬로 임시 생성하여 진행)의 마크다운 파일을 올바르게 읽고 
   Front Matter를 성공적으로 파싱하는지 드라이런 테스트 코드를 실행해줘."
  ```

---

### 3단계: 상태 직렬화 (`state.json`) 및 Reactive Wakeup 복구 검증
비동기 복귀 시 온메모리 로컬 변수가 소멸하는 런타임 치명 결함이 해결되었는지 검증하기 위해, 수동으로 가짜 상태 파일을 주입하여 역직렬화(Deserialization) 복구 능력을 테스트합니다.

* **상태 유실 모의 테스트 프로토콜**:
  1. 수동으로 `_sandbox_workspace/state.json` 파일을 작성하여 이전 단계가 완료된 것처럼 상태를 주입합니다:
     ```json
     {
       "current_phase": "WAITING_FOR_ANALYST",
       "completed_count": 0,
       "active_agents": {
         "test-analyst": "conv-mock-12345"
       },
       "history": []
     }
     ```
  2. 메인 에이전트에게 가상의 완료 메시지를 던지며 Reactive Wakeup 복구를 요구합니다:
     ```markdown
     "지금 `_sandbox_workspace/state.json` 파일이 생성되어 있어. 이 상태에서 
      보낸 사람(`SenderID`)이 `conv-mock-12345` 이고, 분석 완료 문서가 
      `_sandbox_workspace/01_analysis.md`에 생성되어 있다는 Reactive Wakeup 메시지를 
      받았다고 가정하고 오케스트레이터 런타임 제어기(`orchestrate` 함수)를 돌려줘.
      오케스트레이터가 state.json 상태를 로드(역직렬화)하여 WAITING_FOR_ANALYST 상태를 
      메모리에 올바르게 복구하고, WAITING_FOR_BUILDER 단계로 안전하게 전이하며 
      state.json을 갱신하는지 증명해줘."
     ```

---

## 3. 테스트 통과 및 정식 등록 절차
* 위 1~3단계의 드라이런 모의 시뮬레이션에서 예외 참조(`undefined`) 에러나 JSON 파싱 예외 없이 상태 전이가 100% 매끄럽게 기록된다면 로컬 무결성 테스트가 완료된 것입니다.
* 테스트 통과 완료 즉시, 다음 명령어 한 줄로 사용자 전역 환경에 플러그인 등록을 완수하십시오:
  ```bash
  agy plugin install /Users/hyeungukno/Documents/harness_with_rev/harness/antigravity-harness
  ```
