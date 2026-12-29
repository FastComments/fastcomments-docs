Le opzioni di stile e del widget sono descritte nella [Documentazione di Personalizzazione](/guide-customizations-and-configuration.html).

Le opzioni impostate nel codice vanno nell'oggetto all'interno di `window.fcConfigs` nello Smart Snippet, accanto a `tenantId`. Le opzioni che non richiedono codice possono essere impostate nella [UI di Personalizzazione del Widget](https://fastcomments.com/auth/my-account/customize-widget), senza modificare lo snippet.

## Sfondi Scuri

Il widget rileva uno sfondo scuro della pagina e passa al testo chiaro. Se il rilevamento non corrisponde al design del blog, impostare `hasDarkBackground` nel codice. Vedere [Supporto per Sfondi Scuri](/guide-customizations-and-configuration.html#has-dark-background).

## CSS Personalizzato

Il widget viene renderizzato all'interno di un iframe, quindi le impostazioni di design del blog in DropInBlog e il CSS del tuo sito web non si applicano ad esso. Aggiungi gli stili per il widget sotto `Custom CSS` nella UI di Personalizzazione del Widget, oppure passali con l'opzione `customCSS`. Vedere [Stile Personalizzato](/guide-customizations-and-configuration.html#custom-css).