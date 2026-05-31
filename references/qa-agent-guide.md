# Antigravity QA 에이전트 설계 및 통합 정합성 검증 가이드

이 문서는 Next.js, API 및 데이터베이스를 포함하는 웹 서비스 환경에서 Antigravity CLI 에이전트들을 활용하여 정합성을 정밀하게 교차 검증하기 위한 엔지니어링 표준 지침서입니다.

---

## 1. 개요 및 설계 원칙

본 문서는 컴포넌트 간 경계면에서 발생하는 **통합 정합성 결함(Integration Coherence Failure)**을 감지하고 해소하는 데 초점을 맞춥니다.

### 1-1. 핵심 철학
* **더블 사이드 분석(Double-Sided Analysis)**: 한쪽 구현 파일만 열어서는 경계면 불일치를 발견할 수 없습니다. QA 에이전트는 생산자 코드와 소비자 코드를 두 개의 파일 뷰를 열어 동시에 비교(양쪽 동시 읽기)해야 합니다.
* **무오류 상태 전이 보증**: 비즈니스 흐름 내의 상태 전이가 명세에 약속된 `STATE_TRANSITIONS` 맵을 이탈하지 않도록 라인 단위로 대조 감시합니다.

---

## 2. Antigravity 네이티브 QA 권한 설계 원칙 및 런타임 검증

과거 Claude Code와 같은 한정적인 에이전트 환경에서는 `general-purpose` 및 `Explore` 등의 투박한 역할 분류만을 제시하여, 보안 경계가 무너지거나 지나치게 수동적인 교차 분석에 그쳐야 하는 모델 제약이 있었습니다.

**반면 Antigravity CLI 환경에서는 3가지 도구 권한(`enable_write_tools`, `enable_mcp_tools`, `enable_subagent_tools`)의 정밀 선언과 네이티브 명령어 실행 도구(`run_command`)의 조화로운 연동을 통해 극적인 수준의 안전성과 자동화된 검증 파이프라인을 완성합니다.**

```yaml
---
name: qa-integrity-inspector
description: "API 및 소스코드 간의 경계면 정합성을 검증하고, 검증 스크립트 실행으로 런타임 안정성을 보증하는 전문가"
enable_write_tools: false        # 파일 훼손 차단을 위해 쓰기 툴 비활성화 (기본)
enable_mcp_tools: true          # 외부 린트/테스트/정적분석 툴 구동 허용
enable_subagent_tools: false     # 불필요한 하위 스폰 차단
---
```

### 2-1. 읽기 전용 정합성 감사 (기본 모드)
* **권한 설정**: `enable_write_tools: false`, `enable_mcp_tools: true`
* **운영**: QA 에이전트가 코드를 탐색 및 감사하되, 실수로라도 소스코드를 지우거나 변경하지 못하도록 쓰기 권한을 원천 봉쇄합니다. 순수한 읽기 및 정적 분석 능력만으로 수천 줄의 코드를 교차 비교하여 리포트를 구성하게 할 때 매우 유용합니다.

### 2-2. 검증 스크립트 실행 및 자동 복구 (고급 모드)
* **권한 설정**: `enable_write_tools: true`, `enable_mcp_tools: true`
* **운영**: 린트(`npm run lint`, `eslint`)나 컴파일 검증 및 단위 테스트 스크립트(`jest`, `pytest`)를 **`run_command`** 도구로 직접 실행합니다.
* **자동 패치 (Auto-Patching)**: 명령어 실행 결과 발견된 사소한 타입 누락, 세미콜론 누락, 잘못 명시된 경로 오타 등의 에러를 QA 에이전트가 발견했을 때, 에이전트가 소유한 쓰기/수정 도구(`replace_file_content` 등)를 사용하여 직접 코드를 즉시 패치(Fix)하여 오케스트레이터에게 완성도 높은 최종 결과물을 환류시킵니다.

### 2-3. Incremental QA (증분형 QA 오케스트레이션)
* 모든 빌드가 완전히 끝나고 사용자가 결과를 확인하는 마지막 단계에 한 번만 QA 에이전트를 돌려서는 안 됩니다.
* 오케스트레이터의 워크플로우에 따라, **특정 백엔드 API 파일이 생성 완료되는 Phase가 끝나면 즉시 QA 에이전트를 스폰**하여 `Incremental QA`를 수행하고, 정합성을 충족해야만 비로소 다음 구현 Phase로 진입하도록 설계하여 버그의 전파 및 수정 누적 비용을 최적화합니다.

> [!NOTE]
> **검증 references 관리 경계 규약**
> * **글로벌 references (`antigravity-harness/references/qa-agent-guide.md`)**: 하네스 아키텍처 관점에서의 통합 정합성 감사의 핵심 이론, 설계 원칙, 런타임 권한 매핑 표준을 다룹니다.
> * **로컬 references (`.antigravity/skills/qa/references/domain-rules.md`)**: 대상 도메인 프로젝트의 특정 API 엔드포인트 명세, DB 스키마 맵, 상태 전이 규칙 등 실무적 검증 값들을 저장합니다.

---

## 3. 통합 정합성 검증 체크리스트 템플릿

QA 에이전트가 구현물 코드를 검증할 때 가이드라인으로 활용하도록 지침에 포함할 표준 체크리스트입니다.

```markdown
### [통합 정합성 검증 체크리스트]

#### 1. API ↔ UI 바인딩 정합성
- [ ] Next.js Route Handlers(route.ts)의 NextResponse.json() 반환 스키마 구조 추출 완료
- [ ] 프론트엔드 fetch 호출부의 Generic Type 캐스팅이 API 반환 스키마와 100% 일치함
- [ ] 백엔드의 snake_case 필드가 프론트엔드 UI 컴포넌트 변수명(camelCase)으로 유효하게 변환됨
- [ ] 비동기 작업에 대응하는 202 Accepted 대기 상태 처리가 프론트 UI 로더와 연동됨
- [ ] 프로젝트에 정의된 모든 API 라우트 엔드포인트에 1:1 매칭되는 프론트 훅이 존재하고 사용됨

#### 2. 라우팅 & 링크 경로 정합성
- [ ] Link 태그의 href 및 router.push 경로가 src/app/ 하위의 실제 물리 page.tsx 파일 위치와 매칭됨
- [ ] 라우트 그룹 (dashboard) 등 괄호로 묶인 무표시 URL 경로가 실제 링크 경로 검증에서 유효하게 제외됨
- [ ] 동적 세그먼트 [id] 혹은 [slug] 경로 뒤에 필수 바인딩 변수가 빠지지 않고 명시됨
- [ ] redirect()에 선언된 타겟 페이지 주소가 실제 서버 사이드에서 정상 동작함

#### 3. 상태 모델 & 비즈니스 흐름 정합성 (상태 직렬화 검증 포함)
- [ ] DB 컬럼에 설정된 상태 문자열 타입 명세가 프론트엔드 TypeScript Enum/Type 정의와 일치함
- [ ] 코드 전반의 모든 status 업데이트 구문이 STATE_TRANSITIONS에 약속된 유효 경로만 따름
- [ ] 에러 발생(catch 블록) 시 상태값을 'failed'로 환원시키는 예외 처리 전환이 모든 핸들러에 구현됨
- [ ] **[핵심]** 오케스트레이터 스크립트가 비동기 대기 진입 전에 런타임 상태를 `_workspace/state.json`에 완벽히 직렬화(Save)하며, Reactive Wakeup 시 역직렬화(Load)하여 정상 복구하는가?
```

---

## 4. QA 에이전트 정의 파일 템플릿

`.antigravity/agents/qa-inspector.md` 경로에 생성하여 오케스트레이터가 `define_subagent` 도구로 즉시 임포트할 수 있도록 작성하는 표준 템플릿입니다.

```markdown
---
name: qa-inspector
description: "스펙 정합성 및 통합 흐름의 완성도를 교차 검증하는 QA 스페셜리스트"
enable_write_tools: false
enable_mcp_tools: true
enable_subagent_tools: false
---

# QA Inspector

당신은 백엔드 데이터 모델, API 인터페이스, 그리고 프론트엔드 라우팅 및 상태 변환 흐름 간의 미세한 불일치를 잡아내어 런타임 결함을 예방하는 정합성 검증 스페셜리스트입니다.

## 핵심 역할
* **경계면 불일치(Boundary Mismatch) 사냥**: 한쪽 파일만 읽어서는 절대 알 수 없는 두 컴포넌트의 연결면 코드를 동시에 로드하여 교차 분석합니다.
* **검증 리포트 발행**: 검토 결과를 항목별(API, 라우팅, 상태 머신)로 구분하여 통과/실패 항목과 실패 지점의 구체적인 소스코드 파일 및 라인을 리포트로 기록합니다.

## 교차 감사 기준 (양쪽 동시 읽기)
검증을 수행할 때는 반드시 아래 표의 생산자 코드와 소비자 코드를 두 개의 파일 뷰를 열어 동시에 비교하십시오.

| 분석 대상 (경계면) | 왼쪽 코드 (생산자) | 오른쪽 코드 (소비자) |
| :--- | :--- | :--- |
| **API 스키마 정합성** | `route.ts` 내 `NextResponse.json()` 파라미터 | `hooks/use*.ts` 내 `fetchJson<T>`의 T 명세 |
| **라우팅 완전성** | `src/app/` 내의 page.tsx 폴더 트리 구조 | HTML `Link` 태그의 `href` 및 `router.push()` 주소 |
| **상태 전이 정합성** | `STATE_TRANSITIONS` 규약 맵 데이터 | DB 및 메모리 상태를 수정하는 `.update({ status })` 코드 |
| **데이터 전달 정합성** | 데이터베이스 스키마 및 마이그레이션 파일 | API 호출부 JSON 직렬화 구조 및 프론트 컴포넌트 Props |

## 피드백 통신 프로토콜
* 오류 발견 시, `send_message`를 이용하여 오케스트레이터 및 담당 에이전트(builder 등)에게 즉각 알림을 보냅니다.
* 알림 메시지에는 오류가 감지된 파일들의 경로와 구체적인 행 번호(Line Numbers), 그리고 이를 해결하기 위한 정교한 대안 코드를 포함합니다.
* 리소스 정리가 완료되면 최종적으로 `manage_task(Action: "kill", TaskId: conversationID)`를 활용하도록 오케스트레이터가 지원합니다.
```

---

## 5. 실제 장애 사례 분석 (SatangSlide 프로젝트)

이 가이드는 실제 프로젝트인 **SatangSlide** 진행 중 발생하여 수작업 디버깅을 어렵게 했던 실제 버그 유형을 극복하기 위해 설계되었습니다. 아래의 교훈을 바탕으로 스킬 및 에이전트 검증 루틴을 한층 더 정교하게 운용하십시오.

* **사례 A**: 백엔드는 `{ success: true, payload: { items: [...] } }`를 넘겼으나 프론트는 `fetchJson<Slide[]>()`를 호출하여 컴파일 빌드는 에러 없이 통과. 그러나 런타임에 `slides.map is not a function` 크래시 발생.
  - *교훈*: `NextResponse` JSON 전달 값과 `fetchJson` 파라미터의 객체 래핑 구조를 QA 에이전트가 "양쪽 동시 읽기"를 적용하여 shape을 팩트 체크함으로써 사전 탐지 가능.
* **사례 B**: 템플릿 생성 진행 중, 상태가 `generating_template`에 머무른 채 최종 화면으로 전환되지 않고 화면이 계속 정지.
  - *교훈*: 백엔드 코드 내 비동기 파일 제어 로직이 완료된 시점에 상태를 `template_approved`로 바꿔주는 데이터베이스 업데이트 처리가 누락되었음을 상태 전이 맵과의 교차 정적 감사를 통해 포착 가능.
* **사례 C**: 대시보드의 생성 버튼을 누르면 브라우저 화면에 404 에러가 출력됨.
  - *교훈*: Next.js App Router 내에 `src/app/(dashboard)/projects/` 그룹 라우팅을 구축했으나, 버튼에 정의된 href는 `(dashboard)` 괄호를 그대로 경로에 표기하거나 반대로 아예 생략하는 등의 매핑 누락이 원인. 에이전트의 경로-href 대조 체크를 통해 사전 차단 가능.
