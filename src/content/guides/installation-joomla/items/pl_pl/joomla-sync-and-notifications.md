Zakładka **Sync and Notifications** we wtyczce utrzymuje FastComments w zgodności z Twoimi artykułami i powiadamia autorów e-mailem o nowych komentarzach. Obie funkcje wymagają API Secret.

<div class="screenshot white-bg">
    <div class="title">Ustawienia Sync and Notifications</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sync-settings.webp" alt="Ustawienia Sync and Notifications" />
</div>

## Synchronizacja stron

Gdy opcja **Sync Pages** jest włączona (domyślnie), zapisanie artykułu aktualizuje jego tytuł i adres URL w FastComments, dzięki czemu panel moderacji oraz moduły Recent Discussions i Top Pages wyświetlają aktualny tytuł. Usunięcie artykułu — poprzez opróżnienie go z kosza — usuwa jego komentarze w FastComments. Wątek, którego inny artykuł nadal używa za pośrednictwem Thread Identifier, nie jest usuwany.

## E-maile do autorów

Gdy opcja **Email Authors** jest włączona, wtyczka wysyła e-mail do autora artykułu, gdy nowy komentarz w artykule zostanie zatwierdzony. Korzysta z ustawień poczty Joomla. Wtyczka odbiera komentarze za pośrednictwem webhooka FastComments:

1. W swoim koncie FastComments przejdź do [Settings > Webhooks](https://fastcomments.com/auth/my-account/manage-data/webhooks).
2. Dodaj webhook dla nowych i zaktualizowanych komentarzy z tym adresem URL, zastępując `example.com` adresem swojej witryny:

```
https://example.com/index.php?option=com_ajax&group=content&plugin=fastcomments&format=raw
```

Wtyczka weryfikuje podpis HMAC każdego żądania za pomocą Twojego API Secret i odrzuca niepodpisane żądania kodem HTTP 403.

Każdy komentarz powoduje wysłanie co najwyżej jednego e-maila. Komentarz oczekujący na moderację wysyła swój e-mail po zatwierdzeniu, jeśli nastąpi to w ciągu dnia od jego dodania. Spam oraz komentarze autora artykułu nie generują e-maila.