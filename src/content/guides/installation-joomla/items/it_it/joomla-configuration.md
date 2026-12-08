Le impostazioni del plugin si trovano in `System > Manage > Plugins > Content - FastComments`. I moduli utilizzano il Tenant ID, la regione e le impostazioni SSO del plugin, quindi questo è l'unico posto in cui devono essere inseriti.

<div class="screenshot white-bg">
    <div class="title">Impostazioni del plugin</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-plugin-settings.webp" alt="Impostazioni del plugin" />
</div>

## Scheda Plugin

| Impostazione | Descrizione |
|---|---|
| **Tenant ID** | Il tuo FastComments Tenant ID, da [Settings > API/SSO](https://fastcomments.com/auth/my-account/api). Obbligatorio. |
| **API Secret** | Dalla stessa pagina. Necessario per Secure SSO, la sincronizzazione delle pagine e le email degli autori. |
| **Data Region** | **United States** per gli account su fastcomments.com, **European Union** per gli account su eu.fastcomments.com. **Custom** mostra i campi CDN URL e Site URL per un deployment dedicato. |
| **Commenting Style** | Comments, Live Chat, Collab Chat, Collab Chat + Comments, oppure Image Chat. Vedi Commenting Styles. |
| **Comment Counts in Listings** | Mostra il numero di commenti di ogni articolo nelle viste di categoria, blog, in evidenza e archivio. |

## Scheda Where to Show

| Impostazione | Descrizione |
|---|---|
| **Who Sees Comments** | Il livello di accesso di visualizzazione richiesto a un visitatore per vedere i commenti e i conteggi. Predefinito: Public. |
| **Categories** | Tutte le categorie, solo le categorie selezionate, oppure tutte tranne le categorie selezionate. Le sottocategorie non sono incluse automaticamente. |

Usa **Who Sees Comments** per limitare i commenti a un gruppo di utenti. L'impostazione **Access** del plugin stesso, nella colonna di destra, deve rimanere Public, perché i webhook di FastComments raggiungono il sito come ospite.

Ogni articolo può sovrascrivere queste regole dalla sua scheda FastComments nell'editor degli articoli. Vedi Per-Article Settings.

## Identificatori dei thread

Il thread di commenti di ogni articolo è identificato da `joomla-article-<id>`, utilizzando l'ID numerico dell'articolo, così il thread rimane lo stesso quando cambiano il titolo, l'alias o la categoria dell'articolo. L'URL della pagina inviato con il thread è l'URL canonico dell'articolo, senza parametri di tracciamento come `utm_source`.

<sup>Nota!</sup> Il widget dei commenti viene visualizzato solo nella vista del singolo articolo. Le viste di categoria, blog, in evidenza e archivio mostrano un conteggio dei commenti quando **Comment Counts in Listings** è attivo.