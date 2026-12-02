El plugin copia los comentarios nuevos, las ediciones y las eliminaciones de FastComments a la base de datos de WordPress mediante un evento de WP-Cron, `fastcomments_cron_hook`. El intervalo se configura con `Sync Interval` en `Advanced Settings` en la página del plugin de FastComments: cada 24 horas (el valor predeterminado), cada hora, cada 15 minutos o cada 5 minutos. Una importación inicial grande de comentarios también continúa en segundo plano mediante eventos de WP-Cron únicos.

#### Cómo ejecuta WP-Cron Pagely

En Pagely, WP-Cron no se ejecuta en las cargas de página. Un cron a nivel de servidor ejecuta las tareas programadas de WordPress cada tres minutos de forma predeterminada en los planes VPS, y el intervalo se puede ajustar ([Does Pagely Have Any Cron Mechanisms](https://support.pagely.com/hc/en-us/articles/25607838359707-Does-Pagely-Have-Any-Cron-Mechanisms)). La sincronización de FastComments se ejecuta según lo programado, tanto si las páginas se sirven desde la caché como si no, con un retraso de hasta unos tres minutos después de la hora prevista. No es necesario ningún cambio de configuración.

El panel de WordPress puede mostrar un aviso de que `DISABLE_WP_CRON` está establecido en true y de que las tareas programadas no se están ejecutando. Pagely documenta este aviso como un comportamiento esperado: las tareas programadas las ejecuta el cron del servidor en su lugar ([WordPress Cron Disabled Warnings](https://support.pagely.com/hc/en-us/articles/4404438680603-WordPress-Cron-Disabled-Warnings)).

#### Comprobación del evento de sincronización

Por SSH, liste el evento de sincronización y su próxima hora de ejecución con WP-CLI, o ejecútelo de inmediato:

[inline-code-attrs-start title = 'Comprobar el evento de sincronización de FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

También se puede iniciar una sincronización desde la página del plugin de FastComments con `Manually Sync`.