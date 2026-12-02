Las apps de itslearning amplían el menú **Add** de un curso, y los recursos creados con una app pueden añadirse a un plan.

#### Añadir FastComments a un plan

1. Abra el curso y haga clic en el título del plan. Si el plan no está en la página principal del curso, búsquelo en la pestaña **Plans**.
2. En la sección **Resources and activities**, haga clic en **Add**.
3. Haga clic en **Show all** para listar todos los tipos de recursos disponibles para usted.
4. Seleccione **FastComments**.
5. En la configuración de **Visibility** del plan y en la configuración del recurso, active **Visible for students**.

Los recursos añadidos desde la pestaña **Resources** del curso en lugar de desde un plan no se añaden a un plan.

#### Identidad del hilo

Cada recurso de FastComments tiene su propio hilo de comentarios, identificado por el ID del enlace de recurso LTI.
#### Restringir el acceso público (recomendado)

Por defecto, los datos de comentarios de FastComments son de lectura pública. Cualquiera que pueda adivinar la URL de un hilo o su endpoint de API puede ver sus comentarios, incluso fuera de itslearning. Para discusiones de cursos, restrinja la visualización a los usuarios que inicien FastComments desde itslearning.

Abra su <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">página de personalización del widget</a> y cree una regla con **Require SSO To View Comments** habilitado, luego establezca el nivel de seguridad en **Secure SSO** para que los hilos solo puedan cargarse a través del lanzamiento LTI firmado.

Consulte [Proteger hilos de comentarios con inicio de sesión único](/guide-customizations-and-configuration.html#sso-require-to-view-comments) para ver la guía completa, incluido cómo limitar la regla a un solo dominio o página.