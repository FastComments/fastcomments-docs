1. En el panel de Podpage, ve a `Pages` y abre la página personalizada que debe tener comentarios. Para crear una nueva página, ve a `Pages` > `Add Custom Page` e introduce un `Page Title`.
2. En el editor de contenido de la página, haz clic en el botón `<>` para cambiar a la vista del código fuente HTML.
3. Pega el siguiente código donde deban aparecer los comentarios, por ejemplo después del último párrafo de la página:

[code-example-start config = {}; title = 'Código de FastComments para Podpage'; code-example-end]

4. Haz clic en `Save`.
5. Visualiza la página en tu sitio web para confirmar que el widget de comentarios aparece.

Si has iniciado sesión en FastComments, el fragmento anterior contiene tu ID de inquilino. Si el ID de inquilino en el fragmento es `demo`, inicia sesión y recarga esta página, o reemplaza `demo` por tu ID de inquilino.

Si `Draft Mode` está activado en el editor de páginas, los cambios en una página existente se guardan en un borrador. Haz clic en `Publish` para hacerlos visibles para los visitantes.

El fragmento contiene tanto el elemento en el que se renderiza el widget como el script que lo carga. No es necesario añadir nada al campo `Custom Javascript Code` de la página, ni al panel `Custom Code` de todo el sitio en `Design` > `Advanced Design`.