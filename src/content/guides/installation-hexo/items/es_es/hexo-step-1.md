Hexo carga todos los archivos JavaScript de la carpeta `scripts` del sitio durante la inicialización.

En la carpeta raíz de tu sitio Hexo (la carpeta que contiene `_config.yml`), crea una carpeta llamada `scripts` si no existe. Dentro de ella, crea un archivo llamado `fastcomments.js`:

[inline-code-attrs-start title = 'Ubicación del archivo'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  _config.yml
  scripts/
    fastcomments.js
  source/
[inline-code-end]

Usa la carpeta `scripts` del sitio, no una carpeta dentro del tema, para que el archivo se conserve cuando el tema se actualice o se reemplace.