A página que exibe o registro deve importar o componente e passar os valores do registro para ele. Neste exemplo, a página carregou uma postagem de blog em uma variável chamada `post`:

[inline-code-attrs-start title = 'Comentários em uma Página de Postagem de Blog'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { Comments } from '@/components/Comments';

// In the page's JSX, after the post content:
<Comments
    urlId={String(post.id)}
    url={`https://example.com/posts/${post.slug}`}
    pageTitle={post.title}
/>
[inline-code-end]

O nome da variável, os nomes dos campos e o caminho dependem do seu projeto. Se o projeto não definir o alias de importação `@`, use um caminho relativo para o componente.

#### Valores

- `urlId` identifica o tópico de comentários. Use um valor que não mude, como o ID do banco de dados do registro. Se o slug for usado em vez disso, alterar o slug inicia um novo tópico. Veja [urlId](/guide-customizations-and-configuration.html#url-id).
- `url` é usado em e-mails de notificação e links de moderação. Use o endereço do aplicativo publicado, para que os links nos e-mails não apontem para a pré-visualização do Lovable.
- `pageTitle` é armazenado junto com o tópico para uso nas ferramentas de moderação.

Em uma página que não exibe um registro, use um valor fixo para `urlId`, como `urlId="about"`. Cada página que deve ter seu próprio tópico precisa de um valor diferente.

Quando um visitante navega de uma postagem para outra sem um recarregamento completo da página, a prop `urlId` muda e o widget carrega o tópico da nova postagem. Isso requer `fastcomments-react` 4.1.4 ou posterior. Para atualizar uma versão mais antiga, peça ao Lovable no chat do projeto para atualizar o `fastcomments-react` para a versão mais recente.

A pré-visualização e o aplicativo publicado usam os mesmos valores de `urlId`, então os comentários postados na pré-visualização também aparecem no aplicativo publicado.