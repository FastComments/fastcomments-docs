#### Come appaiono i commenti nei tuoi corsi

Una volta abilitata l'integrazione LTI e installata l'External App, FastComments funziona automaticamente in base alle placements che hai configurato:

#### Assignment View

Se la placement **Assignment View** è abilitata, i commenti appaiono automaticamente sotto ogni assignment del corso. Studenti e docenti vedono una sezione di commenti thread quando visualizzano un assignment. Non è necessaria alcuna configurazione aggiuntiva per ogni assignment.

Ogni assignment ha il proprio thread di commenti separato.

#### Rich Content Editor Button

Se la placement **Editor Button** è abilitata, i docenti possono aggiungere FastComments a qualsiasi contenuto che utilizza il Rich Content Editor:

1. Modifica una **Page**, un **Quiz** o un **Announcement**.
2. Nella barra degli strumenti del Rich Content Editor, clicca il pulsante **FastComments**.
3. Scegli uno stile di commento: **Comments**, **Collab Chat** o **Collab Chat + Comments**. Per gli stili Collab Chat, dai un titolo alla lettura e incolla il suo testo. Vedi [Stili di commento](#canvas-lms-commenting-styles).
4. Clicca **Add**. FastComments viene incorporato nel contenuto.
5. Salva la pagina.

Quando gli studenti visualizzano la pagina, FastComments incorporato si carica con un thread unico per quella pagina.

#### Modules

I docenti possono anche aggiungere FastComments come elemento del modulo, che è il modo usuale per assegnare una lettura Collab Chat:

1. Apri la pagina **Modules** del corso.
2. Clicca **+** su un modulo per aggiungere un elemento e scegli **External Tool**.
3. Clicca **FastComments** nell'elenco.
4. Scegli uno stile di commento e, per Collab Chat, dai un titolo alla lettura e incolla il suo testo. Clicca **Add**.
5. Clicca **Add Item**. Pubblica l'elemento quando sei pronto per farlo vedere agli studenti.

Canvas mostra il titolo della pagina dell'elemento del modulo dal titolo della lettura. Gli studenti aprono l'elemento e vedono la lettura, con Collab Chat allegato.

**FastComments non è elencato tra gli External Tool?** La placement per gli elementi del modulo è stata aggiunta a dicembre 2026. Canvas legge le placements di uno strumento quando la Developer Key viene salvata, quindi le chiavi create prima di quella data offrono solo le placements Assignment View ed Editor Button. Un amministratore Canvas può aggiungerla aprendo **Admin > Developer Keys**, modificando la chiave FastComments e salvandola di nuovo, in modo che Canvas ricarichi la configurazione dal tuo Configuration URL. Se FastComments era stato installato tramite Dynamic Registration prima di allora, <a href="https://fastcomments.com/auth/my-account/help" target="_blank">contattaci</a> e ti aiuteremo ad aggiungere la placement. Nel frattempo, l'Editor Button offre già tutti gli stili di commento.

#### SSO automatico

In ogni placement, gli studenti accedono automaticamente tramite il loro account Canvas. Nomi, email e avatar vengono sincronizzati tramite l'LTI launch, senza bisogno di un login separato.

#### Limita l'accesso pubblico (consigliato)

Per impostazione predefinita, i dati dei commenti di FastComments sono leggibili pubblicamente. Chiunque riesca a indovinare l'URL di un thread o un endpoint API può visualizzarne i commenti, anche al di fuori di Canvas. Per le discussioni di corso, quasi certamente vorrai limitare la visualizzazione agli studenti iscritti.

Apri la tua <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">pagina di personalizzazione del widget</a> e crea una regola con **Require SSO To View Comments** abilitato, poi imposta il livello di sicurezza su **Secure SSO** in modo che i thread possano essere caricati solo tramite l'LTI launch firmato.

Vedi [Protezione dei thread di commenti con Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) per la guida completa, incluso come limitare la regola a un singolo dominio o pagina.