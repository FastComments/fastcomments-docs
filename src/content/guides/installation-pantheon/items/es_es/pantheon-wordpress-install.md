En Pantheon, el código solo puede añadirse o modificarse en el entorno Dev (y en los entornos Multidev). Test y Live reciben el código mediante despliegues, y su código es de solo lectura. La instalación de un plugin desde el panel de WordPress funciona solo en Dev en modo de conexión SFTP. Si WordPress solicita credenciales FTP, el entorno o el modo de conexión es incorrecto.

#### Instalar en Dev

1. En el Site Dashboard de Pantheon, abra la pestaña `Dev`, seleccione `Code` y establezca el modo de conexión en `SFTP`.
2. Haga clic en `Site Admin` para abrir el panel de WordPress de Dev.
3. Vaya a `Plugins > Add New`, busque `FastComments` y haga clic en `Install Now`.
4. Vuelva al Site Dashboard, revise los cambios pendientes, escriba un mensaje de commit y haga clic en `Commit`.

El plugin también está disponible en [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/). Los sitios basados en el upstream `wordpress-composer-managed` de Pantheon añaden los plugins con Composer, desde el mirror de WordPress.org configurado en el `composer.json` del sitio (WPackagist o WP Packages).

#### Desplegar en Test y Live

1. Abra la pestaña `Test`, seleccione `Deploys` y haga clic en `Deploy Code from Development to Test Environment`.
2. Abra la pestaña `Live`, seleccione `Deploys` y haga clic en `Deploy Code from Test to Live Environment`.

La activación del plugin se guarda en la base de datos, y cada entorno tiene su propia base de datos. Active el plugin en cada entorno donde desee FastComments, desde `Plugins` en el panel de WordPress de ese entorno.

Los mismos pasos con Terminus:

[inline-code-attrs-start title = 'Instalar y desplegar con Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus connection:set <site>.dev sftp
terminus wp <site>.dev -- plugin install fastcomments
terminus env:commit <site>.dev --message="Install FastComments"
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus wp <site>.live -- plugin activate fastcomments
[inline-code-end]

#### Ejecutar la configuración en Live

Haga clic en `FastComments` en la navegación izquierda de WordPress del sitio Live y siga los pasos de configuración. La base de datos de Live contiene los comentarios actuales del sitio, por lo que debe ejecutar la configuración allí para subirlos a FastComments. La configuración se describe en la [guía de WordPress](/guide-installation-wordpress.html).

#### Requisitos de red

Todas las solicitudes realizadas por el plugin son peticiones HTTPS salientes desde Pantheon hacia `fastcomments.com`, o hacia `eu.fastcomments.com` para cuentas de la UE. Las rutas REST del plugin bajo `/wp-json/fastcomments/v1/api/` son utilizadas por las páginas de administración del plugin y requieren un administrador.