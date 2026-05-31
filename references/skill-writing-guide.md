# Antigravity 스킬 작성 가이드라인

Antigravity Harness에서 스킬(Skill)은 서브 에이전트들이 작업을 정확하고 신뢰성 있게 수행하기 위해 참조하는 **절차적 가이드 및 데이터 표준 가이드라인**입니다. 

에이전트가 "역할 페르소나(누가)"를 지칭한다면, 스킬은 "작업 흐름과 상세 규칙(어떻게)"을 담당합니다.

---

## 1. 스킬의 구조 및 구성 요소

각 스킬은 `.antigravity/skills/{skill-name}/` 디렉토리 하위에 다음과 같은 구조로 생성합니다:

```
{skill-name}/
├── SKILL.md                # (필수) 스킬 메타데이터 및 핵심 실행 절차
└── references/             # [로컬 references] 특정 도메인 전용 상세 규칙 지침
    └── domain-rules.md
```

> [!IMPORTANT]
> **로컬 `references/` vs 글로벌 `references/` 경계 규약**
> * **로컬 `references/` (`.antigravity/skills/{skill-name}/references/`)**: 특정 개별 스킬의 세부 비즈니스 도메인 지식, 전용 API 명세, 프레임워크 템플릿 등 **스킬에 완벽히 종속된 절차적 데이터**만을 보관합니다. 에이전트가 `Read` 도구로 필요한 조건에서만 동적 로드하도록 유도합니다.
> * **글로벌 `references/` (`antigravity-harness/references/`)**: 하네스 팩토리 전체의 공통 운영 원칙, 템플릿, 테스트 방법, 협업 디자인 패턴 등 **공통 아키텍처 및 개발 방법론** 지침을 보관합니다. 스킬 내부에서 공통references로의 역참조는 금지되며, 오직 개발 시에 아키텍처 구성 지침으로만 삼아야 합니다.

### Agent vs Skill Front Matter 스키마 표준 대조
Antigravity CLI 엔진의 오동작을 원천 방지하기 위해 에이전트 사양서와 스킬 명세서의 YAML Front Matter 규격을 확실히 분리하여 설계해야 합니다.

| 명세 유형 | 필수 Front Matter 필드명 | 설명 및 사용 예시 |
| :--- | :--- | :--- |
| **에이전트 명세**<br>(`.antigravity/agents/{name}.md`) | `name`<br>`description`<br>`enable_write_tools`<br>`enable_mcp_tools`<br>`enable_subagent_tools` | **공식 도구 권한 지정 필수** (축약형 엄금)<br>```yaml<br>---<br>name: analyst<br>description: "분석 전문가"<br>enable_write_tools: false<br>enable_mcp_tools: true<br>enable_subagent_tools: false<br>---<br>``` |
| **스킬 명세**<br>(`.antigravity/skills/{name}/SKILL.md`) | `name`<br>`description` | **도구 권한 필드 없음** (스킬 자체는 도구를 소유하지 않음)<br>```yaml<br>---<br>name: code-review<br>description: "리포트 작성 스킬"<br>---<br>``` |

---

---

## 2. Progressive Disclosure (단계적 정보 공개) 규칙

서브 에이전트의 컨텍스트 윈도우(Context Window)를 효율적으로 활용하고 불필요한 토큰 낭비를 차단하기 위해 스킬은 **3단계 정보 공개 모델**을 준수합니다.

| 정보 레벨 | 위치 및 범위 | 크기 목표 | 로딩 방식 |
| :--- | :--- | :--- | :--- |
| **Level 1: 메타데이터** | Front Matter (description) | 100단어 이내 | 항시 감지 대기 (트리거용) |
| **Level 2: 핵심 절차** | `SKILL.md` 본문 | 300~500줄 이내 | 스킬이 활성화되었을 때만 에이전트가 로드 |
| **Level 3: 상세 지식** | `references/` 내 파일들 | 무제한 | 에이전트가 특정 조건에 부합할 때 `Read` 도구로 동적 로드 |

### [중요] 본문 본문(SKILL.md)은 500줄 이내로 유지
* 핵심 알고리즘, Phase별 작업 순서, 산출물 경로 등 **핵심 요약**만 본문에 기재합니다.
* 특정 프레임워크나 복잡한 규칙 템플릿은 `references/` 하위 폴더의 마크다운 파일로 과감히 분리합니다. 
* 본문에는 에이전트가 언제 `references/` 내 파일을 열어 읽어야 하는지 명확한 포인터 조건 지시를 남겨둡니다. 
  *(예: "만약 타겟 코드가 Java 스프링 환경일 경우, `references/spring-guide.md` 파일을 Read 도구로 읽고 검수하라.")*

---

## 3. 에이전트와 스킬의 상호 연결 (Skill Coupling)

Antigravity CLI 환경에서 에이전트가 스킬을 활용하게 하는 방법은 크게 3가지가 있습니다:

1. **에이전트 프롬프트 인라인 포함**:
   * 에이전트 정의 사양(`.antigravity/agents/{name}.md`)의 `system_prompt` 내에 아주 간단한(50줄 이하) 핵심 스킬 내용을 직접 인라인으로 삽입합니다.
   * *장점*: 별도의 파일 읽기 과정 없이 에이전트의 기본 행동으로 견고하게 자리 잡음.
2. **동적 파일 읽기 (Dynamic Reference loading)**:
   * 에이전트의 행동 지침에 `.antigravity/skills/{skill-name}/SKILL.md` 또는 `references/` 파일을 `Read` 도구로 읽어서 참고하라고 명시합니다.
   * *장점*: 대용량 가이드를 컨텍스트 낭비 없이 조건부로 활용 가능.
3. **오케스트레이터의 주입 (Dependency Injection)**:
   * 오케스트레이터가 서브 에이전트를 `invoke_subagent`로 호출할 때, `Prompt` 파라미터에 해당 스킬 파일의 요약본을 담아 에이전트가 시작하자마자 명확한 실행 로직을 숙지하게 만듭니다.
