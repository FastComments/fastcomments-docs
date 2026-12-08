La scheda **Sync and Notifications** del plugin mantiene FastComments aggiornato con i tuoi articoli e invia email agli autori riguardo ai nuovi commenti. Entrambe le funzionalità richiedono l'API Secret.

<div class="screenshot white-bg">
    <div class="title">Impostazioni di Sync and Notifications</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sync-settings.webp" alt="Impostazioni di Sync and Notifications" />
</div>

## Sincronizzazione delle pagine

Con **Sync Pages** attivo (l'impostazione predefinita), il salvataggio di un articolo ne aggiorna titolo e URL in FastComments, così la dashboard di moderazione e i moduli Recent Discussions e Top Pages mostrano il titolo attuale. L'eliminazione di un articolo, svuotandolo dal cestino, ne cancella i commenti in FastComments. Un thread ancora utilizzato da un altro articolo tramite un Thread Identifier non viene eliminato.

## Email agli autori

Con **Email Authors** attivo, il plugin invia un'email all'autore di un articolo quando un nuovo commento sull'articolo viene approvato. Utilizza le impostazioni di posta di Joomla. Il plugin riceve i commenti tramite un webhook di FastComments:

1. Nel tuo account FastComments, vai su [Settings > Webhooks](https://fastcomments.com/auth/my-account/manage-data/webhooks).
2. Aggiungi un webhook per i commenti nuovi e aggiornati con questo URL, sostituendo `example.com` con l'indirizzo del tuo sito:

```
https://example.com/index.php?option=com_ajax&group=content&plugin=fastcomments&format=raw
```

Il plugin verifica la firma HMAC di ogni richiesta con il tuo API Secret e rifiuta le richieste non firmate con HTTP 403.

Ogni commento invia al massimo un'email. Un commento in attesa di moderazione invia la sua email quando viene approvato, se ciò avviene entro un giorno dalla pubblicazione. Lo spam e i commenti dell'autore dell'articolo non generano email.