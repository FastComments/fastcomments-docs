Öffne das Projekt in Lovable und sende die folgende Nachricht im Projekt-Chat. Bevor du sie sendest, nimm diese Änderungen vor:

- Ersetze `demo` durch deine Tenant-ID, die im [Code-Snippet in deinem FastComments-Konto](https://fastcomments.com/auth/my-account/get-acct-code) angezeigt wird.
- Ersetze `https://example.com` durch die Adresse deiner veröffentlichten App.
- Ersetze „blog post page" durch die Seite, die Kommentare haben soll.

[inline-code-attrs-start title = 'Prompt für den Lovable-Projekt-Chat'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Use the fastcomments-react npm package to add a comment section at the bottom of each blog post page. Also add lodash, which is a peer dependency of fastcomments-react.

Create the component in src/components/Comments.tsx. It takes three props: urlId (string), url (string) and pageTitle (optional string). It renders FastCommentsCommentWidget from fastcomments-react with tenantId "demo" and passes the three props to it.

Load fastcomments-react only in the browser. Use React.lazy with a dynamic import, and render the widget only after the component has mounted. Do not import fastcomments-react at the top of any file.

On the blog post page, pass the ID of the post as urlId, the post title as pageTitle, and the full address of the post on https://example.com as url.

Do not create database tables or backend code for comments. FastComments stores the comments.
[inline-code-end]

Lovable fügt die Pakete zu den Abhängigkeiten des Projekts hinzu und schreibt die Komponente.

Falls das Projekt bereits einen von Lovable generierten Kommentarbereich enthält, bitte Lovable im Projekt-Chat, diesen zu entfernen, damit die Seite nicht zwei Kommentarbereiche anzeigt.