Document360 tiene una configuración opcional de Content Security Policy (CSP) que limita qué recursos externos puede cargar el sitio de la base de conocimientos. Si está habilitada, añade los dominios de FastComments a la política. Si no está habilitada, no se requiere ningún cambio.

1. En el portal de la base de conocimientos, ve a `Settings` > `Knowledge base site` > `Security`.
2. Añade `https://cdn.fastcomments.com` al campo `Script source`.
3. Añade `https://fastcomments.com` al campo `Frame source`.
4. Haz clic en `Save`.

Separa varios dominios en un campo con comas.

Para cuentas de FastComments en la región de la UE, usa `https://cdn-eu.fastcomments.com` y `https://eu.fastcomments.com` en su lugar.

Si el widget no aparece, abre la consola de desarrollador del navegador en una página de artículo y busca mensajes que mencionen `Content-Security-Policy`.