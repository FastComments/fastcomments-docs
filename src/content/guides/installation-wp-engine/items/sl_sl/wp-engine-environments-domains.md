Pripomoček FastComments se naloži samo na domenah, ki so navedene na [strani za konfiguracijo domen](https://fastcomments.com/auth/my-account/configure-domains) vašega računa. Dodajte vsako domeno, na kateri je spletno mesto odprto.

#### Domene okolij

Spletno mesto WP Engine ima lahko produkcijsko, pripravljalno (staging) in razvojno okolje. Vsako okolje ima privzeto domeno v obliki `environmentname.wpenginepowered.com` ([Upravljanje spletnih mest in okolij](https://wpengine.com/support/environments/)). Na strani za konfiguracijo domen dodajte naslednje:

- Lastne domene produkcijskega okolja, kot sta `example.com` in `www.example.com`.
- Domeno `environmentname.wpenginepowered.com` vsakega pripravljalnega ali razvojnega okolja, kjer je vtičnik aktiven.
- Domeno `environmentname.wpenginepowered.com` produkcijskega okolja, če je spletno mesto odprto na tej domeni, preden je nanj usmerjena lastna domena.

#### Kopiranje okolij

Kopija, ustvarjena z `Push to` ali `Pull from` v uporabniškem portalu, vključuje zbirko podatkov, če izberete `Full` ali `Custom` z izbranimi tabelami zbirke podatkov ([Kopiranje okolja](https://wpengine.com/support/copy-site/)). Zbirka podatkov vsebuje nastavitve vtičnika FastComments, zato pripravljalno okolje, kopirano iz produkcijskega, uporablja isti račun FastComments in nalaga iste niti komentarjev kot produkcijsko okolje, ker vtičnik vsako nit identificira po ID-ju WordPress objave. Komentarji, objavljeni na pripravljalnem okolju, se pojavijo na produkcijskem spletnem mestu. Po testiranju odstranite testne komentarje s strani za moderacijo FastComments.

Kopirana zbirka podatkov vsebuje tudi žeton, ki povezuje vtičnik s FastComments, zato kopija izvaja lastno sinhronizacijo komentarjev z istim računom. Deaktivirajte vtičnik na pripravljalnih in razvojnih okoljih, ko ni v testiranju. Deaktivacija odstrani žeton iz zbirke podatkov tistega okolja in tam ustavi sinhronizacijo. Ne spremeni produkcijskega spletnega mesta.

Konfiguracije WP Engine, kot so izključitve predpomnilnika, se ne kopirajo med okolji. Preklopnik `Alternate cron` preverite na vsakem okolju posebej.