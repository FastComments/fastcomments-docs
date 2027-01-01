Motyw `notmyidea` wyświetla sekcję komentarzy Disqus na artykułach, gdy ustawione są zarówno `DISQUS_SITENAME`, jak i `SITEURL`. Ponieważ `SITEURL` jest zwykle puste podczas developmentu, sekcja Disqus może być nieobecna w lokalnym podglądzie, a obecna na opublikowanej stronie.

Aby wyświetlać tylko FastComments, usuń linię `DISQUS_SITENAME` zarówno z `pelicanconf.py`, jak i `publishconf.py`, a następnie wygeneruj stronę ponownie. Spowoduje to również usunięcie skryptu licznika komentarzy Disqus motywu oraz linków do komentarzy na listach artykułów.

Motyw `simple` nie zawiera sekcji komentarzy.

Inne motywy mogą mieć własne ustawienia komentarzy. Zapoznaj się z dokumentacją motywu, aby poznać ich nazwy, i wyłącz je, aby artykuły nie wyświetlały dwóch sekcji komentarzy.