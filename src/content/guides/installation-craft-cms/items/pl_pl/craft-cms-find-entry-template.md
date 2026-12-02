Sekcje typu Channel i Structure nadają swoim wpisom adresy URL za pomocą ustawienia `Entry URI Format`. Gdy Craft dopasuje żądanie do wpisu, renderuje szablon `Template` przypisany do sekcji i przekazuje do tego szablonu zmienną `entry`.

1. W panelu sterowania przejdź do `Settings` → `Sections`.
2. Kliknij sekcję, której wpisy mają mieć komentarze, na przykład kanał bloga.
3. Zanotuj ścieżkę w ustawieniu `Template` sekcji. Plik szablonu znajduje się w folderze `templates/` projektu.

Dodanie widżetu do tego szablonu ogranicza komentarze do wpisów w tej sekcji. Aby dodać komentarze do wpisów w kilku sekcjach, powtórz następny krok w szablonie każdej sekcji albo dodaj widżet do wspólnego układu, zgodnie z opisem w [Adding the Widget to a Shared Layout](#craft-cms-shared-layout).