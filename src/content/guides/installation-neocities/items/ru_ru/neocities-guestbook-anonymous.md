По умолчанию виджет запрашивает у посетителя адрес электронной почты перед первым комментарием. Для гостевой книги это можно отключить, чтобы посетители подписывались только именем.

1. Откройте [интерфейс настройки виджета](https://fastcomments.com/auth/my-account/customize-widget) и создайте правило настройки.
2. Введите `guestbook` в поле `URL ID`. Тогда правило будет применяться только к виджету, у которого `urlId` равен `guestbook`. Оставьте поле пустым, чтобы правило применялось ко всем страницам.
3. В разделе `Anonymization` включите `Allow Anonymous Comments`. Поле электронной почты станет необязательным.
4. Чтобы полностью убрать поле электронной почты, также включите `Hide Email Inputs`.
5. Сохраните правило.

Эти настройки хранятся в аккаунте FastComments и не являются частью кода на странице.

Связанные настройки описаны в разделах [Allow Anonymous Commenting](/guide-customizations-and-configuration.html#allow-anon), [Disable Email Inputs](/guide-customizations-and-configuration.html#disable-email-inputs) и [Disable The Unverified Label](/guide-customizations-and-configuration.html#disable-unverified-label).