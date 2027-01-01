Abre el proyecto en Lovable y envía el siguiente mensaje en el chat del proyecto. Antes de enviarlo, haz estos cambios:

- Reemplaza `demo` con tu ID de tenant, que se muestra en el [fragmento de código de tu cuenta de FastComments](https://fastcomments.com/auth/my-account/get-acct-code).
- Reemplaza `https://example.com` con la dirección de tu aplicación publicada.
- Reemplaza "blog post page" con la página que debe tener comentarios.

[inline-code-attrs-start title = 'Prompt para el chat del proyecto de Lovable'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Use the fastcomments-react npm package to add a comment section at the bottom of each blog post page. Also add lodash, which is a peer dependency of fastcomments-react.

Create the component in src/components/Comments.tsx. It takes three props: urlId (string), url (string) and pageTitle (optional string). It renders FastCommentsCommentWidget from fastcomments-react with tenantId "demo" and passes the three props to it.

Load fastcomments-react only in the browser. Use React.lazy with a dynamic import, and render the widget only after the component has mounted. Do not import fastcomments-react at the top of any file.

On the blog post page, pass the ID of the post as urlId, the post title as pageTitle, and the full address of the post on https://example.com as url.

Do not create database tables or backend code for comments. FastComments stores the comments.
[inline-code-end]

Lovable añade los paquetes a las dependencias del proyecto y escribe el componente.

Si el proyecto ya tiene una sección de comentarios generada por Lovable, pídele a Lovable en el chat del proyecto que la elimine, para que la página no muestre dos secciones de comentarios.