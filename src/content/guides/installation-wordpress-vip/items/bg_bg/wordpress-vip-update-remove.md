#### Обновяване

Приставката се обновява чрез замяна на нейната директория в хранилището. В нов клон:

[inline-code-attrs-start title = 'Обновяване на приставката FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
rm -r plugins/fastcomments
unzip /tmp/fastcomments.zip -d plugins/

git add -A plugins/fastcomments
git commit -m "Update FastComments plugin"
[inline-code-end]

Изпратете клона и отворете pull request-и, както при първата инсталация. Приставката открива новата версия при първата заявка към WordPress след внедряването и обновява своите таблици в базата данни, ако е необходимо. Връзката с FastComments и настройките на приставката се запазват.

Панелът `Plugins` на VIP Dashboard изброява наличните обновявания за внедрените приставки ([Codebase Manager](https://docs.wpvip.com/codebase-manager/)).

#### Премахване

Деактивирането на приставката премахва токена за връзка от базата данни на WordPress и отменя планираното събитие за синхронизация. Този код се изпълнява само когато приставката е деактивирана от екрана `Plugins`. Премахването на реда от `plugin-loader.php` не го изпълнява, а токенът и планираното събитие остават в базата данни.

За да премахнете приставка, която е активирана чрез код:

1. Премахнете реда `wpcom_vip_load_plugin()` от `/client-mu-plugins/plugin-loader.php` и внедрете. Запазете директорията `plugins/fastcomments`.
2. На екрана `Plugins` щракнете `Activate` под FastComments, ако приставката е неактивна, и след това щракнете `Deactivate`.
3. Изтрийте директорията `plugins/fastcomments` от хранилището и внедрете.

Коментарите, които са били синхронизирани с WordPress, остават в базата данни на WordPress, а секцията за коментари на темата се показва отново. Коментарите във вашия FastComments акаунт не се изтриват. За да копирате първо скорошни коментари в WordPress, изпълнете `Manually Sync` преди премахването на приставката.