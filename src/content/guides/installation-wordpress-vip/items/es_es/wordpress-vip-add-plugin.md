En WordPress VIP, los plugins no se pueden instalar, actualizar ni eliminar desde el administrador de WordPress. Se añaden confirmando sus archivos en el directorio `/plugins` del repositorio de GitHub wpcomvip de la aplicación ([Add a plugin](https://docs.wpvip.com/plugins/installing-plugins/)). WordPress VIP solicita un pull request separado para cada plugin.

Cada entorno se despliega desde una rama del repositorio. La rama se muestra en el VIP Dashboard en `Code > Repository Management` para el entorno seleccionado. En los siguientes comandos, reemplace `<repository>` con el nombre del repositorio y `<non-production-branch>` con la rama que se despliega en un entorno de no producción:

[inline-code-attrs-start title = 'Añadir el plugin de FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
git clone git@github.com:wpcomvip/<repository>.git
cd <repository>
git checkout <non-production-branch>
git checkout -b add/fastcomments

curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
unzip /tmp/fastcomments.zip -d plugins/

git add plugins/fastcomments
git commit -m "Add FastComments plugin"
git push -u origin add/fastcomments
[inline-code-end]

El archivo es la versión actual de [wordpress.org](https://wordpress.org/plugins/fastcomments/). Se descomprime en `plugins/fastcomments`, y el archivo principal del plugin es `plugins/fastcomments/fastcomments-wordpress-plugin.php`.

Abra un pull request desde `add/fastcomments` contra la rama de no producción. Al fusionarlo, el código se despliega en ese entorno. Después de las pruebas, abra un segundo pull request desde `add/fastcomments` contra la rama que se despliega en producción.

Estos pasos se aplican a los entornos que usan Default Deployment. Un entorno que usa Custom Deployment despliega el código desde otro repositorio. En ese caso, añada el plugin al directorio `/plugins` de ese repositorio.

#### Sistema de archivos

Los contenedores de la aplicación en WordPress VIP son de solo lectura, y los plugins que escriben archivos en el sistema de archivos local no funcionan sin cambios ([Plugin incompatibilities](https://docs.wpvip.com/plugins/incompatibilities/)). El plugin de FastComments no escribe archivos. Almacena su configuración como opciones de WordPress y su estado de sincronización en dos tablas de la base de datos, `fastcomments_comment_ids` y `fastcomments_event_ids`, con el prefijo de tablas del sitio.

#### Solicitudes salientes

Toda la comunicación entre el plugin y FastComments es HTTPS saliente desde el servidor de WordPress hacia `fastcomments.com`, o `eu.fastcomments.com` para cuentas de la UE, a través de la WordPress HTTP API. FastComments no abre conexiones entrantes hacia el sitio.

El plugin envía estas solicitudes durante la configuración, cuando se ejecuta la sincronización, cuando un administrador usa la configuración de sincronización y SSO del plugin y, con SSO habilitado, cuando se crea o modifica un usuario de WordPress. No envía solicitudes a FastComments al renderizar una publicación. El navegador del visitante carga los comentarios.