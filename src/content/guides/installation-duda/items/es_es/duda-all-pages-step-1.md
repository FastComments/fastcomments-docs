Un widget HTML colocado en el encabezado o pie de página de un sitio Duda aparece en todas las páginas del sitio.

Abra el sitio en el editor de Duda. En el panel lateral, haga clic en `Add`, luego haga clic en `Elements`. Busque `HTML` y arrastre el widget HTML a una fila o columna del pie de página del sitio.

Haga clic derecho en el widget y seleccione `Edit Content`. En modo flex o Editor 2.0, abra el editor de contenido desde el menú flotante del widget. Pegue el siguiente código en el editor de contenido:

[code-example-start config = {}; title = 'Código de FastComments para Duda en todas las páginas'; code-example-end]

Publique el sitio. Cada página tiene su propio hilo de comentarios, porque el widget identifica el hilo por la URL de la página.

El widget también aparece en páginas donde no se desean comentarios, como una página de contacto. Para mostrar comentarios solo en páginas seleccionadas, use el método de [página específica](#duda-page-step-1) en su lugar.