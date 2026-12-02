Dieser Schritt verwendet den Next.js App Router und die [FastComments Next.js-Bibliothek](/guide-lib-nextjs.html), `fastcomments-nextjs`, die Next.js 13 bis 16 mit React 18 oder 19 unterstützt. Installieren Sie die Bibliothek und den Sanity-Client in Ihrem Next.js-Projekt:

[inline-code-attrs-start title = 'Pakete installieren'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs @sanity/client
[inline-code-end]

#### Widget auf der Beitragsseite rendern

Die Seite ist eine Server Component. Sie fragt den Beitrag aus Sanity anhand des Slugs ab und übergibt die `_id` des Beitrags als `urlId` an das Kommentar-Widget. Erstellen Sie `app/posts/[slug]/page.tsx` und verwenden Sie den Client aus Schritt 1:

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

Wenn Sie bei FastComments angemeldet sind, enthält der obige Ausschnitt Ihre Tenant-ID. Ersetzen Sie andernfalls `demo` durch Ihre Tenant-ID.

Das Beispiel importiert den Client aus `sanity/client.ts` im Projektstammverzeichnis. Passen Sie den Importpfad an den Speicherort Ihrer Client-Datei an. Ersetzen Sie `https://example.com/posts/` durch die öffentliche URL Ihrer Beitragsseiten.

- `urlId` identifiziert den Kommentar-Thread. Er ist auf die `_id` des Beitrags gesetzt.
- `url` ist der Link zur Seite, den FastComments in Benachrichtigungen verwendet.
- `key` sorgt dafür, dass React ein neues Widget einbindet, wenn der Leser von einem Beitrag zum nächsten navigiert.
- Die `FastComments`-Komponente deklariert selbst `'use client'`, sodass sie aus einer Server Component ohne Wrapper gerendert werden kann.

In Next.js 14 und früher ist `params` ein einfaches Objekt statt eines Promise, und `await` darauf gibt dasselbe Objekt zurück.

#### EU-Konten

Wenn sich Ihr FastComments-Konto in der EU-Region befindet, fügen Sie der `FastComments`-Komponente `region="eu"` hinzu.