Las apps de Softr Classic tienen un modo de aplicación de una sola página (SPA) en `Settings`, `Advanced`. Está desactivado de forma predeterminada. Cuando está activado, la app se mueve entre páginas sin recargar la página completa.

En modo SPA, el código en el encabezado y pie de página a nivel de la app se ejecuta solo una vez, en la primera carga de la página. Mantén el código de FastComments en el bloque Custom Code de cada página, y no lo muevas a la configuración de código personalizado a nivel de la app.

El script de FastComments elimina el widget cuando su elemento se elimina de la página, por lo que los fragmentos de esta guía no necesitan código de limpieza.