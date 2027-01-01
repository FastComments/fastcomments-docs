Otvorite projekat u Lovable i pošaljite sledeću poruku u projektnom četu. Pre slanja, izvršite ove izmene:

- Zamenite `demo` svojim tenant ID-jem, koji je prikazan u [isečku koda u vašem FastComments nalogu](https://fastcomments.com/auth/my-account/get-acct-code).
- Zamenite `https://example.com` adresom vaše objavljene aplikacije.
- Zamenite "blog post page" stranicom koja treba da ima komentare.

[inline-code-attrs-start title = 'Prompt za projektni čet u Lovable-u'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Use the fastcomments-react npm package to add a comment section at the bottom of each blog post page. Also add lodash, which is a peer dependency of fastcomments-react.

Create the component in src/components/Comments.tsx. It takes three props: urlId (string), url (string) and pageTitle (optional string). It renders FastCommentsCommentWidget from fastcomments-react with tenantId "demo" and passes the three props to it.

Load fastcomments-react only in the browser. Use React.lazy with a dynamic import, and render the widget only after the component has mounted. Do not import fastcomments-react at the top of any file.

On the blog post page, pass the ID of the post as urlId, the post title as pageTitle, and the full address of the post on https://example.com as url.

Do not create database tables or backend code for comments. FastComments stores the comments.
[inline-code-end]

Lovable dodaje pakete u zavisnosti projekta i piše komponentu.

Ako projekat već ima sekciju za komentare koju je Lovable generisao, zatražite od Lovable-a u projektnom četu da je ukloni, kako stranica ne bi prikazivala dve sekcije za komentare.