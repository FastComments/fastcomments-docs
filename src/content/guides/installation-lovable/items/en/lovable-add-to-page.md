The page that shows the record should import the component and pass it the record's values. In this example, the page has loaded a blog post into a variable named `post`:

[inline-code-attrs-start title = 'Comments on a Blog Post Page'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { Comments } from '@/components/Comments';

// In the page's JSX, after the post content:
<Comments
    urlId={String(post.id)}
    url={`https://example.com/posts/${post.slug}`}
    pageTitle={post.title}
/>
[inline-code-end]

The variable name, the field names, and the path depend on your project. If the project does not define the `@` import alias, use a relative path to the component.

#### Values

- `urlId` identifies the comment thread. Use a value that does not change, such as the record's database ID. If the slug is used instead, changing the slug starts a new thread. See [urlId](/guide-customizations-and-configuration.html#url-id).
- `url` is used in notification emails and moderation links. Use the address of the published app, so that links in emails do not point to the Lovable preview.
- `pageTitle` is stored with the thread for use in moderation tools.

On a page that does not show a record, use a fixed value for `urlId`, such as `urlId="about"`. Each page that should have its own thread needs a different value.

When a visitor moves from one post to another without a full page load, the `urlId` prop changes and the widget loads the thread of the new post. This requires `fastcomments-react` 4.1.4 or later. To update an older version, ask Lovable in the project chat to update `fastcomments-react` to the latest version.

The preview and the published app use the same `urlId` values, so comments posted in the preview also appear in the published app.
