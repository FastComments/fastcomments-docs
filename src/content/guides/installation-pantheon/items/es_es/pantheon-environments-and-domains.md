#### Dominios de plataforma

Cada entorno de Pantheon se sirve en un dominio de plataforma:

- Dev: `dev-<site>.pantheonsite.io`
- Test: `test-<site>.pantheonsite.io`
- Live: `live-<site>.pantheonsite.io`
- Multidev: `<env>-<site>.pantheonsite.io`

FastComments solo se carga en los dominios que están listados en la [página de configuración de dominios](https://fastcomments.com/auth/my-account/configure-domains) de tu cuenta. Añade el dominio personalizado del sitio Live, y cada dominio de plataforma en el que visualices el sitio con FastComments habilitado.

#### Código y contenido entre entornos

El código sube de Dev a Test a Live mediante despliegues. El contenido baja: cada entorno tiene su propia base de datos y sus propios archivos, y Test y Dev pueden actualizarse con una copia de la base de datos de Live. Por lo tanto, el plugin o módulo de FastComments tiene que activarse o habilitarse en cada entorno, y sus ajustes se almacenan por entorno.

Cuando Test o Dev recibe una copia de la base de datos de Live, la copia incluye los ajustes de FastComments guardados en Live.

#### Hilos de comentarios en Dev y Test

El hilo de comentarios de una página se identifica por ID de contenido, no por dominio. El plugin de WordPress usa el ID de la entrada, y el módulo de Drupal usa `drupal-<entity type>-<entity ID>` a menos que el campo establezca un identificador personalizado. Cuando Dev o Test tiene una copia de la base de datos de Live y usa la misma cuenta de FastComments, una entrada en Dev o Test muestra el mismo hilo de comentarios que en Live, y los comentarios publicados allí aparecen en Live. Elimina los comentarios de prueba en el panel de moderación de FastComments.

En WordPress, la base de datos copiada también contiene el token que conecta el plugin con FastComments, por lo que el sitio Dev o Test ejecuta su propia sincronización de comentarios con la misma cuenta. Desactiva el plugin en Dev y Test cuando no se esté probando. Desactivarlo elimina el token de la base de datos de ese entorno y detiene la sincronización allí. No cambia Live.

#### Entornos inactivos

Pantheon Cron no se ejecuta en entornos que están inactivos y se han apagado. En WordPress, la sincronización del plugin no se ejecuta en un entorno mientras esté apagado. El widget no depende de cron.