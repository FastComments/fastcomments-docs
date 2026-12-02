Las directrices de código personalizado de Duda recomiendan crear una copia de seguridad del sitio antes de añadir código personalizado, y probar el código primero en una página de prueba separada.

La vista previa de Duda se ejecuta sobre HTTPS. El código de FastComments carga su script sobre HTTPS, por lo que es compatible con la vista previa y el editor.

Para previsualizar una página fuera del iframe del editor, cambie el enlace del editor a la siguiente forma, donde `xxxxx` es el identificador del sitio de su enlace del editor:

[inline-code-attrs-start title = 'URL de vista previa de Duda'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://my.duda.co/site/xxxxx/page?preview=true
[inline-code-end]

Los hilos de comentarios se identifican por la URL de la página. Un hilo creado desde una URL de vista previa es independiente del hilo de la página publicada, por lo que debe verificar el resultado final en el sitio publicado.

El soporte de Duda no soluciona problemas de código personalizado. Para problemas con el widget de comentarios, contacte con el soporte de FastComments.