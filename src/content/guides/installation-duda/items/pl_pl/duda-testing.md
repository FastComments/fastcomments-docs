Wytyczne Duda dotyczące kodu niestandardowego zalecają utworzenie kopii zapasowej witryny przed dodaniem kodu niestandardowego oraz przetestowanie kodu najpierw na osobnej stronie testowej.

Podgląd Duda działa przez HTTPS. Kod FastComments ładuje swój skrypt przez HTTPS, więc jest kompatybilny z podglądem i edytorem.

Aby wyświetlić podgląd strony poza iframe edytora, zmień link edytora na następującą formę, gdzie `xxxxx` to identyfikator witryny z Twojego linku edytora:

[inline-code-attrs-start title = 'URL podglądu Duda'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://my.duda.co/site/xxxxx/page?preview=true
[inline-code-end]

Wątki komentarzy są identyfikowane po adresie URL strony. Wątek utworzony z adresu URL podglądu jest oddzielony od wątku na opublikowanej stronie, więc sprawdź końcowy efekt na opublikowanej witrynie.

Wsparcie Duda nie zajmuje się rozwiązywaniem problemów z kodem niestandardowym. W przypadku problemów z widżetem komentarzy skontaktuj się z pomocą techniczną FastComments.