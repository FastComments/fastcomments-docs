Czasami FastComments musi wysyłać e-maile do Twoich użytkowników, szczególnie jeśli nie korzystasz z Secure SSO.

Przykłady tego obejmują weryfikację konta lub aktywności przy pierwszym komentowaniu. FastComments
wysyła również powiadomienia o odpowiedziach na komentarze.

Gdy FastComments wysyła e-maile do Twoich użytkowników, używamy domyślnej nazwy nadawcy (From Name) i adresu e-mail: `FastComments Robot` i `noreply@fastcomments.com`.

Używamy również naszego własnego logo w stopce tych e-maili.

Jeśli masz FastComments Flex, Pro lub Unlimited, wszystko to można dostosować dla poszczególnych domen za pośrednictwem "strony Moje domeny":

[app-screenshot-start url='/auth/my-account/configure-domains'; selector = '.content form'; alt='Formularz ustawień e-mail dla poszczególnych domen z polami From Name, From Email i przesyłania logo'; title='Dostosowywanie From Name, From Email i logo' app-screenshot-end]

Podczas dostosowywania logo wyświetlanego w e-mailach upewnij się, że przesyłany obraz ma taki sam rozmiar, jaki ma być wyświetlany w stopce e-maila.

### Podczas dostosowywania `From Domain`

Jeśli dostosowujesz `From Domain`, dostawcy i klienci poczty e-mail muszą wiedzieć, że FastComments jest uprawniony do wysyłania e-maili w Twoim imieniu. W przeciwnym razie,
zdefiniowanie `From Domain` bez wykonania poniższych kroków prawdopodobnie spowoduje, że e-maile trafią do spamu.

#### 1. Konfiguracja SPF

Aby umożliwić FastComments bezpieczne wysyłanie e-maili jako Twoja domena, upewnij się, że dodajesz rekord SPF, który nam to umożliwia.

Upewnij się, że istnieją rekordy SPF zezwalające `mail.fastcomments.com` i `sib.fastcomments.com` na wysyłanie poczty jako Twoja domena.

Więcej informacji na temat tego, jak to zrobić, znajdziesz tutaj: https://mailtrap.io/blog/multiple-spf-records/

#### 2. Konfiguracja DKIM

Oprócz SPF powinieneś skonfigurować DKIM. Gdy konfiguracja DNS będzie gotowa, możesz kliknąć "Show Advanced" na stronie konfiguracji domen,
aby wyświetlić ustawienia DKIM dla poszczególnych domen.

Możesz również [wywołać API](/guide-api.html#domain-config-structure), aby ustawić konfigurację DKIM.

### Linki do rezygnacji z subskrypcji

Korzystając z SSO, funkcje rezygnacji z subskrypcji używane w e-mailach i powiadomieniach można dostosować [za pośrednictwem API DomainConfigs](/guide-api.html#domain-config-structure).

### Zaciemnianie linków w e-mailach

Jeśli reputacja domeny Twojej witryny powoduje, że e-maile z powiadomieniami trafiają do spamu, możesz kierować przyciski "wyświetl komentarz" przez `fastcomments.com` zamiast linkować bezpośrednio do Twojej strony. Dostawcy skrzynek pocztowych oceniają każdy link w treści e-maila pod kątem reputacji miejsca docelowego, więc gdy Twoja domena jest oznaczana jako podejrzana, gołe linki przyczyniają się do wyniku spamu niezależnie od tego, jak czysta jest Twoja konfiguracja wysyłania.

Włącz to pod "Show Advanced" na stronie Moje domeny, w sekcji "Email Link Obfuscation". Ustawienie jest per domena.

Po włączeniu linki w e-mailach typu mention, reply, new-comment, subscribed-page, profile-comment i digest są przepisywane na krótkie tokeny, które po kliknięciu przekierowują do oryginalnej strony. Miejsce docelowe jest powiązane z Twoją dzierżawą: przekierowanie przekazuje tylko do adresów URL, których host pasuje do jednej z Twoich skonfigurowanych domen, a tokeny automatycznie wygasają po 30 dniach.

Doświadczenie po kliknięciu jest niezmienione. Czytelnicy nadal trafiają na Twoją stronę z komentarzem przewiniętym do widoku.