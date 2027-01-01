Wagtail включва функция за коментари в редактора на страници. Редакторите я използват, за да оставят бележки на полетата на страница и да си отговарят един на друг в админ панела. Тези коментари не се показват на посетителите на сайта и не са свързани с FastComments. И двете могат да се използват на един и същ сайт.

Админ коментарите са активирани по подразбиране. Те се контролират чрез настройка на Django:

[inline-code-attrs-start title = 'Изключване на Wagtail админ коментарите'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
WAGTAILADMIN_COMMENTS_ENABLED = False
[inline-code-end]

Тази настройка няма ефект върху уиджета на FastComments. Коментарите на FastComments се модерират във вашия [FastComments акаунт](https://fastcomments.com/auth/my-account), а не в Wagtail админ панела.