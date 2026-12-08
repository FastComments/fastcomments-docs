El plugin añade una pestaña de **FastComments** al editor de artículos en el administrador y en el front end.

<div class="screenshot white-bg">
    <div class="title">Pestaña de FastComments en el Editor de Artículos</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-article-tab.webp" alt="Pestaña de FastComments en el Editor de Artículos" />
</div>

| Ajuste | Descripción |
|---|---|
| **Comentarios** | **Usar ajustes del plugin** aplica las reglas de categoría del plugin. **Mostrar** y **Ocultar** las anulan para este artículo. |
| **Identificador de Hilo** | Si está vacío, se usa `joomla-article-<id>`. Establezca un valor para usar un hilo diferente. |

Un Identificador de Hilo personalizado tiene dos usos:

- **Mantener un hilo importado.** Si los comentarios se importaron desde otro sistema bajo un identificador diferente, como la URL antigua del artículo, introduzca ese identificador para mostrar los comentarios importados en el artículo.
- **Compartir un hilo entre artículos.** Los artículos con el mismo identificador muestran los mismos comentarios. Cuando uno de ellos se elimina, la sincronización de páginas deja el hilo compartido en su lugar.