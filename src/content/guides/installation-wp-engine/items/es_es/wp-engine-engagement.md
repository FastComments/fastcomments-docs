El widget envía sus solicitudes a los servidores de FastComments, por lo que la actividad de comentarios no aparece en las estadísticas de tráfico ni en los registros de acceso del sitio WP Engine. Se reporta en su cuenta de FastComments.

#### Medición de la actividad de comentarios

La [página de Analytics](https://fastcomments.com/auth/my-account/analytics) reporta lo siguiente para la cuenta:

- `Users Online`: el número de visitantes que actualmente están viendo páginas que contienen el widget. Este valor es en tiempo real.
- `Top Pages`: las páginas con más comentarios. `Sort by users online` ordena la lista por visitantes actuales en su lugar.
- `Page Loads`: el número de veces que se abrió una página que contiene el widget, por día.
- `Comments Left`: todos los comentarios publicados, por día, incluidos los comentarios no aprobados y el spam.
- `Votes Left`: votos en comentarios, por día.
- `Accounts Created`: comentaristas que comentaron en el sitio por primera vez, y nuevos usuarios SSO, por día.

Las métricas diarias tienen un retraso de hasta un minuto. Consulte [Site Analytics](/guide-analytics.html#analytics-site).

Comparar `Comments Left` con `Page Loads` da la proporción de vistas de publicaciones que resultan en un comentario.

El correo de resumen enviado a administradores y moderadores también incluye el número de comentarios nuevos, comentarios aprobados, comentarios de spam y usuarios nuevos para el período.

#### Mostrar actividad en el sitio

El plugin reemplaza el contador de comentarios de WordPress que se muestra junto a cada publicación en las listas de publicaciones con un contador de FastComments. Los contadores se cargan con una solicitud por página después de que la página carga, por lo que una página de archivo en caché muestra contadores actuales.

Tres widgets listan la actividad de todo el sitio. Cada uno está disponible como shortcode y como widget en `Appearance > Widgets`:

- `[fastcomments_recent_comments]` lista los comentarios más recientes. Consulte [Recent Comments Widget](/guide-installation-wordpress.html#wordpress-recent-comments-widget).
- `[fastcomments_recent_discussions]` lista las publicaciones con la actividad de comentarios más reciente. Consulte [Recent Discussions Widget](/guide-installation-wordpress.html#wordpress-recent-discussions-widget).
- `[fastcomments_top_pages]` lista las publicaciones más comentadas. Consulte [Top Pages Widget](/guide-installation-wordpress.html#wordpress-top-pages-widget).

Estos widgets cargan su contenido en el navegador, por lo que muestran datos actuales en páginas servidas desde la caché de páginas de WP Engine.

#### Hacer volver a los comentaristas

FastComments notifica a los comentaristas por correo electrónico cuando alguien responde a su comentario o los menciona. Los comentaristas también pueden suscribirse a una publicación y recibir los comentarios nuevos de inmediato, en un resumen por hora o en un resumen diario. Los comentaristas con sesión iniciada ven las notificaciones bajo el ícono de campana en el widget. Consulte [Notifications](/guide-notifications.html).

Los correos de notificación son enviados por FastComments y no utilizan la configuración de correo electrónico del sitio WordPress.

Los comentarios nuevos, votos y respuestas aparecen en tiempo real para los visitantes que tienen la publicación abierta, sin recargar la página.

#### Reducir los pasos para comentar

Cuando la opción SSO del plugin está habilitada, los visitantes con sesión iniciada en WordPress pueden comentar con su cuenta de WordPress y no crean una cuenta separada. SSO se habilita en `SSO Settings` en la página del plugin FastComments. Consulte [Membership-Only Sites (SSO)](/guide-installation-wordpress.html#wordpress-membership-sites) y las notas sobre usuarios con sesión iniciada en la sección Page Cache de esta guía.

#### Encuestas

Con `Enable Polls` activado en la configuración de personalización del widget, se agrega un botón de encuesta a la barra de herramientas de comentarios. Los resultados se actualizan en tiempo real para todos los que estén viendo la publicación. Consulte la [documentación de Polls](/guide-polls.html).