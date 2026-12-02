모든 Contentful 엔트리에는 `sys.id` 속성에 고유 ID가 있습니다. Contentful의 `sys` 속성은 편집할 수 없으므로, 편집자가 엔트리의 slug, 제목 또는 기타 필드를 변경해도 ID는 동일하게 유지됩니다. `sys.id`를 `urlId`로 FastComments에 전달하면 사이트의 slug나 URL 구조가 변경되어도 엔트리의 댓글 스레드가 해당 엔트리에 계속 연결됩니다.

이 가이드의 예제는 Node.js와 브라우저에서 실행되는 Contentful의 JavaScript 라이브러리인 `contentful`을 사용합니다:

[inline-code-attrs-start title = 'Contentful 라이브러리 설치'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install contentful
[inline-code-end]

다음 모듈은 Content Delivery API 클라이언트를 생성하고 slug로 블로그 포스트 엔트리를 조회합니다. 이 모듈은 `slug` 필드를 가진 ID가 `blogPost`인 콘텐츠 타입이 있다고 가정합니다. 스페이스 ID와 Content Delivery API 액세스 토큰은 환경 변수에서 읽어옵니다.

[inline-code-attrs-start title = 'lib/contentful.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import * as contentful from 'contentful';

const client = contentful.createClient({
    space: process.env.CONTENTFUL_SPACE_ID,
    accessToken: process.env.CONTENTFUL_ACCESS_TOKEN,
});

export async function getPostBySlug(slug) {
    const entries = await client.getEntries({
        content_type: 'blogPost',
        'fields.slug': slug,
        limit: 1,
    });
    return entries.items[0];
}
[inline-code-end]

`getEntries`는 일치하는 엔트리를 담고 있는 `items` 배열이 있는 컬렉션을 반환합니다. 각 엔트리에는 ID가 포함된 `sys` 객체와 콘텐츠 타입 필드의 값이 담긴 `fields` 객체가 있습니다. 위에서 반환된 엔트리의 경우 댓글 스레드 ID는 `entry.sys.id`이며, 예를 들어 `5PeGS2SoZGSa4GuiQsigQu`와 같습니다.

이 쿼리에 적용되는 Content Delivery API의 요구 사항:

- 쿼리가 `fields`를 기준으로 필터링하는 경우 `content_type`이 필수입니다.
- 동등 필터 `'fields.slug': slug`는 긴 텍스트 필드(API 타입 `Text`)에서는 작동하지 않습니다. slug 필드는 짧은 텍스트 필드(API 타입 `Symbol`)여야 합니다.