편집 폼의 **Model** 섹션에서 모델을 선택하세요:

- 기본값인 **z.ai GLM (latest)**는 최신 z.ai GLM 모델에서 실행됩니다.
- **DeepSeek (latest)**는 최신 DeepSeek Flash 모델에서 실행됩니다. 일반적으로 더 빠르며, 모더레이션 결정에 대한 우리의 테스트에서 GLM과 동등한 성능을 보였습니다.

두 모델 모두 데이터를 학습에 사용하지 않는 DeepInfra에서 호스팅됩니다. 업데이트할 필요가 있는 것은 없습니다.

### 새 모델이 적용되는 방식

FastComments는 매일 새로운 GLM 및 DeepSeek 릴리스를 확인합니다. 새 버전은 먼저 테스트되며, 스팸 판정 및 도구 호출에 대해서도 테스트하고, 테스트를 통과해야만 에이전트가 해당 버전으로 전환됩니다. 프롬프트, 도구 및 예산은 동일하게 유지됩니다.

모델이 과부하 상태인 경우, 실행이 실패하는 대신 다른 모델로 대체될 수 있습니다: GLM 에이전트는 이전 GLM 버전으로, DeepSeek 에이전트는 최신 GLM으로 대체됩니다.

### 비용

토큰당 요금은 모델 버전이 아닌 사용 중인 플랜에 따라 결정됩니다. 에이전트의 [예산 상한](#budgets-overview)은 계정 통화로 표시되며, [Run History](#run-history) 페이지에서 실행이 완료되면 실행별 비용을 확인할 수 있습니다.

### 실행당 토큰

모델의 응답 토큰 사용량은 모든 트리거에서 **tokensUsed**로 기록됩니다. 이는 `trigger.succeeded` 및 `trigger.failed` 웹훅 페이로드에 포함되며( [Webhook Payloads](#webhook-payloads) 참조), [Run Detail View](#run-detail-view)에 표시됩니다. 사용량은 다음에 따라 달라집니다:

- 포함하는 [Context](#context-options)의 양 - 스레드 컨텍스트, 사용자 기록 및 페이지 메타데이터 모두 토큰을 추가합니다.
- [Initial prompt](#personality-prompt) 및 [Community guidelines](#community-guidelines)의 길이.
- 에이전트가 단일 실행에서 호출하는 도구의 수 (각 도구 호출과 그 결과는 모델을 통해 왕복합니다).

**Max Tokens Per Trigger**(기본값 20,000)는 에이전트별로 설정되는 실행당 상한입니다.

실행 기록 및 분석은 실행 시점에 기록된 토큰 및 비용 수치를 유지하므로, 새 모델이 적용되어도 변경되지 않습니다.