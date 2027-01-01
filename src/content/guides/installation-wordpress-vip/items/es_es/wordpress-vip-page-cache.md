La caché de páginas de WordPress VIP almacena las respuestas `200` durante 30 minutos por defecto ([Default page cache responses](https://docs.wpvip.com/caching/page-cache/default-responses/)). El widget de FastComments se renderiza en el navegador del visitante: el HTML en caché contiene un elemento `<div id="fastcomments-widget">` y un script que se carga desde `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` para cuentas de la UE). Para los visitantes que no han iniciado sesión en WordPress, la configuración del widget en la página identifica únicamente la publicación, por lo que la misma página en caché puede servirse a todos ellos. Los comentarios nuevos aparecen sin necesidad de purgar la caché.

#### Usuarios conectados y SSO

Cuando la opción SSO del plugin está habilitada, cada página incluye un payload SSO para el usuario de WordPress que ha iniciado sesión. Las solicitudes de los usuarios de WordPress conectados omiten la caché de páginas, por lo que una página que contiene el payload SSO de un usuario no se sirve a otro visitante.

La misma regla se aplica a la página de configuración del plugin y a sus solicitudes de la REST API, que se envían con la cookie de sesión del administrador.

#### Purgar la caché después de la configuración

Las páginas almacenadas en caché antes de completar la configuración de FastComments contienen la sección de comentarios anterior del tema hasta que expire su entrada en la caché. Para actualizar páginas específicas de inmediato, utilice una de las [herramientas de purga de la caché de páginas](https://docs.wpvip.com/how-tos/flush-the-page-cache/):

- Barra de herramientas de administración de WordPress: abra la publicación con la sesión iniciada y haga clic en `Purge Page Cache`.
- Administración de WordPress: vaya a `VIP > Purge Cache`, seleccione `Purge a specific URL` e introduzca la URL completa.
- Panel de VIP: seleccione el entorno, vaya a `Performance > Cache`, introduzca hasta 4.000 URLs, una por línea, y seleccione `Purge`.
- VIP-CLI: pase las URLs a `cache purge-url`:

[inline-code-attrs-start title = 'Purgar publicaciones con VIP-CLI'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> cache purge-url https://example.com/first-post/ https://example.com/second-post/
[inline-code-end]

`VIP > Purge Cache` también tiene una opción para purgar la caché de todo el sitio. WordPress VIP advierte que una purga completa puede causar inestabilidad temporal y problemas de rendimiento. Las páginas en caché se actualizan en un plazo de 30 minutos sin necesidad de ello.