#### Come Appaiono i Commenti nei Tuoi Corsi

Una volta abilitata l'integrazione LTI e installata l'External App, FastComments funziona automaticamente in base ai placement che hai configurato:

#### Vista Assegnazione

Se il placement **Assignment View** è abilitato, i commenti appaiono automaticamente sotto ogni assegnazione del corso. Studenti e docenti vedono una sezione di commenti con thread quando visualizzano un'assegnazione. Non è necessaria alcuna configurazione aggiuntiva per ogni assegnazione.

Ogni assegnazione ha il proprio thread di commenti separato.

#### Pulsante Rich Content Editor

Se il placement **Editor Button** è abilitato, i docenti possono aggiungere FastComments a qualsiasi contenuto che utilizza il Rich Content Editor:

1. Modifica una **Pagina**, un **Quiz** o un **Annuncio**.
2. Nella barra degli strumenti del Rich Content Editor, clicca il pulsante **FastComments**.
3. Scegli uno stile di commento: **Comments**, **Collab Chat** o **Collab Chat + Comments**. Per gli stili Collab Chat, dai un titolo alla lettura e incolla il suo testo. Vedi [Stili di Commento](#canvas-lms-commenting-styles).
4. Clicca **Add**. FastComments viene incorporato nel contenuto.
5. Salva la pagina.

Quando gli studenti visualizzano la pagina, FastComments incorporato si carica con un thread unico per quella pagina.

**Vedi un link FastComments invece?** Prima di dicembre 2026, il pulsante dell'editor inseriva un link alla discussione invece di incorporarla. Quei link continuano a funzionare: gli studenti possono aprire la discussione da essi. Per incorporarla nella pagina, aggiungi di nuovo FastComments con il pulsante dell'editor. Il thread incorporato è uno nuovo, quindi conserva il vecchio link se ha già una discussione che gli studenti dovrebbero ancora trovare.

#### Moduli

I docenti possono anche aggiungere FastComments come elemento del modulo, che è il modo abituale per assegnare una lettura Collab Chat:

1. Apri la pagina **Modules** del corso.
2. Clicca **+** su un modulo per aggiungere un elemento e scegli **External Tool**.
3. Clicca **FastComments** nell'elenco.
4. Scegli uno stile di commento e, per Collab Chat, dai un titolo alla lettura e incolla il suo testo. Clicca **Add**.
5. Clicca **Add Item**. Pubblica l'elemento quando sei pronto perché gli studenti lo vedano.

Canvas mostra il titolo della pagina dell'elemento del modulo dal titolo della lettura. Gli studenti aprono l'elemento e vedono la lettura, con Collab Chat allegato.

**FastComments non è elencato tra gli External Tool?** Il placement per gli elementi del modulo è stato aggiunto a dicembre 2026. Canvas legge i placement di uno strumento quando la Developer Key viene salvata, quindi le chiavi create prima di quella data offrono solo i placement Assignment View e Editor Button. Un amministratore Canvas può aggiungerlo aprendo **Admin > Developer Keys**, modificando la chiave FastComments e salvandola di nuovo, così Canvas ricarica la configurazione dal tuo Configuration URL. Se FastComments è stato installato tramite Dynamic Registration prima di quella data, <a href="https://fastcomments.com/auth/my-account/help" target="_blank">contattaci</a> e ti aiuteremo ad aggiungere il placement. Nel frattempo, l'Editor Button offre già tutti gli stili di commento.

#### SSO Automatico

In ogni placement, gli studenti accedono automaticamente tramite il loro account Canvas. Nomi, email e avatar sono sincronizzati tramite il lancio LTI, non è necessario alcun login separato.

#### Bloccare l'Accesso Pubblico (Consigliato)

Per impostazione predefinita, i dati dei commenti di FastComments sono leggibili pubblicamente. Chiunque riesca a indovinare l'URL di un thread o un endpoint API può visualizzarne i commenti, anche al di fuori di Canvas. Per le discussioni di corso, quasi sicuramente vorrai limitare la visualizzazione ai soli studenti iscritti.

Apri la tua <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">pagina di personalizzazione del widget</a> e crea una regola con **Require SSO To View Comments** abilitato, poi imposta il livello di sicurezza su **Secure SSO** affinché i thread possano essere caricati solo tramite il lancio LTI firmato.

Vedi [Proteggere i Thread di Commenti con Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) per la guida completa, incluso come limitare la regola a un singolo dominio o pagina.