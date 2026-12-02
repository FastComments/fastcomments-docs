This step uses the Next.js App Router and the [FastComments Next.js library](/guide-lib-nextjs.html), `fastcomments-nextjs`, which supports Next.js 13 to 16 with React 18 or 19. Install the library and the Sanity client in the Next.js project:

[inline-code-attrs-start title = 'Install Packages'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs @sanity/client
[inline-code-end]

#### Render the Widget on the Post Page

The page is a Server Component. It queries the post from Sanity by slug and passes the post's `_id` to the comment widget as `urlId`. Create `app/posts/[slug]/page.tsx`, using the client from Step 1:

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

If you are logged in to FastComments, the snippet above contains your tenant ID. Otherwise, replace `demo` with your tenant ID.

The example imports the client from `sanity/client.ts` in the project root. Adjust the import path to the location of your client file. Replace `https://example.com/posts/` with the public URL of your post pages.

- `urlId` identifies the comment thread. It is set to the post's `_id`.
- `url` is the link to the page that FastComments uses in notifications.
- `key` makes React mount a new widget when the reader navigates from one post to another.
- The `FastComments` component declares `'use client'` itself, so it can be rendered from a Server Component without a wrapper.

In Next.js 14 and earlier, `params` is a plain object instead of a Promise, and `await` on it returns the same object.

#### EU Accounts

If your FastComments account is in the EU region, add `region="eu"` to the `FastComments` component.
