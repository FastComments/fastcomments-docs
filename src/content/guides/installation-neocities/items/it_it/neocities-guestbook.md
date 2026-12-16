Un guestbook è una pagina con un unico thread di commenti che i visitatori firmano. Su Neocities è un file HTML separato che contiene il widget FastComments.

1. Nella [Dashboard](https://neocities.org/dashboard) di Neocities, clicca su `New File`.
2. Inserisci `guestbook.html` e clicca su `Create`.
3. Passa il mouse sopra `guestbook.html` e clicca su `Edit`.
4. Sostituisci il contenuto del file con la seguente pagina.
5. Clicca su `Save`.

[inline-code-attrs-start title = 'Pagina Guestbook di Neocities'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Guestbook</title>
</head>
<body>
    <h1>Guestbook</h1>
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: 'guestbook',
            defaultSortDirection: 'NF',
            showLiveRightAway: true
        });
    </script>
</body>
</html>
[inline-code-end]

La pagina viene pubblicata all'indirizzo `/guestbook` del sito. Collegala dalle altre pagine, ad esempio con `<a href="/guestbook">Guestbook</a>`.

Il codice imposta tre opzioni:

- `urlId: 'guestbook'` assegna al thread un identificatore fisso. Le firme restano collegate al guestbook anche se il file viene rinominato o spostato.
- `defaultSortDirection: 'NF'` mostra prima le firme più recenti.
- `showLiveRightAway: true` aggiunge le nuove firme alla pagina man mano che i visitatori firmano. Senza di essa, le nuove firme restano nascoste dietro un pulsante come "Show 2 New Comments". Vedi [Mostra i Commenti in Diretta Subito](/guide-customizations-and-configuration.html#show-live-right-away).

Per aggiungere il guestbook a una pagina esistente, incolla solo il `<div>` e i due tag `<script>` in quella pagina.

Le firme vengono gestite dalla pagina [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) della dashboard di FastComments. Per mettere in attesa le nuove firme fino alla loro approvazione, vedi [Come Funzionano le Approvazioni](/guide-moderation.html#moderation-approvals).

La pagina [Modern Guestbook](https://fastcomments.com/modern-guestbook) descrive cosa offre un guestbook FastComments e mostra lo stesso codice per altre piattaforme di siti web.