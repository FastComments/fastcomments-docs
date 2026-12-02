Every Sanity document has an `_id`, and the ID cannot be modified after the document is created. Using the `_id` as the FastComments thread ID keeps comments attached to the document when its slug, title, or URL changes.

The frontend usually loads a document by its slug. The examples in this guide use a document type named `post` with a `slug` field. Replace them with the names of your own document type and field.

Create a client with `@sanity/client`, for example in `sanity/client.ts`. Replace the project ID and dataset with the values of your Sanity project:

[inline-code-attrs-start title = 'sanity/client.ts'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createClient } from '@sanity/client';

export const client = createClient({
    projectId: 'your-project-id',
    dataset: 'production',
    useCdn: true,
    apiVersion: '2025-02-19'
});
[inline-code-end]

Query the document by slug and select its `_id` with GROQ:

[inline-code-attrs-start title = 'Fetch a Post by Slug'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const post = await client.fetch(
    '*[_type == "post" && slug.current == $slug][0]{_id, title}',
    { slug: 'hello-world' }
);
// post._id is the thread ID, for example "ecfef291-60f0-4609-bbfc-263d11a48c43"
[inline-code-end]

#### Drafts and the Published `_id`

Sanity stores an unpublished draft as a separate document whose ID is the published ID with the `drafts.` prefix, for example `drafts.ecfef291-60f0-4609-bbfc-263d11a48c43`. The published document's `_id` has no prefix. The frontend must use the published `_id` so that the draft and the published page show the same thread.

- With API version `2025-02-19` and later, queries use the `published` perspective by default and return only published documents, so `_id` has no prefix.
- With the `drafts` perspective, used for previews, `_id` is the published ID and the draft ID is in `_originalId`.
- With the `raw` perspective, which is the default for API versions before `2025-02-19`, an authenticated query can return draft documents alongside published ones. Set `perspective: 'published'` in `createClient`, or remove the `drafts.` prefix from `_id` before passing it to FastComments.
