Това ръководство добавя уиджета за коментари на живо на FastComments към сайт с документация, изграден с MkDocs.

MkDocs не включва система за коментари. Уиджетът се добавя чрез настройката `theme.custom_dir`, която заменя отделни шаблони на темата от папка във вашия проект. Инсталираната тема не се редактира.

Инструкциите зависят от темата, зададена в `mkdocs.yml`:

- За Material for MkDocs (`name: material`), започнете със [Стъпка 1: Конфигуриране на папката за заместване](#mkdocs-material-step-1).
- За темите, включени в MkDocs (`name: mkdocs` и `name: readthedocs`), вижте [Добавяне на коментари към темите mkdocs и readthedocs](#mkdocs-built-in-themes).

Създателите на Material for MkDocs обявиха, че темата достига край на живота на 5 май 2027 г. ([Предстоящи промени](https://zensical.org/upcoming-changes/#material-for-mkdocs)). Стъпките в това ръководство се отнасят за версия 9.

Това ръководство изисква акаунт в FastComments. [Можете да създадете акаунт тук.](https://fastcomments.com/auth/tenant-signup?packageId=flex)