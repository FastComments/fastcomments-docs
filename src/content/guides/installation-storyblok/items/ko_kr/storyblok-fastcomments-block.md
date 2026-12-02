라우트의 모든 스토리마다 위젯을 렌더링하는 대신, 프론트엔드에서 블록으로부터 위젯을 렌더링할 수 있습니다. 편집자는 댓글이 있어야 하는 스토리에 블록을 추가하며, 댓글이 표시될 위치에 배치합니다. 이는 [Add the Widget in Next.js](#storyblok-nextjs)의 페이지에 있는 `FastComments` 컴포넌트를 대체합니다.

#### Storyblok에서 블록 생성하기

1. Storyblok 스페이스에서 Block Library를 열고 + New Block을 선택합니다.
2. Nestable 블록 유형을 선택합니다.
3. 기술 이름으로 `fastcomments`를 입력합니다. 이 블록에는 필드가 필요 없습니다.

이후 편집자는 Visual Editor에서 스토리의 블록 필드(예: `page` 콘텐츠 타입의 `body` 필드)에 블록을 추가할 수 있습니다. API 응답에서는 해당 필드에 `component: 'fastcomments'`로 블록이 나타납니다.

#### 프론트엔드에서 블록 렌더링하기

블록 컴포넌트는 블록 데이터를 전달받으며, 여기에는 스토리 UUID가 포함되어 있지 않습니다. `StoryblokBlock`은 `block` 이외의 모든 props를 등록된 컴포넌트에 전달하므로, 페이지에서 스토리 UUID를 `storyUuid` prop으로 전달합니다.

블록용 컴포넌트를 생성합니다:

[inline-code-attrs-start title = 'src/components/FastCommentsBlock.jsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { FastComments } from 'fastcomments-nextjs';

export default function FastCommentsBlock({ storyUuid }) {
    if (!storyUuid) {
        return null;
    }

    return (
        <FastComments
            key={storyUuid}
            tenantId="demo"
            urlId={storyUuid}
        />
    );
}
[inline-code-end]

FastComments에 로그인한 상태라면 위 스니펫에 여러분의 테넌트 ID가 포함되어 있습니다. 그렇지 않다면 `demo`를 여러분의 테넌트 ID로 교체하세요.

`src/lib/storyblok.js`에 등록합니다. 키는 블록의 기술 이름과 일치해야 합니다:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';
import FastCommentsBlock from '@/components/FastCommentsBlock';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Storyblok 스페이스의 리전: eu, us, ap, ca, cn 중 하나.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
        fastcomments: FastCommentsBlock,
    },
}));
[inline-code-end]

`page` 컴포넌트에서 `body` 필드의 블록들에 `storyUuid`를 전달합니다:

[inline-code-attrs-start title = 'src/components/Page.jsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { StoryblokBlock } from '@/lib/storyblok';

export default function Page({ block, storyUuid }) {
    return (
        <main>
            {block.body?.map((nestedBlock) => (
                <StoryblokBlock
                    block={nestedBlock}
                    key={nestedBlock._uid}
                    storyUuid={storyUuid}
                />
            ))}
        </main>
    );
}
[inline-code-end]

라우트에서는 최상위 `StoryblokBlock`에 스토리 UUID를 전달하고, `FastComments` 컴포넌트와 해당 import를 제거합니다:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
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

    return <StoryblokBlock block={data.story.content} storyUuid={data.story.uuid} />;
}
[inline-code-end]

Storyblok의 Next.js 가이드에 있는 `page` 컴포넌트는 이미 `<main>` 요소를 렌더링하므로, 라우트는 래퍼 없이 `StoryblokBlock`을 반환합니다.

FastComments 블록이 그리드 같은 다른 블록 내부에 배치된 경우, 해당 블록의 컴포넌트도 중첩된 `StoryblokBlock` 요소에 `storyUuid`를 전달해야 합니다. 그렇지 않으면 FastComments 블록이 UUID를 전달받지 못해 아무것도 렌더링하지 않습니다.