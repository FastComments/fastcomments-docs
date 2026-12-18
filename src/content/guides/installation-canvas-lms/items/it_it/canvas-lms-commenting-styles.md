Ogni volta che un docente aggiunge FastComments a una Pagina, Quiz, Annuncio o Modulo, FastComments chiede quale stile di commento utilizzare. Si tratta degli stessi tre stili dei nostri plugin per Moodle, Open LMS, Chamilo e Open edX.

<div class="screenshot white-bg">
    <div class="title">Scelta dello stile di commento in Canvas</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-picker.png" alt="Il selettore dello stile di commento di FastComments all'interno della finestra di dialogo Link Resource from External Tool di Canvas" />
</div>

#### Comments

Una discussione in thread. Gli utenti pubblicano commenti, rispondono, votano e usano le menzioni. **Comments** è selezionato per impostazione predefinita e aggiunge lo stesso thread di commenti delle versioni precedenti dell'integrazione, quindi i docenti che vogliono solo i commenti fanno clic su **Add** e hanno finito.

I commenti sotto gli incarichi (il posizionamento **Assignment View**) utilizzano sempre questo stile. Lì non viene chiesto nulla.

#### Collab Chat

Per l'annotazione sociale di una lettura. Il docente assegna un titolo alla lettura e incolla il suo testo (da un documento, una pagina web o da qualsiasi altra fonte). Titoli, elenchi, link, tabelle e formattazione vengono mantenuti. Le immagini vengono mantenute quando si caricano tramite `https`.

Gli studenti aprono la lettura in Canvas, evidenziano qualsiasi passaggio e discutono quel passaggio in una chat che si apre proprio accanto ad esso. Tutti nel corso vedono i passaggi evidenziati e possono partecipare a ogni discussione. Una barra sopra la lettura mostra quante discussioni ci sono e chi è online.

<div class="screenshot white-bg">
    <div class="title">Una lettura Collab Chat in un modulo Canvas</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-reading.png" alt="Una lettura in Canvas con un passaggio evidenziato e la barra Collab Chat che mostra una discussione" />
</div>

#### Collab Chat + Comments

La stessa lettura con discussioni in linea, più una sezione di commenti in thread sotto di essa per discutere la lettura nel suo complesso.

#### Note sulle letture

- **Ogni posizionamento ha le proprie discussioni.** Una lettura aggiunta a due corsi, o copiata nel corso del prossimo semestre, inizia con discussioni nuove in ciascuno. Il testo della lettura è condiviso.
- **Aggiungi una nuova lettura per le modifiche.** Le evidenziazioni sono ancorate al testo esatto della lettura. Una volta che gli studenti hanno iniziato a discuterla, aggiungi una nuova lettura per una versione rivista invece di aspettarti che le vecchie discussioni si spostino.
- **Il contenuto incollato viene pulito.** Script, stili, frame incorporati e qualsiasi altra cosa che non sia formattazione di documento semplice vengono rimossi quando la lettura viene salvata. Le letture possono arrivare fino a circa 500 KB di testo dopo la pulizia.
- **Le immagini si caricano dal loro host originale.** Un'immagine incollata in una lettura viene caricata da dove è ospitata, senza inviare l'indirizzo della pagina Canvas, ma quell'host vede l'indirizzo IP dello studente. Usa immagini da host di cui la tua istituzione si fida.