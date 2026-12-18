FastComments supporta anche la registrazione dinamica LTI 1.3 in Canvas. Invece di creare una Developer Key e copiare manualmente un Client ID, Canvas registra FastComments per te, e un codice di registrazione lo collega al tuo account FastComments.

#### Ottieni un codice di registrazione

1. Vai alla <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">tua pagina di configurazione LTI 1.3 di FastComments</a>.
2. Lascia **Platform** su **Auto-detect** e clicca **Generate URL**.
3. Conserva l'URL che appare. Il codice è l'ultima parte di esso. Scade 30 minuti dopo la generazione e funziona una sola volta.

#### Registra FastComments in Canvas

1. Accedi a Canvas come amministratore e vai su **Admin** > il tuo account > **Apps** > **Manage**.
2. Clicca **Install a New App**, scegli **Dynamic Registration** e inserisci questo **Dynamic Registration URL**:

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. Canvas apre una schermata di FastComments che richiede un codice di registrazione. Incolla l'URL del passaggio precedente (oppure solo il codice alla fine di esso) e clicca **Connect**.
4. Rivedi l'app in Canvas e completa l'installazione. FastComments richiede i placement **Assignment View**, **Rich Content Editor** e **Link Selection** (voce di modulo) e il livello di privacy **Public**, quindi nomi, email e avatar vengono usati per autenticare studenti e docenti.

La nuova configurazione appare sulla <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">tua pagina Canvas LTI di FastComments</a>, e i lanci funzionano allo stesso modo di una configurazione creata con una Developer Key. Continua con [Add to a Course](#canvas-lms-add-to-course).

Se la schermata del codice indica che il codice non è stato trovato, è scaduto o è già stato utilizzato. Genera un nuovo URL e riprova.