Los fragmentos de código de esta guía no conectan FastComments a las cuentas de usuario de Softr. Los visitantes que hayan iniciado sesión en la aplicación Softr no quedan conectados automáticamente a FastComments.

Softr documenta un objeto `window.logged_in_user` para código personalizado, con las propiedades `softr_user_email` y `softr_user_full_name`. Estos valores se leen en el navegador y no constituyen prueba de la identidad del visitante.

Conectar cuentas de usuario de forma segura requiere inicio de sesión único (SSO) con un payload firmado en un servidor. Consulte la [Documentación de SSO](/guide-customizations-and-configuration.html#sso).

No coloque un secreto de la API de FastComments en un bloque de Custom Code. El código del bloque se envía al navegador de cada visitante de la página.