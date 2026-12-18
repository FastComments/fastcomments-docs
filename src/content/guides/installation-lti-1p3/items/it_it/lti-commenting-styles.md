Ogni volta che un docente aggiunge FastComments tramite l'editor LMS o il selettore di contenuti (un posizionamento LTI Deep Linking), FastComments chiede quale stile di commento utilizzare. Questi sono gli stessi tre stili dei nostri plugin per Moodle, Open LMS, Chamilo e Open edX.

<div class="screenshot white-bg">
    <div class="title">Il selettore dello stile di commento</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-canvas-collab-chat-picker.png" alt="Il selettore dello stile di commento di FastComments con le opzioni Commenti, Collab Chat e Collab Chat + Commenti" />
</div>

#### Commenti

Una discussione in thread. Gli utenti pubblicano commenti, rispondono, votano e usano le menzioni. **Commenti** è selezionato per impostazione predefinita e aggiunge lo stesso thread di commenti delle versioni precedenti dell'integrazione.

I lanci che non passano dal selettore, come un'attività FastComments aggiunta dal selettore di attività di Moodle, utilizzano sempre questo stile.

#### Collab Chat

Per l'annotazione sociale di una lettura. Il docente assegna un titolo alla lettura e ne incolla il testo. Titoli, elenchi, link, tabelle e formattazione vengono mantenuti, e le immagini vengono mantenute quando si caricano su `https`.

Gli studenti aprono la lettura nell'LMS, evidenziano qualsiasi passaggio e discutono quel passaggio in una chat che si apre proprio accanto ad esso. Tutti nel corso vedono i passaggi evidenziati e possono unirsi a ogni discussione. Gli studenti accedono tramite il lancio LTI, proprio come per i commenti.

#### Collab Chat + Commenti

La stessa lettura con discussioni in linea, più una sezione di commenti in thread sotto di essa per la discussione della lettura nel suo complesso.

#### Note sulle letture

- **Ogni posizionamento ha le proprie discussioni.** Una lettura copiata in un altro corso, o nel corso del prossimo semestre, inizia lì con discussioni nuove. Il testo della lettura è condiviso.
- **Aggiungi una nuova lettura per le modifiche.** Le evidenziazioni sono ancorate al testo esatto della lettura. Una volta che gli studenti hanno iniziato a discuterla, aggiungi una nuova lettura per una versione rivista.
- **Il contenuto incollato viene pulito.** Script, stili, frame incorporati e qualsiasi altra cosa che non sia formattazione semplice del documento vengono rimossi quando la lettura viene salvata. Le letture possono arrivare fino a circa 500 KB di testo dopo la pulizia.
- **Le immagini si caricano dal loro host originale.** Un'immagine incollata in una lettura viene caricata da dove è ospitata, senza inviare l'indirizzo della pagina LMS, ma quell'host vede l'indirizzo IP dello studente.