Razdelki Channel in structure dodeljujejo svojim vnosom URL-je prek nastavitve `Entry URI Format`. Ko Craft ujame zahtevo z vnosom, upodobi določeno `Template` razdelka in tej predlogi poda spremenljivko `entry`.

1. V nadzorni plošči pojdite na `Settings` → `Sections`.
2. Kliknite razdelek, katerega vnosi naj imajo komentarje, na primer blog channel.
3. Zapišite si pot v nastavitvi `Template` razdelka. Datoteka predloge se nahava v mapi projekta `templates/`.

Z dodajanjem pripomočka v to predlogo so komentarji omejeni na vnose v tem razdelku. Za dodajanje komentarjev vnosom v več razdelkih ponovite naslednji korak v predlogi vsakega razdelka ali pa dodajte pripomoček v skupno postavitev, kot je opisano v [Adding the Widget to a Shared Layout](#craft-cms-shared-layout).