모든 에이전트는 최신 z.ai GLM 모델에서 실행되며, 편집 폼의 **Model** 섹션에 **z.ai GLM (latest)**로 표시됩니다. 선택하거나 업데이트를 유지할 필요가 없습니다.

### 새 모델이 적용되는 방식

FastComments는 매일 새로운 GLM 릴리스가 있는지 확인합니다. 새 버전은 먼저 테스트되며, 스팸 판정 및 도구 호출에 대해서도 테스트한 후 통과한 경우에만 에이전트가 해당 버전으로 전환합니다. 프롬프트, 도구 및 예산은 동일하게 유지됩니다.

최신 모델에 과부하가 걸린 경우, 실행이 실패하는 대신 이전 GLM 버전으로 폴백(fallback)할 수 있습니다.

### 비용

토큰당 요금은 모델 버전이 아닌 사용 중인 플랜에 따라 결정됩니다. 에이전트의 [예산 상한](#budgets-overview)은 계정 통화로 표시되며, [Run History](#run-history) 페이지에서 실행이 완료되면 실행별 비용을 확인할 수 있습니다.

### 실행당 토큰

모델의 응답 토큰 사용량은 모든 트리거에서 **tokensUsed**로 기록됩니다. 이는 `trigger.succeeded` 및 `trigger.failed` 웹훅 페이로드에 포함되며( [Webhook Payloads](#webhook-payloads) 참조), [Run Detail View](#run-detail-view)에 표시됩니다. 사용량은 다음에 따라 달라집니다:

- 포함하는 [Context](#context-options)의 양 - 스레드 컨텍스트, 사용자 기록 및 페이지 메타데이터 모두 토큰을 추가합니다.
- [Initial prompt](#personality-prompt)와 [Community guidelines](#community-guidelines)의 길이.
- 단일 실행에서 에이전트가 호출하는 도구의 수 (각 도구 호출과 그 결과는 모델을 통해 왕복합니다).

**Max Tokens Per Trigger**(기본값 20,000)는 실행당 상한이며, 에이전트별로 설정됩니다.

실행 기록 및 분석에는 실행 시점에 기록된 토큰 및 비용 수치가 유지되므로, 새 모델이 적용되더라도 변경되지 않습니다.