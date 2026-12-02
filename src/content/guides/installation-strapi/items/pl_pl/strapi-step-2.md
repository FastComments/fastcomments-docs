Ten krok korzysta z Next.js App Router oraz [biblioteki FastComments Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, która obsługuje Next.js 13 do 16 z React 18 lub 19. Zainstaluj bibliotekę w projekcie Next.js:

[inline-code-attrs-start title = 'Instalacja biblioteki FastComments Next.js'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

#### Renderowanie widżetu na stronie wpisu

Strona jest Server Componentem. Pobiera wpis ze Strapi po slug i przekazuje `documentId` wpisu do widżetu komentarzy jako `urlId`. Utwórz `app/articles/[slug]/page.tsx`:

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

Jeśli jesteś zalogowany do FastComments, powyższy fragment zawiera Twój identyfikator tenant. W przeciwnym razie zastąp `demo` swoim identyfikatorem tenant.

Ustaw `STRAPI_URL` i `STRAPI_API_TOKEN` w środowisku aplikacji Next.js, na przykład w `.env.local`. Jeśli rola Public ma uprawnienie `find`, usuń opcję `headers`. Zastąp `https://example.com/articles/` publicznym adresem URL stron Twoich artykułów.

- `urlId` identyfikuje wątek komentarzy. Jest ustawiany na `documentId` wpisu.
- `url` to link do strony, którego FastComments używa w powiadomieniach.
- `key` powoduje, że React montuje nowy widżet, gdy czytelnik przechodzi z jednego wpisu do innego.
- Komponent `FastComments` sam deklaruje `'use client'`, więc może być renderowany z Server Componentu bez wrappera.

W Next.js 14 i wcześniejszych `params` jest zwykłym obiektem zamiast Promise, a `await` na nim zwraca ten sam obiekt.

#### Konta w regionie UE

Jeśli Twoje konto FastComments znajduje się w regionie UE, dodaj `region="eu"` do komponentu `FastComments`.