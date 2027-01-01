Le impostazioni di accesso ai lettori `Private` e `Mixed` di Document360 controllano chi può aprire un articolo. Non controllano l'accesso ai suoi commenti, che sono archiviati in FastComments. Per impostazione predefinita, i dati dei commenti in FastComments sono pubblicamente disponibili.

Il codice in questa guida non passa il lettore connesso di Document360 a FastComments. I lettori di una knowledge base privata commentano allo stesso modo dei lettori di una pubblica.

FastComments può autenticare i commentatori tramite Single Sign-On (SSO) e può limitare la lettura e la scrittura dei commenti agli utenti SSO. L'SSO sicuro richiede un server che crei un payload firmato per ogni utente. FastComments non fornisce un'integrazione SSO pronta all'uso per Document360.

Vedi la [documentazione SSO](/guide-customizations-and-configuration.html#sso) e [Require SSO To View Comments](/guide-customizations-and-configuration.html#sso-require-to-view-comments).