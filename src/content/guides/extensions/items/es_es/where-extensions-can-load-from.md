El widget de comentarios solo carga una extensión cuando su script proviene de un lugar que tu cuenta permite. De lo contrario, la extensión se omite y el
resto del widget se carga normalmente.

Una extensión se carga cuando su `path` es uno de los siguientes:

- En un dominio configurado para tu cuenta, en la página <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">My Domains</a>.
- Un script que añadiste a tus scripts permitidos.
- En un dominio que añadiste a tus dominios permitidos, o en un subdominio de este.
- En `localhost`, para desarrollo.

#### Permitir Scripts y Dominios

Si alojas tus extensiones en un lugar distinto a tu propio sitio, por ejemplo en un CDN, añade ese lugar en la
página <a href="https://fastcomments.com/auth/my-account/extension-sources" target="_blank">Extension Sources</a>. Esta página no está en el
menú del panel de control. También puedes encontrarla escribiendo `extension` en el cuadro de búsqueda en la parte superior del panel de control. Debes ser un administrador de la cuenta
para abrirla.

[app-screenshot-start url='/auth/my-account/extension-sources'; selector = '.content'; alt='Página Extension Sources con una lista de scripts permitidos y una lista de dominios permitidos, cada una con un campo para añadir otro'; title='Extension Sources' app-screenshot-end]

Hay dos listas:

- **Allowed Scripts** permite un script por su dirección `https` completa, como `https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js`.
  La cadena de consulta se ignora, por lo que aún puedes añadir algo como `?v=2` al `path` para evitar las cachés.
- **Allowed Domains** permite todos los scripts de un dominio y sus subdominios, como `static.example.com`.

Cada lista puede tener hasta 100 entradas. No se facturan como dominios, y el widget de comentarios no puede usarse en ellos a menos que también estén
configurados en My Domains.

Los cambios pueden tardar hasta un minuto en surtir efecto.

#### CDNs Públicos

Las extensiones pueden leer y modificar todo en el widget de comentarios, así que solo permite lugares de confianza.

Los CDNs públicos y los hosts de archivos como `cdn.jsdelivr.net`, `unpkg.com` y `raw.githubusercontent.com` no pueden añadirse como dominio, porque cualquiera
puede publicar un script allí. En su lugar, añade la dirección de tu script a Allowed Scripts, e incluye una versión en ella si el CDN lo admite.

#### Usar la API

Ambas listas forman parte del objeto `Tenant`, como `allowedExtensionScripts` y `allowedExtensionDomains`. Puedes configurarlas
al <a href="/guide-api.html#tenant-post">crear</a> o <a href="/guide-api.html#tenant-patch">actualizar</a> un tenant.

#### Mi Extensión No Se Carga

Comprueba que:

- El `path` comienza con `https://`.
- El dominio en el `path` está configurado para tu cuenta, o el script o su dominio está listado en la página Extension Sources.
- El `tenantId` en la configuración del widget es la cuenta donde lo añadiste.
- La dirección en Allowed Scripts tiene la misma ruta que la que usas, incluyendo mayúsculas y minúsculas.