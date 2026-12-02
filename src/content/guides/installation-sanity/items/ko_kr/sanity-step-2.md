이 단계는 Next.js App Router와 Next.js 13부터 16까지 React 18 또는 19를 지원하는 [FastComments Next.js 라이브러리](/guide-lib-nextjs.html), `fastcomments-nextjs`를 사용합니다. Next.js 프로젝트에 라이브러리와 Sanity 클라이언트를 설치하세요:

[inline-code-attrs-start title = '패키지 설치'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs @sanity/client
[inline-code-end]

#### 게시글 페이지에 위젯 렌더링하기

이 페이지는 Server Component입니다. slug로 Sanity에서 게시글을 조회하고 게시글의 `_id`를 `urlId`로 댓글 위젯에 전달합니다. 1단계의 클라이언트를 사용하여 `app/posts/[slug]/page.tsx`를 생성하세요:

[inline-code-attrs-start title = 'app/posts/[slug]/page.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { client } from '../../../sanity/client';

const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title}';

export default async function PostPage({ params }: { params: Promise<{ slug: string }> }) {
    const { slug } = await params;
    const post = await client.fetch(POST_QUERY, { slug });
    if (!post) {
        notFound();
    }

    return (
        <article>
            <h1>{post.title}</h1>
            <FastComments
                key={post._id}
                tenantId="demo"
                urlId={post._id}
                url={`https://example.com/posts/${slug}`}
            />
        </article>
    );
}
[inline-code-end]

FastComments에 로그인한 상태라면 위 코드 조각에 여러분의 테넌트 ID가 포함되어 있습니다. 그렇지 않다면 `demo`를 여러분의 테넌트 ID로 교체하세요.

이 예제는 프로젝트 루트의 `sanity/client.ts`에서 클라이언트를 가져옵니다. 클라이언트 파일의 위치에 맞게 import 경로를 조정하세요. `https://example.com/posts/`를 게시글 페이지의 공개 URL로 교체하세요.

- `urlId`는 댓글 스레드를 식별합니다. 게시글의 `_id`로 설정됩니다.
- `url`은 FastComments가 알림에서 사용하는 페이지 링크입니다.
- `key`는 독자가 한 게시글에서 다른 게시글로 이동할 때 React가 새 위젯을 마운트하도록 합니다.
- `FastComments` 컴포넌트는 자체적으로 `'use client'`를 선언하므로 래퍼 없이 Server Component에서 렌더링할 수 있습니다.

Next.js 14 이하에서는 `params`가 Promise가 아닌 일반 객체이며, 여기에 `await`를 사용하면 동일한 객체가 반환됩니다.

#### EU 계정

FastComments 계정이 EU 리전에 있는 경우, `FastComments` 컴포넌트에 `region="eu"`를 추가하세요.