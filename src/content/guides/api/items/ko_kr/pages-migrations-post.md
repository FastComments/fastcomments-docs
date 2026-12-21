[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations'; creditsCost = 1; creditsVary = true; api-resource-header-end]

이 라우트는 댓글과 페이지를 하나의 `urlId` 또는 도메인에서 다른 곳으로 이동시키며, 대시보드의 [도메인 마이그레이션 도구](/guide-migrations.html#migrating-domains)와 동일한 기능을 합니다. 요청당 최대 100개의 마이그레이션을 보낼 수 있습니다. 주어진 순서대로 실행되므로, `a`에서 `b`로 이동한 후 `b`에서 `c`로 이동하는 방식이 동작합니다.

각 마이그레이션에는 `type`이 있습니다:

- `urlId`는 `urlId`가 `from`과 정확히 일치하는 페이지를 이동시킵니다. `post-1`은 `post-10`과 일치하지 않습니다.
- `domain`은 모든 `urlId`와 `url` 내에서 `from`을 찾아 바꾸고, 각 댓글의 `domain`을 업데이트합니다. 두 값 모두 `old.example.com`과 같은 도메인이어야 합니다.

댓글, 페이지, 페이지 반응, 투표, 알림 및 구독이 모두 이동합니다. `to`에 해당하는 페이지가 이미 존재하는 경우 두 페이지가 병합됩니다.

마이그레이션은 배치 작업으로 실행됩니다. 응답에는 `batchJobId`가 포함됩니다. 진행 상황을 확인하려면 [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id)를 폴링하세요. 작업이 완료되면 마이그레이션별 결과와, 90일 이내에 [`POST /api/v1/pages/migrations/:undoId/undo`](#pages-migrations-undo-post)에 전달할 수 있는 `undoId`가 포함됩니다.

요청은 아무것도 큐에 추가되기 전에 검증됩니다. 마이그레이션 중 하나라도 유효하지 않으면 전체 요청이 `422` 오류로 실패하며 아무것도 실행되지 않습니다.

마이그레이션을 큐에 추가하는 것은 무료입니다. 작업이 완료되면 마이그레이션된 댓글 `1000`개당 `1` 크레딧이 청구되며, 최소 `1` 크레딧입니다.

[inline-code-attrs-start title = '페이지 마이그레이션 cURL 예제'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"migrations": [
		{"from": "old-post-id", "to": "new-post-id", "type": "urlId"},
		{"from": "old.example.com", "to": "new.example.com", "type": "domain"}
	]
}'
[inline-code-end]

[inline-code-attrs-start title = '페이지 마이그레이션 요청 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}

interface PageMigrationsBody {
    /** 주어진 순서대로 실행됩니다. 최대 100개. **/
    migrations: PageMigration[]
}

interface PageMigration {
    /** 최대 1000자. 앞뒤 공백은 제거됩니다. **/
    from: string
    /** "from"과 달라야 합니다. 최대 1000자. **/
    to: string
    /** "urlId"는 정확히 일치하는 urlId만 매칭합니다. "domain"은 모든 urlId와 url 내에서 값을 찾아 바꿉니다. **/
    type: 'urlId' | 'domain'
}
[inline-code-end]

[inline-code-attrs-start title = '페이지 마이그레이션 응답 구조'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsResponse {
    status: 'success' | 'failed'
    /** 실패 시 포함됩니다. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-migrations' | 'too-many-migrations' | 'invalid-migration' | 'internal'
    /** 실패 시 포함됩니다. invalid-migration의 경우, 첫 번째 유효하지 않은 마이그레이션의 인덱스를 나타냅니다. **/
    reason?: string
    /** 진행 상황과 결과를 확인하려면 GET /api/v1/batch-jobs/:id에 전달하세요. **/
    batchJobId?: string
}
[inline-code-end]

#### 참고 사항

- 한 테넌트의 작업은 한 번에 하나씩, 가장 오래된 것부터 실행됩니다. 두 번째 마이그레이션은 첫 번째 작업이 완료될 때까지 기다립니다.
- 새로운 `urlId`로 `PATCH /api/v1/pages/:id`를 호출하면 페이지만 변경되고 댓글은 이동되지 않습니다. 페이지의 댓글을 이동시키려면 이 라우트를 사용하세요.