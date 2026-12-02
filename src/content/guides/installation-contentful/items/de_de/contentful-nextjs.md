Dieses Beispiel verwendet den Next.js App Router und die [FastComments Next.js-Bibliothek](/guide-lib-nextjs.html), `fastcomments-nextjs`, die Next.js 13 bis 16 mit React 18 oder 19 unterstützt.

[inline-code-attrs-start title = 'FastComments Next.js-Bibliothek installieren'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

Die folgende Seite ist eine Server-Komponente für die Route `/blog/[slug]`. Sie ruft den Eintrag mit der Funktion `getPostBySlug` aus dem vorherigen Schritt ab und rendert das Kommentar-Widget mit der Eintrags-ID als `urlId`:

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

Wenn Sie bei FastComments angemeldet sind, enthält der obige Ausschnitt Ihre Tenant-ID. Ersetzen Sie andernfalls `demo` durch Ihre Tenant-ID.

Hinweise zum Beispiel:

- Die `FastComments`-Komponente deklariert `'use client'` selbst, sodass sie aus einer Server-Komponente ohne Wrapper gerendert werden kann.
- Der Contentful-Client läuft auf dieser Seite nur auf dem Server, sodass das Access Token nicht an den Browser gesendet wird und die Umgebungsvariablen das Präfix `NEXT_PUBLIC_` nicht benötigen.
- Die `key`-Prop sorgt dafür, dass React ein neues Widget mountet, wenn der Leser von einem Eintrag zu einem anderen navigiert.
- `params` ist ein Promise in Next.js 15 und höher. In Next.js 13 und 14 ist es ein einfaches Objekt, und `await` darauf gibt dasselbe Objekt zurück.
- Für Konten in der EU-Region fügen Sie der Komponente `region="eu"` hinzu.

Das Kommentar-Widget verwendet die aktuelle Seiten-URL als Link für Benachrichtigungs-E-Mails und die Moderationsseite. Um Kommentare mit einer anderen URL zu verknüpfen, übergeben Sie eine `url`-Prop. Siehe [Wie Kommentare mit Seiten und Artikeln verknüpft sind](/guide-customizations-and-configuration.html#url-id).

Für React-Anwendungen, die Next.js nicht verwenden, bietet die [React-Bibliothek](/guide-lib-react.html) die Komponente `FastCommentsCommentWidget`, die dieselben Props `tenantId` und `urlId` entgegennimmt.