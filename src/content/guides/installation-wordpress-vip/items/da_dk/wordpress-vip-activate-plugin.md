WordPress VIP anbefaler at aktivere plugins i kode. Et plugin, der ikke er aktiveret i kode, kan aktiveres på `Plugins`-skærmen i WordPress-administrationen.

#### Aktivér i kode

Tilføj følgende linje til `/client-mu-plugins/plugin-loader.php` og commit den på samme branch som pluginet:

[inline-code-attrs-start title = '/client-mu-plugins/plugin-loader.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
[inline-code-end]

Stien til hovedfilen er påkrævet. `wpcom_vip_load_plugin( 'fastcomments' )` leder efter `fastcomments/fastcomments.php` eller `fastcomments/plugin.php`, og pluginet har ingen af filerne.

Efter deploymenten viser `Plugins`-skærmen FastComments som aktiveret via kode, uden `Activate`- og `Deactivate`-links.

Aktiveringshooks køres ikke for plugins, der aktiveres i kode ([Activate a plugin through code](https://docs.wpvip.com/plugins/activate-plugins-through-code/)). FastComments-pluginet er ikke afhængigt af sin aktiveringshook. Det opretter sine databasetabeller og planlægger sin sync-event ved den første WordPress-forespørgsel, efter det er indlæst, så det behøver ikke først at aktiveres på `Plugins`-skærmen.

#### Aktivér på Plugins-skærmen

Uden linjen i `plugin-loader.php` skal du gå til `Plugins` i WordPress-administrationen for hvert miljø og klikke på `Activate` under FastComments. Denne aktivering gemmes i miljøets database, så en datasynkronisering fra et andet miljø overskriver den.

#### Multisite

Et plugin, der indlæses med `wpcom_vip_load_plugin()`, er aktivt på alle sites i et multisite-netværk. Hvert site forbindes separat til FastComments, og et site kontakter ikke FastComments, før en administrator åbner FastComments-opsætningen på det. Sites, der ikke er forbundet, beholder WordPress' kommentarsystem.

For kun at indlæse pluginet på udvalgte sites skal du tjekke site-ID'et:

[inline-code-attrs-start title = 'Indlæs pluginet på udvalgte netværkssites'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( in_array( get_current_blog_id(), array( 2, 5 ), true ) ) {
    wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
}
[inline-code-end]