Este passo usa o Next.js App Router e a [biblioteca FastComments para Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, que suporta Next.js 13 a 16 com React 18 ou 19. Instale a biblioteca e o cliente Sanity no projeto Next.js:

[inline-code-attrs-start title = 'Instalar Pacotes'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs @sanity/client
[inline-code-end]

#### Renderizar o Widget na Página do Post

A página é um Server Component. Ela consulta o post no Sanity pelo slug e passa o `_id` do post para o widget de comentários como `urlId`. Crie `app/posts/[slug]/page.tsx`, usando o cliente do Passo 1:

[inline-code-attrs-start title = 'app/posts/[slug]/page.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { client } from '../../../sanity/client';

const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title}';

export default async function PostPage({ params }: { params: Promise<{ slug: string }> }) {
    const { slug } = await params;
    const post = await client.fetch(POST_QUERY, { slug });
    if (!post) {
        notFound();
    }

    return (
        <article>
            <h1>{post.title}</h1>
            <FastComments
                key={post._id}
                tenantId="demo"
                urlId={post._id}
                url={`https://example.com/posts/${slug}`}
            />
        </article>
    );
}
[inline-code-end]

Se você estiver logado no FastComments, o trecho acima contém seu tenant ID. Caso contrário, substitua `demo` pelo seu tenant ID.

O exemplo importa o cliente de `sanity/client.ts` na raiz do projeto. Ajuste o caminho de importação para a localização do seu arquivo de cliente. Substitua `https://example.com/posts/` pela URL pública das suas páginas de post.

- `urlId` identifica o tópico de comentários. Ele é definido como o `_id` do post.
- `url` é o link para a página que o FastComments usa nas notificações.
- `key` faz o React montar um novo widget quando o leitor navega de um post para outro.
- O componente `FastComments` declara `'use client'` por si mesmo, então ele pode ser renderizado a partir de um Server Component sem um wrapper.

No Next.js 14 e anteriores, `params` é um objeto simples em vez de uma Promise, e o `await` sobre ele retorna o mesmo objeto.

#### Contas da UE

Se sua conta FastComments estiver na região da UE, adicione `region="eu"` ao componente `FastComments`.