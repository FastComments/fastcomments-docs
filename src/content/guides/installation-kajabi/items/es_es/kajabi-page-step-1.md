Las páginas del sitio web y las landing pages de Kajabi admiten un bloque de Custom Code. Kajabi ejecuta JavaScript en este bloque cuando está envuelto en etiquetas `<script>`, que es lo que incluye el snippet de FastComments.

1. Desde el Dashboard, abra la pestaña `Website` y abra la página en el editor de páginas. Las landing pages se encuentran en `Website` > `Landing Pages`.
2. Abra la sección donde deberían aparecer los comentarios y haga clic en `Add block`.
3. Seleccione `Custom Code`.
4. Pegue el siguiente código en el campo `Code`.
5. Guarde la página.

[code-example-start config = {}; title = 'Código de Comentarios para Páginas de Kajabi'; isFunctional = false; code-example-end]

Cada página recibe su propio hilo de comentarios, identificado por la dirección de la página.

No pegue el snippet en el área `Custom Code` de la pestaña `Settings` de la página. Kajabi no acepta etiquetas `<script>` en ese campo.