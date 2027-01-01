В Wagtail есть функция комментариев в редакторе страниц. Редакторы используют её, чтобы оставлять заметки к полям страницы и отвечать друг другу в админ-панели. Эти комментарии не показываются посетителям сайта и не связаны с FastComments. Обе функции могут использоваться на одном сайте.

Комментарии администраторов включены по умолчанию. Они управляются настройкой Django:

[inline-code-attrs-start title = 'Отключение комментариев в админ-панели Wagtail'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
WAGTAILADMIN_COMMENTS_ENABLED = False
[inline-code-end]

Эта настройка не влияет на виджет FastComments. Комментарии FastComments модерируются в вашем [аккаунте FastComments](https://fastcomments.com/auth/my-account), а не в админ-панели Wagtail.