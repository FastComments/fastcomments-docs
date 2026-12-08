Це «занадто довго, не читав» версія інструкцій для Joomla.

1. Завантажте `pkg_fastcomments-<version>.zip` з [останнього релізу](https://github.com/FastComments/fastcomments-joomla/releases/latest).
2. В адміністраторі Joomla перейдіть до `System > Install > Extensions` і завантажте ZIP-файл.
3. Перейдіть за посиланням у повідомленні підтвердження до налаштувань плагіна. Плагін увімкнено під час встановлення.
4. Введіть свій Tenant ID з [Settings > API/SSO](https://fastcomments.com/auth/my-account/api) ([EU](https://eu.fastcomments.com/auth/my-account/api)) та збережіть.
5. Відкрийте будь-яку статтю на вашому сайті. Коментарі з'являться під вмістом.

Щоб автентифікувати користувачів Joomla у коментарях, також введіть свій API Secret і встановіть **SSO Mode** на **Secure**. Пакет також встановлює чотири модулі (Widget, Recent Comments, Recent Discussions і Top Pages), які можна розмістити в будь-якій позиції шаблону.

Вихідний код і релізи доступні на [github.com/FastComments/fastcomments-joomla](https://github.com/FastComments/fastcomments-joomla).