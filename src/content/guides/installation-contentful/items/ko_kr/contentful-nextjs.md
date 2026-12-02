이 예제는 Next.js App Router와 Next.js 13부터 16까지 React 18 또는 19를 지원하는 [FastComments Next.js 라이브러리](/guide-lib-nextjs.html), `fastcomments-nextjs`를 사용합니다.

[inline-code-attrs-start title = 'FastComments Next.js 라이브러리 설치'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

아래 페이지는 `/blog/[slug]` 라우트를 위한 서버 컴포넌트입니다. 이전 단계의 `getPostBySlug` 함수로 항목을 가져오고, 항목 ID를 `urlId`로 하여 댓글 위젯을 렌더링합니다:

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

    return (
        <article>
            <h1>{post.fields.title}</h1>
            <FastComments
                key={post.sys.id}
                tenantId="demo"
                urlId={post.sys.id}
            />
        </article>
    );
}
[inline-code-end]

FastComments에 로그인되어 있다면, 위 스니펫에 여러분의 테넌트 ID가 포함되어 있습니다. 그렇지 않다면 `demo`를 여러분의 테넌트 ID로 교체하세요.

예제에 대한 참고 사항:

- `FastComments` 컴포넌트는 자체적으로 `'use client'`를 선언하므로, 래퍼 없이 서버 컴포넌트에서 렌더링할 수 있습니다.
- 이 페이지에서 Contentful 클라이언트는 서버에서만 실행되므로, 액세스 토큰이 브라우저로 전송되지 않으며 환경 변수에 `NEXT_PUBLIC_` 접두사가 필요하지 않습니다.
- `key` prop은 독자가 한 항목에서 다른 항목으로 이동할 때 React가 새 위젯을 마운트하도록 합니다.
- `params`는 Next.js 15 이상에서는 프로미스입니다. Next.js 13과 14에서는 일반 객체이며, `await`를 적용해도 동일한 객체가 반환됩니다.
- EU 리전 계정의 경우 컴포넌트에 `region="eu"`를 추가하세요.

댓글 위젯은 알림 이메일과 검토 페이지의 링크로 현재 페이지 URL을 사용합니다. 댓글을 다른 URL에 연결하려면 `url` prop을 전달하세요. [댓글이 페이지 및 아티클에 연결되는 방식](/guide-customizations-and-configuration.html#url-id)을 참조하세요.

Next.js를 사용하지 않는 React 애플리케이션의 경우, [React 라이브러리](/guide-lib-react.html)가 동일한 `tenantId`와 `urlId` prop을 받는 `FastCommentsCommentWidget` 컴포넌트를 제공합니다.