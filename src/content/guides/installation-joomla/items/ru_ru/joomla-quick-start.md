Это «краткая» версия инструкций для Joomla.

1. Скачайте `pkg_fastcomments-<version>.zip` из [последнего релиза](https://github.com/FastComments/fastcomments-joomla/releases/latest).
2. В панели администрирования Joomla перейдите в `System > Install > Extensions` и загрузите ZIP-файл.
3. Перейдите по ссылке в подтверждающем сообщении к настройкам плагина. Плагин включается автоматически при установке.
4. Введите ваш Tenant ID из раздела [Settings > API/SSO](https://fastcomments.com/auth/my-account/api) ([EU](https://eu.fastcomments.com/auth/my-account/api)) и сохраните.
5. Откройте любую статью на вашем сайте. Комментарии появятся под содержимым.

Чтобы авторизовать пользователей Joomla в комментариях, также введите ваш API Secret и установите **SSO Mode** в значение **Secure**. Пакет также устанавливает четыре модуля (Widget, Recent Comments, Recent Discussions и Top Pages), которые можно разместить в любой позиции шаблона.

Исходный код и релизы доступны на [github.com/FastComments/fastcomments-joomla](https://github.com/FastComments/fastcomments-joomla).