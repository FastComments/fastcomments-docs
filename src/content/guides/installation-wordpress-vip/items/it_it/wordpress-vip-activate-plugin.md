WordPress VIP raccomanda di attivare i plugin nel codice. Un plugin che non è attivato nel codice può essere attivato dalla schermata `Plugins` dell'amministrazione di WordPress.

#### Attivazione nel Codice

Aggiungi la seguente riga a `/client-mu-plugins/plugin-loader.php` e commitala sullo stesso branch del plugin:

[inline-code-attrs-start title = '/client-mu-plugins/plugin-loader.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
[inline-code-end]

Il percorso del file principale è obbligatorio. `wpcom_vip_load_plugin( 'fastcomments' )` cerca `fastcomments/fastcomments.php` o `fastcomments/plugin.php`, e il plugin non ha nessuno di questi file.

Dopo il deployment, la schermata `Plugins` mostra FastComments come abilitato via codice, senza i link `Activate` e `Deactivate`.

Gli hook di attivazione non vengono eseguiti per i plugin attivati nel codice ([Attivare un plugin tramite codice](https://docs.wpvip.com/plugins/activate-plugins-through-code/)). Il plugin FastComments non dipende dal suo hook di attivazione. Crea le sue tabelle del database e pianifica il suo evento di sincronizzazione alla prima richiesta WordPress dopo il caricamento, quindi non deve essere prima attivato dalla schermata `Plugins`.

#### Attivazione dalla Schermata Plugins

Senza la riga in `plugin-loader.php`, vai a `Plugins` nell'amministrazione di WordPress di ogni ambiente e clicca `Activate` sotto FastComments. Questa attivazione è memorizzata nel database dell'ambiente, quindi una sincronizzazione dei dati da un altro ambiente la sovrascrive.

#### Multisito

Un plugin caricato con `wpcom_vip_load_plugin()` è attivo su ogni sito di una rete multisito. Ogni sito è collegato a FastComments separatamente, e un sito non contatta FastComments finché un amministratore non apre la configurazione di FastComments su di esso. I siti non collegati mantengono il sistema di commenti di WordPress.

Per caricare il plugin solo su siti selezionati, controlla l'ID del sito:

[inline-code-attrs-start title = 'Caricare il Plugin su Siti Selezionati della Rete'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( in_array( get_current_blog_id(), array( 2, 5 ), true ) ) {
    wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
}
[inline-code-end]