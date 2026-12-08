Der Reiter **Sync und Benachrichtigungen** des Plugins hält FastComments mit Ihren Artikeln auf dem neuesten Stand und benachrichtigt Autoren per E-Mail über neue Kommentare. Beide Funktionen benötigen das API Secret.

<div class="screenshot white-bg">
    <div class="title">Sync- und Benachrichtigungseinstellungen</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sync-settings.webp" alt="Sync- und Benachrichtigungseinstellungen" />
</div>

## Seiten-Sync

Wenn **Sync Pages** aktiviert ist (Standardeinstellung), aktualisiert das Speichern eines Artikels dessen Titel und URL in FastComments, sodass das Moderations-Dashboard und die Module „Recent Discussions" und „Top Pages" den aktuellen Titel anzeigen. Das Löschen eines Artikels – durch endgültiges Entfernen aus dem Papierkorb – löscht auch seine Kommentare in FastComments. Ein Thread, den ein anderer Artikel weiterhin über einen Thread Identifier verwendet, wird nicht gelöscht.

## Autoren-E-Mails

Wenn **Email Authors** aktiviert ist, sendet das Plugin eine E-Mail an den Autor eines Artikels, wenn ein neuer Kommentar zum Artikel freigegeben wird. Dabei werden die Mail-Einstellungen von Joomla verwendet. Das Plugin empfängt Kommentare über einen FastComments-Webhook:

1. Gehen Sie in Ihrem FastComments-Konto zu [Settings > Webhooks](https://fastcomments.com/auth/my-account/manage-data/webhooks).
2. Fügen Sie einen Webhook für neue und aktualisierte Kommentare mit dieser URL hinzu und ersetzen Sie `example.com` durch die Adresse Ihrer Website:

```
https://example.com/index.php?option=com_ajax&group=content&plugin=fastcomments&format=raw
```

Das Plugin verifiziert die HMAC-Signatur jeder Anfrage mit Ihrem API Secret und lehnt unsignierte Anfragen mit HTTP 403 ab.

Pro Kommentar wird höchstens eine E-Mail gesendet. Ein Kommentar, der zur Moderation zurückgehalten wird, löst seine E-Mail erst aus, wenn er freigegeben wird – und zwar nur, wenn dies innerhalb eines Tages nach dem Posten geschieht. Spam und Kommentare des Artikelautors lösen keine E-Mail aus.