Ovaj vodič dodaje FastComments live komentar widget na sajtu dokumentacije napravljen sa MkDocs.

MkDocs ne uključuje sistem za komentare. Widget se dodaje putem podešavanja `theme.custom_dir`, koje zamenjuje pojedinačne šablone teme iz foldera u vašem projektu. Instalirana tema se ne menja.

Uputstva zavise od teme postavljene u `mkdocs.yml`:

- Za Material for MkDocs (`name: material`), počnite sa [Korak 1: Konfigurišite folder za zamene](#mkdocs-material-step-1).
- Za teme koje dolaze uz MkDocs (`name: mkdocs` i `name: readthedocs`), pogledajte [Dodavanje komentara na mkdocs i readthedocs teme](#mkdocs-built-in-themes).

Održavaoci Material for MkDocs su najavili da tema dostiže kraj životnog veka 5. maja 2027. ([Upcoming changes](https://zensical.org/upcoming-changes/#material-for-mkdocs)). Koraci u ovom vodiču važe za verziju 9.

Ovaj vodič zahteva FastComments nalog. [Nalog možete napraviti ovde.](https://fastcomments.com/auth/tenant-signup?packageId=flex)