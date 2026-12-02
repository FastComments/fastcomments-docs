Lo stile e il comportamento del widget possono essere modificati per adattarli al tuo sito, sia nella pagina di personalizzazione del widget FastComments sia aggiungendo opzioni all'oggetto di configurazione nello snippet.

Consulta la [Documentazione sulla Personalizzazione](/guide-customizations-and-configuration.html) per le opzioni disponibili.

Per mostrare gli utenti registrati su Craft come autori dei commenti, usa [FastComments Secure SSO](/guide-customizations-and-configuration.html#sso-secure). L'hash di verifica SSO è un hash HMAC-SHA256 calcolato con il tuo segreto API FastComments, quindi deve essere generato in codice PHP lato server e passato al template. Non calcolarlo in JavaScript nel browser né esporre il segreto API nell'output di un template.