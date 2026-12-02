Este passo usa o Next.js App Router e a [biblioteca FastComments para Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, que suporta Next.js 13 a 16 com React 18 ou 19. Instale a biblioteca no projeto Next.js:

[inline-code-attrs-start title = 'Instalar a Biblioteca FastComments para Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

#### Renderizar o Widget na Página do Artigo

A página é um Server Component. Ela busca o artigo no Strapi pelo slug e passa o `documentId` do artigo para o widget de comentários como `urlId`. Crie `app/articles/[slug]/page.tsx`:

[inline-code-attrs-start title = 'app/articles/[slug]/page.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';

async function getArticle(slug: string) {
    const res = await fetch(
        `${process.env.STRAPI_URL}/api/articles?filters[slug][$eq]=${encodeURIComponent(slug)}`,
        { headers: { Authorization: `Bearer ${process.env.STRAPI_API_TOKEN}` } }
    );
    if (!res.ok) {
        throw new Error(`Strapi request failed with status ${res.status}`);
    }
    const json = await res.json();
    return json.data[0];
}

export default async function ArticlePage({ params }: { params: Promise<{ slug: string }> }) {
    const { slug } = await params;
    const article = await getArticle(slug);
    if (!article) {
        notFound();
    }

    return (
        <article>
            <h1>{article.title}</h1>
            <FastComments
                key={article.documentId}
                tenantId="demo"
                urlId={article.documentId}
                url={`https://example.com/articles/${slug}`}
            />
        </article>
    );
}
[inline-code-end]

Se você estiver logado no FastComments, o trecho acima contém o seu tenant ID. Caso contrário, substitua `demo` pelo seu tenant ID.

Defina `STRAPI_URL` e `STRAPI_API_TOKEN` no ambiente do aplicativo Next.js, por exemplo em `.env.local`. Se a função Public tiver a permissão `find`, remova a opção `headers`. Substitua `https://example.com/articles/` pela URL pública das suas páginas de artigos.

- `urlId` identifica a thread de comentários. Ele é definido como o `documentId` do artigo.
- `url` é o link para a página que o FastComments usa nas notificações.
- `key` faz o React montar um novo widget quando o leitor navega de um artigo para outro.
- O componente `FastComments` declara `'use client'` por si só, então ele pode ser renderizado a partir de um Server Component sem um wrapper.

No Next.js 14 e anteriores, `params` é um objeto simples em vez de uma Promise, e o `await` nele retorna o mesmo objeto.

#### Contas da UE

Se a sua conta do FastComments estiver na região da UE, adicione `region="eu"` ao componente `FastComments`.