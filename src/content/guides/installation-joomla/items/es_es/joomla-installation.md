La extensión de FastComments para Joomla añade comentarios en tiempo real, chat en vivo, chat colaborativo y chat con imágenes a los artículos de Joomla. Funciona con Joomla 4.4, 5 y 6. Para sitios con Joomla 3, incluida la inclusión de comentarios en elementos de K2, consulte [Joomla 3 y K2](#joomla-3-and-k2).

La extensión es un único paquete que instala:

- **Content - FastComments**, un plugin que añade el widget de comentarios a los artículos y los recuentos de comentarios a las listas de artículos
- **FastComments - Widget**, un módulo que coloca comentarios, chat en vivo, chat colaborativo o chat con imágenes en cualquier página
- Los módulos **FastComments - Recent Comments**, **Recent Discussions** y **Top Pages**
- una biblioteca compartida que utilizan el plugin y los módulos

<div class="screenshot white-bg">
    <div class="title">Comentarios debajo de un artículo de Joomla</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-comments.webp" alt="Comentarios debajo de un artículo de Joomla" />
</div>

## Instalar el paquete

1. Descargue `pkg_fastcomments-<version>.zip` desde la [última versión](https://github.com/FastComments/fastcomments-joomla/releases/latest). Utilice el ZIP del paquete, no los archivos de "Source code", que no son instalables.
2. En el administrador de Joomla, vaya a `System > Install > Extensions`.
3. En la pestaña `Upload Package File`, arrastre el ZIP.

El instalador comprueba las versiones de Joomla y PHP, instala todas las partes del paquete y habilita el plugin. El mensaje de confirmación enlaza con la configuración del plugin.

## Actualizaciones

El paquete registra el servidor de actualizaciones de FastComments. Las nuevas versiones aparecen en `System > Update > Extensions` y se instalan como cualquier otra actualización de Joomla. La configuración se conserva entre actualizaciones.

<sup>¡Nota!</sup> La extensión depende únicamente del núcleo de Joomla. No hay otras extensiones ni bibliotecas que instalar.