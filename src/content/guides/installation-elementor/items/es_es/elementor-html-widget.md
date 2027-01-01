El widget HTML de Elementor acepta HTML, CSS y JavaScript, y está incluido en el plugin gratuito de Elementor ([widget HTML](https://elementor.com/help/html-widget/)). Úsalo para añadir comentarios a una página individual, como una landing page, sin el plugin de FastComments.

Por defecto, solo los administradores pueden usar el widget HTML. Esto se puede cambiar en el Role Manager de Elementor.

1. Abre la página en el editor de Elementor.
2. Arrastra el widget `HTML` desde el panel de widgets a la posición donde deben aparecer los comentarios.
3. Pega el siguiente código en el campo `HTML Code`:

[code-example-start config = {}; title = 'Código de FastComments para Elementor'; code-example-end]

Publica la página, o actualízala si ya está publicada.

Si has iniciado sesión en FastComments, el fragmento anterior contiene tu tenant ID. Si el tenant ID del fragmento es `demo`, inicia sesión y recarga esta página, o reemplaza `demo` por [tu tenant ID](https://fastcomments.com/auth/my-account/get-acct-code).

#### Hilos de comentarios

El fragmento identifica el hilo de comentarios por la URL de la página, por lo que el mismo código se puede pegar en varias páginas y cada página tendrá su propio hilo. Para conservar el hilo cuando cambie la URL, establece un [URL ID](/guide-customizations-and-configuration.html#url-id) en la configuración, con un valor diferente en cada página.

#### Usa un método por página

El widget HTML no elimina la sección de comentarios de WordPress. Si la página también muestra la sección de comentarios de WordPress, desactiva `Allow Comments` en la configuración de la página.

No añadas el fragmento a entradas que muestran comentarios a través del plugin de FastComments. El plugin identifica los hilos por el ID de la entrada de WordPress y el fragmento por la URL de la página, por lo que ambos mostrarían hilos diferentes. La sincronización programada del plugin no copia los comentarios publicados a través del fragmento a la base de datos de WordPress.