Овај водич додаје FastComments виџет за коментаре уживо на документациони сајт изграђен помоћу MkDocs-а.

MkDocs не укључује систем за коментаре. Виџет се додаје помоћу подешавања `theme.custom_dir`, које замењује појединачне шаблоне теме из фаскле у вашем пројекту. Инсталирана тема се не мења.

Упутства зависе од теме постављене у `mkdocs.yml`:

- За Material for MkDocs (`name: material`), почните са [Корак 1: Конфигурисање фаскле за замене](#mkdocs-material-step-1).
- За теме укључене у MkDocs (`name: mkdocs` и `name: readthedocs`), погледајте [Додавање коментара на mkdocs и readthedocs теме](#mkdocs-built-in-themes).

Одржаваоци Material for MkDocs теме су најавили да тема достиже крај живота 5. маја 2027. године ([Предстојеће промене](https://zensical.org/upcoming-changes/#material-for-mkdocs)). Кораци у овом водичу односе се на верзију 9.

Овај водич захтева FastComments налог. [Налог можете направити овде.](https://fastcomments.com/auth/tenant-signup?packageId=flex)