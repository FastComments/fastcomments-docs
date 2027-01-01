Si los visitantes inician sesión en tu aplicación de Lovable, Secure SSO les permite comentar con su cuenta de la aplicación. El elemento `CommentWidget` también recibe entonces una prop `sso` que contiene datos firmados sobre el usuario. El formato está descrito en la [documentación de Secure SSO](/guide-customizations-and-configuration.html#sso-secure).

La firma es un hash HMAC-SHA256 creado con tu [secreto de API de FastComments](https://fastcomments.com/auth/my-account/api-secret). Debe crearse en código del servidor:

- Las aplicaciones de Lovable más recientes, que usan TanStack Start, ejecutan el código del servidor como funciones de servidor en la aplicación.
- Las aplicaciones más antiguas de React y Vite ejecutan el código del servidor como funciones edge.

No pongas el secreto de API en un componente, en ningún otro código que se ejecute en el navegador, ni en un mensaje del chat del proyecto. Agrégalo en Lovable en `More` → `Secrets`. No lo almacenes en una variable que comience con `VITE_`, porque Lovable incluye esos valores en el código del navegador.

Después de agregar el secreto con el nombre `FASTCOMMENTS_API_SECRET`, describe la funcionalidad en el chat del proyecto:

[inline-code-attrs-start title = 'Prompt para Secure SSO'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Add FastComments Secure SSO to the Comments component. Follow https://docs.fastcomments.com/guide-customizations-and-configuration.html#sso-secure

Create the SSO data in server code, for the user who is signed in on the server. Read the API secret from the project secret FASTCOMMENTS_API_SECRET. Return only userDataJSONBase64, verificationHash and timestamp to the browser. Never return the API secret.

Do not accept a user ID, email or name from the browser. Read them from the session on the server.

Pass the returned values to the comment widget in the sso prop. Create new SSO data each time the page is loaded, and do not store it.
[inline-code-end]

Revisa el código generado antes de publicar. El secreto de API debe leerse solo en código del servidor, y el usuario debe provenir de la sesión del lado del servidor. Una función que firme los detalles del usuario enviados por el navegador permitiría a un visitante comentar como otro usuario.