Los scripts se cargan cuando Hexo se inicia. Si `hexo server` ya está en ejecución, deténgalo y vuelva a iniciarlo para que cargue `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Iniciar el servidor local'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo server
[inline-code-end]

Abra una entrada en `http://localhost:4000/` para comprobar que el widget de comentarios aparece debajo del contenido de la entrada.

Cuando el widget aparezca como se espera, genere y despliegue el sitio con su flujo de trabajo habitual, por ejemplo:

[inline-code-attrs-start title = 'Generar y desplegar'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo clean
hexo generate
hexo deploy
[inline-code-end]

`hexo clean` elimina el archivo de caché y los archivos generados previamente, por lo que todas las entradas se regeneran con el nuevo script.