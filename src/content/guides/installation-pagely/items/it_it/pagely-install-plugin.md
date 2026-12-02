Nell'amministrazione di WordPress, vai su `Plugins > Add Plugin`, cerca `FastComments`, clicca `Install Now` e poi `Activate`. Il plugin può anche essere scaricato da [wordpress.org](https://wordpress.org/plugins/fastcomments/) e caricato tramite `Plugins > Add Plugin > Upload Plugin`.

Dopo l'attivazione, clicca `FastComments` nel menu di amministrazione. La configurazione chiede se il tuo account si trova nell'UE, collega il sito a un account FastComments e può caricare i commenti WordPress esistenti del sito. Mantieni aperta la pagina di configurazione fino al termine del caricamento. Ogni passaggio della configurazione, così come la moderazione, le notifiche e l'SSO, è descritto nella [guida di WordPress](/guide-installation-wordpress.html).

#### Politiche sui plugin di Pagely

FastComments non è presente nell'[elenco dei plugin non consentiti](https://support.pagely.com/hc/en-us/articles/201255990-Which-Plugins-and-Themes-Are-Allowed) di Pagely.

Pagely [aggiorna automaticamente i plugin di WordPress](https://support.pagely.com/hc/en-us/articles/200237360-How-Does-Pagely-Handle-WordPress-Core-Plugin-Updates), quindi le nuove versioni del plugin FastComments vengono installate senza aggiornamenti manuali.

#### Requisiti di rete

Tutte le comunicazioni tra il plugin e FastComments avvengono tramite HTTPS in uscita dal server WordPress verso `fastcomments.com`, oppure `eu.fastcomments.com` per gli account UE. I commenti vengono sincronizzati nuovamente in WordPress tramite il polling di FastComments da parte del server WordPress, quindi FastComments non apre connessioni in entrata verso il sito. Pagely richiede un ticket di supporto e una voce di allowlist IP nel proprio WAF solo per le [connessioni in entrata da sistemi esterni](https://support.pagely.com/hc/en-us/articles/25637195445019-Does-Pagely-Support-Custom-Scripts-Using-API-Connections-to-Connect-to-Our-External-CRM), quindi non è necessario alcun richiesta al supporto di Pagely per FastComments.