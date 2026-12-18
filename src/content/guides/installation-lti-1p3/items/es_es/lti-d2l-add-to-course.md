Esta página cubre cómo añadir FastComments a un curso de Brightspace después de que un administrador haya registrado la herramienta y creado un despliegue. Si la herramienta aún no está registrada, consulte primero la guía de registro de D2L.

<div class="screenshot white-bg">
    <div class="title">FastComments incrustado como un tema de unidad en Brightspace</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-d2l-comments-in-unit.png" alt="FastComments funcionando dentro de una unidad de Brightspace, mostrando comentarios en hilo y un selector de menciones @" />
</div>

Brightspace incluye dos experiencias de creación de contenido: **Classic Content** y la **New Content Experience** (también llamada **Lessons**). Ambas exponen FastComments, pero las rutas de menú difieren. Cada sección a continuación cubre ambas cuando divergen.

#### Localizar la herramienta FastComments

La herramienta FastComments aparece en dos lugares dentro del editor de contenido de un curso:

1. El selector de actividades, al que se llega desde el botón **Add Existing** de un módulo/unidad (etiquetado **Add Existing Activities** en versiones anteriores de Brightspace). FastComments aparece directamente en el selector en las versiones actuales de Brightspace; las versiones anteriores lo anidan bajo un submenú **External Learning Tools**. Cualquiera de las dos rutas añade FastComments como un tema independiente.
2. El diálogo **Insert Stuff** dentro del editor HTML, bajo **LTI Advantage**. Esto incrusta FastComments en línea en un tema HTML mediante el flujo de deep linking de LTI.

Si FastComments no aparece en ninguno de los dos selectores, el despliegue no está habilitado para la unidad de organización que contiene el curso. Pida a su administrador de Brightspace que abra **Admin Tools** > **Manage Extensibility** > **LTI Advantage** > herramienta FastComments > **View Deployments**, abra el despliegue y añada la unidad de organización del curso (o una unidad de organización padre) bajo **Org Units**.

#### Añadir FastComments como un tema en un módulo

Classic Content:

1. Abra el curso y haga clic en **Content** en la barra de navegación.
2. Seleccione el módulo que debe contener la discusión (o cree uno mediante **Add a module**).
3. Haga clic en **Add Existing** (versiones anteriores de Brightspace: **Add Existing Activities** > **External Learning Tools**).
4. En el selector, haga clic en **FastComments**. Brightspace crea un tema en el módulo y le devuelve a la vista de contenido.
5. Haga clic en el nuevo tema. Renómbrelo con algo descriptivo como `FastComments Discussion` usando el editor de título en línea.

New Content Experience (Lessons):

1. Abra el curso y haga clic en **Content**.
2. Abra la unidad y la lección que deben contener la discusión.
3. Haga clic en **Add** > **Existing Activity** y seleccione **FastComments** (versiones anteriores de Brightspace: anidado bajo **External Learning Tools**).
4. La actividad se añade a la lección.
5. Haga clic en el título de la actividad para renombrarla.

La primera vez que cualquier usuario (instructor o estudiante) abra el tema, FastComments inicializa el hilo para ese enlace de recurso. El hilo está vinculado al ID del enlace de recurso, por lo que renombrar o mover el tema no cambia qué hilo se carga.

#### Incrustar FastComments en línea en un tema HTML

Use este flujo cuando desee que los comentarios aparezcan debajo de una lectura, un video u otro contenido dentro de la misma página del tema, en lugar de como un tema separado.

1. Abra o cree un tema HTML en el módulo/lección.
2. Haga clic en **Edit HTML** para abrir el editor HTML de Brightspace.
3. Coloque el cursor donde debe aparecer el hilo de comentarios.
4. Haga clic en el botón **Insert Stuff** (icono de pieza de rompecabezas en la barra de herramientas del editor).
5. En el diálogo Insert Stuff, desplácese hasta **LTI Advantage** y haga clic en **FastComments**.
6. FastComments solicita un estilo de comentarios. Mantenga **Comments** para un hilo de comentarios, o elija **Collab Chat** (o **Collab Chat + Comments**) y pegue una lectura para que los estudiantes la resalten y discutan en línea. Haga clic en **Add**. Vea [Estilos de comentarios](#lti-commenting-styles).
7. Brightspace regresa al editor HTML con un bloque de marcador de posición que representa el lanzamiento LTI. Haga clic en **Save and Close** en el tema.

Cuando el tema se carga, Brightspace reemplaza el marcador de posición con un iframe que lanza FastComments automáticamente vía LTI. Los estudiantes ven el hilo de discusión en línea.

Un solo tema HTML puede contener múltiples incrustaciones de FastComments con deep linking. Cada incrustación obtiene su propio hilo porque cada deep link produce un ID de enlace de recurso distinto.

#### Tema de módulo vs Quicklink en línea

Elija el enfoque de **tema de módulo** cuando:

- La discusión es la actividad principal para ese paso en el módulo.
- Desea que el tema aparezca en la tabla de contenidos de Brightspace, el seguimiento de finalización y el Class Progress.

Elija el enfoque de **incrustación en línea** cuando:

- Los comentarios deben situarse debajo de otro contenido en la misma página.
- No desea un elemento separado rastreable para la finalización en la tabla de contenidos.

#### Visibilidad, borrador y condiciones de publicación

Un nuevo tema de FastComments es visible para los estudiantes por defecto. Para ocultarlo mientras lo configura:

1. En el editor de contenido, haga clic en el título del tema (Classic) o en el menú de tres puntos de la actividad (New Content Experience).
2. Establezca el estado en **Draft** (Classic) o desactive **Visibility** (New Content Experience).

Los temas en borrador son invisibles para los estudiantes. Los instructores y los TAs aún los ven con una insignia de "Draft".

Para restringir el tema a un grupo o sección específicos:

1. Abra el tema.
2. Haga clic en el menú del título del tema > **Edit Properties In-place** (Classic) o **Edit** > **Restrictions** (New Content Experience).
3. Bajo **Release Conditions**, haga clic en **Create**.
4. Elija **Group enrollment** o **Section enrollment**, seleccione el grupo/sección y guarde.

Las condiciones de publicación se acumulan con el mapeo de roles propio de FastComments. Los estudiantes que no pueden ver el tema no obtienen un lanzamiento LTI.

#### Lo que ven los estudiantes en el primer lanzamiento

Cuando un estudiante hace clic en el tema (o carga un tema HTML con una incrustación):

1. Brightspace realiza el lanzamiento LTI 1.3 en segundo plano.
2. FastComments recibe el nombre, el correo electrónico, la URL del avatar y el rol del LMS del estudiante, y lo inicia sesión automáticamente. No hay solicitud de inicio de sesión de FastComments.
3. El hilo de comentarios para ese enlace de recurso se muestra dentro del iframe de Brightspace.

Mapeo de roles en el lanzamiento:

- El `Administrator` de Brightspace se convierte en un **admin** de FastComments para el hilo (moderación completa, eliminación, baneo y acceso de configuración).
- El `Instructor` de Brightspace se convierte en un **moderator** de FastComments (fijar, ocultar, eliminar, banear).
- Todos los demás roles (`Learner`, `TeachingAssistant`, etc.) se convierten en comentaristas estándar.

Los comentarios se atribuyen a la cuenta de Brightspace del estudiante. Si el estudiante edita su nombre o avatar en Brightspace, el siguiente lanzamiento LTI sincroniza el cambio.

#### Bloquear el acceso público (recomendado)

Por defecto, los datos de comentarios de FastComments son de lectura pública. Cualquiera que pueda adivinar la URL de un hilo o un endpoint de la API puede ver sus comentarios, incluso fuera de Brightspace. Para discusiones de curso, casi con certeza desea restringir la visualización solo a los estudiantes matriculados.

Abra su <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">página de personalización del widget</a> y cree una regla con **Require SSO To View Comments** habilitado, luego establezca el nivel de seguridad en **Secure SSO** para que los hilos solo puedan cargarse a través del lanzamiento LTI firmado.

Vea [Proteger hilos de comentarios con inicio de sesión único](/guide-customizations-and-configuration.html#sso-require-to-view-comments) para el recorrido completo, incluido cómo limitar la regla a un solo dominio o página.

#### Altura del iframe y redimensionamiento

FastComments emite el postMessage `org.imsglobal.lti.frameResize` en cada renderizado del hilo y en los cambios de contenido (nuevo comentario, expandir respuestas). Brightspace escucha este mensaje y ajusta la altura del iframe para que el hilo no se recorte y no muestre una barra de desplazamiento interna.

Si el iframe permanece a una altura fija corta:

- Confirme que el curso se carga sobre HTTPS. El listener de postMessage de Brightspace rechaza los frames de contenido mixto.
- Confirme que ninguna extensión del navegador está bloqueando el canal de postMessage.
- Para incrustaciones en línea en un tema HTML, el HTML circundante no debe envolver el iframe en un contenedor de altura fija. Elimine cualquier `style="height: ..."` en línea del elemento padre.

#### Peculiaridades específicas de Brightspace

**La herramienta no aparece en el selector Add Existing.** El despliegue no está habilitado para la unidad de organización de este curso. Un administrador necesita añadir la unidad de organización (o una padre) a la lista **Org Units** del despliegue. El registro de la herramienta por sí solo no es suficiente; el despliegue define qué cursos ven la herramienta.

**Discrepancia de `deployment_id` en el lanzamiento.** FastComments fija con TOFU el primer `deployment_id` que ve para un registro. Si un administrador elimina el despliegue original y crea uno nuevo, los lanzamientos desde el nuevo despliegue se rechazan con un error de discrepancia de despliegue. La solución es volver a registrar FastComments (genere una nueva URL de registro (<a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">consígala aquí</a>) y ejecute Dynamic Registration de nuevo); el registro de configuración antiguo se reemplaza.

**La herramienta se lanza pero muestra "Invalid LTI launch".** El curso está en una estructura de tenant/org diferente a la que cubre el despliegue, o el despliegue fue deshabilitado después del registro. Vuelva a verificar el interruptor **Admin Tools** > **Manage Extensibility** > **LTI Advantage** > FastComments > **Enabled** y la lista de unidades de organización del despliegue.

**Nombres y roles ausentes dentro de FastComments.** Brightspace envía los lanzamientos LTI con claims de Names and Role Provisioning Services (NRPS). Si un curso fue actualizado desde un enlace LTI 1.1 antiguo, el lanzamiento carece de los claims `name` y `email`. Vuelva a añadir el tema de FastComments mediante **Add Existing** (no migre el enlace antiguo) para que el lanzamiento use LTI 1.3.

**La incrustación muestra una pantalla de inicio de sesión en lugar de SSO automático.** El tema HTML se insertó como un `<iframe>` simple apuntando a FastComments en lugar de mediante **Insert Stuff** > **LTI Advantage**. Los iframes simples omiten el lanzamiento LTI y llevan a los usuarios a la página pública de FastComments. Elimine el iframe y vuelva a insertarlo mediante el flujo de Insert Stuff.