Abra o projeto no Lovable e envie a seguinte mensagem no chat do projeto. Antes de enviar, faça estas alterações:

- Substitua `demo` pelo seu tenant ID, que é exibido no [trecho de código na sua conta FastComments](https://fastcomments.com/auth/my-account/get-acct-code).
- Substitua `https://example.com` pelo endereço do seu app publicado.
- Substitua "página de postagem de blog" pela página que deve ter comentários.

[inline-code-attrs-start title = 'Prompt para o chat do projeto no Lovable'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Use the fastcomments-react npm package to add a comment section at the bottom of each blog post page. Also add lodash, which is a peer dependency of fastcomments-react.

Create the component in src/components/Comments.tsx. It takes three props: urlId (string), url (string) and pageTitle (optional string). It renders FastCommentsCommentWidget from fastcomments-react with tenantId "demo" and passes the three props to it.

Load fastcomments-react only in the browser. Use React.lazy with a dynamic import, and render the widget only after the component has mounted. Do not import fastcomments-react at the top of any file.

On the blog post page, pass the ID of the post as urlId, the post title as pageTitle, and the full address of the post on https://example.com as url.

Do not create database tables or backend code for comments. FastComments stores the comments.
[inline-code-end]

O Lovable adiciona os pacotes às dependências do projeto e escreve o componente.

Se o projeto já tiver uma seção de comentários gerada pelo Lovable, peça ao Lovable no chat do projeto para removê-la, para que a página não exiba duas seções de comentários.