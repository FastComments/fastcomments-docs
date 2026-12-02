A Boolean field on the content type lets editors turn comments off for individual entries. The frontend reads the field and renders the widget only when comments are enabled.

#### Add the Field in the Content-Type Builder

The Content-Type Builder is available only when Strapi runs in development mode.

1. Open the Content-Type Builder and select the collection type, for example Article.
2. Click Add another field and choose Boolean.
3. Enter `commentsEnabled` as the name. In the advanced settings, set the default value to `true`.
4. Click Finish, then click Save.

The Content-Type Builder writes the field to the content type's `schema.json` file, for example `src/api/article/content-types/article/schema.json`. The attribute can also be added to that file directly:

[inline-code-attrs-start title = 'schema.json attribute'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
"attributes": {
  "commentsEnabled": {
    "type": "boolean",
    "default": true
  }
}
[inline-code-end]

#### Check the Field in the Frontend

The REST API returns the field with the other fields of the entry. In the Next.js page from Step 2, render the `FastComments` component only when the field is not `false`:

[inline-code-attrs-start title = 'Conditional Rendering'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{article.commentsEnabled !== false && (
    <FastComments
        key={article.documentId}
        tenantId="demo"
        urlId={article.documentId}
        url={`https://example.com/articles/${slug}`}
    />
)}
[inline-code-end]

If you are logged in to FastComments, the snippet above contains your tenant ID. Otherwise, replace `demo` with your tenant ID.

The check uses `!== false` so that entries without a value for the field, such as entries created before the field was added, still show comments.

Hiding the widget does not delete the entry's existing comments. They are shown again when the field is set back to `true`.
