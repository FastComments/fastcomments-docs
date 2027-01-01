Это руководство добавляет виджет живых комментариев FastComments на сайт документации, созданный с помощью MkDocs.

MkDocs не включает систему комментариев. Виджет добавляется с помощью настройки `theme.custom_dir`, которая переопределяет отдельные шаблоны темы из папки в вашем проекте. Установленная тема не редактируется.

Инструкции зависят от темы, заданной в `mkdocs.yml`:

- Для Material for MkDocs (`name: material`) начните с [Шага 1: Настройка папки переопределений](#mkdocs-material-step-1).
- Для тем, входящих в состав MkDocs (`name: mkdocs` и `name: readthedocs`), см. [Добавление комментариев в темы mkdocs и readthedocs](#mkdocs-built-in-themes).

Разработчики Material for MkDocs объявили, что поддержка темы прекращается 5 мая 2027 года ([Предстоящие изменения](https://zensical.org/upcoming-changes/#material-for-mkdocs)). Шаги в этом руководстве применимы к версии 9.

Для этого руководства требуется аккаунт FastComments. [Вы можете создать аккаунт здесь.](https://fastcomments.com/auth/tenant-signup?packageId=flex)