이 예제는 Next.js App Router와 Next.js 13~16 및 React 18 또는 19를 지원하는 [FastComments Next.js 라이브러리](/guide-lib-nextjs.html)인 `fastcomments-nextjs`를 사용합니다.

[inline-code-attrs-start title = 'FastComments Next.js 라이브러리 설치'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

아래 페이지는 `/blog/[slug]` 라우트를 위한 서버 컴포넌트입니다. 블로그 포스트가 `blog`라는 슬러그를 가진 폴더의 스토리라고 가정하므로, 포스트의 전체 슬러그는 `blog/<slug>`입니다. 이 페이지는 `StoryblokBlock`으로 스토리 콘텐츠를 렌더링한 다음, 스토리 UUID를 `urlId`로 사용하여 댓글 위젯을 렌더링합니다:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { apiClient, StoryblokBlock } from '@/lib/storyblok';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const { data, error } = await apiClient.stories.get(`blog/${slug}`, {
        query: { version: 'published' },
    });

    if (error?.response.status === 404) {
        notFound();
    }
    if (error) {
        throw error;
    }

    const story = data.story;

    return (
        <>
            <StoryblokBlock block={story.content} />
            <FastComments
                key={story.uuid}
                tenantId="demo"
                urlId={story.uuid}
            />
        </>
    );
}
[inline-code-end]

FastComments에 로그인한 상태라면, 위 스니펫에 여러분의 테넌트 ID가 포함되어 있습니다. 그렇지 않다면 `demo`를 여러분의 테넌트 ID로 교체하세요.

예제에 대한 참고 사항:

- `FastComments` 컴포넌트는 자체적으로 `'use client'`를 선언하므로, 래퍼 없이 서버 컴포넌트에서 렌더링할 수 있습니다.
- Storyblok API 클라이언트는 이 페이지에서 서버에서만 실행되므로, 액세스 토큰이 브라우저로 전송되지 않으며 `STORYBLOK_DELIVERY_API_TOKEN`에 `NEXT_PUBLIC_` 접두사가 필요하지 않습니다.
- `key` prop은 독자가 한 스토리에서 다른 스토리로 이동할 때 React가 새 위젯을 마운트하도록 합니다.
- `params`는 Next.js 15 이상에서는 프로미스입니다. Next.js 13과 14에서는 일반 객체이며, 여기에 `await`를 사용해도 동일한 객체가 반환됩니다.
- EU 리전 계정의 경우, `FastComments` 컴포넌트에 `region="eu"`를 추가하세요. 이 설정은 Storyblok 스페이스의 리전과는 독립적입니다.

댓글 위젯은 알림 이메일과 검토 페이지의 링크로 현재 페이지 URL을 사용합니다. 댓글을 다른 URL에 연결하려면 `url` prop을 전달하세요. 자세한 내용은 [댓글이 페이지 및 아티클과 연결되는 방식](/guide-customizations-and-configuration.html#url-id)을 참고하세요.

Next.js를 사용하지 않는 React 애플리케이션의 경우, [React 라이브러리](/guide-lib-react.html)가 동일한 `tenantId`와 `urlId` prop을 받는 `FastCommentsCommentWidget` 컴포넌트를 제공합니다.

편집자가 어떤 스토리에 댓글이 있는지, 그리고 위젯이 스토리의 어디에 표시되는지 선택할 수 있게 하려면, [편집자를 위한 FastComments 블록 추가](#storyblok-fastcomments-block)에서 설명한 대로 블록에서 위젯을 렌더링하세요.