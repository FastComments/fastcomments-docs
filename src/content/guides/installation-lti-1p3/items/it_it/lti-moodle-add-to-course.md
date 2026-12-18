Questa guida copre l'aggiunta di FastComments a un corso Moodle 4.x dopo che un amministratore del sito ha registrato lo strumento e lo ha impostato per la visualizzazione nel selettore delle attività. Se FastComments non è ancora stato registrato, consulta prima la guida alla registrazione di Moodle.

#### Aprire il Corso in Modalità Modifica

1. Accedi a Moodle come Insegnante con permessi di modifica (o superiore) per il corso.
2. Apri il corso.
3. Attiva **Modalità modifica** usando l'interruttore nell'angolo in alto a destra dell'intestazione del corso.

Moodle 4.x ha sostituito il menu a tendina legacy "Aggiungi un'attività o una risorsa" usato in 3.x con una finestra di dialogo a schermo intero per la scelta delle attività. Moodle 4.5 mantiene lo stesso selettore ma aggiunge una riga di preferiti in alto, quindi fissare FastComments una volta lo rende più rapido da raggiungere nelle sezioni successive.

#### Aggiungere l'Attività FastComments

1. Scorri fino alla sezione del corso (argomento o settimana) in cui dovrebbe trovarsi la discussione.
2. Fai clic su **Aggiungi un'attività o una risorsa** in fondo a quella sezione.
3. Nella finestra di dialogo del selettore, seleziona **FastComments**. Se non lo vedi, vai alla sezione sugli avvertenze qui sotto.

Si apre il modulo delle impostazioni dell'attività. I campi che contano:

- **Nome attività** (obbligatorio). Mostrato nella pagina del corso e nel registro dei voti. Esempio: `Week 3 Discussion`.
- **Descrizione attività**. Testo introduttivo opzionale visualizzato sopra il thread dei commenti.
- **Mostra descrizione nella pagina del corso**. Spunta questa opzione se vuoi che la descrizione sia visibile senza dover accedere all'attività.
- **Strumento preconfigurato**. Impostato su `FastComments` (selezionato automaticamente quando avviato dal selettore). Non modificarlo.
- **Contenitore di avvio**. Imposta su **Nuova finestra**. Vedi la sezione avvertenze per il motivo per cui "Stessa finestra" si rompe in alcune distribuzioni Moodle.
- **URL strumento**, **Chiave pubblica**, **Segreto condiviso**, **Parametri personalizzati**. Lascia vuoti. La Registrazione Dinamica li ha gestiti a livello di sito.

Scorri in fondo e fai clic su **Salva e torna al corso** (oppure **Salva e visualizza** per aprire subito l'attività).

L'attività appare come una riga nella sezione con l'icona di FastComments. Gli studenti fanno clic sulla riga per aprire il thread dei commenti.

#### Incorporare FastComments in Linea con l'Editor

Per un thread all'interno di una Pagina, capitolo di un Libro, Lezione o qualsiasi altra risorsa che usa l'editor Atto o TinyMCE:

1. Apri la risorsa in modalità modifica.
2. Posiziona il cursore dove dovrebbe apparire il thread.
3. Nella barra degli strumenti dell'editor, fai clic sul pulsante **LTI** / **Strumento esterno**. In Atto è etichettato "Inserisci contenuto LTI Advantage". In TinyMCE (predefinito in Moodle 4.3+) si trova nel menu **Altro** come **Strumenti esterni**.
4. Scegli **FastComments** dall'elenco degli strumenti.
5. FastComments chiede uno stile di commento. Mantieni **Comments** per un thread di commenti, oppure scegli **Collab Chat** (o **Collab Chat + Comments**) e incolla un testo di lettura affinché gli studenti lo evidenzino e ne discutano in linea. Fai clic su **Aggiungi**. Vedi [Stili di Commento](#lti-commenting-styles).
6. L'editor inserisce un blocco segnaposto LTI. Salva la risorsa.

Ogni istanza incorporata è un thread distinto associato all'ID dell'elemento di contenuto deep-link, quindi una Pagina con tre incorporamenti FastComments ottiene tre thread indipendenti.

#### Limitare l'Accesso e Impostazioni di Gruppo

Le impostazioni standard delle attività Moodle si applicano alle attività FastComments:

- **Impostazioni comuni del modulo** > **Modalità gruppo**. Impostarla su **Gruppi separati** o **Gruppi visibili** non divide da sola FastComments in thread per gruppo. La modalità gruppo di Moodle filtra solo il registro dei voti e l'elenco dei membri. Per eseguire un thread separato per gruppo, aggiungi un'attività FastComments per gruppo e usa **Limita accesso** per delimitare ciascuna.
- **Limita accesso** > **Aggiungi restrizione**. Supporta le condizioni standard di Moodle: **Data**, **Voto**, **Gruppo**, **Raggruppamento**, **Profilo utente** e insiemi di restrizioni annidati. Usa **Gruppo** per bloccare un'attività FastComments a un singolo gruppo.
- **Completamento attività**. Imposta su **Gli studenti devono visualizzare questa attività per completarla** se vuoi il tracciamento del completamento. FastComments attualmente non riporta a Moodle un evento di completamento oltre all'avvio.

#### Mappatura dei Ruoli

FastComments legge il claim LTI `roles` che Moodle invia a ogni avvio e lo mappa come segue:

- Moodle **Manager** o **Amministratore del sito** -> FastComments **admin**
- Moodle **Insegnante con permessi di modifica** o **Insegnante senza permessi di modifica** -> FastComments **moderator**
- Moodle **Studente** -> FastComments **commenter**
- Moodle **Ospite** -> sola lettura

Gli amministratori possono eliminare qualsiasi commento, bannare utenti e modificare le impostazioni del thread. I moderatori possono eliminare e approvare i commenti all'interno del thread in cui sono stati avviati. I ruoli Moodle personalizzati ereditano la mappatura dell'archetipo da cui sono stati clonati.

#### Cosa Vedono gli Studenti

Gli studenti fanno clic sull'attività FastComments (o scorrono fino al blocco incorporato all'interno di una Pagina o di un Libro). Moodle invia la loro identità a FastComments tramite l'avvio LTI:

- Nessuna schermata di accesso. FastComments li autentica usando l'account Moodle.
- Il loro nome visualizzato, email e avatar provengono da Moodle.
- Il thread è delimitato da `(Moodle site, course, resource link ID)`, quindi la stessa attività duplicata in un altro corso ottiene un thread nuovo.
- Risposte in thread, votazioni e notifiche funzionano allo stesso modo di un thread FastComments autonomo.

#### Bloccare l'Accesso Pubblico (Consigliato)

Per impostazione predefinita, i dati dei commenti FastComments sono leggibili pubblicamente. Chiunque riesca a indovinare l'URL di un thread o un endpoint API può visualizzarne i commenti, anche al di fuori di Moodle. Per le discussioni di un corso quasi certamente vorrai limitare la visualizzazione ai soli studenti iscritti.

Apri la tua <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">pagina di personalizzazione del widget</a> e crea una regola con **Require SSO To View Comments** abilitato, poi imposta il livello di sicurezza su **Secure SSO** affinché i thread possano essere caricati solo tramite l'avvio LTI firmato.

Vedi [Proteggere i Thread di Commenti con Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) per la procedura completa, incluso come delimitare la regola a un singolo dominio o pagina.

#### Avvertenze su Moodle

**FastComments mancante nel selettore delle attività.** L'amministratore del sito ha registrato lo strumento ma non ha impostato **Utilizzo configurazione strumento** su **Mostra nel selettore attività e come strumento preconfigurato**. Correggi questo in **Amministrazione del sito** > **Plugin** > **Moduli attività** > **Strumento esterno** > **Gestisci strumenti** > icona ingranaggio sul riquadro FastComments.

**L'avvio fallisce o mostra un frame vuoto quando impostato su "Stessa finestra".** I cookie di sessione di Moodle usano `SameSite=Lax` per impostazione predefinita, e alcuni browser li eliminano sulla POST cross-site che LTI 1.3 usa per tornare da FastComments. Imposta **Contenitore di avvio** su **Nuova finestra** nell'attività. Questo è un requisito imprescindibile per FastComments incorporato all'interno di una Pagina o di un Libro, poiché il percorso di avvio incorporato nell'editor apre sempre una nuova finestra.

**Il claim `iss` è l'URL del sito Moodle, non un ID tenant.** FastComments usa l'URL del sito Moodle (il valore di configurazione `wwwroot`) come issuer LTI. Se la tua istanza Moodle si sposta su un nuovo dominio o cambi `wwwroot`, i thread FastComments esistenti restano legati al vecchio issuer e non corrisponderanno ai nuovi avvii. Registra nuovamente lo strumento con il nuovo URL e migra i thread tramite l'amministrazione di FastComments se necessario.

**Backup e ripristino dell'attività.** Eseguire il backup di un corso e ripristinarlo in un nuovo corso crea nuovi ID di link di risorsa, quindi le attività FastComments ripristinate partono con thread vuoti. Il corso originale conserva i thread originali. Questo è un comportamento previsto, non un bug.

**TinyMCE predefinito in Moodle 4.5.** Moodle 4.5 viene fornito con TinyMCE come editor predefinito per le nuove installazioni. Il pulsante Strumento esterno si trova nel menu **Altro** (`...`) anziché nella barra degli strumenti principale. I siti più vecchi aggiornati da 4.1 mantengono Atto a meno che un amministratore non abbia cambiato il predefinito.