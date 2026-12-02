개별 항목에 대해 편집자가 댓글을 켜거나 끌 수 있도록 하려면 콘텐츠 타입에 Boolean 필드를 추가하고, 위젯을 렌더링하기 전에 프론트엔드에서 해당 필드를 확인하세요.

#### 콘텐츠 모델에 필드 추가하기

1. Contentful 웹 앱에서 Content model 탭으로 이동하여 콘텐츠 타입(예: Blog Post)을 엽니다.
2. Add field를 클릭하고 Boolean을 선택합니다.
3. 이름으로 `Comments Enabled`를 입력하고 필드 ID가 `commentsEnabled`인지 확인합니다.
4. Add and configure를 클릭합니다. 필요한 경우 Default value 탭에서 기본값을 설정할 수 있습니다. Contentful은 항목이 생성될 때 기본값을 적용합니다.
5. Confirm을 클릭한 다음 Save를 클릭하여 콘텐츠 타입을 저장합니다.

#### 프론트엔드에서 필드 확인하기

다음 버전의 Next.js 페이지는 항목의 `commentsEnabled` 필드가 `false`가 아닌 한 위젯을 렌더링합니다. 필드가 존재하기 전에 생성되어 해당 필드에 값이 없는 항목은 댓글을 표시합니다.

[inline-code-attrs-start title = 'app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { getPostBySlug } from '@/lib/contentful';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const post = await getPostBySlug(slug);

    if (!post) {
        notFound();
    }

    const showComments = post.fields.commentsEnabled !== false;

    return (
        <article>
            <h1>{post.fields.title}</h1>
            {showComments && (
                <FastComments
                    key={post.sys.id}
                    tenantId="demo"
                    urlId={post.sys.id}
                />
            )}
        </article>
    );
}
[inline-code-end]

FastComments에 로그인되어 있다면 위 스니펫에 여러분의 테넌트 ID가 포함되어 있습니다. 그렇지 않다면 `demo`를 여러분의 테넌트 ID로 교체하세요.

편집자가 필드를 `true`로 설정한 항목에만 댓글을 표시하려면 대신 `post.fields.commentsEnabled === true`를 사용하세요.

위젯을 숨겨도 해당 항목의 댓글은 삭제되지 않습니다. 필드를 다시 변경하면 기존 스레드가 항목 ID 아래에 여전히 저장되어 있기 때문에 다시 표시됩니다.

기존 댓글은 읽을 수 있도록 하면서 새 댓글 작성은 막으려면 위젯을 숨기는 대신 컴포넌트에 `readonly={true}`를 전달하세요. 자세한 내용은 [Prevent New Replies & Disable Votes](/guide-customizations-and-configuration.html#readonly)를 참조하세요.