L'integrazione LTI 1.3 di FastComments segue il principio dei privilegi minimi: utilizza solo i claim di lancio necessari per identificare l'utente, collegare i commenti al corso e alla risorsa corretti e applicare i permessi basati sui ruoli.

Il resto di questa pagina mappa ogni claim consumato dall'integrazione, ogni servizio LTI Advantage non richiesto e ogni categoria di dati non raccolti. I revisori di sicurezza e procurement possono ricavare le risposte direttamente dalle tabelle sottostanti.

## Elementi di Dati Ricevuti dall'LMS

Ogni lancio LTI 1.3 trasporta un JWT firmato dall'LMS. FastComments estrae i seguenti claim da quel JWT e non utilizza nient'altro:

| Campo | Claim LTI | Scopo | Richiesto | Memorizzato |
|-------|-----------|---------|----------|--------|
| Identificatore utente | `sub` | Identifica l'utente in modo coerente tra i lanci, così che la stessa persona corrisponda allo stesso utente SSO FastComments | Sì | Sì, come parte di un ID SSO interno stabile |
| Nome visualizzato | `name` | Attribuzione mostrata accanto ai commenti dell'utente | Sì (fallback a "LMS User" se assente) | Sì |
| Email | `email` | Corrispondenza account, notifiche, moderazione, corrispondenza di supporto | Opzionale (l'integrazione funziona senza) | Sì quando fornita |
| URL avatar | `picture` | Visualizzato sui commenti dell'utente | Opzionale | Solo URL; FastComments non scarica né rihosta l'immagine |
| Ruoli | `https://purl.imsglobal.org/spec/lti/claim/roles` | Determina se l'utente è amministratore, docente (moderatore) o studente | Sì | Flag derivati `isAdmin` / `isModerator` sulla sessione SSO |
| Contesto corso | `https://purl.imsglobal.org/spec/lti/claim/context` (`id`, `title`) | Associa il thread di commenti al corso LMS corretto | Sì | Sì, come parte dell'identificatore di pagina risolto |
| Resource link | `https://purl.imsglobal.org/spec/lti/claim/resource_link` (`id`) | Associa i commenti all'attività o al posizionamento dello strumento corretto all'interno del corso | Sì quando presente | Sì, come parte dell'identificatore di pagina risolto |
| Deployment ID | `https://purl.imsglobal.org/spec/lti/claim/deployment_id` | Instrada il lancio alla configurazione tenant FastComments corretta | Sì | Sì, sul record di configurazione LTI di FastComments |

## Claim e Scope Dichiarati alla Registrazione

Durante la Dynamic Registration LTI 1.3, FastComments si registra con `scope: ""` (nessuno scope OAuth aggiuntivo) e dichiara solo questi claim OpenID Connect:

`iss`, `sub`, `name`, `email`, `picture`

Registra due tipi di messaggio:

- `LtiResourceLinkRequest` - il lancio standard del corso in FastComments.
- `LtiDeepLinkingRequest` - consente ai docenti di posizionare lo strumento FastComments all'interno di un corso.

Non vengono richiesti token di accesso aggiuntivi all'LMS.

## Servizi LTI Advantage Non Richiesti

| Servizio / scope | Richiesto? | Motivo |
|------------------|------------|--------|
| Names and Role Provisioning Services (NRPS) | No | L'integrazione non necessita dell'elenco dei partecipanti al corso; l'identità dell'utente arriva con ogni lancio |
| Assignment and Grade Services (AGS) - scope lineitem, score, result | No | L'integrazione non è consapevole del registro dei voti |
| Deep Linking oltre il ritorno standard di posizionamento | Nessun dato aggiuntivo | Il deep linking è utilizzato solo per il posizionamento dello strumento da parte dei docenti; nessun contenuto del corso viene enumerato. Per gli stili Collab Chat, FastComments memorizza il titolo e il testo che il docente incolla nel proprio selettore, non nulla letto dall'LMS |

## Dati Non Raccolti

Oltre a LTI stesso, FastComments non richiede né riceve quanto segue dall'LMS o dall'utente:

| Categoria | Raccolti? |
|----------|------------|
| Voti degli studenti | No |
| Consegne dei compiti | No |
| Registri di presenza | No |
| Elenchi completi dei partecipanti al corso | No |
| Identificatori governativi | No |
| Data di nascita | No |
| Indirizzo postale o numero di telefono | No |
| Informazioni finanziarie | No |
| Credenziali amministrative dell'LMS | No |

## Confini di Accesso

- FastComments riceve dati solo all'interno di un lancio LTI 1.3 autorizzato e firmato dalle chiavi registrate dell'LMS. L'integrazione non richiama l'LMS per informazioni aggiuntive.
- I token di lancio sono monouso e di breve durata. I token riprodotti o scaduti vengono rifiutati.
- Gli amministratori LMS controllano dove lo strumento viene distribuito all'interno della loro piattaforma. D2L Brightspace, ad esempio, supporta lo scoping per org-unit per deployment e impostazioni di sicurezza per deployment, che consentono agli amministratori di limitare lo strumento a corsi o org unit specifici anziché renderlo disponibile globalmente. Moodle, Blackboard, Sakai e Schoology offrono controlli equivalenti per deployment nelle loro implementazioni LTI 1.3.

## Archiviazione e Conservazione

FastComments conserva i dati derivati da LTI per la durata del servizio di commenti attivo e secondo le impostazioni di conservazione configurate dal cliente. I dati dei commenti sono archiviati in storage di produzione crittografato a riposo. In caso di chiusura dell'account o richiesta scritta di eliminazione, FastComments elimina o anonimizza i dati del cliente secondo l'accordo applicabile.

Per i dettagli completi su archiviazione e gestione dei dati, consultare la <a href="https://fastcomments.com/privacy-policy" target="_blank">Informativa sulla Privacy di FastComments</a>.

## Frequenza di Revisione

Qualsiasi nuova funzionalità LTI che richiederebbe claim, scope o servizi LTI Advantage aggiuntivi viene esaminata prima del rilascio per confermare che l'accesso richiesto sia necessario e proporzionato alla funzionalità che viene rilasciata.

## Dichiarazione Breve per i Questionari di Sicurezza

> FastComments applica i privilegi minimi e la minimizzazione dei dati alla sua integrazione LTI 1.3. L'integrazione utilizza solo i claim di lancio LTI necessari per autenticare l'utente (`sub`, `name`, `email`, `picture`), determinarne il ruolo e identificare il corso e la risorsa a cui appartengono i commenti. FastComments non richiede Names and Role Provisioning Services, Assignment and Grade Services, dati del registro dei voti, presenza, elenchi completi dei partecipanti o accesso amministrativo all'LMS. Gli amministratori LMS mantengono il controllo su quali org unit, corsi e deployment lo strumento è disponibile.