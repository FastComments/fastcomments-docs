Sekcije kanala i strukture daju URL-ove svojim unosima kroz postavku `Entry URI Format`. Kada Craft uskladi zahtjev s unosom, renderira određeni `Template` sekcije i tom predlošku pruža varijablu `entry`.

1. U upravljačkoj ploči idite na `Settings` → `Sections`.
2. Kliknite sekciju čiji unosi trebaju imati komentare, na primjer blog kanal.
3. Zabilježite putanju u postavci `Template` sekcije. Datoteka predloška nalazi se u mapi `templates/` projekta.

Dodavanje widgeta u ovaj predložak ograničava komentare na unose u toj sekciji. Da biste dodali komentare unosima u više sekcija, ponovite sljedeći korak u predlošku svake sekcije ili dodajte widget u zajednički raspored kako je opisano u [Dodavanje widgeta u zajednički raspored](#craft-cms-shared-layout).