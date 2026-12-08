L'estensione FastComments per Joomla aggiunge commenti in tempo reale, live chat, collab chat e image chat agli articoli di Joomla. Funziona con Joomla 5 e Joomla 6.

L'estensione è un unico pacchetto che installa:

- **Content - FastComments**, un plugin che aggiunge il widget dei commenti agli articoli e i conteggi dei commenti agli elenchi di articoli
- **FastComments - Widget**, un modulo che inserisce commenti, live chat, collab chat o image chat su qualsiasi pagina
- I moduli **FastComments - Recent Comments**, **Recent Discussions** e **Top Pages**
- Una libreria condivisa utilizzata dal plugin e dai moduli

<div class="screenshot white-bg">
    <div class="title">Commenti Sotto un Articolo di Joomla</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-comments.webp" alt="Commenti Sotto un Articolo di Joomla" />
</div>

## Installare il pacchetto

1. Scarica `pkg_fastcomments-<version>.zip` dall'[ultima release](https://github.com/FastComments/fastcomments-joomla/releases/latest). Usa il pacchetto ZIP, non gli archivi "Source code", che non sono installabili.
2. Nell'amministrazione di Joomla, vai su `System > Install > Extensions`.
3. Nella scheda `Upload Package File`, trascina il file ZIP.

Il programma di installazione verifica le versioni di Joomla e PHP, installa tutte le parti del pacchetto e abilita il plugin. Il messaggio di conferma contiene un collegamento alle impostazioni del plugin.

## Aggiornamenti

Il pacchetto registra il server di aggiornamenti di FastComments. Le nuove versioni appaiono in `System > Update > Extensions` e si installano come qualsiasi altro aggiornamento di Joomla. Le impostazioni vengono conservate durante gli aggiornamenti.

<sup>Nota!</sup> L'estensione dipende solo dal core di Joomla. Non ci sono altre estensioni o librerie da installare.