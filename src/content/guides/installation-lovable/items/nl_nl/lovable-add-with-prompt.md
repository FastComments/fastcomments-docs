Open het project in Lovable en stuur het volgende bericht in de projectchat. Voordat je het verstuurt, breng je deze wijzigingen aan:

- Vervang `demo` door je tenant ID, die wordt getoond in de [code snippet in je FastComments account](https://fastcomments.com/auth/my-account/get-acct-code).
- Vervang `https://example.com` door het adres van je gepubliceerde app.
- Vervang "blog post page" door de pagina die reacties moet krijgen.

[inline-code-attrs-start title = 'Prompt voor de Lovable Projectchat'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Use the fastcomments-react npm package to add a comment section at the bottom of each blog post page. Also add lodash, which is a peer dependency of fastcomments-react.

Create the component in src/components/Comments.tsx. It takes three props: urlId (string), url (string) and pageTitle (optional string). It renders FastCommentsCommentWidget from fastcomments-react with tenantId "demo" and passes the three props to it.

Load fastcomments-react only in the browser. Use React.lazy with a dynamic import, and render the widget only after the component has mounted. Do not import fastcomments-react at the top of any file.

On the blog post page, pass the ID of the post as urlId, the post title as pageTitle, and the full address of the post on https://example.com as url.

Do not create database tables or backend code for comments. FastComments stores the comments.
[inline-code-end]

Lovable voegt de packages toe aan de dependencies van het project en schrijft de component.

Als het project al een reactiesectie bevat die Lovable heeft gegenereerd, vraag dan aan Lovable in de projectchat om deze te verwijderen, zodat de pagina niet twee reactiesecties toont.