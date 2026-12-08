Het tabblad **Sync and Notifications** van de plugin houdt FastComments up-to-date met je artikelen en e-mailt auteurs over nieuwe reacties. Beide functies hebben de API Secret nodig.

<div class="screenshot white-bg">
    <div class="title">Instellingen voor Sync en Notificaties</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sync-settings.webp" alt="Instellingen voor Sync en Notificaties" />
</div>

## Pagina-sync

Met **Sync Pages** ingeschakeld (de standaardinstelling), wordt bij het opslaan van een artikel de titel en URL in FastComments bijgewerkt, zodat het moderatiedashboard en de modules Recent Discussions en Top Pages de huidige titel tonen. Het verwijderen van een artikel, door het te legen uit de prullenbak, verwijdert de reacties ervan in FastComments. Een thread die een ander artikel nog gebruikt via een Thread Identifier wordt niet verwijderd.

## E-mails aan auteurs

Met **Email Authors** ingeschakeld, e-mailt de plugin de auteur van een artikel wanneer een nieuwe reactie op het artikel wordt goedgekeurd. Het gebruikt de mailinstellingen van Joomla. De plugin ontvangt reacties via een FastComments webhook:

1. Ga in je FastComments-account naar [Settings > Webhooks](https://fastcomments.com/auth/my-account/manage-data/webhooks).
2. Voeg een webhook toe voor nieuwe en bijgewerkte reacties met deze URL, waarbij je `example.com` vervangt door het adres van je site:

```
https://example.com/index.php?option=com_ajax&group=content&plugin=fastcomments&format=raw
```

De plugin verifieert de HMAC-handtekening van elk verzoek met je API Secret en wijst niet-ondertekende verzoeken af met HTTP 403.

Per reactie wordt maximaal één e-mail verzonden. Een reactie die in de moderatie wacht, stuurt zijn e-mail wanneer deze wordt goedgekeurd, mits dat binnen een dag na plaatsing gebeurt. Spam en reacties van de auteur van het artikel genereren geen e-mail.