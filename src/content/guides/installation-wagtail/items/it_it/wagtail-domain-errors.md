Il widget potrebbe mostrare un errore di autorizzazione come il seguente:

<div class="screenshot white-bg">
    <div class="title">Configurazione del dominio mancante</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Configurazione del dominio mancante" />
</div>

Questo errore significa che il dominio della pagina non è nell'elenco dei domini consentiti per il tuo account FastComments.

Aggiungi il dominio da cui è servito il tuo sito Wagtail nella [pagina di configurazione dei domini](https://fastcomments.com/auth/my-account/configure-domains) del tuo account. Se il progetto ha più siti in `Settings` → `Sites`, oppure un dominio di staging separato, aggiungi ogni dominio da cui devono essere caricati i commenti.

Il widget funziona su `localhost` senza doverlo aggiungere come dominio.