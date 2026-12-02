To let editors turn comments on or off for individual entries, add a Boolean field to the content type and check it in the frontend before rendering the widget.

#### Add the Field to the Content Model

1. In the Contentful web app, go to the Content model tab and open the content type, for example Blog Post.
2. Click Add field and select Boolean.
3. Enter `Comments Enabled` as the name and check that the field ID is `commentsEnabled`.
4. Click Add and configure. Optionally, set a default value in the Default value tab. Contentful applies default values to entries when they are created.
5. Click Confirm, then click Save to save the content type.

#### Check the Field in the Frontend

The following version of the Next.js page renders the widget unless the entry's `commentsEnabled` field is `false`. Entries that were created before the field existed, and have no value for it, show comments.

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

If you are logged in to FastComments, the snippet above contains your tenant ID. Otherwise, replace `demo` with your tenant ID.

To show comments only on entries where an editor has set the field to `true`, use `post.fields.commentsEnabled === true` instead.

Hiding the widget does not delete the entry's comments. When the field is changed back, the existing thread is shown again because it is still stored under the entry ID.

To allow reading existing comments while preventing new ones, keep the widget and pass `readonly={true}` to the component instead of hiding it. See [Prevent New Replies & Disable Votes](/guide-customizations-and-configuration.html#readonly).
