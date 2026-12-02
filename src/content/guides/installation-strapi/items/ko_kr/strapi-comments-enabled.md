콘텐츠 타입의 Boolean 필드를 통해 편집자는 개별 엔트리에 대해 댓글을 끌 수 있습니다. 프론트엔드는 이 필드를 읽고 댓글이 활성화된 경우에만 위젯을 렌더링합니다.

#### Content-Type Builder에서 필드 추가하기

Content-Type Builder는 Strapi가 개발 모드로 실행 중일 때만 사용할 수 있습니다.

1. Content-Type Builder를 열고 컬렉션 타입(예: Article)을 선택합니다.
2. Add another field를 클릭하고 Boolean을 선택합니다.
3. 이름으로 `commentsEnabled`를 입력합니다. 고급 설정에서 기본값을 `true`로 설정합니다.
4. Finish를 클릭한 다음 Save를 클릭합니다.

Content-Type Builder는 해당 필드를 콘텐츠 타입의 `schema.json` 파일(예: `src/api/article/content-types/article/schema.json`)에 작성합니다. 이 속성은 해당 파일에 직접 추가할 수도 있습니다:

[inline-code-attrs-start title = 'schema.json 속성'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
"attributes": {
  "commentsEnabled": {
    "type": "boolean",
    "default": true
  }
}
[inline-code-end]

#### 프론트엔드에서 필드 확인하기

REST API는 엔트리의 다른 필드와 함께 이 필드를 반환합니다. 2단계의 Next.js 페이지에서 필드가 `false`가 아닌 경우에만 `FastComments` 컴포넌트를 렌더링합니다:

[inline-code-attrs-start title = '조건부 렌더링'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{article.commentsEnabled !== false && (
    <FastComments
        key={article.documentId}
        tenantId="demo"
        urlId={article.documentId}
        url={`https://example.com/articles/${slug}`}
    />
)}
[inline-code-end]

FastComments에 로그인한 경우, 위 스니펫에 귀하의 테넌트 ID가 포함되어 있습니다. 그렇지 않은 경우 `demo`를 귀하의 테넌트 ID로 교체하세요.

이 검사는 `!== false`를 사용하므로, 필드가 추가되기 전에 생성된 엔트리처럼 해당 필드에 값이 없는 엔트리도 여전히 댓글을 표시합니다.

위젯을 숨기는 것은 엔트리의 기존 댓글을 삭제하지 않습니다. 필드가 다시 `true`로 설정되면 댓글이 다시 표시됩니다.