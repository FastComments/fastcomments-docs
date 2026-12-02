Aby umożliwić redaktorom włączanie i wyłączanie komentarzy dla poszczególnych wpisów, dodaj pole typu Boolean do typu zawartości i sprawdź je w frontendzie przed renderowaniem widżetu.

#### Dodanie pola do modelu zawartości

1. W aplikacji webowej Contentful przejdź do zakładki Content model i otwórz typ zawartości, na przykład Blog Post.
2. Kliknij Add field i wybierz Boolean.
3. Wpisz `Comments Enabled` jako nazwę i sprawdź, czy identyfikator pola to `commentsEnabled`.
4. Kliknij Add and configure. Opcjonalnie ustaw wartość domyślną w zakładce Default value. Contentful stosuje wartości domyślne do wpisów w momencie ich tworzenia.
5. Kliknij Confirm, a następnie Save, aby zapisać typ zawartości.

#### Sprawdzenie pola w frontendzie

Poniższa wersja strony Next.js renderuje widżet, chyba że pole `commentsEnabled` wpisu ma wartość `false`. Wpisy utworzone przed dodaniem pola, które nie mają dla niego wartości, wyświetlają komentarze.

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

Jeśli jesteś zalogowany do FastComments, powyższy fragment kodu zawiera Twój identyfikator tenant. W przeciwnym razie zastąp `demo` swoim identyfikatorem tenant.

Aby wyświetlać komentarze tylko na wpisach, dla których redaktor ustawił pole na `true`, użyj zamiast tego `post.fields.commentsEnabled === true`.

Ukrycie widżetu nie usuwa komentarzy wpisu. Gdy pole zostanie zmienione z powrotem, istniejący wątek zostanie ponownie wyświetlony, ponieważ nadal jest przechowywany pod identyfikatorem wpisu.

Aby umożliwić czytanie istniejących komentarzy, ale uniemożliwić dodawanie nowych, zachowaj widżet i przekaż `readonly={true}` do komponentu zamiast go ukrywać. Zobacz [Prevent New Replies & Disable Votes](/guide-customizations-and-configuration.html#readonly).