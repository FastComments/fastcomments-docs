Este exemplo usa o Next.js App Router e a [biblioteca FastComments para Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, que suporta Next.js 13 a 16 com React 18 ou 19.

[inline-code-attrs-start title = 'Instale a Biblioteca FastComments para Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

A página abaixo é um server component para a rota `/blog/[slug]`. Ela assume que as publicações do blog são stories em uma pasta com o slug `blog`, então o slug completo de um post é `blog/<slug>`. Ela renderiza o conteúdo do story com `StoryblokBlock` e depois o widget de comentários, com o UUID do story como `urlId`:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { apiClient, StoryblokBlock } from '@/lib/storyblok';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const { data, error } = await apiClient.stories.get(`blog/${slug}`, {
        query: { version: 'published' },
    });

    if (error?.response.status === 404) {
        notFound();
    }
    if (error) {
        throw error;
    }

    const story = data.story;

    return (
        <>
            <StoryblokBlock block={story.content} />
            <FastComments
                key={story.uuid}
                tenantId="demo"
                urlId={story.uuid}
            />
        </>
    );
}
[inline-code-end]

Se você estiver logado no FastComments, o trecho acima contém o seu tenant ID. Caso contrário, substitua `demo` pelo seu tenant ID.

Notas sobre o exemplo:

- O componente `FastComments` declara `'use client'` por si mesmo, então pode ser renderizado a partir de um server component sem um wrapper.
- O cliente da API do Storyblok roda apenas no servidor nesta página, então o token de acesso não é enviado ao navegador e `STORYBLOK_DELIVERY_API_TOKEN` não precisa do prefixo `NEXT_PUBLIC_`.
- A prop `key` faz o React montar um novo widget quando o leitor navega de um story para outro.
- `params` é uma promise no Next.js 15 e posteriores. No Next.js 13 e 14 é um objeto simples, e `await` sobre ele retorna o mesmo objeto.
- Para contas na região da UE, adicione `region="eu"` ao componente `FastComments`. Essa configuração é independente da região do espaço do Storyblok.

O widget de comentários usa a URL da página atual como o link para os e-mails de notificação e a página de moderação. Para vincular os comentários a uma URL diferente, passe uma prop `url`. Veja [Como os Comentários são Vinculados a Páginas e Artigos](/guide-customizations-and-configuration.html#url-id).

Para aplicações React que não usam Next.js, a [biblioteca React](/guide-lib-react.html) fornece o componente `FastCommentsCommentWidget`, que recebe as mesmas props `tenantId` e `urlId`.

Para permitir que os editores escolham quais stories têm comentários e onde o widget aparece no story, renderize o widget a partir de um bloco, conforme descrito em [Adicionar um Bloco FastComments para Editores](#storyblok-fastcomments-block).