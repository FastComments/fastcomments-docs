На WordPress VIP додаци се не могу инсталирати, ажурирати или обрисати из WordPress администрације. Они се додају тако што се њихови фајлови комитују у `/plugins` директоријум wpcomvip GitHub репозиторијума апликације ([Add a plugin](https://docs.wpvip.com/plugins/installing-plugins/)). WordPress VIP захтева засебан pull request за сваки додатак.

Свако окружење се деплојује из једне гране репозиторијума. Грана је приказана у VIP Dashboard-у под `Code > Repository Management` за изабрано окружење. У следећим командама замените `<repository>` називом репозиторијума, а `<non-production-branch>` граном која се деплојује на непродукцијско окружење:

[inline-code-attrs-start title = 'Додавање FastComments додатка'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
git clone git@github.com:wpcomvip/<repository>.git
cd <repository>
git checkout <non-production-branch>
git checkout -b add/fastcomments

curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
unzip /tmp/fastcomments.zip -d plugins/

git add plugins/fastcomments
git commit -m "Add FastComments plugin"
git push -u origin add/fastcomments
[inline-code-end]

Архива је тренутно издање са [wordpress.org](https://wordpress.org/plugins/fastcomments/). Распакује се у `plugins/fastcomments`, а главни фајл додатка је `plugins/fastcomments/fastcomments-wordpress-plugin.php`.

Отворите pull request из гране `add/fastcomments` према непродукцијској грани. Његовим спајањем код се деплојује на то окружење. Након тестирања, отворите други pull request из гране `add/fastcomments` према грани која се деплојује на продукцију.

Ови кораци важе за окружења која користе Default Deployment. Окружење које користи Custom Deployment деплојује код из другог репозиторијума. У том случају додајте додатак у `/plugins` директоријум тамо.

#### Фајл систем

Контејнери апликација на WordPress VIP су read-only, и додаци који пишу фајлове на локални фајл систем не раде без измена ([Plugin incompatibilities](https://docs.wpvip.com/plugins/incompatibilities/)). FastComments додатак не пише фајлове. Своја подешавања чува као WordPress опције, а стање синхронизације у две табеле базе података, `fastcomments_comment_ids` и `fastcomments_event_ids`, са префиксом табела сајта.

#### Одлазни захтеви

Сва комуникација између додатка и FastComments је одлазни HTTPS са WordPress сервера ка `fastcomments.com`, односно `eu.fastcomments.com` за EU налоге, преко WordPress HTTP API-ја. FastComments не отвара долазне везе ка сајту.

Додатак шаље ове захтеве током подешавања, када се синхронизација извршава, када администратор користи подешавања синхронизације и SSO додатка, и, са омогућеним SSO, када се WordPress корисник креира или мења. Не шаље захтеве ка FastComments током приказивања чланка. Коментаре учитава прегледач посетиоца.