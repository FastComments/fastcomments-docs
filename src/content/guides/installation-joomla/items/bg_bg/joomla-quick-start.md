Това е "накратко" версията на инструкциите за Joomla.

1. Изтеглете `pkg_fastcomments-<version>.zip` от [последното издание](https://github.com/FastComments/fastcomments-joomla/releases/latest).
2. В административния панел на Joomla отидете на `System > Install > Extensions` и качете ZIP файла.
3. Следвайте връзката в съобщението за потвърждение към настройките на плъгина. Плъгинът е активиран при инсталиране.
4. Въведете вашия Tenant ID от [Settings > API/SSO](https://fastcomments.com/auth/my-account/api) ([EU](https://eu.fastcomments.com/auth/my-account/api)) и запазете.
5. Отворете всяка статия на вашия сайт. Коментарите се появяват под съдържанието.

За да вписвате потребителите на Joomla в коментарите, въведете също вашия API Secret и задайте **SSO Mode** на **Secure**. Пакетът инсталира и четири модула (Widget, Recent Comments, Recent Discussions и Top Pages), които можете да поставите на всяка позиция в шаблона.

Изходният код и изданията са на [github.com/FastComments/fastcomments-joomla](https://github.com/FastComments/fastcomments-joomla).