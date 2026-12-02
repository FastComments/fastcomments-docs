El plugin copia los comentarios de FastComments de vuelta a la base de datos de WordPress mediante un evento de WP-Cron, `fastcomments_cron_hook`. La copia se conserva como respaldo y para plugins que leen los comentarios de WordPress. Los comentarios se muestran a los visitantes desde FastComments, por lo que el programa de sincronización no afecta lo que ven los visitantes.

#### Intervalo de sincronización

Elija la frecuencia de la sincronización con la opción `Sync Interval` en la página `Advanced Settings` del plugin:

- Cada 24 horas (predeterminado)
- Cada hora
- Cada 15 minutos
- Cada 5 minutos

#### Cómo ejecuta Pantheon WP-Cron

El upstream de WordPress de Pantheon deshabilita WP-Cron en las solicitudes de página. En su lugar, Pantheon Cron ejecuta `wp cron event run --due-now` una vez por hora en cada entorno. No se ejecuta en entornos inactivos que se han apagado, y una ejecución de cron puede tardar como máximo 180 segundos ([Documentación de Pantheon: Cron para WordPress](https://docs.pantheon.io/guides/wordpress-developer/wordpress-cron)).

Los intervalos `Every 24 hours` y `Every hour` se ejecutan según lo programado con Pantheon Cron. Los intervalos `Every 15 minutes` y `Every 5 minutes` se ejecutan como máximo una vez por hora, a menos que un servicio externo llame al cron del sitio. Para ejecutar el cron con más frecuencia, la documentación de Pantheon describe cómo deshabilitar WP-Cron en `wp-config.php` por encima del `require_once` de `wp-config-pantheon.php`, y llamar a `https://example.com/wp-cron.php?doing_wp_cron` desde un servicio de cron externo, por ejemplo cada 15 minutos.

En WordPress Multisite, Pantheon Cron está deshabilitado de forma predeterminada y el WP-Cron estándar se ejecuta en las solicitudes de página.

#### Carga inicial de comentarios

Durante la configuración, el plugin carga los comentarios existentes de WordPress a FastComments mientras la página de configuración está abierta. Si la página de configuración se cierra antes de que finalice la carga, esta continúa mediante eventos únicos de WP-Cron, que en Pantheon se ejecutan con Pantheon Cron una vez por hora. Mantenga la página de configuración abierta hasta que la carga se complete.

#### Ejecución manual de la sincronización

La sincronización puede iniciarse en cualquier momento desde el panel del plugin con `Manually Sync`, como se describe en la [guía de WordPress](/guide-installation-wordpress.html). Con Terminus, ejecute los eventos de WP-Cron pendientes de un entorno:

[inline-code-attrs-start title = 'Ejecutar eventos de cron pendientes con Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus wp <site>.live -- cron event run --due-now
[inline-code-end]