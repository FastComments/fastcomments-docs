le app itslearning estendono il menu **Aggiungi** di un corso, e le risorse create con un'app possono essere aggiunte a un piano.

#### Aggiungere FastComments a un piano

1. Apri il corso e clicca sul titolo del piano. Se il piano non si trova nella pagina iniziale del corso, cercalo nella scheda **Piani**.
2. Nella sezione **Risorse e attività**, clicca su **Aggiungi**.
3. Clicca su **Mostra tutto** per elencare tutti i tipi di risorse disponibili.
4. Seleziona **FastComments**.
5. Nell'impostazione **Visibilità** del piano e nelle impostazioni della risorsa, attiva **Visibile per gli studenti**.

Le risorse aggiunte dalla scheda **Risorse** del corso invece che da un piano non vengono aggiunte a un piano.

#### Identità del thread

Ogni risorsa FastComments ha il proprio thread di commenti, basato sull'ID del link di risorsa LTI.
#### Limitare l'accesso pubblico (consigliato)

Per impostazione predefinita, i dati dei commenti di FastComments sono leggibili pubblicamente. Chiunque riesca a indovinare l'URL di un thread o un endpoint API può visualizzarne i commenti, anche al di fuori di itslearning. Per le discussioni dei corsi, limita la visualizzazione agli utenti che avviano FastComments da itslearning.

Apri la tua <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">pagina di personalizzazione del widget</a> e crea una regola con **Require SSO To View Comments** abilitato, quindi imposta il livello di sicurezza su **Secure SSO** in modo che i thread possano essere caricati solo tramite il launch LTI firmato.

Consulta [Protezione dei thread di commenti con Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) per la guida completa, incluso come limitare la regola a un singolo dominio o pagina.