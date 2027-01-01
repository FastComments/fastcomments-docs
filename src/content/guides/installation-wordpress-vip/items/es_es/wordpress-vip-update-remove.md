#### Actualización

El plugin se actualiza reemplazando su directorio en el repositorio. En una nueva rama:

[inline-code-attrs-start title = 'Actualizar el plugin de FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
rm -r plugins/fastcomments
unzip /tmp/fastcomments.zip -d plugins/

git add -A plugins/fastcomments
git commit -m "Update FastComments plugin"
[inline-code-end]

Envía la rama y abre pull requests como en la primera instalación. El plugin detecta la nueva versión en la primera petición de WordPress después del despliegue y actualiza sus tablas de base de datos si es necesario. La conexión con FastComments y la configuración del plugin se conservan.

El panel `Plugins` del VIP Dashboard muestra las actualizaciones disponibles para los plugins desplegados ([Codebase Manager](https://docs.wpvip.com/codebase-manager/)).

#### Eliminación

Desactivar el plugin elimina el token de conexión de la base de datos de WordPress y cancela el evento de sincronización programado. Este código solo se ejecuta cuando el plugin se desactiva desde la pantalla `Plugins`. Eliminar la línea de `plugin-loader.php` no lo ejecuta, y el token y el evento programado permanecen en la base de datos.

Para eliminar un plugin que fue activado en el código:

1. Elimina la línea `wpcom_vip_load_plugin()` de `/client-mu-plugins/plugin-loader.php` y despliega. Conserva el directorio `plugins/fastcomments`.
2. En la pantalla `Plugins`, haz clic en `Activate` bajo FastComments si el plugin está inactivo, y luego haz clic en `Deactivate`.
3. Elimina el directorio `plugins/fastcomments` del repositorio y despliega.

Los comentarios que fueron sincronizados a WordPress permanecen en la base de datos de WordPress, y la sección de comentarios del tema se muestra de nuevo. Los comentarios de tu cuenta de FastComments no se eliminan. Para copiar primero los comentarios recientes a WordPress, ejecuta `Manually Sync` antes de eliminar el plugin.