Obiekt `DomainConfig` reprezentuje konfigurację domeny dla tenanta.

Struktura obiektu `DomainConfig` wygląda następująco:

[inline-code-attrs-start title = 'Struktura konfiguracji domeny'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfig {
    /** Domena, nie URL, np. "fastcomments.com" lub "www.example.com". Subdomena może być dołączona, jeśli ograniczenie do subdomeny jest pożądane. Maksymalnie 1000 znaków. **/
    domain: string
    /** Nazwa nadawcy (From-Name) używana przy wysyłaniu e-maili. **/
    emailFromName?: string
    /** Adres nadawcy (From-Email) używany przy wysyłaniu e-maili. Upewnij się, że SPF jest skonfigurowany tak, aby zezwolić mail.fastcomments.com na wysyłanie e-maili jako domena użyta w tym atrybucie. **/
    emailFromEmail?: string
    /** TYLKO ODCZYT. Kiedy obiekt został utworzony. **/
    createdAt: string
    /** Logo powiązane z tą domeną. Używane w e-mailach. Używaj HTTPS. **/
    logoSrc?: string
    /** Mniejsze logo powiązane z tą domeną. Używaj HTTPS. **/
    logoSrc100px?: string
    /** URL rezygnacji z subskrypcji używany w stopce każdego wysyłanego e-maila. Musi być https, na jednej z Twoich skonfigurowanych domen lub subdomenie jednej z nich. Obsługuje zmienną "[userId]". Użytkownicy SSO są do niego linkowani bezpośrednio. Inni użytkownicy są najpierw wypisywani przez FastComments, a następnie przekierowywani do niego. Zobacz "Dla dostosowywania e-maili" poniżej. **/
    footerUnsubscribeURL?: string
    /** Nagłówki używane w każdym wysyłanym e-mailu. Przydatne na przykład do ustawienia nagłówków związanych z rezygnacją z subskrypcji w celu poprawy dostarczalności. Wpis List-Unsubscribe obsługuje zmienną "[userId]" i jest używany tylko dla użytkowników SSO. **/
    emailHeaders?: Record<string, string>
    /** Wyłącz wszystkie linki rezygnacji z subskrypcji. Niezalecane, może pogorszyć wskaźniki dostarczalności. **/
    disableUnsubscribeLinks?: boolean
    /** Konfiguracja DKIM. **/
    dkim?: DomainConfigDKIM
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura konfiguracji DKIM'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfigDKIM {
    /** Nazwa domeny w Twoim rekordzie DKIM. **/
    domainName: string
    /** Selektor klucza DKIM do użycia. **/
    keySelector: string
    /** Klucz publiczny w formacie PEM. Zwracany w odpowiedziach GET. **/
    publicKey: string
    /** @deprecated Nie jest już zwracany w odpowiedziach API. Akceptowany przy zapisie dla zachowania kompatybilności wstecznej. **/
    privateKey?: string
}
[inline-code-end]

### Dla uwierzytelniania

Konfiguracja domen jest używana do określenia, które witryny mogą hostować widżet FastComments dla Twojego konta. Jest to podstawowa forma
uwierzytelniania, co oznacza, że dodanie lub usunięcie jakichkolwiek konfiguracji domen może wpłynąć na dostępność Twojej instalacji FastComments
w środowisku produkcyjnym.

Nie usuwaj ani nie aktualizuj właściwości `domain` w `Domain Config` dla domeny, która jest obecnie używana, chyba że zamiarem jest wyłączenie tej domeny.

Ma to takie samo zachowanie jak usunięcie domeny z [/auth/my-account/configure-domains](https://fastcomments.com/auth/my-account/configure-domains).

Należy również pamiętać, że usunięcie domeny z interfejsu `My Domains` usunie również wszelką powiązaną konfigurację dla tej domeny, która mogła zostać dodana za pomocą tego interfejsu.

### Dla dostosowywania e-maili

Link rezygnacji z subskrypcji w stopce e-maila oraz funkcja rezygnacji jednym kliknięciem oferowana przez wielu klientów poczty mogą być skonfigurowane za pomocą tego API poprzez zdefiniowanie odpowiednio `footerUnsubscribeURL` i `emailHeaders`.

`footerUnsubscribeURL` można również ustawić bez użycia API, na stronie [My Domains](https://fastcomments.com/auth/my-account/configure-domains) pod **Show Advanced Options**, w sekcji **Unsubscribe Page** dla każdej domeny.

`footerUnsubscribeURL` musi być adresem URL `https://`, którego hostem jest jedna z Twoich skonfigurowanych domen lub subdomena jednej z nich. Na przykład, jeśli `example.com` jest skonfigurowane, dozwolone są zarówno `https://example.com/unsubscribed`, jak i `https://www.example.com/unsubscribed`. Inne adresy URL są odrzucane z kodem błędu `footer-unsubscribe-url-invalid`.

Zachowanie `footerUnsubscribeURL` zależy od użytkownika otrzymującego e-mail:

- **Użytkownicy SSO** są linkowani bezpośrednio do Twojego adresu URL, przy czym `[userId]` jest zastępowane ich identyfikatorem użytkownika SSO. Twoja witryna jest odpowiedzialna za wypisanie ich z subskrypcji, na przykład poprzez ustawienie `optedInNotifications` na `false` w `SSOUser` za pomocą API.
- **Wszyscy pozostali użytkownicy**, tacy jak goście komentujący, są najpierw kierowani do FastComments, ponieważ tylko FastComments może zweryfikować ich żądanie. FastComments wypisuje ich ze wszystkich e-maili z powiadomieniami o komentarzach, a następnie przekierowuje do Twojego adresu URL, dzięki czemu możesz wyświetlić potwierdzenie na własnej witrynie. Logowanie nie jest wymagane. Jeśli link wygasł, FastComments wyświetla własną stronę błędu zamiast przekierowywać.

Rezygnacja jednym kliknięciem z poziomu klientów poczty nadal działa dla każdego użytkownika. Użytkownicy, którzy nie są użytkownikami SSO, zawsze otrzymują nagłówki FastComments `List-Unsubscribe` i `List-Unsubscribe-Post`, nawet jeśli `emailHeaders` definiuje własne, ponieważ Twój endpoint nie ma możliwości zweryfikowania ich żądań. Klienci poczty wysyłają żądania jednym kliknięciem w tle, więc nigdy nie są przekierowywani.

### Dla DKIM

Po zdefiniowaniu rekordów DNS DKIM, po prostu zaktualizuj DomainConfig swoją konfiguracją DKIM, używając zdefiniowanej struktury.