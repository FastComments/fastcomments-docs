SSO, o inicio de sesión único (single-sign-on), es un conjunto de convenciones que permiten que usted o sus usuarios usen FastComments sin tener que crear otra cuenta.

Asumiendo que no permite comentarios anónimos, se requiere una cuenta para comentar con FastComments. Hacemos que este proceso de registro sea muy fácil: el usuario solo deja su correo electrónico al comentar.
Sin embargo, entendemos que incluso eso es una fricción extra que algunos sitios quieren evitar.

Podemos reducir esa fricción teniendo un único flujo de inicio de sesión para todo su sitio.

### ¿Cómo lo consigo?
Todos los tipos de cuenta tienen actualmente acceso a SSO. Sin embargo, el número máximo de usuarios SSO variará según su paquete. Al igual que con otras funciones, los planes Plus, Business y Pro y superiores ofrecen soporte directo de desarrollo.

Comparemos las opciones y luego entremos en los detalles de cada una.

### Migración de usuarios y comentarios

Al migrar desde una plataforma con SSO como Disqus, ya tendrá usuarios y sus comentarios.

Los comentarios se importan como parte de su migración, ya sea mediante la API, nuestra interfaz de importación (Import UI) o el soporte al cliente. La interfaz de importación es la opción preferida si es compatible con la plataforma desde la que
está migrando, ya que incorpora manejo de errores, extracción y subida de avatares y medios, y un sistema de monitoreo de trabajos por lotes.

Los usuarios en sí se añaden automáticamente la primera vez que se visualizan los hilos de comentarios. Alternativamente, pueden añadirse previamente mediante la API, pero este trabajo no tiene
muchas ventajas.

Si los comentarios se importan y los usuarios SSO no se añaden manualmente mediante la API, los comentarios se migrarán automáticamente a la cuenta del usuario la primera
vez que se cree esta, cuando visualice cualquier hilo de comentarios. Luego podrán gestionar, editar y eliminar los comentarios que escribieron originalmente.

La migración automática se realiza mediante correo electrónico o nombre de usuario. Algunas plataformas no proporcionan correos electrónicos en la exportación, como Disqus, por lo que en ese caso recurrimos al nombre de usuario.
- Mientras pase un nombre de usuario coincidente y un correo electrónico en el payload SSO, añadiremos el correo electrónico a los objetos de comentario individuales para que las notificaciones y las menciones funcionen.

Si desea importar sus comentarios y usuarios a la vez, trabaje con el soporte para migrar los comentarios a las cuentas respectivas de los usuarios después de que los usuarios se importen
mediante la API.

Así que, para resumir, el camino más fácil para la migración es:

1. Importar los comentarios.
   1. Los avatares y otros medios se migran automáticamente si usa la interfaz de importación en `Manage Data -> Imports`.
2. Configurar SSO Seguro o SSO Simple.
3. Dejar que la migración ocurra por usuario automáticamente cuando inicien sesión por primera vez.
   1. Esto normalmente añade menos de un segundo al tiempo de carga de la página si el usuario tiene menos de 50k comentarios.

### Usuarios de WordPress
Si está usando nuestro <a href="https://wordpress.org/plugins/fastcomments/" target="_blank">plugin de WordPress</a>, ¡no hay código que escribir! Simplemente vaya a la página de administración del plugin, haga clic en SSO Settings y luego en Enable.

Esto lo llevará a un asistente de un solo clic que creará su clave de API, la enviará a su instalación de WordPress y activará SSO. Hemos consolidado esto en un solo clic de botón para usted.

Tenga en cuenta que si está instalando el plugin por primera vez, tendrá que completar el proceso de configuración antes de ver la página de administración con el botón SSO Settings.

#### SSO de WordPress - Moderadores

Tenga en cuenta que actualmente, para que la insignia de "Moderator" aparezca junto a sus moderadores cuando comentan con el plugin de FastComments para WordPress,
también deben estar añadidos como Moderadores en el panel de control de FastComments y tener su correo electrónico verificado.

### Integraciones personalizadas

Para integraciones personalizadas, hay dos opciones.

### Opción Uno - SSO Seguro

Con SSO Seguro, FastComments sabe que el usuario que comenta, vota y lee comentarios es un usuario real de su sitio.

Mientras cree un payload válido, el usuario siempre tendrá una experiencia de comentarios fluida.

Con SSO Seguro, el payload SSO se crea **del lado del servidor** usando autenticación HMAC y luego se pasa al widget en el **cliente**.

Con SSO Seguro, la cuenta del usuario está **completamente separada** del resto de la base de usuarios de FastComments. Esto significa que si tenemos dos socios,
la Compañía A y la Compañía B, cada una puede tener un usuario SSO con el nombre de usuario "Bob".

#### Requisitos
- Conocimientos básicos de desarrollo de backend.
- Conocimientos básicos sobre el manejo de claves de API secretas.
- Conocimientos básicos de desarrollo de API o renderizado del lado del servidor.

#### Pros
- Seguro.
- Experiencia de comentarios fluida.

#### Contras
- Requiere desarrollo de backend.

#### Actualización de datos del usuario

Con SSO Seguro, cada vez que pase el payload del usuario sso, actualizaremos su usuario con la información más reciente. Por ejemplo, si
el usuario tiene el nombre de usuario `X` y usted pasa `Y` en el payload SSO, su nombre de usuario pasará a ser `Y`.

Si desea eliminar valores usando este enfoque, establézcalos en `null` (no `undefined`).

#### API de SSO Seguro

También proporcionamos una API para interactuar con los usuarios SSO. Vea [la documentación](/guide-api.html#sso-user-structure).

Tenga en cuenta que al usar SSO Seguro, los usuarios se crean automáticamente en segundo plano al cargar la página. No tiene que importar sus usuarios de forma masiva.

### Opción Dos - SSO Simple

La alternativa al SSO Seguro es simplemente pasar la información del usuario al widget de comentarios.

Proporcionar un correo electrónico con SSO Simple no es obligatorio, pero sin él sus comentarios se mostrarán como "Unverified".

<sup>¡Nota!</sup> Desde principios de 2022, los nombres de usuario con SSO Simple no necesitan ser únicos en todo FastComments.com.

Idealmente, SSO Simple solo debería elegirse cuando se desarrolla en una plataforma que no proporciona acceso al backend.

#### Requisitos
- Conocimientos básicos de desarrollo del lado del cliente.
- Hay que conocer al menos el correo electrónico del usuario.

#### Pros
- Simple.
- Toda la actividad sigue siendo verificada.
- El usuario nunca introduce su nombre de usuario o correo electrónico.

#### Contras
- Menos seguro que SSO Seguro, ya que el payload del lado del cliente podría manipularse para convertirse en cualquier usuario.

#### API de SSO Simple

Los usuarios creados automáticamente mediante el flujo de SSO Simple se almacenan como objetos `SSOUser`. Se puede acceder a ellos y gestionarlos mediante la API `SSOUser`. Vea [la documentación](/guide-api.html#sso-user-structure).