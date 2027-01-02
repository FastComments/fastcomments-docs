Il widget dei commenti carica un'estensione solo quando il suo script proviene da una posizione consentita dal tuo account. In caso contrario, l'estensione viene saltata e il
resto del widget si carica normalmente.

Un'estensione si carica quando il suo `path` è uno dei seguenti:

- Su un dominio configurato per il tuo account, nella pagina <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">My Domains</a>.
- Uno script che hai aggiunto ai tuoi script consentiti.
- Su un dominio che hai aggiunto ai tuoi domini consentiti, o su un sottodominio di esso.
- Su `localhost`, per lo sviluppo.

#### Consentire Script e Domini

Se ospiti le tue estensioni in un luogo diverso dal tuo sito, ad esempio su una CDN, aggiungi quella posizione nella
pagina <a href="https://fastcomments.com/auth/my-account/extension-sources" target="_blank">Extension Sources</a>. Questa pagina non è nel
menu della dashboard. Puoi trovarla anche digitando `extension` nella casella di ricerca in alto nella dashboard. Devi essere un amministratore dell'account
per aprirla.

[app-screenshot-start url='/auth/my-account/extension-sources'; selector = '.content'; alt='Pagina Extension Sources con un elenco di script consentiti e un elenco di domini consentiti, ciascuno con un campo per aggiungerne un altro'; title='Extension Sources' app-screenshot-end]

Ci sono due elenchi:

- **Allowed Scripts** consente uno script tramite il suo indirizzo `https` completo, come `https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js`.
  La query string viene ignorata, quindi puoi comunque aggiungere qualcosa come `?v=2` al `path` per bypassare le cache.
- **Allowed Domains** consente ogni script su un dominio e i suoi sottodomini, come `static.example.com`.

Ogni elenco può contenere fino a 100 voci. Non vengono fatturati come domini, e il widget dei commenti non può essere utilizzato su di essi a meno che non siano
configurati anche in My Domains.

Le modifiche possono richiedere fino a un minuto per avere effetto.

#### CDN Pubbliche

Le estensioni possono leggere e modificare tutto nel widget dei commenti, quindi consentire solo posizioni di cui ti fidi.

Le CDN pubbliche e i file host come `cdn.jsdelivr.net`, `unpkg.com` e `raw.githubusercontent.com` non possono essere aggiunti come dominio, perché chiunque
può pubblicare uno script lì. Aggiungi invece l'indirizzo del tuo script a Allowed Scripts, e includi una versione in esso se la CDN lo supporta.

#### Utilizzo dell'API

Entrambi gli elenchi fanno parte dell'oggetto `Tenant`, come `allowedExtensionScripts` e `allowedExtensionDomains`. Puoi impostarli
quando <a href="/guide-api.html#tenant-post">crei</a> o <a href="/guide-api.html#tenant-patch">aggiorni</a> un tenant.

#### La Mia Estensione Non Si Carica

Verifica che:

- Il `path` inizi con `https://`.
- Il dominio nel `path` sia configurato per il tuo account, oppure che lo script o il suo dominio sia elencato nella pagina Extension Sources.
- Il `tenantId` nella configurazione del widget sia l'account a cui l'hai aggiunto.
- L'indirizzo in Allowed Scripts abbia lo stesso percorso di quello che usi, incluse le lettere maiuscole e minuscole.