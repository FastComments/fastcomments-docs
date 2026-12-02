Las secciones de canal y de estructura asignan URLs a sus entradas mediante la configuración `Entry URI Format`. Cuando Craft coincide una solicitud con una entrada, renderiza la `Template` designada de la sección y proporciona a esa plantilla una variable `entry`.

1. En el panel de control, ve a `Settings` → `Sections`.
2. Haz clic en la sección cuyas entradas deben tener comentarios, por ejemplo un canal de blog.
3. Anota la ruta en la configuración `Template` de la sección. El archivo de plantilla se encuentra en la carpeta `templates/` del proyecto.

Añadir el widget a esta plantilla limita los comentarios a las entradas de esa sección. Para añadir comentarios a entradas de varias secciones, repite el siguiente paso en la plantilla de cada sección, o añade el widget a un diseño compartido como se describe en [Adding the Widget to a Shared Layout](#craft-cms-shared-layout).