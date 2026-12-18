Il modo più semplice per aggiungere FastComments a Framer è il componente codice FastComments. Non richiede codice e si adatta automaticamente alle dimensioni del thread dei commenti, quindi non ci sono altezze fisse da gestire.

1. Apri [FastComments sul Framer Marketplace](https://www.framer.com/marketplace/components/fastcomments/) e aggiungilo al tuo progetto.
2. Trascina il componente su una pagina. Per dare a ogni articolo del blog o ad altri elementi CMS il proprio thread, trascinalo invece sul template della pagina della collezione CMS.
3. Con il componente selezionato, imposta **Tenant ID** nel pannello delle proprietà a destra. Puoi trovare il tuo Tenant ID su [fastcomments.com/auth/my-account/api-secret](https://fastcomments.com/auth/my-account/api-secret).
4. [Aggiungi il dominio del tuo sito al tuo account FastComments](https://fastcomments.com/auth/my-account/configure-domains), incluso il tuo dominio `framer.website` o `framer.app` se ne usi uno, poi pubblica il tuo sito.

<div class="screenshot white-bg">
    <div class="title">Proprietà del componente FastComments</div>
    <img class="screenshot-image" src="/images/installation-guides/framer-component-properties.png" alt="Proprietà del componente FastComments" />
</div>

La canvas di Framer mostra un segnaposto per il componente. Il widget live viene eseguito in Anteprima e sul tuo sito pubblicato.

Il codice sorgente del componente è su [GitHub](https://github.com/FastComments/fastcomments-framer) se preferisci incollarlo manualmente in un nuovo file di codice.