Document360 ma opcjonalne ustawienie Content Security Policy (CSP), które ogranicza, jakie zewnętrzne zasoby może ładować witryna bazy wiedzy. Jeśli jest włączone, dodaj domeny FastComments do polityki. Jeśli nie jest włączone, nie są wymagane żadne zmiany.

1. W portalu bazy wiedzy przejdź do `Settings` > `Knowledge base site` > `Security`.
2. Dodaj `https://cdn.fastcomments.com` do pola `Script source`.
3. Dodaj `https://fastcomments.com` do pola `Frame source`.
4. Kliknij `Save`.

Oddziel wiele domen w polu przecinkami.

W przypadku kont FastComments w regionie UE użyj zamiast tego `https://cdn-eu.fastcomments.com` i `https://eu.fastcomments.com`.

Jeśli widżet się nie pojawia, otwórz konsolę deweloperską przeglądarki na stronie artykułu i sprawdź, czy nie ma komunikatów wspominających `Content-Security-Policy`.