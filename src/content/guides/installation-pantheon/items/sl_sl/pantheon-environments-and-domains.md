#### Domeni platforme

Vsako okolje Pantheon deluje na domeni platforme:

- Dev: `dev-<site>.pantheonsite.io`
- Test: `test-<site>.pantheonsite.io`
- Live: `live-<site>.pantheonsite.io`
- Multidev: `<env>-<site>.pantheonsite.io`

FastComments se naloži samo na domenah, ki so navedene na [strani za konfiguracijo domen](https://fastcomments.com/auth/my-account/configure-domains) vašega računa. Dodajte domeno po meri spletnega mesta Live in vsako domeno platforme, na kateri si ogledujete mesto z omogočenim FastComments.

#### Koda in vsebina med okolji

Koda se premika navzgor od Dev do Test do Live prek namestitev. Vsebina se premika navzdol: vsako okolje ima svojo bazo podatkov in datoteke, Test in Dev pa lahko osvežite s kopijo baze podatkov Live. Vtičnik ali modul FastComments je zato treba aktivirati ali omogočiti v vsakem okolju, njegove nastavitve pa so shranjene za vsako okolje posebej.

Ko Test ali Dev prejme kopijo baze podatkov Live, kopija vključuje nastavitve FastComments, shranjene na Live.

#### Niti komentarjev na Dev in Test

Nit komentarjev strani je identificirana z ID vsebine, ne z domeno. Vtičnik WordPress uporablja ID objave, modul Drupal pa `drupal-<entity type>-<entity ID>`, razen če polje določi identifikator po meri. Ko ima Dev ali Test kopijo baze podatkov Live in uporablja isti račun FastComments, objava na Dev ali Test prikaže isto nit komentarjev kot na Live, komentarji, objavljeni tam, pa se pojavijo na Live. Testne komentarje izbrišite v nadzorni plošči za moderacijo FastComments.

Na WordPressu kopirana baza podatkov vsebuje tudi žeton, ki povezuje vtičnik s FastComments, zato mesto Dev ali Test izvaja lastno sinhronizacijo komentarjev z istim računom. Vtičnik na Dev in Test onemogočite, ko ni v testiranju. Njegovo onemogočanje odstrani žeton iz baze podatkov tistega okolja in tam ustavi sinhronizacijo. Ne spremeni Live.

#### Mirujoča okolja

Pantheon Cron ne deluje v okoljih, ki so nedejavna in so se zaustavila. Na WordPressu sinhronizacija vtičnika ne deluje v okolju, dokler je zaustavljeno. Pripomoček ni odvisen od cron.