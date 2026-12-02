Cada entrada de Contentful tiene un ID único en su propiedad `sys.id`. Las propiedades `sys` de Contentful no se pueden editar, por lo que el ID permanece igual cuando un editor cambia el slug, el título o cualquier otro campo de la entrada. Pasar `sys.id` a FastComments como `urlId` mantiene el hilo de comentarios de la entrada vinculado a la entrada cuando cambia su slug o la estructura de URL del sitio.

Los ejemplos de esta guía usan la librería JavaScript de Contentful, `contentful`, que funciona en Node.js y en el navegador:

[inline-code-attrs-start title = 'Instalar la librería de Contentful'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install contentful
[inline-code-end]

El siguiente módulo crea un cliente de la Content Delivery API y busca una entrada de publicación de blog por su slug. Asume un tipo de contenido con el ID `blogPost` que tiene un campo `slug`. El ID del espacio y el token de acceso de la Content Delivery API se leen de variables de entorno.

[inline-code-attrs-start title = 'lib/contentful.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import * as contentful from 'contentful';

const client = contentful.createClient({
    space: process.env.CONTENTFUL_SPACE_ID,
    accessToken: process.env.CONTENTFUL_ACCESS_TOKEN,
});

export async function getPostBySlug(slug) {
    const entries = await client.getEntries({
        content_type: 'blogPost',
        'fields.slug': slug,
        limit: 1,
    });
    return entries.items[0];
}
[inline-code-end]

`getEntries` devuelve una colección cuyo array `items` contiene las entradas coincidentes. Cada entrada tiene un objeto `sys`, que contiene el ID, y un objeto `fields` con los valores de los campos del tipo de contenido. Para la entrada devuelta arriba, el ID del hilo de comentarios es `entry.sys.id`, por ejemplo `5PeGS2SoZGSa4GuiQsigQu`.

Requisitos de la Content Delivery API que aplican a esta consulta:

- `content_type` es obligatorio siempre que la consulta filtre por `fields`.
- El filtro de igualdad `'fields.slug': slug` no funciona en campos de texto largo (tipo de API `Text`). El campo slug debe ser un campo de texto corto (tipo de API `Symbol`).