Esta guía cubre cómo añadir FastComments a un curso de Moodle 4.x después de que un administrador del sitio haya registrado la herramienta y la haya configurado para mostrarse en el selector de actividades. Si FastComments aún no está registrado, consulte primero la guía de registro de Moodle.

#### Abrir el curso en modo de edición

1. Inicie sesión en Moodle como Profesor con permisos de edición (o un rol superior) para el curso.
2. Abra el curso.
3. Active el **Modo edición** usando el interruptor en la esquina superior derecha del encabezado del curso.

Moodle 4.x reemplazó el antiguo desplegable "Añadir una actividad o recurso" que usaba 3.x con un diálogo de selector de actividades a pantalla completa. Moodle 4.5 mantiene el mismo selector pero añade una fila de favoritos (estrellas) en la parte superior, por lo que fijar FastComments una vez hace que sea más rápido acceder a él en secciones posteriores.

#### Añadir la actividad FastComments

1. Desplácese hasta la sección del curso (tema o semana) donde pertenece la discusión.
2. Haga clic en **Añadir una actividad o recurso** en la parte inferior de esa sección.
3. En el diálogo del selector, seleccione **FastComments**. Si no lo ve, vaya a la sección de problemas conocidos más abajo.

Se abre el formulario de configuración de la actividad. Los campos que importan:

- **Nombre de la actividad** (obligatorio). Se muestra en la página del curso y en el libro de calificaciones. Ejemplo: `Week 3 Discussion`.
- **Descripción de la actividad**. Texto de introducción opcional que se muestra encima del hilo de comentarios.
- **Mostrar la descripción en la página del curso**. Marque esta opción si desea que la descripción sea visible sin hacer clic en la actividad.
- **Herramienta preconfigurada**. Establecida en `FastComments` (seleccionada automáticamente cuando se lanza desde el selector). No la cambie.
- **Contenedor de lanzamiento**. Establecido en **Nueva ventana**. Consulte la sección de problemas conocidos para saber por qué "Misma ventana" falla en algunas instalaciones de Moodle.
- **URL de la herramienta**, **Clave pública**, **Secreto compartido**, **Parámetros personalizados**. Déjelos en blanco. El Registro Dinámico los gestionó a nivel del sitio.

Desplácese hasta la parte inferior y haga clic en **Guardar y volver al curso** (o **Guardar y mostrar** para abrir la actividad de inmediato).

La actividad aparece como una fila en la sección con el icono de FastComments. Los estudiantes hacen clic en la fila para abrir el hilo de comentarios.

#### Incrustar FastComments en línea con el editor

Para un hilo dentro de una Página, capítulo de Libro, Lección o cualquier otro recurso que use el editor Atto o TinyMCE:

1. Abra el recurso en modo de edición.
2. Coloque el cursor donde debe aparecer el hilo.
3. En la barra de herramientas del editor, haga clic en el botón **LTI** / **Herramienta externa**. En Atto está etiquetado como "Insertar contenido LTI Advantage". En TinyMCE (predeterminado en Moodle 4.3+) está bajo el menú **Más** como **Herramientas externas**.
4. Elija **FastComments** de la lista de herramientas.
5. FastComments solicita un estilo de comentarios. Mantenga **Comments** para un hilo de comentarios, o elija **Collab Chat** (o **Collab Chat + Comments**) y pegue una lectura para que los estudiantes la resalten y discutan en línea. Haga clic en **Add**. Consulte [Estilos de comentarios](#lti-commenting-styles).
6. El editor inserta un bloque de marcador de posición LTI. Guarde el recurso.

Cada instancia incrustada es un hilo distinto identificado por el ID del elemento de contenido de deep-link, por lo que una Página con tres incrustaciones de FastComments obtiene tres hilos independientes.

#### Restringir el acceso y configuración de grupos

Las configuraciones estándar de actividades de Moodle se aplican a las actividades de FastComments:

- **Ajustes comunes de módulo** > **Modo de grupo**. Establecer esto en **Grupos separados** o **Grupos visibles** no divide FastComments en hilos por grupo por sí solo. El modo de grupo de Moodle solo filtra el libro de calificaciones y la lista de miembros. Para ejecutar un hilo separado por grupo, añada una actividad de FastComments por grupo y use **Restringir el acceso** para delimitar cada una.
- **Restringir el acceso** > **Añadir restricción**. Admite las condiciones estándar de Moodle: **Fecha**, **Calificación**, **Grupo**, **Agrupamiento**, **Perfil de usuario** y conjuntos de restricciones anidados. Use **Grupo** para bloquear una actividad de FastComments a un solo grupo.
- **Finalización de la actividad**. Establezca **El estudiante debe ver esta actividad para completarla** si desea el seguimiento de finalización. FastComments actualmente no informa de un evento de finalización a Moodle más allá del lanzamiento.

#### Mapeo de roles

FastComments lee la claim `roles` de LTI que Moodle envía en cada lanzamiento y la mapea de la siguiente manera:

- Moodle **Manager** o **Site administrator** -> FastComments **admin**
- Moodle **Editing teacher** o **Non-editing teacher** -> FastComments **moderator**
- Moodle **Student** -> FastComments **commenter**
- Moodle **Guest** -> solo lectura

Los administradores pueden eliminar cualquier comentario, banear usuarios y editar la configuración del hilo. Los moderadores pueden eliminar y aprobar comentarios dentro del hilo al que accedieron. Los roles personalizados de Moodle heredan el mapeo del arquetipo del que fueron clonados.

#### Lo que ven los estudiantes

Los estudiantes hacen clic en la actividad de FastComments (o se desplazan hasta el bloque incrustado dentro de una Página o Libro). Moodle envía su identidad a FastComments mediante el lanzamiento LTI:

- Sin pantalla de inicio de sesión. FastComments los autentica usando la cuenta de Moodle.
- Su nombre para mostrar, correo electrónico y avatar provienen de Moodle.
- El hilo está delimitado a `(sitio de Moodle, curso, ID de enlace de recurso)`, por lo que la misma actividad duplicada en otro curso obtiene un hilo nuevo.
- Las respuestas en hilo, las votaciones y las notificaciones funcionan igual que en un hilo de FastComments independiente.

#### Bloquear el acceso público (recomendado)

Por defecto, los datos de comentarios de FastComments son de lectura pública. Cualquiera que pueda adivinar la URL de un hilo o un endpoint de la API puede ver sus comentarios, incluso fuera de Moodle. Para discusiones de curso, casi con certeza querrá restringir la visualización solo a los estudiantes matriculados.

Abra su <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">página de personalización del widget</a> y cree una regla con **Require SSO To View Comments** habilitado, luego establezca el nivel de seguridad en **Secure SSO** para que los hilos solo puedan cargarse a través del lanzamiento LTI firmado.

Consulte [Proteger hilos de comentarios con inicio de sesión único](/guide-customizations-and-configuration.html#sso-require-to-view-comments) para el recorrido completo, incluido cómo delimitar la regla a un solo dominio o página.

#### Problemas conocidos de Moodle

**FastComments no aparece en el selector de actividades.** El administrador del sitio registró la herramienta pero no estableció **Tool configuration usage** en **Show in activity chooser and as a preconfigured tool**. Corrija esto en **Administración del sitio** > **Plugins** > **Módulos de actividad** > **Herramienta externa** > **Gestionar herramientas** > icono de engranaje en la tarjeta de FastComments.

**El lanzamiento falla o muestra un marco en blanco cuando está configurado en "Misma ventana".** Las cookies de sesión de Moodle usan `SameSite=Lax` por defecto, y algunos navegadores las eliminan en la solicitud POST entre sitios que LTI 1.3 usa para regresar de FastComments. Establezca el **Contenedor de lanzamiento** en **Nueva ventana** en la actividad. Este es un requisito estricto para FastComments incrustado dentro de una Página o Libro, ya que la ruta de lanzamiento incrustada por el editor siempre abre una nueva ventana.

**La claim `iss` es la URL del sitio de Moodle, no un ID de inquilino.** FastComments usa la URL del sitio de Moodle (el valor de configuración `wwwroot`) como emisor LTI. Si su instancia de Moodle se muda a un nuevo dominio o cambia `wwwroot`, los hilos de FastComments existentes permanecen vinculados al emisor antiguo y no coincidirán con los nuevos lanzamientos. Vuelva a registrar la herramienta con la nueva URL y migre los hilos a través de la administración de FastComments si es necesario.

**Copia de seguridad y restauración de actividades.** Hacer una copia de seguridad de un curso y restaurarlo en un curso nuevo crea nuevos IDs de enlace de recurso, por lo que las actividades de FastComments restauradas comienzan con hilos vacíos. El curso original conserva los hilos originales. Este es el comportamiento previsto, no un error.

**TinyMCE predeterminado en Moodle 4.5.** Moodle 4.5 incluye TinyMCE como editor predeterminado para las nuevas instalaciones. El botón de Herramienta externa está bajo el menú **Más** (`...`) en lugar de la barra de herramientas principal. Los sitios antiguos que se actualizaron desde 4.1 mantienen Atto a menos que un administrador haya cambiado el valor predeterminado.