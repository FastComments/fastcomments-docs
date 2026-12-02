A boolean field on the document type lets editors turn comments off for individual documents. The frontend reads the field and renders the widget only when comments are enabled.

#### Add the Field to the Schema

Add a `commentsEnabled` field to the document type's schema in your Studio project:

[inline-code-attrs-start title = 'schemaTypes/post.ts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { defineField, defineType } from 'sanity';

export const post = defineType({
    name: 'post',
    title: 'Post',
    type: 'document',
    fields: [
        // existing fields such as title and slug
        defineField({
            name: 'commentsEnabled',
            title: 'Comments enabled',
            type: 'boolean',
            initialValue: true
        })
    ]
});
[inline-code-end]

`initialValue` sets the field to `true` on documents created in Studio after the field is added. Existing documents do not contain the `commentsEnabled` key until an editor sets the field, and GROQ returns `null` for the missing key.

#### Check the Field in the Frontend

Add the field to the GROQ projection:

[inline-code-attrs-start title = 'GROQ Query'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title, commentsEnabled}';
[inline-code-end]

In the Next.js page from Step 2, render the `FastComments` component only when the field is not `false`:

[inline-code-attrs-start title = 'Conditional Rendering'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{post.commentsEnabled !== false && (
    <FastComments
        key={post._id}
        tenantId="demo"
        urlId={post._id}
        url={`https://example.com/posts/${slug}`}
    />
)}
[inline-code-end]

If you are logged in to FastComments, the snippet above contains your tenant ID. Otherwise, replace `demo` with your tenant ID.

The check uses `!== false` so that documents without a value for the field still show comments. To hide comments on documents without a value instead, use `post.commentsEnabled === true`.

Hiding the widget does not delete the document's existing comments. They are shown again when the field is set back to `true`.
