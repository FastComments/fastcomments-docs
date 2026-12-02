Sekcije kanala i strukture daju URL-ove svojim unosima kroz podešavanje `Entry URI Format`. Kada Craft upari zahtev sa unosom, renderuje dodeljeni `Template` te sekcije i prosleđuje tom šablonu promenljivu `entry`.

1. U kontrolnoj tabli idite na `Settings` → `Sections`.
2. Kliknite na sekciju čiji unosi treba da imaju komentare, na primer blog kanal.
3. Zapišite putanju u podešavanju `Template` te sekcije. Fajl šablona nalazi se u fascikli `templates/` projekta.

Dodavanje vidžeta u ovaj šablon ograničava komentare na unose u toj sekciji. Da biste dodali komentare unosima u više sekcija, ili ponovite sledeći korak u šablonu svake sekcije, ili dodajte vidžet u zajednički raspored kako je opisano u [Adding the Widget to a Shared Layout](#craft-cms-shared-layout).