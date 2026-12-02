W tym przykładzie użyto Next.js App Router oraz [biblioteki FastComments dla Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, która obsługuje Next.js 13 do 16 z React 18 lub 19.

[inline-code-attrs-start title = 'Instalacja biblioteki FastComments dla Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

Poniższa strona to komponent serwerowy dla trasy `/blog/[slug]`. Pobiera ona wpis za pomocą funkcji `getPostBySlug` z poprzedniego kroku i renderuje widżet komentarzy z identyfikatorem wpisu jako `urlId`:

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

Jeśli jesteś zalogowany do FastComments, powyższy fragment zawiera Twój identyfikator najemcy (tenant ID). W przeciwnym razie zastąp `demo` swoim identyfikatorem najemcy.

Uwagi do przykładu:

- Komponent `FastComments` sam deklaruje `'use client'`, więc może być renderowany z komponentu serwerowego bez wrappera.
- Klient Contentful działa na serwerze tylko na tej stronie, więc token dostępu nie jest wysyłany do przeglądarki, a zmienne środowiskowe nie wymagają prefiksu `NEXT_PUBLIC_`.
- Prop `key` powoduje, że React montuje nowy widżet, gdy czytelnik przechodzi z jednego wpisu do innego.
- `params` jest obietnicą (promise) w Next.js 15 i nowszych. W Next.js 13 i 14 jest to zwykły obiekt, a `await` na nim zwraca ten sam obiekt.
- W przypadku kont w regionie UE dodaj `region="eu"` do komponentu.

Widżet komentarzy używa bieżącego adresu URL strony jako linku w e-mailach z powiadomieniami oraz na stronie moderacji. Aby powiązać komentarze z innym adresem URL, przekaż prop `url`. Zobacz [Jak komentarze są powiązane ze stronami i artykułami](/guide-customizations-and-configuration.html#url-id).

W przypadku aplikacji React, które nie używają Next.js, [biblioteka React](/guide-lib-react.html) udostępnia komponent `FastCommentsCommentWidget`, który przyjmuje te same propsy `tenantId` i `urlId`.