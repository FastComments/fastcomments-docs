Kod ustawia `urlId`, który identyfikuje wątek komentarzy, na ścieżkę artykułu. Na przykład artykuł pod adresem `https://docs.example.com/docs/set-up-billing` ma `urlId` `/docs/set-up-billing`. Parametry zapytania, hash URL i domena nie są częścią tej wartości.

- Zmiana slugu artykułu zmienia jego ścieżkę, a artykuł wyświetla wtedy nowy, pusty wątek. Reguła przekierowania w Document360 nie przenosi komentarzy. Zmiana samego tytułu nie zmienia slugu.
- Artykuł w języku domyślnym może być dostępny zarówno z kodem języka w URL, jak i bez niego, np. `/docs/en/set-up-billing` i `/docs/set-up-billing`. Kod usuwa kod języka domyślnego ze ścieżki, tak aby oba adresy URL wyświetlały ten sam wątek.
- Tłumaczenia w innych językach zachowują kod języka w ścieżce, więc każde tłumaczenie ma własny wątek.

Zmiana `DEFAULT_LANGUAGE` po dodaniu komentarzy zmienia `urlId` niektórych artykułów, które wyświetlają wtedy inny wątek.

Więcej informacji znajdziesz w [dokumentacji urlId](/guide-customizations-and-configuration.html#url-id).