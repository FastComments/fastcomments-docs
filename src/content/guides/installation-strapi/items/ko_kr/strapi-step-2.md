이 단계는 Next.js App Router와 Next.js 13부터 16까지 React 18 또는 19를 지원하는 [FastComments Next.js 라이브러리](/guide-lib-nextjs.html), `fastcomments-nextjs`를 사용합니다. Next.js 프로젝트에 라이브러리를 설치하세요:

[inline-code-attrs-start title = 'FastComments Next.js 라이브러리 설치'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

#### 엔트리 페이지에 위젯 렌더링하기

이 페이지는 Server Component입니다. slug로 Strapi에서 엔트리를 가져오고, 엔트리의 `documentId`를 댓글 위젯에 `urlId`로 전달합니다. `app/articles/[slug]/page.tsx`를 생성하세요:

[inline-code-attrs-start title = 'app/articles/[slug]/page.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';

async function getArticle(slug: string) {
    const res = await fetch(
        `${process.env.STRAPI_URL}/api/articles?filters[slug][$eq]=${encodeURIComponent(slug)}`,
        { headers: { Authorization: `Bearer ${process.env.STRAPI_API_TOKEN}` } }
    );
    if (!res.ok) {
        throw new Error(`Strapi request failed with status ${res.status}`);
    }
    const json = await res.json();
    return json.data[0];
}

export default async function ArticlePage({ params }: { params: Promise<{ slug: string }> }) {
    const { slug } = await params;
    const article = await getArticle(slug);
    if (!article) {
        notFound();
    }

    return (
        <article>
            <h1>{article.title}</h1>
            <FastComments
                key={article.documentId}
                tenantId="demo"
                urlId={article.documentId}
                url={`https://example.com/articles/${slug}`}
            />
        </article>
    );
}
[inline-code-end]

FastComments에 로그인되어 있다면, 위 스니펫에 여러분의 테넌트 ID가 포함되어 있습니다. 그렇지 않다면 `demo`를 여러분의 테넌트 ID로 교체하세요.

Next.js 앱의 환경(예: `.env.local`)에 `STRAPI_URL`과 `STRAPI_API_TOKEN`을 설정하세요. Public 역할에 `find` 권한이 있다면 `headers` 옵션을 제거하세요. `https://example.com/articles/`를 여러분의 아티클 페이지의 공개 URL로 교체하세요.

- `urlId`는 댓글 스레드를 식별합니다. 엔트리의 `documentId`로 설정됩니다.
- `url`은 FastComments가 알림에서 사용하는 페이지 링크입니다.
- `key`는 독자가 한 엔트리에서 다른 엔트리로 이동할 때 React가 새 위젯을 마운트하도록 합니다.
- `FastComments` 컴포넌트는 자체적으로 `'use client'`를 선언하므로, 래퍼 없이 Server Component에서 렌더링할 수 있습니다.

Next.js 14 이하에서는 `params`가 Promise가 아닌 일반 객체이며, 여기에 `await`를 하면 동일한 객체가 반환됩니다.

#### EU 계정

FastComments 계정이 EU 리전에 있는 경우, `FastComments` 컴포넌트에 `region="eu"`를 추가하세요.