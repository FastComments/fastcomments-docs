PressCACHE es la caché de páginas basada en NGINX de Pagely. El widget de FastComments se renderiza en el navegador del visitante: el HTML en caché contiene un elemento `<div id="fastcomments-widget">` y un script que se carga desde `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` para cuentas de la UE). Para los visitantes que no han iniciado sesión en WordPress, la configuración del widget en la página identifica solo la entrada, por lo que la misma página en caché puede servirse a todos ellos. Los comentarios nuevos aparecen sin necesidad de purgar la caché.

#### Purgar la caché después de la activación

Las páginas almacenadas en caché antes de que se activara el plugin todavía contienen la sección de comentarios anterior del tema. PressCACHE [purga automáticamente las páginas relevantes](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work) cuando se modifica o publica una entrada, pero activar un plugin no modifica ninguna entrada. Purga todas las páginas en caché una vez que finalice la configuración de FastComments, utilizando uno de los métodos de las [instrucciones de purga](https://support.pagely.com/hc/en-us/articles/200236950-How-Do-I-Purge-All-the-Cached-Pages-Assets-for-My-Site) de Pagely:

- Administración de WordPress: haz clic en `Pagely`, luego en `App Dashboard` y pulsa `Purge All Caches + CDN`.
- Panel de control Atomic: haz clic en `Apps` en el menú lateral, selecciona la aplicación, haz clic en el icono de CDN debajo del nombre de la aplicación y haz clic en `Purge Cache`. La fecha de `Last Purged` se actualiza a la hora actual.
- WP-CLI por SSH, desde el directorio raíz del sitio ([Clearing Your WordPress Site's Cache with WP-CLI](https://support.pagely.com/hc/en-us/articles/360030638852-Clearing-Your-WordPress-Site-s-Cache-with-WP-CLI)):

[inline-code-attrs-start title = 'Purgar la caché de páginas y el CDN de Pagely'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp pagely purge-nginx '*'
wp pagely purge-cdn
[inline-code-end]

#### Usuarios conectados y SSO

Cuando la opción SSO del plugin está habilitada, cada página incluye una carga útil de SSO para el usuario de WordPress que ha iniciado sesión. PressCACHE no sirve páginas en caché a los visitantes que han iniciado sesión en WordPress ([What Is PressCACHE and How Does It Work](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work)), por lo que una página que contiene la carga útil de SSO de un usuario no se sirve a otro visitante.

Pagely puede configurar [claves de caché personalizadas](https://support.pagely.com/hc/en-us/articles/26510177053339-Does-Pagely-Allow-Custom-Caching-Rules), incluida una clave que sirve páginas en caché a los usuarios conectados. No utilices una regla que almacene en caché páginas para usuarios conectados mientras el SSO de FastComments está habilitado.

#### PressCDN

[PressCDN](https://support.pagely.com/hc/en-us/articles/360006614192-PressCDN) entrega los recursos estáticos del sitio, como CSS, JavaScript, imágenes y fuentes. El script de FastComments y las solicitudes de API del widget van a los servidores de FastComments, no al dominio del sitio, por lo que PressCDN no los almacena en caché.