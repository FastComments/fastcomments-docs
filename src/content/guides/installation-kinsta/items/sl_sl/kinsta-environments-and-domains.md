#### Kinsta domene

FastComments se naloži samo na domenah, ki so navedene na [strani za konfiguracijo domen](https://fastcomments.com/auth/my-account/configure-domains) vašega računa. Dodajte vsako domeno, s katere je spletna stran dostopna:

- Domena po meri spletnega mesta, na primer `example.com`.
- Začasna domena, `sitename.kinsta.cloud`, če jo uporabljajo obiskovalci ali testiranci. Navedena je v MyKinsta na strani `Domains` spletnega mesta.
- Domene staging okolij, če FastComments testirate na staging okolju. Standardna staging okolja uporabljajo `stg-sitename-environmentname.kinsta.cloud`, premium staging okolja pa `env-sitename-environmentname.kinsta.cloud`. Starejša staging okolja lahko uporabljajo `staging-sitename.kinsta.cloud`.

#### Staging okolja

Staging okolje Kinsta je kopija živega spletnega mesta. Celotni predpomnilnik strani (full-page cache) Kinsta je na staging okolju privzeto onemogočen, strežniška cron opravila živega okolja pa niso aktivna na staging okolju ([Kinsta dokumentacija: Staging Environments](https://kinsta.com/docs/wordpress-hosting/staging-environment/)).

Ko je staging okolje ustvarjeno iz živega spletnega mesta, na katerem že deluje FastComments, kopirana podatkovna baza vključuje nastavitve vtičnika in žeton, ki ga povezuje z vašim FastComments računom.

Vtičnik prepozna nit komentarjev objave po njenem ID-ju objave, ne po domeni. Objava na staging kopiji spletnega mesta prikaže isto nit komentarjev kot objava na živem spletnem mestu, komentarji, objavljeni na staging okolju, pa se pojavijo na živem spletnem mestu. Testne komentarje izbrišite v nadzorni plošči za moderiranje FastComments.

Kopirani žeton omogoča staging spletnemu mestu, da izvaja lastno sinhronizacijo komentarjev z istim računom. Deaktivirajte vtičnik na staging okolju, ko se ne testira. Deaktivacija odstrani žeton iz staging podatkovne baze in tam ustavi sinhronizacijo. Ne spremeni živega spletnega mesta.

#### Potiskanje staging okolja na živo

Kinsta lahko potisne datoteke, podatkovno bazo ali oboje iz staging okolja na živo. Potiskanje podatkovne baze zamenja živo podatkovno bazo, komentarji in druge spremembe, narejene na živem spletnem mestu od ustvarjanja staging okolja, pa gredo izgubljeni.

Za prenos vtičnika FastComments iz staging okolja na živo potisnite samo `Files`, nato aktivirajte vtičnik in zaženite FastComments nastavitev na živem spletnem mestu. Zagon nastavitve na živem spletnem mestu naloži trenutne komentarje živega spletnega mesta.