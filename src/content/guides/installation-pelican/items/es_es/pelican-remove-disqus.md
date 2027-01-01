El tema `notmyidea` muestra una sección de comentarios de Disqus en los artículos cuando tanto `DISQUS_SITENAME` como `SITEURL` están configurados. Como `SITEURL` suele estar vacío durante el desarrollo, la sección de Disqus puede estar ausente en la vista previa local y presente en el sitio publicado.

Para mostrar solo FastComments, elimine la línea `DISQUS_SITENAME` tanto de `pelicanconf.py` como de `publishconf.py`, y luego genere el sitio de nuevo. Esto también elimina el script de conteo de comentarios de Disqus del tema y los enlaces de comentarios en los listados de artículos.

El tema `simple` no incluye una sección de comentarios.

Otros temas pueden tener sus propias configuraciones de comentarios. Consulte la documentación del tema para conocer sus nombres y desactívelos para que los artículos no muestren dos secciones de comentarios.