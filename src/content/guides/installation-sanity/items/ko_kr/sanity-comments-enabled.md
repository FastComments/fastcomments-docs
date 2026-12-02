문서 타입에 boolean 필드를 추가하면 편집자가 개별 문서에 대해 댓글을 끌 수 있습니다. 프론트엔드는 이 필드를 읽고 댓글이 활성화된 경우에만 위젯을 렌더링합니다.

#### 스키마에 필드 추가하기

Studio 프로젝트의 문서 타입 스키마에 `commentsEnabled` 필드를 추가합니다:

[inline-code-attrs-start title = 'schemaTypes/post.ts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { defineField, defineType } from 'sanity';

export const post = defineType({
    name: 'post',
    title: 'Post',
    type: 'document',
    fields: [
        // title 및 slug와 같은 기존 필드
        defineField({
            name: 'commentsEnabled',
            title: 'Comments enabled',
            type: 'boolean',
            initialValue: true
        })
    ]
});
[inline-code-end]

`initialValue`는 필드가 추가된 이후 Studio에서 생성되는 문서에 대해 이 필드를 `true`로 설정합니다. 기존 문서는 편집자가 필드를 설정하기 전까지는 `commentsEnabled` 키를 포함하지 않으며, GROQ는 누락된 키에 대해 `null`을 반환합니다.

#### 프론트엔드에서 필드 확인하기

GROQ 프로젝션에 필드를 추가합니다:

[inline-code-attrs-start title = 'GROQ 쿼리'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title, commentsEnabled}';
[inline-code-end]

2단계의 Next.js 페이지에서 필드가 `false`가 아닐 때만 `FastComments` 컴포넌트를 렌더링합니다:

[inline-code-attrs-start title = '조건부 렌더링'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{post.commentsEnabled !== false && (
    <FastComments
        key={post._id}
        tenantId="demo"
        urlId={post._id}
        url={`https://example.com/posts/${slug}`}
    />
)}
[inline-code-end]

FastComments에 로그인한 경우 위 스니펫에는 귀하의 테넌트 ID가 포함되어 있습니다. 그렇지 않은 경우 `demo`를 귀하의 테넌트 ID로 교체하세요.

이 검사는 `!== false`를 사용하므로 필드 값이 없는 문서에서도 댓글이 표시됩니다. 대신 값이 없는 문서에서 댓글을 숨기려면 `post.commentsEnabled === true`를 사용하세요.

위젯을 숨기는 것은 문서의 기존 댓글을 삭제하지 않습니다. 필드가 다시 `true`로 설정되면 댓글이 다시 표시됩니다.