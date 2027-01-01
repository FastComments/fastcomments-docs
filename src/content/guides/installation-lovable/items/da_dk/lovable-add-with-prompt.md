Åbn projektet i Lovable og send følgende besked i projektchatten. Inden du sender den, skal du foretage disse ændringer:

- Erstat `demo` med dit tenant-ID, som vises i [kodesnippet i din FastComments-konto](https://fastcomments.com/auth/my-account/get-acct-code).
- Erstat `https://example.com` med adressen på din publicerede app.
- Erstat "blog post page" med den side, der skal have kommentarer.

[inline-code-attrs-start title = 'Prompt til Lovable-projektchatten'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Use the fastcomments-react npm package to add a comment section at the bottom of each blog post page. Also add lodash, which is a peer dependency of fastcomments-react.

Create the component in src/components/Comments.tsx. It takes three props: urlId (string), url (string) and pageTitle (optional string). It renders FastCommentsCommentWidget from fastcomments-react with tenantId "demo" and passes the three props to it.

Load fastcomments-react only in the browser. Use React.lazy with a dynamic import, and render the widget only after the component has mounted. Do not import fastcomments-react at the top of any file.

On the blog post page, pass the ID of the post as urlId, the post title as pageTitle, and the full address of the post on https://example.com as url.

Do not create database tables or backend code for comments. FastComments stores the comments.
[inline-code-end]

Lovable tilføjer pakkerne til projektets dependencies og skriver komponenten.

Hvis projektet allerede har en kommentarsektion, som Lovable har genereret, så bed Lovable i projektchatten om at fjerne den, så siden ikke viser to kommentarsektioner.