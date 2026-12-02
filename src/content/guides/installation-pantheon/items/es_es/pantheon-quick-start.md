El código se añade en el entorno Dev y se despliega a Test y Live. Cada entorno tiene su propia base de datos, por lo que el plugin o módulo se activa y configura en cada entorno.

#### WordPress

1. Establezca el entorno Dev en modo de conexión SFTP, instale el plugin de FastComments desde `Plugins > Add New` en el panel de WordPress del sitio Dev, y confirme el cambio en el Pantheon Site Dashboard.
2. Despliegue el código a Test y Live, y active el plugin en Live.
3. Ejecute la configuración de FastComments en Live.
4. Opcionalmente, elija `Every hour` como `Sync Interval` en los `Advanced Settings` del plugin. Pantheon Cron ejecuta WP-Cron una vez por hora.

#### Drupal

1. En un clon local del repositorio del sitio, ejecute `composer require drupal/fcom`, confirme `composer.json` y `composer.lock`, y haga push a Dev.
2. Habilite el módulo con `terminus drush <site>.dev -- en fastcomments -y`, y configúrelo en `/admin/config/content/fastcomments`.
3. Despliegue el código a Test y Live, luego habilite y configure el módulo en cada entorno.

#### Ambos

Añada el dominio personalizado del sitio y los dominios `pantheonsite.io` que utilice en la [página de configuración de dominios](https://fastcomments.com/auth/my-account/configure-domains). No es necesario cambiar ninguna configuración del Global CDN.