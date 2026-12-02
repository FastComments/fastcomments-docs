El plugin copia los comentarios de FastComments de vuelta a la base de datos de WordPress mediante un evento de WP-Cron, `fastcomments_cron_hook`. La copia se conserva como respaldo y para plugins que leen los comentarios de WordPress. Los comentarios se muestran a los visitantes desde FastComments, por lo que el programa de sincronización no afecta lo que ven los visitantes.

#### Intervalo de sincronización

Elija la frecuencia de la sincronización con la configuración `Sync Interval` en la página `Advanced Settings` del plugin:

- Cada 24 horas (predeterminado)
- Cada hora
- Cada 15 minutos
- Cada 5 minutos

#### Cómo ejecuta Kinsta WP-Cron

Kinsta ejecuta un cron del servidor en cada sitio que ejecuta WP-Cron cada 15 minutos ([Kinsta: How to Disable WP-Cron](https://kinsta.com/blog/disable-wp-cron/)). WordPress también ejecuta WP-Cron durante las solicitudes de página que llegan a WordPress, a menos que `DISABLE_WP_CRON` esté configurado en `true` en `wp-config.php`. Las páginas servidas desde la caché de páginas de Kinsta no llegan a WordPress.

Con el cron del servidor, los intervalos diario, horario y de 15 minutos se ejecutan según lo programado sin configuración adicional. El intervalo de 5 minutos se ejecuta solo con la frecuencia con la que lo hace WP-Cron. El soporte de Kinsta puede reducir el intervalo del cron del servidor para un sitio, y el intervalo mínimo que Kinsta permite para los trabajos cron del servidor es de 5 minutos ([Kinsta Docs: Cron Jobs](https://kinsta.com/docs/wordpress-hosting/site-management/cron-jobs/)).

#### Carga inicial de comentarios

Durante la configuración, el plugin carga los comentarios existentes de WordPress a FastComments mientras la página de configuración está abierta. Si la página de configuración se cierra antes de que finalice la carga, esta continúa mediante eventos de WP-Cron únicos, por lo que avanza cada vez que se ejecuta WP-Cron: cada 15 minutos desde el cron del servidor de Kinsta, o antes en solicitudes que llegan a WordPress. Mantenga la página de configuración abierta hasta que se complete la carga.

#### Ejecutar la sincronización manualmente

La sincronización se puede iniciar en cualquier momento desde el panel del plugin con `Manually Sync`, como se describe en la [guía de WordPress](/guide-installation-wordpress.html). Por SSH, WP-CLI puede ejecutar el evento directamente:

[inline-code-attrs-start title = 'Ejecutar la sincronización de FastComments con WP-CLI'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event run fastcomments_cron_hook
[inline-code-end]