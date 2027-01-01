WordPress VIP препоручује активирање додатака у коду. Додатак који није активиран у коду може се активирати на екрану `Plugins` у WordPress администрацији.

#### Активирање у коду

Додајте следећу линију у `/client-mu-plugins/plugin-loader.php` и комитујте је на истој грани као и додатак:

[inline-code-attrs-start title = '/client-mu-plugins/plugin-loader.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
[inline-code-end]

Путања до главног фајла је обавезна. `wpcom_vip_load_plugin( 'fastcomments' )` тражи `fastcomments/fastcomments.php` или `fastcomments/plugin.php`, а додатак нема ниједан од тих фајлова.

Након деплоја, екран `Plugins` приказује FastComments као омогућен путем кода, без линкова `Activate` и `Deactivate`.

Хукови за активацију се не извршавају за додатке активиране у коду ([Activate a plugin through code](https://docs.wpvip.com/plugins/activate-plugins-through-code/)). FastComments додатак не зависи од свог хука за активацију. Он креира своје табеле у бази података и заказује догађај синхронизације при првом WordPress захтеву након што се учита, тако да није потребно да буде прво активиран на екрану `Plugins`.

#### Активирање на екрану Plugins

Без линије у `plugin-loader.php`, идите на `Plugins` у WordPress администрацији сваког окружења и кликните `Activate` испод FastComments. Ова активација се чува у бази података окружења, тако да синхронизација података из другог окружења пребрише ову поставку.

#### Мултисайт

Додатак учитан помоћу `wpcom_vip_load_plugin()` је активан на сваком сајту мултисайт мреже. Сваки сајт је посебно повезан са FastComments, а сајт не контактира FastComments док администратор не отвори FastComments подешавања на њему. Сајтови који нису повезани задржавају WordPress систем коментара.

Да бисте учитали додатак само на одабраним сајтовима, проверите ID сајта:

[inline-code-attrs-start title = 'Учитавање додатка на одабраним сајтовима мреже'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( in_array( get_current_blog_id(), array( 2, 5 ), true ) ) {
    wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
}
[inline-code-end]