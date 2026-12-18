Una vez que FastComments está registrado en la plataforma, los instructores lo añaden al contenido del curso usando los flujos estándar de herramientas externas de la plataforma. Esta página cubre Sakai 23.x y Schoology Enterprise.

#### Restringir el acceso público (Recomendado)

Por defecto, los datos de comentarios de FastComments son de lectura pública en ambas plataformas. Cualquiera que pueda adivinar la URL de un hilo o su endpoint de API puede ver sus comentarios, incluso fuera de Sakai o Schoology. Para discusiones de curso casi seguro querrá restringir la visualización solo a los estudiantes inscritos.

Abra su <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">página de personalización del widget</a> y cree una regla con **Require SSO To View Comments** habilitado, luego establezca el nivel de seguridad en **Secure SSO** para que los hilos solo puedan cargarse a través del lanzamiento LTI firmado.

Consulte [Proteger hilos de comentarios con inicio de sesión único](/guide-customizations-and-configuration.html#sso-require-to-view-comments) para ver la guía completa, incluido cómo limitar la regla a un solo dominio o página.

#### Sakai

**1. Añadir FastComments a un sitio**

El mantenedor del sitio habilita la herramienta por sitio:

1. Abra el sitio y haga clic en **Site Info** en la navegación izquierda.
2. Haga clic en **Manage Tools**.
3. Desplácese hasta la lista **External Tools** y active **FastComments**.
4. Haga clic en **Continue**, revise la lista de herramientas y luego haga clic en **Finish**.

FastComments ahora aparece como un elemento de navegación izquierda en el sitio.

**2. Reordenar la entrada de navegación izquierda**

Vaya a **Site Info** > **Tool Order**. Arrastre **FastComments** a la posición deseada y haga clic en **Save**. También puede renombrar la etiqueta de navegación y ocultarla a los estudiantes desde esta pantalla.

**3. Insertar en línea en una página de Lessons**

Para colocar FastComments directamente dentro de una página de Lessons en lugar de como una herramienta independiente de navegación izquierda:

1. Abra la herramienta **Lessons** en el sitio.
2. Haga clic en **Add Content** > **Add External Tool**.
3. Seleccione **FastComments** de la lista.
4. Si FastComments anunció Deep Linking durante el registro, Sakai abre el selector de estilo de comentarios de FastComments: mantenga **Comments**, o elija **Collab Chat** (o **Collab Chat + Comments**) y pegue una lectura, luego haga clic en **Add**. Si Deep Linking no fue anunciado, Sakai inserta un enlace de lanzamiento predeterminado con comentarios.
5. Guarde el elemento de Lessons.

Cada instancia incrustada obtiene su propio hilo, delimitado a ese enlace de recurso.

**4. Ajustes de permisos para el acceso de estudiantes**

Sakai controla los lanzamientos de herramientas externas mediante Realms. Para confirmar que los estudiantes pueden lanzar FastComments:

1. Inicie sesión como administrador de Sakai y abra **Administration Workspace** > **Realms**.
2. Abra el realm relevante (por ejemplo, `!site.template.course` o el realm del sitio específico).
3. Confirme que el rol `access` tiene `lti.launch` habilitado y que los permisos de rol en el grupo **external.tools** están otorgados.
4. Guarde el realm.

Para anulaciones a nivel de sitio, el mantenedor puede ajustar la visibilidad de la herramienta por rol desde **Site Info** > **Tool Order** ocultando o mostrando FastComments por rol.

**5. Lo que ven los estudiantes**

Los estudiantes hacen clic en el elemento de navegación izquierda de FastComments (o se desplazan hasta el bloque de Lessons incrustado) y llegan directamente a la vista de comentarios en hilo. El SSO es automático: Sakai envía la identidad del usuario en el lanzamiento LTI y FastComments los inicia sesión con su cuenta de Sakai.

Mapeo de roles:

- Sakai `Instructor` -> moderador de FastComments
- Sakai `Admin` (administrador en Administration Workspace) -> administrador de FastComments
- Sakai `Student` / `access` -> comentarista de FastComments

**6. Problemas comunes de Sakai**

- **La herramienta no es visible en Manage Tools.** Si FastComments no aparece en la lista de External Tools, el administrador de Sakai debe abrir el registro de herramientas (**Administration Workspace** > **External Tools** > **FastComments**) y establecer **Stealthed** en `false`. Las herramientas stealthed están ocultas del selector de Manage Tools por sitio.
- **Lanzamientos fallidos en navegadores con sesión compartida.** El token CSRF del portal de Sakai está vinculado a la sesión del navegador. Si un estudiante tiene sesión iniciada en dos sitios Sakai en pestañas diferentes o tiene una sesión obsoleta, el lanzamiento devuelve un 403. Solución: cierre otras pestañas de Sakai, cierre sesión, vuelva a iniciarla y relance. Los administradores también pueden aumentar `sakai.csrf.token.cache.ttl` si esto ocurre en todo el clúster.
- **Incrustación en marco.** Confirme que `lti.frameheight` en `sakai.properties` sea lo suficientemente grande (600 o superior) para que el hilo de comentarios no se recorte dentro de una página de Lessons.

#### Schoology

Schoology Enterprise tiene dos escenarios de instalación. Confirme cuál aplica antes de añadir la herramienta a un curso.

**1. Dos escenarios de instalación**

- **(a) Instalación a nivel Enterprise.** El Administrador del Sistema de Schoology instaló FastComments a nivel de organización y lo asignó a todos los cursos o a plantillas de curso específicas. Los instructores omiten la instalación y van directamente a "Add Materials".
- **(b) Autoinstalación del instructor.** El instructor instala la herramienta en un solo curso desde **Course Options** > **External Tools** > **Install LTI Apps**. La autoinstalación requiere que el Administrador del Sistema haya aprobado primero la aplicación FastComments a nivel de organización.

**2. Añadir FastComments como material del curso**

Dentro del curso:

1. Abra el curso y vaya a **Materials**.
2. Haga clic en **Add Materials** > **Add File/Link/External Tool**.
3. Elija **External Tool**.
4. Seleccione **FastComments** de la lista de herramientas registradas.
5. Establezca un **Name** (esto es lo que ven los estudiantes en la lista de materiales) y una **Description** opcional.
6. Deje **Enable Grading** (paso de calificaciones) **DESACTIVADO**. FastComments no reporta calificaciones de vuelta a Schoology, por lo que habilitar el paso de calificaciones crea una columna vacía en el libro de calificaciones.
7. Haga clic en **Submit**.

El material ahora aparece en la lista de materiales del curso y abre el hilo de FastComments al hacer clic.

**3. Incrustación en línea mediante el editor de texto enriquecido**

Si el Administrador del Sistema habilitó la ubicación de Deep Linking para FastComments durante el registro, los instructores pueden incrustar el hilo de comentarios dentro de cualquier campo de texto enriquecido (instrucciones de tareas, cuerpos de páginas, temas de discusión):

1. Abra el editor de texto enriquecido en la página de destino.
2. Haga clic en el icono **External Tool** (pieza de rompecabezas) en la barra de herramientas.
3. Elija **FastComments**.
4. En el selector de estilo de comentarios de FastComments, mantenga **Comments** o elija un estilo Collab Chat y pegue una lectura, luego haga clic en **Add**. Consulte [Estilos de comentarios](#lti-commenting-styles).
5. Guarde la página.

Si el botón External Tool no aparece en el editor de texto enriquecido, Deep Linking está deshabilitado para esta herramienta en este tenant. Consulte los problemas comunes a continuación.

**4. Visibilidad y asignaciones por sección**

Schoology delimita la disponibilidad de la herramienta por sección a través de Course Options:

1. Desde el curso, haga clic en **Course Options** > **External Tools**.
2. Para cada aplicación LTI instalada, usted controla si está disponible para todas las secciones del curso o para secciones específicas.
3. Para restringir FastComments a ciertas secciones, desmarque las secciones que no deberían ver la herramienta.
4. El acceso a nivel de sección también controla qué secciones ven la entrada **Add Materials** > **External Tool** para FastComments.

**5. Lo que ven los estudiantes**

Los estudiantes hacen clic en el material de FastComments (o se desplazan hasta la incrustación en línea) y llegan a la discusión en hilo. El SSO es automático a través del lanzamiento LTI de Schoology con su cuenta de Schoology.

Mapeo de roles:

- Schoology `Administrator` -> administrador de FastComments
- Schoology `Instructor` -> moderador de FastComments
- Schoology `Student` -> comentarista de FastComments

**6. Problemas comunes de Schoology**

- **Solo Enterprise.** Las cuentas personales y gratuitas de Schoology no pueden instalar herramientas LTI 1.3. Si su tenant está en el nivel gratuito, la opción **External Tools** está ausente de Course Options. Actualice a Schoology Enterprise para usar FastComments.
- **Deep Linking deshabilitado por defecto del tenant.** Algunos tenants de Schoology restringen la ubicación de Deep Linking a nivel de organización. Cuando este es el caso, los instructores solo ven el flujo **Add Materials** > **External Tool** y no el botón External Tool en el editor de texto enriquecido. Para habilitar la incrustación en línea, el Administrador del Sistema va a **System Settings** > **Integration** > **LTI 1.3** > **FastComments** y habilita la ubicación **Content Item / Deep Linking**, luego guarda.
- **Anulación de asignación por sección.** Si FastComments está asignado a nivel de enterprise pero el instructor no puede verlo en **Add Materials**, la sección del curso está excluida en la asignación a nivel de organización. Pida al Administrador del Sistema que añada la sección a la asignación de la aplicación FastComments.
- **Nombre del material vs. identidad del hilo.** Renombrar el material en Schoology no mueve el hilo de comentarios. Los hilos se indexan por el ID del enlace de recurso LTI, por lo que un cambio de nombre mantiene el mismo hilo; eliminar y recrear el material crea un hilo nuevo y vacío.