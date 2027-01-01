Ouvrez le projet dans Lovable et envoyez le message suivant dans le chat du projet. Avant de l'envoyer, apportez ces modifications :

- Remplacez `demo` par votre ID de tenant, qui est affiché dans le [snippet de code de votre compte FastComments](https://fastcomments.com/auth/my-account/get-acct-code).
- Remplacez `https://example.com` par l'adresse de votre application publiée.
- Remplacez « blog post page » par la page qui doit contenir les commentaires.

[inline-code-attrs-start title = 'Prompt pour le chat du projet Lovable'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Use the fastcomments-react npm package to add a comment section at the bottom of each blog post page. Also add lodash, which is a peer dependency of fastcomments-react.

Create the component in src/components/Comments.tsx. It takes three props: urlId (string), url (string) and pageTitle (optional string). It renders FastCommentsCommentWidget from fastcomments-react with tenantId "demo" and passes the three props to it.

Load fastcomments-react only in the browser. Use React.lazy with a dynamic import, and render the widget only after the component has mounted. Do not import fastcomments-react at the top of any file.

On the blog post page, pass the ID of the post as urlId, the post title as pageTitle, and the full address of the post on https://example.com as url.

Do not create database tables or backend code for comments. FastComments stores the comments.
[inline-code-end]

Lovable ajoute les packages aux dépendances du projet et écrit le composant.

Si le projet contient déjà une section de commentaires générée par Lovable, demandez à Lovable dans le chat du projet de la supprimer, afin que la page n'affiche pas deux sections de commentaires.