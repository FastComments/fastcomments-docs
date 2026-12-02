This step uses the Next.js App Router and the [FastComments Next.js library](/guide-lib-nextjs.html), `fastcomments-nextjs`, which supports Next.js 13 to 16 with React 18 or 19. Install the library in the Next.js project:

[inline-code-attrs-start title = 'Install the FastComments Next.js Library'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

#### Render the Widget on the Entry Page

The page is a Server Component. It fetches the entry from Strapi by slug and passes the entry's `documentId` to the comment widget as `urlId`. Create `app/articles/[slug]/page.tsx`:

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

If you are logged in to FastComments, the snippet above contains your tenant ID. Otherwise, replace `demo` with your tenant ID.

Set `STRAPI_URL` and `STRAPI_API_TOKEN` in the environment of the Next.js app, for example in `.env.local`. If the Public role has the `find` permission, remove the `headers` option. Replace `https://example.com/articles/` with the public URL of your article pages.

- `urlId` identifies the comment thread. It is set to the entry's `documentId`.
- `url` is the link to the page that FastComments uses in notifications.
- `key` makes React mount a new widget when the reader navigates from one entry to another.
- The `FastComments` component declares `'use client'` itself, so it can be rendered from a Server Component without a wrapper.

In Next.js 14 and earlier, `params` is a plain object instead of a Promise, and `await` on it returns the same object.

#### EU Accounts

If your FastComments account is in the EU region, add `region="eu"` to the `FastComments` component.
