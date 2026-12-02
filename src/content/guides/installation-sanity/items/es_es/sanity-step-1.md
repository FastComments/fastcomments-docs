Cada documento de Sanity tiene un `_id`, y el ID no puede modificarse después de crear el documento. Usar el `_id` como ID de hilo de FastComments mantiene los comentarios adjuntos al documento cuando cambian su slug, título o URL.

El frontend normalmente carga un documento por su slug. Los ejemplos de esta guía usan un tipo de documento llamado `post` con un campo `slug`. Sustitúyalos por los nombres de su propio tipo de documento y campo.

Cree un cliente con `@sanity/client`, por ejemplo en `sanity/client.ts`. Sustituya el ID del proyecto y el dataset por los valores de su proyecto de Sanity:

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

Consulte el documento por slug y seleccione su `_id` con GROQ:

[inline-code-attrs-start title = 'Obtener un Post por Slug'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const post = await client.fetch(
    '*[_type == "post" && slug.current == $slug][0]{_id, title}',
    { slug: 'hello-world' }
);
// post._id is the thread ID, for example "ecfef291-60f0-4609-bbfc-263d11a48c43"
[inline-code-end]

#### Borradores y el `_id` publicado

Sanity almacena un borrador no publicado como un documento separado cuyo ID es el ID publicado con el prefijo `drafts.`, por ejemplo `drafts.ecfef291-60f0-4609-bbfc-263d11a48c43`. El `_id` del documento publicado no tiene prefijo. El frontend debe usar el `_id` publicado para que el borrador y la página publicada muestren el mismo hilo.

- Con la versión de API `2025-02-19` y posteriores, las consultas usan la perspectiva `published` por defecto y devuelven solo documentos publicados, por lo que `_id` no tiene prefijo.
- Con la perspectiva `drafts`, usada para vistas previas, `_id` es el ID publicado y el ID del borrador está en `_originalId`.
- Con la perspectiva `raw`, que es la predeterminada para versiones de API anteriores a `2025-02-19`, una consulta autenticada puede devolver documentos borrador junto con los publicados. Establezca `perspective: 'published'` en `createClient`, o elimine el prefijo `drafts.` de `_id` antes de pasarlo a FastComments.