Widżet HTML w Elementorze obsługuje HTML, CSS i JavaScript i jest dołączony do darmowej wtyczki Elementor ([widżet HTML](https://elementor.com/help/html-widget/)). Można go użyć do dodania komentarzy na pojedynczej stronie, na przykład stronie docelowej (landing page), bez wtyczki FastComments.

Domyślnie tylko administratorzy mogą korzystać z widżetu HTML. Można to zmienić w Menedżerze ról Elementora.

1. Otwórz stronę w edytorze Elementor.
2. Przeciągnij widżet `HTML` z panelu widżetów w miejsce, w którym mają pojawić się komentarze.
3. Wklej poniższy kod w polu `HTML Code`:

[code-example-start config = {}; title = 'Kod FastComments dla Elementora'; code-example-end]

Opublikuj stronę lub zaktualizuj ją, jeśli jest już opublikowana.

Jeśli jesteś zalogowany w FastComments, powyższy fragment kodu zawiera Twój identyfikator tenant. Jeśli identyfikator tenant we fragmencie to `demo`, zaloguj się i odśwież tę stronę lub zastąp `demo` [swoim identyfikatorem tenant](https://fastcomments.com/auth/my-account/get-acct-code).

#### Wątki komentarzy

Fragment kodu identyfikuje wątek komentarzy na podstawie adresu URL strony, więc ten sam kod można wkleić na kilka stron, a każda strona będzie miała własny wątek. Aby zachować wątek przy zmianie adresu URL, ustaw [URL ID](/guide-customizations-and-configuration.html#url-id) w konfiguracji, z inną wartością na każdej stronie.

#### Używaj jednej metody na stronę

Widżet HTML nie usuwa sekcji komentarzy WordPress. Jeśli strona wyświetla również sekcję komentarzy WordPress, wyłącz `Allow Comments` w ustawieniach strony.

Nie dodawaj fragmentu kodu do wpisów, które wyświetlają komentarze za pośrednictwem wtyczki FastComments. Wtyczka identyfikuje wątki na podstawie identyfikatora wpisu WordPress, a fragment kodu na podstawie adresu URL strony, więc oba wyświetlałyby różne wątki. Zaplanowana synchronizacja wtyczki nie kopiuje komentarzy opublikowanych za pośrednictwem fragmentu kodu do bazy danych WordPress.