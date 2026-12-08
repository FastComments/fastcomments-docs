Pluginens **Sync and Notifications**-fane holder FastComments opdateret med dine artikler og sender e-mails til forfattere om nye kommentarer. Begge funktioner kræver API Secret.

<div class="screenshot white-bg">
    <div class="title">Indstillinger for Sync and Notifications</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sync-settings.webp" alt="Indstillinger for Sync and Notifications" />
</div>

## Side-synkronisering

Med **Sync Pages** slået til (standardindstillingen) opdateres en artikels titel og URL i FastComments, når artiklen gemmes, så moderationsdashboardet og modulerne Recent Discussions og Top Pages viser den aktuelle titel. Slettes en artikel ved at tømme den fra papirkurven, slettes dens kommentarer i FastComments. En tråd, som en anden artikel stadig bruger via en Thread Identifier, slettes ikke.

## Forfatter-e-mails

Med **Email Authors** slået til sender pluginet en e-mail til en artikels forfatter, når en ny kommentar til artiklen godkendes. Det bruger Joomlas mailindstillinger. Pluginet modtager kommentarer via en FastComments-webhook:

1. I din FastComments-konto skal du gå til [Settings > Webhooks](https://fastcomments.com/auth/my-account/manage-data/webhooks).
2. Tilføj en webhook for nye og opdaterede kommentarer med denne URL, og erstat `example.com` med din sides adresse:

```
https://example.com/index.php?option=com_ajax&group=content&plugin=fastcomments&format=raw
```

Pluginet verificerer hver anmodnings HMAC-signatur med din API Secret og afviser usignerede anmodninger med HTTP 403.

Hver kommentar sender højst én e-mail. En kommentar, der holdes til moderation, sender sin e-mail, når den godkendes, hvis det sker inden for et døgn efter indsendelse. Spam og kommentarer fra artikelens forfatter sender ingen e-mail.