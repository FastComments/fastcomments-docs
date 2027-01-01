El editor visual de Podpage puede reescribir el HTML escrito a mano cuando se guarda una página. Podpage describe la vista de código fuente `<>` como adecuada para embeds y fragmentos pequeños, y proporciona un editor de código para páginas donde el HTML debe permanecer exactamente como fue escrito.

Si el widget deja de aparecer después de editar la página, es posible que el editor visual haya cambiado el código de FastComments. Para evitar esto, cambia la página al editor de código:

1. En el panel de Podpage, ve a `Pages`, abre la página personalizada y haz clic en `Edit Page`.
2. Haz clic en `Switch to the code editor` en la parte superior del editor. Podpage guarda la página y la vuelve a abrir en el editor de código.
3. Verifica que el código de FastComments esté completo y, si no lo está, pégalo de nuevo.
4. Haz clic en `Save`.

Volver al editor visual puede hacer que reescriba o elimine partes del HTML de la página la primera vez que se guarda la página.

#### Páginas Canvas

Una página personalizada con su `Page Style` establecido en `Canvas` no tiene columna de contenido, por lo que el widget ocupa todo el ancho de la página. Las páginas de Podpage cargan Bootstrap 4, por lo que se puede dar al widget el ancho de contenido estándar colocando el código de FastComments dentro de un elemento con la clase `container`:

[inline-code-attrs-start title = 'Contenedor para una página Canvas'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="container">
    <!-- Pegue el código de FastComments aquí -->
</div>
[inline-code-end]