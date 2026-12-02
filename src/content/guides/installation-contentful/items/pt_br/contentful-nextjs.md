Este exemplo usa o Next.js App Router e a [biblioteca FastComments para Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, que suporta Next.js 13 a 16 com React 18 ou 19.

[inline-code-attrs-start title = 'Instalar a Biblioteca FastComments para Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

A página abaixo é um server component para a rota `/blog/[slug]`. Ela busca a entrada com a função `getPostBySlug` do passo anterior e renderiza o widget de comentários com o ID da entrada como `urlId`:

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

    return (
        <article>
            <h1>{post.fields.title}</h1>
            <FastComments
                key={post.sys.id}
                tenantId="demo"
                urlId={post.sys.id}
            />
        </article>
    );
}
[inline-code-end]

Se você estiver logado no FastComments, o trecho acima contém o seu tenant ID. Caso contrário, substitua `demo` pelo seu tenant ID.

Observações sobre o exemplo:

- O componente `FastComments` declara `'use client'` por si só, então ele pode ser renderizado a partir de um server component sem um wrapper.
- O cliente do Contentful roda apenas no servidor nesta página, então o token de acesso não é enviado ao navegador e as variáveis de ambiente não precisam do prefixo `NEXT_PUBLIC_`.
- A prop `key` faz o React montar um novo widget quando o leitor navega de uma entrada para outra.
- `params` é uma promise no Next.js 15 e posteriores. No Next.js 13 e 14 é um objeto simples, e o `await` sobre ele retorna o mesmo objeto.
- Para contas na região da UE, adicione `region="eu"` ao componente.

O widget de comentários usa a URL da página atual como link para os e-mails de notificação e a página de moderação. Para vincular os comentários a uma URL diferente, passe uma prop `url`. Veja [Como os Comentários são Vinculados a Páginas e Artigos](/guide-customizations-and-configuration.html#url-id).

Para aplicações React que não usam Next.js, a [biblioteca React](/guide-lib-react.html) fornece o componente `FastCommentsCommentWidget`, que recebe as mesmas props `tenantId` e `urlId`.