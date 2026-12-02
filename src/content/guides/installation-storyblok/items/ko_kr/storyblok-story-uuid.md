Content Delivery API는 각 스토리에 대해 두 개의 식별자를 반환합니다:

- `uuid`: 스페이스 내 스토리의 고유 식별자입니다. 예: `a3b5c7d9-1234-4f56-8a90-bcdef1234567`.
- `id`: 레거시 숫자 스토리 ID입니다. Storyblok은 기존 통합을 위해 API 응답에 이를 유지하며, 새 프로젝트에는 `uuid`를 권장합니다.

스토리의 `uuid`를 FastComments의 `urlId`로 사용하세요. 스토리의 `full_slug`는 부모 폴더의 경로를 포함하므로, 편집자가 슬러그를 수정하거나 스토리를 다른 폴더로 이동하면 변경됩니다. `uuid`는 슬러그나 폴더에 의존하지 않으므로, URL이 변경되어도 댓글 스레드는 스토리에 계속 연결된 상태로 유지됩니다.

Storyblok의 최신 Next.js 설정은 Content Delivery API를 위해 `@storyblok/api-client` 패키지를, 블록 렌더링을 위해 `@storyblok/react`를 사용합니다:

[inline-code-attrs-start title = 'Storyblok 패키지 설치'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install @storyblok/react @storyblok/api-client
[inline-code-end]

API 클라이언트는 Storyblok의 Next.js 가이드와 같이 `src/lib/storyblok.js`에서 생성됩니다:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Storyblok 스페이스의 리전: eu, us, ap, ca, 또는 cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
    },
}));
[inline-code-end]

`apiClient.stories.get`은 스토리의 전체 슬러그, 숫자 ID 또는 UUID를 받아 `data`와 `error` 속성을 가진 객체를 반환합니다. 스토리는 `data.story`에 있으며, UUID는 `data.story.uuid`입니다:

[inline-code-attrs-start title = '스토리 UUID 읽기'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const { data, error } = await apiClient.stories.get('blog/my-first-post', {
    query: { version: 'published' },
});
if (error) {
    throw error;
}

const storyUuid = data.story.uuid;
[inline-code-end]

`version: 'published'`는 스토리의 게시된 버전을 반환합니다. `version: 'draft'`를 요청하려면 미리보기 액세스 토큰이 필요합니다.

이전 버전의 `storyblok-js-client` 패키지를 사용하는 프로젝트는 `storyblok.get('cdn/stories/blog/my-first-post', { version: 'published' })`에서 동일한 스토리 객체를 `data.story`로 얻을 수 있습니다.