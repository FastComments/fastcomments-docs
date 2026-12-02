Ein boolesches Feld am Dokumenttyp ermöglicht es Redakteuren, Kommentare für einzelne Dokumente zu deaktivieren. Das Frontend liest das Feld und rendert das Widget nur, wenn Kommentare aktiviert sind.

#### Feld zum Schema hinzufügen

Fügen Sie ein `commentsEnabled`-Feld zum Schema des Dokumenttyps in Ihrem Studio-Projekt hinzu:

[inline-code-attrs-start title = 'schemaTypes/post.ts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { defineField, defineType } from 'sanity';

export const post = defineType({
    name: 'post',
    title: 'Post',
    type: 'document',
    fields: [
        // bestehende Felder wie title und slug
        defineField({
            name: 'commentsEnabled',
            title: 'Comments enabled',
            type: 'boolean',
            initialValue: true
        })
    ]
});
[inline-code-end]

`initialValue` setzt das Feld auf `true` für Dokumente, die in Studio nach dem Hinzufügen des Felds erstellt werden. Bestehende Dokumente enthalten den Schlüssel `commentsEnabled` erst, wenn ein Redakteur das Feld setzt, und GROQ gibt für den fehlenden Schlüssel `null` zurück.

#### Feld im Frontend prüfen

Fügen Sie das Feld zur GROQ-Projektion hinzu:

[inline-code-attrs-start title = 'GROQ Query'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title, commentsEnabled}';
[inline-code-end]

Rendern Sie in der Next.js-Seite aus Schritt 2 die `FastComments`-Komponente nur, wenn das Feld nicht `false` ist:

[inline-code-attrs-start title = 'Bedingtes Rendering'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{post.commentsEnabled !== false && (
    <FastComments
        key={post._id}
        tenantId="demo"
        urlId={post._id}
        url={`https://example.com/posts/${slug}`}
    />
)}
[inline-code-end]

Wenn Sie bei FastComments angemeldet sind, enthält der obige Ausschnitt Ihre Tenant-ID. Ersetzen Sie andernfalls `demo` durch Ihre Tenant-ID.

Die Prüfung verwendet `!== false`, damit Dokumente ohne Wert für das Feld weiterhin Kommentare anzeigen. Um stattdessen Kommentare auf Dokumenten ohne Wert zu verbergen, verwenden Sie `post.commentsEnabled === true`.

Das Ausblenden des Widgets löscht nicht die vorhandenen Kommentare des Dokuments. Sie werden wieder angezeigt, wenn das Feld zurück auf `true` gesetzt wird.