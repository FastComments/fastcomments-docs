Il widget potrebbe mostrare un errore di autorizzazione come il seguente:

<div class="screenshot white-bg">
    <div class="title">Configurazione del Dominio Mancante</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Configurazione del Dominio Mancante" />
</div>

Questo errore significa che il dominio della pagina non è nell'elenco dei domini consentiti per il tuo account FastComments.

Aggiungi il dominio del frontend che renderizza le tue voci Contentful nella [pagina di configurazione dei domini](https://fastcomments.com/auth/my-account/configure-domains) del tuo account. I domini propri di Contentful non devono essere aggiunti, perché il widget viene eseguito sulle pagine del frontend. Se il sito è servito anche da altri domini, come ambienti di staging o anteprima, aggiungi anche quei domini.