Apri il progetto in Lovable e invia il seguente messaggio nella chat del progetto. Prima di inviarlo, apporta queste modifiche:

- Sostituisci `demo` con il tuo tenant ID, mostrato nello [snippet di codice nel tuo account FastComments](https://fastcomments.com/auth/my-account/get-acct-code).
- Sostituisci `https://example.com` con l'indirizzo della tua app pubblicata.
- Sostituisci "blog post page" con la pagina che deve avere i commenti.

[inline-code-attrs-start title = 'Prompt per la chat del progetto Lovable'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Use the fastcomments-react npm package to add a comment section at the bottom of each blog post page. Also add lodash, which is a peer dependency of fastcomments-react.

Create the component in src/components/Comments.tsx. It takes three props: urlId (string), url (string) and pageTitle (optional string). It renders FastCommentsCommentWidget from fastcomments-react with tenantId "demo" and passes the three props to it.

Load fastcomments-react only in the browser. Use React.lazy with a dynamic import, and render the widget only after the component has mounted. Do not import fastcomments-react at the top of any file.

On the blog post page, pass the ID of the post as urlId, the post title as pageTitle, and the full address of the post on https://example.com as url.

Do not create database tables or backend code for comments. FastComments stores the comments.
[inline-code-end]

Lovable aggiunge i pacchetti alle dipendenze del progetto e scrive il componente.

Se il progetto ha già una sezione commenti generata da Lovable, chiedi a Lovable nella chat del progetto di rimuoverla, in modo che la pagina non mostri due sezioni commenti.