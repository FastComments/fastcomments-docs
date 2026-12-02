Muchos temas de Hexo incluyen configuraciones para sistemas de comentarios de terceros. Si tu tema ya muestra una sección de comentarios, desactívala en la configuración del tema para que las publicaciones no muestren dos secciones de comentarios.

El tema predeterminado, `landscape`, muestra una sección de comentarios en las publicaciones cuando `disqus_shortname` está configurado, o cuando `valine.enable` es `true` y el `appId` y `appKey` de Valine están configurados. Para desactivarlos, elimina el valor de `disqus_shortname` y establece `valine.enable` en `false` en la configuración del tema (`_config.landscape.yml` en la raíz del sitio, o el `_config.yml` del propio tema).

Para otros temas, consulta la documentación del tema para conocer el nombre de sus ajustes de comentarios.