Para permitir que editores ativem ou desativem comentários em entradas individuais, adicione um campo Boolean ao tipo de conteúdo e verifique-o no frontend antes de renderizar o widget.

#### Adicionar o Campo ao Modelo de Conteúdo

1. No app web do Contentful, vá para a aba Content model e abra o tipo de conteúdo, por exemplo Blog Post.
2. Clique em Add field e selecione Boolean.
3. Insira `Comments Enabled` como o nome e verifique se o ID do campo é `commentsEnabled`.
4. Clique em Add and configure. Opcionalmente, defina um valor padrão na aba Default value. O Contentful aplica valores padrão às entradas quando elas são criadas.
5. Clique em Confirm e, em seguida, clique em Save para salvar o tipo de conteúdo.

#### Verificar o Campo no Frontend

A seguinte versão da página Next.js renderiza o widget, a menos que o campo `commentsEnabled` da entrada seja `false`. Entradas criadas antes de o campo existir, e que não têm valor para ele, exibem comentários.

[inline-code-attrs-start title = 'app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { getPostBySlug } from '@/lib/contentful';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const post = await getPostBySlug(slug);

    if (!post) {
        notFound();
    }

    const showComments = post.fields.commentsEnabled !== false;

    return (
        <article>
            <h1>{post.fields.title}</h1>
            {showComments && (
                <FastComments
                    key={post.sys.id}
                    tenantId="demo"
                    urlId={post.sys.id}
                />
            )}
        </article>
    );
}
[inline-code-end]

Se você estiver logado no FastComments, o trecho acima contém seu tenant ID. Caso contrário, substitua `demo` pelo seu tenant ID.

Para exibir comentários apenas nas entradas em que um editor definiu o campo como `true`, use `post.fields.commentsEnabled === true` em vez disso.

Ocultar o widget não exclui os comentários da entrada. Quando o campo for alterado de volta, a thread existente será exibida novamente porque ainda está armazenada sob o ID da entrada.

Para permitir a leitura de comentários existentes enquanto impede novos, mantenha o widget e passe `readonly={true}` para o componente em vez de ocultá-lo. Veja [Prevent New Replies & Disable Votes](/guide-customizations-and-configuration.html#readonly).