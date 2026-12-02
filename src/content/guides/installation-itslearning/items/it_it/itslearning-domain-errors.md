Il widget potrebbe mostrare un errore di autorizzazione come il seguente:

<div class="screenshot white-bg">
    <div class="title">Configurazione del Dominio Mancante</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Configurazione del Dominio Mancante" />
</div>

Questo errore significa che il dominio della pagina non è nell'elenco dei domini consentiti per il tuo account FastComments.

Un avvio LTI da itslearning carica il thread dei commenti su una pagina servita da `fastcomments.com`, quindi il dominio di itslearning non deve essere aggiunto per gli avvii LTI.

Se incorpori anche il codice del widget FastComments direttamente in altre pagine, aggiungi il dominio di quelle pagine nella [pagina di configurazione dei domini](https://fastcomments.com/auth/my-account/configure-domains) del tuo account.