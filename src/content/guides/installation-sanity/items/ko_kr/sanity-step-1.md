모든 Sanity 문서에는 `_id`가 있으며, 문서가 생성된 후에는 ID를 수정할 수 없습니다. `_id`를 FastComments 스레드 ID로 사용하면 문서의 slug, 제목 또는 URL이 변경되더라도 댓글이 문서에 계속 연결됩니다.

프런트엔드는 일반적으로 slug를 기준으로 문서를 로드합니다. 이 가이드의 예제는 `slug` 필드가 있는 `post`라는 문서 타입을 사용합니다. 자신의 문서 타입과 필드 이름으로 바꿔서 사용하세요.

`@sanity/client`로 클라이언트를 생성합니다. 예를 들어 `sanity/client.ts`에 생성할 수 있습니다. 프로젝트 ID와 데이터셋을 자신의 Sanity 프로젝트 값으로 바꾸세요:

[inline-code-attrs-start title = 'sanity/client.ts'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createClient } from '@sanity/client';

export const client = createClient({
    projectId: 'your-project-id',
    dataset: 'production',
    useCdn: true,
    apiVersion: '2025-02-19'
});
[inline-code-end]

GROQ로 slug를 기준으로 문서를 조회하고 `_id`를 선택합니다:

[inline-code-attrs-start title = 'Slug로 게시물 가져오기'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const post = await client.fetch(
    '*[_type == "post" && slug.current == $slug][0]{_id, title}',
    { slug: 'hello-world' }
);
// post._id가 스레드 ID입니다. 예: "ecfef291-60f0-4609-bbfc-263d11a48c43"
[inline-code-end]

#### 초안(Draft)과 게시된 `_id`

Sanity는 게시되지 않은 초안을 별도의 문서로 저장하며, 그 ID는 게시된 ID에 `drafts.` 접두사가 붙은 형태입니다(예: `drafts.ecfef291-60f0-4609-bbfc-263d11a48c43`). 게시된 문서의 `_id`에는 접두사가 없습니다. 프런트엔드는 게시된 `_id`를 사용해야 초안 페이지와 게시된 페이지가 동일한 스레드를 표시합니다.

- API 버전 `2025-02-19` 이상에서는 쿼리가 기본적으로 `published` perspective를 사용하며 게시된 문서만 반환하므로 `_id`에 접두사가 없습니다.
- 미리보기에 사용되는 `drafts` perspective에서는 `_id`가 게시된 ID이며, 초안 ID는 `_originalId`에 있습니다.
- `2025-02-19` 이전 API 버전의 기본값인 `raw` perspective에서는 인증된 쿼리가 게시된 문서와 함께 초안 문서를 반환할 수 있습니다. `createClient`에서 `perspective: 'published'`를 설정하거나, FastComments에 전달하기 전에 `_id`에서 `drafts.` 접두사를 제거하세요.