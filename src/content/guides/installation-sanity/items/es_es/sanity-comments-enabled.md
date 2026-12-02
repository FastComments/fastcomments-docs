Un campo booleano en el tipo de documento permite a los editores desactivar los comentarios en documentos individuales. El frontend lee el campo y renderiza el widget solo cuando los comentarios están habilitados.

#### Añadir el Campo al Esquema

Añade un campo `commentsEnabled` al esquema del tipo de documento en tu proyecto de Studio:

[inline-code-attrs-start title = 'schemaTypes/post.ts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { defineField, defineType } from 'sanity';

export const post = defineType({
    name: 'post',
    title: 'Post',
    type: 'document',
    fields: [
        // campos existentes como title y slug
        defineField({
            name: 'commentsEnabled',
            title: 'Comments enabled',
            type: 'boolean',
            initialValue: true
        })
    ]
});
[inline-code-end]

`initialValue` establece el campo en `true` en los documentos creados en Studio después de añadir el campo. Los documentos existentes no contienen la clave `commentsEnabled` hasta que un editor establezca el campo, y GROQ devuelve `null` para la clave faltante.

#### Comprobar el Campo en el Frontend

Añade el campo a la proyección GROQ:

[inline-code-attrs-start title = 'Consulta GROQ'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title, commentsEnabled}';
[inline-code-end]

En la página de Next.js del Paso 2, renderiza el componente `FastComments` solo cuando el campo no sea `false`:

[inline-code-attrs-start title = 'Renderizado Condicional'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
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

Si has iniciado sesión en FastComments, el fragmento anterior contiene tu ID de inquilino. De lo contrario, reemplaza `demo` con tu ID de inquilino.

La comprobación usa `!== false` para que los documentos sin un valor para el campo sigan mostrando los comentarios. Para ocultar los comentarios en documentos sin un valor en su lugar, usa `post.commentsEnabled === true`.

Ocultar el widget no elimina los comentarios existentes del documento. Se vuelven a mostrar cuando el campo se establece de nuevo en `true`.