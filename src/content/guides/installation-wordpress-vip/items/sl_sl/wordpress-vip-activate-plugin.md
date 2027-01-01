WordPress VIP priporoča aktiviranje vtičnikov v kodi. Vtičnik, ki ni aktiviran v kodi, lahko aktivirate na zaslonu `Plugins` v WordPress administraciji.

#### Aktiviraj v kodi

Dodajte naslednjo vrstico v `/client-mu-plugins/plugin-loader.php` in jo komitirajte na isti veji kot vtičnik:

[inline-code-attrs-start title = '/client-mu-plugins/plugin-loader.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
[inline-code-end]

Pot do glavne datoteke je obvezna. `wpcom_vip_load_plugin( 'fastcomments' )` išče `fastcomments/fastcomments.php` ali `fastcomments/plugin.php`, vtičnik pa nima nobene od teh datotek.

Po namestitvi zaslon `Plugins` prikaže FastComments kot omogočen prek kode, brez povezav `Activate` in `Deactivate`.

Aktivacijske kljuke se ne izvedejo za vtičnike, aktivirane v kodi ([Activate a plugin through code](https://docs.wpvip.com/plugins/activate-plugins-through-code/)). Vtičnik FastComments ni odvisen od svoje aktivacijske kluke. Ustvari svoje podatkovne tabele in razporedi dogodek sinhronizacije ob prvi WordPress zahtevi po nalaganju, zato ga ni treba najprej aktivirati na zaslonu `Plugins`.

#### Aktiviraj na zaslonu Plugins

Brez vrstice v `plugin-loader.php` pojdite na `Plugins` v WordPress administraciji vsakega okolja in kliknite `Activate` pod FastComments. Ta aktivacija je shranjena v podatkovni bazi okolja, zato jo sinhronizacija podatkov iz drugega okolja prepiše.

#### Multisite

Vtičnik, naložen z `wpcom_vip_load_plugin()`, je aktiven na vsakem spletnem mestu multisite omrežja. Vsako spletno mesto se poveže s FastComments ločeno, spletno mesto pa ne stopi v stik s FastComments, dokler skrbnik ne odpre nastavitve FastComments na njem. Nepovezana spletna mesta obdržijo sistem komentarjev WordPress.

Za nalaganje vtičnika samo na izbranih spletnih mestih preverite ID spletnega mesta:

[inline-code-attrs-start title = 'Naloži vtičnik na izbranih spletnih mestih omrežja'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( in_array( get_current_blog_id(), array( 2, 5 ), true ) ) {
    wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
}
[inline-code-end]