Strapi 5에서 문서(document)는 모든 로캘에 대해 항목의 초안 버전과 게시된 버전을 하나로 묶으며, REST API는 `documentId`로 문서를 식별합니다. `documentId`를 FastComments 스레드 ID로 사용하면 항목의 슬러그, 제목 또는 URL이 변경되어도 댓글이 해당 항목에 계속 연결됩니다.

프런트엔드는 보통 슬러그로 항목을 불러옵니다. 이 가이드의 예제는 복수형 API ID가 `articles`인 컬렉션 타입과 `slug` 필드를 사용합니다. 실제 콘텐츠 타입과 필드 이름으로 바꿔서 사용하세요.

[inline-code-attrs-start title = '슬러그로 항목 찾기'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GET /api/articles?filters[slug][$eq]=hello-world
[inline-code-end]

응답의 `data` 배열에 일치하는 항목들이 포함되어 있습니다. 각 항목에는 `documentId`가 포함되어 있습니다:

[inline-code-attrs-start title = '응답'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
  "data": [
    {
      "id": 12,
      "documentId": "znrlzntu9ei5onjvwfaalu2v",
      "title": "Hello World",
      "slug": "hello-world"
    }
  ],
  "meta": {
    "pagination": { "page": 1, "pageSize": 25, "pageCount": 1, "total": 1 }
  }
}
[inline-code-end]

`data[0].documentId`를 스레드 ID로 사용하세요. 숫자형 `id`는 사용하지 마세요. Strapi 5에서는 같은 문서의 로캘마다 이 값이 다릅니다.

#### REST API 접근

콘텐츠 타입은 기본적으로 비공개입니다. 프런트엔드가 항목을 읽을 수 있도록 하려면 다음 중 하나를 수행하세요:

- 관리자 패널에서 Users & Permissions plugin > Roles를 열고, Public 역할을 편집한 후 해당 콘텐츠 타입에 대해 `find` 액션을 활성화하고 Save를 클릭합니다.
- Settings > Global settings > API Tokens에서 읽기 전용 토큰을 생성하고 `Authorization: Bearer <token>` 헤더로 전송합니다. 토큰은 브라우저에 노출되지 않도록 서버 측 코드에서만 전송하세요.

#### 게시된 콘텐츠와 로캘

요청에 `status=draft`가 설정되지 않는 한 REST API는 문서의 게시된 버전을 반환합니다. `documentId`는 초안 버전과 게시된 버전에서 동일합니다.

문서의 모든 로캘은 하나의 `documentId`를 공유하므로, 항목의 모든 로캘이 동일한 댓글 스레드를 표시합니다. 로캘별로 별도의 스레드를 유지하려면 두 값을 조합하세요. 예: `documentId + '-' + locale`.

#### Strapi 4

Strapi 4에서는 REST API 응답에 `documentId`가 포함되지 않습니다. 각 항목은 숫자형 `id`를 가지며 필드는 `attributes` 아래에 중첩되어 있습니다. `data[0].id`를 스레드 ID로 사용하고 필드는 `data[0].attributes`에서 읽으세요.