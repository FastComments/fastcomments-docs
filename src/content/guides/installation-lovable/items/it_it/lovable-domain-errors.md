Il widget potrebbe mostrare un errore di autorizzazione come il seguente:

<div class="screenshot white-bg">
    <div class="title">Configurazione del Dominio Mancante</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Configurazione del Dominio Mancante" />
</div>

Questo errore significa che il dominio della pagina non è nell'elenco dei domini consentiti per il tuo account FastComments.

Aggiungi ogni dominio che dovrebbe caricare i commenti nella [pagina di configurazione dei domini](https://fastcomments.com/auth/my-account/configure-domains) del tuo account:

- L'indirizzo pubblicato, che ha la forma `your-app.lovable.app`. I workspace sui piani Business ed Enterprise possono utilizzare indirizzi della forma `app-name.workspace-subdomain.lovable.app`.
- Il tuo dominio personalizzato, se l'app ne ha uno. Lovable offre domini personalizzati sui piani a pagamento. Quando un dominio personalizzato è impostato come dominio principale, l'indirizzo `lovable.app` e gli altri domini dell'app reindirizzano ad esso.
- L'anteprima, se il widget dovrebbe caricarsi anche lì. L'anteprima ha un proprio indirizzo. Apri l'anteprima in una nuova scheda e copia il nome host dalla barra degli indirizzi del browser.

Aggiungi il nome host completo, inclusa la parte prima di `lovable.app`. Non aggiungere `lovable.app` da solo, perché le app di altri utenti Lovable sono pubblicate sullo stesso dominio.

Se cambi il sottodominio dell'URL nelle impostazioni del progetto Lovable, l'app pubblicata si sposta su un nuovo indirizzo `lovable.app`. Aggiungi il nuovo indirizzo al tuo account FastComments.