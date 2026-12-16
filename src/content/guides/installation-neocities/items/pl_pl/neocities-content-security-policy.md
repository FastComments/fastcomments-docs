Neocities wysyła nagłówek `Content-Security-Policy` z każdą stroną. Nagłówek ten ogranicza, jakie zewnętrzne zasoby strona może ładować i z którymi może się łączyć.

Do 31 października 2026 polityka dla darmowych kont blokowała skryptom pobieranie danych z innych witryn oraz blokowała formularzom wysyłanie danych do innych witryn. Widżety komentarzy zależne od którejkolwiek z tych funkcji nie działały na darmowych kontach.

Od tej daty darmowe konta korzystają z złagodzonej polityki:

[inline-code-attrs-start title = 'Polityka Content-Security-Policy Neocities dla darmowych kont'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
content-security-policy: upgrade-insecure-requests; default-src 'unsafe-inline' 'unsafe-eval' 'self' data: blob: *
[inline-code-end]

Kod FastComments ładuje jeden skrypt z `cdn.fastcomments.com` i renderuje sekcję komentarzy w iframe serwowanym z `fastcomments.com`. Ta polityka zezwala na oba. Plan Supporter nie jest wymagany, ani żadne zmiany na stronie.

Jeśli sekcja komentarzy się nie pojawia, otwórz konsolę deweloperską przeglądarki na stronie i sprawdź, czy nie ma komunikatów wspominających o `Content-Security-Policy`.