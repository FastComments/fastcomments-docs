Si les visiteurs se connectent à votre application Lovable, Secure SSO leur permet de commenter avec leur compte d'application. L'élément `CommentWidget` reçoit alors également une prop `sso` contenant des données signées sur l'utilisateur. Le format est décrit dans la [documentation Secure SSO](/guide-customizations-and-configuration.html#sso-secure).

La signature est un hachage HMAC-SHA256 créé avec votre [secret API FastComments](https://fastcomments.com/auth/my-account/api-secret). Elle doit être créée dans du code serveur :

- Les applications Lovable récentes, qui utilisent TanStack Start, exécutent le code serveur sous forme de fonctions serveur dans l'application.
- Les applications React et Vite plus anciennes exécutent le code serveur sous forme de fonctions edge.

Ne placez pas le secret API dans un composant, dans tout autre code exécuté dans le navigateur, ou dans un message du chat du projet. Ajoutez-le dans Lovable sous `More` → `Secrets`. Ne le stockez pas dans une variable commençant par `VITE_`, car Lovable inclut ces valeurs dans le code du navigateur.

Après avoir ajouté le secret avec le nom `FASTCOMMENTS_API_SECRET`, décrivez la fonctionnalité dans le chat du projet :

[inline-code-attrs-start title = 'Prompt pour Secure SSO'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Add FastComments Secure SSO to the Comments component. Follow https://docs.fastcomments.com/guide-customizations-and-configuration.html#sso-secure

Create the SSO data in server code, for the user who is signed in on the server. Read the API secret from the project secret FASTCOMMENTS_API_SECRET. Return only userDataJSONBase64, verificationHash and timestamp to the browser. Never return the API secret.

Do not accept a user ID, email or name from the browser. Read them from the session on the server.

Pass the returned values to the comment widget in the sso prop. Create new SSO data each time the page is loaded, and do not store it.
[inline-code-end]

Vérifiez le code généré avant de publier. Le secret API ne doit être lu que dans le code serveur, et l'utilisateur doit provenir de la session côté serveur. Une fonction qui signerait des détails utilisateur envoyés par le navigateur permettrait à un visiteur de commenter sous l'identité d'un autre utilisateur.