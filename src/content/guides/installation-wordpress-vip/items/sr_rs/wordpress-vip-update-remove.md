#### Ажурирање

Плагин се ажурира заменом његовог директоријума у репозиторијуму. У новој грани:

[inline-code-attrs-start title = 'Ажурирање FastComments плагина'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
rm -r plugins/fastcomments
unzip /tmp/fastcomments.zip -d plugins/

git add -A plugins/fastcomments
git commit -m "Update FastComments plugin"
[inline-code-end]

Гурните грану и отворите pull request-ове као код прве инсталације. Плагин детектује нову верзију при првом WordPress захтеву након деплоја и ажурира своје табеле у бази података ако је потребно. Веза са FastComments и подешавања плагина се задржавају.

Панел `Plugins` на VIP Dashboard-у приказује доступна ажурирања за деплојоване плагине ([Codebase Manager](https://docs.wpvip.com/codebase-manager/)).

#### Уклањање

Деактивирање плагина уклања токен везе из WordPress базе података и отказује догађај синхронизације. Овај код се извршава само када се плагин деактивира на екрану `Plugins`. Уклањање линије из `plugin-loader.php` га не извршава, па токен и заказани догађај остају у бази података.

Да бисте уклонили плагин који је активиран у коду:

1. Уклоните линију `wpcom_vip_load_plugin()` из `/client-mu-plugins/plugin-loader.php` и деплојујте. Задржите директоријум `plugins/fastcomments`.
2. На екрану `Plugins`, кликните `Activate` испод FastComments ако је плагин неактиван, а затим кликните `Deactivate`.
3. Обришите директоријум `plugins/fastcomments` из репозиторијума и деплојујте.

Коментари који су синхронизовани са WordPress-ом остају у WordPress бази података, а одељак за коментаре теме се поново приказује. Коментари у вашем FastComments налогу се не бришу. Да бисте прво копирали недавне коментаре у WordPress, покрените `Manually Sync` пре уклањања плагина.