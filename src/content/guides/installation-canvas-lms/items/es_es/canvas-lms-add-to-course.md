#### Cómo aparecen los comentarios en tus cursos

Una vez que la integración LTI está habilitada y la External App está instalada, FastComments funciona automáticamente según las ubicaciones que hayas configurado:

#### Vista de tarea

Si la ubicación **Assignment View** está habilitada, los comentarios aparecen automáticamente debajo de cada tarea del curso. Los estudiantes e instructores ven una sección de comentarios con hilos cuando visualizan una tarea. No se necesita configuración adicional por tarea.

Cada tarea tiene su propio hilo de comentarios independiente.

#### Botón del editor de contenido enriquecido

Si la ubicación **Editor Button** está habilitada, los instructores pueden añadir FastComments a cualquier contenido que use el Rich Content Editor:

1. Edita una **Page**, un **Quiz** o un **Announcement**.
2. En la barra de herramientas del Rich Content Editor, haz clic en el botón **FastComments**.
3. Elige un estilo de comentarios: **Comments**, **Collab Chat** o **Collab Chat + Comments**. Para los estilos Collab Chat, dale un título a la lectura y pega su texto. Consulta [Estilos de comentarios](#canvas-lms-commenting-styles).
4. Haz clic en **Add**. FastComments se incrusta en el contenido.
5. Guarda la página.

Cuando los estudiantes vean la página, el FastComments incrustado se carga con un hilo único para esa página.

**¿Ves un enlace de FastComments en su lugar?** Antes de diciembre de 2026, el botón del editor insertaba un enlace a la discusión en lugar de incrustarla. Esos enlaces siguen funcionando: los estudiantes pueden abrir la discusión desde ellos. Para incrustarla en la página, añade FastComments de nuevo con el botón del editor. El hilo incrustado es uno nuevo, así que conserva el enlace antiguo si ya tiene una discusión que los estudiantes deban seguir encontrando.

#### Módulos

Los instructores también pueden añadir FastComments como elemento de módulo, que es la forma habitual de asignar una lectura de Collab Chat:

1. Abre la página **Modules** del curso.
2. Haz clic en **+** en un módulo para añadir un elemento y elige **External Tool**.
3. Haz clic en **FastComments** en la lista.
4. Elige un estilo de comentarios y, para Collab Chat, dale un título a la lectura y pega su texto. Haz clic en **Add**.
5. Haz clic en **Add Item**. Publica el elemento cuando estés listo para que los estudiantes lo vean.

Canvas muestra el título de la página del elemento del módulo a partir del título de la lectura. Los estudiantes abren el elemento y ven la lectura, con Collab Chat adjunto.

**¿FastComments no aparece en la lista de External Tool?** La ubicación de elemento de módulo se añadió en diciembre de 2026. Canvas lee las ubicaciones de una herramienta cuando se guarda la Developer Key, por lo que las claves creadas antes de esa fecha solo ofrecen las ubicaciones Assignment View y Editor Button. Un administrador de Canvas puede añadirla abriendo **Admin > Developer Keys**, editando la clave de FastComments y guardándola de nuevo para que Canvas recargue la configuración desde tu Configuration URL. Si FastComments se instaló mediante Dynamic Registration antes de esa fecha, <a href="https://fastcomments.com/auth/my-account/help" target="_blank">contáctanos</a> y te ayudaremos a añadir la ubicación. Mientras tanto, el Editor Button ya ofrece todos los estilos de comentarios.

#### SSO automático

En cada ubicación, los estudiantes inician sesión automáticamente a través de su cuenta de Canvas. Los nombres, correos electrónicos y avatares se sincronizan mediante el lanzamiento LTI; no se necesita un inicio de sesión separado.

#### Restringir el acceso público (recomendado)

Por defecto, los datos de comentarios de FastComments son legibles públicamente. Cualquiera que pueda adivinar la URL de un hilo o un endpoint de la API puede ver sus comentarios, incluso fuera de Canvas. Para las discusiones de un curso, casi con seguridad querrás restringir la visualización solo a los estudiantes inscritos.

Abre tu <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">página de personalización del widget</a> y crea una regla con **Require SSO To View Comments** habilitado, y luego establece el nivel de seguridad en **Secure SSO** para que los hilos solo puedan cargarse mediante el lanzamiento LTI firmado.

Consulta [Proteger los hilos de comentarios con Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) para ver la guía completa, incluido cómo limitar la regla a un solo dominio o página.