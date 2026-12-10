[청구 분석 페이지](https://fastcomments.com/auth/my-account/analytics/billing)에서 요금 제한이 적용되거나 청구될 수 있는 모든 지표가 보고됩니다.

추적되는 지표의 예는 다음과 같습니다:

- 페이지 로드 수 (현재 월 기준)
- API 크레딧 (현재 월 기준)
- 저장된 신규 댓글 수 (현재 월 기준)
- 테넌트 사용자
- SSO 사용자 (관리자/중재자 권한이 없는 일반 SSO 사용자)
- SSO 관리자 (`isAccountOwner` 또는 `isAdminAdmin` 플래그가 있는 SSO 사용자 - 일반 SSO 사용자와 별도로 청구됨)
- SSO 중재자 (`isCommentModeratorAdmin` 플래그가 있는 SSO 사용자 - 일반 SSO 사용자와 별도로 청구됨)
- 중재자
- 도메인

고정 요금제(`Mini`, `Plus`, `Business`, 그리고 이전 버전의 `Creators` 및 `Pro`)의 경우, 이러한 지표는 계정 한도에 근접했거나 도달했는지 파악하기 위한 참고 자료로만 사용됩니다.

`Flex` 요금제의 경우, 이 페이지는 **다음** 청구서에 대한 현재 사용량의 비용 내역을 보여줍니다. 이를 통해 청구가 발생하기 전에 어떻게 청구될지 쉽게 이해할 수 있습니다. 과거 청구서는 [청구 내역](https://fastcomments.com/auth/my-account/billing-history)에서 확인할 수 있습니다. 각 항목이 계산되는 방식과 청구서가 청구되는 시점은 [청구 가이드](/guide-billing.html#how-flex-usage-is-measured)에 설명되어 있습니다.

`Page Loads`, `API Credits`, `New Comments Stored` 지표는 최대 1분까지 늦게 업데이트될 수 있습니다. 다른 지표는 실시간입니다.

이 정보는 기록 보관 목적으로 매월 저장되어 1년 동안, 또는 테넌트를 삭제할 때까지 보관되지만, UI에는 현재 기간만 표시됩니다.