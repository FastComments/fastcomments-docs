Una volta che FastComments è registrato con la piattaforma, gli istruttori lo aggiungono ai contenuti del corso utilizzando i flussi standard di strumenti esterni della piattaforma. Questa pagina copre Sakai 23.x e Schoology Enterprise.

#### Limitare l'Accesso Pubblico (Consigliato)

Per impostazione predefinita, i dati dei commenti di FastComments sono leggibili pubblicamente su entrambe le piattaforme. Chiunque riesca a indovinare l'URL di un thread o un endpoint API può visualizzarne i commenti, anche al di fuori di Sakai o Schoology. Per le discussioni di corso quasi certamente vorrai limitare la visualizzazione agli studenti iscritti.

Apri la tua <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">pagina di personalizzazione del widget</a> e crea una regola con **Require SSO To View Comments** abilitato, quindi imposta il livello di sicurezza su **Secure SSO** in modo che i thread possano essere caricati solo tramite il lancio LTI firmato.

Vedi [Protezione dei Thread di Commenti con Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) per la guida completa, incluso come limitare la regola a un singolo dominio o pagina.

#### Sakai

**1. Aggiungere FastComments a un sito**

Il manutentore del sito abilita lo strumento su base per-sito:

1. Apri il sito e clicca **Site Info** nella navigazione a sinistra.
2. Clicca **Manage Tools**.
3. Scorri fino all'elenco **External Tools** e attiva **FastComments**.
4. Clicca **Continue**, rivedi l'elenco degli strumenti, quindi clicca **Finish**.

FastComments ora appare come voce nella navigazione a sinistra del sito.

**2. Riordinare la voce nella navigazione a sinistra**

Vai a **Site Info** > **Tool Order**. Trascina **FastComments** nella posizione desiderata e clicca **Save**. Da questa schermata puoi anche rinominare l'etichetta della navigazione e nasconderla agli studenti.

**3. Incorporare in linea in una pagina Lessons**

Per posizionare FastComments direttamente all'interno di una pagina Lessons anziché come strumento autonomo nella navigazione a sinistra:

1. Apri lo strumento **Lessons** nel sito.
2. Clicca **Add Content** > **Add External Tool**.
3. Seleziona **FastComments** dall'elenco.
4. Se FastComments ha pubblicizzato Deep Linking durante la registrazione, Sakai apre il selettore di stile commenti di FastComments: mantieni **Comments**, oppure scegli **Collab Chat** (o **Collab Chat + Comments**) e incolla una lettura, quindi clicca **Add**. Se Deep Linking non è stato pubblicizzato, Sakai inserisce un link di lancio predefinito con i commenti.
5. Salva l'elemento Lessons.

Ogni istanza incorporata ottiene il proprio thread, limitato a quel resource link.

**4. Regolazioni dei permessi per l'accesso degli studenti**

Sakai controlla i lanci di strumenti esterni tramite i Realms. Per confermare che gli studenti possano lanciare FastComments:

1. Accedi come amministratore Sakai e apri **Administration Workspace** > **Realms**.
2. Apri il realm pertinente (ad esempio, `!site.template.course` o il realm del sito specifico).
3. Conferma che il ruolo `access` abbia `lti.launch` abilitato e che i permessi del ruolo nel gruppo **external.tools** siano concessi.
4. Salva il realm.

Per override a livello di sito, il manutentore può regolare la visibilità dello strumento per ruolo da **Site Info** > **Tool Order** nascondendo o mostrando FastComments per ruolo.

**5. Cosa vedono gli studenti**

Gli studenti cliccano la voce FastComments nella navigazione a sinistra (o scorrono fino al blocco Lessons incorporato) e arrivano direttamente alla vista dei commenti in thread. L'SSO è automatico: Sakai invia l'identità dell'utente nel lancio LTI e FastComments li autentica con il loro account Sakai.

Mappatura dei ruoli:

- Sakai `Instructor` -> moderatore FastComments
- Sakai `Admin` (admin in Administration Workspace) -> admin FastComments
- Sakai `Student` / `access` -> commentatore FastComments

**6. Insidie di Sakai**

- **Strumento non visibile in Manage Tools.** Se FastComments non appare nell'elenco External Tools, l'amministratore Sakai deve aprire il registro degli strumenti (**Administration Workspace** > **External Tools** > **FastComments**) e impostare **Stealthed** su `false`. Gli strumenti stealthed sono nascosti dal selettore Manage Tools per-sito.
- **Lanci che si interrompono in browser con sessione condivisa.** Il token CSRF del portale di Sakai è legato alla sessione del browser. Se uno studente è connesso a due siti Sakai in schede diverse o ha una sessione scaduta, il lancio restituisce un 403. Soluzione: chiudi le altre schede Sakai, esci, accedi di nuovo e rilancia. Gli amministratori possono anche aumentare `sakai.csrf.token.cache.ttl` se ciò si verifica a livello di cluster.
- **Incorporamento in frame.** Conferma che `lti.frameheight` in `sakai.properties` sia abbastanza grande (600 o superiore) in modo che il thread dei commenti non venga tagliato all'interno di una pagina Lessons.

#### Schoology

Schoology Enterprise ha due scenari di installazione. Conferma quale si applica prima di aggiungere lo strumento a un corso.

**1. Due scenari di installazione**

- **(a) Installazione a livello Enterprise.** L'amministratore di sistema Schoology ha installato FastComments a livello di organizzazione e l'ha assegnato a tutti i corsi o a modelli di corso specifici. Gli istruttori saltano l'installazione e vanno direttamente ad "Add Materials".
- **(b) Auto-installazione dell'istruttore.** L'istruttore installa lo strumento in un singolo corso da **Course Options** > **External Tools** > **Install LTI Apps**. L'auto-installazione richiede che l'amministratore di sistema abbia prima approvato l'app FastComments a livello di organizzazione.

**2. Aggiungere FastComments come materiale del corso**

All'interno del corso:

1. Apri il corso e vai a **Materials**.
2. Clicca **Add Materials** > **Add File/Link/External Tool**.
3. Scegli **External Tool**.
4. Seleziona **FastComments** dall'elenco degli strumenti registrati.
5. Imposta un **Name** (questo è ciò che gli studenti vedono nell'elenco dei materiali) e una **Description** opzionale.
6. Lascia **Enable Grading** (grade passback) **OFF**. FastComments non riporta i voti a Schoology, quindi abilitare il grade passback crea una colonna vuota nel registro dei voti.
7. Clicca **Submit**.

Il materiale ora appare nell'elenco dei materiali del corso e apre il thread FastComments quando cliccato.

**3. Incorporamento in linea tramite l'editor Rich Text**

Se l'amministratore di sistema ha abilitato il posizionamento Deep Linking per FastComments durante la registrazione, gli istruttori possono incorporare il thread dei commenti all'interno di qualsiasi campo Rich Text (istruzioni di compiti, corpi di pagina, prompt di discussione):

1. Apri l'editor Rich Text nella pagina di destinazione.
2. Clicca l'icona **External Tool** (pezzo di puzzle) nella barra degli strumenti.
3. Scegli **FastComments**.
4. Nel selettore di stile commenti di FastComments, mantieni **Comments** o scegli uno stile Collab Chat e incolla una lettura, quindi clicca **Add**. Vedi [Stili di Commento](#lti-commenting-styles).
5. Salva la pagina.

Se il pulsante External Tool non appare nell'editor Rich Text, Deep Linking è disabilitato per questo strumento su questo tenant. Vedi le insidie sotto.

**4. Visibilità e assegnazioni per sezione**

Schoology limita la disponibilità dello strumento per sezione tramite Course Options:

1. Dal corso, clicca **Course Options** > **External Tools**.
2. Per ogni app LTI installata, controlli se è disponibile per tutte le sezioni del corso o per sezioni specifiche.
3. Per limitare FastComments a determinate sezioni, deseleziona le sezioni che non dovrebbero vedere lo strumento.
4. L'accesso a livello di sezione controlla anche quali sezioni vedono la voce **Add Materials** > **External Tool** per FastComments.

**5. Cosa vedono gli studenti**

Gli studenti cliccano il materiale FastComments (o scorrono fino all'incorporamento in linea) e arrivano alla discussione in thread. L'SSO è automatico tramite il lancio LTI di Schoology con il loro account Schoology.

Mappatura dei ruoli:

- Schoology `Administrator` -> admin FastComments
- Schoology `Instructor` -> moderatore FastComments
- Schoology `Student` -> commentatore FastComments

**6. Insidie di Schoology**

- **Solo Enterprise.** Gli account Schoology personali e gratuiti non possono installare strumenti LTI 1.3. Se il tuo tenant è sul piano gratuito, l'opzione **External Tools** è assente da Course Options. Effettua l'upgrade a Schoology Enterprise per usare FastComments.
- **Deep Linking disabilitato per impostazione predefinita del tenant.** Alcuni tenant Schoology limitano il posizionamento Deep Linking a livello di organizzazione. Quando è così, gli istruttori vedono solo il flusso **Add Materials** > **External Tool** e non il pulsante External Tool nell'editor Rich Text. Per abilitare l'incorporamento in linea, l'amministratore di sistema va a **System Settings** > **Integration** > **LTI 1.3** > **FastComments** e abilita il posizionamento **Content Item / Deep Linking**, quindi salva.
- **Override di assegnazione per sezione.** Se FastComments è assegnato a livello enterprise ma l'istruttore non lo vede in **Add Materials**, la sezione del corso è esclusa dall'assegnazione a livello di organizzazione. Chiedi all'amministratore di sistema di aggiungere la sezione all'assegnazione dell'app FastComments.
- **Nome del materiale vs. identità del thread.** Rinominare il materiale in Schoology non sposta il thread dei commenti. I thread sono associati all'ID del resource link LTI, quindi una rinomina mantiene lo stesso thread; eliminare e ricreare il materiale crea un thread nuovo e vuoto.