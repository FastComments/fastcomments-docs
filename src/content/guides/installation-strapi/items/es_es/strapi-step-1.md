En Strapi 5, un documento agrupa las versiones borrador y publicada de una entrada para cada configuración regional, y la API REST identifica un documento por su `documentId`. Usar el `documentId` como ID del hilo de FastComments mantiene los comentarios adjuntos a la entrada cuando cambian su slug, título o URL.

El frontend normalmente carga una entrada por su slug. Los ejemplos de esta guía usan un tipo de colección con el ID plural de API `articles` y un campo `slug`. Reemplázalos por los nombres de tu propio tipo de contenido y campo.

[inline-code-attrs-start title = 'Buscar una entrada por slug'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GET /api/articles?filters[slug][$eq]=hello-world
[inline-code-end]

La respuesta contiene las entradas coincidentes en el array `data`. Cada entrada incluye su `documentId`:

[inline-code-attrs-start title = 'Respuesta'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
  "data": [
    {
      "id": 12,
      "documentId": "znrlzntu9ei5onjvwfaalu2v",
      "title": "Hello World",
      "slug": "hello-world"
    }
  ],
  "meta": {
    "pagination": { "page": 1, "pageSize": 25, "pageCount": 1, "total": 1 }
  }
}
[inline-code-end]

Usa `data[0].documentId` como ID del hilo. No uses el `id` numérico: en Strapi 5 difiere entre las configuraciones regionales del mismo documento.

#### Acceso a la API REST

Los tipos de contenido son privados por defecto. Para permitir que el frontend lea las entradas, haz una de las siguientes acciones:

- En el panel de administración, abre Users & Permissions plugin > Roles, edita el rol Public, habilita la acción `find` para el tipo de contenido y haz clic en Save.
- Crea un token de solo lectura en Settings > Global settings > API Tokens y envíalo en la cabecera `Authorization: Bearer <token>`. Envía el token solo desde código del lado del servidor para que no quede expuesto a los navegadores.

#### Contenido publicado y configuraciones regionales

La API REST devuelve la versión publicada de los documentos a menos que la solicitud establezca `status=draft`. El `documentId` es el mismo para la versión borrador y la publicada.

Todas las configuraciones regionales de un documento comparten un mismo `documentId`, por lo que cada configuración regional de una entrada muestra el mismo hilo de comentarios. Para mantener un hilo separado por configuración regional, combina los dos valores, por ejemplo `documentId + '-' + locale`.

#### Strapi 4

En Strapi 4, la respuesta de la API REST no incluye `documentId`. Cada entrada tiene un `id` numérico y sus campos están anidados bajo `attributes`. Usa `data[0].id` como ID del hilo y lee los campos de `data[0].attributes`.