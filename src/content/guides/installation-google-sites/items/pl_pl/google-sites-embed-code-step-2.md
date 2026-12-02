Wklej poniższy kod w polu kodu osadzania, a następnie kliknij **Dalej** i **Wstaw**.

[code-example-start config = {url: 'https://sites.google.com/view/your-site/about', urlId: 'about-page'}; linesToHighlight = [6, 7]; title = 'Kod FastComments dla Google Sites'; code-example-end]

Dla każdej strony zmień dwie wyróżnione wartości:

- `urlId` identyfikuje wątek komentarzy. Użyj innej wartości na każdej stronie, na przykład `'about-page'` lub `'contact-page'`. Strony używające tego samego `urlId` wyświetlają ten sam wątek.
- `url` to opublikowany adres strony. Jest używany do linków do strony, na przykład w e-mailach z powiadomieniami.

Google Sites uruchamia kod osadzania w osobnej ramce serwowanej z domeny Google, a nie pod adresem strony Twojej witryny. Bez `urlId` widżet używa adresu tej ramki, który zmienia się między kolejnymi ładowaniami strony, więc wątku nie da się ponownie znaleźć. Ustaw `urlId` w każdym osadzeniu.