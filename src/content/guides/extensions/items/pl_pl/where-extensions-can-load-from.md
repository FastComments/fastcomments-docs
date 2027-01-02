Widżet komentarzy ładuje rozszerzenie tylko wtedy, gdy jego skrypt pochodzi z miejsca dozwolonego dla Twojego konta. W przeciwnym razie rozszerzenie jest pomijane, a
reszta widżetu ładuje się normalnie.

Rozszerzenie ładuje się, gdy jego `path` spełnia jeden z poniższych warunków:

- Znajduje się na domenie skonfigurowanej dla Twojego konta, na stronie <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">My Domains</a>.
- Jest to skrypt, który dodałeś do dozwolonych skryptów.
- Znajduje się na domenie, którą dodałeś do dozwolonych domen, lub na jej subdomenie.
- Znajduje się na `localhost`, dla celów deweloperskich.

#### Zezwalanie na skrypty i domeny

Jeśli hostujesz swoje rozszerzenia gdzieś indziej niż na własnej stronie, na przykład na CDN, dodaj to miejsce na
stronie <a href="https://fastcomments.com/auth/my-account/extension-sources" target="_blank">Extension Sources</a>. Ta strona nie znajduje się w
menu dashboardu. Możesz ją również znaleźć, wpisując `extension` w polu wyszukiwania na górze dashboardu. Musisz być administratorem konta,
aby ją otworzyć.

[app-screenshot-start url='/auth/my-account/extension-sources'; selector = '.content'; alt='Strona Extension Sources z listą dozwolonych skryptów i listą dozwolonych domen, każda z polem do dodania kolejnego'; title='Extension Sources' app-screenshot-end]

Są tam dwie listy:

- **Allowed Scripts** umożliwia dodanie jednego skryptu po jego pełnym adresie `https`, takim jak `https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js`.
  Query string jest ignorowany, więc nadal możesz dodać coś takiego jak `?v=2` do `path`, aby obejść cache.
- **Allowed Domains** umożliwia dodanie każdego skryptu z danej domeny i jej subdomen, takiej jak `static.example.com`.

Każda lista może zawierać do 100 wpisów. Nie są one rozliczane jako domeny, a widżet komentarzy nie może być na nich używany, chyba że są one również
skonfigurowane w sekcji My Domains.

Zmiany mogą zaczęć obowiązywać do minuty później.

#### Publiczne CDN

Rozszerzenia mogą odczytywać i zmieniać wszystko w widżecie komentarzy, więc zezwalaj tylko na miejsca, którym ufasz.

Publiczne CDN i hostingi plików, takie jak `cdn.jsdelivr.net`, `unpkg.com` i `raw.githubusercontent.com`, nie mogą być dodane jako domena, ponieważ każdy
może tam opublikować skrypt. Zamiast tego dodaj adres swojego skryptu do Allowed Scripts i dołącz do niego wersję, jeśli CDN to obsługuje.

#### Korzystanie z API

Obie listy są częścią obiektu `Tenant`, jako `allowedExtensionScripts` i `allowedExtensionDomains`. Możesz je ustawić
podczas <a href="/guide-api.html#tenant-post">tworzenia</a> lub <a href="/guide-api.html#tenant-patch">aktualizacji</a> tenanta.

#### Moje rozszerzenie się nie ładuje

Sprawdź, czy:

- `path` zaczyna się od `https://`.
- Domena w `path` jest skonfigurowana dla Twojego konta, albo skrypt lub jego domena znajdują się na stronie Extension Sources.
- `tenantId` w konfiguracji widżetu odpowiada kontu, do którego go dodałeś.
- Adres w Allowed Scripts ma tę samą ścieżkę co ten, którego używasz, łącznie z wielkością liter.