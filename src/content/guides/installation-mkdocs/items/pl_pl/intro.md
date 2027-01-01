Ten przewodnik dodaje widżet komentarzy na żywo FastComments do witryny dokumentacji zbudowanej za pomocą MkDocs.

MkDocs nie zawiera systemu komentarzy. Widżet jest dodawany za pomocą ustawienia `theme.custom_dir`, które nadpisuje poszczególne szablony motywu z folderu w Twoim projekcie. Zainstalowany motyw nie jest edytowany.

Instrukcje zależą od motywu ustawionego w `mkdocs.yml`:

- Dla Material for MkDocs (`name: material`), zacznij od [Krok 1: Skonfiguruj folder nadpisań](#mkdocs-material-step-1).
- Dla motywów dołączonych do MkDocs (`name: mkdocs` i `name: readthedocs`), zobacz [Dodawanie komentarzy do motywów mkdocs i readthedocs](#mkdocs-built-in-themes).

Opiekunowie Material for MkDocs ogłosili, że motyw osiągnie koniec życia 5 maja 2027 ([Upcoming changes](https://zensical.org/upcoming-changes/#material-for-mkdocs)). Kroki w tym przewodniku dotyczą wersji 9.

Ten przewodnik wymaga konta FastComments. [Możesz utworzyć konto tutaj.](https://fastcomments.com/auth/tenant-signup?packageId=flex)