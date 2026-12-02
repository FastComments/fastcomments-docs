Un campo Boolean en el tipo de contenido permite a los editores desactivar los comentarios para entradas individuales. El frontend lee el campo y renderiza el widget solo cuando los comentarios están habilitados.

#### Añadir el campo en el Content-Type Builder

El Content-Type Builder solo está disponible cuando Strapi se ejecuta en modo de desarrollo.

1. Abra el Content-Type Builder y seleccione el tipo de colección, por ejemplo Article.
2. Haga clic en Add another field y elija Boolean.
3. Introduzca `commentsEnabled` como nombre. En la configuración avanzada, establezca el valor predeterminado en `true`.
4. Haga clic en Finish y luego en Save.

El Content-Type Builder escribe el campo en el archivo `schema.json` del tipo de contenido, por ejemplo `src/api/article/content-types/article/schema.json`. El atributo también puede añadirse directamente a ese archivo:

[inline-code-attrs-start title = 'Atributo de schema.json'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
"attributes": {
  "commentsEnabled": {
    "type": "boolean",
    "default": true
  }
}
[inline-code-end]

#### Comprobar el campo en el frontend

La API REST devuelve el campo junto con los demás campos de la entrada. En la página de Next.js del Paso 2, renderice el componente `FastComments` solo cuando el campo no sea `false`:

[inline-code-attrs-start title = 'Renderizado condicional'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{article.commentsEnabled !== false && (
    <FastComments
        key={article.documentId}
        tenantId="demo"
        urlId={article.documentId}
        url={`https://example.com/articles/${slug}`}
    />
)}
[inline-code-end]

Si ha iniciado sesión en FastComments, el fragmento anterior contiene su ID de inquilino. De lo contrario, reemplace `demo` por su ID de inquilino.

La comprobación usa `!== false` para que las entradas sin valor para el campo, como las creadas antes de añadir el campo, sigan mostrando los comentarios.

Ocultar el widget no elimina los comentarios existentes de la entrada. Se vuelven a mostrar cuando el campo vuelve a establecerse en `true`.