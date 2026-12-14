Hay algunos endpoints para obtener los conteos, dependiendo de lo que necesites y de si quieres obtenerlos desde un navegador, un servidor, o usando el
API SDK.

## Conteos Públicos de Comentarios

Puedes obtener los conteos públicos de comentarios usando los widgets anteriores o usando las APIs que estos utilizan. Estas APIs permanecen sin cambios desde 2019 y
nunca cambiarán.

[inline-code-attrs-start title = 'Endpoint de Conteo Individual'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count/:tenantId?urlId=page_id_or_url
[inline-code-end]

Esto devolverá una estructura como:

[inline-code-attrs-start title = 'Respuesta del Endpoint de Conteo Individual'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{"count":0,"postfix":"comments"}
[inline-code-end]

La propiedad `postfix` siempre está incluida. 

[inline-code-attrs-start title = 'Endpoint de Conteo Masivo'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count-bulk/:tenantId?urlIds=x,y,z
[inline-code-end]

Esto devolverá una estructura como:

[inline-code-attrs-start title = 'Respuesta del Endpoint de Conteo Masivo'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
    "status": "success",
    "translations": {
        "t174": "0 Comments",
        "t175": "1 Comment",
        "t176": "[count] Comments"
    },
    "counts": {
        "x": 10
    }
}
[inline-code-end]

El objeto `counts` solo se rellena para las páginas que tienen conteos, así que trata un `urlId` ausente en `counts` como cero comentarios. Cada clave en `counts` es el `urlId` exactamente como lo enviaste. El mapa `translations` siempre está presente ya que se usa para el widget.

Puedes solicitar hasta 2,000 `urlIds` por llamada. Las solicitudes con más devuelven un `422` con el código `too-many-ids`. Para obtener conteos de más páginas, divídelas en varias llamadas.

El endpoint masivo es la mejor manera de mostrar conteos para una lista de páginas, como un índice de artículos o una página de categoría. Una llamada cubre toda la lista, desde el navegador o desde tu servidor. No se necesita clave de API.

### Créditos

Cada llamada a los endpoints públicos de conteo usa un Crédito de Widget Pequeño, y ningún crédito de API. Una llamada masiva usa un crédito sin importar cuántos `urlIds` incluya, por lo que obtener los conteos de una lista de 50 artículos en una sola llamada masiva cuesta 1 crédito en lugar de 50.

### Comportamiento del Endpoint Público / Caché

Los endpoints públicos tienen un mecanismo de caché de 60 segundos para manejar picos de tráfico. Internamente es una caché LRU en memoria por hilo en el servidor,
por lo que puedes ver que los conteos cambian ligeramente (suben y luego bajan temporalmente) cuando las personas dejan muchos comentarios.

Los endpoints públicos siempre devuelven el conteo *total* de comentarios, no el conteo de comentarios raíz. 

### APIs / SDK del Lado del Servidor

La forma de obtener los comentarios desde tu servidor es llamar a la [API de Páginas](/guide-api.html#page-structure) y obtener el objeto de página, que contiene el conteo total de comentarios
y el conteo de comentarios raíz. Proporcionamos SDKs que te permiten llamar a esta API sin construir la solicitud manualmente, y ofrecen valores de retorno tipados.

`GET /api/v1/pages/by-url-id` devuelve una sola página. `GET /api/v1/pages` devuelve todas las páginas de tu cuenta en una sola respuesta, sin paginación, por lo que en un sitio con
muchas páginas está pensado para una sincronización completa ocasional, no para renderizar conteos. Para mostrar conteos de muchas páginas a la vez, usa el endpoint de conteo masivo anterior.