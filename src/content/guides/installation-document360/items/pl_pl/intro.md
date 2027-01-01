Ten przewodnik dodaje widżet komentarzy na żywo FastComments do artykułów witryny bazy wiedzy Document360, korzystając z ustawienia niestandardowego JavaScript witryny.

Witryna bazy wiedzy Document360 jest aplikacją jednostronicową. Gdy czytelnik otwiera inny artykuł, zastępowana jest tylko treść artykułu, a strona nie jest przeładowywana. Kod w tym przewodniku działa na zdarzeniu `articleload` Document360, dzięki czemu każdy artykuł wyświetla własny wątek komentarzy.

Dodanie niestandardowego JavaScript wymaga konta użytkownika z dostępem na poziomie administratora do portalu bazy wiedzy.

Document360 ma wbudowane integracje z systemami komentarzy Disqus i Commento. Jeśli jedna z nich jest włączona, wyłącz ją zgodnie z opisem w [Kroku 1](#document360-turn-off-existing-comments).

Ten przewodnik wymaga konta FastComments. [Możesz utworzyć konto tutaj.](https://fastcomments.com/auth/tenant-signup?packageId=flex)