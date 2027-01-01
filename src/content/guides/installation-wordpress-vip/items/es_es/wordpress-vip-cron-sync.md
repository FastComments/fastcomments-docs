El plugin copia los comentarios nuevos, las ediciones y las eliminaciones de FastComments a la base de datos de WordPress mediante un evento de WP-Cron, `fastcomments_cron_hook`. La copia se conserva para copias de seguridad y para plugins que leen los comentarios de WordPress. Los comentarios se muestran a los visitantes desde FastComments, por lo que la programación de la sincronización no afecta a lo que ven los visitantes.

#### Cómo WordPress VIP ejecuta Cron

WordPress VIP ejecuta los eventos de WP-Cron con el plugin Cron Control. Un runner comprueba cada 30 segundos si hay eventos pendientes y los ejecuta en contenedores separados de los que atienden las peticiones web. Las visitas a páginas no activan cron, y `wp-cron.php` está deshabilitado ([WP-Cron](https://docs.wpvip.com/wordpress-on-vip/cron-control/)).

La sincronización de FastComments utiliza las funciones estándar de WP-Cron y no requiere ninguna configuración de Cron Control. Se ejecuta según lo programado independientemente del tráfico del sitio o del almacenamiento en caché de páginas.

#### Intervalo de sincronización

El intervalo se configura con `Sync Interval` en `Advanced Settings` en la página del plugin de FastComments:

- Cada 24 horas (predeterminado)
- Cada hora
- Cada 15 minutos
- Cada 5 minutos

La documentación de WordPress VIP indica que los eventos de cron que se ejecutan con más frecuencia que cada 15 minutos [pueden afectar significativamente al rendimiento del sitio](https://docs.wpvip.com/technical-references/code-review/vip-warnings/). Utilice un intervalo de 15 minutos o superior.

#### Carga inicial de comentarios

Si la página de configuración se cierra mientras se están cargando los comentarios existentes, la carga continúa mediante eventos únicos en el hook `fastcomments_send_comments_continue_hook`. Cada evento envía comentarios durante unos 15 segundos y programa el siguiente, hasta que se hayan cargado todos los comentarios.

#### Comprobación del evento de sincronización

Con VIP-CLI, liste el evento de sincronización y su próxima hora de ejecución, o ejecútelo inmediatamente:

[inline-code-attrs-start title = 'Comprobar el evento de sincronización de FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> -- wp cron event list --hook=fastcomments_cron_hook
vip @<app>.<env> -- wp cron event run fastcomments_cron_hook
[inline-code-end]

En una red multisitio, añada `--url=<site-url>` para seleccionar el sitio.

También se puede iniciar una sincronización desde la página del plugin de FastComments con `Manually Sync`. El evento termina sin sincronizar en un entorno donde FastComments está en pausa, como se describe en [Environments and Data Sync](#wordpress-vip-environments).