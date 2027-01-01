Odprite projekt v Lovable in v klepet projekta pošljite naslednje sporočilo. Pred pošiljanjem naredite te spremembe:

- Zamenjajte `demo` z ID-jem vašega najemnika, ki je prikazan v [oddelku s kodo v vašem FastComments računu](https://fastcomments.com/auth/my-account/get-acct-code).
- Zamenjajte `https://example.com` z naslovom vaše objavljene aplikacije.
- Zamenjajte "blog post page" s stranjo, ki naj ima komentarje.

[inline-code-attrs-start title = 'Poziv za klepet projekta Lovable'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Use the fastcomments-react npm package to add a comment section at the bottom of each blog post page. Also add lodash, which is a peer dependency of fastcomments-react.

Create the component in src/components/Comments.tsx. It takes three props: urlId (string), url (string) and pageTitle (optional string). It renders FastCommentsCommentWidget from fastcomments-react with tenantId "demo" and passes the three props to it.

Load fastcomments-react only in the browser. Use React.lazy with a dynamic import, and render the widget only after the component has mounted. Do not import fastcomments-react at the top of any file.

On the blog post page, pass the ID of the post as urlId, the post title as pageTitle, and the full address of the post on https://example.com as url.

Do not create database tables or backend code for comments. FastComments stores the comments.
[inline-code-end]

Lovable doda pakete v odvisnosti projekta in napiše komponento.

Če projekt že ima odsek za komentarje, ki ga je ustvaril Lovable, prosite Lovable v klepetu projekta, naj ga odstrani, da stran ne prikaže dveh odsekov za komentarje.