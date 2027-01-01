Szablon pojedynczego wpisu utworzony w Theme Builderze Elementora zastępuje szablon motywu dla wpisów, do których jest zastosowany. Sekcja komentarzy motywu nie jest częścią szablonu Elementora, więc szablon wymaga widżetu Post Comments Elementora. Theme Builder i widżet Post Comments wymagają Elementor Pro.

#### Dodanie widżetu Post Comments

1. W panelu administracyjnym WordPress przejdź do `Elementor > Theme Builder`.
2. Wybierz szablon pojedynczego wpisu i kliknij `Edit`. Aby utworzyć szablon, kliknij znak plus obok `Single Post`.
3. Przeciągnij widżet `Post Comments` z panelu widżetów w miejsce, w którym mają pojawiać się komentarze, na przykład pod widżetem `Post Content`.
4. W zakładce `Content` widżetu pozostaw `Skin` ustawione na `Theme Comments` oraz `Source` ustawione na `Current Post`.
5. Kliknij `Publish`. W przypadku nowego szablonu dodaj warunek wyświetlania, który wybiera wpisy, do których ma być zastosowany, i kliknij `Save & Close`.

`Theme Comments` to jedyna skórka, jaką ma ten widżet. Wyświetla ona szablon komentarzy WordPress, który wtyczka FastComments zastępuje widżetem FastComments. Przy `Source` ustawionym na `Current Post` każdy wpis pokazuje swój własny wątek komentarzy. Przy `Source` ustawionym na `Custom` każdy wpis korzystający z szablonu pokazuje wątek jednego wybranego przez Ciebie wpisu.

Otwórz opublikowany wpis, aby sprawdzić rezultat. Dodaj do szablonu tylko jeden widżet Post Comments, ponieważ wtyczka wyświetla jeden widżet komentarzy na stronę.

#### Jeśli szablon nie jest zastosowany

Szablon pojedynczego wpisu dotyczy tylko wpisów, które używają `Default Template` w ustawieniach strony. Wpisy ustawione na Canvas, Full Width lub inny szablon nie korzystają z niego, nawet jeśli spełniają warunki wyświetlania ([Tworzenie szablonu pojedynczego wpisu w Elementor Pro](https://elementor.com/help/creating-a-single-post-template-with-elementor-pro/)).