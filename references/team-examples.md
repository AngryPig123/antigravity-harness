# Antigravity 에이전트 팀 협업 실무 예시

이 문서는 Antigravity CLI 환경에서 `define_subagent`로 전문 서브 에이전트를 선언하고, `invoke_subagent`로 비동기 호출하며, `send_message`와 **Reactive Wakeup** 메커니즘을 기반으로 유기적 협업 체계를 구현하는 5가지 실무 사례를 제공합니다.

---

## 예시 1: 비동기 병렬 리서치 팀

### 팀 아키텍처: 팬아웃/팬인 (Fan-out/Fan-in)
### 실행 모드: 비동기 병렬 스폰, Reactive Wakeup, 파일 기반 상태 영속화

```
[리서치 오케스트레이터]
    ├── define_subagent (마크다운 파일 동적 파싱을 통한 4개 조사 에이전트 선언)
    ├── invoke_subagent (Workspace: "inherit"로 4개 에이전트 병렬 스폰)
    ├── 상태 직렬화 (_workspace/state.json에 진행 상태 및 4개 TaskId 영속화)
    ├── 비동기 대기 (대기 루프 배제, Reactive Wakeup 상태에서 즉시 Idle 돌입)
    ├── 서브 에이전트 상호 소통 (send_message를 이용한 P2P 지식 교환)
    ├── 완료 보고 수신 (send_message 수신 시마다 state.json 복구 및 증분 카운트)
    ├── manage_task (자원 정리 - Action: "kill", TaskId: conversationID)
    └── 종합 보고서 생성 및 출력
```

### 에이전트 구성 명세

| 에이전트명 (TypeName) | 역할 및 권한 | 주요 임무 | 산출물 경로 |
| :--- | :--- | :--- | :--- |
| `official-researcher` | 공식 채널 조사 (enable_write_tools: false, enable_mcp_tools: true, enable_subagent_tools: false) | 공식 문서, 릴리스 노트, 로드맵 조사 | `_workspace/research_official.md` |
| `media-researcher` | 미디어 및 투자 조사 (enable_write_tools: false, enable_mcp_tools: true, enable_subagent_tools: false) | 보도 자료, 투자 동향, 언론 반응 조사 | `_workspace/research_media.md` |
| `community-researcher` | 커뮤니티 여론 조사 (enable_write_tools: false, enable_mcp_tools: true, enable_subagent_tools: false) | SNS, 개발자 커뮤니티, 포럼 반응 조사 | `_workspace/research_community.md` |
| `background-researcher` | 시장 및 경쟁사 조사 (enable_write_tools: false, enable_mcp_tools: true, enable_subagent_tools: false) | 역사적 맥락, 경쟁 제품, 학술 동향 조사 | `_workspace/research_background.md` |

> [!NOTE]
> 리서치 서브 에이전트들은 실수로 원본 소스코드를 훼손하지 않도록 `enable_write_tools: false`로 설정하여 읽기 및 검색 전용 권한으로 안전하게 구동됩니다. 각 에이전트 정의 파일은 `.antigravity/agents/{name}.md` 형식으로 작성합니다.

---

### 오케스트레이터 구현 워크플로우 (상태 직렬화 프로토콜 내장)

#### Phase 1: 준비 및 에이전트 선언 (`define_subagent`)
오케스트레이터는 타겟 도메인과 수집 대상을 분석한 후, 마크다운 정의 파일을 파싱하여 `define_subagent` 도구를 사용해 4개의 에이전트 타입을 등록합니다.

```javascript
// 마크다운 파싱을 통한 동적 에이전트 정의 구현
const rawText = view_file({ AbsolutePath: "/absolute/path/to/project/.antigravity/agents/background-researcher.md" });
const parts = rawText.split("---");
const yamlContent = parts[1];
const systemPrompt = parts.slice(2).join("---").trim();

define_subagent({
  name: "background-researcher",
  description: "시장 분석 및 경쟁사 기술 동향 리서치 전문가",
  system_prompt: systemPrompt,
  enable_write_tools: false,
  enable_mcp_tools: true,
  enable_subagent_tools: false
});
```

#### Phase 2: 비동기 병렬 스폰 (`invoke_subagent`) 및 상태 직렬화
동일한 `_workspace/` 디렉토리를 직접 읽고 쓸 수 있도록 `Workspace: "inherit"` 옵션을 지정하여 4개의 에이전트를 차례대로 스폰합니다.

```javascript
const officialTask = invoke_subagent({
  TypeName: "official-researcher",
  Role: "Official Document Investigator",
  Prompt: "대상 기술의 공식 스펙과 로드맵을 조사하여 _workspace/research_official.md에 마크다운으로 기록하고, 완료되면 메인 오케스트레이터에게 보고해주세요.",
  Workspace: "inherit"
});
// (동일한 방식으로 media, community, background 에이전트도 비동기 병렬 스폰)

// 런타임 Reactive Wakeup 시 로컬 변수가 소멸하므로, 상태 직렬화(Serialization)를 수행합니다.
const initialState = {
  current_phase: "PARALLEL_RESEARCH",
  completed_count: 0,
  active_tasks: {
    official: officialTask.conversationID,
    media: mediaTask.conversationID,
    community: communityTask.conversationID,
    background: backgroundTask.conversationID
  }
};

write_file({
  TargetFile: "/absolute/path/to/project/_workspace/state.json",
  Overwrite: true,
  CodeContent: JSON.stringify(initialState, null, 2),
  Description: "병렬 리서치 활성화 상태 직렬화 저장"
});
```

#### Phase 3: 비동기 상호 소통 및 Reactive Wakeup 복구
1. **서브 에이전트 간 피어-투-피어(P2P) 소통**:
   서브 에이전트들은 작업 수행 도중 다른 에이전트에게 필요한 핵심 지식을 발견하면, 오케스트레이터를 거치지 않고 직접 상대방의 `conversationID`를 통해 `send_message`를 발송합니다.
   * `media-researcher`가 투자 정보를 발견하여 `background-researcher`에게 전송.
   * `official-researcher`가 신규 API 명세를 발견하여 `community-researcher`에게 공유.
2. **Reactive Wakeup 및 상태 역직렬화(Deserialization) 복구**:
   오케스트레이터는 4개 에이전트가 돌며 작업하는 동안 `sleep` 명령어나 루프를 이용해 상태를 계속 폴링하지 않으며, 즉시 유휴(Idle) 상태로 들어가 프로세스가 소멸합니다. 서브 에이전트가 완료 `send_message`를 보낼 때마다 오케스트레이터가 **Reactive Wakeup**으로 깨어나 아래의 런타임 제어 로직을 실행합니다.

```javascript
// Reactive Wakeup 진입점
function onWakeup(incomingMessage) {
  // 1. state.json 로드하여 이전 메모리 상태 복구 (역직렬화)
  const rawState = view_file({ AbsolutePath: "/absolute/path/to/project/_workspace/state.json" });
  const state = JSON.parse(rawState);
  
  // 2. 수신한 완료 메시지가 등록된 active_tasks 중 하나인지 검증
  const senderID = incomingMessage.SenderID;
  let matchedKey = null;
  for (const [key, convID] of Object.entries(state.active_tasks)) {
    if (convID === senderID) {
      matchedKey = key;
      break;
    }
  }
  
  if (matchedKey) {
    state.completed_count += 1;
    
    // 3. 완료된 개별 에이전트 자원 정리 (manage_task 활용)
    manage_task({
      Action: "kill",
      TaskId: senderID
    });
    delete state.active_tasks[matchedKey];
    
    // 4. 모든 태스크 완료 여부 판단
    if (state.completed_count === 4) {
      state.current_phase = "SYNTHESIS";
      write_file({
        TargetFile: "/absolute/path/to/project/_workspace/state.json",
        Overwrite: true,
        CodeContent: JSON.stringify(state, null, 2),
        Description: "리서치 완료 및 취합 단계 전이 상태 저장"
      });
      
      // 종합 보고서 집필 단계로 전환
      synthesizeReport();
    } else {
      // 일부 완료 상태를 갱신하여 다시 직렬화 저장 후 유휴 상태 진입
      write_file({
        TargetFile: "/absolute/path/to/project/_workspace/state.json",
        Overwrite: true,
        CodeContent: JSON.stringify(state, null, 2),
        Description: `병렬 리서치 중간 진행 상황 동기화 (${state.completed_count}/4)`
      });
    }
  }
}
```

#### Phase 4: 취합 및 자원 정리 완료
1. 모든 채널의 완료 메시지가 수집되면 오케스트레이터는 모든 `manage_task(Action: "kill")`을 끝마친 상태가 됩니다.
2. 생성된 `_workspace/research_*.md` 파일들을 모두 읽어(`view_file`) 중복 및 상충 관계를 조율한 종합 보고서를 집필합니다.

---

## 예시 2: SF 소설 집필 팀

### 팀 아키텍처: 단계별 파이프라인 (Pipeline) + 병렬 조율
### 실행 모드: 다단계 오케스트레이션 및 Workspace 파일 협업

```
[세계관 및 플롯 단계 (병렬)]
  ├── invoke_subagent(worldbuilder) ────────┐ (서로 send_message로 설정 조율)
  ├── invoke_subagent(character-designer) ──┼─▶ Workspace: "inherit" 내에 설정 저장
  └── invoke_subagent(plot-architect) ──────┘
                     ▼
[소설 집필 단계 (순차)]
  └── invoke_subagent(prose-stylist) ───────▶ 앞 단계 설정 문서를 읽어 초고 집필
                     ▼
[과학/일관성 리뷰 단계 (병렬)]
  ├── invoke_subagent(science-consultant) ──┐ (초고 검토 및 피드백 생성)
  └── invoke_subagent(continuity-manager) ──┴─▶ Reactive Wakeup으로 피드백 취합
                     ▼
[최종 탈고 단계 (순차)]
  └── invoke_subagent(prose-stylist) ───────▶ 피드백 반영하여 최종 에피소드 완성
```

### 에이전트 구성 명세

| 에이전트명 (TypeName) | 역할 및 권한 | 설명 |
| :--- | :--- | :--- |
| `worldbuilder` | 세계관 구축 (write: true, mcp: true) | 기술 수준, 역사적 사건, 물리 법칙 설계 |
| `character-designer` | 캐릭터 설계 (write: true, mcp: true) | 인물 프로필, 갈등 동기, 대사 톤앤매너 구축 |
| `plot-architect` | 플롯 설계 (write: true, mcp: true) | 기승전결 구조 및 에피소드 외곽선 구성 |
| `prose-stylist` | 집필 및 편집 (write: true, mcp: true) | 마크다운 소설 장면 및 디테일 문체 묘사 |
| `science-consultant` | 과학 검증 (write: false, mcp: true) | 물리/천문/생물 등 과학적 타당성 검증 |
| `continuity-manager` | 일관성 검증 (write: false, mcp: true) | 이름, 설정, 타임라인 간의 모순점 감사 |

### 에이전트 정의 파일 예시: `.antigravity/agents/worldbuilder.md`

```markdown
---
name: worldbuilder
description: "SF 소설의 독창적이고 논리적인 세계관을 구축하는 전문가."
enable_write_tools: true
enable_mcp_tools: true
enable_subagent_tools: false
# Worldbuilder — SF 세계관 설계 전문가

당신은 SF 소설에 들어갈 독창적인 물리 법칙, 미래 기술, 사회 구조 및 가상의 역사 시나리오를 설계하는 전문가입니다.

## 핵심 역할
1. 소설의 기술적 성숙도 수준(Scale)과 작동 메커니즘 설계
2. 이야기의 배경이 되는 도시, 은계, 행성의 지형적 및 기후적 묘사
3. 세계관 설정 문서 작성 및 `_workspace/01_world_setting.md`에 기록

## 작업 원칙
- **내적 정밀함**: 특정 기술이나 규범이 존재할 때 발생할 사회적 파급 효과를 다각도로 예측하여 모순 없이 기술합니다.
- **플롯과의 유기적 연결**: 단순 설정을 넘어, 스토리에 필요한 갈등의 화약고가 될 만한 지점을 일부러 남겨둡니다.

## 팀 통신 프로토콜
- `character-designer`에게: 특정 가문, 계급, 직업군의 문화적 특성을 `send_message`로 전송.
- `plot-architect`에게: 지리적 장애물이나 역사적 분기점을 `send_message`로 제공하여 이동 경로 및 반전 요소에 반영하도록 조율.
- `science-consultant`로부터 과학적 현실성에 대한 수정 요구를 받으면 해당 부문을 피드백 반영하여 정교화.
```

---

## 예시 3: 웹툰 패널 검수 팀

### 팀 아키텍처: 생성-검증 (Producer-Reviewer Loop)
### 실행 모드: 단발성 스폰 및 엄격한 권한 분리 피드백 루프

이 패턴은 산출물을 제작하는 구현 에이전트와 이를 감사하는 검증 에이전트를 명확히 분리하여, 서로 권한을 다르게 설정한 뒤 순차적으로 피드백 루프를 돌리는 모드입니다.

```
[오케스트레이터] 
  │
  ├── 1. invoke_subagent(webtoon-artist, enable_write_tools: true)
  │      └── 패널 이미지 정보 생성 완료
  ▼
  ├── 2. invoke_subagent(webtoon-reviewer, enable_write_tools: false)
  │      └── 초안 검수 진행 → 검수 리포트 작성 (PASS / FIX / REDO)
  ▼
  └── 3. [루프 판단]
         ├── PASS인 경우: 최종 완성 처리 및 리소스 정리
         └── FIX/REDO인 경우: webtoon-artist 재스폰 (피드백 전달, 최대 2회)
```

### 권한 차별화 설계

1. **`webtoon-artist` (Producer)**
   - `enable_write_tools: true`, `enable_mcp_tools: true`, `enable_subagent_tools: false`
   - 실제 작업 공간의 파일을 작성하고 이미지를 렌더링하는 도구를 적극적으로 활용하여 결과물을 축적합니다.
2. **`webtoon-reviewer` (Reviewer)**
   - `enable_write_tools: false`, `enable_mcp_tools: true`, `enable_subagent_tools: false`
   - 작업 공간의 파일을 파괴하지 않으며, 오직 분석 및 피드백 리포트 작성 도구만을 활용하여 객관성을 극대화합니다.

### 에러 핸들링 및 루프 탈출 조건
- **피드백 한계점**: 무한 루프에 빠지지 않도록 최대 검수 횟수를 2회로 제한합니다.
- **자동 완화(Fallback)**: 2회 수정 후에도 `REDO`로 판정된 요소는 경고 로그를 기록한 채 `PASS`로 강제 전이하고, 마이너 수정의 경우 오케스트레이터가 직접 가벼운 조정을 시도합니다.
- **자원 정리**: 각 단계 완료 시 `manage_task(Action: "kill", TaskId: conversationID)`를 활용하여 세션이 과도하게 유지되는 것을 방지합니다.

---

## 예시 4: 코드 교차 리뷰 팀

### 팀 아키텍처: 다자간 토론 및 팬인 (Fan-in Review)
### 실행 모드: 비동기 병렬 스폰 및 Reactive Wakeup

코드의 품질과 안전성을 여러 각도(보안, 성능, 테스트)에서 동시에 검사하기 위해 3개의 독립 리뷰어 에이전트를 스폰합니다.

```
                     ┌─ invoke_subagent(security-reviewer) ─┐
[오케스트레이터] ────┼─ invoke_subagent(performance-reviewer) ┼─▶ [Reactive Wakeup으로 종합]
                     └─ invoke_subagent(test-reviewer) ──────┘
```

### 상호 메시징 통신 흐름

```
[security-reviewer] ──────▶ [performance-reviewer] (send_message)
  "이 SQL 쿼리에 인젝션 위험이 있습니다. 보안 프리페어드 구문 적용 시 성능 저하가 없는지 확인 요청합니다."

[performance-reviewer] ───▶ [test-reviewer] (send_message)
  "캐싱 로직을 보강해야 합니다. 변경되는 캐시 무효화 조건이 테스트 커버리지에 포착되는지 검증을 추가해 주세요."

[test-reviewer] ──────────▶ [security-reviewer] (send_message)
  "인증 시나리오에 대한 단위 테스트가 빈약합니다. 보안 상 통과 조건에 이상이 없는지 확인 바랍니다."
```

각 에이전트들은 자신이 담당하지 않는 영역의 연계 리스크를 발견하면 상대 전문가에게 `send_message`를 발송하여 심층 검증을 자극합니다. 오케스트레이터는 이 모든 토론 로그를 포함한 비동기 작업이 마무리되면 **Reactive Wakeup**에 의해 자동 활성화되어 단일 통합 리뷰 보고서를 빌드합니다. (종료 시 각 리뷰어의 `conversationID`를 `manage_task(Action: "kill")`로 리소스 클린업 처리)

---

## 예시 5: 감독자 패턴 - 코드 마이그레이션 팀

### 팀 아키텍처: 감독자 및 작업 큐 분배 (Supervisor & Dynamic Queue)
### 실행 모드: 동적 작업 할당, Reactive 메시징, 런타임 큐 상태 직렬화

많은 양의 코드 파일을 마이그레이션해야 할 때, 사전 고정된 할당 방식이 아니라 런타임에 동적으로 작업량을 분배하는 아키텍처입니다. Reactive Wakeup 시 메모리가 휘발되는 것을 방지하기 위해 파일 기반 큐 직렬화 방식을 내장합니다.

```
                    ┌── invoke_subagent(migrator-1) ── (Reactive 완료 메시지) ──┐
[오케스트레이터] ────┼── invoke_subagent(migrator-2) ── (Reactive 완료 메시지) ──┼──▶ [동적 다음 작업 배정]
                    └── invoke_subagent(migrator-3) ── (Reactive 완료 메시지) ──┘
```

### 동적 분배 및 상태 직렬화 작동 방식

1. **상태 직렬화 설계 (`_workspace/state.json`)**:
   작업 대상 파일 목록, 대기 큐, 각 에이전트가 어떤 파일을 수정 중인지 매핑하는 정보를 영속화합니다.
   ```json
   {
     "current_phase": "MIGRATING",
     "queue": ["file_d.js", "file_e.js", "file_f.js"],
     "active_jobs": {
       "conv-migrator-1": { "file": "file_a.js", "typename": "migrator" },
       "conv-migrator-2": { "file": "file_b.js", "typename": "migrator" },
       "conv-migrator-3": { "file": "file_c.js", "typename": "migrator" }
     },
     "completed_jobs": []
   }
   ```

2. **초기 스폰**:
   오케스트레이터는 대상 코드를 검색한 후 초기 큐를 빌드하고, 세 명의 `migrator` 에이전트를 스폰하여 첫 작업을 `send_message`로 할당한 다음, 현재 큐와 매핑 상태를 `state.json`에 저장하고 유휴 상태로 들어갑니다.

3. **Reactive 피드백 및 큐 재배정 로직**:
   `migrator-1`(`conv-migrator-1`)이 파일 변환을 완료하면, 완료 메시지를 발송합니다. 오케스트레이터는 **Reactive Wakeup**에 의해 자동 재실행되어 다음과 같이 동작합니다:

```javascript
function onSupervisorWakeup(incomingMessage) {
  // 1. 상태 역직렬화 복구
  const rawState = view_file({ AbsolutePath: "/absolute/path/to/project/_workspace/state.json" });
  const state = JSON.parse(rawState);
  
  const senderID = incomingMessage.SenderID;
  const currentJob = state.active_jobs[senderID];
  
  if (currentJob) {
    // 2. 성공한 파일 처리 완료 목록으로 전이
    state.completed_jobs.push(currentJob.file);
    delete state.active_jobs[senderID];
    
    // 3. 대기 큐에 남은 파일이 있는지 검사
    if (state.queue.length > 0) {
      const nextFile = state.queue.shift(); // 큐에서 다음 파일 추출
      
      // 4. 완료를 보고했던 동일 에이전트에게 새로운 마이그레이션 파일 할당
      send_message({
        Recipient: senderID,
        Message: `수고하셨습니다. 다음 파일 [${nextFile}]의 마이그레이션을 진행하고 완료되면 보고하세요.`
      });
      
      // 상태 업데이트 기록
      state.active_jobs[senderID] = { file: nextFile, typename: currentJob.typename };
      
      // 5. 업데이트된 상태 직렬화 저장 후 다시 유휴(Idle) 상태 진입
      write_file({
        TargetFile: "/absolute/path/to/project/_workspace/state.json",
        Overwrite: true,
        CodeContent: JSON.stringify(state, null, 2),
        Description: `동적 큐 다음 파일 할당 및 상태 직렬화 (${nextFile})`
      });
    } else {
      // 큐가 완전히 소진된 경우 해당 서브 에이전트 리소스 안전하게 kill
      manage_task({
        Action: "kill",
        TaskId: senderID
      });
      
      // 모든 활성 작업이 끝났는지 확인
      if (Object.keys(state.active_jobs).length === 0) {
        state.current_phase = "COMPLETED";
        write_file({
          TargetFile: "/absolute/path/to/project/_workspace/state.json",
          Overwrite: true,
          CodeContent: JSON.stringify(state, null, 2),
          Description: "모든 동적 큐 마이그레이션 태스크 완료 상태 영속화"
        });
        
        finalizeMigration();
      } else {
        // 남은 에이전트들 대기를 위해 직렬화 저장 후 유휴
        write_file({
          TargetFile: "/absolute/path/to/project/_workspace/state.json",
          Overwrite: true,
          CodeContent: JSON.stringify(state, null, 2),
          Description: "특정 에이전트 종료에 따른 상태 직렬화"
        });
      }
    }
  }
}
```

4. **실패 대응**: 만약 특정 `migrator`가 마이그레이션 도중 예외 에러를 보고하면, 오케스트레이터가 해당 파일을 `migrator-specialist`에게 재할당하거나 `state.json` 내 실패 목록으로 이관하여 감독자 조율의 안전성을 극대화합니다.

---

## Antigravity 하네스 구성 요약

* **에이전트 명세**: `.antigravity/agents/{agent-name}.md`에 정의하며, Front Matter에 명확하고 공식 명칭에 부합하는 도구 권한(`enable_write_tools`, `enable_mcp_tools`, `enable_subagent_tools`)을 명시하여 설계합니다.
* **스킬 구성**: `.antigravity/skills/{skill-name}/SKILL.md`에 지시 절차를 작성하고, 긴 명세나 대형 파일은 Progressive Disclosure 표준에 따라 `references/` 혹은 `scripts/`로 적절히 나누어 관리합니다. (이때 글로벌 references와 개별 스킬 내 로컬 references의 컨텍스트 경계를 엄격히 유지합니다)
* **오케스트레이터 통합**: `define_subagent`로 마크다운 정의 파일을 파싱하여 에이전트를 등록하고, `invoke_subagent`로 실행하며, **`_workspace/state.json` 기반의 상태 직렬화 프로토콜**을 적용하여 Reactive Wakeup에 반응하는 리소스가 최적화된 초격차 멀티-에이전트 협업 체계를 구축합니다. (모든 서브 에이전트 자원 소멸 시에는 반드시 `manage_task`를 활용합니다)
