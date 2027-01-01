WordPress VIP raadt aan plugins in code te activeren. Een plugin die niet in code is geactiveerd, kan worden geactiveerd op het `Plugins`-scherm van de WordPress-admin.

#### Activeren in code

Voeg de volgende regel toe aan `/client-mu-plugins/plugin-loader.php` en commit deze op dezelfde branch als de plugin:

[inline-code-attrs-start title = '/client-mu-plugins/plugin-loader.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
[inline-code-end]

Het pad naar het hoofdbestand is vereist. `wpcom_vip_load_plugin( 'fastcomments' )` zoekt naar `fastcomments/fastcomments.php` of `fastcomments/plugin.php`, en de plugin heeft geen van beide bestanden.

Na de deployment toont het `Plugins`-scherm FastComments als ingeschakeld via code, zonder `Activate`- en `Deactivate`-links.

Activatie-hooks worden niet uitgevoerd voor plugins die in code zijn geactiveerd ([Activate a plugin through code](https://docs.wpvip.com/plugins/activate-plugins-through-code/)). De FastComments-plugin is niet afhankelijk van zijn activatie-hook. Het maakt zijn databasetabellen aan en plant zijn sync-event in bij het eerste WordPress-verzoek nadat het is geladen, dus het hoeft niet eerst op het `Plugins`-scherm te worden geactiveerd.

#### Activeren op het Plugins-scherm

Zonder de regel in `plugin-loader.php`, ga naar `Plugins` in de WordPress-admin van elke omgeving en klik op `Activate` onder FastComments. Deze activatie wordt opgeslagen in de database van de omgeving, dus een datasynchronisatie vanaf een andere omgeving overschrijft deze.

#### Multisite

Een plugin die met `wpcom_vip_load_plugin()` wordt geladen, is actief op elke site van een multisite-netwerk. Elke site wordt afzonderlijk met FastComments verbonden, en een site neemt geen contact op met FastComments totdat een beheerder de FastComments-configuratie opent op die site. Sites die niet zijn verbonden, behouden het WordPress-commentsysteem.

Om de plugin alleen op geselecteerde sites te laden, controleer je de site-ID:

[inline-code-attrs-start title = 'De plugin laden op geselecteerde netwerksites'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( in_array( get_current_blog_id(), array( 2, 5 ), true ) ) {
    wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
}
[inline-code-end]