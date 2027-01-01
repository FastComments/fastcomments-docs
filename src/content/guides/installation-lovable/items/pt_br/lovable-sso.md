Se os visitantes fizerem login no seu app Lovable, o Secure SSO permite que eles comentem com a conta do app. O elemento `CommentWidget` então também recebe uma prop `sso` que contém dados assinados sobre o usuário. O formato é descrito na [documentação do Secure SSO](/guide-customizations-and-configuration.html#sso-secure).

A assinatura é um hash HMAC-SHA256 criado com o seu [segredo de API do FastComments](https://fastcomments.com/auth/my-account/api-secret). Ele deve ser criado em código no servidor:

- Apps Lovable mais recentes, que usam TanStack Start, executam código no servidor como server functions no app.
- Apps React e Vite mais antigos executam código no servidor como edge functions.

Não coloque o segredo de API em um componente, em qualquer outro código que execute no navegador, ou em uma mensagem no chat do projeto. Adicione-o no Lovable em `More` → `Secrets`. Não armazene-o em uma variável que comece com `VITE_`, porque o Lovable inclui esses valores no código do navegador.

Depois de adicionar o segredo com o nome `FASTCOMMENTS_API_SECRET`, descreva a funcionalidade no chat do projeto:

[inline-code-attrs-start title = 'Prompt para Secure SSO'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Add FastComments Secure SSO to the Comments component. Follow https://docs.fastcomments.com/guide-customizations-and-configuration.html#sso-secure

Create the SSO data in server code, for the user who is signed in on the server. Read the API secret from the project secret FASTCOMMENTS_API_SECRET. Return only userDataJSONBase64, verificationHash and timestamp to the browser. Never return the API secret.

Do not accept a user ID, email or name from the browser. Read them from the session on the server.

Pass the returned values to the comment widget in the sso prop. Create new SSO data each time the page is loaded, and do not store it.
[inline-code-end]

Revise o código gerado antes de publicar. O segredo de API deve ser lido apenas em código no servidor, e o usuário deve vir da sessão do lado do servidor. Uma função que assina detalhes do usuário enviados pelo navegador permitiria que um visitante comentasse como outro usuário.