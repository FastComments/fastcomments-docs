Estos pasos aplican a las aplicaciones Softr Classic.

1. Abre la aplicación en Softr Studio y ve a la página que debe tener comentarios.
2. Añade un bloque y selecciona `Static`, luego `Custom code`.
3. Abre la configuración del bloque y pega el siguiente código:

[code-example-start config = {}; title = 'Código de FastComments para Softr'; code-example-end]

Si has iniciado sesión en FastComments, el fragmento anterior contiene tu ID de tenant. Si el ID de tenant en el fragmento es `demo`, inicia sesión y recarga esta página, o reemplaza `demo` por tu ID de tenant.

Haz clic en `Preview` para verificar la página y luego publica la aplicación.

El widget identifica el hilo de comentarios por la URL de la página, por lo que el mismo código puede añadirse a varias páginas estáticas y cada página tendrá su propio hilo. Para una página que contenga un bloque Item Details, usa el código de [detalles del elemento](#softr-item-details) en su lugar.