# Antigravity 오케스트레이터 템플릿

오케스트레이터는 Antigravity CLI 환경에서 전문 서브 에이전트들을 `define_subagent`로 명세에 등록하고, `invoke_subagent`로 호출하여 하나의 유기적인 워크플로우로 엮는 상위 조정 스킬입니다.

---

## 템플릿 A: 비동기 에이전트 팀 모드 (기본·최우선 권장)

여러 에이전트가 `send_message`로 서로 상태를 주고받으며 고도화된 협업과 교차 검증을 수행하고, Reactive Wakeup 시 로컬 변수가 소멸하는 런타임 한계를 **파일 기반 상태 직렬화(State Serialization)**로 안전하게 조율하는 프로페셔널 오케스트레이터 템플릿입니다.

```markdown
---
name: {domain}-orchestrator
description: "{도메인} 에이전트 팀을 조율하는 오케스트레이터. {초기 실행 키워드} 및 업데이트, 부분 재실행, 다시 실행 요청 시 사용."
---

# {Domain} Orchestrator

{도메인} 영역에서 여러 전문 서브 에이전트 팀을 구성하고 이들을 조율하여 최종 산출물을 도출하는 통합 오케스트레이터입니다.

## 1. 에이전트 구성 명세

| 에이전트명 (TypeName) | 역할 및 권한 | 스킬 및 참조 가이드 | 출력물 경로 |
| :--- | :--- | :--- | :--- |
| `{domain}-analyst` | 분석 전문가 (enable_write_tools: false, enable_mcp_tools: true, enable_subagent_tools: false) | `.antigravity/skills/analyst/` | `_workspace/01_analysis.md` |
| `{domain}-builder` | 구현 전문가 (enable_write_tools: true, enable_mcp_tools: true, enable_subagent_tools: false) | `.antigravity/skills/builder/` | `_workspace/02_build_output.py` |
| `{domain}-reviewer` | 검증 전문가 (enable_write_tools: false, enable_mcp_tools: true, enable_subagent_tools: false) | `.antigravity/skills/reviewer/` | `_workspace/03_review_report.md` |

---

## 2. 워크플로우

### Phase 0: 컨텍스트 및 상태 복구 (State Deserialization / Reactive Wakeup 진입점)
1. 진입 시 가장 먼저 `_workspace/state.json` 파일의 존재 여부를 파악합니다.
2. 파일이 존재할 경우, Reactive Wakeup에 의해 다시 깨어난 상태이거나 이전 부분 재실행 요청이 접수된 경우입니다. 즉시 상태를 역직렬화하여 복구하고, 새로 접수된 메시지와 대조하여 이어서 진행합니다.
3. 파일이 없는 경우, 완전히 새로운 작업 세션으로 인지하고 Phase 1(준비 및 에이전트 선언)로 진입합니다.

### Phase 1: 준비 및 에이전트 선언
1. 입력 데이터를 파악하고 작업 폴더 내에 `_workspace/`를 생성합니다.
2. 선언적 에이전트 정의 파일(`.antigravity/agents/{name}.md`)을 동적으로 파싱하여 하드코딩 없이 `define_subagent` 도구를 호출해 메모리에 등록합니다.

---

## 3. 오케스트레이션 코어 스크립트 (JavaScript Runtime Blueprint)

```javascript
/**
 * [상태 직렬화/역직렬화 프로토콜]
 * Reactive Wakeup 시 로컬 변수가 소멸하므로, 모든 핵심 정보는 _workspace/state.json에 영속화합니다.
 */

// 1. 상태 저장 유틸리티 (Serialization)
function saveState(state) {
  write_file({
    TargetFile: "/absolute/path/to/project/_workspace/state.json",
    Overwrite: true,
    CodeContent: JSON.stringify(state, null, 2),
    Description: "비동기 복귀를 대비한 오케스트레이터 상태 직렬화 저장"
  });
}

// 2. 상태 로드 유틸리티 (Deserialization)
function loadState() {
  try {
    const rawContent = view_file({
      AbsolutePath: "/absolute/path/to/project/_workspace/state.json"
    });
    return JSON.parse(rawContent);
  } catch (error) {
    return null; // 최초 실행 시 상태 파일이 존재하지 않음
  }
}

// 3. 선언적 에이전트 사양 마크다운 파서
function loadAgentDefinition(agentName) {
  const filePath = `/absolute/path/to/project/.antigravity/agents/${agentName}.md`;
  const rawText = view_file({ AbsolutePath: filePath });
  
  // YAML Front Matter와 System Prompt(Markdown Body) 분리 파싱
  const parts = rawText.split("---");
  const yamlContent = parts[1];
  const systemPrompt = parts.slice(2).join("---").trim();
  
  // YAML 기반 권한 추출
  const enable_write_tools = yamlContent.includes("enable_write_tools: true");
  const enable_mcp_tools = yamlContent.includes("enable_mcp_tools: true");
  const enable_subagent_tools = yamlContent.includes("enable_subagent_tools: true");
  
  // description 파싱
  const descMatch = yamlContent.match(/description:\s*"([^"]+)"/) || yamlContent.match(/description:\s*([^\r\n]+)/);
  const description = descMatch ? descMatch[1].trim() : `${agentName} 전문 서브 에이전트`;

  return {
    name: agentName,
    description: description,
    system_prompt: systemPrompt,
    enable_write_tools,
    enable_mcp_tools,
    enable_subagent_tools
  };
}

// 4. 메인 조율 런타임 제어기 (Entry Point)
function orchestrate(incomingMessage = null) {
  let state = loadState();
  
  // A. 최초 실행 분기 (Initial Start)
  if (!state) {
    state = {
      current_phase: "INIT",
      completed_count: 0,
      active_agents: {}, // { typename: conversationID }
      history: []
    };
    
    // 에이전트 동적 파싱 및 선언 등록
    const analystConfig = loadAgentDefinition("{domain}-analyst");
    define_subagent(analystConfig);
    
    const builderConfig = loadAgentDefinition("{domain}-builder");
    define_subagent(builderConfig);
    
    const reviewerConfig = loadAgentDefinition("{domain}-reviewer");
    define_subagent(reviewerConfig);
    
    // 에이전트 비동기 스폰 (Workspace: "inherit"로 파일 공유 협업)
    const analystInstance = invoke_subagent({
      TypeName: "{domain}-analyst",
      Role: "Requirements Analyst",
      Prompt: "제공된 입력을 바탕으로 기술 구조 설계 초안을 작성하여 _workspace/01_analysis.md에 저장해주세요.",
      Workspace: "inherit"
    }); // 반환 구조: { conversationID: "conv-1234", status: "spawned" }
    
    state.current_phase = "WAITING_FOR_ANALYST";
    state.active_agents["{domain}-analyst"] = analystInstance.conversationID;
    
    // 비동기 복귀를 대비하여 현재 상태 직렬화
    saveState(state);
    
    // Reactive Wakeup을 기다리며 즉시 유휴(Idle) 상태로 진입 (프로세스 종료)
    return "ANALYSIS_TRIGGERED_AND_IDLED";
  }
  
  // B. Reactive Wakeup 분기 (메시지 수신 시 시스템이 자동 재실행하여 이 분기로 진입)
  if (incomingMessage) {
    state.history.push(incomingMessage);
    
    if (state.current_phase === "WAITING_FOR_ANALYST" && incomingMessage.SenderID === state.active_agents["{domain}-analyst"]) {
      // 분석 결과 검증 및 빌더 스폰
      const analystResult = view_file({ AbsolutePath: "/absolute/path/to/project/_workspace/01_analysis.md" });
      
      const builderInstance = invoke_subagent({
        TypeName: "{domain}-builder",
        Role: "System Builder",
        Prompt: `다음 요구사항 명세서를 검토하여 코드를 완성하고 _workspace/02_build_output.py에 저장하십시오:\n\n${analystResult}`,
        Workspace: "inherit"
      });
      
      // 자원 정리: 완료된 analyst 제거
      manage_task({
        Action: "kill",
        TaskId: state.active_agents["{domain}-analyst"]
      });
      delete state.active_agents["{domain}-analyst"];
      
      state.current_phase = "WAITING_FOR_BUILDER";
      state.active_agents["{domain}-builder"] = builderInstance.conversationID;
      
      saveState(state);
      return "BUILD_TRIGGERED_AND_IDLED";
    }
    
    if (state.current_phase === "WAITING_FOR_BUILDER" && incomingMessage.SenderID === state.active_agents["{domain}-builder"]) {
      // 빌드 완성본 수신 및 리뷰어 스폰
      const reviewerInstance = invoke_subagent({
        TypeName: "{domain}-reviewer",
        Role: "Security & QA Reviewer",
        Prompt: "생성된 _workspace/02_build_output.py 파일의 보안과 런타임 취약점을 검수하여 _workspace/03_review_report.md를 생성하고 PASS 또는 FIX를 메시지로 보고하세요.",
        Workspace: "inherit"
      });
      
      manage_task({
        Action: "kill",
        TaskId: state.active_agents["{domain}-builder"]
      });
      delete state.active_agents["{domain}-builder"];
      
      state.current_phase = "WAITING_FOR_REVIEWER";
      state.active_agents["{domain}-reviewer"] = reviewerInstance.conversationID;
      
      saveState(state);
      return "REVIEW_TRIGGERED_AND_IDLED";
    }
    
    if (state.current_phase === "WAITING_FOR_REVIEWER" && incomingMessage.SenderID === state.active_agents["{domain}-reviewer"]) {
      const reviewReport = view_file({ AbsolutePath: "/absolute/path/to/project/_workspace/03_review_report.md" });
      
      if (reviewReport.includes("PASS")) {
        // 최종 통과 및 모든 자원 종료
        manage_task({
          Action: "kill",
          TaskId: state.active_agents["{domain}-reviewer"]
        });
        delete state.active_agents["{domain}-reviewer"];
        
        state.current_phase = "COMPLETED";
        saveState(state);
        return "ORCHESTRATION_COMPLETED_SUCCESSFULLY";
      } else {
        // FIX 인 경우 재호출 루프 (최대 2회)
        // ... (생략) ...
      }
    }
  }
}
```

---

## 4. 에러 핸들링 및 폴백 시나리오

| 에러 유형 | 오케스트레이터 폴백 동작 |
| :--- | :--- |
| 서브 에이전트 타임아웃 | 1회 추가 대기 알림을 발송하고, 무응답 시 현재까지 `_workspace/`에 파일 기반으로 기록된 불완전한 산출물을 읽어 다음 단계를 강제 진행하며 보고서에 누락 정보를 표기합니다. |
| 서브 에이전트 실패/정지 | 해당 서브 에이전트를 `manage_task(Action: "kill")` 하고 새로운 작업 공간 세션을 할당해 `invoke_subagent`로 1회 재스폰을 시도합니다. |
```

---

## 템플릿 B: 단발성 서브 에이전트 모드 (대안)

서브 에이전트 간의 교차 토론이나 피드백 루프 없이, 오케스트레이터가 개별 작업을 독립적으로 하나씩 에이전트에게 전달하고 최종 반환값만 수집해 종료하는 가볍고 빠른 모드입니다.

* **핵심 흐름**:
  1. `define_subagent`로 워커 에이전트 등록.
  2. `invoke_subagent`로 실행하고 반환되는 즉각적인 답변을 오케스트레이터가 가공.
  3. 다른 에이전트와 통신하지 않으며, 단발성 API 호출처럼 활용하여 빠르게 산출물을 통합합니다.
  4. 단발성 모드 역시 `manage_task(Action: "kill", TaskId: conversationID)`를 활용해 사용 즉시 메모리를 반환하고 리소스를 완벽히 클린업합니다.
