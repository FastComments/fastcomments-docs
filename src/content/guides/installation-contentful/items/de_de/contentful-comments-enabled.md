Damit Redakteure Kommentare für einzelne Einträge ein- oder ausschalten können, fügen Sie dem Content-Type ein Boolean-Feld hinzu und prüfen Sie es im Frontend, bevor das Widget gerendert wird.

#### Feld zum Content-Modell hinzufügen

1. Gehen Sie in der Contentful-Web-App zum Tab Content model und öffnen Sie den Content-Type, z. B. Blog Post.
2. Klicken Sie auf Add field und wählen Sie Boolean.
3. Geben Sie `Comments Enabled` als Namen ein und prüfen Sie, dass die Feld-ID `commentsEnabled` lautet.
4. Klicken Sie auf Add and configure. Optional können Sie im Tab Default value einen Standardwert festlegen. Contentful wendet Standardwerte auf Einträge an, wenn diese erstellt werden.
5. Klicken Sie auf Confirm und dann auf Save, um den Content-Type zu speichern.

#### Feld im Frontend prüfen

Die folgende Version der Next.js-Seite rendert das Widget, es sei denn, das Feld `commentsEnabled` des Eintrags ist `false`. Einträge, die vor der Existenz des Feldes erstellt wurden und keinen Wert dafür haben, zeigen Kommentare an.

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

Wenn Sie bei FastComments angemeldet sind, enthält der obige Ausschnitt Ihre Tenant-ID. Ersetzen Sie andernfalls `demo` durch Ihre Tenant-ID.

Um Kommentare nur auf Einträgen anzuzeigen, bei denen ein Redakteur das Feld auf `true` gesetzt hat, verwenden Sie stattdessen `post.fields.commentsEnabled === true`.

Das Ausblenden des Widgets löscht die Kommentare des Eintrags nicht. Wenn das Feld zurückgeändert wird, wird der bestehende Thread wieder angezeigt, da er weiterhin unter der Eintrags-ID gespeichert ist.

Um das Lesen bestehender Kommentare zu ermöglichen und gleichzeitig neue zu verhindern, behalten Sie das Widget bei und übergeben Sie stattdessen `readonly={true}` an die Komponente, anstatt es auszublenden. Siehe [Neue Antworten verhindern & Abstimmungen deaktivieren](/guide-customizations-and-configuration.html#readonly).