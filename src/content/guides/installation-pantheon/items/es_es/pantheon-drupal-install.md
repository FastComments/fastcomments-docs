El módulo FastComments está publicado en [drupal.org/project/fcom](https://www.drupal.org/project/fcom). Es compatible con Drupal 10 y 11 y requiere PHP 8.1 o superior. El paquete de Composer es `drupal/fcom` y el nombre de máquina del módulo es `fastcomments`. Depende únicamente de los módulos del núcleo `user` y `field`.

#### Añadir el módulo con Integrated Composer

Los sitios Drupal en el upstream `drupal-composer-managed` de Pantheon utilizan Integrated Composer. Pantheon ejecuta `composer install` cuando se envía código, usando el `composer.lock` confirmado, por lo que solo se confirman `composer.json` y `composer.lock`. Instalar módulos desde la interfaz de administración de Drupal no actualiza `composer.json`, y los módulos añadidos de esa manera se eliminan en la siguiente compilación.

1. En el Panel del Sitio de Pantheon, abra la pestaña `Dev`, seleccione `Code` y establezca el modo de conexión en `Git`.
2. Haga clic en `Clone with Git` y ejecute el comando de clonación en una terminal.
3. En el clon, añada el módulo y envíe el cambio:

[inline-code-attrs-start title = 'Añadir el módulo FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
composer install
composer require drupal/fcom
git add composer.json composer.lock
git commit -m "Add FastComments module"
git push origin master
[inline-code-end]

El entorno Dev sigue la rama `master`. Pantheon ejecuta Composer y despliega el cambio en Dev.

#### Habilitar y configurar en Dev

Habilite el módulo con Terminus, o desde `Extend` (`/admin/modules`) en el sitio Dev:

[inline-code-attrs-start title = 'Habilitar el módulo en Dev'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus drush <site>.dev -- en fastcomments -y
[inline-code-end]

Configure el Tenant ID, el API Secret y el modo SSO en `Administration > Configuration > Content > FastComments` (`/admin/config/content/fastcomments`), y añada el campo `FastComments` a los tipos de contenido. Estos pasos, y las opciones para almacenar el API Secret fuera de la base de datos, se describen en la [guía de Drupal](/guide-installation-drupal.html).

#### Desplegar en Test y Live

1. Abra la pestaña `Test`, seleccione `Deploys` y haga clic en `Deploy Code from Development to Test Environment`.
2. Abra la pestaña `Live`, seleccione `Deploys` y haga clic en `Deploy Code from Test to Live Environment`.

Un despliegue mueve solo el código. El estado del módulo y la configuración del módulo se almacenan en la base de datos de cada entorno. Habilite y configure el módulo en Test y Live, o despliegue la configuración con su flujo de trabajo de gestión de configuración:

[inline-code-attrs-start title = 'Habilitar el módulo en Live'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus drush <site>.live -- en fastcomments -y
[inline-code-end]

#### Cron

El módulo no utiliza el cron de Drupal, por lo que el cron horario de Pantheon no le afecta. El widget carga los comentarios desde FastComments en el navegador cuando se visualiza una página.

#### URL del webhook

La página de configuración del módulo muestra una URL de webhook (`/fastcomments/webhook`) para configurar en la [página de webhooks de FastComments](https://fastcomments.com/auth/my-account/manage-data/webhooks) para los correos de notificación de comentarios. La URL se construye a partir del dominio del entorno en el que se abre la página de configuración. Abra la página de configuración en Live con el dominio personalizado del sitio, de modo que el webhook apunte a Live y no a un dominio `pantheonsite.io`.