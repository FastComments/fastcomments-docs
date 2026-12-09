Los comentarios se moderan en la página de FastComments [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) en lugar de en la pantalla `Comments` del administrador de WordPress. La página del plugin de FastComments en el administrador de WordPress enlaza a ella. La referencia completa es la [guía de moderación](/guide-moderation.html).

#### Elegir cuánto se revisa

El número de comentarios que necesitan revisión depende de la configuración de aprobación en la página [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings):

- `Automatically Approve Comments` muestra los comentarios tan pronto como se publican, a menos que se detecten como spam. Con esta opción desactivada, cada comentario permanece oculto hasta que un moderador lo apruebe.
- `Only Auto Approve For Approved Users` requiere la aprobación únicamente del primer comentario de un comentarista. Una vez que uno de sus comentarios ha sido aprobado, sus comentarios posteriores se muestran sin revisión.
- `Only Auto Approve Verified Comments` requiere aprobación solo para los comentarios de comentaristas que no han verificado su dirección de correo electrónico.
- `Automatically Un-Approve Flagged Comments` oculta un comentario después de que ha sido marcado por el número de lectores que establezcas, de modo que los lectores puedan eliminar un comentario antes de que un moderador lo vea.

Estas configuraciones se describen en [How Approvals Work](/guide-moderation.html#moderation-approvals) y [Flagging](/guide-moderation.html#flagging).

#### Trabajar con la cola

- Las acciones masivas aprueban, eliminan, marcan como spam o marcan como revisados todos los comentarios seleccionados. `Select All` puede extenderse a todos los comentarios que coincidan con el filtro actual, no solo a los comentarios de la página actual. Consulta [Bulk Actions](/guide-moderation.html#bulk-actions).
- Un comentarista puede ser baneado desde cualquiera de sus comentarios, por dirección de correo electrónico o por dirección IP, ya sea permanentemente o con un shadow ban. Consulta [Banning Users](/guide-moderation.html#banning-users).
- La página de moderación tiene [atajos de teclado](/guide-moderation.html#keyboard-shortcuts), [filtros](/guide-moderation.html#filters) y [búsqueda](/guide-moderation.html#search).
- Las palabras ofensivas se enmascaran automáticamente utilizando una lista negra de palabras que puedes editar. Consulta [Masking Profanity](/guide-moderation.html#profanity-mask).

Las acciones de moderación se aplican inmediatamente a los visitantes que tienen la página abierta. No es necesario purgar la caché de Pagely, porque los comentarios no forman parte del HTML almacenado en caché.

#### Moderar por correo electrónico

Los administradores y moderadores pueden recibir un correo de resumen diario, semanal o mensual. El resumen enumera los tres comentarios más recientes que necesitan revisión. Cada uno tiene enlaces para aprobarlo, marcarlo como spam o abrirlo para responder, sin necesidad de iniciar sesión primero. La frecuencia se configura en la página [Edit Notifications](https://fastcomments.com/auth/my-account/edit-notifications). Consulta [Moderation Via Email](/guide-moderation.html#moderation-via-email).

Estos correos son enviados por FastComments y no utilizan la configuración de correo electrónico del sitio de WordPress.

#### Moderar desde la publicación

Un moderador que haya iniciado sesión puede actuar sobre un comentario desde el hilo de comentarios en la propia publicación: fijar, editar, eliminar, eliminar y banear al comentarista, aprobar u ocultar, y marcar como spam o no spam. `Close Thread` en el menú en la parte superior del área de comentarios detiene los nuevos comentarios en esa publicación. Consulta [Moderation Actions From Comment Widget](/guide-moderation.html#comment-actions-from-comment-widget).

Una publicación con `Allow comments` desactivado en el editor de WordPress muestra sus comentarios existentes como de solo lectura.

#### Compartir el trabajo

- Los moderadores se añaden con un nombre y una dirección de correo electrónico en la página [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators). No necesitan una cuenta de WordPress en el sitio de Pagely. Consulta [Adding Moderators](/guide-moderation.html#moderators-adding).
- Cuando la opción SSO del plugin está habilitada, los usuarios de WordPress inician sesión en el widget de comentarios con su cuenta de WordPress. Añade tus administradores de WordPress a [Users & Administrators](https://fastcomments.com/auth/my-account/users) y tus moderadores a Comment Moderators con las mismas direcciones de correo electrónico.
- La página de moderadores muestra, para cada moderador, el número de comentarios aprobados, revisados, eliminados, editados y marcados como spam, y el número de usuarios baneados. Consulta [Moderator Stats](/guide-moderation.html#moderator-stats).
- [Moderation Groups](/guide-moderation.html#moderation-groups) limita qué comentarios ve un moderador.

#### Moderación automatizada y gestionada

[AI Agents](/guide-ai-agents.html) responden a eventos como un nuevo comentario o un umbral de marcado y pueden marcar spam, banear usuarios y escribir respuestas. Cada agente comienza en modo de prueba (dry run), en el que registra las acciones que tomaría sin tomarlas.

[Human Moderation Services](/guide-moderation.html#human-moderation-services) es la moderación de tu cola por parte de moderadores de FastComments bajo tus directrices.