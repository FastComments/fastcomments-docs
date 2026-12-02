Jedes Sanity-Dokument hat eine `_id`, und die ID kann nach der Erstellung des Dokuments nicht mehr geändert werden. Die Verwendung der `_id` als FastComments-Thread-ID sorgt dafür, dass Kommentare am Dokument hängen bleiben, wenn sich dessen Slug, Titel oder URL ändert.

Das Frontend lädt ein Dokument normalerweise über seinen Slug. Die Beispiele in dieser Anleitung verwenden einen Dokumenttyp namens `post` mit einem `slug`-Feld. Ersetzen Sie diese durch die Namen Ihres eigenen Dokumenttyps und Feldes.

Erstellen Sie einen Client mit `@sanity/client`, zum Beispiel in `sanity/client.ts`. Ersetzen Sie die Projekt-ID und das Dataset durch die Werte Ihres Sanity-Projekts:

[inline-code-attrs-start title = 'sanity/client.ts'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createClient } from '@sanity/client';

export const client = createClient({
    projectId: 'your-project-id',
    dataset: 'production',
    useCdn: true,
    apiVersion: '2025-02-19'
});
[inline-code-end]

Fragen Sie das Dokument über den Slug ab und wählen Sie dessen `_id` mit GROQ aus:

[inline-code-attrs-start title = 'Beitrag nach Slug abrufen'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const post = await client.fetch(
    '*[_type == "post" && slug.current == $slug][0]{_id, title}',
    { slug: 'hello-world' }
);
// post._id is the thread ID, for example "ecfef291-60f0-4609-bbfc-263d11a48c43"
[inline-code-end]

#### Entwürfe und die veröffentlichte `_id`

Sanity speichert einen unveröffentlichten Entwurf als separates Dokument, dessen ID die veröffentlichte ID mit dem Präfix `drafts.` ist, zum Beispiel `drafts.ecfef291-60f0-4609-bbfc-263d11a48c43`. Die `_id` des veröffentlichten Dokuments hat kein Präfix. Das Frontend muss die veröffentlichte `_id` verwenden, damit der Entwurf und die veröffentlichte Seite denselben Thread anzeigen.

- Mit API-Version `2025-02-19` und später verwenden Abfragen standardmäßig die `published`-Perspektive und geben nur veröffentlichte Dokumente zurück, sodass `_id` kein Präfix hat.
- Mit der `drafts`-Perspektive, die für Vorschauen verwendet wird, ist `_id` die veröffentlichte ID und die Entwurfs-ID befindet sich in `_originalId`.
- Mit der `raw`-Perspektive, die für API-Versionen vor `2025-02-19` der Standard ist, kann eine authentifizierte Abfrage Entwürfe zusammen mit veröffentlichten Dokumenten zurückgeben. Setzen Sie `perspective: 'published'` in `createClient`, oder entfernen Sie das Präfix `drafts.` von `_id`, bevor Sie es an FastComments übergeben.