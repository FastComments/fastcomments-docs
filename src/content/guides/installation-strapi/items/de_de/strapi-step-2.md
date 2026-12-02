Dieser Schritt verwendet den Next.js App Router und die [FastComments Next.js-Bibliothek](/guide-lib-nextjs.html), `fastcomments-nextjs`, die Next.js 13 bis 16 mit React 18 oder 19 unterstützt. Installieren Sie die Bibliothek in Ihrem Next.js-Projekt:

[inline-code-attrs-start title = 'FastComments Next.js-Bibliothek installieren'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

#### Widget auf der Eintragsseite rendern

Die Seite ist eine Server Component. Sie ruft den Eintrag von Strapi per Slug ab und übergibt die `documentId` des Eintrags als `urlId` an das Kommentar-Widget. Erstellen Sie `app/articles/[slug]/page.tsx`:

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

Wenn Sie bei FastComments angemeldet sind, enthält der obige Ausschnitt Ihre Tenant-ID. Ersetzen Sie andernfalls `demo` durch Ihre Tenant-ID.

Setzen Sie `STRAPI_URL` und `STRAPI_API_TOKEN` in der Umgebung der Next.js-App, zum Beispiel in `.env.local`. Wenn die Rolle „Public" die `find`-Berechtigung hat, entfernen Sie die `headers`-Option. Ersetzen Sie `https://example.com/articles/` durch die öffentliche URL Ihrer Artikelseiten.

- `urlId` identifiziert den Kommentar-Thread. Er wird auf die `documentId` des Eintrags gesetzt.
- `url` ist der Link zur Seite, den FastComments in Benachrichtigungen verwendet.
- `key` sorgt dafür, dass React ein neues Widget einbindet, wenn der Leser von einem Eintrag zu einem anderen navigiert.
- Die `FastComments`-Komponente deklariert selbst `'use client'`, sodass sie aus einer Server Component ohne Wrapper gerendert werden kann.

In Next.js 14 und früher ist `params` ein einfaches Objekt statt eines Promise, und `await` darauf gibt dasselbe Objekt zurück.

#### EU-Konten

Wenn sich Ihr FastComments-Konto in der EU-Region befindet, fügen Sie der `FastComments`-Komponente `region="eu"` hinzu.