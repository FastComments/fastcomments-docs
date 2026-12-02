Every Contentful entry has a unique ID in its `sys.id` property. Contentful's `sys` properties cannot be edited, so the ID stays the same when an editor changes the entry's slug, title, or any other field. Passing `sys.id` to FastComments as the `urlId` keeps the entry's comment thread attached to the entry when its slug or the URL structure of the site changes.

The examples in this guide use Contentful's JavaScript library, `contentful`, which runs in Node.js and in the browser:

[inline-code-attrs-start title = 'Install the Contentful Library'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install contentful
[inline-code-end]

The following module creates a Content Delivery API client and looks up a blog post entry by its slug. It assumes a content type with the ID `blogPost` that has a `slug` field. The space ID and the Content Delivery API access token are read from environment variables.

[inline-code-attrs-start title = 'lib/contentful.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import * as contentful from 'contentful';

const client = contentful.createClient({
    space: process.env.CONTENTFUL_SPACE_ID,
    accessToken: process.env.CONTENTFUL_ACCESS_TOKEN,
});

export async function getPostBySlug(slug) {
    const entries = await client.getEntries({
        content_type: 'blogPost',
        'fields.slug': slug,
        limit: 1,
    });
    return entries.items[0];
}
[inline-code-end]

`getEntries` returns a collection whose `items` array holds the matching entries. Each entry has a `sys` object, which contains the ID, and a `fields` object with the values of the content type's fields. For the entry returned above, the comment thread ID is `entry.sys.id`, for example `5PeGS2SoZGSa4GuiQsigQu`.

Requirements of the Content Delivery API that apply to this query:

- `content_type` is required whenever the query filters on `fields`.
- The equality filter `'fields.slug': slug` does not work on long text fields (API type `Text`). The slug field must be a short text field (API type `Symbol`).
