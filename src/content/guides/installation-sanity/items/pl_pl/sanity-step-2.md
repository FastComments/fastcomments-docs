Ten krok wykorzystuje Next.js App Router oraz [bibliotekę FastComments Next.js](/guide-lib-nextjs.html), `fastcomments-nextjs`, która obsługuje Next.js 13 do 16 z React 18 lub 19. Zainstaluj bibliotekę oraz klienta Sanity w projekcie Next.js:

[inline-code-attrs-start title = 'Instalacja pakietów'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs @sanity/client
[inline-code-end]

#### Renderowanie widżetu na stronie posta

Strona jest Server Componentem. Pobiera post z Sanity po slug i przekazuje `_id` posta do widżetu komentarzy jako `urlId`. Utwórz `app/posts/[slug]/page.tsx`, używając klienta z Kroku 1:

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

Jeśli jesteś zalogowany do FastComments, powyższy fragment zawiera Twój identyfikator tenant. W przeciwnym razie zastąp `demo` swoim identyfikatorem tenant.

Przykład importuje klienta z `sanity/client.ts` w katalogu głównym projektu. Dostosuj ścieżkę importu do lokalizacji pliku klienta. Zastąp `https://example.com/posts/` publicznym adresem URL swoich stron postów.

- `urlId` identyfikuje wątek komentarzy. Jest ustawiany na `_id` posta.
- `url` to link do strony, którego FastComments używa w powiadomieniach.
- `key` powoduje, że React montuje nowy widżet, gdy czytelnik przechodzi z jednego posta do innego.
- Komponent `FastComments` sam deklaruje `'use client'`, więc może być renderowany z Server Componentu bez wrappera.

W Next.js 14 i wcześniejszych `params` jest zwykłym obiektem zamiast Promise, a `await` na nim zwraca ten sam obiekt.

#### Konta w regionie UE

Jeśli Twoje konto FastComments znajduje się w regionie UE, dodaj `region="eu"` do komponentu `FastComments`.