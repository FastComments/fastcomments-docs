Il pacchetto installa quattro tipi di modulo. Joomla non li inserisce in nessuna pagina finché non lo fai tu.

| Modulo | Descrizione |
|---|---|
| **FastComments - Widget** | Commenti, live chat, collab chat o image chat su qualsiasi pagina. |
| **FastComments - Recent Comments** | I commenti più recenti di tutto il tuo sito. |
| **FastComments - Recent Discussions** | Le pagine con l'attività di discussione più recente. |
| **FastComments - Top Pages** | Le tue pagine con più commenti. |

## Aggiungere un modulo

1. Vai a `Content > Site Modules` e clicca su `New`.
2. Scegli uno dei moduli `FastComments - ...`.
3. Scegli una posizione del template, ad esempio una sidebar.
4. Usa **Menu Assignment** e **Access** per scegliere le pagine in cui viene mostrato e chi può vederlo.
5. Salva.

I moduli utilizzano il Tenant ID, la regione e le impostazioni SSO del plugin. Recent Comments, Recent Discussions e Top Pages possono impostare un proprio Tenant ID, e Recent Comments e Recent Discussions consentono di impostare il numero di elementi da mostrare (da 1 a 50). La scheda Advanced contiene le opzioni Layout, Module Class e Caching dei moduli principali.

<div class="screenshot white-bg">
    <div class="title">Recent Comments in una Sidebar</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-recent-comments.webp" alt="Recent Comments in una Sidebar" />
</div>

## Modulo Widget

<div class="screenshot white-bg">
    <div class="title">Modulo Widget Configurato come Live Chat a Livello di Sito</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-widget-module.webp" alt="Modulo Widget Configurato come Live Chat a Livello di Sito" />
</div>

| Impostazione | Descrizione |
|---|---|
| **Widget** | Commenti, Live Chat, Collab Chat, Collab Chat + Commenti, o Image Chat. |
| **Thread Identifier** | Vuoto assegna a ogni pagina il proprio thread: una pagina di articolo utilizza il thread dell'articolo, le altre pagine utilizzano il loro URL. Un valore fa sì che tutte le pagine in cui il modulo è mostrato condividano quel thread, ad esempio `site-chat` per una live chat a livello di sito. |
| **Content Selector** | Per Collab Chat e Image Chat, un selettore CSS dell'elemento a cui collegarsi. |

Il modulo Widget inserisce FastComments nelle pagine non coperte dal plugin, come le pagine di contatto, le pagine di categoria e i componenti di terze parti. In una pagina di articolo può aggiungere un widget diverso al thread dell'articolo, ad esempio una live chat accanto ai commenti del plugin. Non ripete un widget che la pagina mostra già per lo stesso thread, quindi un modulo Comments su un articolo in cui il plugin mostra i commenti non visualizza nulla.