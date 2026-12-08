Los sitios que aún ejecutan Joomla 3.9 o 3.10 utilizan un paquete separado, FastComments for Joomla 3. Tiene las mismas características, configuraciones e identificadores de hilo que el paquete para Joomla 4.4 y posteriores, y también reemplaza los comentarios propios de K2 en los elementos de K2.

Requiere Joomla 3.9 o 3.10 y PHP 5.6 o posterior. K2 es opcional.

## Instalar el paquete de Joomla 3

1. Descargue `pkg_fastcomments-joomla3-<version>.zip` desde la [última versión de Joomla 3](https://github.com/FastComments/fastcomments-joomla-legacy/releases/latest).
2. En el administrador de Joomla, vaya a `Extensions > Manage > Install` y suba el ZIP.
3. Siga el enlace en el mensaje de confirmación hacia la configuración de **Content - FastComments**, ingrese su Tenant ID y guarde.

El paquete instala el plugin **Content - FastComments**, un plugin **K2 - FastComments** y los mismos cuatro módulos. Ambos plugins se habilitan en la instalación. Las nuevas versiones aparecen en `Extensions > Manage > Update`.

## Elementos de K2

Con K2 instalado, FastComments aparece en lugar de los comentarios propios de K2 en cada elemento de K2, y los recuentos de comentarios se muestran en los listados de K2. El plugin de K2 utiliza la configuración de **Content - FastComments**, y sigue las opciones de **Comments** propias de K2 para cada categoría y elemento: un elemento con los comentarios desactivados no obtiene widget ni recuento. La sincronización de páginas y los correos electrónicos de autores funcionan para los elementos de K2 igual que para los artículos.

La pestaña **K2** de **Content - FastComments** establece el identificador de hilo de cada elemento. **Item ID**, la opción predeterminada, nombra el hilo con el ID simple del elemento de K2, como `9263`. Los plugins de Disqus y JComments para K2 utilizan el mismo identificador. **k2-item-ID** lo nombra como `k2-item-9263` en su lugar.

## Mover los comentarios de K2 desde Disqus

Si sus elementos de K2 usaban el plugin de Disqus, mantenga **K2 Thread Identifier** en **Item ID**. Luego importe su exportación de Disqus en [Import](https://fastcomments.com/auth/my-account/manage-data/import) en su cuenta de FastComments y marque **Use Disqus Identifiers instead of page URLs**. Cada elemento de K2 mostrará entonces sus antiguos comentarios de Disqus.

## Actualizar a Joomla 4.4 o posterior

El paquete de Joomla 3 sigue funcionando después de que el núcleo del sitio se actualice a Joomla 4.4, y Joomla ofrecerá entonces el paquete para Joomla 4.4 y posteriores en `System > Update > Extensions`. También puede [descargarlo](https://github.com/FastComments/fastcomments-joomla/releases/latest) e instalarlo sobre el paquete de Joomla 3. Conserva la configuración de los plugins, y los artículos mantienen sus identificadores de hilo y comentarios.

<sup>¡Nota!</sup> K2 funciona solo en Joomla 3, por lo que los elementos de K2 necesitan un nuevo hogar, como artículos de Joomla, antes de la actualización. Para conservar los comentarios de un elemento después de moverlo, establezca el **Thread Identifier** del nuevo artículo con el identificador antiguo del elemento.

El código fuente y las versiones están en [github.com/FastComments/fastcomments-joomla-legacy](https://github.com/FastComments/fastcomments-joomla-legacy).