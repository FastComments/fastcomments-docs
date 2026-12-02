Widżet HTML umieszczony w nagłówku lub stopce witryny Duda pojawia się na wszystkich stronach witryny.

Otwórz witrynę w edytorze Duda. W panelu bocznym kliknij `Add`, a następnie kliknij `Elements`. Wyszukaj `HTML`, a następnie przeciągnij widżet HTML do wiersza lub kolumny stopki witryny.

Kliknij widżet prawym przyciskiem myszy i wybierz `Edit Content`. W trybie flex lub Editor 2.0 otwórz edytor treści z menu kontekstowego widżetu. Wklej następujący kod do edytora treści:

[code-example-start config = {}; title = 'Kod FastComments Duda dla wszystkich stron'; code-example-end]

Opublikuj witrynę. Każda strona ma własny wątek komentarzy, ponieważ widżet identyfikuje wątek na podstawie adresu URL strony.

Widżet pojawia się również na stronach, na których komentarze nie są pożądane, na przykład na stronie kontaktowej. Aby wyświetlać komentarze tylko na wybranych stronach, użyj zamiast tego metody [dla konkretnej strony](#duda-page-step-1).