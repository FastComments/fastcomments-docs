[api-resource-header-start name = 'SSOUser'; route = 'DELETE /api/v1/sso-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

이 경로는 id를 통해 단일 SSO 사용자를 제거하는 기능을 제공합니다.

이 사용자에 대한 페이로드와 함께 코멘트 위젯을 다시 로드하면 사용자가 원활하게 다시 생성된다는 점에 유의하세요.

`deleteComments` 쿼리 파라미터를 통해 사용자의 코멘트를 삭제할 수 있습니다. 이 값이 true인 경우 다음에 유의하세요:

1. 사용자의 모든 코멘트가 실시간으로 삭제됩니다.
2. 모든 __자식__ (이제 고아가 된) 코멘트는 각 코멘트에 연결된 페이지 설정에 따라 삭제되거나 익명화됩니다. 예를 들어 스레드 삭제 모드가 "anonymize"인 경우 답글은 유지되고 사용자의 코멘트는 익명화됩니다. 이는 `commentDeleteMode`가 `Remove`(기본값)일 때만 적용됩니다.
3. `creditsCost`가 `2`가 됩니다.

### 익명화된 코멘트

`commentDeleteMode=1`로 설정하면 사용자의 코멘트를 유지하면서 단순히 익명화할 수 있습니다.

사용자의 코멘트가 익명화되면 다음 값들이 null로 설정됩니다:

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted`와 `isDeletedUser`는 `true`로 설정됩니다.

렌더링 시 코멘트 위젯은 사용자 이름에 `DELETED_USER_PLACEHOLDER`(기본값: "[deleted]")를, 코멘트에는 `DELETED_CONTENT_PLACEHOLDER`를 사용합니다. 이는 위젯 커스터마이제이션 UI를 통해 사용자 정의할 수 있습니다.

### 예제

[inline-code-attrs-start title = 'SSOUser 제거 cURL 예제'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/sso-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'SSOUser 제거 요청 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
enum SSOUserCommentDeleteMode {
    Remove = 0, // 기본값
    Anonymize = 1
}

interface SSOUsersDeleteQueryParams {
    tenantId: string
    API_KEY: string
    /** 이 값을 true로 설정하면 사용자의 코멘트도 함께 삭제됩니다. 크레딧 비용이 두 배가 됩니다. **/
    deleteComments?: 'true' | 'false'
    /** 사용자의 코멘트를 처리하는 방법을 결정하려면 이 값을 원하는 대로 설정할 수 있습니다. **/
    commentDeleteMode?: SSOUserCommentDeleteMode
}
[inline-code-end]

[inline-code-attrs-start title = 'SSOUser 제거 응답 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUsersResponse {
    status: 'success' | 'failed'
    /** 실패 시 포함됩니다. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'user-does-not-exist'
    /** 실패 시 포함됩니다. **/
    reason?: string
    user?: SSOUser; // 성공 시 제거된 사용자를 반환합니다.
}
[inline-code-end]