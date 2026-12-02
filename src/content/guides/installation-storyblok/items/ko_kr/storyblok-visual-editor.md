Visual Editor는 Settings > Visual Editor에서 설정된 프론트엔드의 미리보기 URL을 iframe으로 로드합니다. Storyblok은 미리보기가 HTTPS로 제공되어야 합니다. FastComments 위젯은 공개 사이트에서와 동일하게 해당 페이지에서 실행되므로 동일한 도메인 검사의 대상이 됩니다.

Visual Editor에서 위젯을 처리하는 방법은 두 가지가 있습니다.

#### Visual Editor에서 위젯 표시하기

미리보기 URL의 도메인을 FastComments 계정의 [도메인 구성 페이지](https://fastcomments.com/auth/my-account/configure-domains)에 추가하세요. 미리보기의 위젯은 공개 페이지와 동일한 스레드를 로드합니다. 두 곳 모두 `urlId`가 스토리 UUID이기 때문입니다. 미리보기에서 작성된 댓글은 해당 스레드의 실제 댓글이 됩니다.

#### Visual Editor에서 위젯 숨기기

Visual Editor는 미리보기 URL에 쿼리 파라미터를 추가하며, 여기에는 편집 중인 스토리의 숫자 ID를 담고 있는 `_storyblok`이 포함됩니다. 프론트엔드는 이 파라미터를 확인하여 위젯을 건너뛸 수 있습니다. [Add a FastComments Block for Editors](#storyblok-fastcomments-block)의 라우트에서 `storyUuid`를 생략하면 블록이 아무것도 렌더링하지 않습니다:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { apiClient, StoryblokBlock } from '@/lib/storyblok';

export default async function BlogPostPage({ params, searchParams }) {
    const { slug } = await params;
    const { _storyblok } = await searchParams;
    const inVisualEditor = _storyblok !== undefined;

    const { data, error } = await apiClient.stories.get(`blog/${slug}`, {
        query: { version: 'published' },
    });

    if (error?.response.status === 404) {
        notFound();
    }
    if (error) {
        throw error;
    }

    return (
        <StoryblokBlock
            block={data.story.content}
            storyUuid={inVisualEditor ? undefined : data.story.uuid}
        />
    );
}
[inline-code-end]

`searchParams`를 읽으면 Next.js가 빌드 시점 대신 요청 시점에 페이지를 렌더링하게 됩니다. 미리보기가 별도의 배포로 실행되는 경우, 해당 배포에만 설정된 환경 변수를 대신 확인할 수 있으며, 이렇게 하면 공개 페이지는 정적으로 유지됩니다.

이 예제는 댓글 처리만 보여줍니다. Visual Editor에서 초안 콘텐츠 로드 및 실시간 업데이트는 [Storyblok의 Next.js 비주얼 미리보기 가이드](https://www.storyblok.com/docs/quickstarts/nextjs/visual-preview)에서 다룹니다.