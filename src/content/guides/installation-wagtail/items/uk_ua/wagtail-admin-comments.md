Wagtail містить функцію коментування в редакторі сторінок. Редактори використовують її, щоб залишати нотатки щодо полів сторінки та відповідати один одному в адмінці. Ці коментарі не показуються відвідувачам сайту і не пов'язані з FastComments. Обидва варіанти можна використовувати на одному сайті.

Коментарі адміністратора увімкнені за замовчуванням. Вони керуються налаштуванням Django:

[inline-code-attrs-start title = 'Вимкнути коментарі в адмінці Wagtail'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
WAGTAILADMIN_COMMENTS_ENABLED = False
[inline-code-end]

Це налаштування не впливає на віджет FastComments. Коментарі FastComments модеруються у вашому [обліковому записі FastComments](https://fastcomments.com/auth/my-account), а не в адмінці Wagtail.