Un'applicazione WordPress VIP ha un ambiente di produzione e può avere ambienti non di produzione. Ogni nuovo ambiente ha un dominio di convenienza, un sottodominio di `go-vip.net` o `go-vip.co`. Un ambiente non di produzione può mantenere il proprio dominio di convenienza o utilizzare un dominio personalizzato. Un ambiente di produzione deve avere un dominio personalizzato per essere avviato ([Dominio di convenienza](https://docs.wpvip.com/domains/convenience-domains/)).

#### Sincronizzazione dei dati

Una sincronizzazione dei dati copia l'intero database di un ambiente in un altro e sostituisce i domini dell'ambiente di origine con quelli della destinazione ([Sincronizzazione dei dati tra ambienti](https://docs.wpvip.com/databases/data-sync-between-environments/)). Il database contiene le impostazioni del plugin FastComments e il token che collega il plugin al tuo account FastComments. Un ambiente sincronizzato dalla produzione carica gli stessi thread di commenti della produzione, perché il plugin identifica ogni thread tramite l'ID del post WordPress.

Dalla versione 3.20.0, il plugin rileva che il sito è in esecuzione su un indirizzo diverso da quello a cui era stato collegato. Questo rilevamento non è influenzato dalla sostituzione dei domini. Il plugin interrompe la sincronizzazione di commenti e utenti in quell'ambiente e mostra un avviso nell'amministrazione di WordPress con tre scelte:

- `This is a copy`: la sincronizzazione rimane disattivata e i commenti sono in sola lettura in questo ambiente. Utilizza questa opzione per gli ambienti non di produzione.
- `The site moved`: la connessione si sposta su questo indirizzo e la sincronizzazione riprende qui. Il sito al vecchio indirizzo smette di sincronizzarsi.
- `This is a new site`: il sito viene disconnesso da FastComments e la configurazione ricomincia da capo. I commenti in WordPress vengono conservati.

Prima che venga effettuata una scelta, i commenti sono in sola lettura sugli ambienti non di produzione. `wp_get_environment_type()` restituisce `development`, `staging` o `local` in questi ambienti, e il plugin rende i commenti in sola lettura su un indirizzo modificato in qualsiasi tipo di ambiente diverso da `production`.

La scelta viene memorizzata nel database dell'ambiente. La successiva sincronizzazione dei dati dalla produzione la sovrascrive, e l'avviso appare di nuovo.

#### Mantenere gli ambienti non di produzione in sola lettura

Per mettere in pausa FastComments su tutti gli ambienti non di produzione senza dover scegliere dopo ogni sincronizzazione dei dati, definisci `FASTCOMMENTS_SAFE_MODE` in `/vip-config/vip-config.php`:

[inline-code-attrs-start title = '/vip-config/vip-config.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( defined( 'VIP_GO_APP_ENVIRONMENT' ) && 'production' !== VIP_GO_APP_ENVIRONMENT ) {
    define( 'FASTCOMMENTS_SAFE_MODE', true );
}
[inline-code-end]

Con questa costante impostata su `true`, la sincronizzazione è disattivata, i commenti esistenti vengono mostrati in sola lettura e l'avviso non è necessario. La configurazione di FastComments non può essere completata in un ambiente in cui la costante è `true`.

#### Testare la pubblicazione di commenti in un ambiente non di produzione

Per testare la pubblicazione di commenti, lascia `FASTCOMMENTS_SAFE_MODE` non definito in quell'ambiente. Se il suo database è stato copiato da un ambiente di produzione collegato, scegli `This is a new site`. Quindi esegui la configurazione e collega l'ambiente a un account FastComments separato, in modo che i commenti di test non vengano aggiunti ai thread di commenti di produzione.

#### Avvio di un sito

L'impostazione di un dominio personalizzato come dominio principale nella VIP Dashboard sostituisce il dominio di convenienza nel database. Se il plugin era stato collegato mentre l'ambiente di produzione utilizzava il suo dominio di convenienza, si tratta di una modifica di indirizzo. I visitatori possono comunque pubblicare commenti nell'ambiente di produzione, ma la sincronizzazione è in pausa. Scegli `The site moved` nell'amministrazione di WordPress per riprenderla.