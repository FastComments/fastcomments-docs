Esta guía añade el widget de comentarios en vivo de FastComments a un sitio de documentación construido con MkDocs.

MkDocs no incluye un sistema de comentarios. El widget se añade mediante la configuración de `theme.custom_dir`, que sobrescribe plantillas individuales del tema desde una carpeta en tu proyecto. El tema instalado no se edita.

Las instrucciones dependen del tema configurado en `mkdocs.yml`:

- Para Material for MkDocs (`name: material`), comienza con [Paso 1: Configurar la carpeta de overrides](#mkdocs-material-step-1).
- Para los temas incluidos con MkDocs (`name: mkdocs` y `name: readthedocs`), consulta [Añadir comentarios a los temas mkdocs y readthedocs](#mkdocs-built-in-themes).

Los mantenedores de Material for MkDocs han anunciado que el tema llegará a su fin de vida el 5 de mayo de 2027 ([Próximos cambios](https://zensical.org/upcoming-changes/#material-for-mkdocs)). Los pasos de esta guía aplican a la versión 9.

Esta guía requiere una cuenta de FastComments. [Puedes crear una cuenta aquí.](https://fastcomments.com/auth/tenant-signup?packageId=flex)