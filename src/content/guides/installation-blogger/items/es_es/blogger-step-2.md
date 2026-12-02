En el código del tema, busque la etiqueta `<data:post.body/>`. Blogger reemplaza esta etiqueta por el contenido de cada entrada. Pegue el siguiente código directamente después de ella:

[inline-code-attrs-start title = 'Código de FastComments para Blogger'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<b:if cond='data:blog.pageType == "item"'>
  <div id='fastcomments-widget' expr:data-url-id='data:post.id' expr:data-url='data:post.url' expr:data-title='data:post.title'></div>
  <script src='https://cdn.fastcomments.com/js/embed-v2.min.js'></script>
  <script>
  //<![CDATA[
  (function () {
      var container = document.getElementById('fastcomments-widget');
      window.FastCommentsUI(container, {
          tenantId: 'demo',
          urlId: container.getAttribute('data-url-id'),
          url: container.getAttribute('data-url'),
          pageTitle: container.getAttribute('data-title')
      });
  })();
  //]]>
  </script>
</b:if>
[inline-code-end]

Cuando haya iniciado sesión en FastComments, el fragmento contiene su ID de inquilino en lugar de `demo`. Si todavía muestra `tenantId: 'demo'`, inicie sesión y recargue esta página, o reemplace `demo` por su ID de inquilino.

Haga clic en `Save` para guardar el tema.

El código funciona de la siguiente manera:

- `<b:if cond='data:blog.pageType == "item"'>` limita el widget a las páginas de entradas individuales. Blogger informa un tipo de página `item` para las páginas de entradas, `index` para la página de inicio y `archive` para las páginas de archivo, por lo que el widget no se muestra en las páginas que listan varias entradas.
- Los atributos `expr:` escriben el ID de la entrada, el enlace permanente y el título en el elemento contenedor. `data:post.id` es el ID numérico de la entrada y se usa como `urlId`, por lo que el hilo de comentarios permanece vinculado a la entrada si su enlace permanente cambia. `data:post.url` se almacena como el enlace a la entrada en las notificaciones y las herramientas de moderación.
- Los temas de Blogger son documentos XML. Las líneas `//<![CDATA[` y `//]]>` marcan el script como datos de caracteres para que el analizador del tema no intente leerlo como marcado.

Si el tema contiene `<data:post.body/>` más de una vez, añada el código después de solo uno de ellos. El widget se muestra en el primer elemento con el id `fastcomments-widget` de la página.

Abra cualquier entrada publicada para confirmar que el widget de comentarios aparece debajo del contenido de la entrada.