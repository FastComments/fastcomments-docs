Neocities envía una cabecera `Content-Security-Policy` con cada página. Esta cabecera limita qué recursos externos puede cargar y contactar una página.

Hasta el 31 de octubre de 2026, la política para cuentas gratuitas bloqueaba que los scripts solicitaran datos de otros sitios web y que los formularios se enviaran a otros sitios web. Los widgets de comentarios que dependían de cualquiera de estas funciones no funcionaban en las cuentas gratuitas.

Desde esa fecha, las cuentas gratuitas utilizan una política más relajada:

[inline-code-attrs-start title = 'Content-Security-Policy de Neocities para cuentas gratuitas'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
content-security-policy: upgrade-insecure-requests; default-src 'unsafe-inline' 'unsafe-eval' 'self' data: blob: *
[inline-code-end]

El código de FastComments carga un script desde `cdn.fastcomments.com` y renderiza la sección de comentarios en un iframe servido desde `fastcomments.com`. Esta política permite ambos. No se requiere el plan Supporter ni ningún cambio en el sitio.

Si la sección de comentarios no aparece, abra la consola de desarrollador del navegador en la página y busque mensajes que mencionen `Content-Security-Policy`.