Pega el siguiente código en el cuadro de código de inserción, luego haz clic en **Next** y **Insert**.

[code-example-start config = {url: 'https://sites.google.com/view/your-site/about', urlId: 'about-page'}; linesToHighlight = [6, 7]; title = 'Código de FastComments para Google Sites'; code-example-end]

Cambia los dos valores resaltados en cada página:

- `urlId` identifica el hilo de comentarios. Usa un valor diferente en cada página, por ejemplo `'about-page'` o `'contact-page'`. Las páginas que usan el mismo `urlId` muestran el mismo hilo.
- `url` es la dirección publicada de la página. Se utiliza para los enlaces a la página, por ejemplo en los correos de notificación.

Google Sites ejecuta el código de inserción en un marco separado servido desde un dominio de Google, no en la dirección de la página de tu sitio. Sin `urlId`, el widget usa la dirección de ese marco, que cambia entre cargas de página, por lo que el hilo no se encontraría de nuevo. Establece `urlId` en cada inserción.