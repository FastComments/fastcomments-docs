W tym przykładzie użyto Next.js App Router oraz [biblioteki FastComments Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, która obsługuje Next.js 13 do 16 z React 18 lub 19.

[inline-code-attrs-start title = 'Zainstaluj bibliotekę FastComments Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

Poniższa strona to komponent serwerowy dla trasy `/blog/[slug]`. Zakłada, że wpisy blogowe to historie w folderze o slugu `blog`, więc pełny slug wpisu to `blog/<slug>`. Renderuje treść historii za pomocą `StoryblokBlock`, a następnie widżet komentarzy, z UUID historii jako `urlId`:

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

Jeśli jesteś zalogowany do FastComments, powyższy fragment zawiera Twój identyfikator tenant. W przeciwnym razie zastąp `demo` swoim identyfikatorem tenant.

Uwagi do przykładu:

- Komponent `FastComments` sam deklaruje `'use client'`, więc może być renderowany z komponentu serwerowego bez wrappera.
- Klient API Storyblok działa tylko na serwerze na tej stronie, więc token dostępu nie jest wysyłany do przeglądarki i `STORYBLOK_DELIVERY_API_TOKEN` nie wymaga prefiksu `NEXT_PUBLIC_`.
- Prop `key` powoduje, że React montuje nowy widżet, gdy czytelnik przechodzi z jednej historii do innej.
- `params` jest obietnicą (promise) w Next.js 15 i nowszych. W Next.js 13 i 14 jest to zwykły obiekt, a `await` na nim zwraca ten sam obiekt.
- W przypadku kont w regionie UE dodaj `region="eu"` do komponentu `FastComments`. To ustawienie jest niezależne od regionu przestrzeni Storyblok.

Widżet komentarzy używa bieżącego adresu URL strony jako linku w e-mailach powiadomień oraz na stronie moderacji. Aby powiązać komentarze z innym adresem URL, przekaż prop `url`. Zobacz [Jak komentarze są powiązane ze stronami i artykułami](/guide-customizations-and-configuration.html#url-id).

W przypadku aplikacji React, które nie używają Next.js, [biblioteka React](/guide-lib-react.html) udostępnia komponent `FastCommentsCommentWidget`, który przyjmuje te same propsy `tenantId` i `urlId`.

Aby umożliwić redaktorom wybór, które historie mają komentarze i gdzie widżet pojawia się w historii, renderuj widżet z bloku, jak opisano w [Dodaj blok FastComments dla redaktorów](#storyblok-fastcomments-block).