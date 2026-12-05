[AI Agents 페이지](https://fastcomments.com/auth/my-account/ai-agents)에서 에이전트를 두 가지 방법으로 만들 수 있습니다:

- **템플릿에서 만들기.** **Browse templates**를 클릭하고 네 가지 내장 스타터 에이전트 중 하나를 선택하세요. 폼이 미리 채워진 상태로 열리고 에이전트 상태는 **Dry Run**으로 설정됩니다. [Starter Templates](#starter-templates)를 참조하세요.
- **처음부터 만들기.** **Create new agent**를 클릭하세요. 폼이 빈 상태로 열립니다.

어느 쪽이든 이후에는 동일한 편집 폼에서 저장하고 수정합니다. 이 페이지에서는 폼을 위에서 아래로 살펴봅니다.

### 기본 정보

- **내부 이름.** 관리자 대시보드(실행 기록, 분석, 감사 로그)에서만 사용되는 짧은 식별자입니다. 소문자와 언더스코어 조합이 적합합니다: `moderator`, `welcome_greeter`. 템플릿의 내부 이름이 이미 사용 중인 경우 폼이 자동으로 접미사를 붙입니다(`tos_enforcer_2` 등).
- **표시 이름.** 에이전트가 댓글을 작성할 때 공개적으로 표시되는 이름입니다. 독자들이 보게 되는 이름입니다.
- **상태.** Disabled, Dry Run 또는 Enabled. 새 에이전트는 항상 Dry Run이 기본값입니다. [Status States](#status-states)를 참조하세요.

### 모델

에이전트는 기본적으로 최신 z.ai GLM 모델에서 실행되며, **DeepSeek (latest)**를 선택하면 최신 DeepSeek 모델에서 실행됩니다. [Choosing a Model](#choosing-a-model)을 참조하세요.

### 예산

계정 통화 기준의 선택적 일일 및 월간 한도와 **Alert thresholds** 체크리스트(기본값 80% 및 100%)가 있습니다. [Budgets Overview](#budgets-overview)와 [Budget Alerts](#budget-alerts)를 참조하세요.

### 성격

**Initial prompt**는 톤, 역할, 의사 결정 규칙을 정의하는 시스템 프롬프트입니다. 일반 텍스트이며 템플릿 문법은 사용할 수 없습니다. [Personality and the Initial Prompt](#personality-prompt)를 참조하세요.

### 컨텍스트

Context 필드셋에는 세 개의 체크박스, 가이드라인 텍스트 영역, 범위 입력 항목이 있습니다:

- 동일 스레드의 부모 댓글과 이전 답글 포함.
- 댓글 작성자의 신뢰도, 계정 나이, 밴 기록, 최근 댓글 포함.
- 페이지 제목, 부제목, 설명, 메타 태그 포함.
- 모든 프롬프트 앞에 추가되는 선택적 **Community guidelines** 텍스트 블록.
- **Restrict to specific pages** - URL 패턴 허용 목록(한 줄에 하나). 비어 있으면 테넌트 전체에 적용됩니다.
- **Restrict to specific locales** - 이중 목록 선택기를 통한 로케일 허용 목록. 비어 있으면 모든 로케일에 적용됩니다.

컨텍스트가 많을수록 더 나은 판단을 내리지만 실행당 토큰 비용이 증가합니다. [Context Options](#context-options), [Community Guidelines](#community-guidelines), [Scope: URL and Locale Filters](#scope-url-locale)를 참조하세요.

### 트리거

목록에서 최소 하나의 이벤트를 선택하세요. 투표 임계값 및 신고 임계값 트리거의 경우 임계값도 설정해야 합니다. 선택적 **Delay before running** 필드는 트리거가 발생한 후 실행을 지연시킵니다(투표가 아직 진행 중일 수 있는 신고 임계값에 유용). [Trigger Events Overview](#triggers-overview)와 [Deferred Triggers](#trigger-deferred-delay)를 참조하세요.

### 허용된 도구 호출

**Allow any tool calls**를 체크하면 전체 도구 팔레트가 노출됩니다. 그렇지 않으면 에이전트가 사용할 수 있는 특정 도구를 체크하세요 - 허용되지 않은 도구는 모델의 팔레트에서 제거되고 디스패치 시점에 거부됩니다. **Ban options** 하위 섹션은 파괴적인 밴 변형(모든 댓글 삭제, IP 기반 밴)을 명시적 옵트인 뒤에 둡니다. [Allowed Tool Calls Overview](#tools-overview)와 [Tool: ban_user](#tool-ban-user)를 참조하세요.

### 승인

에이전트가 실행하기 전에 사람의 승인이 필요한 작업을 체크하세요. 승인은 에이전트가 호출할 수 있는 도구에만 적용되며, 허용되지 않은 도구는 즉시 거부됩니다. EU 리전에서는 **ban_user**가 디지털서비스법(DSA) 제17조에 따라 잠겨 있습니다. [Approval Workflow](#approval-workflow)와 [EU DSA Article 17 Compliance](#eu-dsa-compliance)를 참조하세요.

### 승인 알림

승인이 활성화된 경우 이메일을 받을 대상을 선택하세요:

- **모든 관리자 및 중재자** - 계정 소유자, 슈퍼 관리자, 댓글 중재 관리자.
- **특정 사용자** - 이중 목록 선택기에서 직접 선택.

각 검토자의 개별 전송 빈도(즉시, 시간별 요약, 일별 요약)는 각자의 프로필에서 설정합니다. [Approval Notifications](#approval-notifications)를 참조하세요.

### 통계

읽기 전용입니다. 총 실행 횟수, 마지막 실행 시각, 에이전트가 작성한 가장 최근 댓글의 ID(있는 경우).

### 저장

**Save agent**를 클릭하세요. 페이지가 에이전트 목록으로 리디렉션됩니다. 새 에이전트는 드라이런 상태에서 즉시 트리거를 받을 수 있습니다.

### 나중에 편집하기

에이전트 목록 페이지의 각 행에는 에이전트별 작업이 표시됩니다: **Edit**, **Clone**, **Runs**, **Replays**, **Test run**, **Analytics**, **Approvals**, **Delete**. 에이전트를 편집해도 이미 기록된 실행에는 소급 영향이 없습니다 - 기록은 보존됩니다. 리플레이 스냅샷은 리플레이가 시작된 시점의 에이전트 설정을 고정하므로, 프롬프트를 편집한 후에도 저장된 리플레이의 결과는 재현 가능한 상태로 유지됩니다.