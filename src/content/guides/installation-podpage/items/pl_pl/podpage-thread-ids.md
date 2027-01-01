Każda strona ma własny wątek komentarzy. Domyślnie widget identyfikuje wątek na podstawie adresu URL strony, więc ten sam kod można wkleić na więcej niż jedną niestandardową stronę.

Zmiana sluga strony lub podłączenie własnej domeny do witryny zmienia adres URL strony. Strona wyświetli wtedy nowy, pusty wątek. Aby zachować ten sam wątek po zmianie adresu URL, ustaw `urlId` na stałą wartość:

[code-example-start config = {urlId: 'podpage-community'}; linesToHighlight = [6]; title = 'Kod FastComments Podpage ze stałym identyfikatorem wątku'; code-example-end]

Użyj innej wartości `urlId` na każdej stronie. Strony z tą samą wartością wyświetlają te same komentarze. Ustaw wartość, zanim strona otrzyma komentarze, ponieważ komentarze pozostawione pod adresem URL strony nie pojawią się pod nowym `urlId`.

Więcej informacji znajdziesz w [dokumentacji urlId](/guide-customizations-and-configuration.html#url-id).