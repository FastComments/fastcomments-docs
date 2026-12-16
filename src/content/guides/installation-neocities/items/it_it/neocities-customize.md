Le opzioni di stile e del widget sono descritte nella [Documentazione di Personalizzazione](/guide-customizations-and-configuration.html).

Le opzioni impostate nel codice vanno nell'oggetto passato a `window.FastCommentsUI`. Le opzioni che non richiedono codice possono essere impostate nella [UI di Personalizzazione del Widget](https://fastcomments.com/auth/my-account/customize-widget).

## Sfondi Scuri

Il widget rileva uno sfondo scuro della pagina e passa al testo chiaro. Se il rilevamento non corrisponde al design del sito, impostare `hasDarkBackground` nel codice. Vedere [Supporto per Sfondi Scuri](/guide-customizations-and-configuration.html#has-dark-background).

## CSS Personalizzato

Il widget viene renderizzato all'interno di un iframe, quindi i file CSS del sito Neocities non si applicano ad esso. Aggiungere gli stili per il widget sotto `Custom CSS` nella UI di Personalizzazione del Widget, oppure passarli con l'opzione `customCSS`. Vedere [Stile Personalizzato](/guide-customizations-and-configuration.html#custom-css).

Per rimuovere gli stili predefiniti del widget e stilizzarlo da una base vuota, vedere [Disabilitazione di Tutti gli Stili Predefiniti](/guide-customizations-and-configuration.html#no-styles).